# 写作风格完整规则集（Distilled Writing Style Rules）

本规则集基于作者（Yue Zhong）4 篇英文学术论文原稿的全量正文语料蒸馏而成，所有统计指标与规则证据均直接提取自以下 4 篇手稿（剔除标题、单位、关键词、独立图表题注、致谢与参考文献列表后）：

| 编号 | 原稿文件名 | 论文标题 | 正文段落数 | 正文句数 | 正文词数 | 平均句长 | 被动句占比 |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **MS1** | `ZhongYue1[0309].docx` | *Structural Damage Identification Using Phase Space Matrix with Convolutional Neural Networks* | 61 | 320 | 7,374 | 22.9 词 | 40.3% |
| **MS2** | `ZhongYue2[0803].docx` | *A Non-probabilistic Method for Uncertainties Consideration in Phase Space Matrix-Based CNN* | 68 | 370 | 7,401 | 19.9 词 | 44.6% |
| **MS3** | `ZhongYue3[20260209].docx` | *Probabilistic Quantification of Cracks in Fiber Reinforced Concrete Beams by using Bayesian Neural Networks* | 40 | 222 | 4,856 | 21.9 词 | 38.3% |
| **MS4** | `ZhongYue4[250609].docx` | *Quantifying Uncertainty in Structural Damage Identification Using Bayesian Convolutional Neural Networks* | 65 | 255 | 5,595 | 21.9 词 | 42.0% |
| **合计 / 总体** | **4 篇手稿** | — | **234 段** | **1,167 句** | **25,226 词** | **21.5 词**（中位数 20.0，IQR 15–26） | **41.6%**（486/1,167） |

### 核心语料定量统计基线

- **句长分布（`N = 1,167` 句）**：均值 **21.5 词**，中位数 **20.0 词**，标准差 **8.5 词**，四分位距（IQR）**15–26 词**。其中 `<15 词` 短句占 **19.7%**（230 句），`15–28 词` 中等句占 **61.4%**（716 句），`29–40 词` 复合句占 **16.4%**（191 句），`>40 词` 超长句仅占 **2.6%**（30 句）。
- **分章节句长与被动语态梯度**：
  - `Abstract`（36 句）：均长 **23.7 词**，被动句占比 **27.8%**（阿拉伯数字出现次数：**0 次**）；
  - `Introduction`（199 句）：均长 **24.1 词**，被动句占比 **27.1%**；
  - `Methodology`（461 句）：均长 **20.8 词**，被动句占比 **39.9%**；
  - `Numerical / Experimental Validation & Results`（363 句）：均长 **20.7 词**，被动句占比 **51.2%**；
  - `Conclusions`（46 句）：均长 **22.4 词**，被动句占比 **37.0%**。
- **时态分布**：在 `Methodology` 与 `Validation/Results` 共 824 句中，含一般现在时系动词 `is/are` 的句子达 **456 句（55.3%）**，含过去时 `was/were` 的句子仅 **1 句（0.12%）**；全语料 1,167 句中 `was/were` 合计仅 **3 次（0.26%）**。
- **句首主语/状语结构分布（`N = 1,167` 句）**：直接技术名词短语主语占 **56.2%**（656 句）；前置介词/分词/从句状语框架占 **20.9%**（244 句）；句首连接副词+逗号占 **9.0%**（105 句）+ 多词过渡短语+逗号占 **1.8%**（21 句）；研究载体/所提方法主语（`This paper / The proposed approach`）占 **4.2%**（49 句）；图表/章节主语（`Figure X / Table X / Section X`）占 **3.6%**（42 句）；目的不定式前置（`To V...,`）占 **3.2%**（37 句）；形式主语 `It is/can...` 占 **1.0%**（12 句）；存现句 `There is/are...` 占 **0.2%**（2 句）；第一人称 `We/Our/I` 句首占 **0.0%**（0 句）。
- **标点密度**：逗号共 1,493 个（句均 **1.28 个**）；非文献解释性圆括号 **200 处**（每百句 17.1 处）；括号外分号仅 **9 处**；冒号 **24 处**；破折号仅 **3 处**；问号 **0 处**；感叹号 **0 处**。

---

## 维度一：用词习惯（高频词 / 术语偏好 / 限定语与连接词密度）

### L01. 锁定第三人称自指称谓（`"the proposed approach"` 为核心），彻底去第一人称所有格
- **属性标签**：`[个人特有]` | **置信度**：**极高**（4/4 篇全覆盖；`"the proposed approach/method/methodology"` 合计 **92 次，3.65/千词**；`"the developed..."` **11 次**；而 `"our method/approach"` 为 **0 次**，全文 `we` 仅 2 次、`our` 仅 3 次）
- **可执行指令**：指代本文所提方法时，默认首选 `"the proposed approach"`（69 次，占比 75%），同一段落需避免重复时轮换 `"the proposed method"`（18 次）或具体模型指代 `"the developed CNN/ResNet/BNNs model"`（11 次）。指代本文载体时交替使用 `"This paper"`（11 次）与 `"This study"`（13 次；偶用 `"In this article"` 3 次）。严禁使用 `"our method"`、`"our proposed model"` 或 `"we propose"`。
- **原文证据**：
  1. `"Second, the proposed approach only requires a few sensor measurements to identify structural damage, making it cost-effective and practical for real-world applications. The effectiveness and performance of the proposed approach are investigated through numerical simulations..."` — **MS1 (`ZhongYue1[0309].docx`, Abstract)**
  2. `"This paper proposes a non-probabilistic approach to consider uncertainty effect by using phase space matrix as input for CNN."` — **MS2 (`ZhongYue2[0803].docx`, Section 1 Introduction)**
  3. `"This indicates that the developed BNNs effectively handle uncertain data, and produce probabilistic prediction output, where traditional neural networks can only provide deterministic outputs."` — **MS3 (`ZhongYue3[20260209].docx`, Section 4 Conclusions)**

### L02. “使用/采用”高频动词按 `use → employ → utilize` 三级轮换，并保留显式动名词路径结构 `"by using / based on employing"`
- **属性标签**：`[个人特有]` | **置信度**：**高**（4/4 篇全覆盖；`use` 族 **137 次 [5.43/千词]**、`employ` 族 **66 次 [2.62/千词]**、`utilize` 族 **30 次 [1.19/千词]**、`adopt` 族 **6 次**；显式 `"by using"` **11 次**、`"based on"` **44 次**、`"employing/utilizing"` **27 次**）
- **可执行指令**：在同一段落内连续表达“使用某信号、网络层、损失函数或评价指标”时，依次轮换 `use`、`employ` 与 `utilize`（辅以少量 `adopt`），不使用生僻替身（如 `harness` 0 次）。表达手段路径时，习惯保留完整的介词+动名词复合形式 `"by using..."`、`"by employing..."`、`"based on using/employing..."`，无需刻意压缩为单介词 `via`。
- **原文证据**：
  1. `"This paper proposes a structural damage identification approach based on using phase space matrix and CNN. Using acceleration responses as source data, the phase space matrix is obtained and then employed as CNN input to predict structural damage location and severity."` — **MS1 (`ZhongYue1[0309].docx`, Section 5 Conclusions)**
  2. `"This study presents a non-probabilistic method to identify structural damage, by employing phase space matrix as CNN input to consider uncertainties."` — **MS2 (`ZhongYue2[0803].docx`, Section 2 Methodology)**
  3. `"In this paper, a damage identification approach based on employing phase space and Bayesian CNN is proposed."` — **MS4 (`ZhongYue4[250609].docx`, Section 4 Conclusion)**

