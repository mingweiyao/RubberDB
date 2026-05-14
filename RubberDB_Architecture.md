# 产胶植物综合数据库 · 技术架构文档 v0.1

> 项目代号：**RubberDB**（建议正式名候选：NatRubberDB / LatexBase / RubberHub）
> 文档面向：开发团队、合作课题组、未来贡献者
> 范围：MVP 到 v1.0 的整体技术蓝图，含数据模型、模块划分、扩展点

---

## 1. 设计哲学

三句话原则，一切技术决策都回到这里：

1. **整合优先于自建**。已发表的数据本身就在 NCBI / EBI / 各课题组站点，我们做的是"链接 + 元数据 curation + 跨库统一检索"，不重复托管 PB 级原始数据。
2. **Schema 比 UI 更重要**。一个干净、可扩展的数据模型能用十年；前端可以三年重写一次。
3. **每个模块都可以独立替换**。后端、前端、基因组浏览器、BLAST、文件存储、检索引擎全部解耦，通过明确 API 通信。任何一块过时了换掉不影响其他。

---

## 2. 系统总览

```
┌────────────────────────────────────────────────────────────────────┐
│                         浏览器 (用户)                                │
└────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌────────────────────────────────────────────────────────────────────┐
│         Next.js 14 前端  (SSR + ISR, TypeScript, Tailwind)          │
│   页面: 首页 / 物种 / 基因 / 通路 / 数据集 / 工具 / 提交 / 下载        │
└────────────────────────────────────────────────────────────────────┘
                                │  HTTPS / JSON
                                ▼
┌────────────────────────────────────────────────────────────────────┐
│                    Nginx / Traefik (反向代理 + TLS)                  │
└─────┬───────────────┬──────────────┬──────────────┬────────────────┘
      │               │              │              │
      ▼               ▼              ▼              ▼
┌──────────┐  ┌──────────────┐  ┌──────────┐  ┌──────────────┐
│ FastAPI  │  │  JBrowse 2   │  │SequenceS.│  │ Meilisearch  │
│ (主 API) │  │  (静态资源)   │  │ (BLAST)  │  │  (全文检索)   │
└────┬─────┘  └──────────────┘  └────┬─────┘  └──────────────┘
     │                                │
     ▼                                ▼
┌─────────────────────┐       ┌──────────────────┐
│  PostgreSQL 16      │       │  Redis (缓存+队列) │
│  (主数据库)          │       └────────┬─────────┘
└─────────────────────┘                │
                                       ▼
                              ┌──────────────────┐
                              │   Celery Workers  │
                              │  (上传处理、流水线)│
                              └────────┬─────────┘
                                       │
                                       ▼
                              ┌──────────────────┐
                              │  Nextflow / 容器   │
                              │  (注释、BLAST 索引)│
                              └──────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│            MinIO (S3 协议)  ── 大文件、用户上传、基因组 FASTA          │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3. 技术栈选型与理由

### 3.1 后端：Python + FastAPI

**选 FastAPI 不选 Django** 的理由：

- 生信生态原生 Python（Biopython、pysam、pyranges、scanpy），后期做注释流水线、序列处理无缝衔接
- FastAPI 自动生成 OpenAPI 文档，未来对外开放 API 时是巨大优势
- 异步 I/O 适合大量基因组数据的流式响应
- Pydantic 做数据校验，让 schema 既是文档又是验证规则

如果团队更熟 Django，也可以选 Django + DRF；但如果一开始就想做"现代科研数据库"，FastAPI 是更好的起点。

### 3.2 数据库：PostgreSQL 16

无悬念。理由：

- 基因坐标用 `int8range` 类型 + GiST 索引，区间查询极快
- `JSONB` 字段灵活扩展不需要的迁移就能加属性（注释信息、表型描述都适合）
- 全文检索 `tsvector` 兜底（主搜索仍用 Meilisearch）
- `pg_trgm` 模糊匹配基因名
- 成熟、文档完善、运维好招人

不选 MongoDB：基因组数据本质是关系型的（基因-转录本-蛋白-注释多对多），文档数据库会让 join 变成噩梦。

### 3.3 全文检索：Meilisearch

不选 Elasticsearch 的理由：

- Meilisearch 部署一个二进制就能跑，Elasticsearch 要配置 JVM 参数、堆内存、集群
- 拼写容错和中文分词（用 lindera）开箱即用
- API 简洁，前端可直接调（带 search-only key）
- 单机性能完全够用，500 万条记录以内毫秒级返回

如果未来数据量突破，再迁移到 Elasticsearch / Typesense 也不痛苦。

### 3.4 前端：Next.js 14 + TypeScript + Tailwind

- App Router + Server Components 让 SEO 友好（科研数据库被 Google 收录非常重要）
- ISR（增量静态再生）让基因详情页几乎是静态的，性能极好
- TypeScript 在多人协作时几乎是必需品
- Tailwind 比 CSS-in-JS 在静态生成时性能更好
- shadcn/ui 提供高质量组件起手式，但保持可定制

### 3.5 基因组浏览器：JBrowse 2

不选 GBrowse / IGV.js：

- JBrowse 2 是 GMOD 当前推荐方案，社区活跃
- 配置即数据，纯前端 + 静态资源，不需要后端服务
- 支持 BAM/CRAM/VCF/GFF/BigWig 全套
- 嵌入到 Next.js 里只是一个 React 组件

### 3.6 BLAST 服务：SequenceServer

不要重复造轮子。SequenceServer 是 Ruby 写的，但只是一个独立服务，通过反向代理嵌入即可。索引由 Nextflow 流水线在数据更新时自动重建。

### 3.7 大文件与对象存储：MinIO

- S3 协议兼容，未来要迁移到 AWS S3 / 阿里云 OSS / 七牛零成本
- 用户上传的 FASTQ、BAM 直接走 MinIO，数据库只存元数据和 URL
- 公开数据集做"链接转发"，不实际下载存储别人的数据（除非课题组明确要求镜像）

### 3.8 异步任务：Celery + Redis

用户上传一个 1GB 的 FASTA 不能让 Web 请求卡 30 秒。架构：

- 用户上传 → MinIO（前端直传，预签名 URL）→ 创建任务记录 → Celery 异步处理 → 更新状态 → 通知用户
- 每天定时任务跑 PubMed 监控、外部数据库链接检查

### 3.9 流水线：Nextflow

注释、BLAST 索引构建、变异 calling 等批量任务用 Nextflow，原因：

- nf-core 社区有大量经过验证的生信流水线（rnaseq、sarek、eager、chipseq 等）可以直接调用
- 容器化（Docker/Singularity）可重复
- DSL2 模块化好写好维护

---

## 4. 数据模型 (PostgreSQL Schema 概要)

> 这是核心。Schema 写好了，后面每加一个功能都很顺；写坏了到处迁移。

### 4.1 核心实体表（约 25 张主表）

```sql
-- ================= 物种与组装 =================
species (
  id              SERIAL PK,
  abbrev          VARCHAR(8) UNIQUE,         -- 'Hbr', 'Tks', 'Par', 'Eul', 'Lsa'
  binomial        VARCHAR(120),              -- 'Hevea brasiliensis'
  common_name     VARCHAR(200),
  common_name_zh  VARCHAR(120),
  family          VARCHAR(120),
  ncbi_taxon_id   INT,
  description     TEXT,
  metadata        JSONB
);

