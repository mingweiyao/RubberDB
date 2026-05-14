# TAIR 深度分析报告

> **文档目的**：为 RubberDB 设计提供参照系。TAIR 是植物模式生物数据库的"金标准"，已运营 27 年（1999–2026），经历了从 NSF 经费 → 用户订阅 → 微服务重构 → AI 整合 的完整生命周期。它的每一个设计决策都经过大规模真实用户验证。
>
> **来源**：Reiser et al., *Genetics* 2026 (iyaf248), Reiser et al., *Genetics* 2024 (iyae027)，以及对 arabidopsis.org 现行站点的实地考察。所有数字截至 2025 年 8 月。

---

## 1. 速览（Five-Number Summary）

| 维度 | 数据 |
|---|---|
| **运营方** | Phoenix Bioinformatics（非营利组织，加州 Newark） |
| **物种范围** | 单物种 — *Arabidopsis thaliana*（拟南芥） |
| **创办时间** | 1999 年 |
| **最近一次重大重构** | 2024 年 5 月 26 日（完整 UI 替换 + 微服务化） |
| **最新基因组版本** | TAIR12（2025 发布，145.2 Mb，26,868 蛋白编码基因） |
| **基因数据基数** | 40,569 个 locus 页面，1,965,337 个等位基因，225,927 个 GO 注释 |
| **流量** | 200,000+ locus 页面浏览/月 |
| **付费用户** | 220 个学术机构、10 个联盟、517 个个人、5 个企业、1 个国家级订阅 |
| **资金模式** | 用户订阅制（2013 年起，已稳定运行 12 年） |
| **数据更新频率** | 数据库每周更新 / 季度发布 / 已发布 43 个季度版 |

---

## 2. 历史演进（六个关键转折点）

```
1999 ─────── 2007 ─────── 2013 ─────── 2015 ─────── 2020 ─────── 2024 ─────── 2026 ─→
 │            │            │            │            │            │            │
创办          GBrowse      NSF 经费    迁移 AWS    JBrowse 上线  完整重构    AI 整合
Java          上线         结束        (但仍是    (替换         微服务+SPA  规划中
servlet                   订阅制       单体)      GBrowse)      Apache Solr (chatbot+
+ Apache                  实验开始                                            MCP)
+ Perl
```

每一段都对 RubberDB 有启示。**特别关键的两点**：

- **2013 年订阅制转型**：NSF 不再续费，团队成立非营利公司 Phoenix Bioinformatics 自救。十年验证下来这是可行的——其实是**目前已知唯一长期成功的"用户付费养植物数据库"案例**。
- **2024 年完整重构**：从 Java servlet + Oracle 单体架构，迁移到容器化微服务 + SPA 前端 + Apache Solr 检索；复杂查询提速 ~30%。这是 RubberDB 起步阶段就要直接达到的状态。

---

## 3. 内容清单（Data Inventory）

TAIR 的内容并非简单"罗列基因组"，而是**围绕 locus（基因座）这个核心实体展开的关系网**：

```
                          ┌── Phenotype（18,089 条表型）
                          │
                          ├── Polymorphism / Allele（1.96 M 等位基因）
                          │
                          ├── Germplasm / Stock（链接 ABRC, NASC, RIKEN）
                          │
                          ├── Clone / Vector
                          │
              ┌──── Locus ┼── Gene Symbol（30,369 个 → 18,449 loci）
              │           │
              │           ├── Curated Summary（19,022 条人工撰写描述）
              │           │
              │           ├── GO Annotation（225,927 条；其中 99,252 实验证据）
              │           │
              │           ├── Plant Ontology / Phenotype Ontology
              │           │
              │           ├── Expression（关联微阵列实验、ChIP-seq）
              │           │
              │           ├── Publication（53,025 篇，文献-基因双向链接）
              │           │
              │           └── Sequence / Transcript / Protein
              │
              └── Genome (Chr 1-5, mtDNA, cpDNA, NORs, telomeres)
```

注意这种**以 locus 为枢纽的星型 schema**——所有其他数据都通过 locus 联接。这是植物模式生物数据库 25 年验证下来最有效的核心 schema 设计。

---

## 4. 信息架构 / 顶层导航

页眉只有 **8 个下拉菜单 + 一个搜索框**，且严格按用户意图组织（不是按数据类型）：

