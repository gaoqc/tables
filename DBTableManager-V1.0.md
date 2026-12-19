# 数据库表结构及常用 SQL 管理工具 V1.0 详细设计说明书

版本：1.0 | 状态：开发需求基线 | 目标环境：Chrome / Edge 桌面浏览器

## 1. 实现任务与交付要求

根据本文实现一个完整、可实际使用的离线数据库知识库，而非演示页面。交付 db-table-manager.html，所有 HTML、CSS、JavaScript 及必要第三方库均内嵌。双击以 file:// 打开即可使用，不需要服务器、安装、构建、数据库连接、账号或网络。不得使用 CDN、远程字体、遥测或外部 API。交付时附使用说明、测试结果及已知限制。不得以模拟数据、空按钮或 TODO 代替功能。首次启动为空数据集。本文中的 SQL 均为测试示例，不执行 SQL。

## 2. 产品范围

P0：Oracle 及 OceanBase Oracle 模式 DDL 批量导入、表及字段备注解析、主键索引解析、常用 SQL 单条/批量管理、多数据库/业务系统、统一搜索、五项表详情、编辑删除、IndexedDB 自动保存、同级 dbdata JSON 同步、备份恢复、异常提示、复制。

不做：数据库连接、SQL 执行、云同步、多人协作、AI 搜索、ER 图、历史 DDL 差异比较、MySQL/PostgreSQL 方言完整兼容。主键及索引名称暂不作为独立全局搜索类别。后续可增加收藏、最近访问及结构差异对比。

## 3. 页面与交互

单页应用，顶部导航：搜索首页、表管理、SQL 管理、备份恢复。顶部显示当前数据库/业务系统筛选（默认全部）、表/字段/SQL 数量。首页搜索框始终醒目，提供清空、分类筛选、导入建表 SQL、添加常用 SQL。桌面优先，窗口缩小时可横向滚动表格；长 SQL 保留换行、可折叠、等宽字体、语法高亮及复制。复制失败时允许手动选择文本。底部显示 IndexedDB 与 JSON 独立保存状态、目录授权及重试入口。所有按钮可操作，危险操作二次确认。键盘可访问，搜索框支持 Escape 清空。

### 3.1 搜索规则

输入即搜索，建议 150ms 防抖。忽略大小写，去除首尾空白，空格分隔关键词采用 AND；每个关键词可命中同一对象的不同属性，不跨对象匹配。支持中文、英文、数字、下划线及 SQL 符号，按字面子串匹配，不将输入解释为正则。空搜索展示表清单及最近录入入口，不默认展开全部 SQL。分类顺序固定：表、字段、常用 SQL。分类内按完整属性精确匹配、前缀匹配、包含匹配排序；同分按名称及稳定 ID 排序。表按 ID 去重，字段按所属表和字段 ID 去重，SQL 按 ID 去重；允许同一表同时出现在不同类别。高亮所有匹配关键词，使用安全文本节点，禁止将用户内容直接拼接到 innerHTML。

| 分类 | 搜索属性 | 展示 |
|---|---|---|
| 表 | 表名、限定表名、表备注 | 表名、备注、数据库/Schema、字段/主键/索引/SQL 数量 |
| 字段 | 字段名、字段备注 | 字段名、类型、是否必填、默认值、备注、所属表 |
| 常用 SQL | SQL 全文、名称、备注、标签 | SQL 名称、全文、关联表、复制 |

结果分类显示数量，空分类隐藏；无匹配时提示。大结果分页或分批渲染（默认每类50条），保持排序。点击字段结果的所属表打开表详情，不改变搜索词或丢失原结果。SQL 全文命中长文本时显示命中位置附近内容，并可展开完整 SQL。

### 3.2 表详情

点击表名称展开五项，默认不展开具体内容；点击选项展示对应面板，再点击可收起。允许多个表独立展开。

