# 实证计量：双重/去偏机器学习 (Double/Debiased ML - DDML) 规则手册

双重机器学习（DDML, Chernozhukov et al., 2018）将高维机器学习算法（Random Forest, Lasso, XGBoost, 神经网络）与因果推断结合，解决高维控制变量下的“遗漏变量偏差”与“正则化过拟合偏差”。

---

## 一、 为什么不能直接将 ML 预测值放入 OLS 回归？

* **正则化偏误 (Regularization Bias)**：机器学习通过惩罚项（如 Lasso L1 范数）压缩系数以优化预测，导致控制变量估计产生偏误，进而污染核心处理效应系数 $	heta_0$。
* **维数灾难与非根号 N 一致性**：直接代入 ML 预测值，估计量收敛速度慢于 $\sqrt{N}$，标准误失效。

---

## 二、 DDML 的两大核心支柱 (The Two Pillars of DDML)

### 1. 内曼正交化 (Neyman Orthogonality)
考虑部分线性模型（Partial Linear Model, PLM）：
$$Y = D\theta_0 + g_0(X) + U, \quad \mathbb{E}[U \mid D, X] = 0$$
$$D = m_0(X) + V, \quad \mathbb{E}[V \mid X] = 0$$
* **Frisch-Waugh-Lovell 残差化思想**：
  1. 用 ML 学习器估计 $\hat{l}(X) = \mathbb{E}[Y \mid X]$，得到结果残差 $\tilde{Y} = Y - \hat{l}(X)$；
  2. 用 ML 学习器估计 $\hat{m}(X) = \mathbb{E}[D \mid X]$（倾向得分/处理倾向），得到处理残差 $\tilde{D} = D - \hat{m}(X)$；
  3. 用残差对残差做 OLS 回归：
     $$\hat{\theta}_0 = \left( \frac{1}{N}\sum_{i} \tilde{D}_i \tilde{D}_i \right)^{-1} \frac{1}{N}\sum_{i} \tilde{D}_i \tilde{Y}_i$$
* **正交性质**：估计误差对扰动一阶不敏感，二阶误差满足 $\sqrt{N}$ 渐近正态分布！

### 2. 样本交叉拟合 (K-Fold Cross-Fitting)
* 为防止学习器过拟合引起的内生相关性：
  1. 将全样本随机分为 $K$ 折（通常 $K=5$）；
  2. 用除第 $k$ 折以外的 $K-1$ 折样本训练 ML 学习器 $\hat{l}^{(-k)}$ 与 $\hat{m}^{(-k)}$；
  3. 在第 $k$ 折样本上计算残差 $\tilde{Y}_k$ 与 $\tilde{D}_k$；
  4. 轮换各折后合并残差求解。

---

## 三、 Stata 实操与学习器配置指南

1. **学习器选择规则**：
   * 基础基准：`rlasso`（严谨 Lasso，适合稀疏线性特征）；
   * 非线性基准：`randomforest` / `xgboost`；
   * 最佳实践：`pystacked`（通过 Stata-Python 接口做 Stacking 集成学习，自动加权分配最佳学习器）。
2. **命令范式**：
   ```stata
   * 初始化 DDML
   ddml init crossfit, kfolds(5) reps(5)
   ddml model create, by(model1) type(plm) y($Y) d($D)
   
   * 分别添加 Y 和 D 的高维特征学习器
   ddml add learner y: pystacked, type(regress) method(rf gradboost)
   ddml add learner d: pystacked, type(regress) method(rf gradboost)
   
   * 交叉估计与报告
   ddml crossfit
   ddml estimate
   ```
