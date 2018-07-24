目录
* [Benchmark on v1.8.0](#benchmark-on-v180)
  * [测试环境](#测试环境)
  * [测试结果](#测试结果)
* [Benchmark on v1.0.1](#benchmark-on-v101)
  * [测试环境](#测试环境-1)
  * [Benchmark with YCSB](#benchmark-with-ycsb)
     * [测试配置](#测试配置)
     * [Write](#write)
     * [Read](#read)
  * [Benchmark with pegasus_bench](#benchmark-with-pegasus_bench)
     * [测试配置](#测试配置-1)
     * [Write](#write-1)
     * [Read](#read-1)
  * [Benchmark with redis proxy](#benchmark-with-redis-proxy)
     * [测试配置](#测试配置-2)
     * [测试结果](#测试结果-1)
***

# Benchmark on v1.8.0

测试时间：2018/04/16

## 测试环境

机器配置：
* CPU：E5-2620v3 *2
* 内存​：128GB
* 存储：480G SSD *8
* 网卡：1Gb

集群配置：
* 节点数：5个replica server节点 (使用[v1.8.0](https://github.com/XiaoMi/pegasus/releases/tag/v1.8.0)版本)
* 测试表的Partition数：64个
* Load的数据总条数：3亿条
* 单条数据大小：320字节

## 测试结果

测试工具：[YCSB](https://github.com/xiaomi/pegasus-ycsb) (使用Pegasus Java Client)

读写请求的数据分布特征：zipfian，可以理解为遵守80/20原则的数据分布，即80%的访问都集中在20%的内容上。

测试结果：

| 测试Case | 读写比 | 运行时长 | 读QPS | 读Avg延迟 | 读P99延迟 | 写QPS | 写Avg延迟 | 写P99延迟  
| -------- | ---- | ------------- | ----- | -------- | --------- | ----- | -------- | -------- |  
| (1)数据加载: 3客户端*10线程 | 0:1 | 1.97 | - | - | - | 42332 | 707 | 2099
| (2)​读写同时: 3客户端*15线程 | ​1:3 | 1.35 | 15392 | 409 | 1836 | 46177 | 835 | 3409
|​ (3)读写同时: 3客户端*30线程 | ​30:1 | 0.27 | 289598 | 283 | 535 | 9653 | 647 | 1360
| (4)数据只读: 6客户端*100线程 | 1:0​ | ​0.18 | ​979715 | 600 | ​1635 | - | - | -

注：
* 运行时长单位：小时。
* QPS单位：条/秒。
* 延迟单位：微秒。

# Benchmark on v1.0.1

测试时间：2016/10

## 测试环境

机器配置：
* CPU：Intel(R) Xeon(R) CPU E5-2630 v2 @ 2.60GHz * 24
* SSD * 8 / SSD * 4
* Network ping 0.08 ms

## Benchmark with YCSB
使用YCSB进行测试，使用5个replica-server。

### 测试配置
Server端：
 * 部署5个replica-server

Client端：
 * 另外寻找一台服务（不要与replica-server混布，避免影响结果）
 * 使用YCSB进行测试，不断增加线程数，统计QPS、平均延时和P99延迟

说明：
 * 测试结果中延迟的时间单位都是微秒
 * 测试中使用的usertable的partition_count = 128，各partition的replica在所有节点上均衡分布

### Write
workloadw配置：
```
workload=com.yahoo.ycsb.workloads.CoreWorkload
 
fieldcount=1
fieldlength=1000
readallfields=true
 
readproportion=0
updateproportion=0
scanproportion=0
insertproportion=1
 
requestdistribution=zipfian
```
运行：
```
for T in 1 2 3 4 5 8 10 20 30 40 50 100
do
  N=$((1000*T*10))
  echo "Loading count=$N thread=$T ..."
  ./bin/ycsb load pegasus -s -P pegasus/workloadw -p recordcount=$N -p operationcount=$N -threads $T &>$outfile
done
```
结果：
  
| ThreadCount | QPS | AverageLatency | P99Latency  
| ----------- | --- | -------------- | ---------- |   
| 1 | 1020 | 961 | 1866 
| 2 | 2574 | 762 | 1405
| 3 | 3775 | 734 | 1292
| 4 | 5884 | 664 | 1543
| 5 | 7301 | 660 | 2123
| 8 | 11577 | 674 | 2507
| 10 | 12272 | 687 | 2601
| 20 | 21746 | 839 | 3033
| 30 | 28013 | 987 | 3533
| 40 | 30536 | 1239 | 4005
| 50 | 32381 | 1495 | 5231
| 100 | 43631 | 2234 | 19263

![ycsb write](https://github.com/XiaoMi/pegasus/blob/master/docs/benchmark/ycsb_write.png)

### Read
workloadw配置：
```
workload=com.yahoo.ycsb.workloads.CoreWorkload
 
fieldcount=1
fieldlength=1000
readallfields=true
 
readproportion=1
updateproportion=0
scanproportion=0
insertproportion=0
 
requestdistribution=zipfian
```
运行：
```
for T in 1 2 3 4 5 8 10 20 30 40 50 100
do
  N=$((1000*T*10))
  echo "Reading count=$N thread=$T ..."
  ./bin/ycsb run pegasus -s -P pegasus/workloadr -p recordcount=$N -p operationcount=$N -threads $T &>$outfile
done
```
结果：

| ThreadCount | QPS | AverageLatency | P99Latency  
| ----------- | --- | -------------- | ---------- |   
| 1 | 3016 | 319 | 580
| 2 | 7099 | 271 | 525
| 3 | 11441 | 249 | 488
| 4 | 15760 | 240 | 460
| 5 | 20008 | 234 | 436
| 8 | 32076 | 237 | 475
| 10 | 39698 | 240 | 474
| 20 | 42229 | 296 | 496
| 30 | 49966 | 353 | 770
| 40 | 76849 | 400 | 944
| 50 | 81940 | 442 | 1350
| 100 | 107422 | 714 | 2533

![ycsb read](https://github.com/XiaoMi/pegasus/blob/master/docs/benchmark/ycsb_read.png)

## Benchmark with pegasus_bench
使用pegasus自带的程序pegasus_bench进行测试，使用5个replica-server。

### 测试配置
Server端：
 * 部署5个replica-server

Client端：
 * 另外寻找一台服务（不要与replica-server混布，避免影响结果）
 * 使用YCSB进行测试，不断增加线程数，统计QPS、平均延时和P99延迟

说明：
 * 测试结果中延迟的时间单位都是微秒
 * 测试中使用的usertable的partition_count = 128，各partition的replica在所有节点上均衡分布
 * 表格中横坐标为Client进程数（Cn），纵坐标为每个Client启动的线程数（Tn）
 * Write目前测到的最大总QPS约为7.2w，单server约为1.4w；当单server QPS不超过1w时，P99延迟基本在20ms以内；当超过1w时，P99延迟明显增加
 * Read目前测到的最大总QPS约为60w，单server约为12w；当单server QPS不超过10w时，P99延迟基本在10ms以内；当超过10w时，P99延迟明显增加

### Write
QPS：

|    | T1 | T2 | T3 | T4 | T5 | T8 | T10 | T20 | T50 | T100
|----| -- | -- | -- | -- | -- | -- | --- | --- | --- | ----|
| C1 | 1165 | 2754 | 4973 | 6640 | 8683 | 13958 | 16342 | 26377 | 43091 | 48243
| C2 | 2671 | 6234 | 9916 | 13069 | 16338 | 23991 | 26912 | 41070 | 48153 | 53452
| C3 | 4195 | 9372 | 14389 | 18933 | 22600 | 31215 | 36175 | 45702 | 52343 | 60469
| C4 | 6357 | 13147 | 19049 | 23358 | 27071 | 35934 | 40670 | 46209 | 54692 | 64879
| C5 | 8250 | 15874 | 21164 | 27271 | 31904 | 40107 | 42527 | 48019 | 57070 | 67981
| C6 | 9959 | 19316 | 25424 | 30337 | 34859 | 42919 | 43428 | 49299 | 57458 | 67677
| C7 | 11854 | 21199 | 28184 | 33145 | 37186 | 43094 | 43169 | 49858 | 58025 | 70638
| C8 | 13636 | 23519 | 29758 | 35032 | 38392 | 43017 | 44920 | 51048 | 63772 |72079

![w1](https://github.com/XiaoMi/pegasus/blob/master/docs/benchmark/w1.png)

Average Latency：

|    | T1 | T2 | T3 | T4 | T5 | T8 | T10 | T20 | T50 | T100
| -- | -- | -- | -- | -- | -- | -- | --- | --- | --- | ---- |
| C1 | 857 | 726 | 576 | 596 | 570 | 570 | 610 | 756 | 1148 | 2036
| C2 | 750 | 607 | 588 | 606 | 609 | 661 | 742 | 978 | 2040 | 3623
| C3 | 714 | 643 | 622 | 628 | 652 | 756 | 823 | 1283 | 2865 | 4910
| C4 | 601 | 586 | 606 | 672 | 728 | 879 | 972 | 1714 | 3565 | 6054
| C5 | 499 | 561 | 665 | 711 | 766 | 994 | 1172 | 2089 | 4427 | 7607
| C6 | 504 | 577 | 679 | 768 | 852 | 1120 | 1373 | 2337 | 5150 | 9034
| C7 | 531 | 619 | 724 | 827 | 932 | 1278 | 1593 | 2809 | 6003 | 9864
| C8 | 525 | 648 | 785 | 901 | 1034 | 1477 | 1765 | 3129 | 6283 | 11116

![w2](https://github.com/XiaoMi/pegasus/blob/master/docs/benchmark/w2.png)

P99 Latency：

|    | T1 | T2 | T3 | T4 | T5 | T8 | T10 | T20 | T50 | T100
| -- | -- | -- | -- | -- | -- | -- | --- | --- | --- | ---- |
| C1 | 1182 | 978 | 1081 | 1669 | 898 | 1803 | 1974 | 2489 | 5753 | 21693
| C2 | 1200 | 896 | 1770 | 1867 | 1871 | 1969 | 2269 | 4183 | 24840 | 44711
| C3 | 1383 | 1390 | 1883 | 1950 | 1938 | 2351 | 2517 | 10283 | 38429 | 56745
| C4 | 921 | 1622 | 1904 | 2109 | 2230 | 2731 | 3689 | 18043 | 44852 | 54554
| C5 | 1040 | 1715 | 2261 | 2178 | 2332 | 3465 | 6004 | 22626 | 50918 | 51474
| C6 | 937 | 1847 | 2199 | 2351 | 2591 | 5150 | 9814 | 23915 | 45789 | 58885
| C7 | 1615 | 1976 | 2250 | 2462 | 2913 | 7437 | 13464 | 32384 | 46991 | 60806
| C8 | 1521 | 2071 | 2374 | 2648 | 3428 | 10361 | 16076 | 33538 | 40585 | 73729

![w3](https://github.com/XiaoMi/pegasus/blob/master/docs/benchmark/w3.png)

### Read
QPS:

|    | T1 | T2 | T3 | T4 | T5 | T8 | T10 | T20 | T50 | T100
| -- | -- | -- | -- | -- | -- | -- | --- | --- | --- | ---- |
| C1 | 3080 | 8504 | 12932 | 17486 | 22158 | 35000 | 42730 | 71424 | 107684 | 112854
| C2 | 6851 | 16984 | 28105 | 38501 | 48173 | 73649 | 88301 | 144967 | 206315 | 214418
| C3 | 13112 | 29652 | 46999 | 65486 | 81558 | 122238 | 145551 | 234302 | 343919 | 360208
| C4 | 19172 | 42570 | 67681 | 90586 | 111194 | 167392 | 198444 | 312510 | 444156 | 456256
| C5 | 27517 | 58820 | 90326 | 116467 | 140869 | 205292 | 241571 | 357016 | 471295 | 497736
| C6 | 34355 | 72770 | 106494 | 139576 | 167737 | 239899 | 276070 | 384002 | 485321 | 511688
| C7 | 42646 | 86382 | 126906 | 161300 | 192873 | 271395 | 307687 | 421992 | 523815 | 569339
| C8 | 48643 | 100807 | 143518 | 181829 | 215233 | 296356 | 329903 | 440846 | 543460 | 595371

![r1](https://github.com/XiaoMi/pegasus/blob/master/docs/benchmark/r1.png)

Average Latency:

|    | T1 | T2 | T3 | T4 | T5 | T8 | T10 | T20 | T50 | T100
| -- | -- | -- | -- | -- | -- | -- | --- | --- | --- | ---- |
| C1 | 324 | 235 | 230 | 227 | 224 | 227 | 233 | 279 | 463 | 884
| C2 | 293 | 235 | 212 | 208 | 207 | 217 | 227 | 279 | 502 | 963
| C3 | 216 | 187 | 168 | 166 | 164 | 173 | 182 | 225 | 367 | 684
| C4 | 196 | 174 | 167 | 164 | 168 | 180 | 191 | 255 | 490 | 991
| C5 | 176 | 153 | 153 | 159 | 168 | 190 | 205 | 294 | 684 | 1364
| C6 | 165 | 151 | 160 | 167 | 175 | 202 | 223 | 356 | 802 | 1600
| C7 | 167 | 151 | 158 | 169 | 176 | 206 | 225 | 339 | 715 | 1377
| C8 | 157 | 152 | 163 | 173 | 186 | 221 | 247 | 403 | 894 | 1734

![r2](https://github.com/XiaoMi/pegasus/blob/master/docs/benchmark/r2.png)

P99 Latency：

|    | T1 | T2 | T3 | T4 | T5 | T8 | T10 | T20 | T50 | T100
| -- | -- | -- | -- | -- | -- | -- | --- | --- | --- | ---- |
| C1 | 532 | 379 | 364 | 350 | 349 | 357 | 370 | 450 | 897 | 2080
| C2 | 467 | 376 | 342 | 335 | 336 | 345 | 349 | 457 | 1014 | 2379
| C3 | 377 | 299 | 282 | 277 | 272 | 281 | 292 | 428 | 764 | 1759
| C4 | 315 | 290 | 279 | 271 | 274 | 290 | 299 | 566 | 1188 | 3245
| C5 | 299 | 263 | 248 | 254 | 276 | 329 | 389 | 1112 | 6111 | 12323
| C6 | 283 | 248 | 262 | 271 | 290 | 383 | 500 | 1651 | 7398 | 13107
| C7 | 290 | 245 | 249 | 282 | 295 | 430 | 619 | 1541 | 6421 | 12944
| C8 | 249 | 246 | 267 | 290 | 326 | 538 | 793 | 2190 | 7886 | 13884

![r3](https://github.com/XiaoMi/pegasus/blob/master/docs/benchmark/r3.png)

## Benchmark with redis proxy
对pegasus redis proxy进行测试。

### 测试配置

 * Server端：3 replica server + 3 proxy（共用机器）
 * Client端：与Server不同的3台机器
 * 测试表的partition_count = 16，所有replica在3个replica server上均匀分布

### 测试结果
单replica server平均QPS（总QPS / 3）： 
 * set QPS 13000
 * get QPS 43814

延迟： 
 * set P99 13ms，P999 20ms，P9999 34ms
 * get P99 6ms，P999 14ms，P9999 40ms
