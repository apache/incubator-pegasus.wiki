[DataX](https://github.com/alibaba/DataX)是阿里巴巴开源的异构数据源离线同步工具，致力于实现包括关系型数据库(MySQL、Oracle等)、HDFS、Hive、ODPS、HBase、FTP等各种异构数据源之间稳定高效的数据同步功能。

我们为DataX开发了Pegasus插件，以实现从其他异构数据源离线同步数据到Pegasus，但是目前还只支持从其他数据源导入到Pegasus，还不支持从Pegasus导出到其他数据源。使用方式请参考[DataX Writer 插件文档](https://github.com/XiaoMi/pegasus-datax/blob/master/pegasuswriter/doc/pegasuswriter.md)。