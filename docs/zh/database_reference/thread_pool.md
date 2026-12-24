---
description: 本文介绍 openGauss 线程池 的相关内容，涵盖 enable\_thread\_pool、enable\_thread\_pool\_numa\_locality 等内容。
keywords: [openGauss, 线程池, 数据库参考, enable\_thread\_pool, enable\_thread\_pool\_numa\_locality]
---

# 线程池

## enable\_thread\_pool<a name="zh-cn_topic_0283137548_zh-cn_topic_0237124743_section97160555612"></a>

**参数说明**：控制是否使用线程池功能。该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型

- on表示开启线程池功能。
- off表示不开启线程池功能。

说明： 在开启线程池下，逻辑复制连接数据库需要使用HA端口。

**默认值**：off

## enable\_thread\_pool\_numa\_locality<a name="zh-cn_topic_0283137548_section_enable_thread_pool_numa_locality"></a>

**参数说明**：控制线程池新建会话是否按接收连接的CPU所在NUMA节点进行本地化分组。该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

该参数仅在开启线程池、使用普通内核socket、且未开启enable\_gazelle\_performance\_mode时生效。开启后，数据库通过SO\_INCOMING\_CPU获取连接的接收CPU，根据该CPU所属NUMA节点，将会话分配到相同NUMA节点的ThreadPoolGroup中；如果无法获取接收CPU，或未找到匹配NUMA节点的ThreadPoolGroup，则回退到会话数最少的ThreadPoolGroup。

在Gazelle/KNET模式下，会话分组使用Gazelle/KNET提供的NUMA标识，该参数不生效。如果数据库编译或运行环境不支持NUMA，该参数开启后仍按原有策略分配会话。

**取值范围**：布尔型

- on表示开启线程池会话NUMA本地化分组。
- off表示不开启线程池会话NUMA本地化分组。

**默认值**：off

## thread\_pool\_attr<a name="zh-cn_topic_0283137548_zh-cn_topic_0237124743_section787511112134"></a>

**参数说明**：用于控制线程池功能的详细属性，该参数仅在enable\_thread\_pool打开后生效，仅sysadmin用户可以访问。该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：字符串，长度大于0

该参数分为3个部分，'thread\_num, group\_num, cpubind\_info'，这3个部分的具体含义如下：

- thread\_num：线程池中的线程总数，取值范围是0\~4096。其中0的含义是数据库根据系统CPU core的数量来自动配置线程池的线程数，如果参数值大于0，线程池中的线程数等于thread\_num。线程池大小推荐根据硬件配置设置，计算公式如下：thread\_num = CPU核数\*3\~5，thread\_num最大值为4096。
- group\_num：线程池中的线程分组个数，取值范围是0\~64。其中0的含义是数据库根据系统NUMA组的个数来自动配置线程池的线程分组个数，如果参数值大于0，线程池中的线程组个数等于group\_num。
- cpubind\_info：线程池是否绑核的配置参数。可选择的配置方式有：1. '\(nobind\)' ，线程不做绑核；2. '\(allbind\)'，利用当前系统所有能查询到的CPU core做线程绑核；3. '\(nodebind: 1, 2\)'，利用NUMA组1，2中的CPU core进行绑核；4. '\(cpubind: 0-30\)'，利用0-30号CPU core进行绑核；5. '\(numabind: 0-30\)'，在NUMA组内利用0-30号CPU core进行绑核。该参数不区分大小写。

**默认值**：'16, 2, \(nobind\)'

> [!TIP]须知
>
> - 线程池中的线程数为固定配置值，正常运行期间不随负载变化，线程池动态扩缩容机制触发条件参见[支持线程池高并发](../characteristic_description/high_concurrency_of_thread_pools.md)。

## thread_pool_stream_attr<a name="section654783321597"></a>

**参数说明**： 用于控制stream线程池功能的详细属性，stream线程只在DN生效，该参数仅在enable_thread_pool打开后生效，仅sysadmin用户可以访问。该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串，长度大于0

该参数分为4个部分，'stream_thread_num, stream_proc_ratio ,group_num ,cpubind_info'，这4个部分的具体含义如下：

