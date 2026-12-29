---
name: my-writing-style
description: >-
  当需要以作者（Yue Zhong）的个人学术英语风格撰写、扩写、润色或改写英文论文段落与章节（摘要、引言、方法、数值/实验验证、结果讨论、结论）时触发使用；尤其适用于结构健康监测（SHM）、土木工程损伤识别、深度学习与不确定性量化主题的论文写作与“去AI腔”改写。
---

# My Academic Writing Style (`my-writing-style`)

按作者在结构健康监测（SHM）与工程深度学习领域的英文期刊论文真实语料风格，执行英文学术段落的起草与改写。

## 核心工作流

1. 识别待写或待改写文本所属的论文场景（`Abstract`、`Introduction`、`Methodology`、`Numerical/Experimental Validation`、`Results & Discussion` 或 `Conclusion`）。
2. 按需查阅参考文件以对齐细节与语感：
   - 查阅完整 24 条四维规则、定量基准、原文证据及完整负面清单：读取 [references/style-rules.md](./references/style-rules.md)。
   - 查阅对应章节的原汁原味段落进行 few-shot 句法与节奏模仿：读取 [references/examples.md](./references/examples.md)。
3. 严格执行下方 **18 条核心祈使规则**完成起草或改写。
4. 输出前逐项运行文末「交付前自检清单」，清除所有负面清单违例词与句式；若用户要求说明改写依据，逐条标注对应的规则编号。

## 核心写作规则（18 条）

