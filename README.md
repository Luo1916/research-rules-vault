# 经济学理论建模与实证计量规则库 (Research Rules Vault)

> **面向未来的经济学与经管社科研究轻量化知识库**  
> 彻底剥离复杂的工作流引擎与日志审计，保留最核心的**理论建模规范**、**经典理论模型库**、**前沿实证计量准则**与**高能 AI 提示词**。

---

## 目录索引 (Master Navigation)

### 📚 01. 理论建模路径 (Theory Track)
* **核心规则手册 (`01_theory_track/rules/`)**：
  * [01. 动态规划与贝尔曼方程构造规则](01_theory_track/rules/01_bellman_dynamic_opt.md)（状态/控制变量、马尔可夫性、收缩映射定理、包络定理与 Euler 方程、横截条件、TVC）
  * [02. 理论模型原语与形式化结构规范](01_theory_track/rules/02_model_primitives.md)（时序、信息、偏好、均衡概念选择树、福利基准）
  * [03. 假设审计与理论严谨性检验手册](01_theory_track/rules/03_assumption_audit.md)（假设四问法、必要性测试、隐藏假设排查）
  * [04. 命题设计与理论贡献提炼体系](01_theory_track/rules/04_propositions_design.md)（6大命题类型：存在性/唯一性/比较静态/福利/机制/边界）
  * [05. 证明逻辑与反例排查规则](01_theory_track/rules/05_proof_and_counterex.md)（隐函数定理、Topkis 单调比较静态、GAP/FALSE_RISK 审计）
  * [06. 经验现象向理论机制映射指南](01_theory_track/rules/06_empirical_theory_map.md)（Empirical Puzzle 转化、比较静态转化为计量检验）
* **AI 提示词模板 (`01_theory_track/prompts/`)**：
  * [贝尔曼方程构建专家 Prompt](01_theory_track/prompts/prompt_bellman_formulation.md)
  * [模型原语形式化构建器 Prompt](01_theory_track/prompts/prompt_primitives_builder.md)
  * [理论假设审稿人 Referee Prompt](01_theory_track/prompts/prompt_assumption_referee.md)
  * [全类别理论命题生成器 Prompt](01_theory_track/prompts/prompt_proposition_generator.md)
* **经典理论模型库参照 (`01_theory_track/model_library/` 共 44 个典范模型)**：
  * **宏观与动态**: 贝尔曼动态优化、OLG 生命周期、空间动态一般均衡、一般均衡基础
  * **博弈论与信息经济学**: 委托代理、逆向选择、道德风险、信号传递、信息甄别、机制设计、贝叶斯说服/信息披露、理性忽视、信息获取成本、社会学习与信息级联、政治经济学集体选择
  * **劳动力与人力资本**: Becker 人力资本、Ben-Porath 模型、Cunha-Heckman 技能形成技术、自动化替代与创造、定向技术变迁 SBTC、早期童年投资、教育信贷约束、代际传递、职业选择与比较优势、Roy 模型、技能动态互补性、Acemoglu-Restrepo 任务模型
  * **国际贸易与空间**: 李嘉图比较优势、赫克歇尔-俄林模型、Krugman 新贸易理论、Melitz 异质性企业模型、China Shock 贸易-劳动力动态
  * **产业组织与竞争**: 寡头竞争、价格歧视、进入阻碍、双边市场与平台经济、Hotelling 产品差异化
  * **微观决策与匹配**: 消费者选择理论、间接效用与支出最小化、离散选择随机效用、搜寻模型、匹配模型

---

### 📊 02. 实证计量路径 (Empirical Track)
* **计量建模规则与检验手册 (`02_empirical_track/rules/`)**：
  * [01. 双重差分法 (DID) 与事件研究法规则手册](02_empirical_track/rules/01_did_and_event_study.md)（平行趋势假定、SUTVA、TWFE 负权重偏差、错期 CSDID、标准误聚类层级）
  * [02. 双重/去偏机器学习 (DDML) 规则手册](02_empirical_track/rules/02_double_machine_learning.md)（部分线性模型 PLM、内曼正交化、K 折交叉拟合、pystacked 集成）
  * [03. 面板高维固定效应 (FE / reghdfe) 规则手册](02_empirical_track/rules/03_fixed_effects_reghdfe.md)（组内变异、单例剔除、坏控制防范）
  * [04. 工具变量法 (IV / 2SLS) 检验与论证规则手册](02_empirical_track/rules/04_instrumental_variables.md)（排他性约束论证、弱工具变量 Effective F 检验、LATE 解释）
  * [05. 生存分析与 Cox 比例风险模型规则手册](02_empirical_track/rules/05_survival_and_cox.md)（stset 设定、Schoenfeld 残差 PH 假定检验、风险比 HR 解释）
  * [06. 因果识别边界与反幻觉准则](02_empirical_track/rules/06_causal_identification.md)（因果声明边界、稳健性检验清单）
* **AI 提示词模板 (`02_empirical_track/prompts/`)**：
  * [DID 识别策略与规范设计 Prompt](02_empirical_track/prompts/prompt_did_spec_design.md)
  * [实证稳健性检验防御设计 Prompt](02_empirical_track/prompts/prompt_robustness_designer.md)
  * [实证计量审稿人 Referee Prompt](02_empirical_track/prompts/prompt_empirical_referee.md)
* **纯净代码模板与范例 (`02_empirical_track/code_templates/` & `empirical_examples/`)**：
  * `did-analysis-template.do`：标准 TWFE 与 Callaway-Sant'Anna CSDID 分析脚本
  * `ddml-analysis-template.do`：基于 DDML 的部分线性模型估计脚本
  * `staggered_did_simulation/`：错期 DID 完整模拟与事件研究图出图范例
  * `cox_hazard_ratio_simulation/`：Cox 比例风险生存分析与曲线导出范例
  * `mroz_tutorial/`：经典女性劳动供给与 OLS/IV/Logit 教学范例
