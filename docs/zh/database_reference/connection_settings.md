---
description: 本文介绍 openGauss 连接设置 的相关内容，涵盖 light\_comm、listen\_addresses 等内容。
keywords: [openGauss, 连接设置, 数据库参考, light\_comm, listen\_addresses]
---

# 连接设置

介绍设置客户端和服务器连接方式相关的参数。

## light\_comm

**参数说明**： 指定服务器是否使用轻量通信方式

该参数指定服务器是否使用基于轻量锁和非阻塞socket的通信方式。该参数属于POSTMASTER类型参数。请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：

- ON / TRUE：表示使用轻量通信方式
- OFF / FALSE：表示不使用轻量通信方式。

**默认值**： OFF / FALSE

## listen\_addresses<a name="zh-cn_topic_0283136886_zh-cn_topic_0237124695_zh-cn_topic_0059777636_sed0adde99a3f47669f5d4ab557b36b35"></a>

**参数说明**： 声明服务器侦听客户端的TCP/IP地址。

该参数指定openGauss服务器使用哪些IP地址进行侦听，如IPV4或IPV6（若支持）。服务器主机上可能存在多个网卡，每个网卡可以绑定多个IP地址，该参数就是控制openGauss到底绑定在哪个或者哪几个IP地址上。而客户端则可以通过该参数中指定的IP地址来连接openGauss或者给openGauss发送请求。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：

- 主机名或IP地址，多个值之间用英文逗号分隔。
- 星号“\*”或“0.0.0.0”表示侦听所有IP地址。配置侦听所有IP地址存在安全风险，不推荐用户使用。必须与有效地址结合使用（比如本地IP等），否则，可能造成Build失败的问题。同时，主备环境下配置为“\\*”或“0.0.0.0”时，主节点数据库路径下postgresql.conf文件中的localport端口号不能为数据库dataPortBase+1，否则会导致数据库无法启动。
- 若存在非法IP时，进程启动阶段会报错退出。

**默认值**： 数据库实例安装好后，根据XML配置文件中不同实例的IP地址配置不同默认值。DN的默认参数值为：listen\_addresses = 'x.x.x.x'。

> [!NOTE]说明
>
> - 支持gs\_guc reload方式进行设置该参数值，openGauss内核会按照“侦听新IP、保留重复IP的侦听、关闭无效IP侦听”的策略，动态侦听该参数配置的IP。若存在非法IP（如本机未配置此IP、无效的IP值、该IP已被侦听等）时，内核侦听IP失败，此时会出现listen\_addresses设置值和实际侦听IP的状况不匹配。
> - 若通过gs\_guc reload方式设置参数值，且参数值中均为非法IP时，侦听新IP失败，同时会取消全部旧IP的侦听。若参数为空时，直接拦截而保持旧IP侦听。
> - 若在进程启动参数中配置listen\_addresses后，该参数将强制指定为设置值而不会被reload修改。
> - 若设置新参数值和已设置旧参数值相同时，将不再进行侦听动作。故设置listen\_addresses参数值且列表中某非法IP时，内核侦听此IP失败；待IP变为合法后，再次设置相同参数值，由于前后两次参数值相同，则不会侦听此IP。此时需通过gs\_guc reload方式将此IP从参数值中去除，并再次设置添加该IP，才会成功侦听。
> - 通过gs\_guc reload方式刷新该参数后，若不再侦听某IP后，需再执行gs\_validate\_ext\_listen\_ip函数进行清理连接操作，具体入参及执行详见该函数说明。
> - 禁止gs\_guc工具通过"-N all"方式reload刷新所有DN的listen\_addresses参数值，仅允许单DN设置。
> - 动态修改listen\_addresses属于高危操作，若配置有误可能导致数据库无法接受新连接，进而影响业务，请谨慎操作。

## local\_bind\_address<a name="zh-cn_topic_0283136886_zh-cn_topic_0237124695_zh-cn_topic_0059777636_s5339247211624017a06e634c85c519d5"></a>

**参数说明**： 声明当前节点连接openGauss其他节点绑定的本地IP地址。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**默认值**： 数据库实例安装好后，根据XML配置文件中不同实例的IP地址配置不同默认值。DN的默认参数值为：local\_bind\_address = 'x.x.x.x'。

## port<a name="zh-cn_topic_0283136886_zh-cn_topic_0237124695_zh-cn_topic_0059777636_se9188f6aa8c9487c84d6d540eb470b3f"></a>

**参数说明**： openGauss服务侦听的TCP端口号。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

>[!NOTE]说明
>
>该参数由安装时的配置文件指定，请勿轻易修改，否则修改后会影响数据库正常通信。