genome_assembly (
  id              SERIAL PK,
  species_id      INT FK -> species,
  version_label   VARCHAR(40),               -- 'CATAS_v1', 'TK1151_v2'
  release_date    DATE,
  level           VARCHAR(20),               -- 'chromosome'/'scaffold'/'contig'
  total_length    BIGINT,
  scaffold_n50    BIGINT,
  source_url      TEXT,
  citation_id     INT FK -> publication,
  is_default      BOOLEAN,                   -- 当前展示用的版本
  metadata        JSONB
);

chromosome (
  id              SERIAL PK,
  assembly_id     INT FK -> genome_assembly,
  name            VARCHAR(40),               -- 'Chr14', 'scaffold_017'
  length          BIGINT,
  topology        VARCHAR(20),               -- linear/circular
  UNIQUE (assembly_id, name)
);

-- ================= 基因结构 =================
gene (
  id              SERIAL PK,
  assembly_id     INT FK,
  chromosome_id   INT FK,
  primary_id      VARCHAR(60) UNIQUE,        -- 'HbCPT1' 或 'Hbr01g012345'
  symbol          VARCHAR(60),
  name            TEXT,                      -- 全称
  biotype         VARCHAR(30),               -- protein_coding/lncRNA/rRNA...
  region          INT8RANGE,                 -- [start, end), GiST 索引
  strand          CHAR(1),
  description     TEXT,
  curated         BOOLEAN DEFAULT FALSE,     -- 是否人工 curate 过
  metadata        JSONB
);
CREATE INDEX gene_region_gist ON gene USING GIST (chromosome_id, region);
CREATE INDEX gene_symbol_trgm ON gene USING GIN (symbol gin_trgm_ops);

