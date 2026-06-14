# RubberDB v2.0 模型 · 整合 TAIR 与 HeveaDB 的新设计

> **文档目的**：在 `RubberDB_Architecture.md` (v0.1) 的基础上，吸收 `TAIR_Analysis.md` 和 `HeveaDB_Analysis.md` 的核心洞察，重新设计 RubberDB 的数据模型、信息架构、关键页面与运营策略。
>
> **文档定位**：这是 v0.1 的**继承者**而非替代品——v0.1 的技术栈选型（FastAPI / PostgreSQL 16 / Next.js 14 / JBrowse 2 / MinIO / Meilisearch）几乎全部保留，但 schema 与 UX 围绕"以 locus 为枢纽 + 跨物种为目的 + curation 为命脉"三句话**结构性升级**。
>
> **撰写者上下文**：本文档基于三份输入合成——最初策划讨论（确立"多物种 + 全数据/链接 + 上传下载 + 易扩展"的产品需求）、HeveaDB 深度分析（揭示橡胶领域唯一同类产品的 8 个借鉴点和 8 个教训）、TAIR 深度分析（揭示植物模式生物数据库 27 年验证的 11 个最佳实践和 3 个教训）。

---

## 1. 设计哲学的演进

### v0.1 的三句话原则（保留）

1. 整合优先于自建
2. Schema 比 UI 更重要
3. 每个模块都可以独立替换

### v2.0 增补的三句话（新增）

4. **Locus 是枢纽，物种是属性**——所有数据通过 locus 关联，跨物种关系通过 locus-locus 边
5. **跨物种是目的，不是副产品**——多物种比较 + 产胶通路深度是差异化的核心，schema 必须为此服务
6. **Curation 是命脉，工程是骨架**——预算和注意力应倾斜到人工策展（参考 TAIR 27 年验证），工程是支撑而非主角

---

## 2. 三源整合矩阵（最重要的 cheatsheet）

下表把 30 个关键设计点按"来源 → RubberDB v2.0 落地方式"打通。是整份文档的导航：

| # | 设计点 | TAIR | HeveaDB | RubberDB v2.0 落地 |
|---|---|:---:|:---:|---|
| 1 | Locus 为枢纽的星型 schema | ★★★ 验证 25 年 | — | ⭐ 核心改动：v0.1 的物种为根改为 locus 为根 |
| 2 | 稳定 Gene ID + 版本绑定 | ★★★ AGI 标准 | △ | `Hbr14g012345_RDB1.0` 命名规范，§4.3 |
| 3 | Locus 详情页（左 sticky + bands） | ★★★ 月 20 万 PV | — | 替换 v0.1 的 8-tab 物种详情，§7 |
| 4 | Bulk Query（ID 列表批量操作） | ★★★ 杀手锏 | — | P0 功能，§8.3 |
| 5 | 微服务 + 独立检索层 + 物化视图 | ★★★ 30% 提速 | — | FastAPI 多 service + Meilisearch + PG matview，§11 |
| 6 | WAF + 反 AI 爬虫 | ★★ Day-1 部署 | ✗ | 上线即开 Cloudflare/WAF，§13 |
| 7 | WCAG 2.1 AA 合规 | ★★ ADA 合规 | △ | 前端从 day 1 用 a11y-first 组件 |
| 8 | ORCID 绑定 + 用量配额 | ★★ 订阅基础 | △ | day 1 实现，即使不收费 |
| 9 | 季度发布 + 公众滞后 12 月 | ★★ 12 年验证 | ✗ | v1.0 起执行 |
| 10 | AI / MCP 整合 | ★ 规划中 | ✗ | day 1 提供 MCP server，§11.5 |
| 11 | Wickham 克隆完整 schema | △ | ★★★ 19,141 份 | 数据合作引入 + schema 原生承载，§4.5 |
| 12 | 野生种质表型 schema | △ | ★★★ 5,049 份 | 数据合作 + GWAS 浏览器，§4.5 §8.6 |
| 13 | Protocols 实验方案库 | ✗ | ★★★ 社区稀缺 | 原生模块，§4.6 §8.7 |
| 14 | 7 入口分类投稿 | △ 通用 | ★★★ 元数据精准 | 继承 + 扩展为 9 类，§9 |
| 15 | Gene network / 共表达 | △ | ★★ 单物种 | 跨物种共表达，§8.5 |
| 16 | Synteny viewer | ✓ 多物种 | ✓ 同物种 | **多物种产胶植物专有**，§8.4 |
| 17 | 多基因组组装并陈 | ✗ 单一 | ★★ 4 个 Hevea | 每物种支持多 assembly 切换，§4.2 |
| 18 | IRRDB / 社区挂靠 | △ Phoenix | ★★ IRRDB | 与 IRRDB 接触，§13 |
| 19 | BLAST + BLAT 双工具 | ✓ BLAST | ★ 双轨 | 保留 BLAST，BLAT 作为 v1.1 加项 |
| 20 | JBrowse 2 单一浏览器 | ★★★ 教训 | ✗（GBrowse+J1） | 只用 JBrowse 2，§8.1 |
| 21 | 自营产胶通路图 | ✗ 链 PMN | ✗ 链 KEGG | **核心差异化**，§8.8 |
| 22 | 单细胞 / 表观数据原生 | △ | ✗ | day 1 schema 支持，§4.4 |
| 23 | GWAS 浏览器 | △ | ✗ | 差异化工具，§8.6 |
| 24 | PhyloGenes 跨物种树 | ✓ | ✗ | 多物种实现，§8.4 |
| 25 | API + Python/R SDK | △ | ✗ | OpenAPI 3.1 + `pip install rubberdb`，§11 |
| 26 | 8 菜单按用户意图 | ★★★ | △ 按数据类型 | 按意图组织，§5 |
| 27 | 11 类实体精准搜索 | ★★ | △ 3 类 | 11 类实体搜索，§8.2 |
| 28 | 数据策展工作流 | ★★★ PubSearch | △ | PubMed 监控 + 人工 triage，§10 |
| 29 | 教学免费 + HBCU 计划 | ★ 普惠 | ✗ | v2.0 引入，§13 |
| 30 | 移动端响应式 | ★ | ✗ | day 1，§11 |

**阅读建议**：先扫这张表，找到打 ⭐ 或 ★★★ 的项目，然后跳到对应章节看落地细节。

---

## 3. 核心架构变化：从"物种为根"到"locus 为枢纽"

