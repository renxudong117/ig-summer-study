# Unit 3: Physical Chemistry — Energetics, Rates, Equilibrium, Redox and Electrochemistry (Topics 4 + 5 + 6)
# 第三单元：物理化学——能量变化、速率、平衡、氧化还原与电化学（官方 Topic 4+5+6）

> 适用大纲：Cambridge IGCSE Chemistry **0620**（Topic 4 Electrochemistry、Topic 5 Chemical energetics、Topic 6 Chemical reactions）。本讲义覆盖 Core + Supplement（Extended）内容，Supplement 部分会单独标注【Extended】。

---

## 一、单元导读

本单元把 0620 大纲中三个"物理化学"主题打包学习：化学反应的**能量变化**（放热/吸热）、**反应速率**、**可逆反应与平衡**、**氧化还原**，以及**电解与燃料电池**。

衔接点：放热/吸热反应、速率与限度对应人教版必修二第六章，氧化还原对应必修一第一章，你已有扎实基础，重点是把概念换成英文表达并适应 IGCSE 的考查方式（如 reaction pathway diagram 能量图、collision theory 表述）。**最大的新增板块是电解（electrolysis）**——国内属于选择性必修一，你尚未学过，需要从零补学，请分配最多时间。

预计自学用时：8–10 小时（电解 3 小时、能量与速率 3 小时、平衡与氧化还原 2–3 小时、练习 1–2 小时）。

---

## 二、知识点精讲

### 5.1 放热反应与吸热反应（Exothermic and Endothermic Reactions）

**放热反应（exothermic reaction）**：向环境（**surroundings**）释放热能，环境温度升高。例：燃烧（**combustion**）、中和（**neutralisation**）、镁与盐酸反应。

**吸热反应（endothermic reaction）**：从环境吸收热能，环境温度降低。例：光合作用、柠檬酸与碳酸氢钠反应、热分解（**thermal decomposition**）。

【Extended】**焓变（enthalpy change, $\Delta H$）**：反应的热能变化。

$$\text{放热：} \Delta H < 0 \qquad \text{吸热：} \Delta H > 0$$

这与国内选修教材的符号约定完全一致。IGCSE 要求会画并解读**反应进程图（reaction pathway diagram）**：横轴为反应进程（progress of reaction），纵轴为能量。放热反应中生成物（**products**）能量低于反应物（**reactants**）；吸热反应则相反。图中从反应物到峰顶的能量差是**活化能（activation energy, $E_a$）**——使反应发生所需的最低能量（minimum energy that colliding particles must have to react）。

【Extended】**键能（bond energy）计算**——IGCSE 高频计算题，国内课内较少练：

- **断键吸热（bond breaking is endothermic）**，成键放热（bond making is exothermic）。
- $$\Delta H = \sum E(\text{断开的键}) - \sum E(\text{形成的键})$$

例：$\mathrm{H_2 + Cl_2 \rightarrow 2HCl}$，已知键能 H–H 436、Cl–Cl 242、H–Cl 431 kJ/mol：
$$\Delta H = (436 + 242) - (2 \times 431) = 678 - 862 = -184\ \mathrm{kJ/mol}$$（放热）。

> **与国内说法的差异**：人教版用"反应物总能量 vs 生成物总能量"判断放吸热；IGCSE 同样接受这个思路，但答题时务必用英文规范表述，如 "thermal energy is transferred to the surroundings, so the temperature of the surroundings increases"。只写 "gives out heat" 拿不到完整分。

### 6.1 物理变化与化学变化（Physical and Chemical Changes）

**物理变化（physical change）**：无新物质生成，通常易逆转，如熔化、溶解。**化学变化（chemical change）**：生成新物质（new substance formed），常伴随能量变化、颜色变化或气体生成，通常较难逆转。与国内初中概念一致，记住英文表述即可。

### 6.2 反应速率（Rate of Reaction）

