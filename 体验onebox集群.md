# 什么是onebox集群

有一句话叫做千言万语不如一个行动。初次接触Pegasus，我知道你最想了解的是这个集群运行起来是什么样子的。然而你手上未必有那么多机器，毕竟这是一个分布式系统。好在我们提供了onebox集群，让你在一台机器上就能体验Pegasus的集群式服务。

onebox集群在启动时实际上做了这些事情：
* 启动Zookeeper：从远程下载zookeeper安装包，安装在本地的隐藏文件夹下，然后启动本地Zookeeper服务，端口为22181。
* 启动3个MetaServer和3个ReplicaServer：MetaServer的端口分别为34601,34602,34603；ReplicaServer的端口分别为34801,34802,34803。
* 集群启动后会默认创建一个temp表。

你可以用onebox集群感受下Pegasus如何工作的，用shell工具读写点数据，用bench工具跑跑测试（当然别指望onebox的性能有多好），也可以通过看日志了解其实现上的一些细节，或者在集群上折腾各种实验。

# 怎么体验

在启动onebox集群之前，你需要先编译Pegasus，请参考[编译构建](%E7%BC%96%E8%AF%91%E6%9E%84%E5%BB%BA)。

启动onebox集群：
```
./run.sh start_onebox
```

查看onebox集群：
```
./run.sh list_onebox
```
如果你能看到3个MetaServer和3个ReplicaServer进程，那么恭喜你，启动成功了。否则就到onebox/文件夹下的查看对应的日志和core文件，然后给我们发pull request报告错误吧。譬如replica@1进程不在了，那么就到onebox/replica1下面找core文件（前提是允许产生core文件），到onebox/replica1/data/log/下面找日志文件。

停止onebox集群：
```
./run.sh stop_onebox
```
停止之后你还可以使用start_onebox重启。

清理onebox集群：
```
./run.sh clear_onebox
```

你还可以停掉其中的某一个进程，用法参考：
```
./run.sh stop_onebox_instance --help
```

用shell工具来查看和管理集群：
```
./run.sh shell
```
关于shell工具的用法，请参考[Shell工具](https://github.com/XiaoMi/pegasus/wiki/Shell%E5%B7%A5%E5%85%B7)。
