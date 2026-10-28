---
description: 本文介绍 openGauss pg\_recvlogical 的相关内容，涵盖 功能介绍、语法 等内容。
keywords: [openGauss, pg\_recvlogical, 工具与命令参考, 功能介绍, 语法]
---

# pg\_recvlogical

## 功能介绍<a name="section143231619112111"></a>

pg\_recvlogical工具通过连接指定的节点，创建或删除逻辑复制槽，以及持续、实时的从该节点获取逻辑解码中间结果，输出到文件或标准输出。

## 语法<a name="section1763981272214"></a>

```
pg_recvlogical [OPTION]...
```

其中，逻辑复制槽行为参数为必选参数，必须指定一个。其余参数为可选参数，如不指定，将会读取默认值。

## 参数说明<a name="section927885412229"></a>

### 逻辑复制槽行为参数：必选参数

- --create

    创建一个新的逻辑复制槽。
    内部调用了pg_create_logical_replication_slot函数，调用该函数的用户需要具有SYSADMIN权限或具有REPLICATION权限或继承了内置角色gs_role_replication的权限，且此函数目前只支持在主机调用。参考《SQL参考》pg_create_logical_replication_slot函数的说明。

- --start

    启动该逻辑复制槽的流复制。

- --drop

    删除一个逻辑复制槽。

### 连接参数

- -d, --dbname=DBNAME

    连接的目标数据库名。

- -h, --host=HOSTNAME

    连接的目标主机名或socket。

- -p, --port=PORT

    连接的目标数据库节点的HA端口号。

- -U, --username=NAME

    连接目标库所使用的用户名。

- -w, --no-password

    不使用密码进行连接。

- -W, --password

    使用指定密码进行连接。

### 复制参数

- -F  --fsync-interval=INTERVAL

    同步到目标输出文件的间隔时间。

    单位为秒，默认值10。

- -o, --option=NAME\[=VALUE\]

    指定向逻辑复制槽的输出插件添加参数。

    参数的取值为：include-xids、skip-empty-xacts、include-timestamp、only-local、force-binary、white-table-list、standby-connection、parallel-decode-num、decode-style、sending-batch、max-txn-in-memory、max-reorderbuffer-in-memory、stream-changes。

    详细请参见《SQL参考》中“ 内置函数 \> 系统管理函数 \> 逻辑复制函数\> pg_logical_slot_peek_changes > options”以及
    [示例：逻辑复制代码示例](../developer_guide/example_logic_replication_code.md)章节。

- -P, --plugin=PLUGIN

    指定使用的逻辑复制槽输出插件。

    默认值为mppdb\_decoding。

- -s, --status-interval=INTERVAL

    发送的心跳包间隔时间。

    单位为秒，默认值10。

- -S, --slot=SLOT

    指定逻辑复制槽的名称。

- -I, --startpos=PTR

    当使用已有逻辑复制槽时，指定初始复制的LSN位置。

### 其它参数

- -f, --file=FILE

    设置输出到指定文件。

    直接使用“-”表示输出到stdout。

- -n, --no-loop

    指定此参数，连接失败后不重试。

- -v, --verbose

    输出详细信息。

- -V, --version

    输出版本信息，随后立即退出。

- -?, --help

    输出帮助信息，随后立即退出。
    
- -r, --raw

    在并行解码场景下，设置此参数表示不会将二进制格式或是批量发送的结果转化为文本格式，该参数仅供测试人员测量并行解码性能时使用。设置该参数后，二进制格式或批量发送的解码结果将为不可读的格式。

## 示例<a name="section655133344514"></a>

1. 创建名为test\_slot的逻辑复制槽。

    ```
    pg_recvlogical -d postgres -S test_slot -p 26000 --create
    ```

2. 开启流式解码，结果输出到stdout。

    ```
    pg_recvlogical -d postgres -S test_slot -p 26000 --start -v -f -
    pg_recvlogical: starting log streaming at 0/0 (slot test_slot)
    pg_recvlogical: initiated streaming
    pg_recvlogical: confirming write up to 0/0, flush to 0/0 (slot test_slot)
    pg_recvlogical: confirming write up to 0/2A342E8, flush to 0/2A342E8 (slot test_slot)
    pg_recvlogical: confirming write up to 0/2A34320, flush to 0/2A34320 (slot test_slot)
    pg_recvlogical: confirming write up to 0/2A34320, flush to 0/2A34320 (slot test_slot)
    BEGIN 16039
    table public.t: INSERT: a[integer]:4 b[integer]:4
    COMMIT 16039
    pg_recvlogical: confirming write up to 0/2A34450, flush to 0/2A34450 (slot test_slot)
    pg_recvlogical: confirming write up to 0/2A34450, flush to 0/2A34450 (slot test_slot)
    ```

3. 删除逻辑复制槽。

    ```
    pg_recvlogical -d postgres -S test_slot -p 26000 --drop
    ```

## 接收流式事务<a name="streaming-output"></a>

`mppdb_decoding`、`sql_decoding`、`test_decoding` 可通过 `-o stream-changes=on` 开启流式输出，默认关闭。仅在支持流式逻辑解码的版本使用该选项。本例使用 `mppdb_decoding`，不启用 `parallel-decode-num`。

1. 在发布端配置 `logical_decoding_work_mem`，然后启动新的解码连接。专用测试环境可设为 `64kB`；默认值为 `64MB`，测试结束后恢复原值。
2. 在客户端设置连接信息，创建一个专用槽。`PGPORT` 为 HA 端口，密码由工具提示输入：

   ```bash
   export PGHOST=127.0.0.1
   export PGPORT=5433
   export PGUSER=repl_user
   export PGDATABASE=testdb

   pg_recvlogical -h "$PGHOST" -p "$PGPORT" -U "$PGUSER" -d "$PGDATABASE" \
     --create -S stream_recv_slot -P mppdb_decoding -W
   pg_recvlogical -h "$PGHOST" -p "$PGPORT" -U "$PGUSER" -d "$PGDATABASE" \
     --start -S stream_recv_slot \
     -o stream-changes=on -o include-xids=on -f - -W
   ```

3. 在另一个会话执行大事务的写入，先保持事务未提交。接收端看到该事务的 `stream_start`、行变更和 `stream_stop` 后，再执行 `COMMIT` 或 `ROLLBACK`，观察对应的 `stream_commit` 或 `stream_abort`。可参考 [SQL 函数示例](../database_om_guide/logical_decoding_by_sql_function_interfaces.md#streaming-sql-decoding)中的写入语句，但不要同时读取同一个槽。
4. 按 `Ctrl+C` 停止接收后删除槽：

   ```bash
   pg_recvlogical -h "$PGHOST" -p "$PGPORT" -U "$PGUSER" -d "$PGDATABASE" \
     --drop -S stream_recv_slot -W
   ```

如果服务器已安装 `sql_decoding` 或 `test_decoding`，可删除槽后使用对应的 `-P` 值重新创建。槽绑定的插件不能通过 `--start -P` 切换。`stream_stop` 表示分片结束；工具只接收输出，消费端需自行处理事务、子事务回滚和重连去重。