### 3.1 v0.1 的 schema 形状（物种为根的树）

```
species
   ├── genome_assembly
   │      ├── chromosome
   │      │     └── gene
   │      │           ├── transcript
   │      │           │     └── exon
   │      │           └── protein
   │      └── ...
   ├── dataset
   ├── biomaterial
   └── publication
```

**问题**：跨物种关系（同源、共线性、跨物种通路）都是后挂的"二级公民"，schema 结构默认假设"一个时间用户只看一个物种"——这与 RubberDB 的多物种差异化定位**根本冲突**。

### 3.2 v2.0 的 schema 形状（locus 为枢纽的星）

```
                      ┌─ phenotype
                      ├─ polymorphism / allele
                      ├─ germplasm (Wickham / wild)
                      ├─ clone / vector
                      ├─ curated_summary（人工撰写描述）
              ┌──── LOCUS ─── ortholog_group ──── LOCUS (跨物种)
              │       │
              │       ├─ GO / KO / Pfam 注释
              │       ├─ pathway_role（产胶通路关联）
              │       ├─ expression（多组学）
              │       ├─ publication（双向链接）
              │       ├─ protocol（实验方案）
              │       ├─ transcript / protein / sequence
              │       └─ external_link
              │
              └── species + genome_assembly + chromosome（locus 的"地址"，非父节点）
```

**关键差异**：
- 物种、染色体、组装不再是 locus 的父节点，而是 locus 的**地址属性**
- 跨物种关系（同源、共线性、通路位置）通过 `ortholog_group` 表与多个 locus 直接关联，跨物种查询从"多表 JOIN"降为"一次邻接表查找"
- 详情页（locus page）月 PV 占总流量 60-80%，schema 直接服务它

### 3.3 为什么这是非动不可的改动

| 问题 | v0.1 的代价 | v2.0 的解法 |
|---|---|---|
| "查 CPT 基因在 6 物种里的同源" | 需要遍历 6 个物种的 gene 表 + ortholog_member JOIN | 一个 `ortholog_group` 查询返回所有 locus |
| "查 IPP isomerase 在橡胶通路中的位置" | gene → pathway_gene → pathway_step → pathway 跳 3 层 | locus.pathway_role 直接给出 |
| "策展员要查 HbCPT5 的所有信息" | 跨 12 张表 JOIN | 查一次 `locus_overview_mv` 物化视图 |
| "deep-link 到基因表达 band" | tab state 丢失 | locus URL + `#expression` 锚点 |

---

## 4. 数据模型 v2.0（核心表）

> 完整 SQL 比 v0.1 多约 8 张表（核心新增：`locus`、`locus_summary`、`wickham_clone`、`wild_germplasm`、`protocol`、`locus_history`、`bulk_query_session`、`pathway_locus_role`）。下面给出与 v0.1 差异最大的 8 张。

### 4.1 `locus` 表（核心枢纽，新增）

```sql
locus (
  id                BIGSERIAL PK,
  primary_id        VARCHAR(60) UNIQUE NOT NULL,   -- 'Hbr14g012345'
  symbol            VARCHAR(60),                    -- 'HbCPT5'（如果有）
  name              TEXT,                           -- 'cis-prenyltransferase 5'
  species_id        INT FK -> species,
  assembly_id       INT FK -> genome_assembly,
  chromosome_id     INT FK -> chromosome,
  region            INT8RANGE,                      -- GiST 索引
  strand            CHAR(1),
  biotype           VARCHAR(30),                    -- 'protein_coding'/'lncRNA'/...
  is_canonical      BOOLEAN DEFAULT TRUE,           -- 当前组装下是否主版本
  curated           BOOLEAN DEFAULT FALSE,          -- 是否已人工策展
  curation_score    SMALLINT,                       -- 0-100 完成度
  rdb_version       VARCHAR(20),                    -- 引入版本 'RDB1.0'
  obsoleted_by      BIGINT FK -> locus,             -- 如果被合并/重命名
  metadata          JSONB,
  created_at        TIMESTAMP DEFAULT NOW(),
  updated_at        TIMESTAMP
);

CREATE INDEX locus_region_gist ON locus USING GIST (chromosome_id, region);
CREATE INDEX locus_symbol_trgm ON locus USING GIN (symbol gin_trgm_ops);
CREATE INDEX locus_species ON locus (species_id, curated, is_canonical);
```

**与 v0.1 `gene` 表的差异**：
- 引入 `curation_score`（0-100），让前端可以"按策展完成度"过滤——TAIR 的隐含指标显性化
- 引入 `obsoleted_by` 自引用，解决基因组重组装后 ID 合并/拆分的追溯（v0.1 没考虑）
- `rdb_version` 字段记录"这个 locus 是 RubberDB 哪个版本引入的"，对应 TAIR 的 `_TAIR12` 后缀机制

### 4.2 `locus_summary` 表（curation 核心，新增）

```sql
locus_summary (
  locus_id          BIGINT PK FK -> locus,
  short_summary     VARCHAR(280),                   -- 推特长度，详情页顶部
  full_summary      TEXT,                           -- 数百字人工描述，类似 TAIR
  curator_id        INT FK -> user_account,
  language          VARCHAR(5),                     -- 'zh-CN' / 'en'
  reviewed_by       INT FK -> user_account,
  reviewed_at       TIMESTAMP,
  citation_ids      INT[],                          -- 撰写时依据的文献
  ai_assisted       BOOLEAN DEFAULT FALSE,          -- 是否 LLM 辅助生成（透明性）
  updated_at        TIMESTAMP
);

-- 支持双语：一个 locus 可以有 zh-CN + en 两条记录
ALTER TABLE locus_summary DROP CONSTRAINT locus_summary_pkey;
ALTER TABLE locus_summary ADD PRIMARY KEY (locus_id, language);
```

**对应 TAIR**：TAIR 有 19,022 条 curated summary（占 40,569 个 locus 的 47%），月 PV 20 万——证明用户**确实读**人工撰写的描述。RubberDB 应当对 200 个核心橡胶基因家族（CPT/REF/SRPP/HMGR/MEP/MVA 等）100% curation。

### 4.3 稳定 Gene ID 命名规范（新增章节）

参考 TAIR 的 AGI Locus ID 标准。RubberDB 命名规则：