transcript (
  id              SERIAL PK,
  gene_id         INT FK,
  primary_id      VARCHAR(60) UNIQUE,
  region          INT8RANGE,
  is_canonical    BOOLEAN
);

exon (
  id              SERIAL PK,
  transcript_id   INT FK,
  region          INT8RANGE,
  rank            INT
);

protein (
  id              SERIAL PK,
  transcript_id   INT FK,
  primary_id      VARCHAR(60) UNIQUE,
  length          INT,
  sequence_md5    CHAR(32),                  -- 序列存对象存储
  pfam_domains    JSONB
);

-- ================= 注释 =================
ontology_term (
  id              SERIAL PK,
  ontology        VARCHAR(20),               -- 'GO', 'KEGG', 'PFAM', 'IPR'
  term_id         VARCHAR(40),               -- 'GO:0008834'
  name            TEXT,
  definition      TEXT,
  UNIQUE (ontology, term_id)
);

gene_annotation (
  gene_id         INT FK,
  term_id         INT FK,
  evidence_code   VARCHAR(10),               -- 'IDA', 'ISS', 'IEA'
  source          VARCHAR(40),
  PRIMARY KEY (gene_id, term_id)
);

-- ================= 同源与跨物种 =================
ortholog_group (
  id              SERIAL PK,
  group_label     VARCHAR(60),
  inference_tool  VARCHAR(40)                -- 'OrthoFinder v2.5'
);

ortholog_member (
  group_id        INT FK,
  gene_id         INT FK,
  PRIMARY KEY (group_id, gene_id)
);

-- ================= 通路（产胶生物合成核心） =================
pathway (
  id              SERIAL PK,
  code            VARCHAR(40) UNIQUE,        -- 'NR_BIOSYN', 'MVA', 'MEP'
  name            VARCHAR(200),
  category        VARCHAR(60),               -- 'rubber_biosynthesis'/'isoprenoid'
  description     TEXT,
  diagram_json    JSONB                      -- 节点 + 边的可视化数据
);

pathway_step (
  id              SERIAL PK,
  pathway_id      INT FK,
  step_order      INT,
  ec_number       VARCHAR(20),
  reaction_name   VARCHAR(200),
  substrate       VARCHAR(120),
  product         VARCHAR(120)
);

pathway_gene (
  pathway_step_id INT FK,
  gene_id         INT FK,
  role            VARCHAR(40),               -- 'catalyst'/'regulator'/'scaffold'
  PRIMARY KEY (pathway_step_id, gene_id)
);

