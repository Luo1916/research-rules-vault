# 实证计量：工具变量法 (IV / 2SLS) 检验与论证规则手册

当存在未观测遗漏变量、双向因果或测量误差导致内生性（$\text{Cov}(X, \varepsilon) \ne 0$）时，需寻找有效工具变量 $Z$。

---

## 一、 工具变量三大核心假定

1. **相关性（Relevance）**：$\text{Cov}(Z, X) \ne 0$（一阶条件强相关）。
2. **外生性 / 独立性（Exogeneity）**：$Z$ 如同随机分配，与潜在扰动项无关 $\text{Cov}(Z, \varepsilon) = 0$。
3. **排他性约束（Exclusion Restriction）**：$Z$ **只能**通过自变量 $X$ 间接影响因变量 $Y$，不存在任何其他直接作用路径。
   * *注意*：排他性约束**无法通过统计检验直接证明**，必须提供详尽的制度背景、经济逻辑和排除竞争性假说的经验证据！

---

## 二、 弱工具变量检验（Weak Instrument Diagnostics）

* **传统经验法则**：第一阶段回归中，工具变量的 $F$ 统计量必须大于 10（$F > 10$）。
* **现代检验标准**：
  * 在异方差或聚类标准误下，传统 $F$ 统计量失效，必须报告 **Montiel Olea & Pflueger (2013) 有效 F 统计量 (Effective F-statistic)** 或 Kleibergen-Paap rk Wald F 统计量；
  * 若面临潜在弱工具变量，必须报告 **Anderson-Rubin (AR) 置信区间**（对弱工具变量完全稳健）。

---

## 三、 LATE 的经济学含义解释

在异质性处理效应下，IV 估计出的不是总体平均效应（ATE），而是**局部平均处理效应 (Local Average Treatment Effect, LATE)**：即仅针对受到工具变量诱导而改变行为的“遵从者”（Compliers）的因果效应。
