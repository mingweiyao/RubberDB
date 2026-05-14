# HeveaDB 深度分析报告

> **文档目的**：HeveaDB 是目前**唯一专属于产胶植物的公开数据库**（尽管只覆盖 *Hevea brasiliensis*）。RubberDB 必须充分理解它做对了什么、做漏了什么、当前的可见空缺是什么。
>
> **来源**：Cheng (2020) "HeveaDB: A Hub for Rubber Tree Genetic and Genomic Resources" in *The Rubber Tree Genome*；Cheng et al. *bioRxiv* 708305 (2019)；以及对 hevea.catas.cn 现行站点的实地考察（2026.5）。

---

## 1. 速览

| 维度 | 数据 |
|---|---|
| **运营方** | 中国热带农业科学院（CATAS）橡胶研究所，海南儋州 |
| **挂靠组织** | International Rubber Research and Development Board (IRRDB)——国际橡胶研究与发展委员会 |
| **物种范围** | 单物种 — *Hevea brasiliensis*（巴西橡胶树） |
| **创办时间** | 2018-2019（v1.0） |
| **最近更新** | 2019 年（"Hackathon 2019" 是导航中最近的事件） |
| **域名** | http://hevea.catas.cn / http://hevea.biocloud.net（镜像） |
| **基因组版本数** | 4 个草图基因组（China / Thailand / Japan / Malaysia） |
| **转录组数** | 99 个 NGS 转录组 |
| **EST 序列数** | 21,619 条 |
| **基因家族数** | 12 个手工策展家族 |
| **基因注释数** | 30,200 |
| **野生表型数据** | 5,049 份巴西野生种质 |
| **Wickham 克隆数** | 19,141 份 |
| **资金来源** | CATAS 创新研究团队基金（17CXTD-28） |

---

## 2. 内容清单（Data Inventory）

HeveaDB 的核心**优势**在于它有 RubberDB 起步阶段最稀缺的资源：**橡胶领域专家手工整理的种质和文献数据**。这是 Hevea 研究界几十年积累的家底：

```
┌──────────────────── HeveaDB 内容 ────────────────────┐
│                                                      │
│  ◆ 4 个 H. brasiliensis 草图基因组                    │
│     - 中国 (Tang 2016, Nat. Plants)                  │
│     - 泰国 (Pootakham 2017, Sci. Rep.)               │
│     - 日本 (Lau 2016 / Makita 2018)                  │
│     - 马来西亚 (Rahman 2013)                          │
│                                                      │
│  ◆ 99 个 NGS 转录组（来自 NCBI SRA，去整合）          │
│                                                      │
│  ◆ 21,619 条 EST 注释                                 │
│                                                      │
│  ◆ 12 个橡胶相关基因家族（手工策展）                   │
│     CPT, REF/SRPP, HMGR, FPS, IDI 等核心橡胶          │
│     合成基因家族                                       │
│                                                      │
│  ◆ 30,200 个基因注释                                  │
│                                                      │
│  ◆ 5,049 份巴西野生种质表型数据                       │
│     ★ 这是 IRRDB 1981 巴西考察队的历史性数据集        │
│     ★ 任何想做 Hevea GWAS 或群体遗传的研究都需要它    │
│                                                      │
│  ◆ 19,141 份 Wickham 克隆信息                         │
│     ★ 全球橡胶种植业的根基——所有商业克隆               │
│       都源自 1876 年 Wickham 从巴西带回英属印度的      │
│       2,000 颗种子的后代                              │
│                                                      │
│  ◆ 分子标记数据（数量未明）                            │
│                                                      │
└──────────────────────────────────────────────────────┘
```

**洞见**：HeveaDB 的种质 + 表型数据是**历史性资产**，不是技术能力——这部分内容在中文世界几乎没有竞争对手。RubberDB 应当与 IRRDB / CATAS 建立合作通道（或至少索取 CC 许可数据）而非重复采集。

---

## 3. 信息架构 / 顶层导航

页眉是经典的 **6+1 顶级菜单**，全部下拉：

```
[HeveaDB Logo]  Home  Data▾  Search▾  Tools▾  Download  Submit▾  IRRDB▾  [Login]
```

