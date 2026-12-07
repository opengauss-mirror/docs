# 发送端服务器<a name="ZH-CN_TOPIC_0289900253"></a>

## max\_wal\_senders<a name="zh-cn_topic_0283137693_zh-cn_topic_0237124712_zh-cn_topic_0059777860_s197194d979964a63a01b4b9fc15b0053"></a>

**参数说明**： 指定事务日志发送进程的并发连接最大数量。不可大于等于[max\_connections](connection_settings.md#zh-cn_topic_0283136886_zh-cn_topic_0237124695_zh-cn_topic_0059777636_sa723b719fa70453bb7ec27f323d41c79)。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

>[!TIP]须知
>
>[wal\_level](settings.md#zh-cn_topic_0283137354_zh-cn_topic_0237124707_zh-cn_topic_0059778393_s2c76f5957066407a959191148f2c780f)必须设置为archive、hot\_standby或者logical以允许备机的连接。

**取值范围**：整型，0 ～ 1024（建议取值范围：8 \~ 100）

>[!NOTE]说明
>
>只有当使用单DN实例无主备场景下才可以设置0。

**默认值**： 16

## wal\_keep\_segments<a name="zh-cn_topic_0283137693_zh-cn_topic_0237124712_zh-cn_topic_0059777860_sf1f97e9d2e034746932686e8578c975e"></a>

**参数说明**： Xlog日志文件段数量。设置“pg\_xlog”目录下保留事务日志文件的最小数目，备机通过获取主机的日志进行流复制。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 整型，2 \~ INT\_MAX

**默认值**： 16

**设置建议：**

- 当服务器开启日志归档或者从检查点恢复时，保留的日志文件数量可能大于wal\_keep\_segments设定的值。
- 如果此参数设置过小，则在备机请求事务日志时，此事务日志可能已经被产生的新事务日志覆盖，导致请求失败，主备关系断开。
- 当双机为异步传输时，以COPY方式连续导入4G以上数据需要增大wal\_keep\_segments配置。以T6000单板为例，如果导入数据量为50G，建议调整参数为1000。您可以在导入完成并且日志同步正常后，动态恢复此参数设置。
- 若synchronous\_commit级别小于LOCAL\_FLUSH，重建备机时，建议调大改参数为1000，避免重建过程中，主机日志回收导致重建失败。

## wal\_sender\_timeout<a name="zh-cn_topic_0283137693_zh-cn_topic_0237124712_zh-cn_topic_0059777860_s909a994d7a9044d89d62e7028cf3bb65"></a>

**参数说明**： 设置本端等待事务日志接收端接收日志的最大等待时间。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

>[!TIP]须知
>
>- 如果主机数据较大，重建备机数据库时需要增大此参数的值，主机数据在500G时，此参数的参考值为600s。
>- 此值不能大于wal\_receiver\_timeout或数据库重建时的超时参数。

**取值范围**： 整型，0 \~ INT\_MAX，单位为毫秒（ms）。

**默认值**： 6s

## logical\_sender\_timeout

**参数说明**： 设置本端等待逻辑日志接收端接收日志的最大等待时间。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 整型，0 \~ INT\_MAX，单位为毫秒（ms）。

**默认值**： 30s

## max\_replication\_slots<a name="zh-cn_topic_0283137693_section7322161612568"></a>

**参数说明**： 设置主机端的日志复制slot个数。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 整型，0\~262143（建议取值范围：8\~100）

**默认值**： 8

**设置建议**：

当使用双机复制、逻辑解码时，该参数值建议设为：当前物理流复制槽数+所需的逻辑复制槽数。如果实际设置值比上述建议值要小，那么可能造成这些功能不可用或异常。

- 物理流复制槽提供了一种自动化的方法来确保主节点在所有备节点或从备节点收到xlog之前，xlog不会被移除。也就是说物理流复制槽用于支撑主备HA。数据库所要的物理流复制槽数为备节点加从备的和与主节点之间的比例。例如，假设数据库高可用方案为1主、1备、1从备，则所需物理流复制槽数为2。假设数据库的高可用方案为1主3备，则所需物理流复制槽数为3。
- 目前默认不支持主备从部署方式。
- 关于逻辑复制槽数，请按如下规则考虑：
    - 一个逻辑复制槽只能解码一个数据库的修改，如果需要解码多个数据库，则需要创建多个逻辑复制槽。
    - 如果需要多路逻辑复制同步给多个目标数据库，在源端数据库需要创建多个逻辑复制槽，每个逻辑复制槽对应一条逻辑复制链路。

## enable_subscription

**参数说明**：设置是否启动发布订阅线程。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型

- on表示启动发布订阅线程。
- off表示不启动发布订阅线程。

**默认值**：off

## enable_availablezone

**参数说明**：设置本端级联备节点能否连接跨available_zone的备机。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型

- on表示级联备只能连接相同available_zone中的备机。
- off表示级联备可以连接不同available_zone中的备机。

**默认值**：off

## enable\_slot\_log<a name="zh-cn_topic_0283137693_zh-cn_topic_0059778871_s541fa3115bdb432d8ff8649e25925fe1"></a>

**参数说明**：是否开启逻辑复制槽主备同步特性。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型

- on表示开启逻辑复制槽主备同步特性。
- off表示不开启逻辑复制槽主备同步特性。

**默认值**：off

默认关闭时，逻辑复制槽不会通过该机制同步到备机。如果发布端切换后的新主机缺少订阅所用的逻辑复制槽，订阅会中断。切换前请启用槽同步，并按[订阅](../database_om_guide/subscriptions.md)中的步骤核对候选备机上的槽。

## logical_decode_options_default

**参数说明**：指定逻辑解码启动时未指定解码选项的全局默认值。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

当前支持指定的逻辑解码选项包括：parallel-decode-num, parallel-queue-size, max-txn-in-memory, max-reorderbuffer-in-memory, exclude-users。选项的意义请参考[示例：逻辑复制代码示例](../developer_guide/example_logic_replication_code.md#ZH-CN_TOPIC_0289900901)。

**取值范围**：通过逗号分隔的key=value字符串，例如：'parallel-decode-num=4,parallel-queue-size=128,exclude-users=userA'。其中空字符串表示采用程序硬编码的默认值。

**默认值**：""

## max\_changes\_in\_memory<a name="zh-cn_topic_0283137693_section16366164213497"></a>

**参数说明**：逻辑解码时单条事务在内存中缓存的DML语句数量上限。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：整型，1\~2147483647‬

**默认值**：4096

## max\_cached\_tuplebufs<a name="zh-cn_topic_0283137693_section134501848125220"></a>

**参数说明**：逻辑解码时总元组信息在内存中缓存的数量上限。建议设置为[max\_changes\_in\_memory](#zh-cn_topic_0283137693_section16366164213497)的两倍以上。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：整型，1\~2147483647‬

**默认值**：8192

## enable\_wal\_shipping\_compression<a name="section1767245331318"></a>

**参数说明**： 在流式容灾模式下设置启动跨集群日志压缩功能。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型

该参数仅作用于流式容灾中跨集群传输的一对walsender与walreceiver中，在主集群上配置。

- true 表示打开流式容灾跨集群日志压缩
- false 表示关闭流式容灾跨集群日志压缩

**默认值**： false

>[!NOTE]说明
>
>轻量版场景下，openGauss中容灾场景不可用。

## repl\_auth\_mode<a name="section69221497161"></a>

**参数说明**： 设置主备复制和备机重建的验证模式。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

>[!TIP]须知
>
>- 如果主机上开启了UUID验证功能、且配置了非空字符串的repl\_uuid验证码，那么备机也需要开启UUID验证功能、且配置相同的repl\_uuid验证码，否则主备日志复制和备机重建请求将被主机拒绝。
>- 该参数支持SIGHUP动态加载新值。修改之后，不影响已建连的主备连接，对后续主备复制请求和主备重建请求生效。
>- 支持Quorum、DCF协议下的备机重建验证；支持Quorum协议下的主备复制验证；不支持DCF协议下的主备复制验证。
>- UUID验证功能主要为了防止主、备误连导致的数据串扰和污染，不是用于安全目的。
>- 该参数不支持主、备间自动同步。

**取值范围**：枚举类型

- off 表示关闭UUID验证功能。
- default 表示关闭UUID验证功能。
- uuid 表示开启UUID验证功能。

**默认值**： default

## repl\_uuid<a name="section528554210288"></a>

**参数说明**： 设置用于主备UUID验证的UUID码。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

>[!TIP]须知
>
>- 如果主机上开启了UUID验证功能、且配置了非空字符串的repl\_uuid验证码，那么备机也需要开启UUID验证功能、且配置相同的repl\_uuid验证码，否则主备日志复制和备机重建请求将被主机拒绝。
>- 该参数支持SIGHUP动态加载新值。修改之后，不影响已建连的主备连接，对后续主备复制请求和主备重建请求生效。
>- 支持Quorum、DCF协议下的备机重建验证；支持Quorum协议下的主备复制验证；不支持DCF协议下的主备复制验证。
>- UUID验证功能主要为了防止主、备误连导致的数据串扰和污染，不是用于安全目的。
>- 该参数不支持主、备间自动同步。

**取值范围**：字符串类型。长度0 – 63个字符，字母和数字的组合，大小写不敏感，内部统一转换为小写存储。空字符串表示不启用UUID验证功能。

**默认值**： 空字符串

## replconninfo1<a name="zh-cn_topic_0283137693_zh-cn_topic_0237124712_zh-cn_topic_0059777860_se4d237ddf6e7410182aa0936da9d54ed"></a>

**参数说明**： 设置本端侦听和鉴权的第一个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第一个节点信息。

**默认值**： 空字符串

>[!NOTE]说明
>
>例如：replconninfo1='localhost=10.145.130.2 localport=12211 remotehost=10.145.130.3 remoteport=12212 sslmode=verify-ca'
>
>- sslmode参数含义[表1](#table6171141317597)。
>- localhost、localport顺序不可颠倒，remotehost，remoteport同理。

**表 1**  sslmode参数含义

<a name="table6171141317597"></a>
<table><thead align="left"><tr id="row8173213195911"><th class="cellrowborder" valign="top" width="12.809999999999999%" id="mcps1.2.3.1.1"><p id="p10174141335914"><a name="p10174141335914"></a><a name="p10174141335914"></a>参数</p>
</th>
<th class="cellrowborder" valign="top" width="87.19%" id="mcps1.2.3.1.2"><p id="p28201061414"><a name="p28201061414"></a><a name="p28201061414"></a>含义</p>
</th>
</tr>
</thead>
<tbody><tr id="row71747136590"><td class="cellrowborder" valign="top" width="12.809999999999999%" headers="mcps1.2.3.1.1 "><p id="p161741413125913"><a name="p161741413125913"></a><a name="p161741413125913"></a>sslmode</p>
</td>
<td class="cellrowborder" valign="top" width="87.19%" headers="mcps1.2.3.1.2 "><p id="p137425181408"><a name="p137425181408"></a><a name="p137425181408"></a>数据库开启SSL链路加密后，表示允许备节点通过SSL连接数据库，在备节点连接数据库时，请根据以下场景选择SSL mode参数的取值。</p>
<a name="ul1291554817184"></a><a name="ul1291554817184"></a><ul id="ul1291554817184"><li>disable：只尝试非SSL连接。</li><li>allow：首先尝试非SSL连接，如果连接失败，再尝试SSL连接。</li><li>prefer：首先尝试SSL连接，如果连接失败，将尝试非SSL连接。</li><li>require：只对数据链路加密，并不验证数据库的真实性。</li><li>verify-ca：加密数据链路，同时验证数据库的真实性。</li><li>verify-full：加密数据链路，验证数据库的真实性，并且验证服务器是否具有由可信任的证书机构签发的证书，以及验证服务器主机名是否与证书中的一致。</li><li><span id="text1511123254911"><a name="text1511123254911"></a><a name="text1511123254911"></a>轻量版</span>场景下推荐使用verify-ca参数值，其他不能识别的值，会默认按照prefer处理。</li></ul>
</td>
</tr>
</tbody>
</table>

## replconninfo2<a name="zh-cn_topic_0283137693_zh-cn_topic_0237124712_zh-cn_topic_0059777860_s01420b1b22454611b55a523555429058"></a>

**参数说明**： 设置本端侦听和鉴权的第二个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第二个节点信息。

**默认值**： 空字符串

## replconninfo3<a name="zh-cn_topic_0283137693_zh-cn_topic_0237124712_section8514121012410"></a>

**参数说明**： 设置本端侦听和鉴权的第三个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第三个节点信息。

**默认值**： 空字符串

## replconninfo4<a name="zh-cn_topic_0283137693_zh-cn_topic_0237124712_section961005915410"></a>

**参数说明**： 设置本端侦听和鉴权的第四个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第四个节点信息。

**默认值**： 空字符串

## replconninfo5<a name="zh-cn_topic_0283137693_zh-cn_topic_0237124712_section1573419505515"></a>

**参数说明**： 设置本端侦听和鉴权的第五个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第五个节点信息。

**默认值**： 空字符串

## replconninfo6<a name="zh-cn_topic_0283137693_zh-cn_topic_0237124712_section1136279965"></a>

**参数说明**： 设置本端侦听和鉴权的第六个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第六个节点信息。

**默认值**： 空字符串

## replconninfo7<a name="zh-cn_topic_0283137693_zh-cn_topic_0237124712_section10707131718617"></a>

**参数说明**： 设置本端侦听和鉴权的第七个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第七个节点信息。

**默认值**： 空字符串

## replconninfo8<a name="section67981447114611"></a>

**参数说明**： 设置本端侦听和鉴权的第八个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第八个节点信息。

**默认值**： 空字符串

## replconninfo9<a name="section2022343663619"></a>

**参数说明**： 设置本端侦听和鉴权的第九个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第九个节点信息。

**默认值**： 空字符串

## replconninfo10<a name="section1031583915367"></a>

**参数说明**： 设置本端侦听和鉴权的第十个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第十个节点信息。

**默认值**： 空字符串

## replconninfo11<a name="section2085818462368"></a>

**参数说明**： 设置本端侦听和鉴权的第十一个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第十一个节点信息。

**默认值**： 空字符串

## replconninfo12<a name="section167129118388"></a>

**参数说明**： 设置本端侦听和鉴权的第十二个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第十二个节点信息。

**默认值**： 空字符串

## replconninfo13<a name="section7670163183812"></a>

**参数说明**： 设置本端侦听和鉴权的第十三个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第十三个节点信息。

**默认值**： 空字符串

## replconninfo14<a name="section936818719387"></a>

**参数说明**： 设置本端侦听和鉴权的第十四个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第十四个节点信息。

**默认值**： 空字符串

## replconninfo15<a name="section418813119380"></a>

**参数说明**： 设置本端侦听和鉴权的第十五个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第十五个节点信息。

**默认值**： 空字符串

## replconninfo16<a name="section7545413193813"></a>

**参数说明**： 设置本端侦听和鉴权的第十六个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第十六个节点信息。

**默认值**： 空字符串

## replconninfo17<a name="section362914154381"></a>

**参数说明**： 设置本端侦听和鉴权的第十七个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第十七个节点信息。

**默认值**： 空字符串

## replconninfo18<a name="section2376111783814"></a>

**参数说明**： 设置本端侦听和鉴权的第十八个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第十八个节点信息。

**默认值**： 空字符串

## cross\_cluster\_replconninfo1<a name="section354985375319"></a>

**参数说明**： 设置跨集群的本端侦听和鉴权的第一个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第一个节点信息。

**默认值**： 空字符串

## cross\_cluster\_replconninfo2<a name="section16549175305316"></a>

**参数说明**： 设置跨集群的本端侦听和鉴权的第二个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第二个节点信息。

**默认值**： 空字符串

## cross\_cluster\_replconninfo3<a name="section655065375310"></a>

**参数说明**： 设置跨集群的本端侦听和鉴权的第三个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第三个节点信息。

**默认值**： 空字符串

## cross\_cluster\_replconninfo4<a name="section95504535538"></a>

**参数说明**： 设置跨集群的本端侦听和鉴权的第四个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第四个节点信息。

**默认值**： 空字符串

## cross\_cluster\_replconninfo5<a name="section1550175310534"></a>

**参数说明**： 设置跨集群的本端侦听和鉴权的第五个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第五个节点信息。

**默认值**： 空字符串

## cross\_cluster\_replconninfo6<a name="section2550105395315"></a>

**参数说明**： 设置跨集群的本端侦听和鉴权的第六个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第六个节点信息。

**默认值**： 空字符串

## cross\_cluster\_replconninfo7<a name="section1955045305317"></a>

**参数说明**： 设置跨集群的本端侦听和鉴权的第七个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第七个节点信息。

**默认值**： 空字符串

## cross\_cluster\_replconninfo8<a name="section755035345315"></a>

**参数说明**： 设置跨集群的本端侦听和鉴权的第八个节点信息。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置第八个节点信息。

**默认值**： 空字符串

## available\_zone<a name="section1567713155312"></a>

**参数说明**： 设置本端节点所在区域信息。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串。其中空字符串表示没有配置节点信息。

**默认值**： 空字符串

## max\_keep\_log\_seg<a name="section1657933731116"></a>

**参数说明**： 流控参数，逻辑复制在DN本地会解析物理日志转换成逻辑日志，当未被解析的物理日志文件数量大于该参数时会触发限流。此参数为0表示关闭限流功能。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 整型，0 \~ 2147483647。

**默认值**： 0
