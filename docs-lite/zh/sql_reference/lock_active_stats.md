---
description: 本文介绍 openGauss 锁活动详细信息统计 的相关内容，涵盖 LWLock Event Top 10、Lock Event Top 10 等内容。
keywords: [openGauss, 锁活动详细信息统计, SQL参考, LWLock Event Top 10, Lock Event Top 10]
---

# 锁活动详细信息统计

锁活动详细信息统计当前节点锁活动信息，包含 **LWLock（轻量级锁）** 和 **Lock（常规锁）**。分别按**总等待时间**和**请求次数**排序，展示排名前 10 的锁。数据来源于 WDR 快照中 `snap_global_wait_events` 表的差分计算结果：`type = 'LWLOCK_EVENT'` 对应 LWLock，`type = 'LOCK_EVENT'` 对应 Lock，用于帮助 DBA 快速定位锁竞争热点。

## LWLock Event Top 10

LWLock Event Top 10 统计当前节点轻量级锁（LWLock）的活动信息，分别按总等待时间和请求次数进行排序，展示排名前 10 的 LWLock 锁。该数据来源于 WDR 快照中 `snap_global_wait_events` 表的差分计算结果（`type = 'LWLOCK_EVENT'`）。

LWLock Event Top 10列名称及描述如下表所示。

**表 1**  LWLock Event Top 10报表主要内容

<a name="table_lwlock_event_top10"></a>
<table><thead align="left"><tr id="row_lwl_head"><th class="cellrowborder" valign="top" width="25%" id="mcps1.2.3.1"><p id="p_lwl_head_1"><a name="p_lwl_head_1"></a><a name="p_lwl_head_1"></a>列名称</p>
</th>
<th class="cellrowborder" valign="top" width="75%" id="mcps1.2.3.2"><p id="p_lwl_head_2"><a name="p_lwl_head_2"></a><a name="p_lwl_head_2"></a>描述</p>
</th>
</tr>
</thead>
<tbody><tr id="row_lwl_1"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.3.1 "><p id="p_lwl_1_1"><a name="p_lwl_1_1"></a><a name="p_lwl_1_1"></a>Lock Name</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.3.2 "><p id="p_lwl_1_2"><a name="p_lwl_1_2"></a><a name="p_lwl_1_2"></a>轻量级锁（LWLock）名称。</p>
</td>
</tr>
<tr id="row_lwl_2"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.3.1 "><p id="p_lwl_2_1"><a name="p_lwl_2_1"></a><a name="p_lwl_2_1"></a>Total Requests</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.3.2 "><p id="p_lwl_2_2"><a name="p_lwl_2_2"></a><a name="p_lwl_2_2"></a>总请求次数，为四类获取结果之和：Acquired NoWait + Failed NoWait + Acquired Wait + Failed Wait。</p>
</td>
</tr>
<tr id="row_lwl_3"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.3.1 "><p id="p_lwl_3_1"><a name="p_lwl_3_1"></a><a name="p_lwl_3_1"></a>Acquired NoWait</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.3.2 "><p id="p_lwl_3_2"><a name="p_lwl_3_2"></a><a name="p_lwl_3_2"></a>非等待获得锁次数。</p>
</td>
</tr>
<tr id="row_lwl_4"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.3.1 "><p id="p_lwl_4_1"><a name="p_lwl_4_1"></a><a name="p_lwl_4_1"></a>Pct Acq NoWait</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.3.2 "><p id="p_lwl_4_2"><a name="p_lwl_4_2"></a><a name="p_lwl_4_2"></a>非等待获得锁次数占总请求次数的百分比。</p>
</td>
</tr>
<tr id="row_lwl_5"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.3.1 "><p id="p_lwl_5_1"><a name="p_lwl_5_1"></a><a name="p_lwl_5_1"></a>Failed NoWait</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.3.2 "><p id="p_lwl_5_2"><a name="p_lwl_5_2"></a><a name="p_lwl_5_2"></a>非等待未获得锁次数（条件获取失败）。</p>
</td>
</tr>
<tr id="row_lwl_6"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.3.1 "><p id="p_lwl_6_1"><a name="p_lwl_6_1"></a><a name="p_lwl_6_1"></a>Pct Fail NoWait</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.3.2 "><p id="p_lwl_6_2"><a name="p_lwl_6_2"></a><a name="p_lwl_6_2"></a>非等待未获得锁次数占总请求次数的百分比。</p>
</td>
</tr>
<tr id="row_lwl_7"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.3.1 "><p id="p_lwl_7_1"><a name="p_lwl_7_1"></a><a name="p_lwl_7_1"></a>Acquired Wait</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.3.2 "><p id="p_lwl_7_2"><a name="p_lwl_7_2"></a><a name="p_lwl_7_2"></a>等待获得锁次数。</p>
</td>
</tr>
<tr id="row_lwl_8"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.3.1 "><p id="p_lwl_8_1"><a name="p_lwl_8_1"></a><a name="p_lwl_8_1"></a>Pct Acq Wait</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.3.2 "><p id="p_lwl_8_2"><a name="p_lwl_8_2"></a><a name="p_lwl_8_2"></a>等待获得锁次数占总请求次数的百分比。</p>
</td>
</tr>
<tr id="row_lwl_9"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.3.1 "><p id="p_lwl_9_1"><a name="p_lwl_9_1"></a><a name="p_lwl_9_1"></a>Failed Wait</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.3.2 "><p id="p_lwl_9_2"><a name="p_lwl_9_2"></a><a name="p_lwl_9_2"></a>等待未获得锁次数（超时/取消）。</p>
</td>
</tr>
<tr id="row_lwl_10"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.3.1 "><p id="p_lwl_10_1"><a name="p_lwl_10_1"></a><a name="p_lwl_10_1"></a>Pct Fail Wait</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.3.2 "><p id="p_lwl_10_2"><a name="p_lwl_10_2"></a><a name="p_lwl_10_2"></a>等待未获得锁次数占总请求次数的百分比。</p>
</td>
</tr>
<tr id="row_lwl_11"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.3.1 "><p id="p_lwl_11_1"><a name="p_lwl_11_1"></a><a name="p_lwl_11_1"></a>Total Wait us</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.3.2 "><p id="p_lwl_11_2"><a name="p_lwl_11_2"></a><a name="p_lwl_11_2"></a>总等待时间（微秒），为两次快照之间的差分值。</p>
</td>
</tr>
<tr id="row_lwl_12"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.3.1 "><p id="p_lwl_12_1"><a name="p_lwl_12_1"></a><a name="p_lwl_12_1"></a>Avg Wait us</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.3.2 "><p id="p_lwl_12_2"><a name="p_lwl_12_2"></a><a name="p_lwl_12_2"></a>平均等待时间（微秒），计算公式为 Total Wait us / (Acquired Wait + Failed Wait)，即按实际发生的等待（含失败等待）平均。</p>
</td>
</tr>
</tbody>
</table>