| 顶级菜单 | 子项 | 设计意图 |
|---|---|---|
| **Data** | Overview / Gene family / Publication dataset / SRA database / EST database / Genome / Genome annotation / Marker | 浏览各类型数据 |
| **Search** | Gene / Marker / Gene network / Wickham clones / Wild germplasms / Protocols | 按实体检索 |
| **Tools** | GBrowse / JBrowse / BLAST / BLAT / Proteomics resources / Metabolic resources / Synteny viewer / Expression visualization / More+ | 分析工具 |
| **Download** | (单页) | 批量下载 |
| **Submit** | Dataset / Gene family data / Marker / Metabolic pathways / Germplasm / Protocol / Expression data | 接受用户投稿 |
| **IRRDB** | About / News / Contact / Hackathon 2019 / Training and workshop | 社区与活动 |

**首页搜索框**有 3 种类型可切换：
- Germplasm Name
- Gene ID
- Gene Name

**与 TAIR 对比**：
- HeveaDB 顶级类目按"数据 / 工具"切分（按数据类型组织）
- TAIR 顶级类目按用户意图切分（Search / Browse / Tools / Submit）
- TAIR 的组织方式更友好——HeveaDB 用户必须理解后端有什么"数据"才能找到入口

---

## 4. 模块详解

### 4.1 Data 板块

| 模块 | URL | 内容 | 设计评价 |
|---|---|---|---|
| Overview | `/home/toOverview` | 各模块的简介索引 | 简单的目录页，作用类似站点地图 |
| Gene Family | `/geneFamily/v1/toGeneFamily` | 基因家族列表 | 用户提交+NCBI nr 整理；FTP 下载一个 xlsx 文件 |
| Publication dataset | `/publication/v1/toPublication` | 文献库 | 发布日期排序 |
| SRA database | `/project/v1/toProject` | NCBI SRA 整合 | 文案有混淆（说的是"功能注释"而非 SRA 描述） |
| EST database | `/estInfo/v1/toEstInfo` | Sanger 测序 EST | 有点过时（NGS 时代 EST 退役） |
| Genome | `/gene/v1/toGenomes` | 4 个基因组浏览 | 应当是基因组下载入口 |
| Genome annotation | `/gene/v1/toGeneAnnotation` | 基因结构注释 | 与 Genome 区分意图不清晰 |
| Marker | `/marker/v1/toMarker` | 分子标记 | SSR、SNP 等 |

**问题诊断**：
- URL 路径带 `/v1/` 暗示了 API 版本概念但不知道是否真公开 API
- 模块边界不清——Gene/Genome/Genome annotation 三个入口职能重叠
- 子项命名不严谨（"Gene famliy" 拼错）

### 4.2 Search 板块

| 入口 | 备注 |
|---|---|
| Gene | 三种 search type：Gene ID / Protein ID / Annotation |
| Marker | 单输入框 |
| Gene network | 共表达网络 — **这是亮点**，植物数据库中较少见 |
| Wickham clones | 例：搜 BD5 → 返回单个克隆详情 |
| Wild germplasms | IRRDB 1981 表型数据 |
| Protocols | 实验方案库 — **这是另一个亮点**，植物数据库基本没有 |

**亮点设计**：
- **Wickham clones 详情页**：组织信息、产地、亲本、抗病、产量等农艺性状——这是 RubberDB 必须吸收的 schema
- **Protocols 库**：这种"知识共享"功能在 TAIR 这种大数据库中反而稀缺，HeveaDB 的橡胶领域社区精神在这里体现

### 4.3 Tools 板块

```
Tools
├── GBrowse        (旧基因组浏览器，2002 年技术)
├── JBrowse        (1.x 版本，HeveaDB 没升级到 JBrowse2)
├── BLAST          (序列比对)
├── BLAT           (快速同源搜索)
├── Proteomics resources    (Mascot? MaxQuant? 不详)
├── Metabolic resources     (KEGG 链接)
├── Synteny viewer          (与近缘物种共线性)
├── Expression visualization (热图)
└── More+...
```

**RubberDB 应吸收的 Tools 设计**：
- **保留 BLAST + BLAT 两个序列比对工具的传统**——研究者习惯
- **Synteny viewer 是核心差异化工具**——但 RubberDB 应做**多物种共线性**（Hevea ↔ TKS ↔ Eucommia ↔ guayule）而不是单物种
- **Expression visualization 不要单独做**，整合到基因详情页里

