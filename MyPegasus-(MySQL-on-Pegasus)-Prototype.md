# 概要

MySQL on Pegasus prototype是在Facebook的开源项目[MyRocks](https://github.com/facebook/mysql-5.6)的基础上，将Pegasus添加为MySQL的一个新的存储引擎，主要需要解决的问题有：数据存储格式，元数据管理方式，存储层接口，事务以及可用性。

[Quick Start](https://github.com/XiaoMi/pegasus/wiki/MyPegasus-Quick-Start)

前期目标是完成ongoing + TBD:p1/p2。

# 设计实现

## 编译构建，pegasus storage engine plugin

- 引入pegasus c++ client lib - DONE
  - build pegasus - ?
  - package from pegasus - ?
- 注册dynamic plugin - DONE
- 注册static plugin - TBD:p4

## Init/start/stop db - TBD:p4

- 目前依赖MyRocks

## 数据存储，key-value format

- ### Primary key - DONE

  - 目前仅支持0-2个列作为主键

| 定义                 | Hashkey                | Sortkey     | Value                  | Comments                                                     |
| -------------------- | ---------------------- | ----------- | ---------------------- | :----------------------------------------------------------- |
| primary key (c1)     | c1 - packed            | 空          | rest of cols - encoded | N/A                                                          |
| primary key (c1, c2) | c1 - packed            | c2 - packed | rest of cols - encoded | c1 and c2 will be packed together, hashkey will be first part of it based on c1 packed length, sortkey will be the left part. |
| primary key (n/a)    | hidden pk val - packed | 空          | all cols - encoded     | hidden pk val is stored in a 'system' app in pegasus, one entry for each hidden pk table, and the value is increased by each insert, which is implemented by pegasus incr interface. |

- ### Secondary key - TBD:p3

  - [sk]-[pk-sk]-[]

- ### 多列主键/二级索引 - TBD:p3

- ### 倒序索引 - TBD:p3

## 元数据管理，data dict

- ### V1 - DONE

  - 表定义.frm文件由MySQL实例管理 (需要主从同步)
  - Rdb_ddl_manager: array{Rdb_table_def: array{Rdb_key_def}} 存储在每个MyRocks实例的rocksdb引擎中 (需要主从同步)

- ### V2 - TBD:p3

  - 表定义.frm文件由MySQL实例管理 (需要主从同步)
  - Rdb_ddl_manager: array{Rdb_table_def: array{Rdb_key_def}} 存储在MyPegasus的pegasus引擎中 (高可用由pegasus多副本保证，不需要主从同步)

## 存储层接口，ha_pegasus interface

- ### CREATE TABLE/DROP TABLE

  - create/drop table in myrocks + create/drop app in pegasus manually - DONE
    - create hidden_pk_val/stats app in pegasus manually
    - maintain hidden pk value and stats
  - create/drop app in pegasus by create/drop stmt - TBD:p2
    - create hidden_pk_val app in pegasus during db init
    - 引入pegasus ddl client lib
    - 实现原子操作

- ### INSERT

  - write_row->update_write_row->update_apps->update_pk_app with a new row - DONE
    - `6min+ 100w条, myrocks 9min+ 1w条`
  - multi-insert - TBD:p3

- ### UPDATE - TBD:p1

  - write_row->update_write_row->update_apps->update_pk_app after fetching out an old row

- ### DELETE - TBD:p1

  - delete_all_rows
  - delete_row

- ### SELECT

  - table scan
    - rnd_* - DONE
    - performance test
      - `select * from card_p; 15s+ 100w条`
      - `select * from card_p limit 10000; 200ms+ 1w条`
      - `select * from card_r; 30ms+ 1w条`
    - parallel scan - TBD:p2
  - index access
    - pegasus interface support - [pegasus scanner behavior](https://github.com/mentoswang/pegasus/wiki/Pegasus-Scanner)
      - unordered_range_scanners - DONE
      - sorted_scanner - DONE
      - reverse scanner - DONE
      - prefix/postfix filter - TBD:p3
    - performace test
      - index full
        - `select count(*) from card_p; 20s+ count 100w条`
      - index rang
        - `select * from card_p where card_id <= 10000; 300ms+ 1w/100w条`
        - `select * from card_r where card_id <= 10000; 30ms+ 1w/1w条`
        - `select count(*) from card_p where card_id <= 10000; 200ms+ 1w/100w条`
        - `select count(*) from card_r where card_id <= 10000; 30ms+ 1w/1w条`
      - index const
        - `select * from card_p where card_id = 99999; <10ms within 100w条`

  ```c++
  enum ha_rkey_function {
    HA_READ_KEY_EXACT,              /* Find first record else error */ - DONE
    HA_READ_KEY_OR_NEXT,            /* Record or next record */ - DONE
    HA_READ_KEY_OR_PREV,            /* Record or previous */
    HA_READ_AFTER_KEY,              /* Find next rec. after key-record */ - DONE
    HA_READ_BEFORE_KEY,             /* Find next rec. before key-record */ - DONE
    HA_READ_PREFIX,                 /* Key which as same prefix */
    HA_READ_PREFIX_LAST,            /* Last key with the same prefix */ - ongoing
    HA_READ_PREFIX_LAST_OR_PREV,    /* Last or prev key with the same prefix */ - ongoing
    HA_READ_MBR_CONTAIN,            /* Minimum Bounding Rectangle contains */
    HA_READ_MBR_INTERSECT,          /* Minimum Bounding Rectangle intersect */
    HA_READ_MBR_WITHIN,             /* Minimum Bounding Rectangle within */
    HA_READ_MBR_DISJOINT,           /* Minimum Bounding Rectangle disjoint */
    HA_READ_MBR_EQUAL               /* Minimum Bounding Rectangle equal */
  };
  ```

  ```c++
  /* bits in index_flags(index_number) for what you can do with index */
  #define HA_READ_NEXT            1       /* TODO really use this flag */
  #define HA_READ_PREV            2       /* supports ::index_prev */ - ongoing
  #define HA_READ_ORDER           4       /* index_next/prev follow sort order */ - ongoing
  #define HA_READ_RANGE           8       /* can find all records in a range */ - ongoing
  #define HA_KEYREAD_ONLY         64	/* Support HA_EXTRA_KEYREAD */ - TBD:p3
  #define HA_DO_INDEX_COND_PUSHDOWN  256 /* Supports Index Condition Pushdown */ - TBD:p3
  ```

  - pegasus scanner cache - TBD:p3

- ### Stats collection/usage

  - ### V1 - store stats entries for each table/index/app in pegasus (similar with hidden pk val)

    - init to 0 when create table - DONE
    - update to collected values after full scan - DONE
    - get stats when info table - DONE
    - delete stats when drop table - DONE
    - update when update/insert to table - TBD:p3
    - stats:
      - row count - DONE
      - data size - DONE
      - key card - TBD:p3

  - ### V2 - more accurate and efficient - TBD:p3

  - ### CBO related - TBD:p3

    - index scan cost > table scan cost
    - Index range stats/cost

- ### Bulk load - TBD:p3

## 主从同步，binlog & semi-sync - TBD:p4

- 集群构建
- ddl同步：.frm + data dict
- stats同步

## 事务 - TBD:p5

- ### 单机事务

  - 基于rocksdb::TransactionDB

- ### 全局事务

  - XA事务：全局时钟，基于时钟的MVCC

## 运维诊断 - ongoing

- error handling
- logging

## 测试

- Pegasus interface UT - DONE
- MySQL/MyRocks/MyPegasus UT - ongoing
- TPCH - TBD:p1
  - data
  - function test query
  - performance test query
- 测试环境 - TBD:p2
- 对比测试 - TBD:p2
  - tidb
  - kudu - ?