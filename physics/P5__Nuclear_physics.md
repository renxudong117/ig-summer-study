# Unit 5 Nuclear Physics 核物理（Cambridge IGCSE Physics 0625）

---

## 一、单元导读

本单元学习**核物理（Nuclear Physics）**，是 0625 大纲六大单元中的第五单元，内容包括：原子的核式结构模型、核子数与质子数、同位素、核裂变与核聚变、放射性的探测、α/β/γ 三种核辐射、放射性衰变方程、半衰期计算以及辐射安全防护。

与中国课内的衔接：这部分在中国属于**选择性必修三**（高二/高三）内容，你在高一物理中完全没学过；但你在化学必修课中已掌握"质子、中子、电子、质量数、同位素"等概念，这正是本单元 5.1 节的全部基础，可直接迁移。IGCSE 对本单元只要求**定性理解 + 半衰期的简单计算**，不涉及质能方程和复杂运算，入门难度不高。

建议自学用时：精讲 3–4 小时 + 词汇与练习 2 小时，共约 6 小时，可分两天完成。

---

## 二、知识点精讲

### 5.1 The nuclear model of the atom 原子的核式模型

#### 5.1.1 The atom 原子

**原子结构**：原子（**atom**）由带正电的原子核（**nucleus**，复数 nuclei）和绕核运动的电子（**electron**）组成。原子核集中了原子几乎全部的质量，但体积极小。电子带负电，质子带正电，中性原子中两者数目相等。

这与你化学课学的原子结构完全一致，只是要记住英文表述：原子核外的电子处于不同**能级（energy levels）**，IGCSE 中常画成同心圆轨道示意图。

**核式模型的实验证据——α 粒子散射实验（alpha particle scattering experiment）**：卢瑟福（Rutherford）团队用 α 粒子轰击极薄的金箔（**gold foil**），观察到：

1. 绝大多数 α 粒子直接穿过 —— 说明原子内部大部分是**空的（mostly empty space）**；
2. 少数 α 粒子发生大角度偏转（**deflected**）—— 说明原子内存在带正电的核，对带正电的 α 粒子产生排斥；
3. 极少数 α 粒子被反弹回来（**bounced back / deflected through more than 90°**）—— 说明正电荷和质量集中在一个**极小、极重、带正电的核（small, dense, positively charged nucleus）**里。

> 考试常考：要求你把三条观察现象（observations）和三条结论（conclusions）一一对应。这是 Extended（深层卷）重点。

**电离（ionisation）**：原子失去或获得电子后变成**离子（ion）**，这个过程叫电离。核辐射之所以危险，正是因为它能使人体组织中的原子电离。

#### 5.1.2 The nucleus 原子核

**核子（nucleon）**：质子（**proton**）和中子（**neutron**）统称核子。

- **质子数（proton number / atomic number）**，符号 $Z$：核内质子的数目，决定元素种类。
- **核子数（nucleon number / mass number）**，符号 $A$：质子数与中子数之和。
- 中子数 $= A - Z$。

> 与中国课内说法的差异：中国教材叫"质量数"，IGCSE 标准说法是 **nucleon number**（核子数），符号都是 $A$；"原子序数"对应 **proton number**。考卷上两套英文名都可能出现。

**核素记号（nuclide notation）**：

$$^{A}_{Z}\mathrm{X}$$

例如 $^{235}_{92}\mathrm{U}$ 表示铀-235：92 个质子、$235-92=143$ 个中子。

**同位素（isotope）**：质子数相同、中子数不同的同一元素的不同核素。例如 $^{1}_{1}\mathrm{H}$、$^{2}_{1}\mathrm{H}$、$^{3}_{1}\mathrm{H}$。这与化学课定义一致。

**核裂变（nuclear fission）**：一个重核（如铀-235）吸收一个中子后分裂成两个较轻的核，同时放出 2–3 个中子和大量能量。新放出的中子可引发**链式反应（chain reaction）**，这是核电站（nuclear power station）的能量来源。

**核聚变（nuclear fusion）**：两个轻核（如氢的同位素）结合成一个较重的核并释放能量，是**太阳和恒星的能量来源（energy source of the Sun and stars）**。

裂变与聚变方程都要满足：**等号两边 $A$ 之和相等、$Z$ 之和相等**（守恒）。例：

$$^{235}_{92}\mathrm{U} + {}^{1}_{0}\mathrm{n} \rightarrow {}^{144}_{56}\mathrm{Ba} + {}^{90}_{36}\mathrm{Kr} + 2\,{}^{1}_{0}\mathrm{n}$$

---

### 5.2 Radioactivity 放射性