1. 建表 SQL：展示原始 CREATE TABLE 及归属该表的 COMMENT、CREATE INDEX、ALTER TABLE 等语句，保持原始文本和导入顺序；提供全部复制。不得根据解析结果重建并冒充原始 DDL。
2. 字段列表：按 DDL 原始字段顺序展示下表；支持复制字段名及定义。
3. 主键：展示约束名称（未命名则标记）、单/联合主键、字段及顺序、类型、已知关联索引、原始定义片段和复制。无定义显示“未发现主键定义”。
4. 索引：名称、类型、唯一性、字段/表达式及顺序、ASC/DESC、LOCAL/GLOBAL/未指定、原始定义；点击名称展开 SQL。无显式定义显示“未发现索引定义”。
5. 常用 SQL：显示关联 SQL 名称、备注、标签，点击展开全文，提供复制和编辑入口。

| 序号 | 字段名称 | 字段类型 | 是否必填 | 默认值 | 主键 | 索引 | 字段备注 |
|---|---|---|---|---|---|---|---|
| 1 | ORDER_ID | VARCHAR2(32) | 是 | — | PK | — | 订单编号 |
| 2 | CUSTOMER_ID | VARCHAR2(32) | 是 | — | — | IDX | 客户编号 |
| 3 | AMOUNT | NUMBER(18,2) | 否 | 0 | — | — | 订单金额 |
| 4 | STATUS | VARCHAR2(2) | 是 | '01' | — | IDX | 订单状态 |
| 5 | CREATE_TIME | DATE | 否 | SYSDATE | — | IDX | 创建时间 |

必填依据数据库非空约束（含有效主键隐含非空）；可空显示否，无法可靠确定显示未知。禁用约束或复杂 ALTER 导致状态不明时不得误判。默认值保留原始表达式，未定义显示 —，显式 DEFAULT NULL 显示 NULL。默认值不改变必填判断。PK/IDX 可点击查看关联详情；多个索引显示数量或名称。函数索引只在能可靠识别字段时标记关联。字段搜索结果采用相同定义语义，不合并同名字段。

## 4. 表管理与导入

表管理提供系统/Schema 筛选、搜索、批量导入、查看、编辑 DDL、删除。数据库/业务系统为用户自定义逻辑分组（如 Oracle生产、OB测试），支持新增改名；默认一个分组。Schema 可在导入时指定默认值，显式限定名优先。无 Schema 时保存为空，不猜测。

导入弹窗：选择数据库/系统、默认 Schema、粘贴一个或多个 DDL、解析预览、确认导入。预览显示新增/重复/更新/异常表、字段数量、未关联语句、原始位置和原因。支持覆盖、跳过、逐表确认；默认不静默覆盖。覆盖保留 tableId 和常用 SQL 关联，替换旧字段/主键/索引及 DDL；提醒本次脚本可能不完整。单独 COMMENT/INDEX/ALTER 导入属于增量更新，不清空其他信息。解析失败的表不覆盖已有有效结构；允许用户明确确认保存原文为部分解析状态。未知语句保留在导入记录中，提供查看/复制/重新导入。确认操作应事务化，失败回滚。取消不改变数据。

表唯一身份为 databaseId + 规范化 Schema + 规范化表名；未加引号标识符按 Oracle 规则转大写，双引号标识符保留大小写及转义。显示保留原始名称。删除表时级联删除其字段、主键、索引及关联边，不删除常用 SQL。改名涉及身份变化时提示冲突并保留关联；数据库分组删除前明确影响范围。

## 5. 常用 SQL 管理

单条录入：SQL 名称必填（可自动生成可编辑标题）、SQL 内容必填、数据库/系统上下文、备注、标签、关联表（可为空或多选）。批量录入：粘贴多条 SQL，按安全语句边界切分，预览每条标题、内容、关联表，允许合并为一个脚本条目；不支持可靠切分的 PL/SQL 块按完整脚本保存并提示。允许重复 SQL 但提示同上下文完全相同内容。提供列表、搜索、编辑、删除、复制。

自动识别 FROM、JOIN、UPDATE、INSERT INTO、DELETE FROM、MERGE INTO/USING 等实际表引用，考虑子查询、别名、Schema、引号、CTE 名称及字符串/注释。复杂语句采用尽力识别并提示，不承诺完整 SQL 语义分析。默认只匹配指定数据库；同名多 Schema 无法消歧时让用户选择，不盲目关联。未导入表的引用保留待关联，后续导入时尝试匹配并提示。手动关联/排除优先于自动结果，编辑 SQL 后预览关联变化。SQL 与表多对多，正文只保存一次。删除 SQL 只删除其关联边。