### 4.4 Submit 板块（HeveaDB 最有创意的设计）

7 种独立投稿入口：

| 类型 | 描述 |
|---|---|
| Dataset | 通用数据集（推测对应 NCBI SRA 风格的元数据 + 链接） |
| Gene family data | 用户策展的基因家族 |
| Marker and polymorphism | SSR / SNP / InDel |
| Metabolic pathways | 通路图 |
| Germplasm | 克隆系或野生材料登记 |
| Protocol | 实验方案 |
| Expression data | 表达矩阵 |

**RubberDB 应吸收**：这种**按数据类型分类的多入口投稿**比"一个通用上传向导"更好——因为每种数据需要的元数据完全不同。RubberDB 当前原型的"6 类型选择"思路是对的。

---

## 5. 技术架构（推断）

HeveaDB 没有公开技术栈文档，但通过 URL 模式和页面行为可以推断：

| 层 | 推测技术 | 证据 |
|---|---|---|
| 前端 | 服务端渲染 + 少量 jQuery（带模板字符串如 `{{introduction.title}}`） | HTML 中暴露了未渲染的 Vue/Angular 风格模板 |
| 框架 | 类 Spring MVC 或 Java + JSP | URL 末尾的 `toXxx` 是经典 Java MVC 命名（method 名首字母大写带 `to` 前缀） |
| 数据库 | MySQL 或 PostgreSQL | 无明确证据，常规推测 |
| 存储 | FTP（外部） | 下载链接指向 `ftp://ftp-xiangjiao.biocloud.net/` |
| 域名/CDN | 与 BMK Cloud 合作 | 镜像在 `hevea.biocloud.net` |
| 工具集成 | GBrowse Perl + JBrowse 1 + BLAST CLI + BLAT | 标准生信工具链 |

**RubberDB 对应判断**：HeveaDB 的架构在 2018-2019 是合理的，但今天起步如果还选这个栈是不明智的。FastAPI + PostgreSQL + React/Next.js + JBrowse2 是 2026 年的合理基线。

---

## 6. 优势分析（What HeveaDB Does Right）

1. **★★★ 种质数据是历史宝藏**：5,049 份巴西野生 + 19,141 份 Wickham 克隆——任何想做 Hevea 群体遗传的工作都绕不开
2. **★★★ Protocols 库**：实验方案共享是植物社区缺失的功能，HeveaDB 抓住了
3. **★★ 多入口投稿**：7 种类型独立流程，元数据要求精准
4. **★★ Gene network / Synteny viewer**：单物种数据库中较深入的工具
5. **★★ IRRDB 挂靠**：背靠国际橡胶组织，社区合法性强
6. **★ 4 个基因组并陈**：用户可对比不同来源的草图——这是橡胶界特有需求（4 个 H. brasiliensis 基因组分别测序于 4 个国家）
7. **★ 中英双语友好**：UI 主要英文，对中国用户和国际用户都开放

---

## 7. 局限分析（What HeveaDB Misses or Does Poorly）

### 7.1 内容局限
- **单物种**：仅 *H. brasiliensis*，不覆盖 TKS、guayule、Eucommia 等替代产胶植物
- **数据陈旧**：自 2019 年后无明显更新；最新基因组版本（2024 nat comms 发表的 T2T 单倍型分辨基因组）未收录
- **无单细胞 / scRNA-seq 数据**：21 世纪 20 年代的关键技术
- **无 GWAS 友好结构**：Wickham 克隆有表型，但没有变异-表型关联浏览器
- **代谢通路只是外链**：没有自营的橡胶生物合成通路图

### 7.2 技术局限
- **JBrowse 1**（已停止开发）而非 JBrowse 2
- **GBrowse + JBrowse 并存**：双重维护成本
- **页面渲染问题**：很多页面在抓取时可见 `{{template}}` 模板未替换字符串
- **Search 不友好**：搜不到时无智能纠错或建议
- **没有公开 API**：URL 含 `/v1/` 但没有 OpenAPI 文档
- **无 RESTful 风格**：URL 都是 `/toGeneSearch` 而不是 `/genes`