#### 5.2.1 Detection of radioactivity 放射性的探测

**本底辐射（background radiation）**：即使没有放射源，环境中也始终存在微弱辐射。主要来源：

- 天然来源：岩石和建筑物中的**氡气（radon gas）**、地壳岩石（rocks）、食物和饮料（food and drink）、**宇宙射线（cosmic rays）**；
- 人工来源：医疗照射如 X 光（medical, e.g. X-rays）、核武器试验沉降物与核事故（nuclear fallout / accidents）。

**探测仪器**：常用**盖革–米勒计数管（Geiger–Müller tube / GM tube）**连接计数器（counter）测量**计数率（count rate）**，单位通常为每秒计数（counts/s）或每分钟计数（counts/min）。

> 重要技巧（Extended 常考）：测量放射源前要先测本底计数率，真实计数率 = 测量值 − 本底值（**corrected count rate**）。

#### 5.2.2 The three types of nuclear emission 三种核辐射

| 性质 | α 粒子（alpha particle） | β 粒子（beta particle） | γ 射线（gamma radiation） |
|---|---|---|---|
| 本质 | 氦核 $^{4}_{2}\mathrm{He}$（2 质子 + 2 中子） | 高速电子（high-speed electron），来自核内 | 高频电磁波（electromagnetic radiation） |
| 电荷 | +2 | −1 | 0 |
| 电离能力（ionising effect） | 最强 | 中等 | 最弱 |
| 穿透能力（penetrating ability） | 最弱，一张纸（paper）或几厘米空气即可挡住 | 中等，几毫米铝板（aluminium）挡住 | 最强，需几厘米铅（lead）或厚混凝土才能显著减弱 |
| 在磁场/电场中 | 偏转（小） | 偏转（大，方向与 α 相反） | 不偏转（**not deflected**） |

> 记忆要点：**电离能力越强，穿透能力越弱**——α 粒子大、电荷多，沿途疯狂电离，能量很快耗尽，所以穿不远。
> Extended 要求：会用左手/右手定则判断 α、β 在磁场和电场中的偏转方向，并由偏转大小比较荷质比。注意 β 是电子，偏转方向与正电荷相反。

#### 5.2.3 Radioactive decay 放射性衰变

**衰变的本质**：不稳定的核（**unstable nucleus**）自发地（**spontaneous**——不受温度、压强、化学状态影响）、随机地（**random**——无法预测哪个核、何时衰变）放出辐射变成更稳定的核。

**α 衰变（alpha decay）**：核子数减 4，质子数减 2：

$$^{A}_{Z}\mathrm{X} \rightarrow {}^{A-4}_{Z-2}\mathrm{Y} + {}^{4}_{2}\mathrm{He}$$

例：$^{226}_{88}\mathrm{Ra} \rightarrow {}^{222}_{86}\mathrm{Rn} + {}^{4}_{2}\mathrm{He}$

**β 衰变（beta decay）**：核内一个中子变成一个质子和一个电子，电子被射出。核子数不变，质子数加 1：

$$^{A}_{Z}\mathrm{X} \rightarrow {}^{A}_{Z+1}\mathrm{Y} + {}^{0}_{-1}\mathrm{e}$$

例：$^{14}_{6}\mathrm{C} \rightarrow {}^{14}_{7}\mathrm{N} + {}^{0}_{-1}\mathrm{e}$

> 注意 β 粒子写作 $^{0}_{-1}\mathrm{e}$（或 $^{0}_{-1}\beta$），核子数 0、电荷数 −1，方程两边 $A$、$Z$ 仍守恒。

**γ 发射（gamma emission）**：核释放多余能量，$A$、$Z$ 均不变，常伴随 α 或 β 衰变发生。

> 与中国教材差异提醒：中国选修教材会提到 β⁺ 衰变和中微子，**IGCSE 0625 不要求**，β 衰变只考"中子 → 质子 + 电子"这一种，不要自行加戏。

#### 5.2.4 Half-life 半衰期

**定义（必须会用英文表述）**：**half-life（半衰期）**是放射性同位素样品中**未衰变核的数目减少到一半所需的时间**（the time taken for half the nuclei of that isotope in any sample to decay），也可表述为"计数率/活度降为一半所需的时间"。

常用计算模式——经过 $n$ 个半衰期后：

$$N = N_0 \times \left(\frac{1}{2}\right)^{n}$$

例题：某放射源活度（activity）为 800 counts/s，半衰期 5 天，问 15 天后活度多少？
解：$15 \div 5 = 3$ 个半衰期，$800 \rightarrow 400 \rightarrow 200 \rightarrow 100$ counts/s。