## 6. DDL 解析设计

### 6.1 支持范围

完整提取 CREATE TABLE、COMMENT ON TABLE/COLUMN、CREATE [UNIQUE] INDEX、常见 ALTER TABLE ADD PRIMARY KEY/ADD CONSTRAINT、字段内及表级主键、联合主键、NOT NULL/NULL、DEFAULT、常见类型 VARCHAR2、NVARCHAR2、CHAR、NCHAR、NUMBER、FLOAT、DATE、TIMESTAMP、CLOB、BLOB、RAW 等。保留类型长度、精度、BYTE/CHAR 语义。支持命名/未命名约束、USING INDEX 引用。UNIQUE/CHECK/FK 可提取基本信息，不能误当字段。函数索引、BITMAP、LOCAL/GLOBAL、ASC/DESC、分区索引识别并保留。PARTITION BY、TABLESPACE、STORAGE 等复杂尾部属性完整保留原文，不要求完整结构化。未支持的 ALTER（如复杂 MODIFY、DROP、禁用约束）必须警告并标记相关元数据可能不完整。

### 6.2 解析算法要求

采用词法扫描加结构解析，不能简单按逗号、分号或单个正则切分。扫描器记录字符位置、括号深度、单引号字符串（含双单引号转义）、双引号标识符、Oracle q 引号、行注释 --、块注释 /* */。仅在普通状态且适当括号层级切分；识别独立行 / 作为脚本分隔符，不把除法当分隔符。未闭合括号/引号报告位置。支持末尾无分号的完整语句。

先扫描全部语句并分类，再解析 CREATE TABLE 主体（定位匹配括号），按顶层逗号拆分字段及表约束。识别类型与约束边界；DEFAULT 表达式到下一顶层合法约束关键字为止，保留字符串和函数原文。再按数据库及限定名关联 COMMENT、ALTER、INDEX，允许备注或索引出现在 CREATE 前。按原始顺序应用同一对象的重复增量定义，冲突提示。COMMENT IS NULL 清除备注。主键字段顺序及索引表达式顺序不可重排。主键隐含索引不得凭空创建，唯一索引不等于主键。未命名约束使用内部 ID，不伪造数据库名称。CTAS、复杂对象表、动态 DDL 等无法可靠解析时保留原文并报告，不得默默产生错误字段。

### 6.3 原文与派生数据

每条语句保留原始文本、来源批次、序号、位置、解析状态；表详情引用相关语句。更新备注或索引时保留有效增量语句，历史覆盖版本由备份承担。字段、主键、索引是原文的派生结构；编辑 DDL 后重新解析。部分解析结果必须显著标记，未知值不得伪装为否或空。

## 7. 数据模型

所有 ID 使用稳定随机 ID；时间使用 ISO 8601 UTC；JSON 包含 schemaVersion（格式版本）及 revision（数据修订版本），两者不可混淆。字段可选属性使用 null 表示未知/不适用；默认值另设 hasDefault 区分未定义。建议 IndexedDB object stores 与 JSON 集合对应。

| 集合 | 核心属性 |
|---|---|
| metadata | schemaVersion, datasetId, revision, revisionId, parentRevisionId, updatedAt, contentHash |
| databases | id, name, dialect, defaultSchema, createdAt, updatedAt |
| tables | id, databaseId, schema, name, normalizedSchema, normalizedName, comment, parseStatus, createdAt, updatedAt |
| fields | id, tableId, name, normalizedName, ordinal, dataTypeRaw, nullable(true/false/null), hasDefault(true/false/null), defaultRaw, comment, definitionRaw |
| primaryKeys | id, tableId, name(nullable), orderedColumns, usingIndexName, definitionRaw, status |
| indexes | id, tableId, schema, name, unique, indexType, orderedExpressions, locality, definitionRaw, parseStatus |
| sqls | id, databaseId(nullable), title, content, remark, tags, unresolvedReferences, createdAt, updatedAt |
| relations | id, tableId, sqlId, source(auto/manual), state(active/excluded) |
| ddlStatements | id, tableId(nullable), batchId, ordinal, rawText, statementType, parseStatus, warnings |
| settings | searchPreferences, backupEnabled, backupRetention, selectedDatabase |