| 菜单 | 内含 | 用户意图 |
|---|---|---|
| **Advanced Search** | Gene, Protein, Locus, Polymorphism, Germplasm, Marker... | "我要按条件筛选数据" |
| **Browse** | Gene Symbols, Transposon Families, Recent Literature... | "我要随便看看" |
| **Tools** | BLAST, JBrowse2, PhyloGenes, Synteny Viewer, AraCyc... | "我要分析" |
| **Portals** | 链接到外部社区资源（Stock Center、表达数据库等） | "TAIR 不存的我去哪找" |
| **Download** | Subscriber / Public Data Releases | "我要批量拿数据" |
| **Submit** | 投稿入口 | "我要贡献数据" |
| **News** | 通告 + 招聘 + 会议 | "社区在做什么" |
| **Stocks** | 跳到 ABRC / NASC | "我要订种子" |

**右上角辅助区**：注册/登录、Help、用户配置。

**搜索框**：精简后只查 Gene / Clone / Keyword / Protein / People / Ecotype / Germplasm / Polymorphism / Marker / Vector / Transposon 这十一类，**精确匹配优先排序**。例如搜 `AG` 会先返回 AGAMOUS，再返回 AGAMOUS-LIKE。

---

## 5. Locus 详情页解剖（黄金案例）

这是 TAIR 最重要的页面——月浏览量 20 万次。**完整呈现一个基因座的所有信息**，是整个站点的中心。2024 年重构后的设计如下：

```
┌─────────────────────────────────────────────────────────────────────────┐
│  [Header: TAIR logo + 8 menus + search]                                 │
├──────────────┬──────────────────────────────────────────────────────────┤
│              │                                                          │
│ ▼ Summary    │   AT3G22370 / AOX1A                                      │
│   Transcripts│   ALTERNATIVE OXIDASE 1A                                 │
│   Maps       │   ─────────────────────────────────────                  │
│   Sequences  │                                                          │
│   Proteins   │   ▌ Summary                                              │
│   Expression │   Curated description: 数百字人工撰写...                  │
│   GO         │   Aliases: AOX1A, IM, At3g22370                         │
│   Homology   │   Genomic location: Chr3:7,931,234-7,933,456 (+)         │
│   Germplasm  │   Type: protein_coding | Length: 2,222 bp                │
│   Polymorph  │   ...                                                    │
│   Publica.   │                                                          │
│   External   │   ▌ Transcripts                                          │
│              │   [可排序表格] AT3G22370.1, .2, .3 ... 长度/CDS/UTR/外显子│
│  (sticky     │                                                          │
│   left nav)  │   ▌ Maps and Mapping Data                                │
│              │   [JBrowse2 嵌入式 viewport]                             │
│              │   Chr3 Genetic markers / SNP density                     │
│              │                                                          │
│              │   ▌ Sequences                                            │
│              │   [Tab: Genomic | CDS | Protein | Promoter -1500/-500]  │
│              │   FASTA 块；下方 [Copy] [Download] [BLAST this]         │
│              │                                                          │
│              │   ▌ Protein Data                                         │
│              │   InterPro 域结构图; 跨膜螺旋; 信号肽; 亚细胞定位        │
│              │                                                          │
│              │   ▌ Expression                                           │
│              │   AraCyc 链接; eFP Browser 链接; SCV 链接                │
│              │   表达谱缩略图                                            │
│              │                                                          │
│              │   ▌ Gene Ontology   (按证据强度排序)                      │
│              │   ▌ Homology       (链接 PhyloGenes 树)                  │
│              │   ▌ Germplasm and Clones  (链接 ABRC stock)              │
│              │   ▌ Polymorphisms  (T-DNA 插入、SNP、CRISPR ...)         │
│              │   ▌ Publications   (53,025 篇文献的子集，时间排序)        │
│              │   ▌ External Links (UniProt, NCBI, KEGG...)              │
└──────────────┴──────────────────────────────────────────────────────────┘
```

**值得仔细学的设计点**：

1. **左侧 sticky 目录**：长页面不靠滚动，靠跳转。点击直接定位到该 band。RubberDB 当前 species 详情 8 个 tab 是同样思路，但 locus 这种"单实体超长页"用左侧目录比 tab 更好——tab 的状态在页面刷新后丢失，目录式可以直接 deep-link 到 `#expression`。

2. **数据"乐队"（band）的概念**：每一组数据是一个独立可折叠 band，标题清晰，内部表格全部可排序。你可以专注看一个 band，不被其他干扰。

3. **每个数据点都可单独操作**：不仅展示，还提供"操作钩子"——FASTA 旁有 BLAST this，文献旁有 export BibTeX，序列旁有 copy / download。

