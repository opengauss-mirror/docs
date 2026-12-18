---
description: This document describes Thread Pool in openGauss, covering topics such as enable\_thread\_pool, enable\_thread\_pool\_numa\_locality.
keywords: [openGauss, Thread Pool, database reference, enable\_thread\_pool, enable\_thread\_pool\_numa\_locality]
---

# Thread Pool<a name="EN-US_TOPIC_0000001130026843"></a>

## enable\_thread\_pool<a name="en-us_topic_0283137548_en-us_topic_0237124743_section97160555612"></a>

**Parameter description**: Specifies whether to enable the thread pool function. This parameter is a POSTMASTER parameter. Set it based on instructions provided in  [Table 1](../database_administration_guide/reset_parameters.md#en-us_topic_0283137176_en-us_topic_0237121562_en-us_topic_0059777490_t91a6f212010f4503b24d7943aed6d846).

**Value range**: Boolean

- **on**  indicates that the thread pool function is enabled.
- **off**  indicates that the thread pool function is disabled.

**Default value**:  **off**

## enable\_thread\_pool\_numa\_locality<a name="en-us_topic_0283137548_section_enable_thread_pool_numa_locality"></a>

**Parameter description**: Specifies whether to localize new thread pool sessions based on the NUMA node of the CPU that receives the connection. This parameter is a POSTMASTER parameter. Set it based on instructions provided in  [Table 1](../database_administration_guide/reset_parameters.md#en-us_topic_0283137176_en-us_topic_0237121562_en-us_topic_0059777490_t91a6f212010f4503b24d7943aed6d846).

This parameter takes effect only when the thread pool function is enabled, kernel sockets are used, and **enable\_gazelle\_performance\_mode** is set to **off**. After this parameter is enabled, openGauss obtains the receiving CPU of a connection by using **SO\_INCOMING\_CPU**, derives the NUMA node of the CPU, and dispatches the session to the ThreadPoolGroup on the same NUMA node. If the receiving CPU cannot be obtained or no ThreadPoolGroup matches the NUMA node, openGauss falls back to dispatching the session to the ThreadPoolGroup with the fewest sessions.

In Gazelle/KNET mode, session dispatching uses the NUMA identifier provided by Gazelle/KNET, and this parameter does not take effect. If the database build or runtime environment does not support NUMA, sessions are still dispatched using the original policy even when this parameter is enabled.

**Value range**: Boolean

- **on**  indicates that NUMA-local session dispatching in the thread pool is enabled.
- **off**  indicates that NUMA-local session dispatching in the thread pool is disabled.

**Default value**:  **off**

## thread\_pool\_attr<a name="en-us_topic_0283137548_en-us_topic_0237124743_section787511112134"></a>

**Parameter description**: Specifies the detailed attributes of the thread pool function. This parameter is valid only when  **enable\_thread\_pool**  is set to  **on**. Only the sysadmin user can access this parameter. This parameter is a POSTMASTER parameter. Set it based on instructions provided in  [Table 1](../database_administration_guide/reset_parameters.md#en-us_topic_0283137176_en-us_topic_0237121562_en-us_topic_0059777490_t91a6f212010f4503b24d7943aed6d846).

**Value range**: a string, consisting of one or more characters

This parameter consists of three parts: thread\_num, group\_num, and cpubind\_info. The meanings of the three parts are as follows:

- **thread\_num**  indicates the total number of threads in the thread pool. The value ranges from 0 to 4096. The value  **0**  indicates that the database automatically configures the number of threads in the thread pool based on the number of CPU cores. If the value is greater than  **0**, the number of threads in the thread pool is the same as the value of  **thread\_num**. You are advised to set the thread pool size based on the hardware configuration. The formula is as follows: Value of  **thread\_num**  = Number of CPU cores x 3–5. The maximum value of  **thread\_num**  is  **4096**.
- **group\_num**  indicates the number of thread groups in the thread pool. The value ranges from 0 to 64. The value  **0**  indicates that the database automatically configures the number of thread groups in the thread pool based on the number of NUMA groups. If the value is greater than  **0**, the number of thread groups in the thread pool is the same as the value of  **group\_num**.
- **cpubind\_info**  indicates whether the thread pool is bound to a core. The available configuration modes are as follows: 1.  **'\(nobind\)'**: The thread is not bound to a core. 2.  **'\(allbind\)'**: Use all CPU cores that can be queried in the current system to bind threads. 3.  **'\(nodebind: 1, 2\)'**: Use the CPU cores in NUMA groups 1 and 2 to bind threads. 4.  **'\(cpubind: 0-30\)'**: Use CPU cores 0 to 30 to bind threads. 5.  **'\(numabind: 0-30\)'**: Use CPU cores 0 to 30 in the NUMA group to bind threads. This parameter is case-insensitive.

**Default value**:  **'16, 2, \(nobind\)'**

## thread\_pool\_stream\_attr<a name="section4304555165418"></a>

**Parameter description**: Specifies the detailed attributes of the stream thread pool function. This parameter is valid only when  **enable\_thread\_pool**  is set to  **on**. Only the  **sysadmin**  user can access this parameter. This parameter is a POSTMASTER parameter. Set it based on instructions provided in  [Table 1](../database_administration_guide/reset_parameters.md#en-us_topic_0283137176_en-us_topic_0237121562_en-us_topic_0059777490_t91a6f212010f4503b24d7943aed6d846).

**Value range**: a string, consisting of one or more characters

This parameter consists of four parts:  **'stream\_thread\_num, stream\_proc\_ratio ,group\_num ,cpubind\_info'**. The meanings of the four parts are as follows:

- **stream\_thread\_num**  indicates the total number of threads in the stream thread pool. The value ranges from 0 to 4096. The value  **0**  indicates that the database automatically configures the number of threads in the thread pool based on the number of CPU cores. If the value is greater than  **0**, the number of threads in the thread pool is the same as the value of  **stream\_thread\_num**. You are advised to set the thread pool size based on the hardware configuration. The formula is as follows: Value of  **stream\_thread\_num**  = Number of CPU cores x 3–5. The maximum value of  **stream\_thread\_num**  is  **4096**.
- **stream\_proc\_ratio**  indicates the ratio of proc resources reserved for stream threads. The value is a floating point number. The value ranges from 0 (exclusive) to 8 (inclusive). The default value is  **0.2**. The reserved proc resources are calculated as follows:  **stream\_proc\_ratio**  x  **stream\_thread\_num**. If the value is out of this range, the database fails to start and an error is reported.
- **group\_num**  indicates the number of thread groups in the thread pool. The value ranges from 0 to 64. The value  **0**  indicates that the database automatically configures the number of thread groups in the thread pool based on the number of NUMA groups. If the value is greater than  **0**, the number of thread groups in the thread pool is the same as the value of  **group\_num**. The  **group\_num**  of  **thread\_pool\_stream\_attr**  must be consistent with that of  **thread\_pool\_attr**. If they are different, the value of  **thread\_pool\_attr**  prevails.
- **cpubind\_info**  indicates whether the thread pool is bound to a core. The available configuration modes are as follows: 1.  **'\(nobind\)'**: The thread is not bound to a core. 2.  **'\(allbind\)'**: Use all CPU cores that can be queried in the current system to bind threads. 3.  **'\(nodebind: 1, 2\)'**: Use the CPU cores in NUMA groups 1 and 2 to bind threads. 4.  **'\(cpubind: 0-30\)'**: Use CPU cores 0 to 30 to bind threads. 5.  **'\(numabind: 0-30\)'**: Use CPU cores 0 to 30 in the NUMA group to bind threads. This parameter is case-insensitive. The  **cpubind\_info**  of  **thread\_pool\_stream\_attr**  must be consistent with that of  **thread\_pool\_attr**. If they are different, the value of  **thread\_pool\_attr**  prevails.

**Default value**:

- **stream\_thread\_num**:  **16**
- **stream\_proc\_ratio**:  **0.2**
- **group\_num**  and  **cpubind\_info**: see  **thread\_pool\_attr**.

## resilience\_threadpool\_reject\_cond

**Parameter description**: Specifies the percentage of stacked sessions for thread pool overload escape. This parameter takes effect only when  **use\_workload\_manager**  and  **enable\_thread\_pool**  are enabled. This parameter is a SIGHUP parameter. Set it based on instructions provided in  [Table 1](../database_administration_guide/reset_parameters.md#en-us_topic_0283137176_en-us_topic_0237121562_en-us_topic_0059777490_t91a6f212010f4503b24d7943aed6d846).

**Value range**: a string, consisting of one or more characters

This parameter consists of two parts:  **recover\_threadpool\_percent**  and  **overload\_threadpool\_percent**. The meanings of the two parts are as follows:

- **recover\_threadpool\_percent**: percentage of sessions that can be connected to the thread pool in normal state to the number of threads initially set for the thread pool. When the number of connected sessions is less than the initially set number of threads multiplied by this percentage, the overload escape is stopped and new connections are allowed. The value ranges from 0 to INT_MAX, and the value indicates a percentage.
- **overload\_threadpool\_percent**: percentage of sessions that can be connected to the thread pool in overload state to the number of threads initially set for the thread pool. When the number of connected sessions is greater than the initially set number of threads multiplied by this percentage, the thread pool is overloaded, the overload escape is triggered to kill sessions, and new connections are prohibited. The value ranges from 0 to INT_MAX, and the value indicates a percentage.
- The values of the two parameters must satisfy that  **recover\_threadpool\_percent**  is less than  **overload\_threadpool\_percent**. When both are  **0**, the function is disabled. If this relationship is not satisfied (for example, set to  **'200,100'**), an invalid input syntax error is reported when setting the parameter.

**Default value**:  **'0,0'**, indicating that the thread pool overload escape function is disabled.

**Example**:

```
resilience_threadpool_reject_cond = '100,200'
```

This indicates that when the number of stacked sessions exceeds 200% of the number of threads initially set for the thread pool, new connections are prohibited and stacked sessions are killed. During the killing process, when the number of sessions falls below 100% of the initially set number of threads, the killing is stopped and new connections are allowed.

> [!TIP]NOTE
>
> - The number of stacked sessions can be obtained by querying the  **pg\_stat\_activity**  view, excluding a small number of background threads. The number of threads initially set for the thread pool can be obtained by querying the  **thread\_pool\_attr**  parameter.
> - If the percentage is set too small, the thread pool overload escape process will be triggered frequently, which will forcibly exit running sessions and cause new connections to fail within a short period of time. Set this parameter based on actual thread pool usage.