**由图像求半衰期**：在衰变曲线（decay curve）上任取一个计数率值，找到其降为一半时对应的时间差，即半衰期。建议取两段验证。

> Extended 考法：题目给出的计数率含本底辐射，必须**先减去本底**再做半衰期计算。例如本底 20 counts/min，测得 180 降到 100：实际是 160 → 80，恰好一个半衰期。这是最常见的失分陷阱。

**半衰期与用途的匹配**（常考论述）：医学示踪剂（medical tracer）选半衰期较短、发 γ 射线的同位素（能穿出体外被探测、且很快衰减不残留伤害）；烟雾报警器（smoke detector / smoke alarm）用半衰期很长的 α 源（镅-241）；碳-14 用于年代测定（carbon dating）。

#### 5.2.5 Safety precautions 安全防护

电离辐射（ionising radiation）的危害：使细胞中的分子电离，可能杀死细胞或引起**突变（mutation）**导致癌症（cancer）。

减少照射（reduce exposure）的三大原则：

1. **缩短接触时间（reduce exposure time）**；
2. **增大与源的距离（increase distance from the source）**——用镊子（tongs）夹取放射源，绝不直接用手；
3. **屏蔽（shielding）**——放射源存放在**铅容器（lead-lined container）**中，操作人员佩戴防护服或位于铅/混凝土屏障后。

放射性废料（radioactive waste）须密封后深埋处置；放射源不用时立即放回铅盒并锁存。

---

## 三、核心词汇表

| 英文 | 词性 | 中文 | 单元内例句 |
|---|---|---|---|
| nucleus (pl. nuclei) | n. | 原子核 | The nucleus contains protons and neutrons. |
| proton | n. | 质子 | A proton has a positive charge. |
| neutron | n. | 中子 | A neutron has no charge. |
| electron | n. | 电子 | Electrons orbit the nucleus. |
| nucleon | n. | 核子 | Protons and neutrons are nucleons. |
| proton number (Z) | n. | 质子数 | The proton number of uranium is 92. |
| nucleon number (A) | n. | 核子数（质量数） | The nucleon number equals protons plus neutrons. |
| nuclide | n. | 核素 | A nuclide is shown as $^{A}_{Z}X$. |
| isotope | n. | 同位素 | Isotopes have the same proton number but different nucleon numbers. |
| charge | n. | 电荷 | An alpha particle has a charge of +2. |
| ion | n. | 离子 | An atom that loses electrons becomes a positive ion. |
| ionisation | n. | 电离 | Alpha particles cause strong ionisation. |
| ionising radiation | n. | 电离辐射 | Ionising radiation can damage living cells. |
| radioactivity | n. | 放射性 | Radioactivity was detected with a GM tube. |
| radioactive | adj. | 放射性的 | Radium is a radioactive element. |
| radiation | n. | 辐射 | Gamma radiation is an electromagnetic wave. |
| emission | n. | 发射，放出 | There are three types of nuclear emission. |
| alpha particle | n. | α 粒子 | An alpha particle is a helium nucleus. |
| beta particle | n. | β 粒子 | A beta particle is a high-speed electron. |
| gamma radiation | n. | γ 射线 | Gamma radiation is the most penetrating. |
| decay | v./n. | 衰变 | Unstable nuclei decay randomly. |
| spontaneous | adj. | 自发的 | Radioactive decay is a spontaneous process. |
| random | adj. | 随机的 | Decay is random, so we cannot predict which nucleus decays next. |
| unstable | adj. | 不稳定的 | An unstable nucleus emits radiation. |
| half-life | n. | 半衰期 | The half-life of this isotope is 5 days. |
| activity | n. | 活度 | The activity of the source halves every half-life. |
| count rate | n. | 计数率 | The count rate is measured in counts per second. |
| background radiation | n. | 本底辐射 | Background radiation comes from rocks and cosmic rays. |
| Geiger–Müller (GM) tube | n. | 盖革–米勒计数管 | A GM tube detects ionising radiation. |
| detector | n. | 探测器 | The detector records each particle that enters. |
| penetrate | v. | 穿透 | Gamma rays can penetrate thick lead. |
| penetrating ability | n. | 穿透能力 | Alpha has the weakest penetrating ability. |
| absorb | v. | 吸收 | A sheet of paper absorbs alpha particles. |
| deflect | v. | 使偏转 | A magnetic field deflects beta particles. |
| scattering | n. | 散射 | The alpha scattering experiment used gold foil. |
| gold foil | n. | 金箔 | Most alpha particles passed straight through the gold foil. |
| nuclear fission | n. | 核裂变 | Nuclear fission releases neutrons and energy. |
| nuclear fusion | n. | 核聚变 | Nuclear fusion powers the Sun. |
| chain reaction | n. | 链式反应 | The neutrons released can cause a chain reaction. |
| radioactive waste | n. | 放射性废料 | Radioactive waste must be stored safely. |
| shielding | n. | 屏蔽 | Lead shielding protects workers from gamma rays. |
| exposure | n. | （辐射）照射 | Workers must reduce their exposure time. |
| tracer | n. | 示踪剂 | A medical tracer should emit gamma radiation. |
| mutation | n. | 突变 | Radiation can cause mutation in cells. |
| cosmic rays | n. | 宇宙射线 | Cosmic rays contribute to background radiation. |
| radon | n. | 氡 | Radon gas is a natural source of background radiation. |
| lead-lined container | n. | 铅衬容器 | Sources are stored in a lead-lined container. |
| tongs | n. | 镊子，长柄钳 | Use tongs to handle a radioactive source. |