主键 orderedColumns 包含字段名、字段 ID（可未知）、顺序；索引 orderedExpressions 包含表达式、可识别字段、顺序、排序方向。关系边唯一键为 tableId+sqlId。表的唯一身份建立唯一索引；fields/tableId、indexes/tableId、primaryKeys/tableId、relations/tableId 和 sqlId 建立查询索引。目录句柄、同步状态及设备本地配置仅存 IndexedDB，不序列化到 JSON。搜索缓存可重建，不作为权威数据。导入 JSON 校验类型、版本、唯一键、引用完整性、大小及哈希；未知未来版本拒绝覆盖，旧版本通过显式迁移处理。

## 8. 持久化及文件目录

```text
DBTableManager/
  db-table-manager.html
  dbdata/
    db-data.json
    backup/
      db-data-20261219-090000.json
```

IndexedDB 是运行时主存储；db-data.json 是完整可迁移副本，包含第7节业务集合。HTML 不保存业务数据。使用 File System Access API，在用户点击绑定目录时调用目录选择器，请用户选择 HTML 所在文件夹，授权后创建 dbdata/backup。不能假设网页自动获得同级目录访问权，也不能依赖 fetch(file://...)。保存目录句柄到 IndexedDB，启动时查询权限；需要重新授权时由用户点击触发。Chrome/Edge file:// 支持及企业策略必须实测。API 不可用或拒绝授权时降级为 IndexedDB + 手动 JSON 导入/下载，提示用户将文件放入 dbdata。若 IndexedDB 也不可用，明确提示临时会话模式及数据丢失风险，要求导出，不声称已保存。

### 8.1 启动与同步

打开 IndexedDB 并迁移结构；恢复目录句柄；有权限时读取 JSON，校验后比较 datasetId、revisionId、最后同步基线及哈希。两者均空则初始化。仅 JSON 有数据则恢复；仅 IndexedDB 有数据则确认创建文件。相同内容直接进入；本地单边修改且磁盘仍为基线则同步；磁盘单边修改且本地仍为基线则确认加载；双边修改、数据集不同或无法确认基线则暂停自动覆盖，展示两份数据的统计/时间/版本，让用户备份后选择保留一份。不能仅依靠时间戳或 revision 数字判断新旧。损坏 JSON 不覆盖 IndexedDB；保留损坏文件并提示恢复。

### 8.2 保存协议

业务变更在单个 IndexedDB 事务中提交数据及新修订标识，提交成功后更新搜索缓存和界面；标记 JSON 待同步。串行化文件写入任务，短时间连续变更合并，写入前重新读取磁盘基线防止覆盖外部变更。通过 createWritable 写入完整 JSON 并 close 后才标记成功，必要时回读校验。若期间又有更新，仅标记实际写入的修订已同步，继续处理最新修订。失败保留本地数据、待同步状态和重试入口。不得依赖关闭页面时异步写入。多标签页使用 Web Locks（可用时）或限制单写入会话，其他页面只读/提示刷新；外部程序同时写文件无法保证完全原子协调，冲突时停止覆盖。

### 8.3 备份恢复

默认开启自动备份：每天首次修改前备份旧快照；批量覆盖、清空、恢复外部备份前额外备份。自动备份保留最近7份，手动备份不自动删除，文件名冲突加后缀。仅页面打开且有目录权限时运行；无权限提示手动下载备份。危险操作前若备份失败，默认阻止并允许用户明确确认后继续。恢复先预览统计和版本，校验成功后确认替换整个数据集，备份当前数据，再事务化恢复及同步。手动导出始终从最新已提交 IndexedDB 生成。不得将目录句柄或本地路径写入可迁移数据。

## 9. 技术架构与安全

逻辑模块：UI/路由、DDL tokenizer/parser、SQL reference extractor、domain service、search service、IndexedDB repository、JSON sync/backup、validation/migration。可用原生 JS 模块化组织在单文件脚本中；不依赖 file:// 外部模块加载。解析与搜索尽量为纯函数，存储与 UI 解耦。大型导入分批或使用内嵌 Worker（受策略限制时降级），展示进度，避免冻结。禁止 eval/new Function 执行输入，SQL 只作为文本。所有导入内容不可信，安全渲染、限制文件大小（建议100 MiB，可配置）、防止原型污染，错误信息不上传。数据不加密，受本地文件和浏览器配置保护；不录入真实客户信息、密码、密钥，遵守单位数据管理要求。

性能验收目标（非实测）：1000张表、50000字段、5000条常用 SQL，普通搜索在目标办公电脑上 200ms 内完成计算（不含防抖），分页渲染避免长列表阻塞。文件同步耗时单独记录。支持中文及 Unicode，JSON UTF-8。界面不得因长名称、长 SQL 或异常数据崩溃。

## 10. 测试输入样例

以下仅为验收夹具，不是实现代码。

```sql
COMMENT ON TABLE APP.FUND_ORDER IS '基金订单信息表';
CREATE TABLE APP.FUND_ORDER (
  ORDER_ID VARCHAR2(32) NOT NULL,
  CUSTOMER_ID VARCHAR2(32) NOT NULL,
  AMOUNT NUMBER(18,2) DEFAULT 0,
  STATUS VARCHAR2(2) DEFAULT '01' NOT NULL,
  CREATE_TIME DATE DEFAULT SYSDATE,
  REMARK VARCHAR2(200) DEFAULT 'A,B;C',
  EXTRA VARCHAR2(100) DEFAULT q'[x,y;z]',
  NULL_VAL VARCHAR2(10) DEFAULT NULL,
  CONSTRAINT PK_ORDER PRIMARY KEY (ORDER_ID, CUSTOMER_ID)
);
COMMENT ON COLUMN APP.FUND_ORDER.CUSTOMER_ID IS '客户编号';
COMMENT ON COLUMN APP.FUND_ORDER.AMOUNT IS '订单金额';
CREATE INDEX APP.IDX_ORDER_STATUS ON APP.FUND_ORDER (STATUS, CREATE_TIME DESC) LOCAL;
CREATE UNIQUE INDEX APP.IDX_ORDER_U ON APP.FUND_ORDER (ORDER_ID);
CREATE INDEX APP.IDX_ORDER_FN ON APP.FUND_ORDER (UPPER(REMARK));
CREATE TABLE APP.FUND_CUSTOMER (
  CUSTOMER_ID VARCHAR2(32) PRIMARY KEY,
  CUSTOMER_NAME VARCHAR2(100)
);
COMMENT ON TABLE APP.FUND_CUSTOMER IS '基金客户信息表';
COMMENT ON COLUMN APP.FUND_CUSTOMER.CUSTOMER_ID IS '客户编号';
CREATE TABLE APP.TEST_PK (A NUMBER, B NUMBER);
ALTER TABLE APP.TEST_PK ADD CONSTRAINT PK_TEST PRIMARY KEY (B,A);
```

常用 SQL 测试：

```sql
SELECT A.CUSTOMER_NAME, B.AMOUNT
FROM APP.FUND_CUSTOMER A JOIN APP.FUND_ORDER B
ON A.CUSTOMER_ID = B.CUSTOMER_ID;
UPDATE APP.FUND_ORDER SET STATUS = '02' WHERE ORDER_ID = :id;
SELECT 'FROM FAKE_TABLE; --' FROM DUAL;
```

## 11. 验收测试清单

| ID | 操作 | 预期结果 |
|---|---|---|
| T01 | 断网双击 HTML | 正常打开，无外部网络请求 |
| T02 | 导入第10节 DDL | 3表、12字段、3主键、3显式索引；备注正确关联 |
| T03 | 检查 AMOUNT、REMARK、EXTRA | 精度和带逗号分号默认值完整 |
| T04 | 查看 NULL_VAL 与 CUSTOMER_NAME | 显式 NULL 与未定义默认值区分 |
| T05 | 查看主键及字段 | ORDER_ID/CUSTOMER_ID 必填；TEST_PK 顺序 B,A 且非空 |
| T06 | 查看索引 | DESC、LOCAL、唯一性及函数表达式保留；不虚构主键索引 |
| T07 | 搜索 客户 | 表结果在字段前，字段备注命中；SQL 标题含客户时排第三 |
| T08 | 搜索 customer_id | 忽略大小写；两个同名字段分别显示，关联 SQL 命中 |
| T09 | 搜索 客户 编号 | 同对象 AND 匹配，不跨不同字段 |
| T10 | 搜索特殊符号及无结果 | 字面匹配，无异常，空结果提示 |
| T11 | 展开表五项并复制 | 内容真实完整，复制正确，展开状态独立 |
| T12 | 批量录入常用 SQL | 第一条关联两表，第二条关联订单表，字符串内 FAKE_TABLE 不关联 |
| T13 | 手动调整 SQL 关联并编辑 | 手动选择保留，自动变化可预览 |
| T14 | 不同数据库导入同名表 | 分开存储，搜索显示上下文 |
| T15 | 覆盖表结构 | 保留 tableId 和 SQL 关联，更新派生字段索引 |
| T16 | 单独导入 COMMENT | 仅更新目标备注，其他定义不丢失 |
| T17 | 导入损坏 DDL | 报告错误位置，不覆盖原有效表 |
| T18 | 删除表/SQL | 正确清理关联，删除表不删除 SQL |
| T19 | 关闭重开浏览器 | 已提交 IndexedDB 数据恢复 |
| T20 | 授权同级目录并修改 | 创建 dbdata/db-data.json，修订及内容一致 |
| T21 | 拒绝权限/API 不可用 | IndexedDB 正常保存，提示手动导出 |
| T22 | 模拟文件写入失败 | 本地数据保留，JSON 待同步，可重试 |
| T23 | 新浏览器导入 JSON | 表、字段、索引、SQL、关联完整恢复 |
| T24 | 两端独立修改 | 停止自动覆盖，备份后人工选择 |
| T25 | 导入损坏/未来版本 JSON | 拒绝覆盖现有数据 |
| T26 | 批量覆盖及清空 | 二次确认，变更前备份，恢复有效 |
| T27 | 录入 HTML/script 字符串 | 只显示文本，不执行脚本 |
| T28 | 大规模数据测试 | 记录搜索、渲染、导入、同步耗时，检查目标 |
| T29 | 双引号标识符、Schema、注释 | 正确识别身份，注释不误切分 |
| T30 | 两标签页并发写入 | 不静默覆盖，冲突提示或单写入限制 |
| T31 | 无主键/无索引表 | 显示未发现定义，不虚构对象 |
| T32 | 取消导入预览 | 数据、修订号、关联均不改变 |
| T33 | 未导入表引用后补录 | 提示待关联，后续可匹配，不误关联同名表 |
| T34 | 默认值、非空约束复杂或未知 | 保留原文并提示未知，不误判 |

注意：测试夹具中的 LOCAL 索引仅用于解析覆盖，不代表脚本可以在真实非分区表上成功执行。本工具不验证数据库执行合法性。

## 12. 实现顺序及完成定义

阶段一：先验证目标浏览器 file:// 下 IndexedDB、目录选择、文件读写及重启授权恢复，记录限制。阶段二：实现数据模型、词法扫描及 DDL/SQL 解析，使用夹具测试。阶段三：实现导入预览、管理、搜索、五项详情及复制。阶段四：实现 JSON 同步、冲突、备份恢复及降级。阶段五：安全、性能、异常及离线验收。

完成标准：所有 P0 功能可实际使用，测试逐项记录通过/失败/环境限制；任何不支持语法必须可见提示并保留原文。交付单 HTML 及简明操作说明。不要引入未要求的服务器、框架运行环境或数据库连接。若目录授权受企业策略限制，必须保留手动备份方案，不得声称自动同步成功。若需求存在未明确细节，优先选择不丢数据、可逆、离线、安全且简单的方案，并在交付说明中列出假设。
