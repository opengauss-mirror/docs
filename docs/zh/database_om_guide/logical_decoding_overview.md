---
description: 本文介绍 openGauss 逻辑解码概述 的相关内容，涵盖 功能描述、注意事项 等内容。
keywords: [openGauss, 逻辑解码概述, 数据库运维, 功能描述, 注意事项]
---

# 逻辑解码概述

## 功能描述<a name="zh-cn_topic_0283136720_zh-cn_topic_0237121452_section187151209719"></a>

openGauss对数据复制能力的支持情况为：

支持通过数据迁移工具定期向异构数据库（如Oracle等）进行数据同步，不具备实时数据复制能力。不足以支撑与异构数据库间并网运行实时数据同步的诉求。

openGauss提供了逻辑解码功能，通过反解xlog的方式生成逻辑日志。目标数据库解析逻辑日志以实时进行数据复制。具体如[图1](#zh-cn_topic_0283136720_zh-cn_topic_0237121452_fig65787201989)所示。逻辑复制降低了对目标数据库的形态限制，支持异构数据库、同构异形数据库对数据的同步，支持目标库进行数据同步期间的数据可读写，数据同步时延低。

**图 1**  逻辑复制<a name="zh-cn_topic_0283136720_zh-cn_topic_0237121452_fig65787201989"></a>  
![逻辑复制](figures/logical-replication.png)

逻辑复制由两部分组成：逻辑解码和数据复制。逻辑解码会输出以事务为单位组织的逻辑日志。业务或数据库中间件将会对逻辑日志进行解析并最终实现数据复制。本章节介绍供外部消费者使用的逻辑解码接口；数据库间的发布订阅请参见[订阅](subscriptions.md)。

逻辑解码为逻辑复制提供事务解码的基础能力，openGauss使用SQL函数接口进行逻辑解码。此方法调用方便，不需使用工具，对接外部工具接口也比较清晰，不需要额外适配。

普通解码模式在事务提交后输出变更。启用流式解码后，满足条件的大事务可在提交前分片输出，最终由提交或回滚消息确定结果。逻辑复制槽用于保留解码所需的xlog和事务信息。

一个逻辑复制槽表示一个更改流，这些更改可以在其它数据库中以它们在原数据库上产生的顺序被重放。逻辑复制槽，由每个逻辑日志的获取者维护一个。

使用数据库内置的发布订阅功能时，发布端主备切换前需确认候选备机已有订阅使用的逻辑复制槽。切换检查和恢复步骤，以及通过发布选项启用 DDL 复制的条件，见[订阅](subscriptions.md)。

## 注意事项<a name="zh-cn_topic_0283136720_zh-cn_topic_0237121452_section128900341517"></a>

- 不支持DDL语句解码，在执行特定的DDL语句（例如普通表truncate或分区表exchange）时，可能造成解码数据丢失。
- 不支持列存、数据页复制的解码。
- 不支持级联备机进行逻辑解码。
- 当执行DDL语句（如alter table）后，该DDL语句前尚未解码的物理日志可能会丢失。
- 单条元组大小不超过1GB，考虑解码结果可能大于插入数据，因此建议单条元组大小不超过500MB。
- openGauss支持解码的数据类型为：INTEGER、BIGINT、SMALLINT、TINYINT、SERIAL、SMALLSERIAL、BIGSERIAL、FLOAT、DOUBLE PRECISION、DATE、TIME\[WITHOUT TIME ZONE\]、TIMESTAMP\[WITHOUT TIME ZONE\]、CHAR\(n\)、VARCHAR\(n\)、TEXT。
- 如果需要ssl连接需要保证前置设置GUC参数ssl=on。
- 逻辑复制槽名称必须小于64个字符，且只包含小写字母、数字或者下划线中的一种或几种。
- 当前逻辑复制不支持MOT特性。
- 当逻辑复制槽所在数据库被删除后，这些复制槽变为不可用状态，需要用户手动删除。
- 仅支持utf-8字符集。
- 对多库的解码需要分别在库内创建流复制槽并开始解码，每个库的解码都需要单独扫一遍日志。
- 不支持强起，强起后需要重新全量导出数据。
- 备机解码时，switchover和failover时可能出现解码数据变多，需用户手动过滤。Qurem协议下，switchover和failover选择升主的备机，需要与当前主机日志同步。
- 只支持主机创建删除复制槽。
- 数据库故障重启或逻辑复制进程重启后，解码数据存在重复，用户需自己过滤。
- 计算机内核故障后，解码存在乱码，需手动或自动过滤。
- 当前备机逻辑解码，不支持开启极致RTO。
- 请确保在创建逻辑复制槽过程中长事务未启动，启动长事务会阻塞逻辑复制槽的创建。
- 不支持interval partition表复制。
- 不支持全局临时表。
- 在事务中执行DDL语句后，该DDL语句与之后的语句不会被解码。
- 如需进行备机解码，需在对应主机上设置guc参数enable\_slot\_log = on。
- 禁止在使用逻辑复制槽时在其他节点对该复制槽进行操作，删除复制槽进行的操作需在该复制槽停止解码后执行。
- 在开启逻辑复制的场景下，如需创建包含系统列的主键索引，必须将该表的REPLICA IDENTITY属性设置为FULL或是使用USING INDEX指定不包含系统列的、唯一的、非局部的、不可延迟的、仅包括标记为NOT NULL的列的索引。

## 性能<a name="section1228492817598"></a>

在Benchmarksql-5.0的100warehouse场景下，采用pg\_logical\_slot\_get\_changes时：

- 单次解码数据量4K行（对应约5MB～10MB日志），解码性能0.3MB/s～0.5 MB/s 。
- 单次解码数据量32K行（对应约40MB～80MB日志），解码性能3MB/s～5MB/s 。
- 单次解码数据量256K行（对应约320MB～640MB日志），解码性能3MB/s～5MB/s 。
- 单次解码数据量再增大，解码性能无明显提升。

如果采用pg\_logical\_slot\_peek\_changes + pg\_replication\_slot\_advance 方式，解码性能相比采用pg\_logical\_slot\_get\_changes时要下降30%～50%。

## 流式逻辑解码

流式解码使用 `logical_decoding_work_mem` 控制重排缓冲区的内存阈值。达到阈值且事务具备流式输出条件时，可提前输出分片；未启用或无法进行流式输出时，仍可能落盘。该阈值不是业务事务大小或数据库进程总内存的硬上限。

- 发布订阅：通过 `CREATE/ALTER SUBSCRIPTION ... streaming=on` 开启，参见[订阅](subscriptions.md#streaming-subscriptions)。
- 外部输出插件：`mppdb_decoding`、`sql_decoding`、`test_decoding` 通过 `stream-changes=on` 开启，参见[SQL接口](logical_decoding_by_sql_function_interfaces.md#streaming-sql-decoding)和[pg_recvlogical](../tool_and_commandreference/pg_recvlogical.md#streaming-output)。
- 消费端必须处理分片、提交、整事务回滚和子事务回滚；不能把收到的每条变更当作已提交数据。

以上输出插件示例采用单路流式解码，不将 `stream-changes` 与 `parallel-decode-num` 组合使用。订阅端可通过 `streaming=parallel` 配置流式事务并行应用，使用方法见[订阅](subscriptions.md#parallel-apply)。
