目录
* [功能目标](#功能目标)
* [操作命令](#操作命令)
  * [get_app_envs](#get_app_envs)
  * [set_app_envs](#set_app_envs)
  * [del_app_envs](#del_app_envs)
  * [clear_app_envs](#clear_app_envs)
***

# 功能目标

为了对Table的一些行为进行控制，Pegasus提供了Table环境变量，又称之为`app envs`。

Table环境变量以kv-map的形式存储在Table的元数据`app_info`中，并持久化到Zookeeper上。通过shell的`ls`命令查看表信息，最后一列`envs_count`记录Table环境变量的kv对个数：
```
>>> ls
app_id    status              app_name            app_type            partition_count     replica_count       is_stateful         drop_expire_time    envs_count          
1         AVAILABLE           temp                pegasus             8                   3                   true                -                   0     
```

如果要查看具体的Table环境变量，则需要使用[get_app_envs](#get_app_envs)命令。

Table环境变量具有如下特性：
* 作为Table的元数据持久化到Zookeeper上。
* 可以通过命令动态修改，修改成功后会立即更新到Zookeeper上。
* 通过meta server和replica server的定期同步消息`config_sync`同步给各个replica生效。由于是定期同步，所以环境变量更新后不会立即生效，而是有一个同步过程，这个过程的时间依赖于配置文件`config_sync_interval_ms`的值，默认是30秒。

目前通过Table环境变量支持的功能包括：
* [Manual-Compact功能](Manual-Compact功能)
* [Usage-Scenario功能](Usage-Scenario功能)

# 操作命令
## get_app_envs
## set_app_envs
## del_app_envs
## clear_app_envs
