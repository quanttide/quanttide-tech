# 量潮科技第二大脑

量潮科技第二大脑是量潮的组织知识系统：开源工作档案（data/）与知识库（docs/）作为单一事实源，产品应用（apps/）承载业务与治理，实验室（examples/）承载探索。

## 产品研发方法论

本仓库使用**数据驱动的产品研发**方法，核心为档案数据闭环：

```
工作档案 → 数据建模 → 半结构化契约 → 各端独立开发 → 新数据回流档案
```

方法定义在 `docs/handbook/qtcloud/product.md`（意图 → 流程 → 验收 三段论）。

- **工作档案是单一事实源**——档案库是业务数据和知识的权威来源
- **半结构化数据作为契约**——JSON/YAML 格式的资产定义作为各端开发的接口契约
- **增量回写**——开发过程中产生的结构化新数据回写档案库，形成数据循环

## 内容库分工

```
data/journal（实录）→ data/insight（洞察提炼）→ docs/essay（成品叙事）
```

单向流动，各层独立成立。essay 不二次沉淀到 insight——文章是洞察的成品形态，写完即终点，不再回灌。

## 特殊文件

| 文件 | 用途 |
|------|------|
| `AGENTS.md` | AI Agent 工作规则 |
| `CONTRIBUTING.md` | 贡献指南、维护流程与 SKILL 维护 |
| `CHANGELOG.md` | 版本变更记录 |
| `index.md` | MyST 站点首页——全书前言，按记忆模型给出全书读法 |

## 子模块

主仓库只挂当前活跃开发的产品与知识资产；产品仓库独立开发与发布（各自走 CI 与 qtcloud-devops 发布流程），不依赖主仓库聚合。

### 产品应用（apps）

apps 按职能分工：qtcloud 围绕 execute / connect 等职能（执行与连接，价值在触发），qtadmin 围绕 journal / profile 等范畴与资产做指标与验收展示（记录与状态，价值在积累）。范畴与资产住 `data/` 数据层，禁止移入任何 app。

| 子模块 | 路径 | 说明 |
|--------|------|------|
| qtadmin | `apps/qtadmin/` | 对内监控面板——数据指标与验收状态，围绕 journal / profile 等资产只读展示 |
| qtclass | `apps/qtclass/` | 量潮课堂——学习平台 |
| qtcloud | `apps/qtcloud/` | 量潮云——职能执行仓（execute / connect：发布流水线、数据连接与推送） |
| qtconsult | `apps/qtconsult/` | 量潮咨询——企业咨询业务 |
| qtdata | `apps/qtdata/` | 量潮数据——数据服务 |
| qttech | `apps/qttech/` | 量潮科技前端（官网，代码按 `src/<scope>` 组织，当前 scope：site） |
| qtweb | `apps/qtweb/` | 量潮开源社区（quanttide.com 门户） |

以下产品仓库已取消子模块挂载，独立维护：

- 量潮媒体中心 qtmedia：`https://github.com/quanttide/qtmedia`
- 量潮众包 qtcrowd：`https://github.com/quanttide/qtcrowd`
- 量潮招聘 qtrecurit：`https://github.com/quanttide/qtrecurit`

### 档案库（data）

| 子模块 | 路径 | 说明 |
|--------|------|------|
| archive | `data/archive/` | 工作归档——历史数据与文档归档 |
| brochure | `data/brochure/` | 企业宣传册——面向客户与潜在客户的业务介绍 |
| context | `data/context/` | 上下文 |
| history | `data/history/` | 品牌故事 |
| insight | `data/insight/` | 工作洞察——实践提炼的洞察 |
| intention | `data/intention/` | 愿景——「我们要什么、为什么」 |
| journal | `data/journal/` | 工作日志——业务实录 |
| library | `data/library/` | 图书馆——公开资料参考源 |
| profile | `data/profile/` | 工作简介——业务数据与资产定义档案 |
| report | `data/report/` | 工作报告——运营报告 |
| roadmap | `data/roadmap/` | 工作蓝图——产品路线图 |

### 知识库（docs）

| 子模块 | 路径 | 说明 |
|--------|------|------|
| bylaw | `docs/bylaw/` | 工作章程——治理规范性文件 |
| essay | `docs/essay/` | 论文——成品叙事 |
| gallery | `docs/gallery/` | 工作案例 |
| handbook | `docs/handbook/` | 工作手册——企业经营各方面文档 |
| specification | `docs/specification/` | 工程标准——流程、文档格式、工具规范 |
| tutorial | `docs/tutorial/` | 工作教程 |

### 标准库（packages）

| 子模块 | 路径 | 说明 |
|--------|------|------|
| quanttide-tech-toolkit | `packages/quanttide-tech-toolkit/` | 量潮技术标准库——跨业务、跨领域流程整合 |

以下标准库仓库已退役，取消子模块挂载，本地目录已清空：

- 项目管理标准库 quanttide-project-toolkit：`https://github.com/quanttide/quanttide-project-toolkit`

### 实验室（examples）

| 子模块 | 路径 | 说明 |
|--------|------|------|
| quanttide-tech-lab | `examples/quanttide-tech-lab/` | 公司实验室——实验与探索 |

## 初始化

```bash
git submodule update --init --recursive
```