### L03. 核心领域术语采用固定复合词组（`"damage identification"`、`"damage level"`、`"uncertainty/noise effect"`、`"mapping relationship"`）
- **属性标签**：`[个人特有]` | **置信度**：**高**（4/4 篇稳定复现：`damage identification` **68 次** vs `damage detection` **20 次**；`damage level` **55 次** vs `damage severity` **7 次** / `damage extent` **2 次**；`uncertainty/noise effect` **14 次**；`mapping relationship` **5 次**）
- **可执行指令**：
  1. 统称结构损伤诊断任务时优先写 `"structural damage identification"`（仅在泛指裂纹检出或早期定性报警时写 `"crack/damage detection"`）；
  2. 定量损伤输出指标优先写 `"damage level(s)"`，偶用 `"damage severity"` 作同义替换；
  3. 描述不确定性或测量噪声对识别造成的影响时，固定挂载单数名词 `"effect"`，写作 `"uncertainty effect"` 或 `"measurement noise effect"`，并将误差源拆分为 `"measurement noise"` 与 `"finite element modelling/modeling uncertainty"`；
  4. 描述神经网络拟合输入特征与输出指标关系时，固定表述为 `"establish/build/learn the mapping relationship between [Input] and [Output]"` 或 `"capture the relationship between [Input] and [Output]"`；
  5. 对照组模型统称为 `"traditional CNN"` / `"plain CNN"` / `"standard CNN"` 或 `"deterministic network"`。
- **原文证据**：
  1. `"Motivated by the advantages of deep learning techniques, such as CNNs, to handle a large amount of testing data and a strong capability of phase space techniques against measurement noise and uncertainty effect in SHM, this paper proposes a structural damage identification approach..."` — **MS1 (`ZhongYue1[0309].docx`, Section 1 Introduction)**
  2. `"This training allows the model to establish mapping relationship between the features of the input matrix and the associated damage severities."` — **MS2 (`ZhongYue2[0803].docx`, Section 2.2)**
  3. `"To correlate FCR and COD of concrete specimen while accounting for data uncertainty, this study employs BNNs to develop the mapping relationship between FCR and COD by considering uncertainty effect."` — **MS3 (`ZhongYue3[20260209].docx`, Section 2.2 Uncertainties Modeling)**

### L04. 交叉引用实体与举例引导词一律使用完整英文拼写，严禁缩写
- **属性标签**：`[领域通用]` | **置信度**：**极高**（4/4 篇 100% 一致：`Figure` **73 次** vs `Fig.` **0 次**；`Table` **37 次** vs `Tab.` **0 次**；`Equation (` **19 次** vs `Eq.` **0 次**；`Section` **24 次** vs `Sec.` **0 次**；`such as` **34 次** + `For example,` **5 次** vs `e.g.` **0 次**、`i.e.` **1 次**）
- **可执行指令**：正文中所有图、表、公式、章节交叉引用必须首字母大写并拼写完整：`Figure 1`（子图写作 `Figure 3(c)` 或 `Figures 9(a) - (f)`）、`Table 2`、`Equation (3)`、`Section 2.1`。列举实例时句内统一用 `", such as A, B, and C"`，整句举例统一用 `"For example, ..."`，禁止写出 `Fig.`、`Eq.`、`Sec.`、`e.g.`。
- **原文证据**：
  1. `"The phase space matrix can be obtained by Equation (2). Employing m = 1 and T = 5 as a representative example, as illustrated in Figure 1, a signal X with 10 data points is reconstructed..."` — **MS1 (`ZhongYue1[0309].docx`, Section 2.1)**
  2. `"Based on the diagram, for a structural element k, once its four unique values under different interval bounds are acquired, the PoDE value can be derived following the guidance provided in Figure 4 and based on Equation (3)."` — **MS2 (`ZhongYue2[0803].docx`, Section 2.4)**
  3. `"These parameters may include factors such as natural frequencies, mode shapes, damping ratios, and stiffness properties..."` — **MS1 (`ZhongYue1[0309].docx`, Section 1 Introduction)**

### L05. 句首逻辑连接副词维持 10.8% 适中密度，并严格限定在专属过渡词表内
- **属性标签**：`[领域通用]` | **置信度**：**高**（4/4 篇全覆盖；句首过渡词共 **126 句，占总句数 10.8%，约 5.00/千词**）
- **可执行指令**：每段使用 0–2 个句首逻辑连接副词（后接逗号），避免句句皆挂连接词。严格从作者高频词表中选词：
  - **转折与对比**：`However,`（18 次）、`In contrast,`（5 次）、`Conversely,`（5 次）、`On the other hand,`（4 次）；
  - **递进与补充**：`Additionally,`（14 次）、`Furthermore,`（10 次）、`Moreover,`（6 次）；
  - **因果推论**：优先用 `Consequently,`（13 次）与 `Thus,`（4 次）（`Therefore,` 全语料仅 2 次）；
  - **流程时序与分点枚举**：流程步骤用 `Initially,`（4 次）→ `Subsequently,`（8 次）；多点原因/优势枚举用 `Firstly, ... Secondly, ... Thirdly/Lastly, ...`（或 `First, ... Second, ...`），最后一点固定用 `Lastly,`（3 次），**不用 `Finally,`（0 次）和 `Meanwhile,`（0 次）**。
- **原文证据**：
  1. `"Initially, a reconstruction process is conducted on time domain signals in order to derive the phase space matrix. Subsequently, the matrix is utilized as the input for a CNN architecture..."` — **MS1 (`ZhongYue1[0309].docx`, Section 2 Methodology)**
  2. `"However, with the introduction of noise and uncertainty into the data, the R2 value decreases significantly. In Scenarios 3 and 4, the R2 values are 0.966 and 0.970, respectively. In contrast, the developed CNN model by using phase space matrix as input maintains a robust performance..."` — **MS1 (`ZhongYue1[0309].docx`, Section 3.4)**
  3. `"Initially, datasets without uncertainty are employed to train the deterministic network... Subsequently, the performance of the deterministic network is evaluated... Lastly, the proposed approach is deployed for structural damage identification..."` — **MS2 (`ZhongYue2[0803].docx`, Section 4.1)**

