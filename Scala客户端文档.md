项目地址：[https://github.com/xiaomi/pegasus-scala-client](https://github.com/xiaomi/pegasus-scala-client)。
# 获取客户端：  
项目地址：[Pegasus scala client](https://github.com/xiaomi/pegasus-scala-client)  
下载：
```bash
git clone https://github.com/XiaoMi/pegasus-scala-client.git
cd pegasus-scala-client
```
选择所使用的版本并构建，建议使用master版本。同时注意，scala客户端构建依赖[Java客户端](https://github.com/XiaoMi/pegasus-java-client)，请参考[获取Java客户端](https://github.com/XiaoMi/pegasus/wiki/Java%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%96%87%E6%A1%A3#%E8%8E%B7%E5%8F%96java%E5%AE%A2%E6%88%B7%E7%AB%AF)在项目中添加依赖。  
```bash
#打包成Jar包
sbt package
```
或者，安装到本地的sbt repository，方便在项目中使用：
```bash
sbt publish-local
```
安装完成后，通过maven配置在项目中使用，例如：
```xml
<dependency>
    <groupId>com.xiaomi</groupId>
    <artifactId>pegasus-scala-client_2.11</artifactId>
    <version>0.0.5</version>
</dependency>
```
# 使用客户端

## 获取实例
通过指定server配置信息获取实例，Scala提供两种获取实例的接口：  
**1、文件路径作为配置参数：**  参见[Java客户端文件配置](https://github.com/XiaoMi/pegasus/wiki/Java%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%96%87%E6%A1%A3#%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6)  
```scala
def createClient(configPath: String): ScalaPegasusClient
```
例如:
```scala
val pegasusClient = ScalaPegasusClientFactory.createClient("resource:///pegasus.properties")
```
**2、Properties对象作为配置：**  
```scala
def createClient(props: Properties): ScalaPegasusClient
```
例如：
```scala
Properties pegasusConfig = new Properties();
pegasusConfig.setProperty("meta_servers", "127.0.0.1:34601,127.0.0.1:34602,127.0.0.1:34603");
pegasusConfig.setProperty("operation_timeout", 100);
val pegasusClient = ScalaPegasusClientFactory.createClient(pegasusConfig)
```
## 数据操作
注意：调用函数前请确认导入`Serializers._`，详情参阅[实现原理](scala客户端文档#实现原理)
```scala
val hashKey = 12345L
pegasusClient.set(table, hashKey, "sort_1", "value_1")
val value = c.get(table, hashKey, "sort_1").as[String]
pegasusClient.del(table, hashKey, "sort_1")
pegasusClient.exists(table, hashKey, "sort_1") 
pegasusClient.sortKeyCount(table, hashKey)
pegasusClient.close
```
# 接口定义
scala的客户端类地址为：`com.xiaomi.infra.pegasus.scalaclient`，主要包括以下四个类：
| 类名                      | 功能                                                   |
| ------------------------- | ------------------------------------------------------ |
| ScalaPegasusClientFactory | Client工厂类，用于创建Client实例                       |
| ScalaPegasusClient        | Client类，封装了各种**同步API**，也可用于创建Table实例 |
| ScalaPegasusTable         | Table类，封装了操作单个Table数据的**同步API**          |
| ScalaPegasusAsyncTable    | Table类，封装了操作单个Table数据的**异步API**          |
用户可以选择使用Client类（ScalaPegasusClient）或者是Table类（ScalaPegasusTable或者ScalaPegasusAsyncTable）存取数据，区别如下：
  * Client类直接在参数中指定表名，省去了打开表的动作，使用更便捷。
  * Table类同时支持**同步和异步API**，而Client类只支持**同步API**。
  * Table类可以为每个操作设置单独的超时，而Client类无法单独指定超时，只能使用配置文件中的默认超时。
  * Table类的超时更准确，而Client类在首次读写请求时可能需要在内部初始化Table对象，所以首次读写的超时可能不太准确。
  * 推荐用户首选Table类。
## ScalaPegasusClient接口
### 实现原理
`ScalaPegasusClient`接口通过持有`ScalaPegasusTable`实现对特定表的访问，而`ScalaPegasusTable`实际是封装了Java client的接口`PegasusTableInterface`而实现的。函数形式如下所示：
```scala
def get[H, S](table: String, hashKey: H, sortKey: S)(implicit hSer: SER[H], sSer: SER[S]) = {
    getTable(table).get(hashKey, sortKey)
    }
```
每一个数据表的操作函数都被定义为泛型函数，参数列表`(table: String, hashKey: H, sortKey: S)`是实际传入的参数，同时使用隐式参数`(implicit hSer: SER[H], sSer: SER[S])`完成对参数列表`(table: String, hashKey: H, sortKey: S)`泛型的转换。其中SER[H]是类`Serializers`的泛型声明，该类包含对不同泛型对象的隐式转换函数（转换成Java client中`PegasusTableInterface`的`byte[]参数`，在scala中对应为`Array[Byte]`，例子展示的是当泛型在使用的时候被定义为`String`时的隐式转换函数：
```scala
implicit object Utf8String extends Serializer[String] {
    override def serialize(obj: String): Array[Byte] = if (obj == null) null else obj.getBytes("UTF-8")
    override def deserialize(bytes: Array[Byte]): String = if (bytes == null) null else  new String(bytes, "UTF-8")
    }
```
客户端在调用`ScalaPegasusClient`提供的方法时，当对第一个参数列表的泛型参数传入`String`类型变量的时候，将被自动转换为`Array[Byte]`类型变量，并传入`PegasusTableInterface`的对应方法中。请确保包含`Serializers._`，否则无法完成参数的类型转换，你可以使用：
```scala
import Serializers._
```
导入依赖，目前接受的自动类型转换包括`String`、`Boolean`、`Int`、`Long`、`Short`、`Double`，这些类型可自动转换为`Array[Byte]`。
### API功能
#### exists
判断key是否存在，参见[Java客户端文档#exist](https://github.com/XiaoMi/pegasus/wiki/Java%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%96%87%E6%A1%A3#exist)
```scala
def exists[H, S](table: String, hashKey: H, sortKey: S)
```
table：表名  
hashKey：通常使用的时候定义为String类型  
sortKey：通常使用的时候定义为String类型  
return： `boolean`类型
#### sortKeyCount
获取一个hashkey下的sortkey值，参见[Java客户端文档#sortKeyCount](https://github.com/XiaoMi/pegasus/wiki/Java%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%96%87%E6%A1%A3#sortkeycount)
```scala
 def sortKeyCount[H](table: String, hashKey: H)
```
table：表名  
hashKey：通常使用的时候定义为String类型  
return：`long`类型
#### get
获取一条数据，参见[Java Client#get](https://github.com/XiaoMi/pegasus/wiki/Java%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%96%87%E6%A1%A3#get)
```scala
get[H, S](table: String, hashKey: H, sortKey: S)
```
table：表名  
hashKey：通常使用的时候定义为String类型  
sortKey：通常使用的时候定义为String类型  
return： `Array[Byte]`类型，你可以使用`as[String]`转换为`String`类型  
#### batchGet
读取一批数据，对get函数的批量封装。该函数并发地向server发送异步请求，并等待结果。如果有任意一个请求失败，就提前终止并抛出异常。如果抛出了异常，则values中的结果是未定义的，参见[Java客户端文档#batchGet](https://github.com/XiaoMi/pegasus/wiki/Java%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%96%87%E6%A1%A3#batchget)
```scala
def batchGet[H, S](table: String, keys: List[PegasusKey[H, S]])
```
table：表名
keys：hashKey列表  
return：`PegasusResultList`类型
#### batchGet2
读取一批数据，对get函数的批量封装。该函数并发地向server发送异步请求，但与上面batchGet不同的是，无论请求成功还是失败，它都会等待所有请求结束。用户可以根据results中的PException是否设置来判断请求成功还是失败，并可以选择只使用成功的结果。参见[Java客户端文档#batchGet2](https://github.com/XiaoMi/pegasus/wiki/Java%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%96%87%E6%A1%A3#batchget)
```scala
def batchGet2[H, S](table: String, keys: Seq[PegasusKey[H, S]])
```
table：表名
keys：hashKey列表
return：`PegasusResultList`类型
#### multiGet
读同一HashKey下的多行数据，Java client提供了两个接口，这里封装的是：
```Java
public boolean multiGet(String tableName, byte[] hashKey, List<byte[]> sortKeys, int maxFetchCount, int maxFetchSize, List<Pair<byte[], byte[]>> values) throws PException;
```
参见[Java客户端文档#multiGet](https://github.com/XiaoMi/pegasus/wiki/Java%E5%AE%A2%E6%88%B7%E7%AB%AF%E6%96%87%E6%A1%A3#multiget)
```scala
def multiGet[H, S](table: String, hashKey: H, sortKeys: Seq[S],
            maxFetchCount: Int = 100, maxFetchSize: Int = 1000000)
```
table：表名  
hashKey：通常传入`String`类型  
sortKeys：sortKey列表  
return：`convertMultiGetResult`类型