**碰撞理论（collision theory）**：反应发生的条件是粒子（**particles**）发生碰撞且能量不低于活化能——这样的碰撞称为有效碰撞。速率取决于单位时间内有效碰撞（**successful/effective collisions**）的频率（**frequency of collisions**）。

影响速率的因素（务必用"碰撞频率/能量"解释，这是采分点）：

| 因素 | 英文 | 解释口径 |
|---|---|---|
| 浓度增大 | **concentration** | 单位体积粒子更多 → 碰撞频率增大 |
| 压强增大（气体） | **pressure** | 等效于浓度增大 |
| 固体表面积增大 | **surface area** | 暴露的粒子更多 → 碰撞频率增大 |
| 温度升高 | **temperature** | 粒子动能增大、运动更快 → 碰撞更频繁，**且**更多粒子能量超过 $E_a$（双重原因，漏写一条扣分） |
| 加催化剂 | **catalyst** | 提供活化能更低的替代路径（provides an alternative pathway with **lower activation energy**），本身不消耗 |

**酶（enzymes）**是生物催化剂（biological catalysts），0620 明确要求知道。

**速率的测定（practical 高频）**：① 量气法——用**量气管（gas syringe）**测单位时间放出气体体积；② 质量损失法——在天平（balance）上测质量随时间减小（如大理石+盐酸放出 $\mathrm{CO_2}$）。解读速率—时间或总量—时间图像：**曲线斜率（gradient）= 速率**，斜率随反应物消耗逐渐减小，曲线变平（levels off）表示反应结束。比较两条曲线：条件更剧烈→起始斜率更陡；若反应物总量相同→最终总量相同。

> **与国内的差异**：国内常用"单位时间浓度变化"定量定义速率（mol/(L·s)）；IGCSE 不要求该定义式，更侧重图像解读与实验设计，例如 $\text{rate} = \frac{\text{volume of gas}}{\text{time}}$ 这类直接计算。

### 6.3 可逆反应与平衡（Reversible Reactions and Equilibrium）

**可逆反应（reversible reaction）**用符号 $\rightleftharpoons$ 表示。经典实例（0620 指定）：

- 硫酸铜晶体（**hydrated** copper(II) sulfate，蓝色）受热失水变为**无水（anhydrous）**白色粉末，加水复蓝且放热——可用作水的检验。
  $$\mathrm{CuSO_4 \cdot 5H_2O \rightleftharpoons CuSO_4 + 5H_2O}$$
- 氯化铵受热分解：$\mathrm{NH_4Cl \rightleftharpoons NH_3 + HCl}$。

【Extended】**平衡（equilibrium）**特征：在**密闭体系（closed system）**中，正逆反应速率相等（rate of forward reaction = rate of reverse reaction），各物质浓度保持不变（concentrations remain constant）。

【Extended】条件改变对平衡位置（**position of equilibrium**）的影响（即国内的勒夏特列原理，IGCSE 不点名 Le Chatelier，但判断规则相同）：

- 升温 → 平衡向**吸热方向**移动；
- 增压（气体）→ 平衡向**气体分子数少**的一侧移动；
- 增大某反应物浓度 → 平衡正向移动；
- **催化剂不改变平衡位置**，只缩短达到平衡的时间。

两个工业流程必背（条件是 IGCSE 标准答案，与国内教材数字略有出入，以 CIE 口径为准）：

1. **哈伯法合成氨（Haber process）**：$\mathrm{N_2 + 3H_2 \rightleftharpoons 2NH_3}$（放热）。条件：**450 °C、200 atm（20 000 kPa）、铁催化剂（iron catalyst）**。原料：氮气来自空气，氢气来自甲烷（与水蒸气反应）。要会解释"折中温度"：低温有利于产率但速率太慢，450 °C 是产率与速率的折中（compromise）。
2. **接触法制硫酸（Contact process）关键一步**：$\mathrm{2SO_2 + O_2 \rightleftharpoons 2SO_3}$（放热）。条件：**450 °C、2 atm（200 kPa）、五氧化二钒催化剂（vanadium(V) oxide, $\mathrm{V_2O_5}$）**。