```
{物种缩写}{染色体号 2 位}g{6 位序号}[_{基因组版本}]

示例：
  Hbr14g012345          ← 标准引用形式
  Hbr14g012345_RDB1.0   ← 含版本，用于跨版本追溯
  HbCPT5                ← 别名（symbol），可读性优先
```

物种缩写（固定）：
- `Hbr` *Hevea brasiliensis*
- `Tks` *Taraxacum kok-saghyz*
- `Par` *Parthenium argentatum*
- `Eul` *Eucommia ulmoides*
- `Lsa` *Lactuca sativa*
- `Fic` *Ficus elastica*

**重要承诺**：一旦 locus 发布即**永不变更 ID**。如果基因被合并/拆分，旧 ID 通过 `obsoleted_by` 指向新 ID，URL `/locus/Hbr14g012345` 永远可访问（301 重定向到新 locus）。

### 4.4 单细胞 / scRNA-seq 支持（新增）

```sql
-- v0.1 缺失。HeveaDB 也没有。这是 RubberDB 差异化机会。
single_cell_dataset (
  id                  SERIAL PK,
  dataset_id          INT FK -> dataset,           -- 通用元数据复用
  technology          VARCHAR(40),                 -- '10x Chromium v3', 'Smart-seq3'
  cell_count          INT,
  median_genes        INT,
  tissue              VARCHAR(120),
  developmental_stage VARCHAR(120),
  h5ad_path           TEXT,                        -- AnnData 文件 MinIO 路径
  cellxgene_url       TEXT,                        -- 嵌入式浏览器 URL（CellxGene Census 风格）
  metadata            JSONB
);

single_cell_expression (
  -- 不存稀疏矩阵到 PG，而是元数据 + 路径
  -- 详细查询走 cellxgene 后端
  sc_dataset_id       INT FK,
  locus_id            BIGINT FK,
  cluster_label       VARCHAR(60),
  mean_expression     REAL,
  pct_expressing      REAL,
  PRIMARY KEY (sc_dataset_id, locus_id, cluster_label)
);
```

### 4.5 种质资源重构（吸收 HeveaDB 数据）

v0.1 的 `biomaterial` 表过于笼统。v2.0 拆分为 3 个专用表，对应 HeveaDB 的 3 类历史数据：

```sql
-- ① Wickham 克隆（HeveaDB 19,141 份的承载结构）
wickham_clone (
  id                SERIAL PK,
  clone_name        VARCHAR(60) UNIQUE,            -- 'BD5', 'PB260', 'RRIM600'
  registry          VARCHAR(40),                   -- 'IRRDB' / 'CATAS' / 'RRIM'
  origin_country    VARCHAR(80),
  origin_estate     VARCHAR(120),
  parent_male       INT FK -> wickham_clone,       -- 父本（如有）
  parent_female     INT FK -> wickham_clone,
  registration_year INT,
  generation        VARCHAR(20),                   -- 'Wickham' / 'F1' / 'F2'
  agronomic_traits  JSONB,                         -- {rubber_yield, dbh, latex_DRC, disease_resistance, ...}
  source            VARCHAR(40),                   -- 'HeveaDB-import' / 'native'
  source_id         VARCHAR(60),                   -- 原数据库 ID
  notes             TEXT
);

-- ② 野生种质（HeveaDB 5,049 份巴西考察队数据）
wild_germplasm (
  id                SERIAL PK,
  accession_id      VARCHAR(60) UNIQUE,            -- IRRDB 1981 编号
  species_id        INT FK,
  collection_date   DATE,
  collection_team   VARCHAR(120),                  -- 'IRRDB 1981 Brazil Expedition'
  origin_state      VARCHAR(80),                   -- 'Acre' / 'Rondônia' / 'Mato Grosso'
  origin_lat        DECIMAL(8,5),
  origin_lon        DECIMAL(8,5),
  origin_altitude   INT,
  phenotype         JSONB,                         -- 复杂表型数据
  source            VARCHAR(40),
  source_id         VARCHAR(60)
);

-- ③ 通用生物材料（其他物种 / 实验室突变体 / 细胞系）
biomaterial (
  id                SERIAL PK,
  category          VARCHAR(40),                   -- 'mutant'/'cell_line'/'population'/'F2_pop'
  name              VARCHAR(120),
  species_id        INT FK,
  parent_id         INT FK -> biomaterial,
  origin            TEXT,
  description       TEXT,
  phenotype         JSONB,
  stock_center      VARCHAR(120),
  external_id       VARCHAR(120)
);
```

### 4.6 Protocols 库（新增，HeveaDB 借鉴）

```sql
protocol (
  id                SERIAL PK,
  uuid              UUID UNIQUE,
  title             VARCHAR(300),
  category          VARCHAR(60),                   -- 'latex_extraction'/'transformation'/'qPCR'/...
  species_ids       INT[],                         -- 适用物种
  protocol_steps    JSONB,                         -- 结构化步骤
  materials         JSONB,
  estimated_time    INTERVAL,                      -- '2 hours'
  difficulty        VARCHAR(20),                   -- 'beginner'/'intermediate'/'advanced'
  author_id         INT FK -> user_account,
  doi               VARCHAR(200),                  -- 关联 protocols.io DOI
  publication_id    INT FK,
  reviewed_by       INT FK -> user_account,
  citation_count    INT DEFAULT 0,                 -- 被本站文献引用次数
  view_count        INT DEFAULT 0,
  license           VARCHAR(60) DEFAULT 'CC-BY 4.0',
  metadata          JSONB
);
```