### L06. 能力陈述高频使用 `can`（5.03/千词），传统方法局限与经验陈述叠加频率/可能性弱限定词
- **属性标签**：`[个人特有]` | **置信度**：**高**（4/4 篇全覆盖：`can` **127 次 [5.03/千词]**；弱情态 `may` **18 次**、`could` **16 次**、`might` **5 次**、`tend to` **3 次**；频率/程度限定词 `often` **13 次**、`typically` **9 次**、`relatively` **7 次**、`generally/usually` **6 次**；强绝对化副词 `obviously/clearly/undoubtedly` **0 次**）
- **可执行指令**：描述数学定理、本文模型及网络层具备的客观能力时，使用情态动词 `can`（如 `"CNNs can automatically learn..."`、`"the phase space matrix can be obtained"`）。评价传统方法缺陷或工程常规做法时，必须加上 `often`、`typically`、`relatively` 或弱情态 `may / could / might` 以避免武断全称判断（如 `"often struggles to converge"`、`"may be limited in practical applications"`、`"typically assumed to follow a normal distribution"`）。除描述定理硬性数学前提外不使用 `must`（全文仅 2 次）。
- **原文证据**：
  1. `"Additionally, acquiring and analyzing higher-order mode shapes can be complex and labor-intensive, which might impact the efficacy and cost-effectiveness of structural health monitoring systems."` — **MS2 (`ZhongYue2[0803].docx`, Section 1 Introduction)**
  2. `"In dealing with complex structures and multiple components, standard CNN often struggles to converge effectively."` — **MS2 (`ZhongYue2[0803].docx`, Section 2.3)**
  3. `"Typically, to represent the uncertainty of these parameters, prior distributions are assigned to them... neuron parameters are determined by a distribution, typically assumed to follow a normal distribution with mean μ and variance σ2."` — **MS3 (`ZhongYue3[20260209].docx`, Section 2.3)**

---

## 维度二：句法特征（句长分布、主被动比例、主语与标点习惯）

### S01. 句长锚定 20–23 词中长句区间（15–28 词占 61.4%），超 35 词长句强制拆分为“`This + 名词`”接续句
- **属性标签**：`[个人特有]` | **置信度**：**极高**（4/4 篇高度稳定：四篇句长均值分别为 **22.9、19.9、21.9、21.9 词**，总均值 **21.5 词**，中位数 **20.0 词**，`>40 词` 长句仅占 **2.6%**）
- **可执行指令**：将段落平均句长控制在 **20–23 词**。以 **15–28 词**的单层复合句作为主力句型（占 60% 以上），每段搭配 1–2 个 **8–14 词**的短促陈述句交代参数设定或核心判断（如 `"The sampling rate is set as 1000 Hz."`、`"The choice of m is equally crucial."`）。严禁堆砌多层从句造出 40 词以上巨型句；当句意较长时，在 25 词左右句号断句，下一句以 `"This process / This observation / This approach / These datasets + 动词"` 承接。
- **原文证据**：
  1. `"The data acquisition is set at a sampling rate of 1000 Hz."`（12 词短句）+ `"For the single-element damage case, damage is simulated as a progressive reduction in element stiffness, increasing from 0% to 30% in increments of 0.05%. This process generates a total of 16520 damage samples along with four undamaged samples."`（24 词 + 14 词回指句） — **MS1 (`ZhongYue1[0309].docx`, Section 4.1)**
  2. `"In a traditional convolutional layer, the weights are deterministic. This means that once these weights are learned, they are fixed and certain. However, in a Bayesian convolutional layer, weights are treated as random variables following specific probability distributions."`（10 词 + 13 词 + 18 词） — **MS4 (`ZhongYue4[250609].docx`, Section 2.4)**

### S02. 全文（含数值仿真、试件制作、加载测试与结果分析）一以贯之采用一般现在时
- **属性标签**：`[个人特有]` | **置信度**：**极高**（4/4 篇一致：在 `Methodology` 与 `Validation/Results` 共 824 句中，`is/are` 句占 **55.3%**，而 `was/were` 句仅占 **0.12%**；MS3 与 MS4 全文 `was/were` 均为 **0 次**）
- **可执行指令**：打破工程论文在实验与结果部分切换过去时的常规写法，**从摘要、方法直到有限元建模、混凝土试件浇筑养护、传感器安装、加载测试、网络训练及实验结果汇报，全程统一使用一般现在时**（如 `"are cast"`、`"is placed"`、`"is conducted"`、`"are recorded"`、`"achieves"`、`"predicts"`）。仅在极少数回顾某历史指标最初由前人提出（或综述某篇具体文献动作）时允许用一般过去时。
- **原文证据**：
  1. `"After demolding, the concrete specimens are placed in a standard curing room for 28 days. Upon completion of the curing process, conductive tape is attached to the bottom of the beam... A four-point bending test is conducted using an electro-hydraulic servo system, as shown in Figure 5(b), with a loading rate of 0.2mm/min."` — **MS3 (`ZhongYue3[20260209].docx`, Section 3.2 Data Generation)**
  2. `"The network is trained for a total of 200 epochs with a consistent learning rate of 0.0001. Figure 20 displays the training and validation curves, demonstrating that the training processes is stabilized around reaching to 170 epochs."` — **MS2 (`ZhongYue2[0803].docx`, Section 4.3)**
  3. `"In the single damage case, the true damage is introduced at the 12th element, with a damage level of 12.5%. The model successfully predicts the accurate location and outputs a damage level prediction of 13.47%..."` — **MS1 (`ZhongYue1[0309].docx`, Section 4.3)**

### S03. 按章节功能实施“主被动语态梯度调节”（引言主动占七成 → 方法四六开 → 实验设置被动过半）
- **属性标签**：`[领域通用]` | **置信度**：**极高**（4/4 篇总体被动句占比 **41.6%** [区间 38.3%–44.6%]；跨章节呈现清晰的 **27.1% → 39.9% → 51.2%** 梯度）
- **可执行指令**：不要全篇机械套用被动语态或全篇主动语态，必须随章节切换语态配比：
  - **摘要与引言（被动占 ~27%，主动占 ~73%）**：以无生命技术概念、现有方法或本文载体作主语写主动句（`"Traditional methods... suffer from limitations"`、`"CNNs can automatically learn..."`）；
  - **方法章节（被动占 ~40%）**：信号变换、公式定义与参数赋值用无施事被动句（`"is reconstructed"`, `"is employed"`, `"is defined as"`），网络模块作用与优势分析用主动句（`"ResNet overcomes this challenge"`, `"ReLU introduces non-linearity"`）；
  - **数值/实验设置与数据生成（被动占 ~51%）**：实验操作、传感器布设、噪声注入与样本划分以无施事被动句为主（`"Dynamic analysis is performed..."`, `"Gaussian noise of 30 dB is added..."`, `"The dataset is randomly divided into..."`），省略人为施事者 `"by the authors"`。
- **原文证据**：
  1. `"CNNs can automatically learn and extract relevant features from input data, such as sensor signals or images, without the need for manual feature extraction."`（引言主动句） — **MS1 (`ZhongYue1[0309].docx`, Section 1)**
  2. `"Dynamic analysis is conducted using the baseline finite element model to generate datasets... Excitation is implemented as a horizontal half-sine wave, specified by Equation (18). To simulate a random pulse, the amplitude parameter A is randomly assigned values ranging from 0.5 to 1, and forces are applied randomly to all eight nodes."`（数据生成连续被动句） — **MS4 (`ZhongYue4[250609].docx`, Section 3.2)**