### 7.3 UX 局限
- **配色**：使用了对比度低的灰色 + 红色 logo，在科学站点中显得朴素
- **首页信息密度低**：缺少数据统计可视化、最新动态
- **登录系统封闭**：注册流程不明，对外协作姿态低
- **移动端不友好**：viewport 设置存在但 layout 没有真正响应式

### 7.4 运营局限
- **无明显更新节奏**：缺乏 release notes / changelog / 季度更新
- **单一资助来源**（CATAS 内部）：可持续性问题——如果项目经费不再续，维护可能停滞
- **维护团队规模不明**：陈翰博士是主要联系人（hcheng@catas.cn），疑似小团队
- **社区参与度低**：Submit 入口存在但没有体现已收到的投稿数

---

## 8. 关键差距：RubberDB 的差异化机会

```
┌─────────────────── HeveaDB ───────────────────┐
│ ✓ 种质宝库（5K 野生 + 19K Wickham）            │
│ ✓ 4 个 Hevea 基因组并陈                        │
│ ✓ 实验方案库                                   │
│ ✓ 多入口投稿                                   │
│                                                │
│ ✗ 单物种                       ━━━━━━━━━━━━━━━━┓
│ ✗ 仅 H. brasiliensis                          │
│ ✗ 数据停留在 2019                              │
│ ✗ 无现代基因组浏览器                           │
│ ✗ 无 API                                       │
│ ✗ 无单细胞 / 表观                              │
│ ✗ 无 GWAS / 变异-表型工具                      │
│ ✗ 通路仅链接 KEGG                              │
└────────────────────────────────────────────────┘
                                                 ▼
                           RubberDB 的差异化定位
                          ━━━━━━━━━━━━━━━━━━━━━
                          (1) 多物种产胶植物（Hevea + TKS +
                              guayule + Eucommia + 莴苣 + 橡胶榕）
                          (2) 跨物种基因家族 + 通路深度
                          (3) 现代化技术栈（JBrowse2 / FastAPI / 
                              PostgreSQL / Elasticsearch / API）
                          (4) 单细胞 + 表观数据原生支持
                          (5) GWAS 浏览器 / 变异-表型关联
                          (6) 自营橡胶生物合成通路图
                          (7) 协作友好（GitHub workflow / API / SDK）
```

---

## 9. RubberDB 应**借鉴** HeveaDB 的 8 个设计点

按优先级：

1. **★★★ 7-入口分类投稿向导**：Dataset / Gene family / Marker / Pathway / Germplasm / Protocol / Expression — 每类独立元数据模板
2. **★★★ Wickham 克隆数据 schema**：clone name / origin / year / parent / yield / traits / registry — 已部分采用
3. **★★ 实验方案库 (Protocols)**：植物数据库稀缺，社区高需求
4. **★★ Gene network / 共表达浏览器**：单物种已是亮点，跨物种就是差异化
5. **★★ 4 基因组并陈**：RubberDB 应当对每个物种支持多个 assembly 版本对比
6. **★ Synteny viewer**：拓展为多物种共线性
7. **★ 与原始仓库 (NCBI SRA 等) 双向链接**：HeveaDB 是回链上游，RubberDB 应做"双向"——也回链 RubberDB
8. **★ 物种社区挂靠机制**：HeveaDB 挂 IRRDB，RubberDB 可考虑挂 IRRDB + 替代产胶植物联盟

## 10. RubberDB 应**避免**的 HeveaDB 教训

1. **不要陷入单物种思维**：橡胶界 5+ 物种值得平等对待——这是最重要的差异
2. **不要让模块边界模糊**：Gene / Genome / Genome annotation 三入口重复，让用户困惑
3. **不要用 JBrowse 1 / GBrowse**：从 day 1 用 JBrowse 2
4. **不要让模板字符串泄露到 HTML**：服务端渲染时确保模板已替换
5. **不要按"数据类型"组织顶级导航**：按"用户意图"组织（Search / Browse / Analyze / Submit）
6. **不要让 URL 带 `/v1/`**：要么真公开 API，要么用 RESTful 风格
7. **不要让站点停留 5 年不更新**：建立明确的 release cadence（季度发布 + 周更新）
8. **不要忽视移动端**：研究者在会议、田间、家里都会访问

---