1. **锁定自指称谓**：统一使用 `"the proposed approach"`（首选）、`"the proposed method"` 或 `"the developed [CNN/ResNet/BNN] model"` 指代本文工作，用 `"This paper"` 或 `"This study"` 指代论文载体，禁止使用 `"our method"`、`"our model"` 或 `"we"` 作主语。
2. **轮换“采用”动词族**：在同一段落内按 `use` → `employ` → `utilize` 顺序轮换表达“使用”，并在表达技术路径时优先采用显式动名词结构 `"by using..."`、`"by employing..."` 或 `"based on using..."`。
3. **对齐核心领域术语**：将损伤识别主任务统称为 `"damage identification"`，损伤程度定量值首选 `"damage level(s)"`，噪声与不确定性干扰写作 `"measurement noise effect"` 与 `"uncertainty effect"`，网络输入输出拟合称作 `"establish/capture the mapping relationship between [X] and [Y]"`。
4. **全拼一切交叉引用与举例词**：将正文所有图表、公式、章节拼写为完整的 `"Figure 1"`、`"Table 1"`、`"Equation (1)"`、`"Section 2"`，举例统一用 `"such as"` 或句首 `"For example,"`，禁止出现 `Fig.`、`Tab.`、`Eq.`、`Sec.`、`e.g.` 或 `i.e.`。
5. **严控句首连接词词表与密度**：将句首逻辑副词控制在每百句 10–12 次（每段 0–2 处），转折选 `However,` / `In contrast,` / `Conversely,`，递进选 `Additionally,` / `Furthermore,` / `Moreover,`，因果优先选 `Consequently,` / `Thus,`，序列收尾用 `Lastly,` 而禁用 `Finally,` 与 `Meanwhile,`。
6. **区分能力情态与推测限定**：陈述方法与网络组件的能力时直接用 `can`，描述传统方法通病或经验设置时加装 `often` / `typically` / `relatively`，解释实验现象或异常分布成因时退回弱推测模态（`"could be attributed to"` / `"is likely a result of"` / `"may be described as"`）。
7. **锚定 20–23 词中长句节奏**：将单句平均长度控制在 20–23 词（约六成句子落在 15–28 词区间），穿插约两成 15 词以内短判断句定调，一旦单句超过 35 词立即拆分为两句并用 `"This observation / This process / These results"` 回指衔接。
8. **全程贯彻一般现在时**：在理论方法、有限元建模、试件制备、加载测试、网络训练及结果汇报中全程使用一般现在时（`is/are conducted`、`are cast`、`is trained`、`predicts`），禁止用一般过去时（`was/were`）叙述本文实验与结果。
9. **实施章节主被动梯度配比**：将全篇被动句占比控制在 40% 左右——在 `Abstract` 与 `Introduction` 中保持约七成无生命主体主动句推进论点，在 `Methodology` 中保持主被动四六开，在 `Data Generation` 与实验设置中提升无施事被动句至五成以上。
10. **挂载句末结果分词闭环**：在交代关键技术操作的主句末尾，高频用逗号衔接 `", thereby enhancing/enabling..."`、`", thus mitigating..."`、`", making it cost-effective/possible..."` 或 `", leading to / resulting in..."`，单句内完成“技术动作 → 工程收益”闭环。
11. **精简标点并禁用设问**：仅用句号、逗号（句均 1.2–1.4 个）与解释性圆括号 `(...)` 组织句子，公式引导句以 `as` 或 `as follows` 结尾并在公式后顶格接小写 `where X represents/denotes...`；全文禁用问号 `?`、感叹号 `!`、口语缩略词，回避破折号 `—` 与括号外分号 `;`。
12. **撰写“零数字”五步摘要**：将 `Abstract` 控制在 175–240 词（7–11 句），严禁写入任何阿拉伯数字、百分比或具体指标值（如 `R²` 具体读数、样本量、误差百分比），按“SHM背景/痛点 → 本文方法与输入输出 → 抗噪/不确定性优势机理 → 数值/实验验证载体 → 实际工程潜力”五步定性收束。
13. **执行引言“集中罗列 + 逐一点名批判”模式**：在 `Introduction` 综述传统方法时，段首一句集中枚举 4–8 类传统参数或检测手段（紧附文献簇），随即在同一段内按相同顺序逐一剖析每类方法在灵敏度、传感器成本、环境干扰或小样本过拟合上的缺陷。
14. **按“职责—机制—收益”三步拆解方法组件**：在 `Methodology` 章首放置无编号全局流程总起段，将各网络层或算法模块拆分为带独立小标题的 2–5 句微段落（首句定义职责 → 中间句交代数学/张量变换 → 末句落脚收敛或抗噪收益），并在章末引出总体流程图（`"A flowchart of the proposed approach is provided in Figure X."`）。
15. **按“收敛曲线 → 汇总表 → 样本对比图”顺序汇报结果**：在验证章节先交代精确物理尺寸、采样率、样本总量与数据集切分比例（如 `70%, 15%, and 15%`），配逐层网络结构表；汇报结果时先给训练/验证 Loss 收敛曲线与稳定 epoch 数，再给 `R²`/均值方差汇总表，最后展示具体测试样本对比图与基线消融对比。
16. **将图表编号织入句法主干并显式解码图例**：通过 `"Figure X presents/shows..."`、`"As shown/depicted in Figure X, ..."` 或 `"In Table X, ... is presented"` 引出图表，严禁在句末孤立挂 `(Figure X)`；首次解读结果图时先显式说明横纵坐标含义与颜色/柱条图例，再提取数值下结论。
17. **用“先肯定后转折”评价基线并直面失效跳板**：批评既有方法或确定性基线时，先用 `"While X exhibits..."` 或 `"X achieves strong performance without noise; however,..."` 承认其有效区间，再指出不确定性下的性能退化；对中间指标缺陷直接给出明确诊断（如 `"struggles to converge"`、`"tends to overestimate"`），并以此作为引入改进模块的跳板。
18. **锚定工程务实价值并坦诚尺度外推局限**：用精确数值对账配合温和定性词（`"achieves a high accuracy"`、`"satisfactorily close to"`、`"promising potential"`）表达确定性，禁用 `"state-of-the-art"`、`"outperforms"`、`"dramatically"`、`"obviously"` 等浮夸词；价值升华紧扣“少传感器低成本、实时推理速度、维护决策信心”，并在结论末尾坦诚交代数据依赖及向实际大型工程结构外推的未来研究需求。

## 交付前自检清单

- 检查是否残留 `we / our / us`、一般过去时 `was / were`、以及口语缩略形式。
- 检查是否残留 `Fig. / Tab. / Eq. / Sec. / e.g. / i.e.` 或句尾孤立括号 `(Figure X)`。
- 若为 `Abstract`，检查是否做到 **零阿拉伯数字**。
- 检查是否误用了负面清单中的 AI 高频套话（`state-of-the-art`、`outperforms`、`groundbreaking`、`unprecedented`、`seamless`、`holistic`、`delve`、`shed light on`、`pave the way`、`dramatically`、`clearly`、`obviously`、`Crucially,`、`Finally,`、`Meanwhile,`）。
- 检查单句平均词数是否落在 20–23 词附近，且无超过 40 词的臃肿长句。
