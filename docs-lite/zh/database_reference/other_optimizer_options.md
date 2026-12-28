# 其他优化器选项<a name="ZH-CN_TOPIC_0289900235"></a>

>[!NOTE]说明
>
>轻量版场景下，openGauss不支持LLVM和codegen功能。

## explain\_dna\_file<a name="zh-cn_topic_0283137548_zh-cn_topic_0237124743_zh-cn_topic_0059778871_s1304d3e4a6f74ad188b804c55313fb69"></a>

**参数说明**： 指定[explain\_perf\_mode](#zh-cn_topic_0283137548_zh-cn_topic_0237124743_zh-cn_topic_0059778871_s05e1286701bc4b8d9e1c0c9aecae3a0e)为run，导出的csv信息的目标文件。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

>[!TIP]须知
>
>- 这个参数的取值必须是绝对路径加上.csv格式的文件名。
>- 查询计划需为stream计划，才可以导出导出的csv信息的目标文件。

**取值范围**： 字符串

**默认值**： 空

## explain\_perf\_mode<a name="zh-cn_topic_0283137548_zh-cn_topic_0237124743_zh-cn_topic_0059778871_s05e1286701bc4b8d9e1c0c9aecae3a0e"></a>

**参数说明**：此参数用来指定explain的显示格式。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：normal、pretty、summary、run

- normal：代表使用默认的打印格式。
- pretty：代表使用openGauss改进后的新显示格式。新的格式层次清晰，计划包含了plan node id，性能分析简单直接。
- summary：是在pretty的基础上增加了对打印信息的分析。
- run：在summary的基础上，将统计的信息输出到csv格式的文件中，以便于进一步分析。

**默认值**：normal（当前版本参数取值仅normal生效，若设置为非normal，显示格式依然为normal,并行查询下除外）

## analysis\_options<a name="section1721711794619"></a>

**参数说明**： 通过开启对应选项中所对应的功能选项使用相应的定位功能，包括数据校验、性能统计等，参见取值范围中的选项说明。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 字符串

- LLVM\_COMPILE表示在开启并行执行，且explain的显示格式设置为非normal的条件下，explain显示界面中显示线程的codegen编译时间。
- HASH\_CONFLICT表示在数据库节点进程的pg\_log目录中的log日志中显示hash表的统计信息，包括hash表大小、hash链长、hash冲突情况。
- STREAM\_DATA\_CHECK表示对网络传输前后的数据进行CRC校验。

**默认值**： ALL,on\(\),off\(LLVM\_COMPILE,HASH\_CONFLICT,STREAM\_DATA\_CHECK\)，不开启任何定位功能。

## cost\_param<a name="zh-cn_topic_0283137548_zh-cn_topic_0237124743_zh-cn_topic_0059778871_s482bb0549b2b45358aed45404d3f33cb"></a>

**参数说明**：该参数用于控制在特定的客户场景中，使用不同的估算方法使得估算值与真实值更接近。此参数可以同时控制多种方法，与某一方法对应的位做与操作，不为0表示该方法被选择。

当cost\_param & 1 不为0，表示对于求不等值连接选择率时选择一种改良机制，此方法在自连接（两个相同的表之间连接）的估算中更加准确。目前，已弃用cost\_param & 1 不为0时的路径，默认选择更优的估算公式；

当cost\_param & 2 不为0，表示求多个过滤条件（Filter）的选择率时，选择最小的作为总的选择率，而非两者乘积，此方法在过滤条件的列之间关联性较强时估算更加准确；

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：整型，0～INT\_MAX

**默认值**：0

## enable\_partitionwise<a name="zh-cn_topic_0283137548_zh-cn_topic_0237124743_zh-cn_topic_0059778871_sebd2b4ea24614d058e0b9d8e8764e875"></a>

**参数说明**：分区表连接操作是否选择智能算法。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型

- on表示选择智能算法。
- off表示不选择智能算法。

**默认值**：off

## var\_eq\_const\_selectivity<a name="section19265122675815"></a>

**参数说明**：整型const选择率是否使用新型选择率模型进行估算

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型

- ON表示使用新型选择率模型计算整型const的选择率：若整型不落入MCV且不为NULL值，但落入直方图，则利用直方图左右边界情况进行估算，也不落入直方图，则使用表的行数进行估算；若整型为NULL值或者MCV值，使用原逻辑计算选择率。

- OFF表示使用原有的选择率计算模型。

**默认值**： off

## partition\_page\_estimation<a name="section10102161482912"></a>

**参数说明**：控制优化器如何根据分区剪枝结果估算扫描所需的数据页数。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型

- **on** 表示按剪枝后需要访问的分区估算页数。对于一级 RANGE、INTERVAL、LIST 和 HASH 分区表，如果需要从全表页数推算，就按选中分区数占总分区数的比例折算。对于二级分区表，按选中子分区数占全表子分区总数的比例折算。
- **off** 表示使用原有的页数估算方式。一级分区采用 RANGE 时，优化器仍可按选中一级分区的比例折算页数。

**默认值**：on

>[!TIP]须知
> 从 openGauss 8.0.0-RC1 起，新安装的实例默认为 **on**，此前版本默认为 **off**。通过 OM 从旧版本升级时，沿用升级前的参数设置。

## partition\_iterator\_elimination<a name="section1835112382920"></a>

**参数说明**：控制优化器是否从分区扫描计划中移除分区迭代算子（`Partition Iterator`）。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型

- **on** 表示当下层扫描支持直接访问分区，且优化器能在生成计划时确定只需扫描一个分区时，移除迭代器。一级分区表要求选中一个分区。二级分区表要求选中一个父分区，且在该父分区下只选中一个子分区。如果该父分区下仍有多个子分区需要访问，计划保留迭代器。
- **off** 表示保留分区扫描计划中原有的迭代器。即使只选中一个分区，也由迭代器驱动下层扫描。

**默认值**：on

>[!TIP]须知
> 从 openGauss 8.0.0-RC1 起，新安装的实例默认为 **on**，此前版本默认为 **off**。通过 OM 从旧版本升级时，沿用升级前的参数设置。

## enable\_functional\_dependency<a name="section1710813545212"></a>

**参数说明**：ANALYZE生成的多列统计信息是否包含函数依赖统计信息，是否应用函数依赖统计信息计算选择率。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型

- on包含两个功能：1. 执行ANALYZE生成的多列统计信息包含函数依赖统计信息。2. 计算选择率会使用函数依赖统计信息。
- off包含两个功能：1. 执行ANALYZE生成的多列统计信息不包含函数依赖统计信息。2. 计算选择率不会使用函数依赖统计信息。

**默认值**： off

## rewrite\_rule<a name="zh-cn_topic_0283137548_zh-cn_topic_0237124743_zh-cn_topic_0059778871_section48834236194958"></a>

**参数说明**：标识开启的可选查询重写规则。有部分查询重写规则是可选的，开启它们并不能总是对查询效率有提升效果。在特定的客户场景中，通过此GUC参数对查询重写规则进行设置，使得查询效率最优。

此参数可以控制查询重写规则的组合，比如有多个重写规则：rule1、rule2、rule3、rule4。可以设置：

```
set rewrite_rule=rule1;          --启用查询重写规则rule1
set rewrite_rule=rule2,rule3;    --启用查询重写规则rule2和rule3
set rewrite_rule=none;           --关闭所有可选查询重写规则
```

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：字符串

- none：不使用任何可选查询重写规则。
- lazyagg：使用Lazy Agg查询重写规则（消除子查询中的聚集运算）。
- magicset：使用Magic Set查询重写规则（从主查询中下推条件到子查询）。
- partialpush：使用Partial Push查询重写规则。
- uniquecheck：使用Unique Check查询重写规则（提升目标列中无agg的子查询语句，在执行时检查返回行数是否为1行）。
- disablerep：使用Disable Replicate查询重写规则。
- intargetlist：使用In Target List查询重写规则（提升目标列中的子查询）。
- predpushnormal：使用Predicate Push查询重写规则（下推谓词条件到子查询中）。
- predpushforce：使用Predicate Push查询重写规则（下推谓词条件到子查询中，尽可能的利用索引加速）。
- predpush：在predpushnormal和predpushforce中根据代价选择最优计划。
- disable_pullup_expr_sublink：禁止优化器将expr_sublink类型的子连接提升，关于sublink的分类和提升原理详见《性能调优指南》->《SQL调优指南》->《典型SQL调优点》->《子查询调优》章节。
- enable_sublink_pullup_enhanced：使用增强后的sublink查询重写规则，包括where、 having子句的非相关子链接提升和winmagic重写优化。
- remove_redundant_distinct_group_by：去除ANY_sublink子查询中多余的distinct和group by子句，以支持子查询提升。
- union_all_faststart：对满足条件的无序 UNION ALL + LIMIT/OFFSET 查询，根据取数需求和分支成本估算值调整分支顺序，以改善首行和首批数据响应时间。该选项默认不启用。当分支数≥5 时，该特性还受 `union_all_faststart_limit_threshold` 参数控制。查询块须具有正数常量 LIMIT，且不包含顶层 ORDER BY（包括带 ORDER BY 的 WITH TIES）、PERCENT、聚合、分组、HAVING、DISTINCT、窗口函数或目标列表集合返回函数等排除条件。开启后，无序 LIMIT/OFFSET 返回的具体记录可能变化，实际性能收益取决于成本估算和数据分布。

**默认值**：magicset

## union_all_faststart_limit_threshold

**参数说明**：开启 `rewrite_rule` 中的 `union_all_faststart` 后，设置 5 个及以上 UNION ALL 分支允许进行快速启动重排的最大取数需求量。取数需求量为 `LIMIT + OFFSET`，未指定 OFFSET 或 OFFSET 为 NULL 时按 0 计算。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md)中对应设置方法进行设置。