## Lock Event Top 10

Lock Event Top 10 统计当前节点常规锁（Lock）的活动信息，分别按**总等待时间**和**请求次数**排序，展示排名前 10 的 Lock 锁。该数据来源于 WDR 快照中 `snap_global_wait_events` 表的差分计算结果（`type = 'LOCK_EVENT'`），用于定位表锁、行锁、事务锁、咨询锁等常规锁竞争热点。

Lock Event Top 10列名称及描述如下表所示。

**表 2**  Lock Event Top 10报表主要内容

<a name="table_lock_event_top10"></a>
<table><thead align="left"><tr id="row_lk_head"><th class="cellrowborder" valign="top" width="25%" id="mcps1.2.5.1"><p id="p_lk_head_1"><a name="p_lk_head_1"></a><a name="p_lk_head_1"></a>列名称</p>
</th>
<th class="cellrowborder" valign="top" width="75%" id="mcps1.2.5.2"><p id="p_lk_head_2"><a name="p_lk_head_2"></a><a name="p_lk_head_2"></a>描述</p>
</th>
</tr>
</thead>
<tbody><tr id="row_lk_1"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.5.1 "><p id="p_lk_1_1"><a name="p_lk_1_1"></a><a name="p_lk_1_1"></a>Lock Name</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.5.2 "><p id="p_lk_1_2"><a name="p_lk_1_2"></a><a name="p_lk_1_2"></a>常规锁名称/类型，如 relation、transactionid、tuple、virtualxid、page、advisory、object 等。</p>
</td>
</tr>
<tr id="row_lk_4"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.5.1 "><p id="p_lk_4_1"><a name="p_lk_4_1"></a><a name="p_lk_4_1"></a>Total Requests</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.5.2 "><p id="p_lk_4_2"><a name="p_lk_4_2"></a><a name="p_lk_4_2"></a>总请求次数，为四类获取结果之和：Acquired NoWait + Failed NoWait + Acquired Wait + Failed Wait。</p>
</td>
</tr>
<tr id="row_lk_5"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.5.1 "><p id="p_lk_5_1"><a name="p_lk_5_1"></a><a name="p_lk_5_1"></a>Acquired NoWait</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.5.2 "><p id="p_lk_5_2"><a name="p_lk_5_2"></a><a name="p_lk_5_2"></a>非等待获得锁次数。</p>
</td>
</tr>
<tr id="row_lk_6"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.5.1 "><p id="p_lk_6_1"><a name="p_lk_6_1"></a><a name="p_lk_6_1"></a>Pct Acq NoWait</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.5.2 "><p id="p_lk_6_2"><a name="p_lk_6_2"></a><a name="p_lk_6_2"></a>非等待获得锁次数占总请求次数的百分比。</p>
</td>
</tr>
<tr id="row_lk_7"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.5.1 "><p id="p_lk_7_1"><a name="p_lk_7_1"></a><a name="p_lk_7_1"></a>Failed NoWait</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.5.2 "><p id="p_lk_7_2"><a name="p_lk_7_2"></a><a name="p_lk_7_2"></a>非等待未获得锁次数（条件获取失败）。</p>
</td>
</tr>
<tr id="row_lk_8"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.5.1 "><p id="p_lk_8_1"><a name="p_lk_8_1"></a><a name="p_lk_8_1"></a>Pct Fail NoWait</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.5.2 "><p id="p_lk_8_2"><a name="p_lk_8_2"></a><a name="p_lk_8_2"></a>非等待未获得锁次数占总请求次数的百分比。</p>
</td>
</tr>
<tr id="row_lk_9"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.5.1 "><p id="p_lk_9_1"><a name="p_lk_9_1"></a><a name="p_lk_9_1"></a>Acquired Wait</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.5.2 "><p id="p_lk_9_2"><a name="p_lk_9_2"></a><a name="p_lk_9_2"></a>等待获得锁次数。</p>
</td>
</tr>
<tr id="row_lk_10"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.5.1 "><p id="p_lk_10_1"><a name="p_lk_10_1"></a><a name="p_lk_10_1"></a>Pct Acq Wait</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.5.2 "><p id="p_lk_10_2"><a name="p_lk_10_2"></a><a name="p_lk_10_2"></a>等待获得锁次数占总请求次数的百分比。</p>
</td>
</tr>
<tr id="row_lk_11"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.5.1 "><p id="p_lk_11_1"><a name="p_lk_11_1"></a><a name="p_lk_11_1"></a>Failed Wait</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.5.2 "><p id="p_lk_11_2"><a name="p_lk_11_2"></a><a name="p_lk_11_2"></a>等待未获得锁次数（超时/取消）。</p>
</td>
</tr>
<tr id="row_lk_12"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.5.1 "><p id="p_lk_12_1"><a name="p_lk_12_1"></a><a name="p_lk_12_1"></a>Pct Fail Wait</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.5.2 "><p id="p_lk_12_2"><a name="p_lk_12_2"></a><a name="p_lk_12_2"></a>等待未获得锁次数占总请求次数的百分比。</p>
</td>
</tr>
<tr id="row_lk_13"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.5.1 "><p id="p_lk_13_1"><a name="p_lk_13_1"></a><a name="p_lk_13_1"></a>Total Wait us</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.5.2 "><p id="p_lk_13_2"><a name="p_lk_13_2"></a><a name="p_lk_13_2"></a>总等待时间（微秒），为两次快照之间的差分值。</p>
</td>
</tr>
<tr id="row_lk_14"><td class="cellrowborder" valign="top" width="25%" headers="mcps1.2.5.1 "><p id="p_lk_14_1"><a name="p_lk_14_1"></a><a name="p_lk_14_1"></a>Avg Wait us</p>
</td>
<td class="cellrowborder" valign="top" width="75%" headers="mcps1.2.5.2 "><p id="p_lk_14_2"><a name="p_lk_14_2"></a><a name="p_lk_14_2"></a>平均等待时间（微秒），计算公式为 Total Wait us / (Acquired Wait + Failed Wait)，即按实际发生的等待（含失败等待）平均。</p>
</td>
</tr>
</tbody>
</table>