### S04. 主语严格限定为“无生命技术实体/图表载体”，每 4 句穿插 1 个前置介词/分词/不定式状语框
- **属性标签**：`[个人特有]` | **置信度**：**极高**（4/4 篇一致：第一人称句首 **0.0%**；技术名词短语主语 **56.2%** + 研究/图表实体主语 **7.8%**；前置状语/目的不定式框架占 **24.1%** [281/1,167 句]；形式主语 `It is...` 仅占 **1.0%**，存现句 `There is/are...` 仅占 **0.2%**）
- **可执行指令**：主语只允许选用具体物理/算法名词（`"The phase space matrix"`, `"The pooling layer"`, `"The R² values"`）、论文与方法自指（`"This paper"`, `"The proposed approach"`）或图表编号（`"Figure 8"`, `"Table 3"`）。为避免句句皆以 `"The..."` 开头导致单调，每 4–5 句安排 1 句采用前置状语框架开篇：
  - 手段分词/介词前置：`"By transforming/optimizing..., "`、`"Using/Employing..., "`；
  - 目的不定式前置：`"To validate/address/demonstrate..., "`（简洁 `To V` 出现 34 次，远多于 `In order to V` 的 3 次）；
  - 依据与条件前置：`"According to..., "`、`"Based on..., "`、`"Given (that)..., "`、`"Following..., "`。
  尽量少用空洞的 `"There are..."` 存现句（全文仅 2 次）和 `"It is..."` 形式主语句（仅在强调关键归一化或观测结论时偶用 `"It is worth noting that..."` / `"It is evident that..."`）。
- **原文证据**：
  1. `"By optimizing the ELBO, an effective approximation of the posterior distribution is achieved, facilitating a balance between the model's adherence to the data and its intrinsic complexity. This optimization of the ELBO represents the core objective in variational inference within Bayesian deep learning."` — **MS4 (`ZhongYue4[250609].docx`, Section 2.2)**
  2. `"To verify the effectiveness of the proposed approach, loading tests are conducted on concrete specimens with various admixtures."` — **MS3 (`ZhongYue3[20260209].docx`, Section 3)**
  3. `"Given the variation in sensor locations between single and multiple damage cases, separate neural networks are trained to validate the proposed approach."` — **MS1 (`ZhongYue1[0309].docx`, Section 4.1)**

### S05. 句末高频挂载 `", thereby V-ing"` / `", making it..."` / `", leading to..."` 结果状语分词，单句完成因果闭环
- **属性标签**：`[个人特有]` | **置信度**：**高**（4/4 篇全覆盖；句末逗号+结果分词结构共出现 **77 次，占总句数 6.6%，3.05/千词**，其中 `, thereby V-ing` 14 次、`, making...` 12 次、`, resulting in...` 8 次、`, leading to...` 6 次、`, thus V-ing` 6 次、`, indicating/demonstrating...` 9 次）
- **可执行指令**：阐述某项技术设计、参数变换或实验指标时，在主句陈述完客观动作/数值后，直接用逗号接现在分词结果状语（`, thereby enhancing/enabling/reducing...`、`, making it cost-effective/applicable...`、`, leading to / resulting in...`、`, demonstrating the robustness of...`），在同一句末尾直接落脚工程意义或推理结论，避免拆出零碎的 `"And this can improve..."`。
- **原文证据**：
  1. `"Due to its use of local connections and shared weights, CNNs maintain a deep network architecture while significantly reducing the number of network parameters, thereby enhancing the model's generalization capabilities (Wang et al., 2020)."` — **MS1 (`ZhongYue1[0309].docx`, Section 1)**
  2. `"Unlike probabilistic methods, this approach does not rely on specific probability distributions but considers the upper and lower bounds of uncertainties, making it highly applicable to real-world applications."` — **MS2 (`ZhongYue2[0803].docx`, Abstract)**
  3. `"Throughout the training phase, specifically during the backpropagation process, the network parameters are trained through adjustments to the means and variances, thereby reflecting learned insights from the data."` — **MS4 (`ZhongYue4[250609].docx`, Section 2.3)**

### S06. 标点体系极简（仅依赖句号、逗号与圆括号），回避破折号与分号，零问号零感叹号
- **属性标签**：`[个人特有]` | **置信度**：**极高**（4/4 篇一致：问号 **0 次**、感叹号 **0 次**、破折号 **3 次**、括号外分号 **9 次** vs 圆括号补充说明 **200 次**、句均逗号 **1.28 个**）
- **可执行指令**：
  1. 插入补充解释、缩写定义、参数范围、张量维度（如 `[14 × 331 × 9]` 或 `(16, 1024)`）或次要反例时，一律使用**圆括号 `(...)`**，不使用双破折号 `— ... —`；
  2. 两个完整独立分句之间直接用**句号 `.`** 断开，不使用分号 `;` 拼接长句；
  3. 严禁使用修辞性设问句（`?`）或感叹号（`!`）；
  4. 引出独立公式时，引导句常以 `"is defined as"`、`"can be represented as"`、`"is structured as follows"` 结束（末尾不强加冒号，直接换行置入公式），公式下方紧接小写无缩进 `"where X represents/denotes..., and Y is..."`。
- **原文证据**：
  1. `"Aleatoric uncertainty quantifies the inherent noise in observations. This type of uncertainty is pervasive in data collection (such as sensor noise) and does not diminish with an increase in data."` — **MS3 (`ZhongYue3[20260209].docx`, Section 2.2)**
  2. `"Given that this study only requires establishing a mapping relationship between FCR and COD, this relatively simple task can be accomplished with a more straightforward network architecture (as opposed to employing more complex learning models such as convolutional neural networks or recurrent neural networks, which could lead to overfitting [46])."` — **MS3 (`ZhongYue3[20260209].docx`, Section 2.4)**
  3. `"Through the process of time-delay embedding, a m×n-dimensional phase space reconstruction matrix is obtained, which is structured as follows [Equation] where m represents the embedding dimension, and t denotes the time delay."` — **MS4 (`ZhongYue4[250609].docx`, Section 2.1)**

---

## 维度三：篇章与逻辑（段落展开模式、论证链、章节套路、图表与文献引用句式）

### D01. 摘要采用“零数字纯定性”五步漏斗结构，词数锁定 175–240 词
- **属性标签**：`[个人特有]` | **置信度**：**极高**（4/4 篇摘要 100% 符合：词数分别为 **240、206、231、175 词**，句数 **7–11 句**，且 4 篇摘要中**阿拉伯数字出现次数均为 0 次**）
- **可执行指令**：撰写 `Abstract` 时严格遵守“不写任何阿拉伯数字、具体百分比、具体 `R²`/MSE 指标读数”的个人铁律（楼层数若需提及亦用英文单词 `"eight-story"`）。按固定 5 步展开单段摘要：
  1. **领域背景与痛点（1–2 句）**：点明 SHM 对结构安全/寿命的关键作用，或指出现有方法在不确定性/人工检测上的瓶颈；
  2. **核心方法提案（1 句）**：`"This paper proposes a ... approach/method using/based on..."`；
  3. **输入输出机制与核心优势（3–4 句）**：阐明数据如何变换为输入、网络如何处理不确定性及输出何种物理/概率指标（双优势可用 `"First, ... Second, ..."` 分列）；
  4. **验证载体（1 句）**：定性说明采用数值有限元模型和/或实验室结构试验进行验证；
  5. **定性效果与工程潜力（1–2 句）**：以 `"The results demonstrate that..."` 确认高准确度与抗噪/不确定性量化能力，落脚于少传感器低成本或工程维护决策价值。