### 6.4 氧化还原（Redox）

IGCSE 给出三个层次的定义，与必修一一致，但要会英文表述：

| 角度 | 氧化（**oxidation**） | 还原（**reduction**） |
|---|---|---|
| 氧（Core） | 得氧（gain of oxygen） | 失氧（loss of oxygen） |
| 电子【Extended】 | 失电子（loss of electrons） | 得电子（gain of electrons） |
| 氧化数【Extended】 | **oxidation number** 升高 | oxidation number 降低 |

记忆口诀 **OIL RIG**：**O**xidation **I**s **L**oss, **R**eduction **I**s **G**ain（of electrons）。

- **氧化剂（oxidising agent）**：使他物氧化、自身被还原；**还原剂（reducing agent）**：使他物还原、自身被氧化。
- 【Extended】罗马数字表示氧化数，如 iron(III) oxide 即 $\mathrm{Fe_2O_3}$。
- 【Extended】两个检验（国内不学，必背）：**酸性高锰酸钾（acidified aqueous potassium manganate(VII), $\mathrm{KMnO_4}$）**遇还原剂**紫色褪去（purple to colourless）**；**碘化钾溶液（aqueous potassium iodide, KI）**遇氧化剂**变棕（colourless to brown）**，因生成碘 $\mathrm{I_2}$。

> **与国内的差异**：国内用"化合价升降"，IGCSE 用 **oxidation number**，规则相同；注意英文拼写是 manganate(VII)，不是 permanganate（旧称，答题建议用大纲名称）。

### 4.1 电解（Electrolysis）★ 全新内容，重点

**定义**：电解是**离子化合物（ionic compound）**在熔融（**molten**）或水溶液（**aqueous solution**）状态下被直流电（d.c. supply）分解的过程。

核心装置与术语：

- **电解质（electrolyte）**：熔融或溶解后能导电并被分解的离子化合物。
- **电极（electrode）**：**阳极（anode）= 正极（positive electrode）**，**阴极（cathode）= 负极（negative electrode）**。常用**惰性电极（inert electrodes）**：石墨（graphite/carbon）或铂（platinum）。
- 导电机制【Extended】：金属导线中靠**电子（electrons）**定向移动；电解质中靠**离子（ions）**移动——**阳离子（cations）移向阴极，阴离子（anions）移向阳极**。

> **关键记忆**：**PANIC** — **P**ositive (is) **A**node, **N**egative **I**s **C**athode（仅适用于电解池）。国内"阳极氧化、阴极还原"的规律在 IGCSE 电解中同样成立：anode 发生 oxidation（失电子），cathode 发生 reduction（得电子）。

**三个指定电解实例（惰性电极，必背产物）**：

| 电解质 | 阴极产物（cathode） | 阳极产物（anode） |
|---|---|---|
| 熔融溴化铅 molten lead(II) bromide | 铅 lead | 溴 bromine |
| 浓氯化钠水溶液 **concentrated** aqueous NaCl | 氢气 hydrogen | 氯气 chlorine |
| 稀硫酸 dilute sulfuric acid | 氢气 hydrogen | 氧气 oxygen |

【Extended】水溶液放电规律（discharge rules）：

- 阴极：金属活动性低于氢（如 Cu）→ 析出金属；高于氢（如 Na、K）→ 析出**氢气**。
- 阳极：**浓**卤素离子溶液 → 析出卤素单质（halogen）；否则（稀溶液或含 $\mathrm{SO_4^{2-}}$、$\mathrm{NO_3^-}$）→ 析出**氧气**（来自水/OH⁻）。

【Extended】**半反应式（half-equations）**示例（电解稀硫酸）：

