# 实证严谨性铁律：因果识别边界与反幻觉准则 (Causal Identification Rules)

---

## 一、 因果声明与证据链对齐准则 (No Overclaiming)

* **严禁因果断言越界**：
  * 仅使用控制变量的 OLS 回归 $ightarrow$ 必须表述为“**条件相关性**（Conditional Association / Correlation）”；
  * 具有清晰外生冲击或严格 DID/IV/RDD 设计 $ightarrow$ 才能表述为“**因果效应**（Causal Effect / Impact）”；
  * 中介效应未进行因果中介识别设计时 $ightarrow$ 不得断言“排他性传导机制”。

---

## 二、 稳健性检验必备清单 (Robustness Battery)

一篇规范的实证研究必须按序完成以下稳健性检验：

1. **安慰剂检验 (Placebo Tests)**：虚构处理组或虚构政策时间；
2. **样本敏感性检验**：缩尾/截断极端值（1% Winsorization）、剔除特殊核心城市/极端行业；
3. **替代测度检验**：替换被解释变量与核心自变量的度量口径；
4. **控制竞争性政策/并发冲击**：在回归中加入同时期其他重大政策的交互项；
5. **模型形式稳健性**：线性 vs 非线性模型（如 Logit/Poisson），高维 FE vs 交互 FE。