**取值范围**：整型，0～INT\_MAX。

**默认值**：100。

**说明**：

- 查询满足特性的其他适用条件，且 `LIMIT + OFFSET` 小于或等于该阈值时，5 个及以上分支按启动成本升序排列；超过阈值时跳过本特性的分支重排。
- 设置为 0 时禁用上述 5 个及以上分支的重排，不影响 2～4 分支的重排逻辑。
- 该参数是允许重排的需求量阈值，不是分支数量上限，也不改变 SQL 中 LIMIT/OFFSET 的取数语义。
- 只有 `rewrite_rule` 包含 `union_all_faststart` 时，该参数才对本特性生效。查询须由正数常量 LIMIT 直接约束 UNION ALL 结果，并通过排序、聚合等适用性检查；提高阈值不会取消这些限制。

**示例**：

```sql
SET rewrite_rule = 'union_all_faststart';
SET union_all_faststart_limit_threshold = 100;
SHOW union_all_faststart_limit_threshold;
RESET union_all_faststart_limit_threshold;
RESET rewrite_rule;
```

UNION ALL 分支重排的使用案例参见[案例：调整查询重写GUC参数rewrite_rule](https://docs.opengauss.org/zh/docs/latest/performance_tuning_guide/case_modifying_the_guc_parameter_rewrite_rule.html)。

## enable\_pbe\_optimization<a name="zh-cn_topic_0283137548_zh-cn_topic_0237124743_section4605202011486"></a>

**参数说明**：设置优化器是否对以PBE（Parse Bind Execute）形式执行的语句进行查询计划的优化。

该参数属于SUSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型。

- on表示优化器将优化PBE语句的查询计划。
- off表示不使用优化。

**默认值**：off

## enable\_indexscan\_optimization<a name="zh-cn_topic_0283137548_zh-cn_topic_0237124743_section4605202011597"></a>

**参数说明**：控制是否对仅索引扫描、位图索引扫描、位图合并和索引构建等操作进行优化。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型

- **on** 表示在仅索引扫描（`Index Only Scan`）等需要解析整个索引元组的场景中，一次遍历即可提取各列的值。构建位图时，如果仅凭页号就能区分数据页，则使用开放寻址哈希表，否则仍使用动态哈希表。部分索引操作直接调用索引访问方法提供的函数。
- **off** 表示逐列提取索引元组中的值，使用动态哈希表构建位图，并通过通用函数调用接口执行上述索引操作。

**默认值**：on

>[!TIP]须知
> 从 openGauss 8.0.0-RC1 起，新安装的实例默认为 **on**，此前版本默认为 **off**。通过 OM 从旧版本升级时，沿用升级前的参数设置。

## enable\_global\_plancache<a name="zh-cn_topic_0283137548_section1062361853620"></a>

**参数说明**：设置是否对PBE查询的执行计划进行缓存共享，开启该功能可以节省高并发下数据库节点的内存使用。

在打开enable\_global\_plancache的情况下，为保证GPC生效，默认local\_syscache\_threshold不小于16MB。即如当前local\_syscache\_threshold小于16MB，则设置为16MB，如大于16MB，则不改变。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型。

- on表示对PBE查询的执行计划进行缓存共享。
- off表示不共享。

**默认值**：off

## gpc\_clean\_timeout<a name="section5483151915011"></a>

**参数说明**：开启enable\_global\_plancache的情况下，如果共享计划列表里的计划超过gpc\_clean\_timeout的时间没有被使用，则会被清理掉。本参数用于控制没有使用的共享计划的保留时间。

该参数属于SIGHUP类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：整型，300\~86400

- 单位为秒

**默认值**：1800，即30min

>[!TIP]须知
> 由于内部的GPC清理周期为5分钟，也就是5分钟检查清理一次，所以并非一超时就被清理，而是超时后的下一个检查周期被清理，即超时后5分钟内被清理。

## enable\_global\_stats<a name="zh-cn_topic_0283137548_zh-cn_topic_0237124743_zh-cn_topic_0059778871_s9161437c044d473eb0de85acd35ecdb7"></a>

**参数说明**： 标识当前统计信息模式，区别采用全局统计信息收集模式还是单节点统计信息收集模式，默认创建为采用全局统计信息模式。当关闭该参数时，则默认收集openGauss第一个节点的统计信息，此时可能会影响生成查询计划的质量，但信息收集性能较优，建议客户谨慎考虑。该参数当前版本已废弃，请勿设置。

该参数属于SUSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 布尔型

- on/true表示全局统计信息。
- off/false表示数据库节点统计信息。

**默认值**： on

## enable\_opfusion<a name="zh-cn_topic_0283137548_zh-cn_topic_0237124743_section1473317329116"></a>

**参数说明**：控制是否对简单增删改查进行优化。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

简单查询限制如下：

- 只支持indexscan和indexonlyscan，且全部WHERE语句的过滤条件都在索引上。
- 只支持单表增删改查，不支持join、using。
- 只支持行存表，不支持分区表，表不支持有触发器。
- 不支持active sql、QPS等信息统计特性。
- 不支持正在扩容和缩容的表。
- 不支持查询或者修改系统列。
- 只支持简单SELECT语句，例如：

    ```
    SELECT c3 FROM t1 WHERE c1 = ? and c2 =10; 
    ```

    仅可以查询目标表的列，c1和c2列为索引列，后边可以是常量或者参数，可以使用 for update。

- 只支持简单INSERT语句，例如：

    ```
    INSERT INTO t1 VALUES (?,10,?); 
    ```

    仅支持一个VALUES，VALUES里面的类型可以是常量和参数，不支持returning。

- 只支持简单DELETE语句，例如：

    ```
    DELETE FROM t1 WHERE c1 = ? and c2 = 10;  
    ```

    c1和c2列为索引列，后边可以是常量或者参数。

- 只支持简单UPDATE语句，例如：

    ```
    UPDATE t1 SET c3 = c3+? WHERE c1 = ? and c2 = 10; 
    ```

    c3列修改的值可以是常量和参数，也可以是一个简单的表达式，c1和c2列为索引列，后边可以是常量或者参数。

**取值范围**：布尔型

- on表示使用。
- off表示不使用。

**默认值**：on

## enable\_partition\_opfusion<a name="section336053915313"></a>

**参数说明**：在enable\_opfusion参数打开的状态下，如果开启该参数，可以对分区表的简单查询进行查询优化，提升SQL执行性能。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型

- on表示使用。
- off表示不使用。

**默认值**：off

## batch\_insert\_min\_rows<a name="batch_insert_min_rows"></a>

**参数说明**：设置优化器为`INSERT INTO ... SELECT ...`选择批量插入时，输入计划估算行数的下限。适用于单机下的永久Astore表，包括普通表、一级分区表和二级分区表。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md)中对应设置方法进行设置。

