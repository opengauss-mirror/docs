---
description: 本文介绍 openGauss 使用SQL函数接口进行逻辑解码 的相关内容，涵盖 前提条件、操作步骤 等内容。
keywords: [openGauss, 使用SQL函数接口进行逻辑解码, 数据库运维, 前提条件, 操作步骤]
---

# 使用SQL函数接口进行逻辑解码

openGauss可以通过调用SQL函数，进行创建、删除、推进逻辑复制槽，获取解码后的事务日志。

## 前提条件<a name="zh-cn_topic_0237121453_section1288315272236"></a>

- 逻辑日志目前从主机节点中抽取，默认关闭SSL连接，如果进行逻辑复制，需要先配置GUC参数[ssl](../database_reference/security_and_authentication_postgresql_conf.md#zh-cn_topic_0237124696_zh-cn_topic_0059778664_s8c4647db116f44c4b9ce3dceee3d6ffa)=on。

    >[!NOTE]说明
    >
    >为避免安全风险，请保证启用SSL连接。

- 设置GUC参数[wal\_level](../database_reference/settings.md#zh-cn_topic_0283137354_zh-cn_topic_0237124707_zh-cn_topic_0059778393_s2c76f5957066407a959191148f2c780f)=logical。

- 设置GUC参数[max\_replication\_slots](../database_reference/sending_server.md#zh-cn_topic_0283137693_section7322161612568)\>每个节点所需的（物理流复制槽数+逻辑复制槽数）。

    物理流复制槽提供了一种自动化的方法来确保主节点在所有备节点或从备节点收到xlog之前，xlog不会被移除。也就是说物理流复制槽用于支撑主备节点HA。数据库所需要的物理流复制槽数为：备节点加从备的和与主节点之间的比例。例如，假设数据库的高可用方案为1主、1备、1从备，则所需物理流复制槽数为2。

    关于逻辑复制槽数，请按如下规则考虑。

    - 一个逻辑复制槽只能解码一个Database的修改，如果需要解码多个Database，则需要创建多个逻辑复制槽。
    - 如果需要多路逻辑复制同步给多个目标数据库，在源端数据库需要创建多个逻辑复制槽，每个逻辑复制槽对应一条逻辑复制链路。

- 仅限初始用户和拥有REPLICATION权限的用户进行操作。三权分立关闭时数据库管理员可进行逻辑复制操作，三权分立开启时不允许数据库管理员进行逻辑复制操作。

- 目前默认不支持主备从部署模式。

## 操作步骤<a name="zh-cn_topic_0237121453_section14821441121619"></a>

1. 以数据库安装用户登录openGauss数据库主节点。
2. 使用如下命令通过连接默认数据库postgres。

    ```
    gsql -d postgres -p 16000 -r
    ```

    其中，16000为数据库端口号，用户可根据实际情况替换。

3. 创建名称为slot1的逻辑复制槽。

    ```
    openGauss=# SELECT * FROM pg_create_logical_replication_slot('slot1', 'mppdb_decoding');
    slotname | xlog_position
    ----------+---------------
    slot1    | 0/601C150
    (1 row)
    ```

4. 在数据库中创建表t，并向表t中插入数据。

    ```
    openGauss=# CREATE TABLE t(a int PRIMARY KEY, b int);
    openGauss=# INSERT INTO t VALUES(3,3);
    ```

5. 读取复制槽slot1解码结果，解码条数为4096。

    ```
    openGauss=# SELECT * FROM pg_logical_slot_peek_changes('slot1', NULL, 4096);
    location  |  xid  | data                                                                                         
    -----------+-------+-------------------------------------------------------------------------------------------------------------------------------------------------
    -------------------------------------------
     0/601C188 | 1010023 | BEGIN 1010023
     0/601ED60 | 1010023 | COMMIT 1010023 CSN 1010022
     0/601ED60 | 1010024 | BEGIN 1010024
     0/601ED60 | 1010024 | {"table_name":"public.t","op_type":"INSERT","columns_name":["a","b"],"columns_type":["integer","integer"],"columns_val":["3","3"],"old_keys_name":[],"old_keys_type":[],"old_keys_val":[]}
     0/601EED8 | 1010024 | COMMIT 1010024 CSN 1010023
    (5 rows)
    ```

6. 删除逻辑复制槽slot1。

    ```
    openGauss=#  SELECT * FROM pg_drop_replication_slot('slot1');
     pg_drop_replication_slot
    --------------------------
    
    (1 row)
    ```

## 查看流式解码输出<a name="streaming-sql-decoding"></a>

`mppdb_decoding`、`sql_decoding` 和 `test_decoding` 支持插件选项 `stream-changes`，默认关闭。它与订阅的 `streaming` 参数分别设置。以下以 `mppdb_decoding` 为例，需使用支持该功能的版本，并满足本章前提条件。使用 `sql_decoding` 或 `test_decoding` 前，请确认服务器已安装对应插件。

1. 在测试库创建表和专用复制槽：

   ```sql
   CREATE TABLE stream_decode_demo (id integer PRIMARY KEY, payload text);
   SELECT * FROM pg_create_logical_replication_slot('stream_demo_slot', 'mppdb_decoding');
   ```

2. 在另一个会话写入大事务，暂不提交：

   ```sql
   BEGIN;
   INSERT INTO stream_decode_demo
   SELECT i, repeat(md5(i::text), 32) FROM generate_series(1, 3000) i;
   ```

3. 回到解码会话，降低该会话的解码阈值并查看输出：

   ```sql
   SET logical_decoding_work_mem='64kB';
   SELECT data FROM pg_logical_slot_peek_changes(
       'stream_demo_slot', NULL, NULL,
       'stream-changes', 'on', 'include-xids', 'on');
   ```

   WAL 已可读取且达到流式条件时，可看到 `stream_start` 消息、行变更和 `stream_stop` 消息。此时尚无 `stream_commit` 消息。

4. 在写入会话执行 `COMMIT;`，再次执行第 3 步的查询，观察 `stream_commit` 消息。具体 XID 和分片数量随运行变化。
5. 停止使用该槽后清理：

   ```sql
   SELECT pg_drop_replication_slot('stream_demo_slot');
   DROP TABLE stream_decode_demo;
   RESET logical_decoding_work_mem;
   ```

SQL 函数每次只处理本次调用范围内的 WAL，不会持续等待新变更，各次调用不共享持续解码上下文。若写入事务已经回滚，后一次调用可能不返回该事务的消息，不能据此要求一定看到 Abort。需连续观察回滚消息时，使用下述工具链接中的持续接收方式。`peek_changes` 不消费复制槽位置，重复调用会重复输出；需要持续接收时使用 [pg_recvlogical](../tool_and_commandreference/pg_recvlogical.md#streaming-output)。同一个复制槽不能被两个消费者同时使用。

`sql_decoding` 的流式边界输出为 `-- STREAM START/STOP/COMMIT/ABORT` 等注释，不能把收到的 SQL 不加事务处理就直接执行。外部消费者须按顶层事务和子事务标识维护状态，仅在提交后确认事务，收到 Abort 时撤销对应变更，并处理重连后的重复输出。
