# 实证计量：双重差分法 (DID) 与事件研究法规则手册

双重差分法（Difference-in-Differences, DID）是应用微观计量中最常用的因果识别工具。随着近年轻量级面板计量理论的发展，传统双向固定效应（TWFE）的局限性被广泛揭示。本手册整理了现代 DID 建模必须满足的识别条件、诊断检验与前沿估计规范。

---

## 一、 核心识别假设 (Core Identification Assumptions)

### 1. 平行趋势假设 (Parallel Trends Assumption) —— *生命线！*
* **定义**：在反事实状态下（即若没有接受处理），处理组与对照组的结果变量时间趋势应当保持一致：
  $$\mathbb{E}[Y_{i,t}(0) - Y_{i,s}(0) \mid D_i=1] = \mathbb{E}[Y_{i,t}(0) - Y_{i,s}(0) \mid D_i=0], \quad \forall t > s$$
* **检验规则**：
  * **事前平行趋势检验（Pre-trends Test）**：构建事件研究法（Event Study），检验处理发生前所有期联立系数是否在统计上不显著异于 0（$p > 0.1$）；
  * **安慰剂检验（Placebo Test）**：人为将政策发生时间提前若干期，回归系数应不显著；
  * **注意**：事前平行趋势成立是必要条件而非充分条件，仍需在定性上论证政策发生时没有其他并发冲击（Concurrent Shocks）。

### 2. 个体处理稳定性假定 (SUTVA: Stable Unit Treatment Value Assumption)
* **无溢出效应（No Spillover）**：个体 $i$ 接受处理不会影响个体 $j$ 的潜在结果。
  * *检验*：若存在地理、市场竞争或社交网络溢出，需采用空间断点、剔除邻近对照组或显式估计溢出效应。
* **处理版本唯一性（No Hidden Variations of Treatment）**：政策对各处理个体的干预具有一致的定义。

### 3. 无预期效应 (No Anticipation)
* 在政策正式实施前，微观个体无法精准预知并提前改变自身行为（$\beta_{lead} = 0$）。

---

## 二、 传统 TWFE 的缺陷与错期 DID (Staggered DID) 规则

在处理时间不一致（错期实施 / Staggered Adoption）且处理效应存在异质性（随时间演化或随个体变动）时，经典 OLS/TWFE：
$$Y_{it} = \alpha_i + \lambda_t + \beta^{TWFE} D_{it} + \varepsilon_{it}$$
会退化为不同组别两两比较的加权平均（Goodman-Bacon 分解）。其中，**早期处理组会作为晚期处理组的对照组，产生“负权重”（Negative Weights），导致估计系数符号翻转！**

### 错期 DID 估计量推荐阶梯：
1. **Callaway & Sant'Anna (2021, CS-DID)**：
   * 估计组别-时间平均处理效应 $ATT(g, t)$；
   * 严格仅使用“从不处理组 (Never-treated)”或“尚未处理组 (Not-yet-treated)”作为纯净对照组；
   * Stata 命令：`csdid Y X, ivar(id) time(year) gvar(first_treat) method(dripw)`。
2. **Sun & Abraham (2021)** / **Borusyak, Jaravel & Spiess (2024, Imputation DID)**：
   * 适合事件研究法加权聚合。

---

## 三、 标准误聚类 (Standard Error Clustering) 铁律

* **聚类层级规则**：标准误必须在**处理政策分配的层级（Level of Treatment Assignment）**进行聚类。
  * 若政策在省份层面出台，微观数据为企业/个人，标准误必须聚类到**省份**层面，不可仅聚类到企业！
* **少群聚类问题（Few Clusters Problem）**：
  * 若聚类群数 $G < 30 \sim 50$，标准误可能严重向下偏误（假阳性过高）。此时必须使用 **Wild Cluster Bootstrap**（Stata 命令 `boottest`）修正 $p$ 值。

---

## 四、 事件研究图导出标准

* 事件研究图必须包含：基期（通常设定为 $t = -1$ 期，其系数与标准误归一化为 0）；
* 绘制 95% 置信区间；
* 事前至少 3~5 期（检验平行趋势），事后观察动态收敛或持续特征；
* 图形风格：纯白背景、微弱水平参考线、明确的零参考线与政策断点线。
