---
description: 本文介绍 openGauss 备服务器 的相关内容，涵盖 hot\_standby、max\_standby\_base\_page\_size 等内容。
keywords: [openGauss, 备服务器, 数据库参考, hot\_standby, max\_standby\_base\_page\_size]
---

# 备服务器

## hot\_standby<a name="zh-cn_topic_0283136835_zh-cn_topic_0237124714_zh-cn_topic_0059778071_sa43017102b08472cb160e9f856e664bd"></a>

**参数说明**： 设置是否允许备机在恢复过程中连接和查询。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

>[!TIP]须知 
>
>- 如果此参数设置为on，[wal\_level](settings.md#zh-cn_topic_0283137354_zh-cn_topic_0237124707_zh-cn_topic_0059778393_s2c76f5957066407a959191148f2c780f)必须设置为hot\_standby，否则将导致数据库无法启动。
>- 在双机环境中，因为会对双机其他一些功能产生影响，hot\_standby参数不能设置成off。
>- 如果hot\_standby参数曾经被关闭，且wal\_level参数曾被设置低于hot\_standby等级，那么，再次打开hot\_standby参数之前，为了确保主备环境下备机上待回放的日志都可以支持备机查询功能，需要进行如下操作：
>   1. 将主、备的wal\_level参数调整到hot\_standby等级或以上，并重启实例生效。
>   2. 在主机上执行checkpoint操作，并通过查询pg\_stat\_get\_wal\_senders\(\)系统函数，确认各个备机的receiver\_replay\_location追上主机当前的sender\_flush\_location，保证wal\_level的调整同步到备机并生效，且备机不需要再回放之前低等级的日志。
>   3. 将主、备的hot\_standby参数打开（设为on），并重启实例生效。
> - 当开启极致RTO功能后（配置参数[recovery\_parse\_workers](log_replay.md#zh-cn_topic_0283136722_section2094717549015)和[recovery\_redo\_workers](log_replay.md#zh-cn_topic_0283136722_section81797152110)），备机查询不支持列存表、段页式表。

**取值范围**： 布尔型

- on表示允许备机在恢复过程中连接和查询。
- off表示不允许备机在恢复过程中连接和查询。

**默认值**： on

## max\_standby\_base\_page\_size<a name="section1879744693912"></a>

**参数说明**： 开启极致RTO功能后，备机上最大允许的base page类型文件的存储空间大小。

该参数属于SIGHUP类型参数，请参见[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 长整型，1048576\~562949953421311，单位为kB。

**默认值**： 268435456 （256 GB）

## max\_standby\_lsn\_info\_size<a name="section173513187459"></a>

**参数说明**： 开启极致RTO功能后，备机上最大允许的lsn info类型文件的存储空间大小。

该参数属于SIGHUP类型参数，请参见[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 长整型，1048576\~562949953421311，单位为kB。

**默认值**： 268435456（256 GB）

## base\_page\_saved\_interval<a name="section1463140164610"></a>

**参数说明**： 开启极致RTO功能后，备机上生成base page的间隔数。对同一个页面来说，每回放该参数值的次数，生成一次base page。

该参数属于POSTMASTER类型参数，请参见[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 整型，5\~2000。

**默认值**： 400

## standby\_force\_recycle\_ratio<a name="section614810764919"></a>

**参数说明**： 开启极致RTO功能后，备机读相关文件的触发强制回收的比例。当base page文件总大小超过max\_standby\_base\_page\_size\* standby\_force\_recycle\_ratio，或者lsn info文件总大小超过max\_standby\_lsn\_info\_size\* standby\_force\_recycle\_ratio时，触发强制回收，会有查询被取消。当standby\_force\_recycle\_ratio = 0时，不会启动强制回收，max\_standby\_base\_page\_size和max\_standby\_lsn\_info\_size也不会生效。

该参数属于SIGHUP类型参数，请参见[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 双精度浮点类型，0.0～1.0。

**默认值**： 0.8

## standby\_recycle\_interval<a name="section3491633195410"></a>

**参数说明**： 开启极致RTO功能后，备机读相关文件回收的时间间隔。备机读的资源回收线程，每间隔该参数值的时间，尝试清理一次备机读相关文件。

该参数属于SIGHUP类型参数，请参见[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 整型，0\~86400，单位是秒（s）。

**默认值**： 10

## standby\_max\_query\_time<a name="section7504193119571"></a>

**参数说明**： 开启极致RTO功能后，支持的备机上查询的最大时间，超过该时间会被取消。注：何时取消查询受回收线程的时间间隔参数[standby\_recycle\_interval](#section3491633195410)和查询取快照的时间影响，因此备机上查询的实际执行时间要大于该参数。

该参数属于SIGHUP类型参数，请参见[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 整型，0\~86400，单位是秒（s）。

**默认值**： 600

## max\_standby\_archive\_delay<a name="zh-cn_topic_0283136835_zh-cn_topic_0237124714_zh-cn_topic_0059778071_s9e74a03bd0e94f47adf29ee295f821d7"></a>

**参数说明**： 当开启双机热备模式时，如果备机正处理归档WAL日志数据，这时进行查询就会产生冲突，此参数就是设置备机取消查询之前所等待的时间。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

>[!TIP]须知
>-1表示允许备机一直等待冲突的查询完成。

**取值范围**： 整型，范围：-1\~INT\_MAX，单位为毫秒。

**默认值**： 3s（即3000ms）

## max\_standby\_streaming\_delay<a name="zh-cn_topic_0283136835_zh-cn_topic_0237124714_zh-cn_topic_0059778071_sa882fb4dfbfc4fdda5640d350053c2be"></a>

**参数说明**： 当开启双机热备模式时，如果备机正通过流复制接收WAL日志数据，这时进行查询就会产生冲突，这个参数就是设置备机取消查询之前所等待的时间。当参数值较大，或业务压力大时，概率出现等待事务回放落盘的报错。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

>[!TIP]须知
>-1表示允许备机一直等待冲突的查询完成。

**取值范围**： 整型（毫秒），范围：-1\~INT\_MAX。

**默认值**： 3s（即3000ms）

## wal\_receiver\_status\_interval<a name="zh-cn_topic_0283136835_zh-cn_topic_0237124714_zh-cn_topic_0059778071_sbaf194f1d634463aa25c5985a8102447"></a>

**参数说明**： 设置WAL日志接收进程的状态通知给主机的最大时间间隔。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 整型，范围：0 \~ INT\_MAX，单位为毫秒。

**默认值**： 5s（即5000ms）

> [!TIP]须知  
> 当该参数设置为0时，表示关闭备机向主机反馈日志接收位置等信息，可能会导致主机事务提交阻塞、switchover操作失败等异常现象。正常业务场景，不建议将该参数设置为0。

## hot\_standby\_feedback<a name="zh-cn_topic_0283136835_zh-cn_topic_0237124714_zh-cn_topic_0059778071_s766f240c55244d1888253a480e732637"></a>

**参数说明**： 设置是否允许将备机上执行查询的结果反馈给主机，这可以避免查询冲突。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 布尔型

- on表示允许将备机上执行查询的最小事务号反馈给主机。
- off表示不允许将备机上执行查询的最小事务号反馈给主机。

**默认值**： off

>[!TIP]须知
>当该参数为on时，主机的旧版本数据的清理会受限于备机正在读的事务，即主机只允许清理小于备机反馈回来的事务所作的更改。
>所以，若该参数开启时，会影响主机的性能。

## wal\_receiver\_timeout<a name="zh-cn_topic_0283136835_zh-cn_topic_0237124714_zh-cn_topic_0059778071_s6afc725ed1b5426391be682f42702b77"></a>

**参数说明**： 设置从主机接收数据的最大等待时间。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 整型，0 \~ INT\_MAX，单位为毫秒。

**默认值**： 6s（即6000ms）

## wal\_receiver\_connect\_timeout<a name="zh-cn_topic_0283136835_zh-cn_topic_0237124714_zh-cn_topic_0059778071_s5e87cc7dd7c740319e4179171fb673d3"></a>

**参数说明**： 设置连接主机的最大等待超时时间。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 整型，0 \~ INT\_MAX / 1000，单位为秒。

**默认值**： 2s

## wal\_receiver\_connect\_retries<a name="zh-cn_topic_0283136835_zh-cn_topic_0237124714_zh-cn_topic_0059778071_s0a5fff3c126340d78e4aab61ac038caa"></a>

**参数说明**： 设置连接主机的最大尝试次数。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 整型，1\~ INT\_MAX。

**默认值**： 1

## wal\_receiver\_buffer\_size<a name="zh-cn_topic_0283136835_zh-cn_topic_0237124714_zh-cn_topic_0059778071_s1152f5dcb7744fa5ace65b997f92ed03"></a>

**参数说明**： 备机与从备接收Xlog存放到内存缓冲区的大小，目前默认不支持主备从部署模式。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 整型，4096\~1047552，单位为kB。

**默认值**： 64MB（即65536kB）

## primary\_slotname<a name="zh-cn_topic_0283136835_zh-cn_topic_0237124714_zh-cn_topic_0059778071_s77614979f3654250b770828634de63c7"></a>

**参数说明**： 设置备机对应主机的slot name，用于主备校验，与wal日志删除机制。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符型

**默认值**： 空字符串

## max_logical_replication_workers

**参数说明**：订阅端apply worker线程的最大数量。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：整型，0~262143

**默认值**：4

## max_parallel_apply_workers_per_subscription

**参数说明**：设置每个订阅可使用的 Parallel Apply Worker 最大数量。该参数用于 `streaming=parallel` 的订阅，并行 Worker 与订阅主应用线程、表同步 Worker 共同受 `max_logical_replication_workers` 总量限制。设置为 0 时，流式事务使用临时文件串行应用。

该参数属于SIGHUP类型参数，修改配置并重新加载后生效，设置方法见[重设参数](../database_administration_guide/reset_parameters.md)。

**取值范围**：整型，0~64。

**默认值**：2。

配置示例见[订阅端并行应用](../database_om_guide/subscriptions.md#parallel-apply)。

## max_sync_workers_per_subscription

**参数说明**：订阅端每个订阅的tablesync worker线程的最大数量。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：整型，0~262143

**默认值**：2

## subscription_conflict_resolution

**参数说明**：控制订阅端遇到主键或唯一键重复冲突时的处理方式。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

>[!TIP]须知
>
>- 如果设置为apply_remote，当同步过来的新元组存在多行因为不同索引发生冲突时，尝试应用该元组时仍会报错。

**取值范围**：枚举类型

- error 表示冲突时直接报错。
- apply_remote 表示冲突时应用发布端版本。
- keep_local 表示冲突时保留本地版本。

**默认值**：error

## exrto_standby_read_opt

**参数说明**：支持极致RTO备机读优化，默认开启。主机和备机间不同步该参数。
该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型。

- on表示开启优化。
- off表示关闭优化。

**默认值**：on