- stream_thread_num：stream线程池中的线程总数，取值范围是0~4096。其中0的含义是数据库根据系统CPU core的数量来自动配置线程池的线程数，如果参数值大于0，线程池中的线程数等于stream_thread_num。线程池大小推荐根据硬件配置设置，计算公式如下：stream_thread_num = CPU核数*3~5，stream_thread_num最大值为4096。
- stream_proc_ratio：预留给stream线程的proc数量比例，浮点类型，取值范围是(0, 8]，即大于0且小于等于8，默认为0.2，预留proc计算方式为：stream_proc_ratio * stream_thread_num。取值超出该范围时，数据库启动失败并报错。
- group_num：线程池中的线程分组个数，取值范围是0~64。其中0的含义是数据库根据系统NUMA组的个数来自动配置线程池的线程分组个数，如果参数值大于0，线程池中的线程组个数等于group_num。thread_pool_stream_attr的group_num需与thread_pool_attr的group_num配置和使用保持一致，若设置为不同值，以thread_pool_attr的group_num为准。
- cpubind_info：线程池是否绑核的配置参数。可选择的配置方式有：1. '(nobind)' ，线程不做绑核；2. '(allbind)'，利用当前系统所有能查询到的CPU core做线程绑核；3. '(nodebind: 1, 2)'，利用NUMA组1,2中的CPU core进行绑核；4. '(cpubind: 0-30)'，利用0-30号CPU core进行绑核；5. '(numabind: 0-30)'，在NUMA组内利用0-30号CPU core进行绑核。该参数不区分大小写。thread_pool_stream_attr的cpubind_info需与thread_pool_attr的cpubind_info配置和使用保持一致，若设置为不同值，以thread_pool_attr的cpubind_info为准。

**默认值**：

stream_thread_num：16

stream_proc_ratio：0.2

group_num、cpubind_info：参见[thread_pool_attr](thread_pool.md#zh-cn_topic_0283137548_zh-cn_topic_0237124743_section787511112134)。

## resilience_threadpool_reject_cond

**参数说明**：用于控制线程池过载逃生的堆积会话数占比。该参数仅在GUC参数use_workload_manager和enable_thread_pool打开时生效。该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：字符串，长度大于0

该参数分为recover_threadpool_percent、overload_threadpool_percent 2部分，这2个部分的具体含义如下：

- recover_threadpool_percent：线程池恢复正常状态的接入会话占线程池初始设置线程数的百分比，当已经接入的会话数小于线程池初始设置数乘以该值对应的百分比后，停止过载逃生并放开新连接接入，取值为0~INT_MAX，设置为多少表示百分之多少。
- overload_threadpool_percent：线程池过载时的接入会话占线程池初始设置线程数的百分比，当已经接入的会话数大于线程池初始设置数乘以该值对应的百分比后，表示当前线程池已经过载，触发过载逃生kill会话并禁止新连接接入，取值为0~INT_MAX，设置为多少表示百分之多少。
- 两个部分的取值需满足recover_threadpool_percent小于overload_threadpool_percent；二者同时为0时表示关闭该功能，不满足该关系（例如设置为'200,100'）时，设置参数会报invalid input syntax错误。

**默认值**：'0,0'，表示关闭线程池逃生功能。

**示例：**

```
resilience_threadpool_reject_cond = '100,200'
```

表示已经堆积的会话数超过线程池初始设置的线程数的200%后禁止新连接接入并kill堆积的会话，kill会话过程中会话数恢复到线程池初始设置的线程数的100%以下时停止kill会话并允许新连接接入。

> [!TIP]须知
>
> - 已经堆积的会话数可以通过查询pg_stat_activity视图有多少条数据获得，需要过滤少量后台线程；线程池设置的初试线程池线程数目可以通过查询thread_pool_attr参数获得。
> - 该参数如果设置的百分比过小，则会频繁触发线程池过载逃生流程，会使正在执行的会话被强制退出，新连接短时间接入失败，需要根据实际线程池使用情况慎重设置。