## 统计口径说明

本章说明锁活动报表的统计口径：加锁请求的计数规则以 Lock（常规锁）为例说明，LWLock 报表的计数方式及 Avg Wait us 时长口径与之相同。

### 统计粒度为单次常规锁加锁请求

报表中的 Acquired NoWait、Failed NoWait、Acquired Wait、Failed Wait 统计的是**常规锁（heavyweight lock，即 LOCK 模块管理的锁，区别于轻量级锁 LWLock 与自旋锁）每一次加锁请求的结果**，而非 SQL 语句级别的执行结果。每次加锁请求按其获取方式（等待或非等待）与结果，**有且仅有一种**计数：

**表 3**  加锁请求结果说明

| 报表指标 | 加锁请求结果 |
|---|---|
| Acquired NoWait | 非等待方式（条件获取，即 ConditionalLock）立即获得锁授权 |
| Failed NoWait | 非等待方式请求因锁冲突未被授予 |
| Acquired Wait | 等待方式请求进入等待队列，等待后获得锁授权 |
| Failed Wait | 等待方式请求因锁等待超时或语句被取消未能获得锁 |

锁对象类型（如 relation、transactionid、tuple、advisory）与等待事件名（wait event）及 pg_locks 中的 locktype 一一对应。

### 多阶段加锁可能同时产生 Acquired 与 Failed

