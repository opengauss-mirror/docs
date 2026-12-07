---
description: 本文介绍 openGauss 发布 的相关内容与操作方法。
keywords: [openGauss, 发布, 数据库运维]
---

# 发布

发布可以被定义在任何物理复制的主服务器上。定义有发布的节点被称为发布者。发布是从一个表或者一组表生成的改变的集合，也可以被描述为更改集合或者复制集合。每个发布都只存在于一个数据库中。

发布与模式不同，不会影响表的访问方式。如果需要，每个表都可以被加入到多个发布。当前，发布只能包含表。对象必须被明确地加入到发布，除非发布是用ALL TABLES创建的。

发布可以选择把它们产生的更改限制为INSERT、UPDATE、DELETE的任意组合，类似于触发器如何被特定事件类型触发的方式。默认情况下，所有操作类型都会被复制。

为了能够复制UPDATE和DELETE操作，被发布的表必须配置有一个“复制标识”，这样在订阅者那一端才能标识对于更新或删除合适的行。默认情况下，复制标识就是主键（如果有主键）。也可以在复制标识上设置另一个唯一索引（有特定的额外要求）。如果表没有合适的键，那么可以设置成复制标识“full”，它表示整个行都成为那个键。不过，这样做效率很低，只有在没有其他方案的情况下才应该使用。如果在发布者端设置了“full”之外的复制标识，在订阅者端也必须设置一个复制标识，它应该由相同的或者少一些的列组成。如何设置复制标识的细节请参考[REPLICA IDENTITY](../sql_reference/alter_table.md)。如果在复制UPDATE或DELETE操作的发布中加入了没有复制标识的表，发布端会拒绝对应的 UPDATE 或 DELETE 操作。不管有没有复制标识，INSERT操作都能继续下去。

无主键表使用 `REPLICA IDENTITY DEFAULT` 时缺少复制标识。若表发布了更新操作，在发布端执行 `UPDATE` 会收到类似 `cannot update table "orders" because it does not have a replica identity and publishes updates` 的错误。发布删除操作时，`DELETE` 也会因缺少复制标识而被拒绝。如果没有符合条件的唯一索引，可以在发布端使用以下命令，以整行旧值作为复制标识。

```sql
ALTER TABLE public.orders REPLICA IDENTITY FULL;
```

如果订阅端也使用无主键表，请在订阅端对对应表执行同一条命令。使用完整行会增加复制数据量，并可能增加订阅端查找行的开销。

可发布对象及限制见 [CREATE PUBLICATION](../sql_reference/create_publication.md)。发布分区表时，在 `FOR TABLE` 中指定分区父表。分区和子分区不能单独添加到发布。

每一个发布都可以有多个订阅者。

Publication通过使用CREATE PUBLICATION命令创建并且可以在之后使用相应的命令进行修改或者删除。

表可以使用ALTER PUBLICATION动态地增加或者移除。ADD TABLE以及DROP TABLE操作都是事务性的，因此一旦该事务提交，该表将以正确的快照开始或者停止复制。

openGauss 8.0.0-RC1 B005 企业版支持发布 Ustore、段页式和行存压缩表。以上三种表在该版本的专项测试中均通过了初始同步和增量复制验证。