- **原文证据**：
  1. 完整无数字摘要见 **MS1 (`ZhongYue1[0309].docx`, Abstract, 240 词)**：`"Structural health monitoring is an important field... This paper proposes a structural damage identification approach using phase space matrix with Convolutional Neural Networks (CNN). The proposed approach has two key advantages. First... Second... The effectiveness and performance of the proposed approach are investigated through numerical simulations of an eight-story shear type steel frame model and experimental verifications on a steel frame structure... The proposed approach shows a great potential..."`
  2. 完整无数字摘要见 **MS4 (`ZhongYue4[250609].docx`, Abstract, 175 词)**：`"Damage identification is a crucial component of structural health monitoring systems... However, the performance of traditional CNNs is not entirely satisfactory when addressing the inherent uncertainties... A damage identification method based on Bayesian convolutional neural networks (BCNNs) is proposed in this study... A numerical investigation is conducted, and the results demonstrate the effectiveness of the proposed approach..."`

### D02. 引言遵循“五模块漏斗论证链”，综述段标志性采用“首句集中枚举 + 同段按序逐一点名批判”展开法
- **属性标签**：`[个人特有]` | **置信度**：**极高**（4/4 篇 `Introduction` 100% 复现五模块链条，且 MS1 P014、MS2 P011、MS3 P012、MS4 P014 均完整复现“集中罗列→逐个批驳”段落模板）
- **可执行指令**：按 5 个段落/模块组织 `Introduction`：
  1. **工程背景段**：老化基础设施/混凝土结构服役裂纹 → 灾难性失效风险 → SHM 早期损伤诊断的必要性；
  2. **传统指标/检测方法全景枚举与逐项批判段（核心标志！）**：段首用 1–2 句一口气列出 4–8 种传统参数或技术并逐词挂载文献（如频率、振型、MAC、阻尼比、传递率、应变能；或目视、声发射、冲击回波、超声、图像法），随后**在同一段内按刚才列出的先后顺序，每 1–2 句点名剖析一项技术的具体缺陷**；
  3. **不确定性瓶颈段**：指明测量噪声（`measurement noise`）与有限元模型误差/材料环境离散（`modelling uncertainty`）如何导致传统确定性方法或强分布假设概率方法失准；
  4. **方法互补与动机桥接段**：论证感知特征（相空间重构/导电混凝土 FCR）与学习框架（CNN / 区间分析 / BNN）在数据结构、少传感器灵敏度与抗噪/概率输出上的天然契合；
  5. **本文工作与章节导览段**：以 `"This paper proposes..."` 亮出完整方法，概述验证方案与结论，并在段末附上 `"Section 2 details/describes... Section 3 presents... Section 4 concludes..."`（或项目符号贡献列表）。
- **原文证据**：
  1. `"Damage identification can be directly inferred from changes in the structural dynamic characteristics, such as frequencies [2], mode shapes [3, 4], damping ratio [5, 6] and transmissibility [7]. Natural frequencies of civil structures can be usually measured, but minor deviations in these natural frequencies can be overlooked... While mode shapes are much more sensitive..., only the lower vibrational mode shapes are easily measured... Accurately deriving damping ratios from experimental data is also challenging... Transmissibility-based methods suffer from frequency band and reference dependencies."` — **MS2 (`ZhongYue2[0803].docx`, Section 1, P011)**
  2. `"Popular methods for damage identification that consider uncertainty include stochastic finite element methods (SFEM) [19], fuzzy logic systems [20], Bayesian methods [21], and machine learning approaches [22]. SFEM... requires prior knowledge of the parameters' probability distributions... Fuzzy systems... rely heavily on a knowledge base and are highly subjective. Bayesian methods... come with high computational costs... Machine learning methods... interpretability... is not as strong as traditional methods..."` — **MS4 (`ZhongYue4[250609].docx`, Section 1, P014)**
  3. `"Section 2 details the proposed methodology, including the procedures of phase space matrix reconstruction, the architecture of CNN and evaluation metrics. Section 3 presents numerical studies... Section 4 further validates performance... To conclude, Section 5 summarizes key achievements of the paper and outlines future research directions."` — **MS1 (`ZhongYue1[0309].docx`, Section 1, P022)**

### D03. 方法章节采用“章首总起概述段 → 组件逐层微段落（职责-机制-收益三步法） → 章末流程图收束段”架构
- **属性标签**：`[个人特有]` | **置信度**：**极高**（4/4 篇 `Section 2 Methodology` 100% 一致复现全部三个结构组件）
- **可执行指令**：
  1. 在 `2. Methodology` 一级标题下、`2.1` 子标题前，先写一段 **3–6 句的无编号总起段**，按数据流时序（`Initially, ... Subsequently, ...`）串联全流程输入与输出；
  2. 介绍神经网络架构时，将每一类网络层及训练策略拆为带独立小标题的微段落（`Convolutional Layer`、`Batch Normalization Layer`、`Activation Layer`、`Pooling Layer`、`Fully Connected Layer`、`Output Layer`、`Model Training and Validation`，每段 40–110 词、2–5 句）。每个微段落严格按三步展开：**①首句定职责**（`The X layer is designed to / is responsible for / plays a crucial role in...`）→ **②中句讲操作**（如何做卷积/归一化/下采样/分布采样/复合损失计算）→ **③末句点收益**（如何缓解内部协变量偏移、克服梯度消失、防止过拟合或提升抗噪效率）；
  3. 在 `Section 2` 末尾用一段话收束方法优势并引出总体流程图（`"A flowchart of the proposed approach is provided/showed in Figure X."`）。
- **原文证据**：
  1. `"Batch normalization (BN) is an optimization strategy used in neural networks to enhance training speed and stability. It achieves this by adjusting the distribution of layer activations within a given mini batch to have a standardized mean and variance. Subsequent to this normalization, BN introduces learnable scale and shift parameters to allow for model flexibility. As a result, BN helps mitigate issues arising from internal covariate shift, resulting in more robust and faster model training."` — **MS1 (`ZhongYue1[0309].docx`, Section 2.2, P049)**
  2. `"The pooling layer is responsible for reducing the spatial dimensions of the feature maps while preserving important information. This layer performs down-sampling operations, such as max pooling or average pooling, to condense the feature maps while maintaining their most significant features. The pooling layer contributes to the model's computational efficiency and enhances its robustness against noise and small variations in the input data."` — **MS1 (`ZhongYue1[0309].docx`, Section 2.2, P053)**
  3. `"The proposed approach utilizes FCR as the input of BNNs to identify COD, a flowchart of the proposed approach is provided in Figure 4. The proposed approach can predict the COD values considering various uncertainties and produce probabilistic output."` — **MS3 (`ZhongYue3[20260209].docx`, Section 2.4, P071)**

### D04. 验证与结果章节严格执行“章首导览 → 物理与数据生成参数全披露 → 逐层网络结构表 → 收敛曲线-汇总表-工况对比图”四阶套路
- **属性标签**：`[个人特有]` | **置信度**：**极高**（4/4 篇 `Numerical Studies` 与 `Experimental Studies` 100% 遵循此顺序，其中 `70%` 训练集划分比例显式汇报达 **7 次**）
- **可执行指令**：
  1. 章首（`3.` 与 `3.1` 之间）先用 2–4 句交代验证载体与本章小节构成；
  2. **模型/试件与数据生成小节**：完整报出几何尺寸（`mm`）、弹性模量/密度或配合比、激励力公式/加载速率、采样频率（`1024 Hz` / `1000 Hz`）、传感器测点编号、损伤步长与总样本数（如 `26,908` / `28,008`），并显式交代归一化处理及训练/验证/测试集比例（`70%, 15%, and 15%` 或 `70%, 20%, and 10%`）；
  3. **网络结构小节**：配专属表格逐层列出 `Layers / Settings / Kernel Size / Output Shape / Parameters`，并在正文中先论证“为何当前任务规模匹配该网络复杂度”（如单元数从 8 增至 70 导致 plain CNN 难以收敛故改用 ResNet，或单输入回归采用 2 层轻量 BNN 防过拟合）；
  4. **结果评价小节**：严格按 **① Loss 收敛曲线与稳定代数（epochs） → ② 总体定量指标表（`R²` / MSE / Mean & Variance） → ③ 随机抽样测试工况真值与预测值对比图 → ④ 噪声/不确定性梯度或基线模型横向对比** 顺序推进。
