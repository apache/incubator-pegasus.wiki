# 原理
待补充

相关issue：[https://github.com/XiaoMi/pegasus/issues/59](https://github.com/XiaoMi/pegasus/issues/59)

# 接口

## C++客户端接口
待补充

## Redis适配接口
Pegasus使用redis代理支持的GEO接口时，在原理上跟redis不一样，而需要使用两个table来实现，一个table存储原始数据，另一个table存储geo的索引数据（以及完整的原始数据）。所以在数据量上，存在一份冗余；同时一些操作需要同时操作两张table，pegasus并不严格保证这些操作的原子性。

但在用户使用时，并不需要关心这些细节，只需像使用redis一样进行操作即可。

注意：用户通过SET操作时，longitude和latitude被编码在value中，使用pegasus的redis代理时，需提前跟pegasus团队沟通好编码的规则。

# 性能

测试环境：
* 集群：5个replica server节点
* 机型：```i2 | E5-2620v3 *2 | 8* 480G SSD(RAID 50) | 8* 16G```
* 测试数据：LBS的线上真实数据，约13亿条记录
* 测试接口：
  ```
  int search_radial(double lat_degrees,
                    double lng_degrees,
                    double radius_m,
                    int count,
                    SortType sort_type,
                    int timeout_milliseconds,
                    std::list<SearchResult> &result);
  ```
* 参数配置：
  * lat_degrees、lng_degrees：每次都选取北京五环内的随机点
  * radius_m：如下表第一列，单位米
  * count：-1，不限定结果数量
  * sort_type：不排序

测试结果：

半径(m) | P50延迟(ms) | P75延迟(ms) | P99延迟(ms) | P99.9延迟(ms)​ | 平均结果条数 | 单节点QPS
-- | -- | -- | -- | -- | -- | --
50 | 1.63071622 | 1.84607433 | 4.04545455 | 6.28 | 9.4608 | 740.287
100 | 1.76 | 2.33614794 | 5.4 | 6.45319149 | 38.0296 | 656.66
200 | 2.41017042 | 3.31062092 | 6.41781609 | 9.60588235 | 154.3682 | 536.624
300 | 3.30833333 | 4.21979167 | 9.4310559 | 18 | 350.9676 | 434.491
500 | 5.07763975 | 6.84964682 | 16.84931507 | 21.78082192 | 986.0826 | 347.231
1000 | 12.28164727 | 18.70972532 | 43.18181818 | 57.049698 | 3947.5294 | 204.23
2000 | 35.78666667 | 54.7300885 | 108.7331378 | 148.616578 | 15674.1198 | 98.7633