-- ================= 数据集（关键表，承载"链接所有已发表数据"的需求） =================
dataset (
  id              SERIAL PK,
  uuid            UUID UNIQUE,
  category        VARCHAR(40),               -- genome/transcriptome/proteome/metabolome/variome/phenotype/biomaterial/literature/other
  title           VARCHAR(500),
  description     TEXT,
  species_id      INT FK,
  tissue          VARCHAR(120),
  developmental_stage VARCHAR(120),
  treatment       TEXT,
  sample_count    INT,
  technology      VARCHAR(120),              -- 'Illumina HiSeq', 'PacBio Sequel II'
  external_repo   VARCHAR(40),               -- 'NCBI_GEO', 'ENA', 'CNGB', 'figshare'
  external_id     VARCHAR(120),              -- 'GSE89000', 'PRJNA123'
  external_url    TEXT,
  is_mirrored     BOOLEAN DEFAULT FALSE,     -- 我们是否本地镜像
  storage_path    TEXT,                      -- MinIO 路径，仅 mirrored 时填
  publication_id  INT FK -> publication,
  release_date    DATE,
  license         VARCHAR(60),
  curator         VARCHAR(60),
  curated_at      TIMESTAMP,
  metadata        JSONB
);

dataset_file (
  id              SERIAL PK,
  dataset_id      INT FK,
  filename        VARCHAR(300),
  format          VARCHAR(40),               -- 'fastq.gz', 'bam', 'gff3'
  size_bytes      BIGINT,
  md5             CHAR(32),
  url             TEXT
);

-- ================= 生物材料（germplasm / clone / 突变体） =================
biomaterial (
  id              SERIAL PK,
  category        VARCHAR(40),               -- 'germplasm'/'clone'/'mutant'/'cell_line'
  name            VARCHAR(120),
  species_id      INT FK,
  parent_id       INT FK -> biomaterial,     -- 谱系
  origin_country  VARCHAR(80),
  collector       VARCHAR(120),
  collection_date DATE,
  stock_center    VARCHAR(120),              -- IRRDB / RRIM / 中国热作所
  external_id     VARCHAR(120),
  description     TEXT,
  phenotype       JSONB,                     -- {rubber_yield: ..., dbh: ...}
  metadata        JSONB
);

-- ================= 文献 =================
publication (
  id              SERIAL PK,
  doi             VARCHAR(200) UNIQUE,
  pmid            VARCHAR(20),
  title           TEXT,
  authors         TEXT,
  journal         VARCHAR(200),
  year            INT,
  abstract        TEXT,
  related_species_ids INT[],
  topics          TEXT[]                     -- 'rubber_biosynthesis', 'CPT_family'
);

-- ================= 表达数据（高维数据用宽表+JSONB） =================
expression_dataset (
  id              SERIAL PK,
  dataset_id      INT FK,
  unit            VARCHAR(20),               -- 'TPM'/'FPKM'/'count'
  normalization   VARCHAR(40)
);

expression_value (
  expression_dataset_id INT FK,
  gene_id         INT FK,
  sample_label    VARCHAR(120),
  value           REAL,
  PRIMARY KEY (expression_dataset_id, gene_id, sample_label)
);
-- 注：海量数据可考虑分区表（按 expression_dataset_id 分区）

-- ================= 用户与提交 =================
user_account (
  id              SERIAL PK,
  email           VARCHAR(200) UNIQUE,
  display_name    VARCHAR(120),
  affiliation     VARCHAR(200),
  orcid           VARCHAR(40),
  role            VARCHAR(20),               -- 'user'/'curator'/'admin'
  created_at      TIMESTAMP,
  last_login      TIMESTAMP
);

submission (
  id              SERIAL PK,
  uuid            UUID UNIQUE,
  user_id         INT FK,
  category        VARCHAR(40),
  title           VARCHAR(500),
  payload         JSONB,                     -- 提交的所有元数据
  status          VARCHAR(20),               -- 'draft'/'submitted'/'reviewing'/'accepted'/'rejected'
  curator_id      INT FK,
  curator_note    TEXT,
  created_at      TIMESTAMP,
  decided_at      TIMESTAMP
);

submission_file (
  id              SERIAL PK,
  submission_id   INT FK,
  filename        VARCHAR(300),
  size_bytes      BIGINT,
  storage_path    TEXT,
  md5             CHAR(32)
);

