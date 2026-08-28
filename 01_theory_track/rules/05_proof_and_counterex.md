# 证明逻辑与反例排查规则 (Proof Integrity & Counterexamples)

---

## 一、 证明草图 (Proof Sketch) 审查标准

在撰写正式数学证明前，必须对证明骨架进行完整性审计，重点标识以下两类风险标记：

1. **`GAP` 标记**：推导过程中缺失关键连接步骤（如：未经证明直接假设了一阶导数零点就是全局最大值；未验证海森矩阵负定性；未证明序列极限存在）。
2. **`FALSE_RISK` 标记**：步骤可能在某种特殊参数取值下失效（如：分母可能为 0；在边界点导数不存在；概率密度在支撑集边缘发散）。

---

## 二、 核心证明技巧与规范步骤

### 1. 隐函数定理证明单调比较静态
设一阶最优化条件为 $F(a^*, 	heta) = rac{\partial u(a^*, 	heta)}{\partial a} = 0$：
1. **步骤 1**：验证二阶充分条件 $F_a = rac{\partial^2 u}{\partial a^2} < 0$（严格凹性）。
2. **步骤 2**：求关于外生参数 $	heta$ 的偏导数 $F_	heta = rac{\partial^2 u}{\partial a \partial 	heta}$。
3. **步骤 3**：根据隐函数定理：
   $$rac{\partial a^*}{\partial 	heta} = -rac{F_	heta}{F_a} = -rac{rac{\partial^2 u}{\partial a \partial 	heta}}{rac{\partial^2 u}{\partial a^2}}$$
4. **步骤 4**：由于分母 $F_a < 0$，因此符号完全由交叉偏导 $F_	heta$ 决定：$	ext{sgn}\left(rac{\partial a^*}{\partial 	heta}ight) = 	ext{sgn}\left(rac{\partial^2 u}{\partial a \partial 	heta}ight)$。

### 2. Topkis 定理与非光滑比较静态
当目标函数不可微或决策变量为离散变量时：
* 若可行集 $\mathcal{A}$ 是格（Lattice），且目标函数 $u(a, 	heta)$ 满足超模性（Supermodularity，具有递增差分 Increasing Differences），则最优解集合的最大元与最小元关于 $	heta$ 单调非减。

---

## 三、 反例排查压力测试 (Stress-Testing with Counterexamples)

对提出的每个命题，必须尝试构造以下三类反例进行反向爆破：

* **边界反例 (Boundary Counterexample)**：当参数取区间端点（如 $eta = 0$, $eta = 1$, 成本 $c = 0$, 概率 $p \in \{0, 1\}$）时，命题是否仍然自洽？
* **退化反例 (Degenerate Case)**：当参与人偏好退化为线性（风险中性）或方差为 0 时，解是否产生多重性或崩溃？
* **非单调反例 (Non-monotone Distributions)**：当外生分布不满足单调风险率（MLRP）或单峰分布时，比较静态结论是否被推翻？