**关键设计**：与 [protocols.io](https://protocols.io) 双向集成——本地存元数据 + 步骤摘要，详情可外链 protocols.io DOI。这避免重复造轮子但保留本地"按物种 / 按主题"过滤能力。

### 4.7 Locus 历史与版本（新增）

```sql
-- 跨基因组版本追溯，对应 TAIR 的 locus_history 概念
locus_history (
  id                BIGSERIAL PK,
  locus_id          BIGINT FK,
  action            VARCHAR(20),                   -- 'created'/'merged'/'split'/'renamed'/'obsoleted'
  from_ids          VARCHAR[],                     -- 旧 ID（如合并）
  to_ids            VARCHAR[],                     -- 新 ID（如拆分）
  reason            TEXT,                          -- 'gene model updated in RDB1.2'
  rdb_version       VARCHAR(20),
  curator_id        INT FK,
  ts                TIMESTAMP DEFAULT NOW()
);
```

### 4.8 Bulk Query 会话（新增，TAIR 借鉴）

```sql
bulk_query_session (
  id                UUID PK,
  user_id           INT FK,
  input_ids         TEXT[],                        -- 用户上传的 ID 列表
  matched_ids       BIGINT[],                      -- 匹配到的 locus.id
  unmatched         TEXT[],                        -- 未匹配（带建议）
  actions_run       JSONB,                         -- [{action: 'get_GO', completed: true}, ...]
  output_files      JSONB,                         -- 每个 action 的下载链接
  created_at        TIMESTAMP,
  expires_at        TIMESTAMP                      -- 30 天后过期清理
);
```

### 4.9 物化视图（性能关键）

```sql
-- locus 详情页的"扁平化只读视图"，TAIR 的性能秘诀
CREATE MATERIALIZED VIEW locus_overview_mv AS
SELECT
  l.id, l.primary_id, l.symbol, l.name,
  l.species_id, sp.binomial, sp.abbrev,
  l.assembly_id, ga.version_label,
  l.chromosome_id, c.name AS chr_name,
  l.region, l.strand, l.biotype, l.curated, l.curation_score,
  ls.short_summary, ls.full_summary,
  -- 转录本数、外显子数、蛋白长度等聚合
  (SELECT COUNT(*) FROM transcript WHERE locus_id = l.id) AS transcript_count,
  -- GO 注释聚合
  (SELECT jsonb_agg(...) FROM gene_annotation ga2 WHERE ga2.gene_id = l.id) AS go_annotations,
  -- 同源组
  og.id AS ortholog_group_id,
  -- ...
FROM locus l
LEFT JOIN species sp ON l.species_id = sp.id
LEFT JOIN genome_assembly ga ON l.assembly_id = ga.id
LEFT JOIN chromosome c ON l.chromosome_id = c.id
LEFT JOIN locus_summary ls ON l.id = ls.locus_id AND ls.language = 'en'
LEFT JOIN ortholog_member om ON om.locus_id = l.id
LEFT JOIN ortholog_group og ON og.id = om.group_id
WHERE l.obsoleted_by IS NULL;

CREATE UNIQUE INDEX ON locus_overview_mv (id);
CREATE INDEX ON locus_overview_mv (primary_id);
CREATE INDEX ON locus_overview_mv (species_id, curation_score DESC);

-- 每周 Celery 任务刷新
-- REFRESH MATERIALIZED VIEW CONCURRENTLY locus_overview_mv;
```

---

## 5. 信息架构：8 菜单按用户意图（TAIR 风格）

### v0.1 缺陷

v0.1 没有顶层菜单设计——它的 `frontend/app/` 目录里有 species / genes / pathways / datasets / tools / submit / downloads 7 个一级路由，但**没有意图层组织**。

### v2.0 菜单（按用户意图）

```
┌─[RubberDB Logo]──────────────────────────────────────────────[搜索框]─[Login]─┐
│                                                                                 │
│  Search▾   Browse▾   Tools▾   Pathways▾   Portals▾   Download   Submit▾  News  │
│                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

| 菜单 | 子项 | 用户意图 |
|---|---|---|
| **Search** | Locus · Polymorphism · Germplasm · Wickham Clone · Protocol · Publication · Marker · 高级搜索 · **Bulk Query** | "我有明确的查询目标" |
| **Browse** | Species 列表 · 基因家族 · 染色体地图 · 最新文献 · 数据集分类 · 基因组组装 | "我想随便看看" |
| **Tools** | BLAST · JBrowse 2 · PhyloGenes（跨物种树）· Synteny Viewer · GWAS Browser · Single-Cell Viewer · Co-expression Network · 表达可视化 · ID Converter | "我要分析" |
| **Pathways** | 橡胶生物合成（自营深度策展）· MVA · MEP · IPP/DMAPP · CPT 反应 · 其他通路链 KEGG | "我要看通路" |
| **Portals** | IRRDB · CATAS HeveaDB · NCBI · Ensembl Plants · CNGB · 各课题组站点 | "RubberDB 没有的我去哪找" |
| **Download** | Genome FASTA · GFF3 · Protein FASTA · 注释快照 · 季度发布 · Public Data Releases | "我要批量数据" |
| **Submit** | 9 类入口（见 §9） | "我要贡献" |
| **News** | Releases · Announcements · Workshops · Hiring | "社区在做什么" |

**与 HeveaDB 的对比**：HeveaDB 把 "Data" 和 "Tools" 并列，用户必须知道后端有什么"数据类型"才找得到入口；v2.0 改成按意图——这是 TAIR 25 年验证的更友好方式。

**搜索框（精简）**：限定 11 类实体，精确匹配优先排序：
```
Locus · Symbol · Polymorphism · Germplasm · Wickham Clone ·
Publication · Protocol · Marker · GO Term · Pathway · Author
```

---

## 6. 三层检索系统（TAIR 借鉴）

### 6.1 顶部通用搜索（一行）
- 11 类实体限定，精确匹配优先
- 例：搜 `CPT` → 先返回 *HbCPT* 家族成员，再返回名字含 cpt 的其他基因
- Meilisearch 后端，毫秒响应

### 6.2 高级搜索（每实体独立页面）
- Locus Search: 物种 × 染色体位置 × biotype × GO term × Pfam 域 × curation 状态
- Polymorphism Search: 变异类型 × 频率 × 关联表型
- Germplasm Search: 地理 × 产量 × 抗病性 × Wickham/Wild
- Protocol Search: 适用物种 × 难度 × 主题
- Publication Search: 年份 × 期刊 × 关联物种 × 主题标签

### 6.3 Bulk Query（杀手锏）

完整工作流：

```
Step 1: 上传 ID 列表
   ┌────────────────────────────────────┐
   │ 粘贴或上传（CSV/TXT，最多 5000 行）  │
   │ ┌─────────────────────────────────┐│
   │ │ HbCPT5                          ││
   │ │ Hbr14g012345                    ││
   │ │ TksXXg045678                    ││
   │ │ ...                             ││
   │ └─────────────────────────────────┘│
   │ [Validate IDs] [Use example]       │
   └────────────────────────────────────┘
                  │
                  ▼
Step 2: 验证结果
   ┌────────────────────────────────────┐
   │ ✓ 4,823 / 5,000 IDs matched        │
   │ ⚠ 177 unmatched (含建议):          │
   │   • "HbCPT05" → did you mean       │
   │     "HbCPT5"?                      │
   │   • "Hbr14g99999" → not found      │
   └────────────────────────────────────┘
                  │
                  ▼
Step 3: 选择批量操作
   ┌────────────────────────────────────┐
   │ □ Get Sequences (Genomic/CDS/Pep)  │
   │ □ Get GO Annotations               │
   │ □ Get KEGG / Pathway membership    │
   │ □ Get Orthologs (in all species)   │
   │ □ Get Expression matrix            │
   │ □ Get Publications                 │
   │ □ Get Locus History                │
   │ □ Generate FASTA for BLAST         │
   │ [Run]                              │
   └────────────────────────────────────┘
                  │
                  ▼
Step 4: 下载结果（TSV / FASTA / JSON）
```

**为什么 P0**：这是研究者写论文的真实工作流——"我有一组差异表达基因，把所有相关信息打包"。TAIR 月引用第二高的页面就是 Bulk Query。

---

## 7. Locus 详情页（黄金页面）

**月浏览量预估**：上线 1 年后达到 RubberDB 总流量的 60-80%。是整个 schema 和性能优化的"靶点"。

### 7.1 布局

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│  [Header: RubberDB · 8 menus · search · login]                                  │
├──────────────────┬──────────────────────────────────────────────────────────────┤
│                  │  Hbr14g012345 / HbCPT5                                       │
│ ▼ Summary        │  cis-prenyltransferase 5                                      │
│   Transcripts    │  Hevea brasiliensis · CATAS_v3 (default) · Chr14:1.2-1.4 Mb  │
│   Sequences      │  ★★★★☆ curation score 80/100   [Reference: Hbr14g012345_RDB1.0]│
│   Protein Data   │  ───────────────────────────────────────────────────         │
│   Maps           │                                                              │
│   Expression     │  ▌ Summary                                          [edit]   │
│   GO / KO        │  策展员撰写的 300 字描述。引用 12 篇文献。AI 辅助标记：✓     │
│   Pathway Role   │  Aliases: HbCPT5, Hbr14g012345, At-CPT homolog               │
│ ★ Homology       │  Type: protein_coding | Length: 2,143 bp | 5 exons           │
│   Polymorphisms  │  Subcellular: rubber particle membrane (predicted + IPA)     │
│   Germplasm      │                                                              │
│   Publications   │  ▌ Transcripts                            [sort by length▼] │
│   Protocols      │  ┌──────────────┬──────┬─────┬─────────────────┐            │
│   External       │  │ ID           │ Len  │ CDS │ Canonical       │            │
│                  │  ├──────────────┼──────┼─────┼─────────────────┤            │
│  (sticky left    │  │ Hbr14g012345.│ 2143 │ 873 │ ✓               │            │
│   nav with       │  │ Hbr14g012345.│ 1856 │ 654 │                 │            │
│   anchors)       │  └──────────────┴──────┴─────┴─────────────────┘            │
│                  │                                                              │
│  [Actions]       │  ▌ Sequences                  [Genomic | CDS | Protein | -1.5kb]│
│  [BLAST this]    │  >Hbr14g012345.1 CDS                                         │
│  [Add to Cart]   │  ATGGAGTGCAA...  [Copy] [Download FASTA] [BLAST this]        │
│  [Compare with]  │                                                              │
│  [Cite this]     │  ▌ Maps and Mapping Data                                     │
│                  │  [JBrowse 2 嵌入 viewport, 5kb 上下文]                       │
│                  │                                                              │
│                  │  ▌ Protein Data                                              │
│                  │  InterPro: IPR001441 (prenyltransferase)                    │
│                  │  TMHMM: 2 TM helices                                         │
│                  │  Subcellular: rubber particle membrane                       │
│                  │                                                              │
│                  │  ▌ Expression                                                │
│                  │  [eFP-style 组织热图]   [scRNA-seq UMAP]                     │
│                  │  Top tissues: latex (TPM 145), bark (TPM 89)                 │
│                  │                                                              │
│                  │  ▌ GO / KO                                                   │
│                  │  按证据强度排序，IDA > ISS > IEA                             │
│                  │                                                              │
│                  │  ▌ Pathway Role  ★ RubberDB 独有                             │
│                  │  Rubber Biosynthesis → Polymerization (step 4)               │
│                  │  ┌─────────────────────────────────────────────┐            │
│                  │  │ IPP/DMAPP → FPP → ... → HbCPT5 → 顺式聚异戊二烯 │            │
│                  │  └─────────────────────────────────────────────┘            │
│                  │  [Open Pathway Browser →]                                    │
│                  │                                                              │
│                  │  ▌ Homology  ★ 跨物种核心                                    │
│                  │  Ortholog group: OG_0000123                                  │
│                  │  ┌──────────┬────────────┬──────────┐                       │
│                  │  │ Species  │ Locus      │ Identity │                       │
│                  │  ├──────────┼────────────┼──────────┤                       │
│                  │  │ TKS      │ TksXX...   │ 78%      │                       │
│                  │  │ Guayule  │ ParXX...   │ 65%      │                       │
│                  │  │ Eucommia │ EulXX...   │ 42%      │                       │
│                  │  └──────────┴────────────┴──────────┘                       │
│                  │  [Open PhyloGenes tree →]  [Sequence alignment →]            │
│                  │                                                              │
│                  │  ▌ Polymorphisms                                             │
│                  │  187 variants in 1000 Wickham clones                         │
│                  │  [GWAS panel: rubber yield, p=2e-9]                         │
│                  │                                                              │
│                  │  ▌ Germplasm and Clones                                      │
│                  │  Wickham clones carrying alternative alleles: PB260, RRIM600 │
│                  │                                                              │
│                  │  ▌ Publications  (23 papers, time-sorted)                    │
│                  │  ▌ Protocols     (3 related: latex extraction, qPCR ...)     │
│                  │  ▌ External Links  UniProt · NCBI · KEGG · Ensembl Plants    │
└──────────────────┴──────────────────────────────────────────────────────────────┘
```

### 7.2 关键设计点

| 点 | 解释 |
|---|---|
| 左侧 sticky nav | 替代 v0.1 的 8-tab。优势：deep-link 友好（`/locus/Hbr14g012345#expression`）、可单独打印 band、移动端可折叠 |
| 数据 band 概念 | 每段独立可折叠，TAIR 验证 |
| 操作钩子 | 每个 FASTA 旁 `BLAST this`，文献旁 `Export BibTeX`，序列旁 `Copy/Download` |
| RubberDB 独有 band | **Pathway Role** 和 **Homology** 这两个 band 不存在于 TAIR 或 HeveaDB，是差异化展示位 |
| 物化视图驱动 | 后端单次读取 `locus_overview_mv`，不做 12 张表 JOIN |
| Curation score 显式 | 5 星 + 数值，研究者一眼知道这页可信度 |
| AI 辅助透明 | summary 若 LLM 参与，标 `AI assisted ✓`，符合科研伦理 |

### 7.3 与 v0.1 species 详情页（8 tab）的关系

v0.1 的 species 详情页（8 tab：概览·基因组·基因·转录组·变异·种质·文献·下载）**仍然保留**，但角色降为"物种门户页"，不再承担基因级展示。基因展示全部走 locus 详情页。

---

## 8. 工具集成

### 8.1 JBrowse 2（唯一基因组浏览器）

- v0.1 已选定，v2.0 强调"**只用 JBrowse 2，不留 GBrowse / JBrowse 1**"
- 借鉴 HeveaDB 的"多基因组并陈"特性：JBrowse 2 配置同物种多 assembly track，用户可切换
- 嵌入式 viewport：locus 详情页 Maps band 里直接显示该 locus 上下文 ±5kb

### 8.2 BLAST（SequenceServer）

- 与 v0.1 一致
- v1.1 考虑加 BLAT（HeveaDB 传统，部分用户期望）

### 8.3 Bulk Query

- 详见 §6.3
- v0.1 完全缺失，v2.0 升级为 P0

### 8.4 Synteny Viewer + PhyloGenes

| 工具 | 内容 | 来源 |
|---|---|---|
| **Synteny Viewer** | 多物种共线性（Hevea ↔ TKS ↔ Eucommia ↔ Guayule），MCScanX 预计算 | HeveaDB 单物种版 → 升级为跨物种 |
| **PhyloGenes** | 跨物种基因家族树 + GO 注释叠加，OrthoFinder 输出 | TAIR 借鉴，多物种化 |

### 8.5 共表达网络（跨物种）

- HeveaDB 单物种共表达 → v2.0 跨物种共表达
- 实现：每物种独立 WGCNA → 通过 ortholog_group 连边
- 用例：CPT 家族在 Hevea / TKS / Guayule 中的共表达邻居是否保守？

### 8.6 GWAS 浏览器（新，差异化）

- 数据源：HeveaDB 的 19,141 Wickham 克隆 + 5,049 野生种质表型（合作获取）+ 新增测序
- 功能：变异-表型关联可视化（曼哈顿图 + locus 详情联动）
- 关键表型：rubber yield, DRC, Mooney viscosity, disease resistance

### 8.7 Protocols 库

- HeveaDB 借鉴 + 与 protocols.io 集成
- 类似 GitHub README 体验：步骤、材料、试剂、注意事项、视频链接

### 8.8 Pathway Browser（自营，差异化核心）

**最重要的差异化工具**。TAIR 链 PMN，HeveaDB 链 KEGG，RubberDB **自营**橡胶生物合成通路图。

```
┌─────────────────────────────────────────────────────────────┐
│  Rubber Biosynthesis Pathway                                │
│  ───────────────────────────────────────────────────        │
│                                                             │
│    Acetyl-CoA                                               │
│        │                                                    │
│        ▼  HMGR ★                                            │
│    Mevalonate    [MVA pathway]                              │
│        │                                                    │
│        ▼                                                    │
│    IPP / DMAPP    [核心代谢中间体]                          │
│        │                                                    │
│        ▼  IDI                                               │
│    GPP → FPP → GGPP                                         │
│        │                                                    │
│        ▼  CPT ★★★（RubberDB 重点策展）                       │
│    cis-Polyisoprene (Natural Rubber)                        │
│        │                                                    │
│        ▼  REF / SRPP ★★（橡胶粒子膜蛋白）                    │
│    Rubber Particle Assembly                                 │
│                                                             │
│  Click any enzyme → all 6 species' homologs, expression,    │
│  papers, mutants, alleles, structural prediction            │
└─────────────────────────────────────────────────────────────┘
```

每个酶节点（HMGR / IDI / CPT / REF / SRPP / HMGS / MVK / MVD / FPS / GGPS 等约 20 个）的详情面板包含：
- 6 物种的同源基因列表（点击跳 locus 页）
- 跨物种表达对比（latex / bark / leaf）
- 关键文献（手工策展）
- 已知突变体 / 表型
- 蛋白结构预测（AlphaFold）

---

## 9. 投稿系统：7+2 入口分类（HeveaDB 借鉴 + 扩展）

继承 HeveaDB 的 7 类，新增 2 类，共 9 类：

| 类型 | 元数据模板 | 来源 |
|---|---|---|
| ① Dataset (通用组学) | SRA-style metadata + 外链或文件 | HeveaDB |
| ② Gene family | 家族成员 + 命名规范 + 文献 | HeveaDB |
| ③ Marker / Polymorphism | SSR / SNP / InDel | HeveaDB |
| ④ Metabolic pathway | 通路图节点边 + 文献 | HeveaDB |
| ⑤ Germplasm | Wickham clone 或 wild germplasm | HeveaDB |
| ⑥ Protocol | 步骤 / 材料 / 文献 / DOI | HeveaDB |
| ⑦ Expression data | 矩阵 + 样本元数据 | HeveaDB |
| **⑧ Single-cell dataset**（新） | h5ad 文件 + 注释 + UMAP | RubberDB 创新 |
| **⑨ Variant + GWAS dataset**（新） | VCF + 表型表 + 群体 | RubberDB 创新 |

**统一工作流（继承 v0.1）**：
```
登录 → 选择类型 → 填写专属元数据 → 直传 MinIO（预签名 URL）
  → 自动校验（MD5、格式）→ 策展员审核 → 接受 / 退回 → 发布
```

---

## 10. 数据策展工作流（TAIR 借鉴）

### 10.1 三条数据来源管道

```
管道 A: PubMed 监控
   关键词触发（rubber biosynthesis, Hevea genome, ...）
   → Paper Grab → 策展员 triage → Entity Recognition (LLM 辅助)
   → 写入 publication + 链 locus

管道 B: 外部数据库同步
   NCBI Assembly / SRA / ENA / CNGB
   → 每月扫描产胶植物相关条目
   → 自动 upsert dataset 表
   → 标记 is_mirrored=false（仅链接）

管道 C: 用户投稿（详见 §9）
```

### 10.2 策展工作量预算（参考 TAIR）

TAIR 的现状：40,569 locus 中 19,022 有 curated summary（47% 覆盖率）。运营成本：~10-15 人团队，2/3 是策展员而非工程师。

**RubberDB 建议起步配置**：
- 1 个产品经理 / 项目负责人
- 1 个全职策展员（懂橡胶生物学，PhD 或资深研究生）
- 0.5 个学生策展员（按基因家族分配任务）
- 2 个工程师（后端 + 前端）
- 0.5 个 DevOps

**curation 优先级**（按对站点价值排序）：
1. P0：橡胶生物合成核心 200 基因（CPT/REF/SRPP/HMGR 等家族）100% curation
2. P1：跨物种同源组 top 1000，至少有 short_summary
3. P2：用户报告/搜索高频 locus 滚动 curation
4. P3：剩余按 OrthoFinder 输出批量生成机器 summary（标 AI assisted）

### 10.3 季度发布制度

参考 TAIR 43 个季度发布的成功经验：
- 每季度一次正式发布（`RDB1.0` / `RDB1.1` / ...）
- 每次发布：新数据 + curation 更新 + 工具改进 + release notes
- 订阅者：发布即可访问
- 公众：滞后 12 个月解锁（CC-BY 4.0，镜像 Zenodo 永久存档）

---

## 11. 技术栈与基础设施 v2.0

### 11.1 保留 v0.1 选型（不变）

FastAPI / PostgreSQL 16 / Next.js 14 / Tailwind / JBrowse 2 / MinIO / Redis / Celery / Nextflow / Meilisearch

### 11.2 新增组件

| 组件 | 作用 | 优先级 |
|---|---|---|
| **PostgreSQL 物化视图** | locus 详情页性能（参考 TAIR Denormalized Read Views） | ⭐ Day 1 |
| **Cloudflare / AWS WAF** | 反 AI 爬虫，TAIR 痛苦教训 | ⭐ Day 1 |
| **ORCID OAuth** | 用户身份 + 未来订阅基础 | Day 1 |
| **MCP Server** | 暴露 RubberDB API 给 AI agent（Claude / GPT 等） | Sprint 3 |
| **anndata + cellxgene** | 单细胞数据浏览 | Sprint 5+ |
| **Sentry / OpenTelemetry** | 错误追踪 + 性能监控 | Sprint 2 |
| **Alembic migration + seed** | 数据库版本化 | Day 1 |

### 11.3 微服务边界（参考 TAIR 新架构）

```
┌─────────────────── Next.js 14 SPA ─────────────────────┐
└────────────────────────┬───────────────────────────────┘
                         ▼ JSON over HTTPS
┌────────────────── API Gateway (Traefik) ───────────────┐
└──┬──────┬──────┬──────┬──────┬──────┬──────────────────┘
   │      │      │      │      │      │
   ▼      ▼      ▼      ▼      ▼      ▼
┌────┐ ┌────┐ ┌────┐ ┌─────┐ ┌─────┐ ┌──────┐
│Locus│ │BLAST│ │User│ │Bulk │ │Submit│ │ MCP │
│ MS │ │ MS │ │ MS │ │Query│ │  MS │ │ Srv │
└──┬─┘ └──┬─┘ └──┬─┘ └──┬──┘ └──┬──┘ └──┬───┘
   └──────┴──────┴─────┴───────┴───────┘
                  │
       ┌──────────┴──────────┐
       ▼                     ▼
  ┌─────────┐         ┌──────────────┐
  │Meilisearch        │ PostgreSQL 16 │
  │(检索)              │ + matviews    │
  └─────────┘         └──────────────┘
                              │
                              ▼
                       ┌──────────┐
                       │  Celery  │
                       │ (matview │
                       │ refresh, │
                       │ ingest)  │
                       └──────────┘
```

### 11.4 反爬虫与可访问性

| 措施 | 实现 | 时机 |
|---|---|---|
| WAF Bot Control | Cloudflare 免费版起步 → 商业版 | Day 1 |
| robots.txt 严格化 | 禁止 GPTBot / Claude-Web 等 | Day 1 |
| 速率限制 | 每 IP / 每 API key | Day 1 |
| Captcha（搜索 + 下载触发） | Cloudflare Turnstile | Sprint 2 |
| WCAG 2.1 AA | shadcn/ui 默认 a11y + 手动审计 | Day 1 |
| 移动响应式 | Tailwind 默认 + 测试 | Day 1 |

### 11.5 MCP Server（新，AI agent 整合）

RubberDB 在 day 1 就提供 MCP server，允许 Claude / GPT / Gemini 这种 AI agent **合法调用** API 而不是爬网页：

```
# rubberdb-mcp 暴露的工具
- search_locus(query, species?, limit?)
- get_locus_detail(locus_id)
- get_ortholog_group(locus_id)
- bulk_query(id_list, actions)
- run_blast(sequence, program, db)
- search_publications(query, species?)
- ...
```

好处：
1. 用户在 Claude 里问"找橡胶通路中所有 6 物种的 CPT 同源基因表达"——AI 直接调 MCP 拿数据，不需要复制粘贴
2. 避免爬虫滥用——AI 拿到的是干净的 API 响应而不是 HTML
3. 引用追踪：MCP 每次调用都带 referer，可以统计学术 AI 用量

---

## 12. 数据来源策略（含 HeveaDB 合作）

### 12.1 优先级金字塔

```
                 ┌────────────────┐
                 │  自营深度策展   │ ← 橡胶通路 200 基因家族
                 └────────────────┘
              ┌────────────────────┐
              │   合作伙伴数据导入  │ ← HeveaDB Wickham + Wild
              └────────────────────┘
          ┌──────────────────────────┐
          │  公开数据库同步（链接型） │ ← NCBI / EBI / CNGB
          └──────────────────────────┘
       ┌───────────────────────────────┐
       │      用户投稿（9 类入口）     │ ← §9
       └───────────────────────────────┘
```

### 12.2 与 HeveaDB 合作的具体路径

参考 `HeveaDB_Analysis.md` §13：

1. **联系 hcheng@catas.cn（陈翰博士）**：提出数据合作意向
2. **请求 IRRDB 许可**：5,049 野生 + 19,141 Wickham 数据集
3. **签 MoU**：明确 RubberDB 引用 HeveaDB 数据时的署名规范
4. **每条数据保留出处**：所有导入的 wickham_clone / wild_germplasm 表条目带 `source = 'HeveaDB / IRRDB'`
5. **联合发表**：v1.0 数据库论文中合作署名
6. **避免竞争定位**：HeveaDB 服务于 Hevea 育种社区，RubberDB 服务于多物种生物学社区——不冲突

### 12.3 与其他数据源

| 数据源 | 合作模式 | 优先级 |
|---|---|---|
| NCBI Assembly / SRA / GenBank | 公开 API，自动同步 | P0 |
| Ensembl Plants | 公开 API（如收录产胶植物） | P0 |
| CNGB / GSA | 公开 API（中国主导） | P0 |
| BMK Cloud（HeveaDB 镜像方） | 间接，通过 HeveaDB | P1 |
| 各课题组（TKS / Guayule / Eucommia） | 主动联系 PI | P1 |
| protocols.io | 公开 API + DOI 互链 | P1 |

---

## 13. MVP 路线图调整（180 天版）

v0.1 的 90 天路线图过于乐观（要求 90 天完成 5 个 Sprint）。结合 TAIR/HeveaDB 的教训，调整为 **180 天 / 6 Sprint**：

### Sprint 1: 基础设施（Day 1-21）
- monorepo + docker-compose
- FastAPI + Next.js 骨架
- PostgreSQL + Alembic 第一次迁移（含 §4 新增表）
- **ORCID OAuth + WAF + 移动响应式 基础组件**（v0.1 没规划，v2.0 必须 day 1）

### Sprint 2: 数据模型完整化 + Hevea 导入（Day 22-50）
- 完整 schema 实现（约 33 张表，比 v0.1 多 8 张）
- 物化视图 `locus_overview_mv`
- Hevea brasiliensis 一个 assembly 导入（v0.1 一致）
- **导入 HeveaDB 的 Wickham + Wild 数据**（合作前提下）
- 命名规范文档发布（`docs/id-naming-convention.md`）

### Sprint 3: Locus 详情页 + 通用搜索（Day 51-85）
- **Locus 详情页（黄金页面）完整实现**——这是 v2.0 最重要的工作
- Meilisearch 11 类实体索引
- 11 个 data band 全部完成
- WCAG 2.1 AA 审计第一轮

### Sprint 4: Bulk Query + Tools（Day 86-115）
- **Bulk Query 完整流程**（v0.1 完全没有）
- BLAST 集成（SequenceServer）
- JBrowse 2 配置 Hevea genome

### Sprint 5: 跨物种 + Pathway（Day 116-145）
- 第二个物种：TKS 完整导入
- OrthoFinder 跑通，跨物种 ortholog 表填充
- **Pathway Browser 自营版 v1**（产胶生物合成通路）
- Synteny Viewer 跨物种
- PhyloGenes 跨物种树

### Sprint 6: 投稿 + 发布 + MCP（Day 146-180）
- 9 类投稿入口（v0.1 是 1 类通用，v2.0 是 9 类专属）
- Protocols 库基础
- **MCP Server 上线**（Day 1 计划的延迟实现）
- v1.0 release notes + 公开测试

---

## 14. 风险与运营（增量）

### 14.1 v0.1 已识别风险（保留）

基因 ID 命名混乱 / 数据 curation 跟不上 / 单点故障 / 用户上传滥用 / 与 HeveaDB 关系 / 维护人离职。

### 14.2 v2.0 新增风险

| 风险 | 应对 |
|---|---|
| **AI 爬虫打挂服务器** | day 1 WAF + Captcha + robots.txt 严格化 + MCP server 提供"合法路径" |
| **WCAG 合规审计失败** | 前端从第一天用 a11y-first 组件库（shadcn/ui），季度审计 |
| **多物种数据质量参差** | 引入 `curation_score` 字段，前端可过滤，让用户知道哪些 locus 可信 |
| **物化视图刷新延迟** | Celery + CONCURRENTLY 选项，每周末凌晨刷新 |
| **跨基因组版本 ID 断裂** | `locus_history` 表 + 301 重定向 + URL 永不变 |
| **订阅基础设施 day 1 没建** | ORCID + 用量计数 day 1 实现，即使 v1.0 不收费 |
| **HeveaDB 合作谈不下来** | Plan B：仅引用其公开发表数据 + 文献致谢 + 不导入种质表 |

---

## 15. 下一步行动建议

### 15.1 立刻可做的 3 件事

1. **联系陈翰博士 (hcheng@catas.cn)**，开启 HeveaDB 数据合作对话
2. **发布 `docs/id-naming-convention.md`**——这是策展员入场的前提
3. **基于 §7 重新设计 `rubberdb.html` 原型**，把 species 详情 8-tab 改为 locus 详情 sticky-nav + bands

### 15.2 30/60/90 天里程碑

| 节点 | 交付物 |
|---|---|
| **Day 30** | HeveaDB 合作意向书 / Schema v2 完整 SQL / ID 命名规范公开 / Sprint 1 完成 |
| **Day 60** | Hevea + Wickham + Wild 数据全部入库 / locus 详情页可访问 5 个手工 curation 的样例基因（HbCPT5 / HbREF1 / HbSRPP1 / HbHMGR1 / HbFPS1）|
| **Day 90** | Bulk Query 上线 / Meilisearch 全文检索 / WAF 部署 / 内部 alpha 测试 |

### 15.3 90 天后的关键决策点

回头评估：
- Locus 详情页月 PV 是否走向 TAIR 那样占比 60%+？
- curation_score 平均分多少？200 核心基因的 100% curation 是否达成？
- Bulk Query 周活用户数？
- HeveaDB 合作进展？

根据这些数据决定 v2.0 后半段的资源倾斜方向。

---

## 16. 一句话总结

> RubberDB v0.1 是"FastAPI + PostgreSQL + Next.js 的现代基因组数据库骨架"；RubberDB v2.0 是"**以 locus 为枢纽、TAIR 27 年验证的最佳实践 + HeveaDB 橡胶领域历史宝藏 + RubberDB 多物种 / 通路 / 单细胞 / AI 时代差异化**的整合体"。

骨架未变，灵魂重生。

---

*文档版本 v2.0 草案 · 与 `RubberDB_Architecture.md` (v0.1) / `TAIR_Analysis.md` / `HeveaDB_Analysis.md` 配套阅读。*
*本文档不替代 v0.1，而是在其基础上的结构性升级，应一并维护。*