4. **预计算的扁平化视图**：详情页不是临时拼接的 SQL JOIN，而是后端定期同步的 denormalized 物化视图，单次读取即可拿全。这是性能秘诀——RubberDB 应当复制这个设计。

---

## 6. 搜索系统设计

### 6.1 通用搜索（header 上的搜索框）
- 限定 11 类实体（不是全文检索）
- 精确匹配优先（搜 AG，AGAMOUS 排第一）
- 后端从关系型数据库迁到 **Apache Solr**——schema-flexible, 分布式, ~30% 加速

### 6.2 高级搜索（每个实体一个独立界面）
- Gene Search：按物种/染色体位置/家族/关键词/InterPro 域
- Protein Search：可上传 ID 列表 + 蛋白长度/InterPro 域过滤
- Polymorphism Search：按变异类型 + 关联表型
- Germplasm Search：按表型/库存中心/生态型
- 等等。每个界面都"瘦身"过——TAIR 团队主动**删掉了不再相关的选项**（如 BAC assembly 位置查询，已被参考基因组取代）

### 6.3 Bulk Query（关键差异化功能）
**这是 TAIR 最被引用的功能之一**。流程：
```
1. 用户上传一个 AGI ID 列表（CSV/TXT，几千个 ID 没问题）
2. 系统识别哪些 ID 有效、哪些无效（明确反馈错别字）
3. 对有效 ID 集合，提供一组批量动作按钮：
   ┌──────────────────────────────────────┐
   │ [Get GO Annotations]                  │
   │ [Get PO Annotations]                  │
   │ [Get Sequences (CDS/Protein/Genomic)] │
   │ [Get Gene Descriptions]               │
   │ [Get Locus History]                   │
   │ [Get Microarray Elements]             │
   └──────────────────────────────────────┘
4. 每个动作产出一个可下载的 TSV / FASTA
```

为什么重要：这就是研究者写论文时的真实工作流——"我有一组差异表达基因，请把它们的全部信息打包给我"。RubberDB 必须早期就支持这个。

### 6.4 搜索结果页
- 全部表格列可点击排序（如按发表年份、变异类型）
- 用户自选每页显示数量（不是固定 25）
- 可以勾选行后批量下载 TSV
- 搜不到时清楚提示并建议关键词

---

## 7. 工具与可视化生态

### 7.1 自营工具
| 工具 | 作用 | 状态 |
|---|---|---|
| **JBrowse2** | 主基因组浏览器 | 现役（2023.11 上线） |
| **JBrowse 1** | 旧浏览器 | 即将下线 |
| **GBrowse / SeqViewer** | 远古浏览器 | 已下线（2025） |
| **BLAST** | 序列比对 | 已迁移到新平台 |
| **PatMatch** | 正则表达式短序列搜索 | 已迁移 |
| **Motif Analysis** | 功能 motif 识别 | 待迁移 |
| **PhyloGenes** | 系统发育树 + 功能注释叠加 | 现役 |
| **Synteny Viewer** | 拟南芥与几十种植物的预计算共线性 | 现役 |
| **Chromosome Map Tool** | 染色体地图 | 待迁移 |

### 7.2 外链工具（不重复造轮子）
- **PANTHER**：GO 富集分析 — 一键提交基因列表过去
- **Plant Metabolic Network (AraCyc)**：代谢通路
- **Textpresso**：拟南芥文献的 NLP 全文检索
- **eFP Browser**：表达谱可视化（外部托管）

**洞见**：TAIR 不强求一切都自营。代谢通路它就外链 PMN，文献富文本搜就外链 Textpresso。**RubberDB 同样可以**——把橡胶合成通路深度做透，其他通路链 KEGG / Reactome 即可。

---

## 8. 技术架构（旧 vs 新）

### 8.1 2024 年之前的"古董架构"
- Apache HTTP Server + Java Servlet + Perl CGI
- Oracle DB（2011 年从自研格式迁过来）
- AWS 上跑（2015 年）但架构没现代化
- **单体应用**，部署一次牵动一切
- 招新工程师无法看懂旧代码