**取值范围**：整型，-1～2147483647。

- -1：禁止优化器选择该批插路径。
- 0：不限制输入计划的估算行数，仍需满足批插的其他条件。
- 1～2147483647：输入计划的估算行数大于或等于该值，且满足其他条件时，选择批插。

**默认值**：1000

**使用说明**：

- 需要同时开启`enable_heap_multi_insert_for_insert_select`。该参数与[enable_partition_oid_caching](#enable_partition_oid_caching)独立控制，分区键不固定或数据写入多个分区时也可以使用批插。
- 不支持Ustore表、临时表、UNLOGGED表、外表，以及包含`IGNORE`、UPSERT冲突处理、`REPLACE`或`RETURNING`的语句。
- 不支持含自动增长列、BEFORE INSERT或INSTEAD OF INSERT行级触发器的目标表，以及包含volatile函数的语句。普通单行或多行`VALUES`插入不使用该批插路径。
- 使用`EXPLAIN`查看计划，Insert节点名称包含`batch mode`时，表示计划选择了批插。

## enable\_partition\_oid\_caching<a name="enable_partition_oid_caching"></a>

**参数说明**：控制向分区表执行`INSERT INTO ... SELECT ...`时，是否在规划器能够证明实际写入的分区键固定的情况下缓存目标分区OID。开启后，首次正常路由并通过指定分区检查的记录确定目标分区，后续记录复用该分区OID，减少重复分区定位开销。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md)中对应设置方法进行设置。