（共 48 词）

---

## 四、单元练习

### Part A: Multiple Choice (Paper 2 style)

**Q1.** Which particles are found in the nucleus of an atom?
A. protons and electrons  B. protons and neutrons  C. neutrons and electrons  D. protons only

**Q2.** A nuclide is represented by $^{23}_{11}\mathrm{Na}$. How many neutrons does it contain?
A. 11  B. 12  C. 23  D. 34

**Q3.** Two nuclides are isotopes of the same element. Which quantities are the same for both?
A. proton number only  B. nucleon number only  C. both proton number and nucleon number  D. neutron number only

**Q4.** Which type of radiation is stopped by a thin sheet of paper?
A. alpha  B. beta  C. gamma  D. all of them

**Q5.** Which statement about radioactive decay is correct?
A. Decay happens faster when the source is heated.
B. Decay is a random and spontaneous process.
C. Decay can be started by shining light on the source.
D. Every nucleus in a sample decays at exactly the same time.

**Q6.** In the alpha scattering experiment, most alpha particles passed straight through the gold foil. What does this show?
A. The nucleus is positively charged.
B. The atom is mostly empty space.
C. Alpha particles are helium nuclei.
D. Electrons orbit the nucleus.

**Q7.** Which row correctly compares alpha and gamma radiation?

| | ionising effect of alpha | penetrating ability of gamma |
|---|---|---|
| A | strong | strong |
| B | strong | weak |
| C | weak | strong |
| D | weak | weak |

**Q8.** A radioactive source has a half-life of 8 hours. Its initial count rate is 1200 counts/s. What is the count rate after 24 hours? (Ignore background radiation.)
A. 600 counts/s  B. 400 counts/s  C. 300 counts/s  D. 150 counts/s

**Q9.** Which is a natural source of background radiation?
A. mobile phone signals  B. radon gas from rocks  C. light from lamps  D. sound from traffic

**Q10.** A nucleus emits a beta particle. What happens to its proton number Z and nucleon number A?
A. Z increases by 1, A unchanged  B. Z decreases by 2, A decreases by 4  C. Z unchanged, A decreases by 1  D. Z increases by 1, A increases by 1

### Part B: Structured Questions (Paper 4 style)

**Q11.** In the alpha particle scattering experiment, a beam of alpha particles was fired at a very thin gold foil.
(a) State **two** observations made in this experiment. [2]
(b) Explain what each observation tells us about the structure of the atom. [2]

**Q12.** Radium-226 ($^{226}_{88}\mathrm{Ra}$) decays by emitting an alpha particle to form an isotope of radon (Rn).
(a) Write down the nuclide equation for this decay. [2]
(b) State how many protons and how many neutrons there are in the radon nucleus formed. [2]

**Q13.** A student measures the count rate near a radioactive source. The detector reads 84 counts/s. With the source removed, the detector reads 4 counts/s.
(a) Explain why the detector still gives a reading when the source is removed. [1]
(b) Calculate the corrected count rate due to the source alone. [1]
(c) After 30 minutes the total reading is 24 counts/s. Calculate the half-life of the source. [3]

**Q14.** A hospital uses a radioactive isotope as a medical tracer inside a patient's body. The isotope is chosen to emit gamma radiation and to have a half-life of about 6 hours.
(a) Explain why a gamma emitter is chosen rather than an alpha emitter. [2]
(b) Explain why a half-life of about 6 hours is suitable. [2]

**Q15.** A technician works with radioactive sources every day.
(a) State **three** precautions the technician should take to reduce the radiation dose received. [3]
(b) Explain why ionising radiation is dangerous to living cells. [2]

---

## 五、练习答案与解析