**取值范围**： 整型，1～65535

>[!NOTE]说明
>
>- 设置端口号时，请设置一个未被占用的端口号。设置多个实例的端口号，不可冲突。
>- 1\~1023为操作系统保留端口号，请不要使用。
>- 通过配置文件安装数据库实例时，配置文件中的端口号需要注意通信矩阵预留端口。如：还需保留dataPortBase+1作为内部工具使用端口。
>- 通过gs_guc set的方式修改了port值之后，需要手动修改下静态配置文件static_config_files里面的端口信息后，才可以生效。

**默认值**：5432（实际值由安装时的配置文件指定）

## max\_connections<a name="zh-cn_topic_0283136886_zh-cn_topic_0237124695_zh-cn_topic_0059777636_sa723b719fa70453bb7ec27f323d41c79"></a>

**参数说明**： 允许和数据库连接的最大并发连接数。此参数会影响openGauss的并发能力。

当max\_connections小于或等于100时，数据库通过扫描进程数组判断顶层事务是否正在运行，减少分配事务号和结束事务时维护哈希表的开销。在低并发且事务频繁启动和提交的场景下，该优化有助于提高事务吞吐量。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 整型。最小值为10（要大于max\_wal\_senders），理论最大值为262143，实际最大值为动态值，计算公式为“262143 - job\_queue\_processes - autovacuum\_max\_workers - AUXILIARY\_BACKENDS - AV\_LAUNCHER\_PROCS - max\_inner\_tool\_connections”。[job\_queue\_processes](../database_reference/scheduled_task.md#zh-cn_topic_0283137574_zh-cn_topic_0237124754_zh-cn_topic_0059778487_section10342177134137)、[autovacuum\_max\_workers](../database_reference/automatic_vacuuming.md#zh-cn_topic_0237124730_zh-cn_topic_0059778244_s76932f79410248ba8923017d19982673)和[max\_inner\_tool\_connections](#zh-cn_topic_0283136886_section132711513143211)的值取决于对应GUC参数的设置。AUXILIARY\_BACKENDS为预留辅助线程数，固定为20。AV\_LAUNCHER\_PROCS为预留autovacuum的launcher线程数，固定为2。

在资源池化模式下，最小值为10（要大于max\_wal\_senders），理论最大值为16000，实际最大值动态值计算公式为”16380 - job\_queue\_processes - autovacuum\_max\_workers - AUXILIARY\_BACKENDS - AV\_LAUNCHER\_PROCS - max\_undo\_workers - thread\_pool\_stream\_proc\_num - NUM_CMAGENT_PROCS - NUM_AUXILIARY_PROCS - NUM_DCF_CALLBACK_PROCS - NUM_DMS_CALLBACK_PROCS - (max\_prepared\_xacts \* NUM_TWOPHASE_PARTITIONS)”。其中job\_queue\_processes、autovacuum\_max\_workers、AUXILIARY\_BACKENDS、AV\_LAUNCHER\_PROCS与非资源池化场景取值一致，[max\_undo\_workers](rollback_parameters.md#section1899815549616)、[thread\_pool\_stream\_proc\_num\(stream\_thread\_num \* stream\_proc\_ratio\)](thread_pool.md#section654783321597)、[NUM_DCF_CALLBACK_PROCS](dcf_parameter_settings.md#section127961643587)(enable_dcf=off时为0)、[max\_prepared\_xacts](memory.md#zh-cn_topic_0283136786_zh-cn_topic_0237124699_zh-cn_topic_0059777577_s0baf9251722144d492151b31104dd73c)、[NUM_TWOPHASE_PARTITIONS](lock_management.md#section216042513554)的值取决于对应GUC参数的设置、NUM_CMAGENT_PROCS为预留cm线程数，固定为10。NUM_AUXILIARY_PROCS为预留内核auxiliary线程数（当前版本为70）与[group\_num](thread_pool.md#zh-cn_topic_0283137548_zh-cn_topic_0237124743_section787511112134)的和。NUM_DMS_CALLBACK_PROCS 为[ss\_interconnect\_channel\_count](resource_pooling_parameters.md#section14669244155820)、[ss\_interconnect\_url](resource_pooling_parameters.md#section111131910175619)与[ss\_work\_thread\_count](resource_pooling_parameters.md#section7297254748)之和。

**默认值**：

- **200**：编译安装数据库或极简安装数据库的情况下。
- **5000**：使用om安装数据库的情况下。

**设置建议：**

数据库主节点中此参数建议保持默认值。

**配置不当时影响：**

- 若配置max\_connections过大，超过计算公式所描述的最大动态值，会出现节点拉起失败问题，报错提示“invalid value for parameter "max\_connections"”。
- 若未按照对外出口规格配置仅调大max\_connections参数值，未同比例调整内存参数。业务压力大时，容易出现内存不足，报错提示“memory is temporarily unavailable”。

>[!NOTE]说明
>
>- 对于管理员用户的连接数限制会略超过max\_connections设置，目的是为了让管理员在链接被普通用户占满后仍可以连接上数据库，再超过一定范围（sysadmin\_reserved\_connections参数）后才会报错。即管理员用户的最大连接数等于max\_connections + sysadmin\_reserved\_connections。
>- 对于普通用户来说，由于内部作业也会使用一些链接，因此会略小于max\_connections，具体值取决于内部链接个数。

## max\_inner\_tool\_connections<a name="zh-cn_topic_0283136886_section132711513143211"></a>

**参数说明**： 允许和数据库连接的工具的最大并发连接数。此参数会影响openGauss的工具连接并发能力。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 整型，最小值为1，最大值为MIN\(262143, max\_connections\)，max\_connections的计算方法见上文。

**默认值**： 数据库节点为50。如果该默认值超过内核支持的最大值（在执行gs\_initdb的时候判断），系统会提示错误。

**设置建议：**

数据库主节点中此参数建议保持默认值。

增大此参数可能导致openGauss要求更多的SystemV共享内存或者信号量，可能超过操作系统缺省配置的最大值。这种情况下，请酌情对数值加以调整。

## sysadmin\_reserved\_connections<a name="zh-cn_topic_0283136886_zh-cn_topic_0237124695_zh-cn_topic_0059777636_scd9eb4b789bd41c39bc47e632f518c53"></a>

**参数说明**： 为管理员用户预留的最少连接数，不建议设置过大。该参数和max\_connections参数配合使用，管理员用户的最大连接数等于max\_connections + sysadmin\_reserved\_connections。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 整型，最小值为0，最大值为MIN\(262143, max\_connections\)，max\_connections的计算方法见上文。

**默认值**： 3

注意：启用线程池功能时，若线程池占满将形成处理瓶颈，导致管理员预留连接无法正常建立，作为逃生手段，此时可使用gsql通过主端口+1端口号连入，清理无用会话，即可正常连入。

## unix\_socket\_directory<a name="zh-cn_topic_0283136886_zh-cn_topic_0237124695_zh-cn_topic_0059777636_s29dfb1c7d5124f6aa26c7465d2e43c6d"></a>

**参数说明**： 设置openGauss服务器侦听客户端连接的Unix域套接字目录。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

该参数的长度限制于操作系统的长度，超过该限制将会导致Unix-domain socket path "xxx" is too long的问题。

**取值范围**： 字符串

**默认值**： 空字符串（实际值由安装时配置文件指定）

## unix\_socket\_group<a name="zh-cn_topic_0283136886_zh-cn_topic_0237124695_zh-cn_topic_0059777636_s648c56ec371e4f1cb9389a426fcd2e96"></a>

**参数说明**： 设置Unix域套接字的所属组（套接字的所属用户总是启动服务器的用户）。可以与选项[unix\_socket\_permissions](#zh-cn_topic_0283136886_zh-cn_topic_0237124695_zh-cn_topic_0059777636_s09d0cf55124b4f1aa3d401d18b9b4151)一起用于对套接字进行访问控制。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串，其中空字符串表示当前用户的缺省组。

**默认值**： 空字符串

## unix\_socket\_permissions<a name="zh-cn_topic_0283136886_zh-cn_topic_0237124695_zh-cn_topic_0059777636_s09d0cf55124b4f1aa3d401d18b9b4151"></a>

**参数说明**： 设置Unix域套接字的访问权限。

Unix域套接字使用普通的Unix文件系统权限集。这个参数的值应该是数值的格式（chmod和umask命令可接受的格式）。如果使用自定义的八进制格式，数字必须以0开头。

建议设置为0770（只有当前连接数据库的用户和同组的人可以访问）或者0700（只有当前连接数据库的用户自己可以访问，同组或者其他人都没有权限）。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 0000-0777

**默认值**： 0700

>[!NOTE]说明
>在Linux中，文档具有十个属性，其中第一个属性为文档类型，后面九个为权限属性，分别为Owner、Group及Others这三个组别的read、write、execute属性。
>
>文档的权限属性分别简写为r、w、x，这九个属性三个为一组，也可以使用数字来表示文档的权限，对照表如下：
>
>r：4
>
>w：2
>
>x：1
>
>-：0
>
>同一组（owner/group/others）的三个属性是累加的。
>
>例如，-rwxrwx---表示这个文档的权限为：
>
>owner = rwx = 4+2+1 = 7
>
>group = rwx = 4+2+1 = 7
>
>others = --- = 0+0+0 = 0
>
>所以其权限为0770。

## application\_name<a name="zh-cn_topic_0283136886_zh-cn_topic_0237124695_zh-cn_topic_0059777636_s4314f82316124e848ce16741dead9ae8"></a>

**参数说明**： 当前连接请求当中，所使用的客户端名称。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

在备机请求主机进行日志复制时，如果该参数非空串，那么会被用来作为备机在主机上的流复制槽名字。此时，如果该参数长度超过61个字节，那么流复制槽名字只会截取使用前61个字节的字符。

**取值范围**： 字符串。

**默认值**： 空字符串（连接到后端的应用名，以实际安装为准）

## connection\_info<a name="zh-cn_topic_0283136886_zh-cn_topic_0237124695_section4834457114318"></a>

**参数说明**： 连接数据库的驱动类型、驱动版本号、当前驱动的部署路径和进程属主用户。

该参数属于USERSET类型参数，属于运维类参数，不建议用户设置。

**取值范围**： 字符串。

**默认值**： 空字符串

>[!NOTE]说明
>
>- 空字符串，表示当前连接数据库的驱动不支持自动设置connection\_info参数或应用程序未设置。
>- 驱动连接数据库的时候自行拼接的connection\_info参数格式如下：
>
> ```
> {"driver_name":"ODBC","driver_version": "(openGauss X.X.X build 13b34b53) compiled at 2020-05-08 02:59:43 commit 2143 last mr 131 debug","driver_path":"/usr/local/lib/psqlodbcw.so","os_user":"omm"}
>    ```
>
> 默认显示driver\_name和driver\_version，driver\_path和os\_user的显示由用户控制（参见[连接数据库](../getting_started/connect_to_the_database.md)和[Linux下配置数据源](../developer_guide/configuring_a_data_source_in_the_linux_os.md)）。

## enable\_dolphin\_proto<a name="zh-cn_topic_0283137648_zh-cn_topic_0237124740_zh-cn_topic_0059778940_s450db879c7f442bba4c36ebf022f7e92"></a>

**参数说明**： 是否开启dolphin数据库协议功能

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 布尔型

- on表示开启dolphin数据库协议。
- off表示关闭dolphin数据库协议。

**默认值**： off

>[!NOTE]说明
>
>- opengauss-server从3.1.0版本后支持多数据库网络协议功能，默认为openGauss数据库协议。
>- 当加载了dolphin插件，并且开启了此参数后，可以通过MySQL数据库协议访问openGauss中B兼容类型的数据库。
>- 当前dolphin插件兼容mysql 5.7.x的客户端工具，兼容mysql-connector-java-5.1.47。

## dolphin\_server\_port<a name="zh-cn_topic_0283136886_zh-cn_topic_0237124695_zh-cn_topic_0059777636_se9188f6aa8c9487c84d6d540eb470b00"></a>

**参数说明**： dolphin协议插件监听的TCP端口号。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 整型，1024～65535

**默认值**： 3308

>[!NOTE]说明
>
>- 当加载了dolphin插件，并且开启了dolphin数据库协议后，可以使用此功能。
>- 设置端口号时，请设置一个未被占用的端口号，不能同openGauss数据库协议的端口号冲突。

## b\_compatibility\_user\_host\_auth

**参数说明**：控制是否允许创建user@host、'user'@'host'之类的用户并兼容mysql的user@host认证鉴权，对兼容mysql的user@host进行认证时，需要在配置文件postgresql.conf中设为on。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型

**默认值**：on

**示例**：

```sql
openGauss=# show b_compatibility_user_host_auth;
 b_compatibility_user_host_auth
--------------------------------
 on
(1 row)
```

## dolphin\_hot\_standby

参数说明：控制是否可以使用MySQL协议兼容端口连接备机。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

取值范围：布尔型

- 在内核[hot_standby](./standby_server.md)开启状态下，dolphin_hot_standby为on时，允许通过MySQL协议兼容端口连接备机，dolphin_hot_standby为off时，不允许通过MySQL协议兼容端口连接备机。
- 在内核[hot_standby](./standby_server.md)关闭状态下，均不允许连接备机。

|dolphin_hot_standby|hot_standby|MySQL端口|openGauss端口|
|--|--|--|--|
|on|on|正常连接|正常连接|
|on|off|无法连接|无法连接|
|off|on|无法连接|正常连接|
|off|off|无法连接|无法连接|

默认值：on