- **原文证据**：
  1. `"The pre-processed dataset is randomly divided into training, validation, and testing subsets in accordance with the respective ratios of 70%, 15%, and 15%."` — **MS1 (`ZhongYue1[0309].docx`, Section 3.3, P102)**（同句亦见于 **MS2 P113**）
  2. `"In the numerical study section, the numerical model consists of only seven elements. However, the experimental model simulates a much more intricate scenario with 70 elements. This significantly demonstrates the need of using a neural network with a greater depth... Tables 4 and 5 respectively show the architectures of ResNets used in the single-damage and multiple-damage experimental cases."` — **MS1 (`ZhongYue1[0309].docx`, Section 4.2, P144–P145)**
  3. `"During the training process, both networks execute 200 epochs, sharing a consistent learning rate of 0.0001. Figure 14 shows the training and validation loss curves..., demonstrating that the training processes are stabilized around reaching to 170-epoch... For the simulation data, Table 6 provides the R² values... Figure 15 shows the actual and prediction damage for two samples randomly selected from the validation dataset."` — **MS1 (`ZhongYue1[0309].docx`, Section 4.3, P151)**

### D05. 图表引用 100% 嵌入句法主干（零句尾括号挂载），结果图解读执行“定位 → 坐标轴与颜色解码 → 读数 → 推论”四步法
- **属性标签**：`[个人特有]` | **置信度**：**极高**（4/4 篇共 **110 处**图表提及中，句尾括号 `(Figure X)` 或 `(Table X)` 为 **0 次**！主动主语式 **32 次**，`As shown/depicted/illustrated in...` **22 次**，`In Table/Figure X, ...` **9 次**）
- **可执行指令**：绝不在句尾加括号挂图表（如 `"... (Figure 5)"`）。必须把 `Figure X` 或 `Table X` 作为句子主语（`"Figure 9 presents..."`, `"Table 6 provides..."`）或前置状语（`"As shown in Figure 13, ..."`, `"In Table 3, ... is presented."`）。首次解读核心结果图（柱状图、散点区间图、分位数图）时，按四步写：① 点明图表及子图编号对应的样本号（如 `testing dataset No. 2, No. 4...`）；② 显式说明 `x-axis` / `y-axis` 及颜色/线条含义（如蓝柱代表真值、红柱代表预测值，或橙色区域代表预测区间、蓝线代表均值）；③ 对比预测读数与真实读数；④ 提炼准确性与鲁棒性结论。
- **原文证据**：
  1. `"Figure 9 presents the results of damage level identification for multiple cases in Scenario 1. The identification results of six testing datasets are shown in subfigures (a) to (f), corresponding to testing dataset No. 2, No. 4, No. 8, No. 11, No. 13, and No. 14, respectively. The x-axis represents the element number, and the y-axis represents the damage level. The blue bars represent the true damage levels, while the red bars represent the predicted damage levels. The identification results demonstrate the effectiveness of the proposed approach in accurately identifying damage levels."` — **MS1 (`ZhongYue1[0309].docx`, Section 3.4, P110)**
  2. `"In each figure, subfigures (a), (c), and (e) show the quantile plots of the predictions, where blue bar represents the actual damage and red indicates the median value of the 100 times damage identification. The quantile bars in the plots mark the 5th and 95th percentiles of the data distribution."` — **MS4 (`ZhongYue4[250609].docx`, Section 3.4, P136)**

### D06. 文献引用以“概念主导的括号集群引用”（>90%）为主，仅在引述基石定理或点名特定前人代表作时用 `Author et al. [X]` 作主语
- **属性标签**：`[领域通用]` | **置信度**：**高**（4/4 篇共 **126 处**括号/方括号概念引用 vs **10 处** `Author et al.` 叙事主语引用，比例约 **12.6 : 1**）
- **可执行指令**：保持技术概念与方法类别作为文献综述的句子主语，将文献引用紧贴在所列举的方法名词之后或分句句末（如 `"acoustic emission [2-4], impulse response [5, 6], ultrasonic testing [7-9]"`），不要写成一连串 `"Author A did X. Author B did Y. Author C did Z."` 的流水账。仅在两种位置切换为学者姓名引导：① 援引经典数学定理或参数选取准则（`"According to Takens' embedding theorem [26]..."`, `"A method proposed by Krantz and Schreiber [28]..."`）；② 在铺垫研究空白前点出 1–2 项最接近的前人工作（`"Luo et al. [35] developed... Yin et al. [36] utilized... While these studies validate..., they have not been applied to..."`）。
- **原文证据**：
  1. `"Traditionally, crack detection in concrete structures has relied on a blend of visual inspection and non-destructive testing methods, such as manual inspection, acoustic emission [2-4], impulse response [5, 6], ultrasonic testing [7-9], and digital image correlation methods [10, 11]."` — **MS3 (`ZhongYue3[20260209].docx`, Section 1, P012)**
  2. `"Luo et al. [35] developed a robust online SHM system utilizing a damage detection BNN... Yin et al. [36] utilized an optimized BNN approach for probabilistic structural damage detection... While these studies validate the potential of BNNs for damage detection in SHM systems, they have not been applied to model the uncertainty between the electrical conductivity responses and crack widths."` — **MS3 (`ZhongYue3[20260209].docx`, Section 1, P014)**

---

## 维度四：语气与立场（如何表达确定性、局限与反驳）

### T01. 用“精确数值对账 + 温和稳健定性词”表达高确定性，拒绝最高级吹捧与攻击性比较
- **属性标签**：`[个人特有]` | **置信度**：**高**（4/4 篇一致：`state-of-the-art`、`outperforms`、`superiority`、`groundbreaking`、`dramatically` 均为 **0 次**）
- **可执行指令**：主张本文方法优越或准确时，必须先摆出具体实验对比数字（如无噪与加噪下的 `R²` 变化幅度、真实损伤 `12.5%` 与预测值 `13.47%` / `13.49%` 的逼近程度、单次推理 `3 milliseconds`），随后配以温和、克制的工程定性词：`"achieves a high accuracy"`、`"satisfactorily close to"`、`"reasonably close/proximate to"`、`"maintains a robust/consistent performance"`、`"shows a promising/great potential"`。禁止空喊 `"state-of-the-art"` 或宣称 `"dramatically outperforms all existing methods"`。
- **原文证据**：
  1. `"The R² value experienced a marginal decrease of only 0.7%, declining from 0.996 under noise-free conditions to 0.989 under 30 dB noise... However, it is important to note that the performance remains relatively high, with R² values of 0.977 and 0.970, respectively, demonstrating the robustness of the proposed approach even in the presence of uncertainty."` — **MS1 (`ZhongYue1[0309].docx`, Section 3.4, P105)**
  2. `"In the single damage case, the true damage is introduced at the 12th element, with a damage level of 12.5%. The model successfully predicts the accurate location and outputs a damage level prediction of 13.47%, which is satisfactorily close to the actual damage level... predicts damage levels of 13.49% for the 6th element and 11.20% for the 12th element, which are reasonably close to the actual values."` — **MS1 (`ZhongYue1[0309].docx`, Section 4.3, P152)**