**取值范围**：布尔型

- on表示允许在满足条件时缓存目标分区OID。
- off表示关闭该分区OID缓存优化。

**默认值**：on

**使用说明**：

- Astore和Ustore分区表均可使用。实际写入的分区键可以是常量、展开后的常量DEFAULT，或由等值条件约束为常量的表达式。二级分区表需要父分区键和子分区键均满足固定条件。
- 不支持表达式分区键、bucket表、自动增长分区键，以及存在BEFORE INSERT或INSTEAD OF INSERT行级触发器的目标表。普通单行或多行`VALUES`插入、带UPSERT冲突处理的语句不使用该优化。
- 使用`EXPLAIN`查看计划，Insert节点名称包含`const partition key`时，表示规划器已选择固定分区键OID缓存；同时包含`batch mode`时，表示还选择了批插。

## sql\_beta\_feature<a name="section29331229203010"></a>

**参数说明**：标识开启的可选SQL引擎Beta特性，其中包括对行数估算、查询等价估算等优化。

开启它们可以对特定的场景进行优化，但也可能会导致部分没有被测试覆盖的场景发生性能劣化。在特定的客户场景中，通过此GUC参数对查询重写规则进行设置，使得查询效率最优。

此参数可以控制SQL引擎Beta特性的组合，比如有多个Beta特性：feature1、feature2、feature3、feature4。可以设置：

```
--启用SQL引擎Beta特性feature1。
set sql_beta_feature=feature1;
--启用SQL引擎Beta特性feature2和feature3。
set sql_beta_feature=feature2,feature3;
--关闭所有可选SQL引擎Beta特性。
set sql_beta_feature=none;           
```

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：字符串

