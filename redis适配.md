## 提供服务形式

跟redis服务一样，以``host:port``形式提供，如果服务压力大，可以提供多个``host:port``来避免单点压力过大造成瓶颈。

## APIs

以下接口说明都兼容redis原生命令，但支持的参数可能少于redis命令，以下接口说明中都给出了目前Pegasus代理所支持的所有参数，未给出的目前不支持。

### SET

key对应到Pegasus中的hashkey，Pegasus中的sortkey被设置为空串``""``。

```
SET key value [EX seconds]
```

### GET

```
GET key
```

### DEL

```
DEL key
```

### SETEX

```
SETEX key seconds value
```

### TTL

```
TTL key
```

### PTTL

```
PTTL key
```

### GEODIST

[GEO接口的实现原理](https://github.com/XiaoMi/pegasus/wiki/GEO%E6%94%AF%E6%8C%81)

```
GEODIST key member1 member2 [unit]
```

注意：在redis中，``GEO*``操作的数据是通过``GEOADD key longitude latitude member``添加到数据库中的，这时``key``是一个namespace的概念，而不是``SET``操作时的``key``，而通过代理``SET``操作时的``key``对应于这里``member``，这里的``key``则只能是``""``。具体参考后面的示例。

### GEORADIUS

```
GEORADIUS key longitude latitude radius m|km|ft|mi [WITHCOORD][WITHDIST] [WITHHASH][COUNT count] [ASC|DESC]
```

注意：  
1. 同上，这里的``key``只能是``""``，而这里``member``对应于``SET``操作时的``key``。  
2. 我们对redis的``WITHHASH``参数进行了修改，使用它将会返回该member的value。

### GEORADIUSBYMEMBER

```
GEORADIUSBYMEMBER key member radius m|km|ft|mi [WITHCOORD][WITHDIST] [WITHHASH][COUNT count] [ASC|DESC]
```

注意：  
1. 同上，这里的``key``只能是``""``，而这里``member``对应于``SET``操作时的``key``。  
2. 我们对redis的``WITHHASH``参数进行了修改，使用它将会返回该member的value。

## 示例

```
> SET 1cc0001000010290050356f "1cc0001000010290050356f|2018-06-10 23:59:59|2018-06-11 13:00:00|wx5j5ff05|116.886447|40.269031|4.863045|20.563248|0|-1"

> SET 2cc0001000010290050356f "2cc0001000010290050356f|2018-06-10 23:59:59|2018-06-11 13:00:00|wx5j5ff05|115.886447|41.269031|4.863045|20.563248|0|-1"

> GEORADIUS "" 116.889137 40.261774 1000 m COUNT 100 ASC WITHDIST WITHCOORD    # key为""

> GEORADIUSBYMEMBER "" 1cc0001000010290050356f 1000 m WITHCOORD WITHDIST    # key为"", member为SET的key

> GEODIST "" 1cc0001000010290050356f 2cc0001000010290050356f m    # key为"", member为SET的key
```