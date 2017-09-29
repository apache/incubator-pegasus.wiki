## 整体架构
![整体架构](https://github.com/XiaoMi/pegasus/blob/master/docs/media-img/pegasus-archiecture-overview.png?raw=true)

Pegasus集群主要由两个部分组成：
* MetaServer: 集群的协调者，类似于[HBase](https://hbase.apache.org/)的HMaster或者[HDFS](https://hortonworks.com/apache/hdfs/)的NameNode。
* ReplicaServer：集群的数据节点，类似于HBase的RegionServer或者HDFS的DataNode。主要负责数据的读写请求。

下面分别从Pegasus设计与实现的各个方面对Pegasus进行介绍。

## 数据的分片方式
Pegasus的数据采用Hash分片的方式。在Pegasus中建表时，必须指定每张表要分割成多少个分片。在MetaServer节点收到建表请求后，会根据当前的节点数，把分片数量均匀地分配到不同的机器进行服务。客户端在进行读写请求时，先要从MetaServer查询表中每个分片的位置，然后自己会把自己的key映射到一个具体的分片上，并和对应的ReplicaServer做通信。

HashKey到分片的映射方法为：

`PartitionId = Crc32(HashKey) % PartitionCount`

在同一个Hash分片下，Pegasus还提供了SortKey。顾名思义，所有value是按照sortkey来进行排序的。所以从客户读写请求的角度来看，Pegasus的数据模型如下：

`(HashKey, SortKey) -> value`

因为同一个HashKey的数据落在同一个数据分片上，所以在使用的时候需要控制下HashKey的规模(一个HashKey下不宜有太多的SortKey)。过大的HashKey，对于负载的均衡是不太友好的。

随着一个表中数据容量的不断扩张，Pegasus会对数据分片进行分裂，以实现数据的动态扩容。在分裂的时候，每个数据分片都一分为二，因而表中的分片数会变为原来的2倍。然后再结合负载均衡算法，Pegasus会把新的分片迁移到新加入的机器中。分片分裂这一特性目前还在开发中，等稳定上线后，会加入专门的篇章对这一部分进行描述。

## 一致性协议
在主流的强一致容错的分布式实时存储系统中，一般有两种设计方案：
* Layered structure，以[BigTable](https://static.googleusercontent.com/media/research.google.com/zh-CN//archive/bigtable-osdi06.pdf)为代表。在这类系统中，数据库的逻辑和存储是由两个子系统分开处理的。在数据存储层，一般会提供一个类似文件系统接口分布式存储系统，该类系统会基于数据块提供一些比较弱的一致性语义(参见[GFS](http://sgotiweb.epn.edu.ec/~emafla/Cursos/CD/docs/gfs-sosp2003.pdf))。上层的数据库逻辑再在此之上做封装做到数据容错。
* Non-layered structure。这类系统基本都遵循replicated state machine(RSM)的架构，用一致性协议算法把Redo log复制到不同的机器并按照相同的顺序进行重放，[Raft](https://raft.github.io/)算法是对这类系统的一个经典描述。

Pegasus采用的是non-layered structure，其中的一致性算法是[PacificA](https://www.microsoft.com/en-us/research/wp-content/uploads/2008/02/tr-2008-25.pdf)。

下面简单的给出了一些PacificA和Raft的一些对比：
* 在PacificA中，一条记录只有备份到全部机器才能提交；而Raft是一个备份过半即可提交的算法。这种实现方式使得Raft能更好的平滑掉写延时的偶发性毛刺。但是在实际的业务中，我们的集群是单机房部署的，所以PacificA的表现也能令人满意。
* Raft可以容忍小于一半的副本不可用。PacificA只要有一个副本不宕机，写流程就不会阻塞住。
* 在Raft中，leader的选举是一个复杂的过程。而PacificA中，任何一个副本都可以替换掉原来不可用的leader。
* Raft对并发replication的支持不够友好。在一些实现(如[Kudu](https://kudu.apache.org/))中，Raft被实现为stop-and-wait的模型，即上一批replication不收到回复，下一批replication的消息就不会发出；另一些实现(如[etcd](https://github.com/coreos/etcd))中，replication可以用pipeline的方式进行，但如果底层的网络通道是无序的(如两个节点间有多个tcp连接)，pipeline的方式会造成比较大的带宽浪费。
* PacificA必须依赖第三方的中心节点来协助进行一致性的仲裁，而Raft不需要任何依赖。这也使得PacificA中的元素据必须依赖一个外部系统来做可靠存储。就实际来看，这类可依赖的系统是存在的：如[Zookeeper](https://zookeeper.apache.org/), etcd。

总的来看，我们认为PacificA在实现上足够简单，并且该一致性协议所带来的性能开销不会成为系统的上的瓶颈，因而我们最终选择了PacificA。

在PacificA的实现上，我们也结合实际对算法本身做了一些改进：
1. PacificA要求写primary完成后才能开始写secondary。在我们的实现中这二者是并行执行的。
2. PacificA对于一个分片(replica group)的删除和召回并没有描述，我们为了实现表的软删除，而实现了这一过程。
3. PacificA对于replica group的成员变更，以及learner加入的流程均缺乏清楚的描述。我们在实现中均对这些内容进行了补充。
4. PacificA对于三副本全挂的情况没有进行说明，我们结合实际情况进行了处理。

## MetaServer
MetaServer的主要功能如下：
1. table的管理
2. replica group的管理
3. replica server的管理
4. 集群负载的均衡

#### table的管理
在Pegasus里，table相当于一个namespace的概念，不同的table下可以有相同的(hashKey, sortKey)序对。在使用Table前，需要在向MetaServer先发起建表的申请。

MetaServer在建表的时候，会首先对表名以及选项做一些合法性的检查。如果检查通过，MetaServer会把表的元信息做持久化存储。在持久化完成后，MetaServer会为表中的每个分片都创建一条记录，叫做**partition_configuration**。该记录里最主要的内容就是当前分片的版本号以及分片的组成部分(primary、secondary所位于的replica server)。

在表创建好后，一个分片组成部分为空。MetaServer会为空分片分配primary和secondary。等一个分片有一主两备后，就可以对外提供读写服务了。假如一张表所有的分片都满足一主两备份，那么这张表就是可以正常工作的。

如果用户不再需要使用一张表，可以调用删除接口对Pegasus的表进行删除。删除的信息也是先做持久化，然后再异步的将删除信息通知到各个replica server上。等所有相关replica server都得知表已经删除后，该表就变得不可访问。注意，此时数据并未作物理删除。真正的物理删除，要在一定的时间周期后发生。在此期间，假如用户想返回，也是可以调用相关接口将表召回。

#### replica group的管理
replica group的管理就是上文说的对**partition_configuration**的管理。MetaServer会对空的分片分配primary和secondary。随着系统中replica server的加入和移除，partition_configuration中的组成部分也可能发生变化。其中这些变化，有可能是主动的，也可能是被动的，如：
* primary向secondary发送prepare消息超时，而要求踢出某个secondary
* 因为一些负载均衡的需求，primary可能会主动发生降级。

发生replica group成员变更的原因不一而足，这里不再一一列举。但总的来说，成员的每一次变更，都会在meta server这里进行记录，每次变更所引发的partition_configuration变化，也都会由MetaServer进行持久化。

值得说明的是，和很多Raft系的存储系统(Kudu、[TiKV](https://github.com/pingcap/tikv))不同，Pegasus的MetaServer并非group成员变更的**见证者**，而是**持有者**。在前者的实现中，group的成员变更是由group本生发起，并先在group内部做持久化，之后再异步通知给MetaServer。

而在Pegasus中，group的状态变化都是先在MetaServer上发生的，然后再在group的成员之间得以体现。哪怕是一个primary想要踢出一个secondary, 也要先向MetaServer发起申请；等MetaServer“登记在案”后，这个变更才会在primary这边生效。

#### replica server的管理
当一台replica server上线时，它会首先向MetaServer进行注册。注册成功后，MetaServer会指定一些Replica让该Server进行服务。

在replica server和meta server都正常运行时，replica server会定期向meta server发送心跳消息，来确保在MetaServer端自己“活着”。当meta server检测到replica server的心跳断掉后，会把这台机器标记为下线并尝试对受影响的replica group做调整。这一过程，我们叫做**failure detector**。

当前的failure detector是按照PacificA中描述的算法来实现的。主要的改动有两点：
* PacificA中要求failure detector在replica group中的primary和secondary之间实施，而Pegasus在meta server和replica server之间实施。
* 因为meta server的服务是多机高可用的。所以我们对论文中的算法做了些强化：即failure detector的双方是replica server和meta server group。这样的做法，可以使得fd可以对抗单个meta server的不可用。

算法的细节不再展开，这里简述下算法所蕴含的几个设计原则：
1. 所有的replica server无条件服从meta server

   当meta server认为replica server不可用时，并不会再借助其他外界信息来做进一步确认。为了更进一步说明问题，考虑以下情况：
   ![network-partition](https://github.com/XiaoMi/pegasus/blob/master/docs/media-img/network-partition.png?raw=true)
   上图给出了一种比较诡异的网络分区情况：即网络中所有其他的组件都可以正常连通，只有meta server和一台replica server发生了网络分区。在这种情况下，仅仅把replica server的生死交给meta server来仲裁可能略显武断。但考虑到这种情况其实极其罕见，并且就简化系统设计出发，我们认为这样处理并无不妥。而且假如我们不开上帝视角的话，判断一个“crash”是不是“真的crash”本身就是非常困难的事情。

   于此相对应的是另外一种情况：假如replica server因为一些原因发生了写流程的阻塞(磁盘阻塞，写线程死锁)，而心跳则由于在另外的线程中得以向meta server正常发送。这种情况当前pegasus是无法处理的。一般来说，应对这种问题的方法还是要在server的写线程里引入心跳，后续pegasus可以在这方面跟进。

2. Pefect Failure Detector

   当MetaServer声称一个replica server不可用时，该replica server一定要处于不可服务的状态。这一点是由算法本生来保障的。之所以要有这一要求，是为了防止系统中某个replica group可能会出现双主的局面。

#### 集群的负载均衡
在pegasus里，集群的负载均衡主要由两方面组成：
1. cure: 如果某个replica group不满足主备条件了，该如何处理

   简单来说：
   * 如果一个replica group中缺少primary, meta server会选择一个secondary提名为新的primary; 
   * 如果replica group中缺secondary，meta server会根据负载选一个合适的secondary; 
   * 如果备份太多，meta server会根据负载选一个删除。

2. balancer: 分片如果在replica server上分布不均衡，该怎么调节

   当前pegasus在做replica server的均衡时，考虑的因素包括：
   * 每个replica server的各个磁盘上的replica的个数
   * primary和secondary分开考虑
   * 各个表分开考虑
   * 如果可以通过做primary切换来调匀，则优先做primary切换。

具体的balancer算法，我们会用专门的章节来进行介绍。

#### MetaServer的高可用
为了保证meta server本身不会成为系统的单点，meta server依赖zookeeper做了高可用。在具体的实现上，我们主要使用了zookeeper节点的empheral和sequence特性来封装了一个分布式锁。该锁可以保证同一时刻只有一个meta server作为leader而提供服务；如果leader不可用，某个follower会收到通知而成为新的leader。

为了保证meta server的leader和follower能拥有一致的集群元数据，元数据的持久化我们也是通过zookeeper来完成的。

我们使用了zookeeper官方的c库来访问zookeeper集群。因为其没有提供CMakeLists的构建方式，所以目前这部分代码是单独抽取了出来的。后面重构我们的构建过程后，应该可以把这个依赖去掉而直接用原生代码。

## ReplicaServer
replica server负责数据的读写请求。

#### 读写流程
replica server由一个个的replica的组成，每个replica表示一个数据分片的primary或者secondary。真正的读写流程，则是由这些replica来完成的。

前面说过，当客户端有一个写请求时，会根据MetaServer的记录查询到分片对应的replica server。具体来说，客户端需要的其实是分片primary所在的replica server。当获取到这一信息后，客户端会构造一条请求发送给replica server。请求除数据本身外，最主要的就包含了分片的编号，在pegasus里，这个编号叫gpid(global partition id)。

replica server在收到写请求时，会检查自己是不是能对请求做响应，如果可以的话，相应的写请求会进入写流程。具体的写流程不再赘述，大体过程就是先prepare再commit的两阶段提交。

可能导致replica server不能响应写请求的原因有：
1. replica server无法向meta server持续汇报心跳，自动下线
2. replica在IO上发生了一些无法恢复的异常故障，自动下线
3. meta server将replica的primary进行了迁移
4. primary在和meta server进行group成员变更的操作，拒绝写
5. 当前secondary个数太少，replica出于安全性考虑拒绝写
6. 出于流控考虑而拒绝写

这些类型的问题，pegasus都会以错误码的形式返回给客户端。根据不同的错误类型，客户端可以选择合适的处理策略：
* 无脑重试
* 降低发送频率
* 重新向MetaServer请求路由信息
* 放弃

在目前Pegasus提供的客户端中，对这些错误都做了合适的处理。

读流程比写流程简单些，直接由primary进行读请求的响应。

除此之外，Pegasus还提供了两种scan的，允许用户对写入的数据进行遍历：
* HashScan: 可以对同一个HashKey下的所有SorkKey, value序对进行扫描，扫描结果按sortkey排序输出。该操作在对应primary上完成。
* table全局scan: 可以对一个表中的所有数据进行遍历。该操作在实现上会获取一个表中所有的partition，然后逐个对primary进行hash scan。

#### 读写一致性模型
1. read-your-write consistency

   假如一个写请求已经成功返回，那么后续的读一定可以读出来。

2. 无external consistency
   
   两个先后发起的写请求，并不保证前面那个一定比后面那个先成功。

3. 无snapshot consistency

   scan请求到的数据是不遵守因果律的，有可能后写进去的数据先扫描出来。之所以这样，是因为pegasus在实现scan的时候并没有打snapshot。pegasus在后续上可以跟进。

#### shared log和private log
前面介绍过，Pegasus在实现上追随了RSM(replicated state machine)的模板：所有的写请求先写入到WAL(write ahead log)，然后再提交到存储引擎。在多replica并存的存储系统中，WAL的处理是一个比较棘手的问题，因为每一个primary replica都需要写WAL。如果replica较多的话，这意味着对磁盘的随机写。一般来讲，我们是希望避免磁盘的随机写的。

对于这类问题，一般的解决办法是多个replica合写一个WAL，例如HBase就采取了这种做法。但这种做法所带来的劣势是对replica的迁移重建工作非常的不友好。就Pegasus的架构来看，合写WAL意味着添加potential secondary的时候会有易错且速度慢的log split操作。

Kudu在应对此类问题上提供了另外一个思路：无视这个问题，每个replica各写一份WAL。之所以能这么做，我们认为出发点主要在于写请求是不会直接落盘，而是进操作系统的buffer cache的。有了一层buffer cache, 这意味着HDD的随机写可以得到一定程度的抑制；对于SSD，其写放大的问题也可以得到规避。但在这种做法下，如果开启写文件的立即落盘(fsync/O_DIRECT)，整个写请求会有比较严重的性能损耗。

Pegasus在这里采取了另外一种做法：
1. 所有的写请求先合着写一个WAL，叫做shared log; 
2. 同时，对于每个replica, 所有的请求都有一个内存cache, 然后以批量的方式写各自的WAL，叫做private log；
3. 在进程重启的时候，private log缺失的部分可以在重放shared log时补全；
4. 添加potential secondary时，直接使用private log。

#### 要不要立即落盘
要不要立即落盘也是个很有趣的问题，需要纠结的点如下：
* 对于多副本的系统而言，只写OS缓存并不特别糟糕，因为单机断电的数据丢失并不会造成数据的真正丢失
* 对于单机房部署的集群，整机房的断电+不立即落盘可能会导致部分数据的丢失。为了应对这种问题，可以立即落盘或者加备用电池。
* 对于两地三机房部署的集群，所有机房全部不可用的可能性非常低，所以就算不立即落盘，一般问题也不大。

Pegasus当前在写WAL上并没有采用即时落盘的方式，主要是性能和安全上的一种权衡。后续这一点可以作为一个配置项供用户选择。

#### 存储引擎
Pegasus选择[rocksdb](https://github.com/facebook/rocksdb)作为了单个replica的存储引擎。在rocksdb的使用上，有三点需要说明一下：
* 我们关闭掉了rocksdb的WAL。
* PacificA对每条写请求都编了sequenceID, rocksdb对写请求也有内部的sequenceID。我们对二者做了融合，来支持我们自定义的checkpoint的生成。
* 我们给rocksdb添加了一些compaction filter以支持pegasus的语义：例如某个value的TTL。

和很多一致性协议的实现一样，Pegasus中PacificA的实现也是和存储引擎解耦的。如果后面有对其他存储引擎的需求，Pegasus也可能会引入。

## 实现
Pegasus在实现上基于了微软的开源框架[rDSN](https://github.com/Microsoft/rDSN)，并对该框架做了大量贡献。后面为工作方便，我们维护了rDSN自己的分支，现也随着Pegasus一起开源。