## 一、Codex 会话中的组织调整方式

已读取会话 `codex://threads/01a2c9e1-c533-7d72-9961-75f525e0985b`，调整规则如下：

| 事业部   | 调整前                            | 调整后                                                               |
| ----- | ------------------------------ | ----------------------------------------------------------------- |
| 分拨事业部 | 9级：大区→分拨中心→分区→分拨→区→组           | 7级或8级：大区（原分拨中心）→分拨（5级）/分区（5级）→区（6/7级）→组（7/8级）；分拨中心、大部分分区取消        |
| 取派事业部 | 10级：大区→取派中心→分区→区→取派部→片区→点部/干线组 | 7级：大区（原取派中心）→分区（5级）→取派部/分拨站（6级）→点部/干线组（7级）；原取派中心、取派区、片区取消，取派部打散重组 |

关键点：TOS 组织表的 `level1~level9` 由 `tb_department_new_setting` 标签配置映射，当前 UAT 仍是旧映射；本次调整后组织层级整体上移，同一 `topClassLevel` 对应的组织类型发生变化。

## 二、运营监控模块定位

- **tos-report**：`qualityManagementV2` 模块（Controller/Service + Doris Mapper），权限校验类 [QualityMonitoringValidator.java](D:/code/tos-report/tos-report-core/src/main/java/com/kyexpress/erp/coo/tos/report/auth/validator/child/QualityMonitoringValidator.java#L39-L46) 注释为“营运质量监控”。
- **tos-report-ext**：仅存在 `tos-report-ext-quality_management/target` 空目录，未纳入 git 和根 pom，无源码实现。
- **tos-report-cfg**：未发现运营监控实现或配置。

## 三、核实到的异常点（仅列异常）

### 异常1：旧层级→旧组织标签固定映射，组织调整后按标签查询错位或为空【高】

[QualityMonitoringValidator.convertTag](D:/code/tos-report/tos-report-core/src/main/java/com/kyexpress/erp/coo/tos/report/auth/validator/child/QualityMonitoringValidator.java#L205-L223) 在 `actionType=3`（按标签查询）且 `tags` 为空时，用 `topClassLevel` 查固定枚举生成旧组织标签：

- 取派：[TagTopClassDispatchEnum.java](D:/code/tos-report/tos-report-core/src/main/java/com/kyexpress/erp/coo/tos/report/core/enums/TagTopClassDispatchEnum.java#L18-L38)
  - `4 → 取派中心(820405509)`，新架构4级是取派大区，取派中心已取消
  - `6 → 取派区(666272469)`，取派区已取消
  - `7 → 取派部(338769563)`，新架构7级是点部/干线组
  - `9 → 点部(820118764)`，点部已调整为7级
- 分拨：[TagTopClassAllocateEnum.java](D:/code/tos-report/tos-report-core/src/main/java/com/kyexpress/erp/coo/tos/report/core/enums/TagTopClassAllocateEnum.java#L18-L28)
  - `4 → 分拨中心(1327746239)`，分拨中心已取消
  - `5 → 分拨分区(1327718913)`，大部分分区取消
  - `6 → 分拨(1327714899)`，新架构6级在保留分区组织中是“区”，与分拨语义不一致
  - `7/8/9` 无映射，返回空标签

生成的旧标签随后进入公共 SQL 片段 `depart_id_tmp` 的 `actionType == 3` 过滤条件（[NamespaceDepartMapper.xml:250-256](D:/code/tos-report/tos-report-core/src/main/resources/com/kyexpress/erp/coo/tos/report/core/mapper/common/NamespaceDepartMapper.xml#L250-L256)），而运营监控查询大量使用 `dim_department`（其内部包含 `depart_id_tmp`，见 [NamespaceDepartMapper.xml:10-16](D:/code/tos-report/tos-report-core/src/main/resources/com/kyexpress/erp/coo/tos/report/core/mapper/common/NamespaceDepartMapper.xml#L10-L16)）。

**触发条件**：请求传 `actionType=3`、`tags` 为空，且为分拨/取派查询（`queryType!=2` 或 `departType=10`）。
**异常表现**：过滤条件仍用旧标签编码，调整后对应标签消失则查询结果为空；若旧标签被复用或层级下移，则查到错误层级的组织数据。销售组织（`queryType=2`）不在本次调整范围，不受该枚举影响。

### 异常2：取签超时明细固定读取第7级字段作为“所属取派部”【高，需上游联动确认】

[QualityManagementFetchOverTimeMapper.xml:444](D:/code/tos-report/tos-report-provider/src/main/resources/com/kyexpress/erp/coo/tos/report/provider/mapper/doris/qualityManagementV2/QualityManagementFetchOverTimeMapper.xml#L444) 从 `operation_quality_control_overtime_ticket_temp3` 直接取 `level7_name`，映射到 [FetchSignTimeOutDetailResp.java:75](D:/code/tos-report/tos-report-api/src/main/java/com/kyexpress/erp/coo/tos/report/vo/qualityManagementV2/FetchSignTimeOutDetailResp.java#L75) 的 `level7Name`，字段注释明确为“所属取派部”。

调整前取派部是7级，调整后取派部变为6级，点部/干线组变为7级。若上游临时表仍按旧“第7级=取派部”填充该列，明细中的“所属取派部”将变为点部/干线组或为空。

**核实边界**：上游 `operation_quality_control_overtime_ticket_temp3` 的生成逻辑不在本地 tos-report/tos-report-ext/tos-etl/coo 仓库中，未能确认其取数口径；UAT 该表最新数据日期为 2026-05-14，无法验证切换后实际值。已确认的是监控侧固定消费 `level7_name`。

### 异常3：削峰车列表写死层级9并作为 departLevel 返回【中，前端消费待确认】

[QualityManagementFetchOvertTimeController.java:74](D:/code/tos-report/tos-report-provider/src/main/java/com/kyexpress/erp/coo/tos/report/provider/controller/qualityManagementV2/QualityManagementFetchOvertTimeController.java#L74) 的 `getFetchTimeoutDetailPeakList` 强制 `setTopClassLevel(9)`；对应 SQL 在 [QualityManagementFetchOverTimeMapper.xml:301](D:/code/tos-report/tos-report-provider/src/main/resources/com/kyexpress/erp/coo/tos/report/provider/mapper/doris/qualityManagementV2/QualityManagementFetchOverTimeMapper.xml#L301)、[338](D:/code/tos-report/tos-report-provider/src/main/resources/com/kyexpress/erp/coo/tos/report/provider/mapper/doris/qualityManagementV2/QualityManagementFetchOverTimeMapper.xml#L338)、[362](D:/code/tos-report/tos-report-provider/src/main/resources/com/kyexpress/erp/coo/tos/report/provider/mapper/doris/qualityManagementV2/QualityManagementFetchOverTimeMapper.xml#L362) 行直接把它作为 `depart_level` 输出，经 resultMap 写入 `departLevel`（继承自 [TosGenericVO.java:42](D:/code/tos-report/tos-report-core/src/main/java/com/kyexpress/erp/coo/tos/report/domain/vo/TosGenericVO.java#L42)）。

调整后取派点部/干线组为7级、分拨组为7/8级，本次调整范围内不再存在9级组织。若前端按返回的 `departLevel` 判断层级、钻取或展示，将得到错误的“9级”。本地仓库未找到 `departLevel` 的消费代码，实际是否影响前端需确认。

## 四、已排除项（不属于本次调整异常）

- `topClassLevel=1~4` 在首页/客户详情/权重/场地滞留等 SQL 中用于**行政区域省市区镇**或**场地类型（分拨/分拨站/点部/车）**，不是组织层级，见 [QualityManagementCommonDorisMapper.xml:475-488](D:/code/tos-report/tos-report-provider/src/main/resources/com/kyexpress/erp/coo/tos/report/provider/mapper/doris/qualityManagementV2/QualityManagementCommonDorisMapper.xml#L475-L488)、[QualityManagementDorisGroundDelayGoodsMapper.xml:301-310](D:/code/tos-report/tos-report-provider/src/main/resources/com/kyexpress/erp/coo/tos/report/provider/mapper/doris/qualityManagementV2/QualityManagementDorisGroundDelayGoodsMapper.xml#L301-L310)。
- `organization_type=10/20`、`child_organization_type=20` 按分拨/取派组织类型过滤，组织类型未变化。
- 销售组织 `hierarchyCode==4` 的大区同层展示（[QualityMonitoringValidator.java:350-364](D:/code/tos-report/tos-report-core/src/main/java/com/kyexpress/erp/coo/tos/report/auth/validator/child/QualityMonitoringValidator.java#L350-L364)），销售体系不在本次调整范围。
- `QualityManagementMainDetailService`、`QualityManagementExternalFeeService` 中的 `setHierarchy(1/2)` 在运营监控 Mapper XML 中没有对应的 `#{hierarchy}` SQL 消费，属无效赋值。
- `dim_department_data` 的 `hierarchy_code as depart_level`、`last_tier` 等仅作展示/汇总，未发现按固定层级过滤。
- 分拨权限校验中 `limit=6` 的固定层级截断（[QualityMonitoringValidator.java:63-66](D:/code/tos-report/tos-report-core/src/main/java/com/kyexpress/erp/coo/tos/report/auth/validator/child/QualityMonitoringValidator.java#L63-L66)、[DepartmentIdValidator.java:384-385](D:/code/tos-report/tos-report-core/src/main/java/com/kyexpress/erp/coo/tos/report/auth/util/DepartmentIdValidator.java#L384-L385)）：实际 `department_id_route` 以 `/` 分隔，代码按 `,` 截取会得到空串并放行，属既有历史缺陷，不因本次调整触发，未计入。

## 五、结论

运营/营运监控对应 `tos-report` 的 `qualityManagementV2`，**存在本次组织调整触发的异常点**，主要集中在旧层级→旧组织标签固定映射、固定读取第7级名称字段，以及写死层级9作为出参；`tos-report-ext`、`tos-report-cfg` 无运营监控实现，不受影响。

验证方式：使用 CodeGraph 查询 `tos-report` 组织标签/权限校验相关符号，结合源码与 Mapper XML 定向核查，并通过 DBX 只读查询 UAT `tb_department_new`、`operation_quality_control_overtime_ticket_temp3` 表结构/数据范围。未修改任何代码或数据。