$$\text{阴极：}\ 2\mathrm{H^+} + 2e^- \rightarrow \mathrm{H_2} \qquad \text{阳极：}\ 4\mathrm{OH^-} - 4e^- \rightarrow \mathrm{O_2} + 2\mathrm{H_2O}$$

（阳极也可写作 $4\mathrm{OH^-} \rightarrow \mathrm{O_2} + 2\mathrm{H_2O} + 4e^-$，两种写法 CIE 都接受。）

**电解硫酸铜溶液（aqueous copper(II) sulfate）**——经典对比实验【Extended】：

- **石墨（惰性）电极**：阴极析出铜（粉红色沉积），阳极放出氧气，溶液蓝色变浅。
- **铜电极（active copper electrodes）**：阳极铜溶解（$\mathrm{Cu - 2e^- \rightarrow Cu^{2+}}$），阴极析出铜，溶液浓度不变——这就是**铜的精炼（refining/purification of copper）**：粗铜作阳极，纯铜作阴极。

**电镀（electroplating）**：用电解在物体表面镀一层金属（如镀银防腐、美观）。待镀物体作**阴极**，镀层金属作**阳极**，电解液含该金属离子。

### 4.2 氢氧燃料电池（Hydrogen–Oxygen Fuel Cells）

**燃料电池（fuel cell）**：利用燃料与氧气反应直接产生电压（voltage）的装置。氢氧燃料电池总反应：

$$\mathrm{2H_2 + O_2 \rightarrow 2H_2O}$$

与汽油发动机（gasoline/petrol engine）比较（0620 只考优缺点对比，不考电极反应式）：

- **优点**：唯一产物是水，无 $\mathrm{CO_2}$、CO 等污染物；能量转化效率更高。
- **缺点**：氢气的储存与运输困难（易燃、需高压容器）；制氢本身可能耗费化石燃料；加氢设施少、成本高。

> **与国内的差异**：必修二的燃料电池要求写电极反应式，IGCSE 0620 **不要求**写燃料电池的电极方程式，只需总反应和优缺点——别把国内的复杂内容带进答题，写多不加分还浪费时间。

---

## 三、核心词汇表