### 8.2 2024 年新架构
```
┌──────────────────────────────────────────────────────────┐
│            SPA Frontend (React/Vue 框架)                  │
└──────────────────────────────────────────────────────────┘
                            │ JSON over HTTPS
                            ▼
┌──────────────────────────────────────────────────────────┐
│                       API Gateway                         │
└──────┬──────────┬──────────┬──────────┬──────────────────┘
       │          │          │          │
       ▼          ▼          ▼          ▼
   ┌──────┐  ┌──────┐  ┌──────┐  ┌──────────┐
   │ Gene │  │BLAST │  │ User │  │ Bulk     │
   │ MS   │  │ MS   │  │ MS   │  │ Download │
   └──┬───┘  └──┬───┘  └──┬───┘  └────┬─────┘
      │         │         │            │
      └─────────┴─────────┴────────────┘
                     │
       ┌─────────────┼──────────────┐
       ▼             ▼              ▼
  ┌─────────┐  ┌──────────┐  ┌──────────────┐
  │ Apache  │  │PostgreSQL│  │ Denormalized │
  │  Solr   │  │  (Curate)│  │  Read Views  │
  │(Search) │  └──────────┘  │  (每周同步)   │
  └─────────┘                └──────────────┘
       │
       ▼
  ┌──────────┐
  │ Docker   │
  │ on AWS   │
  └──────────┘
```

**关键决策与 RubberDB 的对应**：

| TAIR 选择 | 理由 | RubberDB 对应 |
|---|---|---|
| 微服务（独立扩缩容、独立故障隔离） | 复杂查询慢但其他模块不受影响 | ✓ FastAPI 多 service |
| **Apache Solr** 独立检索层 | 关系型数据库做检索性能差 | RubberDB 选了 Elasticsearch，思路相同 |
| **预计算扁平化视图**（Denormalized Read Views） | 详情页 SQL JOIN 太慢，每天同步一次预生成 | ★必须采用 — PostgreSQL 物化视图 + Celery 调度 |
| Docker 容器化 | 开发/生产环境一致 | ✓ 已规划 |
| 文档放 Confluence | 不专做 CMS | RubberDB 可以用 Notion / GitBook |
| 内部工单 JIRA | 项目管理 | 可选 GitHub Issues |
| **AWS WAF Bot Control** | 防 AI 爬虫 | ★必须采用 — 否则上线就被 GPT/Claude/Gemini 爬挂 |

---

## 9. 数据策展工作流（Curation Pipeline）

TAIR 的核心竞争力：**专业 PhD 级生物学家手工策展**。流程：

```
[文献新发表]
    │
    ▼
[PubSearch / Paper Grab：基于 PubMed 关键词触发]
    │
    ▼
[Triage：人工 + Textpresso NLP 辅助分类]
    │
    ▼
[Entity Recognition：提取基因 ID、表型、变异]
    │
    ▼
[功能注释：GO / PO / 表型本体]
    │
    ▼
[审核 + 入库（关系型 DB）]
    │
    ▼
[每周 sync 到只读视图 + Solr 索引]
    │
    ▼
[季度发布快照（订阅者实时，公众滞后 12 个月）]
```

**关键洞察**：
- 数据量太大策展员永远跟不上——所以 TAIR 鼓励作者自己投稿（自助策展工具）
- 论文中**只要写明 AGI Locus ID（如 AT1G13750）**，就能被自动关联——这是 TAIR 推动了 25 年的 ID 标准化运动
- AGI Locus ID + 基因组版本号（AT1G13750_TAIR12）= 唯一标识符，能跨时间稳定追溯

**对 RubberDB 的启示**：
- **从第一天起就要有稳定的、跨基因组版本可追溯的 gene ID 命名规范**
- 每个物种至少一个稳定 ID prefix（如 Hb 给 *Hevea brasiliensis*，Tk 给 TKS）
- 策展人不是装饰品——它是这类数据库的命脉，**预算应该向策展倾斜**而不是向工程倾斜

---

## 10. 可持续运营模式

### 10.1 订阅层级（2025 更新）
- **机构**：基于"使用量"，不基于规模 — 公平
- **个人**：注册并绑定 ORCID 后获得 50 个"unit"年度免费额度
  - 1 个详情页 = 1 unit
  - 1 个订阅者数据下载 = 25 units
  - 50 unit 用完后买 unit-bucket
- **教学免费**：教师可申请课程级配额，已惠及 40+ 国家、150+ 院校
- **HBCU / 资源不足国家** 通过 Research4Life 免费

### 10.2 数据释出节奏
- **订阅者**：拿到最新数据 + 可下载数据集
- **公众**：1 年前的 Public Data Releases，CC-BY 4.0 许可，镜像到 Zenodo（永久存档）

