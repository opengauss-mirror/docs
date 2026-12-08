---
description: 本文介绍 openGauss CREATE SUBSCRIPTION 的相关内容，涵盖 功能描述、注意事项 等内容。
keywords: [openGauss, CREATE SUBSCRIPTION, SQL参考, 功能描述, 注意事项]
---

# CREATE SUBSCRIPTION

## 功能描述<a name="section1941212243553"></a>

为当前数据库添加一个新的订阅。订阅名称必须与数据库中任何现有的订阅不同。 订阅表示到发布者的复制连接。因此，此命令不仅在本地系统表中添加定义，还会在发布端创建复制槽。 在运行此命令的事务提交时，将启动逻辑复制线程以复制新订阅的数据。

## 注意事项<a name="section099312125612"></a>

创建复制槽时（默认行为），CREATE SUBSCRIPTION不能在事务块内部执行。

## 语法格式<a name="section12778143645515"></a>

```
CREATE SUBSCRIPTION subscription_name
    CONNECTION 'conninfo'
    PUBLICATION publication_name [, ...]
    [ WITH ( subscription_parameter [= value] [, ... ] ) ]
```

## 参数说明<a name="section9224164695517"></a>

- **subscription\_name**

    新订阅的名称。

- **CONNECTION 'conninfo'**

    连接发布端的字符串。

    如'host=1.1.1.1,2.2.2.2 port=10000,20000 dbname=postgres user=repusr1 password=password\_123'。

    - **host**

        发布端IP地址，可以同时指定发布端主机和备机的IP地址，如果同时指定了多个IP，以英文逗号分隔。

    - **port**

        发布端端口，此处的端口不能使用主端口，而应该使用主端口+1端口，否则会与线程池冲突。可以同时指定发布端主机和备机的端口，如果同时指定了多个端口，以英文逗号分隔。

        >[!WARNING]注意   
        >host和port的数量要一致，并且要一一对应。

    - **dbname**

        发布所在的数据库。

    - **user和password**

        用于连接发布端且具有系统管理员权限(SYSADMIN)或者运维管理员权限(OPRADMIN)的用户名和密码。password需要加密，创建订阅前需要在订阅端执行gs\_guc generate -S xxxxxx -D $GAUSSHOME/bin -o subscription。

- **PUBLICATION publication\_name**

    要订阅的发布端的发布名称，一个订阅可以对应多个发布。

- **WITH \( subscription\_parameter \[= value\] \[, ... \] \)**

    该子句指定订阅的可选参数。支持的参数有：

    - **copy_data \(boolean\)**

        指定在复制启动后是否应复制正在订阅的发布中的现有数据。默认值是true。

    - **enabled \(boolean\)**

        指定订阅是否应该主动复制，或者是否应该只是设置，但尚未启动。默认值是true。

    - **slot\_name \(string\)**

        要使用的复制插槽的名称。默认使用订阅名称作为复制槽的名称。

        如果创建订阅时设置enable为false，则slot\_name将被强制设置为NONE，即空值，即使用户指定了slot\_name的值，表示复制槽不存在。

    - **synchronous\_commit \(enum\)**

        该参数的值会覆盖synchronous\_commit设置。 默认值是off。

        对于逻辑复制使用off是安全的，如果订阅端由于缺少同步而丢失事务，数据将从发布者再次发送。进行同步逻辑复制时，一个不同的设置可能是合适的。逻辑复制线程向发布端报告写入和刷新的位置，当使用同步复制时，发布端将等待订阅端的事务日志完成实际刷新。这意味着，当订阅用于同步复制时，将订阅者的synchronous\_commit设置为off可能会增加发布端服务器上COMMIT的延迟，原因是off可能会增加事务日志刷盘的延迟，从而导致发布端可能需要花费更多的时间等待订阅者完成事务日志刷盘。在这种情况下，将synchronous\_commit设置为local或更高是有利的。

    - **binary (boolean)**

        该参数指定是否需要该订阅对应的发布端以二进制格式发送数据，为true表示需要以二进制发送，为false表示不以二进制格式而知以默认的文本格式发送。默认值false。

    - **streaming (enum)**

        指定流式事务的传输和应用方式，默认值为 `off`。可设置为 `off`、`on` 或 `parallel`，其中 `off`、`on` 也接受布尔值 `false`、`true`。

        - `off`：发布端在事务提交后发送变更。
        - `on`：发布端在逻辑解码内存达到 `logical_decoding_work_mem` 阈值、且事务具备流式输出条件时提前发送分片。订阅端先将分片写入临时文件，收到提交消息后应用变更。
        - `parallel`：启用流式传输，并允许订阅端将不同的流式事务分配给多个 Parallel Apply Worker，在发布端事务提交前开始应用，按发布端提交顺序协调提交。每个订阅的并行 Worker 数量受 `max_parallel_apply_workers_per_subscription` 限制，同时受 `max_logical_replication_workers` 总量限制。Worker 不足或事务不满足并行条件时回退到临时文件串行应用；并行 Worker 的消息队列持续满载时，可通过临时文件传递后续变更。

        收到回滚消息时，订阅端回滚对应事务或子事务的变更。

        发布端尚未提交的变更不会提前在订阅端提交。发布端和订阅端均需使用支持流式逻辑复制的版本；设置 `parallel` 时，订阅端还需使用支持并行应用的版本并完成相应系统目录升级。配置和操作示例见[订阅](../database_om_guide/subscriptions.md#streaming-subscriptions)，Worker 参数见[备服务器](../database_reference/standby_server.md#max_parallel_apply_workers_per_subscription)。

    - **connect (boolean)**

        指定CREATE SUBSCRIPTION是否应该连接到发布者。设置为false会默认将enabled和copy\_data也设置为false。默认值true。

        不允许将connect设置为false的同时将enabled或copy\_data设置为true。

        因为该选项设置为false时不会建立连接，因此表没有被订阅，所以当启用订阅后，不会复制任何内容。需要执行ALTER SUBSCRIPTION ... REFRESH PUBLICATION才能订阅表。

    - **matchddlowner (boolean)**

        指定订阅端在应用DDL操作时，是否切换到DDL日志信息中指定owner用户。
        
    - **syncconninfo（bolean）**
    
      指定订阅端在服务端主备切换后，是否会进行同步发布端连接信息，为true表示会同步发布端连接信息。false则不会同步发布端连接信息。默认值是true。

## 示例<a name="section1399192015610"></a>

```
--创建一个到远程服务器的订阅，复制发布mypublication和insert_only中的表，并在提交时立即开始复制。
CREATE SUBSCRIPTION mysub
         CONNECTION 'host=192.168.1.50 port=5432 user=foo dbname=foodb password=xxxx'
        PUBLICATION mypublication, insert_only;
--创建一个到远程服务器的订阅，复制insert_only发布中的表， 并且不开始复制直到稍后启用复制。
CREATE SUBSCRIPTION mysub
         CONNECTION 'host=192.168.1.50 port=5432 user=foo dbname=foodb password=xxxx '
        PUBLICATION insert_only
               WITH (enabled = false);
--修改订阅的连接信息。
ALTER SUBSCRIPTION mysub CONNECTION 'host=192.168.1.51 port=5432 user=foo dbname=foodb password=xxxx';
--激活订阅。
ALTER SUBSCRIPTION mysub SET(enabled=true);
--删除订阅。
DROP SUBSCRIPTION mysub;
```

## 相关链接<a name="section1537472265911"></a>

[ALTER SUBSCRIPTION](alter_subscription.md)，[DROP SUBSCRIPTION](drop_subscription.md)
