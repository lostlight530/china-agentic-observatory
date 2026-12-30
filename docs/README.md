# Presentation Layer / 展示层

## Recorded-state parsing / 记录状态解析

Daily discovery accepts canonical local dated Markdown links in both tables and bullet checkpoints; directory links, external URLs and prose dates do not count. Monthly checkpoint headings and both heading/bullet hypothesis formats are supported. Link presence is discovery evidence, not original Native execution credit.

Weekly state is read from explicit recorded headings or state fields, including `Weekly FINAL` and `W48 FINAL`; the reader does not infer closure from today's date. The first explicit current state takes precedence over retained later-in-file historical checkpoints. An unrecognized hypothesis state is `UNVERIFIED`, never an invented `OPEN` state. Policy, standard and implementation states remain owned by their original sources, not this parser.

页面只投影原文明确记录的状态，不因日期、页面读取成功或缺省标签推断政策实施或周报闭合

本目录是 `china-agentic-observatory` 的**只读 Web 投影层**

它不创建第二套研究数据库，也不拥有 Daily、Weekly、Monthly、Source Registry、Watchlist、C1–C8、precise-object lifecycle、证据类别或 correction 状态

## Projection contract

本仓 authority 保持：

```text
current merged main + current observatory contract
> source registry / precise-object schema / maturity rules
> watchlist + canonical Weekly
> latest Daily + relevant history
> current official Chinese primary sources
> reliable supplement
> historical reports
> this presentation layer
```

前端可以投影最新 repository-native observation date、owning Weekly/Monthly 当前状态、最新 Daily pack 的 C1–C8 bounded handoff、开放 Watchlist、Source Registry 已收录对象与 Twin Observatory 同层比较入口，并把每个投影表面链接回仓库源文件

前端不得从 current-state page 反推未记录 transition time，不得把 drafting/review/approved/published/in-force 合并成一个状态，不得从对象标题推断条款级语义、implementation、conformance 或 adoption，不得对 China/Global 排名，不得写回研究表面，也不得把渲染或抓取成功当作 scientific validity / formal mapping

任何 canonical source 无法读取时，界面显示 `UNAVAILABLE`，不补造状态

## Implementation

站点使用无依赖静态 HTML/CSS/JavaScript；启动时分别解析主仓与对照仓的公开 `main` HEAD，HEAD 读取失败时可使用该仓配置的固定 fallback revision 并明确标注；每仓 canonical Markdown 读取固定于各自解析出的 SHA，两仓不必处于同一时点或修订

单仓 context 需要 integrated Daily 与 Source Registry；Weekly、Monthly、Watchlist 或主仓分面文件无法读取时保留各自 unavailable 状态，对照仓不可读取不妨碍可读取的主仓 context；HEAD 复查最短间隔为 15 分钟，发现新版本仅提示，不跨 revision 热替换当前投影；[现有解析测试](../tests/projection-parser.test.cjs) 覆盖 fallback 标签、Watchlist 失败和主仓 Daily 失败，不证明外部平台实时可用

本展示层不要求新增仓库自定义 GitHub Actions workflow；若使用 GitHub Pages，预期 publishing source 为 `main` + `/docs`；Pages Settings 属于发布配置，与研究 truth 分离

## Display bounds / 展示容量

The timeline shows at most the 14 latest date links from the discovered monthly index, not a cross-month history or a count of completed executions. The Watchlist shows at most 12 matching OPEN or STRENGTHENED table rows and excludes rows marked CLOSED. The Source Registry search matches text in parsed rows and displays at most 40 matches; the remaining matches are not evidence gaps. Follow the linked canonical sources for the complete records; these display limits are not research inclusion criteria.

## Accessibility

使用原生 HTML landmarks / table semantics、可见键盘 focus、系统 light/dark preference 与 `prefers-reduced-motion`；证据和 lifecycle 状态同时保留文本标签，不依赖颜色单独传达含义

## Visual identity

视觉语言不继承旧 Welcome Portal 的 Google 配色，也不模仿 AI 厂商产品页；界面语法来自本项目自身：precise object、institutional level、lifecycle state、observation date、source lineage、uncertainty 与 reconciliation

## Navigation

[Canonical repository navigation / 仓库导航](NAVIGATION.md) provides a finite map of current authority, observation surfaces, and historical boundaries without creating a second research database.
