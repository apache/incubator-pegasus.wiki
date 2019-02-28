Pegasus提供了Shell工具，用于查看集群相关信息，创建/删除表，操作数据等。

目录：
* [工具获取](#%E5%B7%A5%E5%85%B7%E8%8E%B7%E5%8F%96)
* [工具使用](#%E5%B7%A5%E5%85%B7%E4%BD%BF%E7%94%A8)
  * [基本命令](#%E5%9F%BA%E6%9C%AC%E5%91%BD%E4%BB%A4)
    * [help](#help)
    * [version](#version)
    * [exit](#exit)
  * [全局属性](#%E5%85%A8%E5%B1%80%E5%B1%9E%E6%80%A7)
    * [cc](#cc)
  * [节点管理](#%E8%8A%82%E7%82%B9%E7%AE%A1%E7%90%86)
  * [表管理](#%E8%A1%A8%E7%AE%A1%E7%90%86)
    * [ls](#ls)
  * [数据操作](#%E6%95%B0%E6%8D%AE%E6%93%8D%E4%BD%9C)
  * [负载均衡](#%E8%B4%9F%E8%BD%BD%E5%9D%87%E8%A1%A1)
  * [数据恢复](#%E6%95%B0%E6%8D%AE%E6%81%A2%E5%A4%8D)
  * [冷备份管理](#%E5%86%B7%E5%A4%87%E4%BB%BD%E7%AE%A1%E7%90%86)
  * [调试工具](#%E8%B0%83%E8%AF%95%E5%B7%A5%E5%85%B7)
***

# 工具获取
在成功[编译Pegasus](%E7%BC%96%E8%AF%91%E6%9E%84%E5%BB%BA)后，在pegasus目录下启动Shell工具：
```bash
./run.sh shell
```

也可以用pack工具打包Shell工具，方便在其他机器上使用：
```bash
./run.sh pack_tools
```
pack成功后，会在本地文件夹下生成```pegasus-tools-{version}-{platform}-{buildType}.tar.gz```文件。将该文件拷贝到目标机器上，解压后进入该文件夹，运行```./run.sh shell```就可以使用Shell工具，可以使用`-h`选项获取帮助：
```
$ ./run.sh shell -h
Options for subcommand 'shell':
   -h|--help            print the help info
   -c|--config <path>   config file path, default './config-shell.ini.{PID}'
   --cluster <str>      cluster meta lists, default '127.0.0.1:34601,127.0.0.1:34602,127.0.0.1:34603'
```
譬如访问某个特定集群：
```
./run.sh shell --cluster 127.0.0.1:34601,127.0.0.1:34602
```

# 工具使用

Shell工具采用子命令模式，进入子命令模式执行```help```后会显示帮助文档。（注：根据版本不同命令会有区别，以下为1.11.3版本）。对于每个子命令，也可以通过```-h```选项获取该子命令的帮助信息。

```
Usage:
        help                   
        version                
        cluster_info           
        app                    <app_name> [-d|--detailed] [-o|--output file_name]
        app_disk               <app_name> [-d|--detailed] [-o|--output file_name]
        ls                     [-a|-all] [-d|--detailed] [-j|--json_pretty]
                               [-o|--output file_name][-s|--status all|available|creating|dropping|dropped]
        nodes                  [-d|--detailed] [-j|--json_pretty] [-r|--resolve_ip]
                               [-u|--resource_usage][-o|--output file_name]
                               [-s|--status all|alive|unalive]
        create                 <app_name> [-p|--partition_count num] [-r|--replica_count num]
                               [-e|--envs k1=v1,k2=v2...]
        drop                   <app_name> [-r|--reserve_seconds num]
        recall                 <app_id> [new_app_name]
        set_meta_level         <stopped|blind|freezed|steady|lively>
        get_meta_level         
        balance                <-g|--gpid appid.pidx> <-p|--type move_pri|copy_pri|copy_sec>
                               <-f|--from from_address> <-t|--to to_address>
        propose                [-f|--force] <-g|--gpid appid.pidx>
                               <-p|--type ASSIGN_PRIMARY|ADD_SECONDARY|DOWNGRADE_TO_INACTIVE...>
                               <-t|--target node_to_exec_command> <-n|--node node_to_be_affected>
        use                    [app_name]
        cc                     [cluster_name]
        escape_all             [true|false]
        timeout                [time_in_ms]
        hash                   <hash_key> <sort_key>
        set                    <hash_key> <sort_key> <value> [ttl_in_seconds]
        multi_set              <hash_key> <sort_key> <value> [sort_key value...]
        get                    <hash_key> <sort_key>
        multi_get              <hash_key> [sort_key...]
        multi_get_range        <hash_key> <start_sort_key> <stop_sort_key>
                               [-a|--start_inclusive true|false] [-b|--stop_inclusive true|false]
                               [-s|--sort_key_filter_type anywhere|prefix|postfix]
                               [-y|--sort_key_filter_pattern str] [-n|--max_count num]
                               [-i|--no_value] [-r|--reverse]
        multi_get_sortkeys     <hash_key>
        del                    <hash_key> <sort_key>
        multi_del              <hash_key> <sort_key> [sort_key...]
        multi_del_range        <hash_key> <start_sort_key> <stop_sort_key>
                               [-a|--start_inclusive true|false] [-b|--stop_inclusive true|false]
                               [-s|--sort_key_filter_type anywhere|prefix|postfix]
                               [-y|--sort_key_filter_pattern str] [-o|--output file_name]
                               [-i|--silent]
        incr                   <hash_key> <sort_key> [increment]
        check_and_set          <hash_key> [-c|--check_sort_key str]
                               [-t|--check_type not_exist|not_exist_or_empty|exist|not_empty]
                               [match_anywhere|match_prefix|match_postfix]
                               [bytes_less|bytes_less_or_equal|bytes_equal|bytes_greater_or_equal|bytes_greater]
                               [int_less|int_less_or_equal|int_equal|int_greater_or_equal|int_greater]
                               [-o|--check_operand str] [-s|--set_sort_key str] [-v|--set_value str]
                               [-l|--set_value_ttl_seconds num] [-r|--return_check_value]
        check_and_mutate       <hash_key> [-c|--check_sort_key str]
                               [-t|--check_type not_exist|not_exist_or_empty|exist|not_empty]
                               [match_anywhere|match_prefix|match_postfix]
                               [bytes_less|bytes_less_or_equal|bytes_equal|bytes_greater_or_equal|bytes_greater]
                               [int_less|int_less_or_equal|int_equal|int_greater_or_equal|int_greater]
                               [-o|--check_operand str] [-r|--return_check_value]
        exist                  <hash_key> <sort_key>
        count                  <hash_key>
        ttl                    <hash_key> <sort_key>
        hash_scan              <hash_key> <start_sort_key> <stop_sort_key>
                               [-a|--start_inclusive true|false] [-b|--stop_inclusive true|false]
                               [-s|--sort_key_filter_type anywhere|prefix|postfix]
                               [-y|--sort_key_filter_pattern str] [-o|--output file_name]
                               [-z|--batch_size num] [-n|--max_count num] [-t|--timeout_ms num]
                               [-d|--detailed] [-i|--no_value]
        full_scan              [-h|--hash_key_filter_type anywhere|prefix|postfix]
                               [-x|--hash_key_filter_pattern str]
                               [-s|--sort_key_filter_type anywhere|prefix|postfix]
                               [-y|--sort_key_filter_pattern str] [-o|--output file_name]
                               [-z|--batch_size num] [-n|--max_count num] [-t|--timeout_ms num]
                               [-d|--detailed] [-i|--no_value] [-p|--partition num]
        copy_data              <-c|--target_cluster_name str> <-a|--target_app_name str>
                               [-p|--partition num] [-b|--max_batch_count num] [-t|--timeout_ms num]
                               [-h|--hash_key_filter_type anywhere|prefix|postfix]
                               [-x|--hash_key_filter_pattern str]
                               [-s|--sort_key_filter_type anywhere|prefix|postfix]
                               [-y|--sort_key_filter_pattern str]
                               [-v|--value_filter_type anywhere|prefix|postfix]
                               [-z|--value_filter_pattern str] [-n|--no_overwrite] [-i|--no_value]
                               [-g|--geo_data]
        clear_data             [-p|--partition num] [-b|--max_batch_count num] [-t|--timeout_ms num]
                               [-h|--hash_key_filter_type anywhere|prefix|postfix]
                               [-x|--hash_key_filter_pattern str]
                               [-s|--sort_key_filter_type anywhere|prefix|postfix]
                               [-y|--sort_key_filter_pattern str]
                               [-v|--value_filter_type anywhere|prefix|postfix]
                               [-z|--value_filter_pattern str] [-f|--force]
        count_data             [-p|--partition num] [-b|--max_batch_count num] [-t|--timeout_ms num]
                               [-h|--hash_key_filter_type anywhere|prefix|postfix]
                               [-x|--hash_key_filter_pattern str]
                               [-s|--sort_key_filter_type anywhere|prefix|postfix]
                               [-y|--sort_key_filter_pattern str]
                               [-v|--value_filter_type anywhere|prefix|postfix]
                               [-z|--value_filter_pattern str] [-d|--diff_hash_key] [-a|--stat_size]
                               [-n|--top_count num] [-r|--run_seconds num]
        remote_command         [-t all|meta-server|replica-server] [-l ip:port,ip:port...] <command>
                               [arguments...]
        server_info            [-t all|meta-server|replica-server] [-l ip:port,ip:port...]
        server_stat            [-t all|meta-server|replica-server] [-l ip:port,ip:port...]
        app_stat               [-a|--app_name str] [-q|--only_qps] [-u|--only_usage]
                               [-o|--output file_name]
        flush_log              [-t all|meta-server|replica-server] [-l ip:port,ip:port...]
        local_get              <db_path> <hash_key> <sort_key>
        sst_dump               [--command=check|scan|none|raw] <--file=data_dir_OR_sst_file>
                               [--from=user_key] [--to=user_key] [--read_num=num] [--show_properties]
        mlog_dump              <-i|--input log_dir> [-o|--output file_name] [-d|--detailed]
        recover                [-f|--node_list_file file_name] [-s|--node_list_str str]
                               [-w|--wait_seconds num] [-b|--skip_bad_nodes]
                               [-l|--skip_lost_partitions] [-o|--output file_name]
        add_backup_policy      <-p|--policy_name str> <-b|--backup_provider_type str>
                               <-a|--app_ids 1,2...> <-i|--backup_interval_seconds num>
                               <-s|--start_time hour:minute> <-c|--backup_history_cnt num>
        ls_backup_policy       
        query_backup_policy    <-p|--policy_name p1,p2...> [-b|--backup_info_cnt num]
        modify_backup_policy   <-p|--policy_name str> [-a|--add_app 1,2...] [-r|--remove_app 1,2...]
                               [-i|--backup_interval_seconds num] [-c|--backup_history_count num]
                               [-s|--start_time hour:minute]
        disable_backup_policy  <-p|--policy_name str>
        enable_backup_policy   <-p|--policy_name str>
        restore_app            <-c|--old_cluster_name str> <-p|--old_policy_name str>
                               <-a|--old_app_name str> <-i|--old_app_id id>
                               <-t|--timestamp/backup_id timestamp> <-b|--backup_provider_type str>
                               [-n|--new_app_name str] [-s|--skip_bad_partition]
        query_restore_status   <restore_app_id> [-d|--detailed]
        get_app_envs           
        set_app_envs           <key> <value> [key value...]
        del_app_envs           <key> [key...]
        clear_app_envs         [-a|--all] [-p|--prefix str]
        ddd_diagnose           [-g|--gpid appid|appid.pidx] [-d|--diagnose] [-a|--auto_diagnose]
                               [-s|--skip_prompt] [-o|--output file_name]
        exit              
```

由于子命令很多，为了方便使用，我们根据功能不同进行分类。

## 基本命令
| 子命令 | 功能 
| ----- | ---- | 
| help | 获取帮助信息
| version | 获取Shell工具的版本信息
| exit | 退出shell工具，等同于输入"Ctrl-C"或者"Ctrl-D"

### help
获取帮助信息。

### version
获取Shell工具的版本信息。

### exit
退出shell工具，等同于输入"Ctrl-C"或者"Ctrl-D"。

## 全局属性
| 子命令 | 功能 
| ----- | ---- | 
| cc | change cluster，改变当前使用的集群
| use | 指定当前使用的表，有的子命令在使用前需要先指定表，譬如数据操作类命令
| escape_all | 输出字节类数据时，选择将"所有字符"转换为十六进制编码还是仅将"不可见字符"转换为十六进制编码，默认为后者
| timeout | 数据操作的默认超时时间

### cc
change cluster，改变当前使用的集群。

用法：
```
USAGE:  cc                     [cluster_name]
```

说明：
* 指定的集群名必须在`src/shell/config.ini`配置文件的[pegasus.clusters]配置段中可以找到。
* 你可以在[pegasus.clusters]配置段中设置多个集群。

示例：
```
>>> cc my_cluster
```

## 节点管理
| 子命令 | 功能 
| ----- | ---- | 
| cluster_info | 获取集群基本信息
| nodes | 获取节点列表，可加```-d```选项获取各节点的负载情况
| server_info | 各节点的基本信息，主要是server版本、节点启动时间
| server_stat | 各节点的统计信息，包含一些关键的统计数据，譬如get和put操作的QPS和延迟、内存和存储使用情况
| remote_command | 向节点发送**远程命令**，以执行某些特殊操作
| flush_log | 向节点发送**远程命令**，将最近缓冲区中的日志数据刷出到日志文件中

## 表管理
| 子命令 | 功能 
| ----- | ---- | 
| ls | 获取所有表的列表，可加```-d```选项获取各表的健康状况，可加```-a```选项包含已删除表的信息
| app | 获取某个表的信息，可加```-d```选项获取详细信息，包括各partition的分布情况、健康状况
| app_disk | 获取某个表的存储信息，可加```-d```选项获取各partition的详细存储信息
| app_stat | 获取表的读写和存储统计信息，可加```-a```选项指定单个表，以获取该表各个partition的详细统计信息
| create | 创建表，可加```-p```和```-r```选项指定分片数和副本数，要求分片数是2的指数倍，推荐副本数为3
| drop | 删除表，参见[使用drop命令删除表](Table软删除#使用drop命令删除表)
| recall | 恢复已删除的表，参见[使用recall命令恢复表](Table软删除#使用recall命令恢复表)
| get_app_envs | 获取表的环境变量，参见[Table环境变量#get_app_envs](Table环境变量#get_app_envs)
| set_app_envs | 设置表的环境变量，参见[Table环境变量#set_app_envs](Table环境变量#set_app_envs)
| del_app_envs | 删除表的环境变量，参见[Table环境变量#del_app_envs](Table环境变量#del_app_envs)
| clear_app_envs | 清理表的环境变量，参见[Table环境变量#clear_app_envs](Table环境变量#clear_app_envs)

### ls
获取所有表的列表。

用法：
```
USAGE:  ls                     [-a|-all] [-d|--detailed] [-j|--json_pretty]
                               [-o|--output file_name][-s|--status all|available|creating|dropping|dropped]
```

说明：
* `-a`选项：如果指定，则显示包括已被删除的所有表。
* `-d`选项：如果指定，则显示各个表的详细信息，主要是partition的健康状况。
* `-j`选项：如果指定，则以json格式显示结果。
* `-o`选项：如果指定，则将结果输出到参数所指定的文件中。
* `-s`选项：如果指定，则只显示符合参数所指定的状态的表。

示例：
```
>>> ls -d -j -o ls.txt
```

## 数据操作
| 子命令 | 功能 
| ----- | ---- | 
| set | 设置单条数据
| multi_set | 设置同一HashKey下的多条数据
| get | 获取单条数据
| multi_get | 通过指定多个SortKey，获取同一HashKey下的多条数据
| multi_get_range | 通过指定SortKey的查询范围和过滤条件，获取同一HashKey下的多条数据
| multi_get_sortkeys | 获取同一HashKey下的所有SortKey
| del | 删除单条数据
| multi_del | 通过指定多个SortKey，删除同一HashKey下的多条数据
| multi_del_range | 通过指定SortKey的查询范围和过滤条件，删除同一HashKey下的多条数据
| incr | [原子增减操作](单行原子操作#原子增减)
| check_and_set | [原子CAS操作](单行原子操作#cas操作)
| check_and_mutate | [原子CAS扩展版本](Java客户端文档#checkAndMutate)
| exist | 查询某条数据是否存在
| count | 获取同一HashKey下的SortKey的个数
| ttl | 查询某条数据的TTL（Time To Live）时间，返回剩余的live时间，单位为秒；返回Infinite表示没有TTL限制
| hash | 计算键值的哈希值
| hash_scan | 逐条扫描同一HashKey下的数据，可指定SortKey的查询范围和过滤条件，结果按照SortKey排序
| full_scan | 对表进行全扫描，可指定HashKey和SortKey的查询范围和过滤条件，同一HashKey的结果按照SortKey排序，HashKey之间无顺序保证
| copy_data | 将一个表的数据逐条插入到另外一个表，源表通过```use```命令指定，目标表通过```-c```和```-a```命令执行，目标表可以在另外一个集群，详细用法参见[Table迁移](Table迁移#copy_data迁移)
| clear_data | 将一个表的数据逐条删除，实际上就是先扫描数据，然后对每一条数据执行删除操作
| count_data | 统计一个表的数据条数，可加```-z```选项统计数据大小

## 负载均衡
| 子命令 | 功能 
| ----- | ---- | 
| set_meta_level | 设置集群的负载均衡级别，包括stopped、blind、freezed、steady、lively。集群默认为steady，表示不进行自动负载均衡；设置为lively可以开启自动负载均衡。
| get_meta_level | 获取集群的负载均衡级别
| propose | 发送partition操作，包括ASSIGN_PRIMARY、ADD_SECONDARY、DOWNGRADE_TO_INACTIVE等
| balance | 发送balance操作，包括move_pri、copy_pri、copy_sec等

关于负载均衡的详细文档，请参考[负载均衡](负载均衡)。

## 数据恢复
| 子命令 | 功能 
| ----- | ---- | 
| recover | 启动数据恢复流程，通过向ReplicaServer收集和学习，重新构建Zookeeper上的元数据信息
| ddd_diagnose | 诊断三个dead分区

关于元数据恢复的详细文档，请参考[元数据恢复](元数据恢复)和[诊断与恢复](诊断与恢复)。

## 冷备份管理
| 子命令 | 功能 
| ----- | ---- | 
| add_backup_policy | 增加冷备份策略
| ls_backup_policy | 查询冷备份策略
| modify_backup_policy | 修改冷备份策略
| disable_backup_policy | 禁用冷备份策略
| enable_backup_policy | 启用冷备份策略
| restore_app | 从冷备份中恢复表
| query_backup_policy | 查询备份策略和上次备份信息
| query_restore_status | 查询冷备份恢复进度

关于冷备份的详细文档，请参考[冷备份](冷备份)。

## 调试工具
| 子命令 | 功能 
| ----- | ---- | 
| sst_dump | 使用RocksDB的```sst_dump```工具，将rocksdb的二进制sstable数据转换为可读的文本数据
| mlog_dump | 将Pegasus的二进制commit log数据转换为可读的文本数据
| local_get | 从本地数据库获取值(原来的调试工具)
