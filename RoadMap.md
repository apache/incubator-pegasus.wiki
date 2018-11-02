* Pegasus KV
  * 特性开发
    * Geo功能支持：[已完成](https://github.com/XiaoMi/pegasus/issues/59)
    * 单行事务
      * incr：[已完成](https://github.com/XiaoMi/pegasus/pull/112)
      * check_and_set：[已完成](https://github.com/XiaoMi/pegasus/pull/122)
      * check_and_mutate：[已完成](https://github.com/XiaoMi/pegasus/issues/161)
    * Partition Split：[进行中](https://github.com/XiaoMi/rdsn/issues/69)
    * 跨机房热备：[进行中](https://github.com/XiaoMi/rdsn/pull/118)
    * 安全认证
      * 身份认证：[进行中](https://github.com/xiaomi/pegasus/issues/166)
      * 权限控制
      * 操作审计
    * 稳定性改进
      * DDD（三备份Dead状态）诊断功能：[已完成](https://github.com/XiaoMi/rdsn/issues/80)
      * 负载均衡改进：SSD盘分布均衡、机架感知、LoadBalance成功标记
    * 多租户
      * Server端流控
      * Quota限制 
  * 性能优化
    * 支持不同备份级别：[进行中](https://github.com/XiaoMi/pegasus/issues/207)
    * 移除shared log
    * 替换PacificA协议为Raft
    * batch write优化
    * block queue优化
    * rocksdb调优
    * 写放大优化(WiscKey&HashKV)
    * 锁使用分析与优化
    * learn过程优化
  * 重构化简
    * [进行中](https://github.com/XiaoMi/rdsn/issues/141)
  * 文档建设
    * Wiki建设：[主要部分已完成](https://github.com/XiaoMi/pegasus/wiki)
    * 技术文章
    * 技术分享
      * 融合云技术分享(2018/10/31)：已完成
      * 字节跳动技术交流
      * 滴滴技术交流
  * 分布式部署与运维
    * docker support：[进行中](https://github.com/XiaoMi/pegasus/issues/140)
    * cloud deploy
  * 可视化监控
    * Web Monitor：[进行中](https://github.com/XiaoMi/rdsn/issues/130)
    * 支持open-falcon
    * 支持prometheus
  * ETL工具
    * 完善DataX工具：[考虑中](https://github.com/XiaoMi/pegasus/issues/144)
    * 数据快速批量导入：[考虑中](https://github.com/XiaoMi/pegasus/issues/139)
  * 业务申请与运维的自动化
    * 测试集群上线公司内部融合云：已完成
    * 运维事务交给SER：机器初始化、集群部署、集群升级、扩容缩容
  * 参加会议与发表论文
    * VLDB 2018：已参会
  * 新硬件探索
    * 与MemVerge的KV团队交流合作
  * 申请Apache项目

* New SQL
  * 跨行事务
  * SQL支持
    * MyPegasus(MySQL on Pegasus)
