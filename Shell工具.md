Pegasus提供了Shell工具，用于查看集群相关信息，创建/删除表，操作数据等。

目录：
* [工具获取](#%E5%B7%A5%E5%85%B7%E8%8E%B7%E5%8F%96)
* [工具使用](#%E5%B7%A5%E5%85%B7%E4%BD%BF%E7%94%A8)
  * [集群信息](#%E9%9B%86%E7%BE%A4%E4%BF%A1%E6%81%AF)
  * [节点信息](#%E8%8A%82%E7%82%B9%E4%BF%A1%E6%81%AF)
  * [列举表](#%E5%88%97%E4%B8%BE%E8%A1%A8)
  * [创建表](#%E5%88%9B%E5%BB%BA%E8%A1%A8)
  * [删除表](#%E5%88%A0%E9%99%A4%E8%A1%A8)
  * [查询表](#%E6%9F%A5%E8%AF%A2%E8%A1%A8)
  * [操作数据](#%E6%93%8D%E4%BD%9C%E6%95%B0%E6%8D%AE)
  * [Replica迁移](#replica%E8%BF%81%E7%A7%BB)
  * [表统计](#%E8%A1%A8%E7%BB%9F%E8%AE%A1)
***

# 工具获取
在成功[编译Pegasus](%E7%BC%96%E8%AF%91%E6%9E%84%E5%BB%BA)后，，在pegasus目录下启动Shell工具：
```bash
./run.sh shell
```

也可以用pack工具打包Shell工具，方便在其他机器上使用：
```bash
./run.sh pack_tools
```
pack成功后，会在本地文件夹下生成```pegasus-tools-{version}-{platform}-{buildType}.tar.gz```文件。将该文件拷贝到目标机器上，解压后进入该文件夹，运行```./run.sh shell```就可以使用Shell工具。

# 工具使用

Shell工具采用子命令模式，进入子命令模式执行```help```后会显示帮助文档。（注：根据版本不同命令会有区别，以下为1.9.2版本）。对于每个子命令，也可以通过```-h```选项获取该子命令的帮助信息。

```
Usage:
	help                   
	version                
	cluster_info           
	app                    <app_name> [-d|--detailed] [-o|--output file_name]
	app_disk               <app_name> [-d|--detailed] [-o|--output file_name]
	ls                     [-a|-all] [-d|--detailed] [-o|--output file_name]
	                       [-s|--status all|available|creating|dropping|dropped]
	nodes                  [-d|--detailed] [-o|--output file_name]
	                       [-s|--status all|alive|unalive]
	create                 <app_name> [-p|--partition_count num] [-r|--replica_count num]
	                       [-e|--envs k1=v1,k2=v2...]
	drop                   <app_name> [-r|--reserve_seconds num]
	recall                 <app_id> [new_app_name]
	set_meta_level         <stopped|blind|freezed|steady|lively>
	get_meta_level         
	balance                <-g|--gpid appid.pidx> <-p|--type move_pri|copy_pri|copy_sec>
	                       <-f|--from from_address> <-t|--to to_address>
	propose                [-f|--force] <-g|--gpid appid.pidx>
	                       <-p|--type ASSIGN_PRIMARY|ADD_SECONDARY|DOWNGRADE_TO_INACTIVE...>
	                       <-t|--target node_to_exec_command> <-n|--node node_to_be_affected>
	use                    [app_name]
	escape_all             [true|false]
	timeout                [time_in_ms]
	hash                   <hash_key> <sort_key>
	set                    <hash_key> <sort_key> <value> [ttl_in_seconds]
	multi_set              <hash_key> <sort_key> <value> [sort_key value...]
	get                    <hash_key> <sort_key>
	multi_get              <hash_key> [sort_key...]
	multi_get_range        <hash_key> <start_sort_key> <stop_sort_key>
	                       [-a|--start_inclusive true|false] [-b|--stop_inclusive true|false]
	                       [-s|--sort_key_filter_type anywhere|prefix|postfix]
	                       [-y|--sort_key_filter_pattern str] [-n|--max_count num]
	                       [-i|--no_value] [-r|--reverse]
	multi_get_sortkeys     <hash_key>
	del                    <hash_key> <sort_key>
	multi_del              <hash_key> <sort_key> [sort_key...]
	multi_del_range        <hash_key> <start_sort_key> <stop_sort_key>
	                       [-a|--start_inclusive true|false] [-b|--stop_inclusive true|false]
	                       [-s|--sort_key_filter_type anywhere|prefix|postfix]
	                       [-y|--sort_key_filter_pattern str] [-o|--output file_name]
	                       [-i|--silent]
	exist                  <hash_key> <sort_key>
	count                  <hash_key>
	ttl                    <hash_key> <sort_key>
	hash_scan              <hash_key> <start_sort_key> <stop_sort_key>
	                       [-a|--start_inclusive true|false] [-b|--stop_inclusive true|false]
	                       [-s|--sort_key_filter_type anywhere|prefix|postfix]
	                       [-y|--sort_key_filter_pattern str] [-o|--output file_name]
	                       [-z|--batch_size num] [-n|--max_count num] [-t|--timeout_ms num]
	                       [-d|--detailed] [-i|--no_value]
	full_scan              [-h|--hash_key_filter_type anywhere|prefix|postfix]
	                       [-x|--hash_key_filter_pattern str]
	                       [-s|--sort_key_filter_type anywhere|prefix|postfix]
	                       [-y|--sort_key_filter_pattern str] [-o|--output file_name]
	                       [-z|--batch_size num] [-n|--max_count num] [-t|--timeout_ms num]
	                       [-d|--detailed] [-i|--no_value] [-p|--partition num]
	copy_data              <-c|--target_cluster_name str> <-a|--target_app_name str>
	                       [-s|--max_split_count num] [-b|--max_batch_count num]
	                       [-t|--timeout_ms num]
	clear_data             [-f|--force] [-s|--max_split_count num] [-b|--max_batch_count num]
	                       [-t|--timeout_ms num]
	count_data             [-s|--max_split_count num] [-b|--max_batch_count num]
	                       [-t|--timeout_ms num] [-z|--stat_size] [-c|--top_count num]
	                       [-r|--run_seconds num]
	remote_command         [-t all|meta-server|replica-server] [-l ip:port,ip:port...] <command>
	                       [arguments...]
	server_info            [-t all|meta-server|replica-server] [-l ip:port,ip:port...]
	server_stat            [-t all|meta-server|replica-server] [-l ip:port,ip:port...]
	app_stat               [-a|--app_name str] [-o|--output file_name]
	flush_log              [-t all|meta-server|replica-server] [-l ip:port,ip:port...]
	local_get              <db_path> <hash_key> <sort_key>
	sst_dump               [--command=check|scan|none|raw] <--file=data_dir_OR_sst_file>
	                       [--from=user_key] [--to=user_key] [--read_num=num] [--show_properties]
	mlog_dump              <-i|--input log_dir> [-o|--output file_name] [-d|--detailed]
	recover                [-f|--node_list_file file_name] [-s|--node_list_str str]
	                       [-w|--wait_seconds num] [-b|--skip_bad_nodes]
	                       [-l|--skip_lost_partitions] [-o|--output file_name]
	add_backup_policy      <-p|--policy_name str> <-b|--backup_provider_type str>
	                       <-a|--app_ids 1,2...> <-i|--backup_interval_seconds num>
	                       <-s|--start_time hour:minute> <-c|--backup_history_cnt num>
	ls_backup_policy       
	query_backup_policy    <-p|--policy_name p1,p2...> [-b|--backup_info_cnt num]
	modify_backup_policy   <-p|--policy_name str> [-a|--add_app 1,2...] [-r|--remove_app 1,2...]
	                       [-i|--backup_interval_seconds num] [-c|--backup_history_count num]
	                       [-s|--start_time hour:minute]
	disable_backup_policy  <-p|--policy_name str>
	enable_backup_policy   <-p|--policy_name str>
	restore_app            <-c|--old_cluster_name str> <-p|--old_policy_name str>
	                       <-a|--old_app_name str> <-i|--old_app_id id>
	                       <-t|--timestamp/backup_id timestamp> <-b|--backup_provider_type str>
	                       [-n|--new_app_name str] [-s|--skip_bad_partition]
	query_restore_status   <restore_app_id> [-d|--detailed]
	get_app_envs           
	set_app_envs           <key> <value> [key value...]
	del_app_envs           <key> [key...]
	clear_app_envs         <-a|--all> <-p|--prefix str>
	exit                   
```

由于子命令很多，为了方便使用，我们根据功能不同进行分类。

## 基本命令
| 子命令 | 功能 
| ----- | ---- | 
| help | 获取帮助信息
| version | 获取版本信息
| exit | 退出shell工具，等同于输入"Ctrl-D"

## 全局属性
| 子命令 | 功能 
| ----- | ---- | 
| use | 指定当前使用的表，有的子命令在使用前需要先指定表，譬如数据操作类命令
| escape_all | 输出字节类数据时，选择将"所有字符"转换为十六进制编码还是仅将"不可见字符"转换为十六进制编码，默认为后者
| timeout | 数据操作的默认超时时间

## 节点管理
| 子命令 | 功能 
| ----- | ---- | 
| cluster_info | 获取集群基本信息
| nodes | 获取节点列表，可加```-d```选项获取各节点的负载情况
| server_info | 各节点的基本信息，主要是server版本、节点启动时间
| server_stat | 各节点的统计信息，包含一些关键的统计数据，譬如get和put操作的QPS和延迟、内存和存储使用情况
| remote_command | 向节点发送**远程命令**，以执行某些特殊操作
| flush_log | 向节点发送**远程命令**，将最近缓冲区中的日志数据刷出到日志文件中

## 表管理
| 子命令 | 功能 
| ----- | ---- | 
| ls | 获取所有表的列表，可加```-d```选项获取各表的健康状况，可加```-a```选项包含已删除表的信息
| app | 获取某个表的信息，可加```-d```选项获取详细信息，包括各partition的分布情况、健康状况
| app_disk | 获取某个表的存储信息，可加```-d```选项获取各partition的详细存储信息
| app_stat | 获取表的读写和存储统计信息，可加```-a```选项指定单个表，以获取该表各个partition的详细统计信息
| create | 创建表，可加```-p```和```-r```选项指定分片数和副本数，要求分片数是2的指数倍，推荐副本数为3
| drop | 删除表，但不会立即执行物理删除，可在一定时间内通过recall找回，可加```-r```选项指定数据保留时间，默认7天
| recall | 恢复已删除的表，前提是表的数据还没有被物理删除
| get_app_envs | 获取表的环境变量，以控制表的某些行为，譬如```rocksdb.usage_scenario```环境变量指定表的应用场景
| set_app_envs | 设置表的环境变量
| del_app_envs | 删除表的环境变量
| clear_app_envs | 清理表的环境变量，可通过```-p```选项指定通过前缀匹配进行删除

## 数据操作
| 子命令 | 功能 
| ----- | ---- | 
| set | 设置单条数据
| multi_set | 设置同一HashKey下的多条数据
| get | 获取单条数据
| multi_get | 通过指定多个SortKey，获取同一HashKey下的多条数据
| multi_get_range | 通过指定SortKey的查询范围和过滤条件，获取同一HashKey下的多条数据
| multi_get_sortkeys | 获取同一HashKey下的所有SortKey
| del | 删除单条数据
| multi_del | 通过指定多个SortKey，删除同一HashKey下的多条数据
| multi_del_range | 通过指定SortKey的查询范围和过滤条件，删除同一HashKey下的多条数据
| exist | 查询某条数据是否存在
| count | 获取同一HashKey下的SortKey的个数
| ttl | 查询某条数据的TTL（Time To Live）时间，返回剩余的live时间，单位为秒；返回Infinite表示没有TTL限制
| hash_scan | 逐条扫描同一HashKey下的数据，可指定SortKey的查询范围和过滤条件，结果按照SortKey排序
| full_scan | 对表进行全扫描，可指定HashKey和SortKey的查询范围和过滤条件，同一HashKey的结果按照SortKey排序，HashKey之间无顺序保证
| copy_data | 将一个表的数据逐条插入到另外一个表，源表通过```use```命令指定，目标表通过```-c```和```-a```命令执行，目标表可以在另外一个集群
| clear_data | 将一个表的数据逐条删除，实际上就是先扫描数据，然后对每一条数据执行删除操作
| count_data | 统计一个表的数据条数，可加```-z```选项统计数据大小

## 元数据恢复
| 子命令 | 功能 
| ----- | ---- | 
| recover | 启动元数据恢复流程，通过向ReplicaServer收集和学习，重新构建Zookeeper上的元数据信息

## 冷备份管理
| 子命令 | 功能 
| ----- | ---- | 
| add_backup_policy | 增加冷备份策略
| ls_backup_policy | 查询冷备份策略
| modify_backup_policy | 修改冷备份策略
| disable_backup_policy | 禁用冷备份策略
| enable_backup_policy | 启用冷备份策略
| restore_app | 从冷备份中恢复表
| query_restore_status | 查询冷备份恢复进度

## 调试工具
| 子命令 | 功能 
| ----- | ---- | 
| sst_dump | 使用RocksDB的```sst_dump```工具，将rocksdb的原始sstable数据转换为可读的文本数据
| mlog_dump | 将Pegasus的二进制commit log数据转换为可读的文本数据


## 集群信息
```
>>>cluster_info
meta_servers                : 10.235.114.26:34601, 10.235.114.26:34602, 10.235.114.26:34603
primary_meta_server         : 10.235.114.26:34601
remote_storage_cluster_root : /pegasus/onebox/10.235.114.26
get cluster info succeed
```
查询结果包括：
 * meta_servers列表，可用于client端定位cluster
 * 当前primary meta server
 * zookeeper根目录
## 节点信息
```
>>>nodes
address                  status             
10.235.114.26:34801      ALIVE              
10.235.114.26:34802      ALIVE              
10.235.114.26:34803      ALIVE
```

## 列举表
ls命令可以列举所有表：
```
>>>ls
app_id    status              app_name            app_type            partition_count     is_stateful        
1         AVAILABLE           temp                pegasus             8                   true               
2         DROPPED             test_table          pegasus             8                   true               
list apps succeed
```

## 创建表
```
>>>create
USAGE: 	create:             create app_name [--partition_count|-p NUMBER] [--replica_count|-r NUMBER]
>>>create test_table pegasus -p 8 -r 3
[Parameters]
app_name: test_table
app_type: pegasus
partition_count: 8
replica_count: 3
[Result]
create app test_table succeed, waiting for app ready
test_table not ready yet, still waiting... (0/8)
test_table not ready yet, still waiting... (8/8)
test_table is ready now!
create app test_table succeed
```
参数意义：
 * app_name指表名
 * app_type指表类型，总是pegasus
 * partition_count指partition个数，需要为2的指数倍
 * replication_count指每个partition的副本数，一般指定为3即可

## 删除表
```
>>>drop
USAGE: 	drop:               drop app_name [--reserve_seconds|-r NUMBER]

>>>drop test_table -r time_to_keep_before_truely_delete_table
drop app test_table succeed
```
参数的意义：
 * app_name待删除的表名
 * reserve_seconds，删除表都是默认软删除，该参数是软删除表之后，保留多久进行物理删除；若不指定，系统默认保留七天

## 查询表
```
>>>app
USAGE: 	app:                app <app_name> [-d|--detailed] [-o|--output <out_file>]
 
>>>app test_table -d
[Parameters]
app_name: test_table
detailed: true

[Result]
app_name        : test_table
app_id          : 2
partition_count : 8
details         :
pidx      ballot    replica_count       primary                  secondaries                            
0         3         3/3                 10.235.114.26:34802      2:[10.235.114.26:34801,10.235.114.26:34803]
1         3         3/3                 10.235.114.26:34801      2:[10.235.114.26:34803,10.235.114.26:34802]
2         3         3/3                 10.235.114.26:34801      2:[10.235.114.26:34802,10.235.114.26:34803]
3         3         3/3                 10.235.114.26:34803      2:[10.235.114.26:34801,10.235.114.26:34802]
4         3         3/3                 10.235.114.26:34802      2:[10.235.114.26:34803,10.235.114.26:34801]
5         3         3/3                 10.235.114.26:34801      2:[10.235.114.26:34802,10.235.114.26:34803]
6         3         3/3                 10.235.114.26:34801      2:[10.235.114.26:34803,10.235.114.26:34802]
7         3         3/3                 10.235.114.26:34803      2:[10.235.114.26:34801,10.235.114.26:34802]

node                     primary   secondary total    
10.235.114.26:34801      4         4         8        
10.235.114.26:34802      2         6         8        
10.235.114.26:34803      2         6         8
                         8         16        24        

fully_healthy_partition_count  : 8
partly_healthy_partition_count : 0
unhealthy_partition_count      : 0

list app test_table succeed
```
查询结果包括：
 * 表的基本信息，包括app_name, app_id, partition_count
 * 表的详细信息，包括每个partition的configuration
 * 表的replication在各节点的分布情况
## 操作数据
用于Get/Set/Del单条数据。在操作数据之前，需要使用use命令指定表名。
```
>>>use test_table
OK
 
>>>set
USAGE: set <hash_key> <sort_key> <value> [ttl_in_seconds]
 
>>>set a b c
OK
app_id          : 2
partition_index : 4
decree          : 5
server          : 10.235.114.26:34802
  
>>>get
USAGE: get <hash_key> <sort_key>
 
>>>get a b
"c"
app_id          : 2
partition_index : 4
server          : 10.235.114.26:34802
  
>>>del
USAGE: del <hash_key> <sort_key>
 
>>>del a b
OK
app_id          : 2
partition_index : 4
decree          : 6
server          : 10.235.114.26:34802
 
>>>get a b
Not found
app_id          : 2
partition_index : 4
server          : 10.235.114.26:34802
```
返回结果包括：
 * 如果成功，返回OK。同时会返回数据对应的app_id/partition_id和操作发生的server。对于set操作，还可以返回decree，可用于trace。

## Replica迁移
用于手动对replica进行迁移，包括将primary或者secondary从一个节点移动到另一个节点。
```
>>>balance --gpid 1.0 --type move_pri --from 10.235.114.26:34802 --to 10.235.114.26:34801
send balancer proposal result: ERR_OK
```
## 表统计
获取所有表的实时QPS和存储使用信息：
```
>>>app_stat
```
获取某个表更详细的存储使用情况：
```
>>>app_disk temp -d
```
获取某个表的数据总条数：
```
>>>use temp
>>>count_data
```
获取某个表的所有数据，并将结果输出到result.txt文件：
```
>>>use temp
>>>scan_all -o result.txt
```