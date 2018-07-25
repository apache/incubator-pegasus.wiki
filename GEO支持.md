## 原理
待补充

相关issue：[https://github.com/XiaoMi/pegasus/issues/59](https://github.com/XiaoMi/pegasus/issues/59)

## Redis GEO接口支持

Pegasus使用redis代理支持的GEO接口时，在原理上跟redis不一样，而需要使用两个table来实现，一个table存储原始数据，另一个table存储geo的索引数据（以及完整的原始数据）。所以在数据量上，存在一份冗余；同时一些操作需要同时操作两张table，pegasus并不严格保证这些操作的原子性。

但在用户使用时，并不需要关心这些细节，只需像使用redis一样进行操作即可。

注意：用户通过SET操作时，longitude和latitude被编码在value中，使用pegasus的redis代理时，需提前跟pegasus团队沟通好编码的规则。