**Q1. B** —— 原子核由质子和中子组成；电子在核外。

**Q2. B** —— 中子数 $=A-Z=23-11=12$。

**Q3. A** —— 同位素质子数相同、中子数（因而核子数）不同。

**Q4. A** —— α 粒子穿透力最弱，一张纸即可挡住。

**Q5. B** —— 衰变是随机且自发的，不受温度、光照等外界条件影响，A、C、D 全错。

**Q6. B** —— "绝大多数直穿"对应"原子大部分是空的"；大角度偏转才说明核带正电（A 项对应的是另一条现象）。

**Q7. A** —— α 电离能力最强；γ 穿透能力最强。注意"电离强 ↔ 穿透弱"是对同一种射线而言，本题比较的是两种不同射线各自的强项。

**Q8. D** —— $24\div8=3$ 个半衰期：$1200\rightarrow600\rightarrow300\rightarrow150$ counts/s。

**Q9. B** —— 氡气是天然本底辐射的主要来源；A、C、D 都不是电离辐射。

**Q10. A** —— β 衰变中核内一个中子变为质子并放出电子，故 $Z+1$、$A$ 不变（B 是 α 衰变的结果）。

**Q11.** (a) 任答两条：绝大多数 α 粒子直接穿过金箔；少数发生大角度偏转；极少数被反弹（偏转超过 90°）。
(b) 对应解释：直穿 → 原子大部分是空的；大角度偏转/反弹 → 原子中心存在体积极小、质量很大、带正电的核。中文提示：必须"现象—结论"一一对应才能拿满分。

**Q12.** (a) $^{226}_{88}\mathrm{Ra} \rightarrow {}^{222}_{86}\mathrm{Rn} + {}^{4}_{2}\mathrm{He}$（检查：$226=222+4$，$88=86+2$）。
(b) 质子 86 个；中子 $222-86=136$ 个。

**Q13.** (a) 存在本底辐射（来自岩石、宇宙射线等），探测器始终能测到。
(b) $84-4=80$ counts/s。
(c) 30 分钟后源的真实计数率 $=24-4=20$ counts/s。$80\rightarrow40\rightarrow20$ 经过 2 个半衰期，故半衰期 $=30\div2=15$ 分钟。中文提示：忘记减本底是本题最大陷阱。

**Q14.** (a) γ 射线穿透力强，能从体内穿出被体外探测器接收；α 在体内全部被吸收，既测不到又因电离能力最强而严重损伤组织。
(b) 6 小时足够完成检查（有时间成像），又足够短使放射性很快衰减，减少患者长期受照剂量。

**Q15.** (a) 任答三条：缩短接触时间；用镊子/机械臂增大与源的距离；使用铅屏蔽/穿防护装备；源不用时存放于铅容器中。
(b) 电离辐射使细胞内分子电离，可能直接杀死细胞，或使 DNA 发生突变从而诱发癌症。

---

## 六、自学检查清单

完成本单元后，请逐条自检（能做到请打勾）：

- [ ] 我能描述原子的核式模型，并说出 α 粒子散射实验的三条现象与对应结论。 I can describe the nuclear model of the atom and link each observation of the alpha scattering experiment to its conclusion.
- [ ] 我能使用核素记号 $^{A}_{Z}X$，并由它求出质子数、中子数，定义同位素。 I can use nuclide notation to find the numbers of protons and neutrons, and define isotopes.
- [ ] 我能区分核裂变与核聚变，并说出它们各自的能量应用（核电站／太阳）。 I can distinguish nuclear fission from nuclear fusion and state where each releases energy.
- [ ] 我能比较 α、β、γ 三种辐射的本质、电荷、电离能力和穿透能力。 I can compare the nature, charge, ionising effect and penetrating ability of alpha, beta and gamma radiation.
- [ ] 我能写出并配平 α 衰变和 β 衰变的核反应方程。 I can write and balance decay equations for alpha and beta decay.
- [ ] 我能说出本底辐射的主要来源，并在计算中先扣除本底计数率。 I can state the sources of background radiation and correct count rates for background.
- [ ] 我能用数据或衰变曲线计算半衰期，并完成"经过 n 个半衰期"类计算。 I can determine half-life from data or a decay curve and do simple half-life calculations.
- [ ] 我能说出处理放射源的安全措施：缩短时间、增大距离、加屏蔽。 I can state safety precautions: reduce time, increase distance and use shielding.

---

> 备注：本单元几乎不涉及数值物理常量；若其他单元用到重力加速度，0625 大纲取 $g = 9.8\ \mathrm{m/s^2}$，考试中也常用 $10\ \mathrm{m/s^2}$ 近似。