### 10.3 财务可行性证据
- 12 年下来：**covered curation + 软件维护 + TAIR12 重大项目**
- 用户数稳步增长，文献引用 + 专利提及双双上升

**对 RubberDB 的启示**：
- 启动时主要依靠 CATAS / 国家拨款，但**应当 day-1 就构建订阅基础设施**——即使一年内不收费
- 数据延迟释出是合法且学界接受的做法（"早 1 年付费用 → 公开")
- ORCID 绑定 + 用量控制是技术上完全可实现的

---

## 11. 可访问性 / 合规

- **WCAG 2.1 Level AA 合规**（美国 ADA 规定 2026.4.24 截止）
- 选用现代框架不是审美问题，而是合规问题（旧 Java servlet 无法做到 WCAG AA）
- 字体大小可缩放、键盘导航、屏幕阅读器友好、对比度达标——这些 RubberDB 也要规划

---

## 12. AI 整合规划（TAIR 2026 路线图）

```
现在 ─── 6 个月 ─── 12 个月 ─── 18 个月 ─→
  │         │          │           │
  │     评估 LLM   chatbot v1  Agent 化
  │     选型       (帮用户导航  ("找到所有
  │                 站点)        与胚胎致死
  │                              相关的替换型
  │                              SNP")
  │
  现状：评估 RAG / 自托管 LLM / Anthropic API / OpenAI
       考虑 Model Context Protocol（让 GenAI 工具调用 TAIR API）
```

**关键防御措施**：AWS WAF + Captcha 阻挡爬虫，因为 GPT-4 等模型把 TAIR 当训练语料一直无差别地 hammer 它的服务器，导致真人用户访问慢。这个**反爬基础设施 RubberDB 上线第一天就要部署**。

---

## 13. RubberDB 应当复制的 11 个设计点

按优先级排列：

1. **★★★ Locus 详情页 + 左侧 sticky 目录**：替换当前 8-tab 设计；deep-link 友好；可单独打印某一 band
2. **★★★ 预计算扁平化只读视图**：详情页性能秘诀；Celery 周期同步
3. **★★★ Bulk Query 工作流**：上传 ID 列表 → 批量获取 sequences/GO/expression — 论文写作真实需求
4. **★★★ 稳定 Gene ID 标准 + 版本绑定**：`HbCPT5_RubberDB1.0` — 跨基因组版本可追溯
5. **★★ Apache Solr / Elasticsearch 独立检索层**：永远不要用 PostgreSQL 做全文检索
6. **★★ 表格全列可排序 + 用户自选每页显示数**：所有结果页都要支持
7. **★★ AWS WAF Bot Control（或等价物）**：否则被 AI 爬虫打挂
8. **★★ 文档管理用 Confluence/Notion，不自建 CMS**：节省维护成本
9. **★ 数据"乐队"（band）+ 折叠/展开 + 锚点**：长页面也好用
10. **★ 外链不重复造轮子**：通路用 KEGG，文献用 PubMed/Europe PMC
11. **★ ORCID 绑定 + 用量配额机制**：未来订阅化的基础设施

## 14. 三个 RubberDB 应**避免**的 TAIR 教训

1. **不要用单体架构起步**：TAIR 用了 25 年才迁出来，迁的时候团队已经不认识旧代码
2. **不要让旧工具持续 15 年没更新**：SeqViewer 是技术债，下线时还有用户抗议
3. **不要让多个基因组浏览器并存**：TAIR 同时养 SeqViewer / GBrowse / JBrowse / JBrowse2，维护成本爆炸——**RubberDB 一开始就只押 JBrowse2**

---

## 附：核心数字一览

| 维度 | 数值 |
|---|---|
| Locus pages | 40,569 |
| Phenotypes | 18,089 |
| Linked papers | 53,025 |
| Quarterly releases (累计) | 43 |
| Gene symbols | 30,369 → 18,449 loci |
| Alleles & polymorphisms | 1,965,337 |
| Curated locus summaries | 19,022 |
| GO annotations (全部) | 225,927 |
| GO annotations (实验证据) | 99,252 |
| Locus 页面浏览 / 月 | 200,000+ |
| 学术机构订阅 | 220 |
| 个人订阅 | 517 |
| Solr 检索加速 | ~30% |
| TAIR12 基因组大小 | 145.2 Mb |
| TAIR12 蛋白编码基因 | 26,868 |

---

*本文档撰写于 RubberDB 设计阶段，作为参考系。下次重大设计决策时应当回头核对此处的每条建议。*
