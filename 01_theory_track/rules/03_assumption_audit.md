# 假设审计与理论严谨性检验手册 (Assumption Audit Rules)

理论文章最容易被 Referee 质疑的三大陷阱：
1. **假设洗白 (Assumption Laundering)**：用模糊的经济学术语包装极其严苛的数学限制；
2. **假设堆叠 (Assumption Stacking)**：同时施加过多强假设，导致结论由假设直接推导而出（Trivial/Circular）；
3. **假设伪装 (Assumption Dressing)**：声称假设具有现实经济意义，实则纯粹为了数学技术上的可微/内点解。

---

## 一、 假设审计四问法 (The 4-Question Audit Protocol)

对模型中提出的每一条假设 $A_k$，必须依次回答以下四个问题：

### Q1. 必要性测试 (Necessity Test)
* 该假设对核心命题是**绝对必要**（Necessary），还是**大概率必要**，抑或**可被弱化/非必要**（Dispensable）？
* *判据*：如果去掉该假设，结论是完全颠覆、变为多重解，还是仅仅失去了闭式解（Closed-form Solution）？若仅为闭式解所需，应标注为“技术性简化”。

### Q2. 经济学动机 vs 纯数学便利 (Economic Motivation vs Convenience)
* **Strong Motivation**：在现实经济活动中有明确对应（如资本边际报酬递减 $f''(k) < 0$）；
* **Technical Only**：纯粹为了数学证明（如成本函数三次可微、特定分布函数族的单调风险率性质 MLRP）；
* **Circular / Trivial**：假设直接内生了结论（例如直接假设“高质量企业拥有更低的发债成本”来证明“发债能作为质量信号”）。**必须坚决杜绝循环假设！**

### Q3. 文献标准度 (Literature Standard)
* **Standard**：领域内通用基准（如期望效用理论、CRRA 效用）；
* **Non-standard**：非标准假设，需在引言或模型部分提供额外的经验或实验证据支撑。

### Q4. 松弛行为分析 (Relaxation Behavior)
* 当假设从 $A_k$ 松弛到更一般的条件时，模型的比较静态性质是否具有结构鲁棒性（Structural Robustness）？

---

## 二、 隐性假设排查清单 (Hidden Assumptions Checklist)

在审阅模型时，必须重点核查是否存在以下“隐形假设”：

* [ ] **平局规则 (Tie-breaking Rules)**：当参与人获得相同的期望收益时，默认选择接受还是拒绝？（通常假设无差异时选择委托人偏好的行动，需声明此假设无实质扭曲）。
* [ ] **非均衡路径信念 (Off-equilibrium Path Beliefs)**：在 PBE 中，发生概率为 0 的行动后，信念是如何设定的？是否依赖了极其特殊的信念支撑？（是否需要 Cho-Kreps 直观准则 Intuitive Criterion 筛选？）。
* [ ] **效用有界性 (Bounded Payoffs)**：在跨期期望效用中，是否隐性假设了效用积分收敛？
* [ ] **内点解假定 (Interior Solution Assumption)**：求导等于 0 是否隐含了角点解（Corner Solution）不出现的假设？是否存在参数区间使得约束条件绑定？
* [ ] **存在性与唯一性假定**：是否直接跳过了均衡存在性证明，而直接计算比较静态导数？