-- ================= 审计与版本 =================
audit_log (
  id              BIGSERIAL PK,
  user_id         INT,
  entity_type     VARCHAR(40),
  entity_id       INT,
  action          VARCHAR(20),               -- 'create'/'update'/'delete'/'curate'
  diff            JSONB,
  ts              TIMESTAMP DEFAULT NOW()
);
```

### 4.2 设计要点解释

- **`primary_id` 而非 schema 内部 `id`** 是用户和文献引用的稳定标识符。一旦发布永不变更。建议规则：`{物种缩写}{染色体号 2 位}g{6 位序号}`，如 `Hbr14g012345`。常用基因可以再加别名（`HbCPT1`）。
- **`is_default` 标记当前展示版本**：一个物种可能有 4 个组装版本，前端只显示 default，但旧版数据保留可下载。
- **`dataset` 表是"链接所有数据"需求的核心**：不论我们是否镜像数据，都在这张表里建索引。`is_mirrored=false` 时只是个高质量的 metadata + 跳转链接。这就是你说的"用户能找到所有已发表数据或链接"的实现。
- **`JSONB metadata` 列贯穿全表**：未知的、零散的、未来可能加的属性都先塞进去，等有规律了再升级为正式列。这是兼顾扩展性和稳定性的关键。
- **审计日志独立表**：所有 curation 操作可追溯，未来发数据库论文时可以用 stats 证明工作量。

---

## 5. API 设计原则

### 5.1 REST 路径规范

```
GET    /api/v1/species
GET    /api/v1/species/{abbrev}
GET    /api/v1/species/{abbrev}/genes
GET    /api/v1/species/{abbrev}/datasets
GET    /api/v1/genes/{primary_id}
GET    /api/v1/genes/{primary_id}/orthologs
GET    /api/v1/genes/{primary_id}/expression
GET    /api/v1/genes/{primary_id}/annotations
GET    /api/v1/datasets?category=transcriptome&species=Hbr
GET    /api/v1/pathways
GET    /api/v1/pathways/{code}
GET    /api/v1/biomaterials
GET    /api/v1/publications
GET    /api/v1/search?q=CPT&type=gene  # 总入口，背后走 Meilisearch
POST   /api/v1/submissions             # 用户提交
POST   /api/v1/uploads/presign         # 预签名上传 URL（直传 MinIO）
GET    /api/v1/downloads/{dataset_id}
```

### 5.2 GraphQL（可选，v0.2）

如果用户出现"我要查一个基因的所有同源基因在所有物种中的表达数据"这种深层关联查询，REST 会请求很多次。这时 GraphQL 一发请求就能拿到。MVP 不上，留接口。

### 5.3 BioPython / R 客户端

发布数据库论文之前，提供：

- Python SDK：`pip install rubberdb`
- R 包：`install.packages("rubberdb")`

只是 thin wrapper 调 REST API，但极大提升使用率。

---

## 6. 项目目录结构

```
rubberdb/
├── README.md
├── docker-compose.yml              # 一键起本地全栈
├── docker-compose.prod.yml
├── .env.example
│
├── backend/                        # FastAPI 主 API
│   ├── pyproject.toml
│   ├── alembic/                    # 数据库迁移
│   ├── app/
│   │   ├── main.py
│   │   ├── core/                   # 配置、安全、日志
│   │   ├── db/
│   │   │   ├── session.py
│   │   │   └── models/             # SQLAlchemy ORM
│   │   │       ├── species.py
│   │   │       ├── gene.py
│   │   │       ├── dataset.py
│   │   │       ├── biomaterial.py
│   │   │       └── ...
│   │   ├── schemas/                # Pydantic 输入输出
│   │   ├── api/v1/                 # 路由
│   │   │   ├── species.py
│   │   │   ├── genes.py
│   │   │   ├── datasets.py
│   │   │   ├── pathways.py
│   │   │   ├── search.py
│   │   │   ├── submissions.py
│   │   │   └── uploads.py
│   │   ├── services/               # 业务逻辑（不要写在路由里）
│   │   ├── tasks/                  # Celery 任务
│   │   │   ├── pubmed_sync.py
│   │   │   ├── blast_index.py
│   │   │   └── upload_process.py
│   │   └── search/                 # Meilisearch 客户端封装
│   └── tests/
│
├── frontend/                       # Next.js 14
│   ├── package.json
│   ├── next.config.js
│   ├── tailwind.config.ts
│   ├── app/                        # App Router
│   │   ├── page.tsx                # 首页
│   │   ├── species/
│   │   │   ├── page.tsx
│   │   │   └── [abbrev]/page.tsx
│   │   ├── genes/
│   │   │   ├── page.tsx
│   │   │   └── [id]/page.tsx
│   │   ├── pathways/
│   │   ├── datasets/
│   │   ├── tools/
│   │   │   ├── blast/
│   │   │   └── browser/
│   │   ├── submit/
│   │   └── downloads/
│   ├── components/
│   ├── lib/                        # API 客户端、工具函数
│   └── public/
│
├── pipelines/                      # Nextflow 流水线
│   ├── annotation.nf               # 基因结构注释（MAKER/BRAKER）
│   ├── functional_annotation.nf    # GO/KEGG/Pfam
│   ├── ortholog.nf                 # OrthoFinder
│   ├── synteny.nf                  # MCScanX
│   └── nf-config/
│
├── data-import/                    # 一次性数据导入脚本
│   ├── scripts/
│   │   ├── load_hevea_v3.py
│   │   ├── load_tks_genome.py
│   │   └── load_pubmed_corpus.py
│   └── fixtures/
│
├── jbrowse/                        # JBrowse 2 配置
│   └── config.json                 # tracks 列表，每物种一份
│
├── infrastructure/
│   ├── nginx/
│   ├── k8s/                        # Helm charts (后期上 K8s)
│   └── terraform/                  # 云资源（可选）
│
└── docs/
    ├── architecture.md
    ├── data-model.md
    ├── curation-guide.md           # 数据 curation SOP
    ├── id-naming-convention.md     # 基因 ID 规则
    ├── api.md
    └── contributing.md
