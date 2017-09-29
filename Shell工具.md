Pegasus提供了Shell工具，用于查看集群相关信息，创建/删除表，操作数据等。
# 工具获取
## Java客户端工具
```
wget http://nexus.d.xiaomi.net/nexus/service/local/repositories/releases/content/com/xiaomi/infra/pegasus-client/1.5.2-for-thrift-0.5/pegasus-client-1.5.2-for-thrift-0.5-bin.tar.gz
tar xfz pegasus-client-1.5.2-for-thrift-0.5-bin.tar.gz
cd pegasus-client-1.5.2-for-thrift-0.5-bin
 
## 修改 pegasus.properties 文件，以设置合适的 meta_servers 地址列表，然后运行：
./PegasusCli
```
## C++ Shell工具
```
wget http://tank.d.xiaomi.net/packages/pegasus/5058b785ea33a34ff1d22a03abe4e2e724ce5134-20170516-113724/pegasus-tools-1.5.5-5058b78-centos-release.tar.gz
tar xfz pegasus-tools-1.5.5-5058b78-centos-release.tar.gz
cd pegasus-tools-1.5.5-5058b78-centos-release
 
## 运行以下命令进入shell命令行，需指定cluster的meta地址列表。
## 譬如  ./run.sh shell --cluster "10.118.48.28:31601,10.118.48.29:31601"
./run.sh shell --cluster ${cluster-meta-list}
 
## 或者利用-n参数传入集群名字，也可以访问指定的cluster
## 如 ./run.sh shell -n c3tst-push.
./run.sh shell -n ${cluster-name}
## 如果服务器上安装并配置了minos, shell会根据${MINOS_CONFIG_FILE}这一环境变量去寻找对应的集群配置。如果查找失败，shell会从配置文件的[uri-resolver://${cluster-name}]的配置项下解析cluster的meta列表
```
# 工具使用
Shell工具采用子命令模式，进入子命令模式后会显示帮助文档：
```
Usage:
        version:            version
        cluster_info:       cluster_info
        app:                app <app_name> [-d|--detailed] [-o|--output <out_file>]
        app_disk:           app_disk <app_name> [-d|--detailed] [-o|--output <out_file>]
        ls:                 ls [-a|-all] [-d|--detailed] [-s|--status <all|available|creating|dropping|dropped>] [-o|--output FILE_PATH]
        nodes:              nodes [-d|--detailed] [-s|--status <all|alive|unalive>] [-o|--output FILE_PATH]
        create:             create app_name [--partition_count|-p NUMBER] [--replica_count|-r NUMBER]
        drop:               drop app_name
        recall:             recall <app_id> [new_app_name]
        set_meta_level:     set_meta_level <stopped | blind | freezed | steady | lively>
        get_meta_level:     get_meta_level
        balance:            balance -g|--gpid <appid.pidx> -p|--type <move_pri|copy_pri|copy_sec> -f|--from <from_address> -t|--to <to_address>
        use:                use [app_name]
        hash:               hash <hash_key> <sort_key>
        set:                set <hash_key> <sort_key> <value> [ttl_in_seconds]
        multi_set:          multi_set <hash_key> <sort_key> <value> [sort_key value...]
        get:                get <hash_key> <sort_key>
        multi_get:          multi_get <hash_key> [sort_key...]
        multi_get_sortkeys: multi_get_sortkeys <hash_key>
        del:                del <hash_key> <sort_key>
        multi_del:          multi_del <hash_key> <sort_key> [sort_key...]
        exist:              exist <hash_key> <sort_key>
        count:              count <hash_key>
        ttl:                ttl <hash_key> <sort_key>
        scan:               scan <hash_key> [start_sort_key] [stop_sort_key] [-d|--detailed] [-n|--count <max_kv_count>]
        scan_all:           scan_all -d|--detailed [-n|--count max_kv_count] [-o|--output FILE_NAME]
        copy_data:          copy_data -c|--target_cluster_name <str> -a|--target_app_name <str> [-s|--max_split_count <num>] [-b|--max_batch_count <num>] [-t|--timeout_ms <num>]
        clear_data:         clear_data [-f|--force] [-s|--max_split_count <num>] [-b|--max_batch_count <num>] [-t|--timeout_ms <num>]
        count_data:         count_data [-s|--max_split_count <num>] [-b|--max_batch_count <num>] [-t|--timeout_ms <num>]
        remote_command:     remote_command [-t all|meta-server|replica-server] [-l ip:port,ip:port,...,ip:port] command [arguments...]
        server_info:        server_info [-t all|meta-server|replica-server] [-l ip:port,ip:port,...,ip:port]
        server_stat:        server_stat [-t all|meta-server|replica-server] [-l ip:port,ip:port,...,ip:port]
        app_stat:           app_stat [-a|--app_name <str>] [-o|--output <out_file>]
        flush_log:          flush_log [-t all|meta-server|replica-server] [-l ip:port,ip:port,...,ip:port]
        local_get:          local_get <db_path> <hash_key> <sort_key>
        sst_dump:           sst_dump [--command=check|scan|none|raw] --file=data_dir_OR_sst_file [--from=<user_key>] [--to=<user_key>] [--read_num=NUM] [--show_properties]
        mlog_dump:          mlog_dump -i|--input log_dir [-o|--output file_name] [-d|--detailed]
        recover:            recover [-f|--node_list_file file_name] [-s|--node_list_str node_str] [-w|--wait_seconds seconds] [-b|--skip_bad_nodes] [-l|--skip_lost_partitions]
        exit:               exit
```

## 集群信息
## 节点信息
## 列举表
## 创建表
## 删除表
## 查询表
## 操作数据
## Replica迁移
## 表统计