| 英文 | 词性 | 中文 | 单元内例句 |
|---|---|---|---|
| exothermic | adj. | 放热的 | Combustion is an exothermic reaction. |
| endothermic | adj. | 吸热的 | Thermal decomposition is endothermic. |
| enthalpy change | n. | 焓变 | The enthalpy change ΔH is negative for exothermic reactions. |
| activation energy | n. | 活化能 | A catalyst lowers the activation energy. |
| reaction pathway diagram | n. | 反应进程（能量）图 | Label $E_a$ on the reaction pathway diagram. |
| bond energy | n. | 键能 | Use bond energies to calculate ΔH. |
| surroundings | n. | 环境 | Energy is transferred to the surroundings. |
| reactant | n. | 反应物 | The reactants have more energy than the products. |
| product | n. | 生成物 | The products form at a lower energy level. |
| combustion | n. | 燃烧 | The combustion of methane releases energy. |
| neutralisation | n. | 中和（反应） | Neutralisation of an acid by an alkali is exothermic. |
| rate of reaction | n. | 反应速率 | Temperature affects the rate of reaction. |
| collision theory | n. | 碰撞理论 | Collision theory explains why concentration affects rate. |
| frequency of collisions | n. | 碰撞频率 | A higher concentration increases the frequency of collisions. |
| catalyst | n. | 催化剂 | A catalyst is not used up in the reaction. |
| enzyme | n. | 酶 | Enzymes are biological catalysts. |
| surface area | n. | 表面积 | Powdered marble has a larger surface area than lumps. |
| concentration | n. | 浓度 | Increasing concentration increases the rate. |
| gas syringe | n. | 量气管 | Collect the gas in a gas syringe. |
| gradient | n. | 斜率 | The gradient of the curve gives the rate. |
| reversible reaction | n. | 可逆反应 | A reversible reaction is shown by the symbol ⇌. |
| equilibrium | n. | （化学）平衡 | At equilibrium, the concentrations remain constant. |
| closed system | n. | 密闭体系 | Equilibrium is only reached in a closed system. |
| position of equilibrium | n. | 平衡位置 | Increasing pressure shifts the position of equilibrium. |
| hydrated | adj. | 含结晶水的 | Hydrated copper(II) sulfate is blue. |
| anhydrous | adj. | 无水的 | Anhydrous copper(II) sulfate is white. |
| Haber process | n. | 哈伯法（合成氨） | The Haber process uses an iron catalyst at 450 °C. |
| Contact process | n. | 接触法（制硫酸） | Vanadium(V) oxide is the catalyst in the Contact process. |
| oxidation | n. | 氧化 | Oxidation is loss of electrons. |
| reduction | n. | 还原 | Reduction occurs at the cathode. |
| redox | n./adj. | 氧化还原（的） | Electrolysis involves redox reactions. |
| oxidation number | n. | 氧化数 | The oxidation number of iron in Fe₂O₃ is +3. |
| oxidising agent | n. | 氧化剂 | An oxidising agent gains electrons. |
| reducing agent | n. | 还原剂 | A reducing agent decolourises acidified KMnO₄. |
| electrolysis | n. | 电解 | Electrolysis decomposes molten lead(II) bromide. |
| electrolyte | n. | 电解质 | An electrolyte conducts electricity when molten. |
| electrode | n. | 电极 | Graphite is used as an inert electrode. |
| anode | n. | 阳极 | Bromine forms at the anode. |
| cathode | n. | 阴极 | Hydrogen forms at the cathode. |
| inert | adj. | 惰性的 | Platinum is an inert electrode. |
| molten | adj. | 熔融的 | The compound must be molten or in solution. |
| cation / anion | n. | 阳离子 / 阴离子 | Cations move towards the cathode. |
| half-equation | n. | 半反应式 | Write the half-equation for the reaction at the anode. |
| electroplating | n. | 电镀 | Electroplating protects metals and improves appearance. |
| refining | n. | 精炼 | Impure copper is purified by refining with copper electrodes. |
| fuel cell | n. | 燃料电池 | A hydrogen–oxygen fuel cell produces only water. |

（共 46 个词条）

---

## 四、单元练习

### Part A — Multiple Choice (Paper 2 style)

**Q1.** Which change is exothermic?
A. melting ice  B. thermal decomposition of limestone  C. neutralising hydrochloric acid with sodium hydroxide  D. photosynthesis

**Q2.** In a reaction pathway diagram for an endothermic reaction, which statement is correct?
A. The products are at a lower energy level than the reactants.
B. The products are at a higher energy level than the reactants.
C. There is no activation energy.
D. ΔH is negative.

**Q3.** Which change increases the rate of reaction between marble chips and dilute hydrochloric acid?
A. using larger marble chips  B. diluting the acid  C. cooling the mixture  D. crushing the marble chips into powder

**Q4.** A catalyst increases the rate of a reaction because it ...
A. increases the temperature of the mixture.
B. increases the concentration of the reactants.
C. provides an alternative pathway with a lower activation energy.
D. increases the energy of the colliding particles.

**Q5.** Anhydrous copper(II) sulfate is added to a liquid and turns blue. What does this show?
A. The liquid is pure water.  B. The liquid contains water.  C. The liquid is an acid.  D. The liquid is an alkali.

**Q6.** Which statement about a reaction at equilibrium is correct?
A. The forward reaction has stopped.
B. The concentrations of reactants and products are equal.
C. The rate of the forward reaction equals the rate of the reverse reaction.
D. Adding a catalyst shifts the position of equilibrium.

**Q7.** In the reaction $\mathrm{Fe_2O_3 + 3CO \rightarrow 2Fe + 3CO_2}$, which substance is oxidised?
A. Fe₂O₃  B. CO  C. Fe  D. CO₂