```

---

## 7. 用户上传/下载流程

### 7.1 上传（避免大文件压垮后端）

```
1. 用户登录 → 创建 submission（draft 状态）
2. 前端点"上传文件" → 调 POST /api/v1/uploads/presign
3. 后端生成 MinIO 预签名 PUT URL（15 分钟有效）
4. 前端用 PUT 直传 MinIO，不经过后端
5. 上传完成 → 前端调 POST /api/v1/submissions/{id}/files 注册文件元数据
6. 用户点"提交" → submission 状态变 submitted
7. Celery 任务启动：MD5 校验、文件格式检查、初步注释
8. Curator 后台审核 → accepted 后写入 dataset 表，公开可见
```

### 7.2 下载

```
1. 用户在数据集页点"下载"
2. 前端调 GET /api/v1/downloads/{dataset_id}
3. 后端鉴权（公开/私有/合作课题组）
4. 返回 MinIO 预签名 GET URL（30 分钟有效）
5. 浏览器直连 MinIO 下载
6. 下载日志记入 audit_log（用于使用统计）
```

外部链接型数据集（`is_mirrored=false`）直接重定向到原始 URL，并埋一个跳转计数。

---

## 8. 扩展点设计（这是你最关心的）

为了"方便后期功能扩展"，架构层面预留这些 hook：

### 8.1 数据层扩展点

- **`metadata` JSONB 字段贯穿所有主表**：新增属性不需要改 schema
- **`dataset.category` 用字符串而非 enum**：新数据类型（如"单细胞""空间转录组"）只是新增一个 category 值
- **`ontology_term` 表泛化**：未来要接入 Plant Ontology / Trait Ontology 只是 `ontology` 字段加新值

### 8.2 API 层扩展点

- 路径前缀 `/api/v1/`：未来 v2 不打断 v1 用户
- 所有列表端点统一支持 `?fields=` 选择返回字段、`?expand=` 联表展开、`?cursor=` 游标分页
- WebSocket 端点预留 `/ws/`（未来要做实时通知、长任务进度推送）

### 8.3 前端扩展点

- 路由按资源分模块，新增"单细胞浏览器"只需要 `app/tools/sc-atlas/`
- 主题用 CSS 变量，未来要做暗色模式 / 多机构定制色调毫无障碍
- 国际化：`next-intl` 从第一天开始用，即使只有中英两种

### 8.4 流水线扩展点

- nf-core 模块化：新增 ChIP-seq / ATAC-seq 分析只是引入对应 nf-core pipeline
- Nextflow `-profile` 切换本地/集群/云端，开发到生产无缝

### 8.5 检索扩展点

- Meilisearch 多 index 设计：`genes`、`datasets`、`publications`、`biomaterials` 各一个 index
- 新增数据类型 = 新增一个 index + 一个同步任务，不影响其他

### 8.6 数据来源扩展点

- 所有外部数据源（NCBI、ENA、CNGB、PubMed）的同步逻辑都封装在 `backend/app/tasks/sync_*.py`
- 接口固定为：`fetch() -> normalize() -> upsert()`
- 新增一个数据源就是新增一个文件

---

## 9. MVP 开发计划（建议 0-90 天）

### Sprint 1: 基础设施（Day 1-14）

- [ ] 初始化 Git 仓库 + monorepo 结构
- [ ] docker-compose 跑通 PostgreSQL + MinIO + Redis + Meilisearch
- [ ] FastAPI 骨架 + 数据库连接 + Alembic 第一个迁移
- [ ] Next.js 骨架 + 基础布局 + 首页静态版
- [ ] CI（GitHub Actions：lint + test + 构建镜像）

### Sprint 2: 数据模型与导入（Day 15-35）

- [ ] 完整 schema 实现（25 张主表）
- [ ] Hevea brasiliensis 一个基因组导入完成（GFF3 → DB）
- [ ] 物种、染色体、基因、转录本、外显子、蛋白完整链路
- [ ] 至少 200 个核心基因人工 curation（CPT/SRPP/REF/HMGR/MEP/MVA 全家族）
- [ ] PubMed 200 篇相关文献抓取入库

### Sprint 3: 核心检索与展示（Day 36-55）

- [ ] Meilisearch 索引 + 同步任务
- [ ] 前端：物种页、基因详情页、搜索结果页
- [ ] BLAST 服务集成（SequenceServer）
- [ ] JBrowse 2 配置 Hevea 基因组 + 基因 track

### Sprint 4: 数据集中心与上传（Day 56-75）

- [ ] dataset 表填充：50 个已发表 omics 数据集（链接型）
- [ ] 数据集浏览页 + 过滤器
- [ ] 用户系统（注册、登录、ORCID 关联）
- [ ] 上传流程（预签名 URL、Celery 处理）

### Sprint 5: 通路与跨物种（Day 76-90）

- [ ] 第二个物种：Taraxacum kok-saghyz 导入
- [ ] OrthoFinder 跑通，同源基因表填充
- [ ] 产胶通路交互式可视化（v1）
- [ ] 数据下载中心
- [ ] 内部 alpha 测试 + 发布说明

---

## 10. 风险与应对

| 风险 | 应对 |
|------|------|
| 基因 ID 命名混乱 | 第一周就发布命名规范文档，所有数据导入前必须 mapping |
| 数据 curation 跟不上 | 招学生做 curator，给文献作者贡献信用 |
| 单点故障（数据库挂） | PostgreSQL 主从 + 每日备份到对象存储 + 异地冷备 |
| 用户上传滥用 | 上传必须登录 + 文件类型白名单 + 单文件 ≤ 10GB + 每日配额 |
| 与现有 HeveaDB 关系 | 主动联系合作，链接而非竞争；主打"多物种 + 通路深度"差异化 |
| 维护人离职 | 所有部署用 IaC（Terraform + Helm），文档在 docs/ 而非个人脑子里 |

---

## 11. 一句话总结

**架构上**，PostgreSQL + FastAPI + Next.js 是骨架，MinIO + Meilisearch + JBrowse + SequenceServer 是器官，Nextflow 是新陈代谢系统，docker-compose 是皮肤。

**数据上**，dataset 表是大动脉（链接所有数据），gene 表是神经系统（密集人工 curation），pathway 是大脑（产胶生物学的展示门面）。

**业务上**，先做透两个物种（Hevea + TKS），再横向扩张。

---
*文档版本 v0.1 · 持续更新于 docs/architecture.md*