### T02. 解释实验现象、非线性特征或分布形态成因时，强制退回“推测性认知语气”
- **属性标签**：`[个人特有]` | **置信度**：**高**（4/4 篇讨论机理归因段 100% 采用推测标记：`may be described as`、`could be attributed to`、`may result from`、`is likely a result of`、`suggest that`）
- **可执行指令**：在 `Results & Discussion` 中，陈述图表读数时用确定语气（`shows`, `demonstrates`），但一旦转入解释“为什么会出现这种物理现象或统计分布”（例如初裂阶段 COD 增速慢于 FCR、为什么单传感器即可识别全局损伤、为什么高斯先验输出了非高斯损伤直方图），必须切换为审慎推测句式：`"This phenomenon could be attributed to..."`、`"This non-Gaussian output is likely a result of..."`、`"This increased uncertainty may result from..."`、`"The reasons that... may be described as:"`，不在缺乏微观直接观测时把机理解释断言为绝对事实。
- **原文证据**：
  1. `"At the initial phase (when the concrete begins to crack), the data for most specimens show that for the same increase in FCR, the change in COD is significantly smaller. This phenomenon could be attributed to the steel fibers mixed into the concrete, which prevents the expansion of cracks... This increased uncertainty may result from the network's need to fit a larger amount of irregular data."` — **MS3 (`ZhongYue3[20260209].docx`, Section 3.4, P110)**
  2. `"This non-Gaussian output is likely a result of the non-linear transformations within the network, particularly the repeated application of the ReLU activation function, which truncates negative values."` — **MS4 (`ZhongYue4[250609].docx`, Section 3.4, P137)**
  3. `"The reasons that the proposed CNN can achieve good results with fewer sensors may be described as: Firstly, phase space maps raw time-series data into a multidimensional space..."` — **MS1 (`ZhongYue1[0309].docx`, Section 3.4, P104)**

### T03. 反驳或批评既有方法时严格遵循“礼貌让步肯定 + 边界条件转折”二段式结构
- **属性标签**：`[个人特有]` | **置信度**：**极高**（4/4 篇全覆盖：`While/Although/Despite` 让步句 **45 处** + `...; however, / . However,` 转折 **29 处**）
- **可执行指令**：批评传统检测手段、概率方法或传统 CNN 基线时，禁止一棍子打死。必须先用前半句或前一句承认其在理想条件、易测性或无噪工况下的价值（`"While these approaches have proven effective..."`、`"Natural frequencies can be easily measured; however,..."`、`"Probabilistic methods have demonstrated their efficacy... However, a key assumption underlying these methods is..."`、`"The traditional CNN model exhibits a strong performance under the scenario without noise..."`），随后精准指出其在低损伤信噪比、传感器布设成本、先验分布假设或强不确定性下的适用边界限制。
- **原文证据**：
  1. `"Probabilistic methods have demonstrated their efficacy in managing noisy data and modeling uncertainties [19-21]. However, a key assumption underlying these methods is that the uncertain parameters adhere to a specific probability distribution [22]. This deterministic property on probability distribution may not always capture the complex, dynamic nature of real-world uncertainties..."` — **MS2 (`ZhongYue2[0803].docx`, Section 1, P013)**
  2. `"While mode shape is known to exhibit a greater sensitivity in detecting structural damage compared to natural frequency, it is important to note that only lower vibrational mode shapes can be easily acquired. As a result, the use of mode shape may be limited in practical applications where higher order mode shapes are needed."` — **MS1 (`ZhongYue1[0309].docx`, Section 1, P014)**

### T04. 直面中间步骤或确定性基线的失效表现，以坦诚的负面诊断作为引出改进模块的逻辑跳板
- **属性标签**：`[个人特有]` | **置信度**：**高**（在 MS1 引入 ResNet、MS2 引入非概率网络与 DMI 指标等关键节点 100% 采用该推进手法）
- **可执行指令**：当验证用于过渡的基准模型或单一指标在复杂/高不确定性工况下失效时，不回避、不粉饰，直接给出明确的负面定量诊断（如 `"dropped to an unacceptable level of 0.899 and 0.610"`、`"undamaged element No. 4 is identified as damaged"`、`"PoDE may overestimate the likelihood of damage"`、`"struggles to converge"`），紧接着在下一句顺势引出本文的核心改进模块（`"To address the decline in damage detection performance..., the non-probabilistic phase space matrix-based CNN is applied"` / `"Consequently, the introduction of the DMI value becomes essential..."`）。
- **原文证据**：
  1. `"From Table 7, it can be observed that the R2 values for the training subset and validation subset are dropped to an unacceptable level of 0.899 and 0.610, respectively. Figure 21(b) further reveals that, only the damage in elements 6 is identified, the predicted damage level of element No. 12 is very low. Many undamaged elements are falsely identified as damaged. This indicates that under conditions of high uncertainty, the deterministic network can no longer extract valid features from the data."` — **MS2 (`ZhongYue2[0803].docx`, Section 4.3, P177)**
  2. `"It is observed that the PoDE values of undamaged elements are non-negligible, even though their PoDE values are considerably lower than those of the damaged elements. This indicates that PoDE may overestimate the likelihood of damage. Consequently, the introduction of the DMI value becomes essential to assess the damage level more accurately."` — **MS2 (`ZhongYue2[0803].docx`, Section 3.3, P141)**

### T05. 结论末尾主动披露“训练数据依赖”与“实验室向大型真实工程结构尺度外推”两大局限，并给出工程缓冲路径
- **属性标签**：`[个人特有]` | **置信度**：**高**（MS2、MS3、MS4 的 `Conclusions` 均显式展开，且 MS3 给出了极具个人工程特色的伴随试件预标定方案）
- **可执行指令**：撰写 `Conclusions` 收尾段时，不要只写溢美之词，应坦诚指出两类现实约束：① 数据驱动模型对训练数据质量、数量及采集成本的依赖；② 从数值模型/实验室缩尺构件（`laboratory specimens`）推广到实际大型复杂土木结构（`large-scale, real-world engineering structures`）所面临的尺度放大挑战（`scaling up`）。指出数据获取局限后，可紧跟一条务实的工程落地对策（如利用现场同批次混凝土浇筑伴随试件在实验室完成 `pre-calibration`），最后指向 `future studies / future work`。
- **原文证据**：
  1. `"The performance of BNNs heavily depends on the quality and quantity of the experimental data used for training. Any inaccuracies or biases in the experimental data can directly affect the predictions. Additionally, gathering sufficient data can be resource-intensive, which may limit the practicality of this approach. Pre-calibration can be conducted if no baseline information is available... Furthermore, while the method is validated on fiber reinforced concrete beams, its performance to larger, real-world structures remains shall be investigated in future studies."` — **MS3 (`ZhongYue3[20260209].docx`, Section 4 Conclusions, P126)**
  2. `"Future work should focus on validating the proposed approach with experimental data from laboratory specimens and real-world structures. Furthermore, exploring different prior distributions and investigating the scalability of the method to more complex structural systems would be valuable research directions."` — **MS4 (`ZhongYue4[250609].docx`, Section 4 Conclusion, P147)**