**Q8.** Molten lead(II) bromide is electrolysed using inert electrodes. What forms at the anode?
A. lead  B. bromine  C. hydrogen  D. oxygen

**Q9.** Concentrated aqueous sodium chloride is electrolysed using inert electrodes. Which products are formed?
A. cathode: sodium, anode: chlorine
B. cathode: hydrogen, anode: chlorine
C. cathode: hydrogen, anode: oxygen
D. cathode: sodium, anode: oxygen

### Part B — Structured Questions (Paper 4 style)

**Q10.** Hydrogen reacts with chlorine: $\mathrm{H_2 + Cl_2 \rightarrow 2HCl}$. Bond energies in kJ/mol: H–H 436, Cl–Cl 242, H–Cl 431.
(a) Calculate the energy needed to break the bonds in the reactants. [1]
(b) Calculate the energy released when the bonds in the products form. [1]
(c) Calculate the enthalpy change, ΔH, and state whether the reaction is exothermic or endothermic. [2]

**Q11.** A student adds excess calcium carbonate to dilute hydrochloric acid and measures the volume of carbon dioxide produced every 30 seconds. The curve rises steeply at first, then levels off after 4 minutes.
(a) Explain, using collision theory, why the rate decreases as the reaction proceeds. [2]
(b) The experiment is repeated at a higher temperature with the same quantities. Sketch in words how the new curve differs from the original. [2]

**Q12.** Ammonia is made by the Haber process: $\mathrm{N_2(g) + 3H_2(g) \rightleftharpoons 2NH_3(g)}$. The forward reaction is exothermic.
(a) State the typical temperature, pressure and catalyst used. [3]
(b) Explain the effect on the position of equilibrium of increasing the pressure. [2]
(c) Explain why a temperature higher than the one favouring maximum yield is used. [2]

**Q13.** Dilute sulfuric acid is electrolysed using platinum electrodes.
(a) Name the products at the cathode and at the anode. [2]
(b) Write the ionic half-equation for the reaction at the cathode. [2]
(c) Explain why solid sodium chloride does not conduct electricity but molten sodium chloride does. [2]

**Q14.** Aqueous copper(II) sulfate is electrolysed, first with carbon electrodes and then with copper electrodes.
(a) State what is observed at the cathode in both experiments. [1]
(b) State the product at the anode when carbon electrodes are used. [1]
(c) Explain what happens at the anode when copper electrodes are used, and give one industrial use of this process. [3]

---

## 五、练习答案与解析

**Q1. C** —— 中和反应放热。A 熔化吸热（物理变化）；B 热分解吸热；D 光合作用吸热。

**Q2. B** —— 吸热反应生成物能量高于反应物，ΔH > 0；任何反应都有活化能，C 错。

**Q3. D** —— 粉碎增大表面积，碰撞频率增大。A 减小表面积、B 降低浓度、C 降温都减慢速率。

**Q4. C** —— 标准答案表述：催化剂提供活化能更低的替代路径。注意 D 是常见陷阱：催化剂**不**增大粒子能量（那是升温的作用）。

**Q5. B** —— 无水硫酸铜变蓝只能证明**含**水，不能证明是**纯**水（证纯水需测沸点 100 °C）。

**Q6. C** —— 平衡是动态的（正逆反应都在进行），故 A 错；浓度保持**不变**但不一定**相等**，B 错；催化剂不移动平衡，D 错。

**Q7. B** —— CO 得氧变成 CO₂，被氧化（也可从碳的氧化数 +2 → +4 判断）；Fe₂O₃ 失氧被还原。

**Q8. B** —— 阴离子 Br⁻ 移向阳极失电子生成溴（棕色蒸气）；铅在阴极生成。

**Q9. B** —— 浓 NaCl 溶液：钠比氢活泼，阴极放氢气；Cl⁻ 浓度大，阳极优先放氯气。若是**稀**溶液阳极则出氧气。

