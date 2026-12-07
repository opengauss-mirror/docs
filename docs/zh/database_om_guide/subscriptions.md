---
description: 本文介绍 openGauss 订阅 的相关内容与操作方法。
keywords: [openGauss, 订阅, 数据库运维]
---

# 订阅

订阅是逻辑复制的下游端。订阅被定义在其中的节点被称为订阅者。一个订阅会定义到另一个数据库的连接以及它想要订阅的发布集合（一个或者多个）。

订阅者数据库的行为与任何其他openGauss实例相同，并且可以被用作其他数据库的发布者，只需要定义它自己的发布。

如果需要，一个订阅者节点可以有多个订阅。可以在一对发布者-订阅者之间定义多个订阅，在这种情况下要确保被订阅的发布对象不会重叠。

每一个订阅都将通过一个复制槽接收更改。预先存在的表的初始数据暂时不支持同步。

如果当前用户是一个具有SYSADMIN权限用户，则订阅会被gs_dump转储。否则订阅会被跳过并且写出一个警告，因为不具有SYSADMIN权限用户不能从pg_subscription目录中读取所有的订阅信息。

可以使用CREATE SUBSCRIPTION增加订阅，并且使用ALTER SUBSCRIPTION在任何时刻修改订阅，还可以使用DROP SUBSCRIPTION删除订阅。

在一个订阅被删除并且重建时，同步信息会丢失。这意味着数据必须被重新同步。

应在订阅端预先创建被发布的表。DDL 默认不发布。对于后续结构变更，请参见 [CREATE PUBLICATION](../sql_reference/create_publication.md) 的 ddl 参数。只有常规表可以成为复制的目标。例如，不能复制视图。

表在发布者和订阅者之间使用完全限定的表名进行匹配。不支持复制到订阅者上命名不同的表。

表的列也通过名称匹配。订阅表中的列顺序不需要与发布表中的顺序一样。 列的数据类型也不需要一样，只要可以将数据的文本表示形式转换为目标类型即可。 例如，您可以从integer类型的列复制到bigint类型的列。 目标表还可以具有发布表中不存在的额外列。额外列都将使用目标表的定义中指定的默认值填充。

## 发布端切换后的槽检查

发布端切换主备前，应启用逻辑复制槽主备同步，并在候选备机通过 [pg_replication_slots](../database_reference/pg_replication_slots.md) 核对订阅使用的槽。`enable_slot_log` 默认关闭，启用后，在各发布端节点执行 `SHOW enable_slot_log;` 确认生效，并核对槽已同步。还应确认订阅端能连接到候选主机。

如果切换后日志出现 `replication slot ... does not exist`，先在新主机核对槽名称和订阅连接信息。如果新主机缺少该槽，应评估能否从仍保留原槽且保有所需 WAL 的来源恢复。例如，旧主仍保留原槽及所需 WAL 时，可切回旧主后检查订阅是否追平。无法续接时，应核对发布端与订阅端的数据，在新主机上按 [CREATE SUBSCRIPTION](../sql_reference/create_subscription.md) 重新建立复制关系。重新初始化前，先处理订阅端已有数据，再根据同步方案设置 `copy_data`。单独新建同名槽不会继承原槽的复制进度。

对于由 `gs_om` 管理的发布端集群，可在数据库安装用户下使用以下命令写入所有实例的配置，并在维护窗口内重启。随后按上述步骤检查配置和槽。

```bash
gs_guc set -N all -I all -c 'enable_slot_log=on'
gs_om -t restart
```

## 订阅端触发器和约束

逻辑复制应用进程以 `session_replication_role = replica` 应用变更。默认启用方式的触发器（`ENABLE TRIGGER`）不会触发，`ENABLE REPLICA TRIGGER` 和 `ENABLE ALWAYS TRIGGER` 启用的触发器按各自的触发条件执行。默认外键检查由触发器执行，因此应用进程会跳过订阅端独有的默认外键检查。可以在订阅端用 `NOT EXISTS` 查询查找外键有值但缺少对应父表记录的行，并在发布端建立需要由写入端保证的外键约束。

`CHECK` 和 `NOT NULL` 约束仍会检查复制写入。约束冲突会使应用进程反复重试同一事务，后续事务也会等待。请根据订阅端日志中的约束名称或列名定位冲突。如果约束只在订阅端定义，且业务允许复制这些行，可在订阅端调整约束，或按 [ALTER TABLE](../sql_reference/alter_table.md) 移除相应的 `CHECK` 或 `NOT NULL` 约束。修复后，可查看 [PG_STAT_SUBSCRIPTION](../database_reference/pg_stat_subscription.md) 并核对目标表，确认原事务已成功应用、后续变更继续同步。发布端随后提交的更正事务会排在原事务之后，无法解除原事务的阻塞。确需用 [ALTER SUBSCRIPTION](../sql_reference/alter_subscription.md) 的 `skiplsn` 恢复时，应确认对应的提交 LSN，并核对两端数据，因为该选项会跳过整笔事务。

## 事务内 DDL 和表结构不一致

启用 DDL 发布后，对于当前版本支持的语句，同一笔事务中的 DDL 和 DML 在订阅端按发布端的执行顺序回放，并随事务提交生效。例如，发布端在同一事务中执行 `ALTER TABLE ... ADD COLUMN` 和使用新列的 `INSERT`，订阅端先添加列，再插入数据。对于发布端通过 `search_path` 解析的未限定表名，DDL 复制使用实际解析出的模式和表名。

openGauss 8.0.0-RC1 B005 企业版的专项测试验证了 `ADD PARTITION` 的复制。该测试使用的 `ATTACH PARTITION` 语句在发布端未通过语法解析。使用分区 DDL 前请核对当前版本的语法和 DDL 复制范围。

订阅端缺少被发布的列时，日志可能出现 `missing some replicated columns`。目标列长度不足时，可能出现 `value too long for type character varying(...)`。核对两端表定义后，在订阅端补齐缺失列或将目标列类型调整为可接收发布端数据的类型。修正后，应用进程可重试原事务并继续同步。请核对受影响的数据和订阅进度。
