目录：
* [原理](#原理)
* [接口](#接口)
* [表级TTL](#表级TTL)
* [通过TTL计算数据写入时间](#通过TTL计算数据写入时间)

# 原理
待补充

# 接口
我们在客户端和Shell工具都提供了设置和查询TTL的接口。

Pegasus Java Client中以下接口可以查询和设置TTL：
* [ttl](Java%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%96%87%E6%A1%A3#ttl)：获取指定数据的TTL信息。
* [set](Java%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%96%87%E6%A1%A3#set)和[batchSet](Java%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%96%87%E6%A1%A3#batchset)：都提供了设置TTL的参数，其中batchSet是在SetItem中设置的。
* [multiSet](Java%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%96%87%E6%A1%A3#multiset)和[batchMultiSet](Java%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%96%87%E6%A1%A3#batchmultiset)：都提供了设置TTL的参数。
* [incr](Java%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%96%87%E6%A1%A3#batchmultiset)：从[1.11.1版本](https://github.com/XiaoMi/pegasus/releases/tag/v1.11.1)开始，incr接口也提供了修改TTL的功能。
* [checkAndSet](Java%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%96%87%E6%A1%A3#checkandset)：在CheckAndSetOptions中提供了设置TTL的参数。

Shell工具中以下命令可以查询和设置TTL：
* [ttl](Shell%E5%B7%A5%E5%85%B7#ttl)命令：获取指定数据的TTL信息。
* [set](Shell%E5%B7%A5%E5%85%B7#set)和[multi_set](Shell%E5%B7%A5%E5%85%B7#multi_set)命令：都提供了设置TTL的参数。

# 表级TTL
从[1.11.2版本](https://github.com/XiaoMi/pegasus/releases/tag/v1.11.2)开始，Pegasus支持表级TTL功能。

实现原理：
* 用户在[Table环境变量](Table环境变量)中设置`default_ttl`环境变量。
* MetaServer将环境变量异步地通知到各个ReplicaServer，使该表的每个replica都获取到该环境变量，这个过程大约有几秒到几十秒不等的延迟，但是不会超过一分钟。
* replica获得环境变量后，解析获得default_ttl配置，并立即开始生效。生效之后：
  * 用户新写入的数据，如果TTL=0（使用默认TTL=0或者显式设置TTL=0），则将数据的实际TTL设置为default_ttl。
  * RocksDB在进行compaction的时候，如果compact输入文件的原数据没有TTL，则将compact输出文件的新数据的TTL设置为default_ttl。这个过程依赖于compaction的触发时机，所以时间点是不确定的。
  * 如果执行[Manual Compact](Manual-Compact%E5%8A%9F%E8%83%BD)，那么所有文件都会经过compaction处理，原来没有TTL的数据都会设置TTL为default_ttl。

考虑这样的场景：业务方在初期写入数据时没有设置TTL，后来改变需求，希望所有数据都加TTL，并且以前没有设置TTL的数据从现在开始计算TTL，那么就可以通过`表级TTL`加上`Manual Compact`的功能实现这个目的。

# 通过TTL计算数据写入时间
如果数据写入时设置了TTL，就可以通过TTL计算出数据写入时间。依据的公式是：
```
TTLExpireTime = InsertTime + TTLSeconds = now + TTLRemainingSeconds

  ==>

InsertTime = now + TTLRemainingSeconds - TTLSeconds
```
其中：
* TTLRemainingSeconds：通过[Shell的ttl命令](Shell%E5%B7%A5%E5%85%B7#%E6%95%B0%E6%8D%AE%E6%93%8D%E4%BD%9C)获取。
* now：执行Shell ttl命令的时间。
* TTLSeconds：用户知道数据写入时设置的TTL。