**Q10.** (a) 断键吸收 $436 + 242 = 678$ kJ。 (b) 成键释放 $2 \times 431 = 862$ kJ。 (c) $\Delta H = 678 - 862 = -184$ kJ/mol，ΔH 为负，**exothermic（放热）**。解析：公式是"断键之和减成键之和"，符号别搞反；最后必须写明放/吸热结论才能拿满分。

**Q11.** (a) 随反应进行，酸（HCl）的浓度不断减小，单位体积粒子数减少，碰撞频率降低，所以速率减小。（采分点：concentration decreases + frequency of collisions decreases，两点各 1 分。）(b) 新曲线起始更陡（速率更快）、更早变平，但最终气体总体积**相同**——因为反应物用量相同。解析：比较曲线题必答"更陡 + 终点相同/不同"两个要素。

**Q12.** (a) 450 °C、200 atm（20 000 kPa）、铁（iron）催化剂。 (b) 正向气体分子数 4 → 2 减少，增压使平衡**正向（向右）**移动，氨产率提高。 (c) 低温虽有利于放热的正反应（产率高），但速率太慢；450 °C 是产率与速率之间的折中（compromise），保证单位时间产量可观。

**Q13.** (a) 阴极：氢气（hydrogen）；阳极：氧气（oxygen）。 (b) $2\mathrm{H^+} + 2e^- \rightarrow \mathrm{H_2}$（物种正确 1 分，配平含电子 1 分）。 (c) 固态时离子被固定在晶格中不能移动（ions are fixed in the lattice and cannot move）；熔融后离子可自由移动（free to move）并定向迁移导电。解析：必须答"离子能否移动"，答"没有电子"不得分。

**Q14.** (a) 两个实验中阴极都有粉红色/棕红色的铜沉积（pink/brown copper deposited）。 (b) 氧气。 (c) 铜阳极自身溶解：$\mathrm{Cu - 2e^- \rightarrow Cu^{2+}}$（或 $\mathrm{Cu \rightarrow Cu^{2+} + 2e^-}$），阳极质量减小，溶液中 Cu²⁺ 浓度保持不变；工业用途：铜的精炼/提纯（refining of copper），粗铜作阳极、纯铜作阴极。

---

## 六、自学检查清单（Can-do Checklist）

- [ ] 我能区分放热与吸热反应，画出并标注 reaction pathway diagram（含 $E_a$ 与 ΔH）。 I can distinguish exothermic and endothermic reactions and draw labelled reaction pathway diagrams.
- [ ] 我能用键能数据计算 ΔH，并记住"断键吸热、成键放热"。 I can calculate ΔH from bond energies, knowing bond breaking is endothermic and bond making is exothermic.
- [ ] 我能用碰撞理论解释浓度、温度、表面积、催化剂对速率的影响，并解读速率图像。 I can use collision theory to explain the factors affecting rate and interpret rate graphs.
- [ ] 我能描述平衡的特征，并预测温度、压强、浓度变化对平衡位置的影响。 I can describe the features of equilibrium and predict how changing conditions shifts its position.
- [ ] 我能默写 Haber process 和 Contact process 的条件（温度、压强、催化剂）。 I can recall the conditions of the Haber and Contact processes.
- [ ] 我能从氧、电子、氧化数三个角度定义氧化与还原，并识别氧化剂和还原剂。 I can define oxidation and reduction in terms of oxygen, electrons and oxidation numbers, and identify oxidising/reducing agents.
- [ ] 我能预测三种指定电解（熔融 PbBr₂、浓 NaCl 溶液、稀硫酸）的电极产物并写出半反应式。 I can predict electrolysis products for the specified electrolytes and write half-equations.
- [ ] 我能说明氢氧燃料电池的总反应及其相对汽油发动机的优缺点。 I can state the overall reaction of a hydrogen–oxygen fuel cell and compare it with gasoline engines.
