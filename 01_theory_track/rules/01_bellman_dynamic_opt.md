# 宏观与动态建模：贝尔曼方程与动态规划规则手册 (Bellman & Dynamic Optimization Rules)

在经济学理论建模（宏观经济学、动态契约、劳动力搜寻、资本积累与生命周期模型）中，构造贝尔曼方程（Bellman Equation）必须满足严格的数学与经济学逻辑。本手册总结了构造、求解与检验动态规划模型时必须遵循的核心规则。

---

## 一、 核心原语界定规则

在写出任何形式的贝尔曼方程之前，必须明确定义以下 5 个基础原语：

### 1. 状态变量（State Variables, $s_t \in \mathcal{S}$）
* **规则 1.1（充分统计量原则）**：状态变量必须包含决定当期可行决策集、当期收益以及未来状态概率分布的**所有必要历史信息**。
* **规则 1.2（外生与内生区分）**：
  * **内生状态变量**：由行为人自身决策演化而来（如财富 $w_t$、资本存量 $k_t$、人力资本 $h_t$）。
  * **外生状态变量**：由外部随机过程驱动（如生产率冲击 $z_t$、宏观经济状态）。
* **规则 1.3（马尔可夫性检验）**：状态转移必须满足一阶马尔可夫性质，即：
  $$\mathbb{P}(s_{t+1} \mid s_t, a_t, s_{t-1}, a_{t-1}, \dots) = \mathbb{P}(s_{t+1} \mid s_t, a_t)$$
  若存在多期滞后依赖（如习惯形成、AR(2) 冲击），必须通过**扩充状态空间**（State Space Augmentation）将滞后项转化为新的状态变量。

### 2. 控制/决策变量（Control/Action Variables, $a_t \in \mathcal{A}(s_t)$）
* **规则 2.1（可行集界定）**：决策变量必须处于可行集 $\mathcal{A}(s_t)$ 内。可行集通常受预算约束、非负约束或借贷约束限制（如 $c_t \ge 0$, $a_{t+1} \ge -\underline{b}$）。
* **规则 2.2（时序对齐）**：决策变量 $a_t$ 必须在当期状态 $s_t$（及当期可观测冲击）实现后做出。

### 3. 状态转移方程（Transition Law）
* 显式写出状态演化方程：
  $$s_{t+1} = f(s_t, a_t, \varepsilon_{t+1})$$
  其中 $\varepsilon_{t+1}$ 为独立同分布（或马尔可夫演化）的随机冲击。

### 4. 当期收益函数（Period Payoff / Flow Utility, $u(s_t, a_t)$）
* 必须明确单期效用/利润函数的凹凸性、单调性与连续性（如 $u_c > 0$, $u_{cc} < 0$，满足 Inada 条件 $\lim_{c \to 0} u'(c) = \infty$）。

### 5. 折现因子（Discount Factor）
* 离散时间：$\beta \in (0, 1)$；连续时间：主观折现率 $\rho > 0$ 或 $r > 0$。

---

## 二、 贝尔曼方程的构造规范

