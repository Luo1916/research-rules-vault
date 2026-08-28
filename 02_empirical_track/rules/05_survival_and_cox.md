# 实证计量：生存分析与 Cox 比例风险模型规则手册

生存分析（Survival Analysis / Event-History Analysis）用于处理“发生某一事件所经历的时间”（Time-to-Event）以及数据中的“右删失（Right-Censoring）”问题。

---

## 一、 数据结构与 stset 设定规则

在 Stata 中进行生存分析，必须先进行数据宣告：
```stata
stset study_time, failure(event_dummy == 1) enter(entry_time) id(person_id)
```
* 必须核查：
  * `study_time`：持续时间/随访时间；
  * `failure`：事件发生指示变量（1=发生，0=删失）；
  * `enter`：进入观察队列的时间（防止左截断 Left-Truncation 偏误）。

---

## 二、 Cox 比例风险模型 (Cox Proportional Hazards Model)

风险率函数（Hazard Function）：
$$h(t \mid X) = h_0(t) \exp(eta_1 X_1 + \dots + eta_k X_k)$$
* **风险比 (Hazard Ratio, HR)**：$HR = \exp(eta)$。
  * $HR > 1$：自变量增加导致事件发生风险加速（生存时间缩短）；
  * $HR < 1$：保护性因素，风险降低。

---

## 三、 比例风险假定 (PH Assumption) 检验铁律

Cox 模型的半参数优势建立在**比例风险假定**上（协变量的效应不随时间变化）：
1. **Schoenfeld 残差检验**：
   * 运行 `estat phtest, detail`；
   * 若 $p < 0.05$，说明该变量违反比例风险假定！
2. **违反 PH 假定后的补救方案**：
   * 分层 Cox 模型（Stratified Cox）：对违反假定的离散变量使用 `strata(var)`；
   * 时变协变量（Time-Varying Covariates, TVC）：引入时间交互项 $X 	imes \ln(t)$。