- none：不使用任何Beta优化器特性。
- sel\_semi\_poisson：使用泊松分布对等值的半连接和反连接选择率进行校准。
- sel\_expr\_instr: 使用字符串匹配的行数估算方法对instr\(col, 'const'\) \> 0, = 0, = 1进行更准确的估算。
- param\_path\_gen: 生成更多可能的参数化路径。
- rand\_cost\_opt: 对小数据量表的随机读取代价进行优化。
- param\_path\_opt: 利用表的膨胀系数优化索引analyze信息。
- page\_est\_opt: 优化对非列存表索引analyze信息的relpages估算。
- no\_unique\_index\_first：关闭主键索引扫描路径优先的优化。
- join\_sel\_with\_cast\_func：估算join行数的时候支持类型转换函数。
- canonical\_pathkey：正则化pathkey生成置后。（pathkey：标记数据有序性键值的集合） 该参数打开之后，可能会导致带 order by 等语句，在有外连接的情况下，输出数据语义和标准不一样。
- index\_cost\_with\_leaf\_pages\_only：估算索引代价时考虑索引叶子结点。
- partition\_opfusion：开启分区表优化。
- a\_style\_coerce：开启Decode类型转换规则兼容O，详见[对于case，在ORA兼容模式下的处理](../sql_reference/union_case_and_related_constructs.md#section20337194392613)。
- plpgsql_stream_fetchall：在存储过程中for loop或cursor上执行的sql走stream场景下，开启获取所有tuple结果。
- partition\_fdw\_on：支持基于分区表创建postgres foreign table下的相关SQL。
- predpush_same_level：开启predpush hint控制同层参数化路径的功能。
- disable_bitmap_cost_with_lossy_pages：关闭bitmap路径代价中对lossy pages代价的计算。
- extract_pushdown_or_clause：开启支持or表达式的提取下推。
- windowagg_pushdown：支持windowagg的表达式下推。

**默认值**：none

## ngram\_gram\_size<a name="zh-cn_topic_0283137574_zh-cn_topic_0237124754_zh-cn_topic_0059778487_section27776351165838"></a>

**参数说明**： ngram解析器分词的长度。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 整型，1～4

**默认值**： 2

## ngram\_grapsymbol\_ignore<a name="zh-cn_topic_0283137574_zh-cn_topic_0237124754_zh-cn_topic_0059778487_section58839880164334"></a>

**参数说明**： ngram解析器是否忽略图形化字符。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 布尔型

- on表示忽略图形化字符。
- off表示不忽略图形化字符。

**默认值**： off

## ngram\_punctuation\_ignore<a name="zh-cn_topic_0283137574_zh-cn_topic_0237124754_zh-cn_topic_0059778487_section45880732164140"></a>

**参数说明**： ngram解析器是否忽略标点符号。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 布尔型

- on表示忽略标点符号。
- off表示不忽略标点符号。

**默认值**： on

## default\_statistics\_target<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_zh-cn_topic_0059779049_se18c86fcdf5e4a22870f71187436d815"></a>

**参数说明**：为没有用ALTER TABLE SET STATISTICS设置字段目标的表设置缺省统计目标。此参数设置为正数是代表统计信息的样本数量，为负数时，代表使用百分比的形式设置统计目标，负数转换为对应的百分比，即-5代表5%。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：整型，-100～10000。

>[!TIP]须知
>
>- 比默认值大的正数数值增加了ANALYZE所需的时间，但是可能会改善优化器的估计质量。
>- 调整此参数可能存在性能劣化的风险，如果某个查询劣化，可以考虑
>
> 1. 恢复默认的统计信息。
>
> 2. 使用plan hint来调整到之前的查询计划。（详细参见[使用Plan Hint进行调优](https://docs.opengauss.org/zh/docs/latest-lite/performance_tuning_guide/plan_hint_optimization_overview.html)）
>
>- 当此guc参数设置为负数时，如果计算的采样样本数大于等于总数据量的2%，且用户表的数据量小于1600000时，ANALYZE所需时间相比guc参数为默认值的时间会有所增加。
>- 当此guc参数设置为负数时，则autoanalyze不生效。

**默认值**：100

## constraint\_exclusion<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_zh-cn_topic_0059779049_s75c4b6565dca48b99f8a70f170c24217"></a>

**参数说明**：控制查询优化器使用表约束查询的优化。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：枚举类型

- on表示检查所有表的约束。
- off表示不检查约束。
- partition表示只检查继承的子表和UNION ALL子查询。

    >[!TIP]须知
    >
    >当constraint\_exclusion为on，优化器用查询条件和表的CHECK约束比较，并且在查询条件和约束冲突的时候忽略对表的扫描。

**默认值**：partition

>[!NOTE]说明
>
>目前， constraint\_exclusion缺省被打开，通常用来实现表分区。为所有的表打开它时，对于简单的查询强加了额外的规划，并且对简单查询没有什么好处。如果不用分区表，可以关掉它。

## cursor\_tuple\_fraction<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_zh-cn_topic_0059779049_s9030e914f1684810ad4ca90ee6f8dbfe"></a>

**参数说明**：优化器估计游标获取行数在总行数中的占比。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：浮点型，0.0～1.0。

>[!TIP]须知
>
>比默认值小的值与使用 “fast start” 为游标规划的值相偏离，从而使得前几行恢复的很快而抓取全部的行需要很长的时间。比默认值大的值加大了总的估计的时间。在最大的值1.0处，像正常的查询一样规划游标，只考虑总的估计时间和传送第一行的时间。

**默认值**：0.1

## from\_collapse\_limit<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_zh-cn_topic_0059779049_s5a63f46b09664fc38df319b9574d1e74"></a>

**参数说明**：根据生成的FROM列表的项数来判断优化器是否将把子查询合并到上层查询，如果FROM列表项个数小于等于该参数值，优化器会将子查询合并到上层查询。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：整型，1～INT\_MAX。

>[!TIP]须知
>
>比默认值小的数值将降低规划时间，但是可能生成差的执行计划。

**默认值**：8

## join\_collapse\_limit<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_zh-cn_topic_0059779049_s512bd7049723411bb70ed54e058226cb"></a>

**参数说明**：根据得出的列表项数来判断优化器是否执行把除FULL JOINS之外的JOIN构造重写到FROM列表中。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：整型，1～INT\_MAX。

>[!TIP]须知
>
>- 设置为1会避免任何JOIN重排。这样就使得查询中指定的连接顺序就是实际的连接顺序。查询优化器并不是总能选取最优的连接顺序，高级用户可以选择暂时把这个变量设置为1，然后指定它们需要的连接顺序。
>- 比默认值小的数值减少规划时间但也降低了执行计划的质量。

**默认值**：8

## plan\_mode\_seed<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_zh-cn_topic_0059779049_sd5bd67263f8d4f5ab052842437eda4a1"></a>

**参数说明**：该参数为调测参数，目前仅支持OPTIMIZE\_PLAN和RANDOM\_PLAN两种。其中：OPTIMIZE\_PLAN表示通过动态规划算法进行代价估算的最优plan，参数值设置为0；RANDOM\_PLAN表示随机生成的plan；如果设置为-1，表示用户不指定随机数的种子标识符seed值，由优化器随机生成\[1, 2147483647\]范围整型值的随机数，并根据随机数生成随机的执行计划；如果用户指定guc参数值为\[1, 2147483647\]范围的整型值，表示指定的生成随机数的种子标识符seed，优化器需要根据seed值生成随机的执行计划。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：整型，-1\~ 2147483647

**默认值**：0

>[!TIP]须知
>
>- 当该参数设置为随机执行计划模式时，优化器会生成不同的随机执行计划，该执行计划可能不是最优计划。因此在随机计划模式下，会对查询性能产生影响，所以建议在升级、扩容、缩容等正常业务操作或运维过程中将该参数保持为默认值0。
>- 当该参数不为0时，查询指定的plan hint不会生效。

## hashagg\_table\_size<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_zh-cn_topic_0059779049_sd3604978a99a48e784619997f8036b61"></a>

**参数说明**：用于设置执行HASH JOIN操作时HASH表的大小。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：整型，0～INT\_MAX/2。

**默认值**：0

## enable\_codegen<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_zh-cn_topic_0059779049_sbe5e1dbabf214873baf37dbb7580a7a3"></a>

**参数说明**： 标识是否允许开启代码生成优化，目前代码生成使用的是LLVM优化。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 布尔型

- on表示允许开启代码生成优化。
- off表示不允许开启代码生成优化。

    >[!TIP]须知
    >
    >目前LLVM优化仅支持向量化执行引擎特性，在其他场景下建议关闭此参数。

**默认值**： on

## codegen\_strategy<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_zh-cn_topic_0059779049_sb93d0db93dd84302b9f45d5da735aa18"></a>

**参数说明**： 标识在表达式codegen化过程中所使用的代码生成优化策略。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 枚举类型

- partial表示当所计算表达式中即使包含部分未被codegen化的函数时，仍可借助表达式全codegen框架调用LLVM动态编译优化策略。
- pure表示当所计算表达式整体可被codegen化时，才考虑调用LLVM动态编译优化策略。

    >[!TIP]须知
    >
    >在开启代码生成优化会导致查询性能下降的场景下可以设置此参数为pure，其他场景下建议不改变此参数的默认值partial。

**默认值**： partial

## enable\_codegen\_print<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_zh-cn_topic_0059779049_s92cb930f59ed4f86ae792faccc38da8c"></a>

**参数说明**： 标识是否允许在log日志中打印所生成的LLVM IR函数。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 布尔型

- on表示允许在log日志中打印IR函数。
- off表示不允许在log日志中打印IR函数。

**默认值**： off

## codegen\_cost\_threshold<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_zh-cn_topic_0059779049_s8956dc23bf5f4bf0b02e3ba53f44ec30"></a>

**参数说明**： 由于LLVM编译生成最终的可执行机器码需要一定时间，因此只有当实际执行的代价大于编译生成机器码所需要的代码和优化后的执行代价之和时，利用代码生成才有收益。codegen\_cost\_threshold标识代价的阈值，当执行估算代价大于该代价时，使用LLVM优化。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 整型，0 \~ 2147483647。

**默认值**： 10000

## enable\_bloom\_filter<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_zh-cn_topic_0059779049_s450b8159407e41fe96dc18ca298e1d16"></a>

**参数说明**： 标识是否允许使用BloomFilter优化。该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 布尔型

- on表示允许使用BloomFilter优化。
- off表示不允许使用BloomFilter优化。

**默认值**： on

## enable\_extrapolation\_stats<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_section251911538557"></a>

**参数说明**： 标识对于日期类型是否允许基于历史统计信息使用推理估算的逻辑。使用该逻辑对于未及时收集统计信息的表可以增大估算准确的可能性，但也存在错误推理导致估算过大的可能性，需要对于日期类型数据定期插入的场景开启此开关。该参数属于SUSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 布尔型

- on表示允许基于历史统计信息使用推理估算的逻辑。
- off表示不允许基于历史统计信息使用推理估算的逻辑。

**默认值**： off

## autoanalyze<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_section114241119217"></a>

**参数说明**： 标识是否允许在生成计划的时候，对于没有统计信息的表进行统计信息自动收集。对于外表和临时表，不支持autoanalyze，如果需要收集统计信息，用户需手动执行analyze操作。如果在auto analyze某个表的过程中数据库发生异常，当数据库正常运行之后再执行语句有可能仍提示需要收集此表的统计信息。此时需要用户对该表手动执行一次analyze操作，以同步统计信息数据。该参数属于SUSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 布尔型

- on表示允许自动进行统计信息收集。
- off表示不允许自动进行统计信息收集。

**默认值**： off

## enable\_analyze\_check<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_section17142163813317"></a>

**参数说明**： 标识是否允许在生成计划的时候，对于在pg\_class中显示reltuples和relpages均为0的表，检查该表是否曾进行过统计信息收集。

该参数属于SUSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 布尔型

- on表示允许检查。
- off表示不允许检查。

**默认值**： off

## enable\_sonic\_hashagg<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_section93071140163618"></a>

**参数说明**： 标识是否依据规则约束使用基于面向列的hash表设计的Hash Agg算子。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 布尔型

- on表示在满足约束条件时使用基于面向列的hash表设计的Hash Agg算子。
- off表示不使用面向列的hash表设计的Hash Agg算子。

>[!NOTE]说明
>
>- 在开启enable\_sonic\_hashagg，且查询达到约束条件使用基于面向列的hash表设计的Hash Agg算子时，查询对应的Hash Agg算子内存使用通常可获得精简。但对于代码生成技术可获得显著性能提升的场景\([enable\_codegen](#zh-cn_topic_0283137690_zh-cn_topic_0237124719_zh-cn_topic_0059779049_sbe5e1dbabf214873baf37dbb7580a7a3)打开后获得较大性能提升\)，对应的算子查询性能可能会出现劣化。
>- 开启enable\_sonic\_hashagg，且查询达到约束条件使用基于面向列的hash表设计的Hash Agg算子时，在Explain Analyze/Performance的执行计划和执行信息中，算子显示为“Sonic Hash Aggregation”，而未达到该约束条件时，算子名称将显示为“Hash Aggregation”，Explain详解请参见[详解](https://docs.opengauss.org/zh/docs/latest-lite/performance_tuning_guide/sql_execution_plan_introduction.html)。

**默认值**： on

## enable\_sonic\_hashjoin<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_section143001361527"></a>

**参数说明**： 标识是否依据规则约束使用基于面向列的hash表设计的Hash Join算子。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 布尔型

- on表示在满足约束条件时使用基于面向列的hash表设计的Hash Join算子。
- off表示不使用面向列的hash表设计的Hash Join算子。

>[!NOTE]说明
>
>- 当前开关仅适用于Inner Join的场景。
>- 在开启enable\_sonic\_hashjoin，查询对应的Hash Inner算子内存使用通常可获得精简。但对于代码生成技术可获得显著性能提升的场景，对应的算子查询性能可能会出现劣化。
>- 开启enable\_sonic\_hashjoin，且查询达到约束条件使用基于面向列的hash表设计的Hash Join算子时，在Explain Analyze/Performance的执行计划和执行信息中，算子显示为“Sonic Hash Join”，而未达到该约束条件时，算子名称将显示为“Hash Join”，Explain详解请参见[详解](https://docs.opengauss.org/zh/docs/latest-lite/performance_tuning_guide/sql_execution_plan_introduction.html)。

**默认值**： on

## enable\_sonic\_optspill<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_section8441164814169"></a>

**参数说明**： 标识是否对面向列的hash表设计的Hash Join算子进行下盘文件数优化。该参数打开时，在Hash Join算子下盘文件较多的时候，下盘文件数不会显著增加。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 布尔型

- on表示优化面向列的hash表设计的Hash Join算子的下盘文件数。
- off表示不优化面向列的hash表设计的Hash Join算子的下盘文件数。

**默认值**： on

## log\_parser\_stats<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_zh-cn_topic_0059778346_s6ff0e1cd09c948469a5e8663cafc209f"></a>

**参数说明**：控制优化器输出parser模块的性能日志。

该参数属于SUSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型

- on表示使用。
- off表示不使用。

**默认值**：off

## log\_planner\_stats<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_section47307885510"></a>

**参数说明**：控制优化器输出planner模块的性能日志。

该参数属于SUSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型

- on表示使用。
- off表示不使用。

**默认值**：off

## log\_executor\_stats<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_section10793131819578"></a>

**参数说明**：控制优化器输出executor模块的性能日志。

该参数属于SUSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型

- on表示使用。
- off表示不使用。

**默认值**：off

## log\_statement\_stats<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_section21484285715"></a>

**参数说明**：控制优化器输出该语句的性能日志。

该参数属于SUSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型

- on表示使用。
- off表示不使用。

**默认值**：off

## plan\_cache\_mode<a name="zh-cn_topic_0283137690_zh-cn_topic_0237124719_section12723161719355"></a>

**参数说明**：标识在prepare语句中，选择生成执行计划的策略。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：枚举类型

- auto表示按照默认的方式选择custom plan或者generic plan。
- force\_generic\_plan表示强制走generic plan。
- force\_custom\_plan表示强制走custom plan。

>[!NOTE]说明
>
>- 此参数只对prepare语句生效，一般用在prepare语句中参数化字段存在比较严重的数据倾斜的场景下。
>- custom plan是指对于preapre语句，在执行execute的时候，把execute语句中的参数嵌套到语句之后生成的计划。custom plan会根据execute语句中具体的参数生成计划，这种方案的优点是每次都按照具体的参数生成优选计划，执行性能比较好；缺点是每次执行前都需要重新生成计划，存在大量的重复的优化器开销。
>- generic plan是指对于preapre语句生成计划，该计划策略会在执行execute语句的时候把参数bind到plan中，然后执行计划。这种方案的优点是每次执行可以省去重复的优化器开销；缺点是当bind参数字段上数据存在倾斜时该计划可能不是最优的，部分bind参数场景下执行性能较差。

**默认值**：auto

## enable\_hypo\_index<a name="section39331040181717"></a>

**参数说明**：控制优化器执行EXPLAIN命令时是否考虑虚拟索引。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型

- on表示使用。
- off表示不使用。

**默认值**：off

## enable\_force\_vector\_engine<a name="zh-cn_topic_0283137548_zh-cn_topic_0237124743_zh-cn_topic_0059778871_se9975818d0e24d84907a2e092ce7347f"></a>

**参数说明**：对于支持向量化的执行器算子，如果其子节点是非向量化的算子，通过设置此参数为on，强制生成向量化的执行计划。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型

- on表示可以向量化的算子强制生成向量化。
- off表示由向量化算子优化器决定是否向量化。

**默认值**：off

## enable\_auto\_explain<a name="section9971149594"></a>

**参数说明**：控制是否开启自动打印执行计划。该参数是用来定位慢存储过程或慢查询，只对当前连接的数据库主节点有效。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型，true表示开启，false表示关闭。

**默认值**：false

## auto\_explain\_level<a name="section24947149514"></a>

**参数说明**：控制自动打印执行计划的日志等级。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：枚举型，LOG或NOTICE，LOG表示在日志中打印执行计划，NOTICE表示以提示的形式打印出计划。

**默认值**：LOG

## enable\_force\_smp

**参数说明**： 控制是否强制开启SMP计划。参数开启后，代价模型默认拉起stream线程的代价为空，当设置并行度并且算子支持并行时强制选择并行路径。

**取值范围**： 布尔型，true表示开启，false表示关闭。

**默认值**： false

## enable\_smp\_dml

**参数说明**： 标识是否允许DML语句并行执行。

**取值范围**： 布尔型，true表示开启，false表示关闭。

**默认值**： true

## query\_dop<a name="zh-cn_topic_0059779049_s01c9d749fe8048928eeb2b47c6f61fbb"></a>

**参数说明**： 用户自定义的查询并行度。该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 整型，1\~64。打开固定SMP功能，系统会使用固定并行度。

>[!NOTE]说明
>
>在开启并行查询后，请保证系统CPU、内存、网络等资源充足，以达到最佳效果。

**默认值**： 1

## enable\_stream\_noblock\_memcopy

**参数说明**：控制是否为本地行式 Stream 启用非阻塞元组缓冲。开启后，当消费者暂时无法接收数据时，生产者可以先将元组存入缓冲区，随后再发送给目标消费者，从而减少等待。缓冲区已满且无法通过非阻塞发送腾出空间时，生产者仍会阻塞等待。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 布尔型，true表示开启，false表示关闭。

**默认值**： false

## stream\_noblock\_memcopy\_buffer\_size

**参数说明**：设置每个生产者最多可同时缓冲的元组数。同一生产者的多个消费者通道共享这一容量。该参数在 `enable_stream_noblock_memcopy` 开启时生效。增大取值可以容纳更多待发送的元组，也会增加缓冲区的内存开销。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**： 整型，64\~8192，且必须是2的幂。

**默认值**： 128

## enable\_seqscan\_dopcost<a name="zh-cn_topic_0283137548_zh-cn_topic_0237124743_section1686640511"></a>

**参数说明**：控制是否对SeqScan代价考虑并行度（query\_dop）进行计算。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型。

- on：表示使用。
- off：表示不使用。

**默认值**：on

## enable\_startwith\_debug<a name="section6842184125615"></a>

**参数说明**：该参数为start with/connect by用于debug的参数，打开参数可以显示start with特性所有涉及的尾列相关信息。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型，true表示开启，false表示关闭。

**默认值**：false

## plan_cache_type_validation

**参数说明**：该参数为计划缓存 (plan cache) 行为控制参数，默认为打开状态。参数关闭时，当计划缓存的结果输出类型格式发生变化时，会主动失效并根据新的输出格式重建计划缓存。参数打开时，数据库会在结果类型变化时报错，保证外部接收到的计划缓存格式保持不变。

该参数属于POSTMASTER类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型。

- on：不允许计划缓存变更结果类型格式。
- off：表示允许计划缓存变更结果类型格式。

**默认值**：true

## enable\_query\_parameterization<a name="section6842184123565"></a>

**参数说明**：该参数为自动参数化功能控制参数，开启该功能时满足条件的SQL语句将会进入参数化流程进行处理。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型。

- on：开启自动参数化功能。
- off：关闭自动参数化功能。

**默认值**：off

## enable\_iud\_fusion<a name="section684218412361"></a>

**参数说明**：该参数用于控制quick planner功能的开启与关闭, quick planner功能开启后可以通过执行计划缓存方式提升部分UPDATE和DELETE语句执行速度

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型。

- on：开启quick planner功能。
- off：关闭quick planner功能。

**默认值**：off

## enable\_func\_cache<a name="zh-cn_topic_0059779049_s01c9d749fe8048928eeb2b47c6f61fbb"></a>

**参数说明**：用户自定义函数启用结果缓存功能。

该参数属于USERSET类型参数，请参考[表1](../database_administration_guide/reset_parameters.md#zh-cn_topic_0283137176_zh-cn_topic_0237121562_zh-cn_topic_0059777490_t91a6f212010f4503b24d7943aed6d846)中对应设置方法进行设置。

**取值范围**：布尔型。

- on：开启函数结果缓存功能。
- off：关闭函数结果缓存功能。

**默认值**：off