### 1. 离散时间标准形式
$$V(s) = \max_{a \in \mathcal{A}(s)} \left\{ u(s, a) + \beta \mathbb{E}_{\varepsilon'} \left[ V(f(s, a, \varepsilon')) \mid s, a \right] \right\}$$
* **最优化策略函数（Policy Function）**：
  $$\sigma^*(s) = \arg\max_{a \in \mathcal{A}(s)} \left\{ u(s, a) + \beta \mathbb{E} [V(f(s, a, \varepsilon'))] \right\}$$

### 2. 连续时间 HJB 方程（Hamilton-Jacobi-Bellman）
若状态变量 $s_t$ 遵循漂移-扩散过程 $ds_t = \mu(s_t, a_t)dt + \sigma(s_t, a_t)dW_t$，则 HJB 形式为：
$$\rho V(s) = \max_{a \in \mathcal{A}(s)} \left\{ u(s, a) + V'(s)\mu(s, a) + \frac{1}{2}V''(s)\sigma^2(s, a) \right\}$$

---

## 三、 数学求解与性质验证铁律

### 1. 收缩映射定理（Contraction Mapping Theorem）检验
贝尔曼算子 $T: \mathcal{B}(\mathcal{S}) \to \mathcal{B}(\mathcal{S})$ 定义为：
$$(TV)(s) = \max_{a \in \mathcal{A}(s)} \{ u(s, a) + \beta \mathbb{E}[V(s')] \}$$
* **布莱克韦尔充分条件（Blackwell's Sufficient Conditions）**：
  1. **单调性（Monotonicity）**：若 $V_1(s) \le V_2(s), \forall s$，则 $(TV_1)(s) \le (TV_2)(s)$。
  2. **折现性（Discounting）**：存在常数 $\beta \in (0, 1)$，使得对于任意常数 $c \ge 0$，有 $T(V + c)(s) \le (TV)(s) + \beta c$。
* **结论**：若满足 Blackwell 条件，$T$ 是模为 $\beta$ 的收缩映射，存在唯一的连续有界不动点 $V^*(s)$，且从任意初始猜测值 $V_0$ 出发，值函数迭代（Value Function Iteration, VFI）必然收敛。

### 2. 包络定理与欧拉方程（Envelope Theorem & Euler Equations）
* **Benveniste-Scheinkman 定理**：在内点解且 $u(s, a)$ 与 $f(s, a)$ 连续可微凹函数前提下，值函数 $V^*(s)$ 连续可微，且其导数等于：
  $$V'(s) = u_s(s, \sigma^*(s)) + \beta \mathbb{E} \left[ V'(s') f_s(s, \sigma^*(s), \varepsilon') \right]$$
* **欧拉方程（跨期一阶最优条件）**：
  结合当期决策的一阶条件 $u_a(s, a) + \beta \mathbb{E}[V'(s') f_a] = 0$ 与包络定理，消去 $V'(s')$，推导纯由状态与控制变量构成的欧拉方程：
  $$u_c(c_t) = \beta (1 + r_{t+1}) \mathbb{E}_t [u_c(c_{t+1})]$$

### 3. 横截条件（Transversality Condition, TVC）
在无穷期动态规划中，欧拉方程仅是一阶必要条件，**必须补充横截条件**以排除庞氏骗局（Ponzi Schemes）和过度积累路径：
$$\lim_{T \to \infty} \beta^T \mathbb{E}_0 \left[ V'(s_T) \cdot s_T \right] = 0 \quad \text{或} \quad \lim_{T \to \infty} \beta^T \mathbb{E}_0 \left[ u_c(c_T) k_T \right] = 0$$

---

## 四、 常见建模陷阱与自查清单 (Pitfalls Checklist)

* [ ] **陷阱 1：混淆 Value Function 与 Policy Function**
  * $V(s)$ 是状态到**最大化期望效用值**（标量）的映射；$\sigma^*(s)$ 是状态到**最优行动**的映射。
* [ ] **陷阱 2：无界收益（Unbounded Payoffs）未做权重规范**
  * 若效用函数为对数效用 $u(c)=\ln c$ 或 CRRA 效用，当 $c \to 0$ 时效用趋于 $-\infty$。此时标准有界收缩映射不适用，必须在赋范加权空间（Weighted Banach Space）中证明存在性，或施加内点界限。
* [ ] **陷阱 3：非凸性（Non-convexity）导致的局部极值**
  * 若生产技术或效用函数存在固定成本、离散跳跃或规模报酬递增，目标函数非凹，一阶条件（Euler 方程）不充分，需采用全局数值求解（如网格搜索、动态规划迭代），不可直接使用一阶差分法。
* [ ] **陷阱 4：状态空间遗漏前瞻预期**
  * 若未来政策或价格受总量子系统影响，微观个体的状态空间必须加入宏观总状态及其信念分布（如 Krusell-Smith 算法框架）。