一条 SQL 语句的执行可能对**多种锁对象**分别发起加锁请求，因此**一条执行失败的语句可能同时产生 Acquired 与 Failed 计数**（分属不同锁对象类型）。以 `SELECT ... FOR UPDATE NOWAIT` 遇到并发更新冲突为例：

1. 语句先对 tuple 锁发起条件获取，立即获得授权 → tuple 锁 Acquired NoWait 加一；
2. 随后对 transactionid 锁发起条件获取，因持锁事务未提交而冲突失败，语句报错 → transactionid 锁 Failed NoWait 加一。

该语句在报表中同时表现为 tuple 的 Acquired NoWait 增加与 transactionid 的 Failed NoWait 增加，两者并不矛盾。测试用例的预期值不能按"语句级成功/失败"口径编写，例如不能预期"失败语句数 = 某单一锁对象的 Failed NoWait 数"。

若语句因提示位（hint bit）已置位等快路径判定无需加锁，则不会发起加锁请求，也不产生任何计数（Total Requests 不包含这类"无需加锁"的语句）。

### Total Wait us 与 Avg Wait us 的时长口径

失败等待（锁等待超时/语句取消）与成功等待同样是真实发生的等待，其时长计入统计：

- **Total Wait us**：该锁对象类型上全部等待的累计时长（快照差分值），**包含成功等待与失败等待（超时/取消）两部分**；
- **Avg Wait us**：Total Wait us / (Acquired Wait + Failed Wait)，分母为实际发生的等待次数（含失败等待），因此纯失败等待区间（Acquired Wait 为零）下 Avg 仍有定义。

该口径在报表各处保持一致：

1. **TOP 10 等待事件（按 Total Wait Time 排序）**：Avg Wait Time(us) 分母为 Acquired Wait 与 Failed Wait 之和；行过滤条件为 (Acquired Wait + Failed Wait) ≠ 0，纯失败等待事件（Acquired Wait 为零但 Failed Wait 与时长非零）**可进入 TOP 10** 并正确展示 Avg；
2. **Wait Classes by Total Wait Time（Summary）**：按等待类（wait class）汇总后的 Avg 同样以 Acquired Wait 与 Failed Wait 之和为分母；
3. **Lock Activity 统计**：Avg Wait us 分母为 Acquired Wait 与 Failed Wait 之和。

采集侧（`dbe_perf.wait_events`）口径与报表一致：`total_duration` 包含失败等待时长，`avg_duration` 分母为 `wait + failed_wait`。

**校验注意事项**：若某锁对象类型在快照差分窗口内仅有失败等待（如 700ms 锁等待超时），报表表现为 Acquired Wait 为 0、Failed Wait 为 1、Total Wait us ≈ 700000、Avg Wait us ≈ Total 值本身，属预期行为；不应以"Acquired Wait 为零则不应有时长或 Avg"作为校验预期。