### T06. 研究意义升华紧扣土木监测“三大工程务实支点”（少传感器省成本、毫秒级实时性、不确定性下的维护决策信心）
- **属性标签**：`[个人特有]` | **置信度**：**高**（4/4 篇在摘要末尾与结论章反复锚定这三项工程落地指标）
- **可执行指令**：总结全文意义时，避免空泛拔高算法理论哲学，始终落脚在基础设施运维者关心的三个可感知工程收益上：① **传感器经济性**（利用相空间重构高灵敏度减少传感器数量，实现 `"cost-effective for real-world applications"`）；② **在线实时计算效率**（用具体训练耗时与毫秒级推理耗时证明可嵌入 `"continuous and automated real-time monitoring frameworks"`）；③ **风险知情的维护决策**（概率分布或区间指标为管理者提供预测置信度，支撑 `"informed decision-making for structural maintenance"`）。
- **原文证据**：
  1. `"Using the phase space matrix as input to the developed CNN model makes it possible for the proposed approach to maintain a strong performance with a limited number of sensors, which could be cost-effective for real-world applications."` — **MS1 (`ZhongYue1[0309].docx`, Section 5 Conclusions, P169)**
  2. `"The ability to generate a probabilistic output for crack width, rather than a single deterministic value, is highly valuable for SHM as it provides a direct index of confidence in the condition assessment. This is critical for infrastructure managers making decisions on structural maintenance or condition monitoring. The real-time computational speed further supports the integration of this method into continuous and automated monitoring frameworks."` — **MS3 (`ZhongYue3[20260209].docx`, Section 4 Conclusions, P126)**

---

## 单列：负面清单（Negative List — 作者明显回避的词汇、句式与表达方式）

以下条目均经全语料（**25,226 词、1,167 句**）逐词检索验证，在模仿作者风格写作或改写时**必须严格剔除**：

| 禁用类别 | 明确回避的词汇 / 句式 / 标点（附 25,226 词全语料实测频次） | 正确替代方案（作者原稿习惯） |
| :--- | :--- | :--- |
| **1. 第一人称主语与自称所有格** | 句首 `We ...` / `Our ...` / `I ...`（**0 次**）；`our method / our model / our approach / in our work`（**0 次**）；宾格 `us`（**0 次**）（全文 `we` 仅偶现 2 次、`our` 仅 3 次） | `"This paper proposes..."`、`"This study employs..."`、`"The proposed approach..."`、`"The developed CNN/BNN model..."` 或无施事被动句 |
| **2. 过去时实验与结果叙事** | 用 `was / were + V-ed` 或一般过去时汇报本文仿真、试件制备、网络训练与实验结果（全文 1,167 句中 `was/were` 仅 **3 次**，MS3/MS4 为 **0 次**） | 全程统一使用**一般现在时**：`"are cast"`、`"is conducted"`、`"is trained"`、`"achieves"`、`"predicts"`、`"demonstrates"` |
| **3. 交叉引用与拉丁语缩写** | `Fig.` / `Figs.`（**0 次**）、`Tab.`（**0 次**）、`Eq.` / `Eqs.`（**0 次**）、`Sec.`（**0 次**）、`e.g.`（**0 次**）、`i.e.`（仅 **1 次**）、口语缩写 `don't / isn't / can't / it's`（**0 次**） | 一律英文全拼：`Figure 1`、`Table 2`、`Equation (3)`、`Section 2`；举例用 `"such as"` 或 `"For example,"`；解释用圆括号或 `"namely"` |
| **4. 句末孤立括号挂载图表** | 句尾括号引用 `"... achieves high accuracy (Figure 5)."` 或 `"... (see Table 2)."`（全语料 110 处图表引用中为 **0 次**） | 织入句法主干：`"Figure 5 shows/illustrates..."`、`"As shown in Figure 5, ..."`、`"In Table 2, ... is presented."` |
| **5. 摘要中的阿拉伯数字与指标值** | 在 `Abstract` 中写入 `R² = 0.996`、`12.5%`、`30 dB`、`26,908` 等阿拉伯数字（4 篇摘要数字出现次数均为 **0 次**） | 摘要只做纯定性机理与效果陈述（如 `"achieves a high accuracy... even in the presence of high levels of measurement noise"`），具体数值全部留入正文第 3–4 节 |
| **6. AI 高频吹捧词与击败式套话** | `state-of-the-art` / `SOTA`（**0 次**）、`groundbreaking`（**0 次**）、`unprecedented`（**0 次**）、`paradigm shift`（**0 次**）、`revolutionary`（**0 次**）、`outperform(s)`（**0 次**）、`superiority`（**0 次**）、`to the best of our knowledge`（**0 次**）、`for the first time`（**0 次**）、`seamless(ly)`（**0 次**）、`holistic`（**0 次**）、`synergistic`（**0 次**）、`shed light on`（**0 次**）、`pave the way`（**0 次**）、`plethora / myriad / ubiquitous / paramount`（均 **0 次**）、`delve into`（`delve` **0 次**） | 改用克制扎实的工程评价词：`"effective"`、`"robust"`、`"promising potential"`、`"high accuracy"`、`"satisfactorily close to"`、`"cost-effective"`、`"A key contribution of this paper is to..."` |
| **7. 绝对化/情绪化评注副词** | `obviously`（**0 次**）、`clearly`（**0 次**）、`undoubtedly`（**0 次**）、`evidently`（**0 次**）、`dramatically`（**0 次**）、`tremendously`（**0 次**）、`drastically`（**0 次**）；句首评注词 `Crucially,` / `Interestingly,` / `Surprisingly,` / `Remarkably,` / `Fortunately,` / `Unfortunately,`（均 **0 次**）；口语套话 `needless to say / in a nutshell`（**0 次**） | 客观陈述观察：`"It is evident that..."`、`"Notably,"`、`"Specifically,"`；程度修饰用 `"significantly"`、`"considerably"`、`"relatively"`、`"marginally"` |
| **8. 特定禁用过渡词与空洞存现句** | 句首 `Finally,`（**0 次**）、句首 `Meanwhile,`（**0 次**）；高频滥用 `There is / There are...` 开句（1,167 句中仅 **2 次**） | 枚举末尾用 `"Lastly,"`，章节导览末尾用 `"To conclude, Section X summarizes..."`；并列递进用 `"Additionally,"` / `"Furthermore,"` / `"Moreover,"` |
| **9. 设问句、感叹号与破折号/分号长句** | 修辞设问 `?`（**0 次**）、感叹号 `!`（**0 次**）；破折号插入语 `— ... —`（仅 **3 次**）；括号外分号 `;` 拼接并列分句（仅 **9 次**） | 全文陈述句 `.`；补充说明一律放进圆括号 `(...)`；长并列分句直接句号断开并用 `"This + 名词"` 回指衔接 |