## 11. HeveaDB vs TAIR vs RubberDB 三栏对照

| 维度 | HeveaDB (现) | TAIR (现) | RubberDB (目标) |
|---|---|---|---|
| 物种 | 1 | 1 | **6+** |
| 基因组版本 | 4 | 1 (TAIR12) | 多版本 / 物种 |
| 注释基因数 | 30,200 | 26,868 | 多物种合计 ~250K |
| 转录组 | 99 | 大量 | 至少 500 |
| 单细胞 | ✗ | △ | **✓** |
| 表观 | ✗ | △ | **✓** |
| GWAS 浏览器 | ✗ | △ | **✓** |
| 基因组浏览器 | GBrowse + JBrowse 1 | JBrowse 2 | **JBrowse 2** |
| BLAST | ✓ | ✓ | ✓ |
| Bulk Query | ✗ | ✓ | **✓** |
| 共表达 | ✓（基础） | △ | **✓（跨物种）** |
| 通路 | 链接 KEGG | 链接 PMN | **自营橡胶通路 + 链接 KEGG** |
| 系统发育 | ✗ | ✓（PhyloGenes） | **✓（跨物种）** |
| Synteny | ✓（同物种） | ✓（多物种） | **✓（产胶植物专有）** |
| Protocols 库 | ✓ | ✗ | **✓** |
| 表型/Wickham | ✓（19K） | △ | **✓（含 HeveaDB 数据 + 扩展）** |
| API | ✗ | △ | **✓（OpenAPI 3.1）** |
| 投稿向导 | 7 类型 | 通用 | **6-7 类型** |
| 文献库 | ✓ | ✓（53K） | ✓ |
| 主框架 | Java MVC | 微服务 + SPA | **微服务 + SPA** |
| 检索 | DB 查询 | Apache Solr | **Elasticsearch** |
| 数据库 | 推测 MySQL | PostgreSQL | **PostgreSQL 16** |
| 容器化 | ? | ✓ Docker | ✓ Docker |
| 反爬 | ✗ | ✓ AWS WAF | **✓** |
| 资金模式 | 国家拨款 | 用户订阅 | 启动期国家拨款 → 长期订阅 |
| 数据释出 | 公开 | 订阅+滞后公开 | 公开（CC-BY） |
| 移动端 | △ | ✓ | **✓** |
| 文档 | 散落 | Confluence | Notion / GitBook |
| 更新节奏 | 不明 | 周/季 | 季度 + 公告 |
| 团队规模（推测） | 小（< 5 人） | 中（10-15 人） | 起步 3-5 人 |

---

## 12. 关键引用与参考链接

- HeveaDB 站点：http://hevea.catas.cn
- HeveaDB 镜像：http://hevea.biocloud.net
- 数据下载 FTP：ftp://ftp-xiangjiao.biocloud.net/HeveaBase_data/
- 联系：hcheng@catas.cn (Han Cheng, CATAS RRI)
- 主要参考：
  - Cheng H. (2020) HeveaDB: A Hub for Rubber Tree Genetic and Genomic Resources. In: *The Rubber Tree Genome* (Compendium of Plant Genomes), Springer. DOI: 10.1007/978-3-030-42258-5_9
  - Cheng et al. (2019) HeveaDB: a genetic resource database for rubber tree genomic study. *bioRxiv* 708305
- IRRDB：http://www.theirrdb.org/

## 13. 与 RubberDB 的合作建议

1. **数据合作**：直接接入 HeveaDB 的 19,141 Wickham 克隆和 5,049 野生表型作为 RubberDB 的种子数据（需取得 IRRDB 许可）
2. **联合发布**：在 RubberDB v1.0 论文中明确致谢并交叉引用 HeveaDB
3. **保留出处链接**：每条 Hevea 数据都标注 "Source: HeveaDB / IRRDB"
4. **填补而非取代**：HeveaDB 服务于 Hevea 育种社区，RubberDB 服务于多物种橡胶生物学社区——定位不同，无冲突
5. **若 HeveaDB 维护停滞**：RubberDB 可成为 HeveaDB 数据的现代化继承者，但需保留品牌致敬

---

*本文档与 TAIR_Analysis.md 配套阅读。两份分析的对照表（第 11 节）是最实用的设计 cheatsheet。*
