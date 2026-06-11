# 第四单元 电与磁（Unit 4: Electricity and Magnetism）

> Cambridge IGCSE Physics 0625 自学讲义 · 第 4/6 单元
> 说明：本讲义中重力加速度按 IGCSE 惯例取 $g = 9.8\ \text{m/s}^2$（考试中常按题目要求取 $10\ \text{m/s}^2$）。本单元极少用到 $g$，但请记住这一口径。

---

## 一、单元导读

本单元是 0625 中分值最重的单元之一，分为五大块：磁现象（magnetism）、电学量（electrical quantities）、电路（electric circuits）、用电安全（electrical safety）和电磁效应（electromagnetic effects）。其中电荷、电流、欧姆定律、串并联电路、电功率你在初中已经学过，IGCSE 的深度不超过中国必修三（你高二才会系统学），所以前半部分主要任务是"用英文重学一遍"，重点积累术语。真正的新内容在 4.5：电磁感应、交流发电机、直流电动机和变压器，这些在中国属于选择性必修二的超前内容，但 IGCSE 只要求**定性理解 + 简单计算（变压器公式）**，不涉及法拉第定律的定量计算，难度可控。建议自学用时：精讲 6–8 小时，练习与订正 2–3 小时，电磁效应部分至少占一半时间。

---

## 二、知识点精讲

### 4.1 磁的简单现象（Simple Phenomena of Magnetism）

**磁极（magnetic poles）**：磁体两端磁性最强处，分北极 **N pole (north pole)** 与南极 **S pole (south pole)**。同名磁极相斥（**repel**），异名磁极相吸（**attract**）。

**判断是否为磁体的唯一可靠方法是"排斥"**：吸引（attraction）可能发生在磁体与普通铁块之间，但排斥（repulsion）只可能发生在两个磁体之间。这是 IGCSE 经典考点。

**磁性材料（magnetic materials）**：铁（iron）、钢（steel）、镍（nickel）、钴（cobalt）。区分两类：

| 类型 | 代表 | 特点 | 用途 |
|---|---|---|---|
| **软磁材料 soft magnetic material** | 软铁 soft iron | 易磁化、易退磁 | 电磁铁铁芯、变压器铁芯 |
| **硬磁材料 hard magnetic material** | 钢 steel | 难磁化、磁性持久 | 永磁体 **permanent magnet** |

**感应磁化（induced magnetism / magnetic induction）**：铁钉靠近磁体时被磁化，靠近磁体 N 极的一端变成 S 极（所以被吸引）。注意：这里的 induction 与后面 4.5 的 electromagnetic induction（电磁感应）是两个不同概念，英文撞词，别混淆。

**磁场（magnetic field）**：磁体周围存在磁场，用**磁感线（magnetic field lines）**描述。规定：磁感线在磁体外部由 **N 极指向 S 极**；线越密（closer together）表示磁场越强（stronger field）。磁场方向定义为该点对 N 极所受力的方向。实验上可用小磁针（**plotting compass**）逐点描出磁感线，或撒铁屑（**iron filings**）显示磁场形状。

**电磁铁（electromagnet）**：通电螺线管加软铁芯。与永磁体相比，优点是磁性可通断、强弱可调（改变电流或匝数）。

> 与中国课内差异：中国初中说"磁感线"，IGCSE 写作 magnetic field lines；中国教材也用"N 极指向 S 极"的约定，口径一致。

### 4.2 电学量（Electrical Quantities）

#### 4.2.1 电荷（Electric Charge）

电荷分正电荷（**positive charge**）与负电荷（**negative charge**），单位是库仑（**coulomb, C**）。同种电荷相斥，异种相吸。

**摩擦起电（charging by friction）**：摩擦使**电子（electrons）**从一个物体转移到另一个物体。失去电子的带正电，得到电子的带负电。**只有电子移动，正电荷（原子核）不移动**——这是必考表述。

**导体与绝缘体（conductors and insulators）**：导体（如金属）中存在可自由移动的电子（**free electrons / mobile electrons**）；绝缘体（如塑料、橡胶）中电子不能自由移动。

**电场（electric field）**：带电体周围存在电场，电场方向定义为**正电荷在该点所受力的方向**。需要会画三种电场线（field lines）图样：正点电荷（向外辐射）、负点电荷（向内汇聚）、两块平行带电板之间（匀强电场，平行等距直线，由正板指向负板）。

#### 4.2.2 电流（Electric Current）

**电流（current）**是电荷的流动速率：

$$I = \frac{Q}{t}$$

单位安培（**ampere, A**），$1\ \text{A} = 1\ \text{C/s}$。用**电流表（ammeter）**测量，串联接入电路。

**惯用电流方向（conventional current）**：从电源正极经外电路流向负极，与电子流（**electron flow**）方向相反。中国教材同样如此规定，但 IGCSE 答题时常要求明确写出 "conventional current is from + to −, opposite to electron flow"。

**直流与交流**：**direct current (d.c.)** 方向不变；**alternating current (a.c.)** 方向周期性反转。

#### 4.2.3 电动势与电势差（Electromotive Force and Potential Difference）

这是中国高一学生最需要注意的新概念（中国要到必修三才讲电动势）：

- **电动势（electromotive force, e.m.f., 符号 E）**：电源对**单位电荷**所做的功，$E = \dfrac{W}{Q}$，单位伏特（**volt, V**）。描述"电源提供能量的本领"。
- **电势差（potential difference, p.d., 符号 V）**：电荷通过电路元件时，**单位电荷**转移（耗散）的能量，$V = \dfrac{W}{Q}$。即中国课内所说的"电压"。

> 差异提示：中国初中习惯说"电压（voltage）"，IGCSE 正式术语是 **potential difference (p.d.)**，答卷建议用 p.d.。e.m.f. 针对电源（source），p.d. 针对用电器（component），两者单位相同但物理含义不同。

用**电压表（voltmeter）**测量，与被测元件**并联（in parallel）**。

#### 4.2.4 电阻（Resistance）

$$R = \frac{V}{I}$$

单位欧姆（**ohm, Ω**）。测量方法：电流表串联、电压表并联，由 $R = V/I$ 算出（伏安法，IGCSE 常考实验描述）。

**I–V 图像**：
- **电阻丝/定值电阻（fixed resistor）**：温度不变时 I–V 为过原点直线，电流与电压成正比——即**欧姆定律（Ohm's law）**行为；
- **灯丝（filament lamp）**：温度升高电阻增大，I–V 曲线向 V 轴弯曲（电流增长变慢）。

**电阻与导线几何关系**（Extended 要求定量、Core 定性）：电阻与长度成正比，与横截面积成反比：

$$R \propto \frac{L}{A}$$

#### 4.2.5 电能与电功率（Electrical Energy and Electrical Power）

$$P = IV, \qquad E = IVt$$

结合 $V = IR$ 可得 $P = I^2R = \dfrac{V^2}{R}$。功率单位瓦特（**watt, W**），能量单位焦耳（**joule, J**）。

生活用电计量单位：**千瓦时（kilowatt-hour, kWh）**，$1\ \text{kWh} = 3.6 \times 10^6\ \text{J}$。电费 = 功率(kW) × 时间(h) × 单价。

### 4.3 电路（Electric Circuits）

#### 4.3.1 电路图与元件（Circuit Diagrams and Components）

必须认识并会画的**电路符号（circuit symbols）**：电池 **cell**、电池组 **battery**、电源 **power supply**、开关 **switch**、定值电阻 **fixed resistor**、变阻器 **variable resistor**、灯 **lamp**、电流表 ammeter、电压表 voltmeter、保险丝 **fuse**、热敏电阻 **thermistor**、光敏电阻 **light-dependent resistor (LDR)**、二极管 **diode**、发光二极管 **LED**、继电器 **relay**、电磁铁 electromagnet、电动机 **motor**、发电机 **generator**、变压器 **transformer**。

#### 4.3.2 串联与并联（Series and Parallel Circuits）

**串联（series）**：电流处处相等；总电压等于各元件电压之和；总电阻

$$R = R_1 + R_2$$

**并联（parallel）**：各支路两端电压相等；干路电流等于各支路电流之和；总电阻

$$\frac{1}{R} = \frac{1}{R_1} + \frac{1}{R_2}$$

关键结论（常考定性判断）：**两电阻并联后的总电阻小于其中任何一个**（combined resistance of two resistors in parallel is less than either resistor by itself）。

家庭电路用并联的优点：各用电器独立工作、可独立开关、均获得全额电源电压。

#### 4.3.3 元件的作用与应用（Action and Use of Circuit Components）

- **变阻器（variable resistor / rheostat）**：改变电路电流，如调光。
- **热敏电阻（thermistor）**：温度升高 → 电阻**减小**（IGCSE 只考 NTC 型）。用于温度传感电路。
- **光敏电阻（LDR）**：光照增强 → 电阻**减小**。用于光控电路（路灯）。
- **二极管（diode）**：只允许电流单向通过（one-way），用于整流（rectification，Extended）。
- **继电器（relay）**：用小电流电路控制大电流电路的电磁开关。
- **分压器（potential divider）**：两个电阻串联分配电压，$V_1 = \dfrac{R_1}{R_1+R_2} \times V_{total}$（Extended）。配合 thermistor/LDR 实现自动控制，是 Paper 4 高频考点。

### 4.4 用电安全（Electrical Safety）

**常见危险（hazards）**：绝缘层破损（**damaged insulation**）、电缆过热（**overheating cables**）、潮湿环境（**damp conditions**）、插座过载/电流过大（**excess current from overloading**）。

**保护装置**：
- **保险丝（fuse）**：电流超过额定值（**rated value**）时熔断（melt），切断电路。选择保险丝额定电流应**略大于**用电器正常工作电流。保险丝必须接在**火线（live wire）**上——这样熔断后用电器与高电位断开。
- **断路器（circuit breaker / trip switch）**：作用同保险丝，可复位（reset）、动作更快。
- **接地（earthing / earth wire）**：金属外壳用电器须接地线；若火线碰壳，大电流经地线流走并熔断保险丝，防止人触电（**electric shock**）。
- **双重绝缘（double insulation）**：塑料外壳电器无需地线，符号为回字形（双层方框）。

> 术语对照：live wire 火线、neutral wire 零线、earth wire 地线。中国家庭电压 220 V，英国 230 V，IGCSE 题目常用 230 V。

### 4.5 电磁效应（Electromagnetic Effects）——本单元重点新内容

#### 4.5.1 电磁感应（Electromagnetic Induction）

核心规律（定性）：当导体**切割磁感线（cuts magnetic field lines）**，或穿过线圈的磁场发生**变化（changing magnetic field）**时，导体/线圈中会产生**感应电动势（induced e.m.f.）**；若电路闭合，则产生**感应电流（induced current）**。

增大感应电动势的方法（必背三条）：
1. 更快地运动/更快地改变磁场（move faster）；
2. 使用更强的磁体（stronger magnet）；
3. 增加线圈匝数（more **turns** on the coil）。

方向（Extended）：感应电流的方向总是**反抗引起它的变化**（the induced current opposes the change causing it，即楞次定律 **Lenz's law** 的思想）。例：磁铁 N 极插入线圈，线圈靠近磁铁的一端变为 N 极以阻碍插入。

> 衔接提示：这是中国选择性必修二内容，你尚未学过，但 IGCSE 不要求 $\varepsilon = n\frac{\Delta\Phi}{\Delta t}$ 这类定量计算，只需定性判断"有没有感应、怎样变大、什么方向"。

#### 4.5.2 交流发电机（The a.c. Generator）

结构：在磁场中**旋转的线圈（rotating coil）** + **滑环（slip rings）** + 电刷（**brushes**）。线圈转动切割磁感线产生交变电动势。

输出电压随时间的图像为正弦式曲线，必须会对应：
- 线圈平面**与磁场平行**（即线圈边切割磁感线最快）时，e.m.f. **最大（peak / maximum）**；
- 线圈平面**与磁场垂直**时，e.m.f. 为 **零**；
- 线圈每转一周，e.m.f. 方向反转两次。

#### 4.5.3 电流的磁效应（Magnetic Effect of a Current）

通电导体周围存在磁场。要求会画三种磁场图样：
1. **长直导线（straight wire）**：以导线为圆心的同心圆，用**右手螺旋定则（right-hand grip rule）**判断方向；
2. **平面线圈（flat circular coil）**；
3. **螺线管（solenoid）**：外部磁场形似条形磁体，内部为近似匀强磁场。

电流越大磁场越强；电流反向则磁场反向。应用：继电器（relay）中用小电流通电螺线管吸合衔铁，闭合大电流电路。

#### 4.5.4 通电导体在磁场中受力（Force on a Current-Carrying Conductor）

磁场中的通电导体受力——电动机的原理基础。实验现象：导体在磁场中通电时发生运动；**电流反向或磁场反向，力的方向都反向**。

方向判断用**弗莱明左手定则（Fleming's left-hand rule）**（Extended）：左手拇指、食指、中指互相垂直，**食指（First finger）指磁场 Field**，**中指（seCond finger）指电流 Current**，**拇指（thuMb）指受力/运动 Motion**。

> 重要差异：中国课内的"左手定则"是让磁感线**穿入手心**、四指指电流、拇指指受力——与 Fleming 左手定则结论一致但手势不同。考 IGCSE 请改用 Fleming 版本，答题时按 F-B、C-I、M-F 三指表述。

Extended 还要求：磁场对运动的**带电粒子（charged particles）**也有力的作用（如电子束在磁场中偏转），方向判断同样用左手定则（注意电子流方向与电流方向相反）。

#### 4.5.5 直流电动机（The d.c. Motor）

磁场中的通电线圈受到**转动力偶（turning effect）**：线圈两条平行于转轴的边电流方向相反，受力方向相反，形成转动。

关键部件：**换向器（split-ring commutator）**——每转半圈使线圈中电流方向反转一次，保证线圈持续朝同一方向转动。这是与发电机滑环（slip rings）的本质区别，必考辨析。

增大转动效果的三种方法：增加匝数（more turns）、增大电流（greater current）、使用更强磁场（stronger magnetic field）。

#### 4.5.6 变压器（The Transformer）

结构：**原线圈（primary coil）**、**副线圈（secondary coil）**绕在同一**软铁芯（soft iron core）**上。原理：原线圈通入交流电 → 铁芯中产生变化的磁场 → 副线圈中磁场变化 → 产生感应电动势。**变压器只能用于交流（a.c. only）**——直流不产生变化磁场，无感应。

电压与匝数关系：

$$\frac{V_p}{V_s} = \frac{N_p}{N_s}$$

$N_s > N_p$ 为升压变压器（**step-up transformer**）；$N_s < N_p$ 为降压变压器（**step-down transformer**）。

理想变压器（100% 效率，Extended）：

$$I_p V_p = I_s V_s$$

**高压输电（high-voltage transmission）**的原因（高频简答）：输送同样功率 $P=IV$，电压越高则电流越小，输电线上的发热损耗 $P_{loss} = I^2 R$ 越小，效率越高。

---

## 三、核心词汇表

| 英文 | 词性 | 中文 | 单元内例句 |
|---|---|---|---|
| magnet | n. | 磁体 | A permanent magnet is made of steel. |
| magnetic pole | n. | 磁极 | Like magnetic poles repel each other. |
| attract / repel | v. | 吸引 / 排斥 | Only two magnets can repel each other. |
| magnetic field | n. | 磁场 | The magnetic field is strongest at the poles. |
| field line | n. | 磁感线/电场线 | Field lines point from N to S outside a magnet. |
| soft iron | n. | 软铁 | The core of an electromagnet is made of soft iron. |
| electromagnet | n. | 电磁铁 | An electromagnet can be switched on and off. |
| induced magnetism | n. | 感应磁化 | The nail is attracted because of induced magnetism. |
| charge | n./v. | 电荷；充电/起电 | Charge is measured in coulombs. |
| electron | n. | 电子 | Friction transfers electrons between objects. |
| coulomb (C) | n. | 库仑 | One coulomb passes when 1 A flows for 1 s. |
| conductor | n. | 导体 | A conductor contains free electrons. |
| insulator | n. | 绝缘体 | Plastic is a good insulator. |
| current | n. | 电流 | Current is the rate of flow of charge. |
| conventional current | n. | 惯用电流方向 | Conventional current flows from + to −. |
| ammeter | n. | 电流表 | Connect the ammeter in series. |
| voltmeter | n. | 电压表 | Connect the voltmeter in parallel with the lamp. |
| potential difference (p.d.) | n. | 电势差（电压） | The p.d. across the resistor is 6 V. |
| electromotive force (e.m.f.) | n. | 电动势 | The e.m.f. of the cell is 1.5 V. |
| resistance | n. | 电阻 | Resistance is calculated by R = V/I. |
| ohm (Ω) | n. | 欧姆 | The resistor has a resistance of 10 Ω. |
| resistor | n. | 电阻器 | Add a resistor to reduce the current. |
| filament lamp | n. | 白炽灯（灯丝灯） | The resistance of a filament lamp increases as it heats up. |
| series | n./adj. | 串联 | In a series circuit the current is the same everywhere. |
| parallel | adj. | 并联 | Lamps at home are connected in parallel. |
| circuit diagram | n. | 电路图 | Draw the circuit diagram using standard symbols. |
| switch | n. | 开关 | The switch breaks the circuit. |
| variable resistor | n. | 变阻器 | A variable resistor controls the brightness. |
| thermistor | n. | 热敏电阻 | The resistance of a thermistor decreases as temperature rises. |
| light-dependent resistor (LDR) | n. | 光敏电阻 | An LDR is used in a street-light circuit. |
| diode | n. | 二极管 | A diode allows current in one direction only. |
| relay | n. | 继电器 | A relay uses a small current to switch a large current. |
| potential divider | n. | 分压器 | The potential divider shares the p.d. between two resistors. |
| fuse | n. | 保险丝 | The fuse melts if the current is too large. |
| circuit breaker | n. | 断路器 | A circuit breaker can be reset after it trips. |
| live wire | n. | 火线 | The fuse must be fitted in the live wire. |
| earth wire | n. | 地线 | The earth wire is connected to the metal case. |
| insulation | n. | 绝缘（层） | Damaged insulation can cause electric shock. |
| electromagnetic induction | n. | 电磁感应 | An e.m.f. is induced when the wire cuts field lines. |
| induced e.m.f. | n. | 感应电动势 | A faster movement gives a larger induced e.m.f. |
| generator | n. | 发电机 | An a.c. generator uses slip rings. |
| slip rings | n. | 滑环 | Slip rings keep the coil connected as it rotates. |
| split-ring commutator | n. | 换向器 | The commutator reverses the current every half turn. |
| brush | n. | 电刷 | The brushes press against the commutator. |
| solenoid | n. | 螺线管 | The field inside a solenoid is almost uniform. |
| Fleming's left-hand rule | n. | 弗莱明左手定则 | Use Fleming's left-hand rule to find the force direction. |
| transformer | n. | 变压器 | A transformer only works with a.c. |
| primary / secondary coil | n. | 原/副线圈 | The secondary coil has more turns in a step-up transformer. |
| step-up / step-down | adj. | 升压 / 降压 | A step-down transformer reduces the voltage. |
| turn (of a coil) | n. | （线圈的）匝 | Increase the number of turns to strengthen the field. |

（共 50 个词条）

---

## 四、单元练习

### Part A: Multiple Choice (Paper 2 style)

**Q1.** Two metal bars are brought close together end to end. They repel each other. What can be concluded?
A. Both bars are magnets.
B. Only one bar is a magnet.
C. Neither bar is a magnet.
D. One bar is iron and the other is steel.

**Q2.** A polythene rod becomes negatively charged when rubbed with a cloth. What has happened?
A. Electrons move from the cloth to the rod.
B. Electrons move from the rod to the cloth.
C. Protons move from the cloth to the rod.
D. Protons move from the rod to the cloth.

**Q3.** A charge of 60 C passes a point in a circuit in 2.0 minutes. What is the current?
A. 0.5 A  B. 2.0 A  C. 30 A  D. 120 A

**Q4.** Which statement about a series circuit containing two lamps is correct?
A. The current in each lamp is different.
B. The p.d. across each lamp equals the e.m.f. of the supply.
C. If one lamp breaks, the other stays lit.
D. The current is the same at every point in the circuit.

**Q5.** Two resistors of 6 Ω and 3 Ω are connected in parallel. What is their combined resistance?
A. 2 Ω  B. 4.5 Ω  C. 9 Ω  D. 18 Ω

**Q6.** The temperature of a thermistor increases. What happens to its resistance and to the current in the circuit (supply voltage constant)?
A. resistance increases, current increases
B. resistance increases, current decreases
C. resistance decreases, current increases
D. resistance decreases, current decreases

**Q7.** Why is a fuse fitted in the live wire of a mains plug?
A. So the appliance works at a lower voltage.
B. So that, when the fuse melts, the appliance is disconnected from the high voltage.
C. To stop the neutral wire from overheating.
D. To increase the current to the appliance.

**Q8.** A magnet is pushed into a coil connected to a sensitive ammeter. Which change would NOT increase the induced e.m.f.?
A. pushing the magnet in faster
B. using a stronger magnet
C. using a coil with more turns
D. using thicker insulation on the coil wire

**Q9.** A transformer has 200 turns on the primary coil and 1000 turns on the secondary coil. The input voltage is 12 V a.c. What is the output voltage?
A. 2.4 V  B. 12 V  C. 60 V  D. 240 V

### Part B: Structured Questions (Paper 4 style)

**Q10.** A kettle is rated 230 V, 8.0 A.
(a) Calculate the power of the kettle. [2]
(b) Calculate the energy transferred when the kettle is used for 3.0 minutes. [2]
(c) Fuses of 5 A and 13 A are available. State and explain which fuse should be used. [2]

**Q11.** A 12 V battery is connected to a 4.0 Ω resistor in series with an 8.0 Ω resistor.
(a) Calculate the combined resistance. [1]
(b) Calculate the current in the circuit. [2]
(c) Calculate the p.d. across the 8.0 Ω resistor. [2]
(d) The two resistors are now reconnected in parallel across the same battery. State whether the current from the battery increases or decreases, and explain why. [2]

**Q12.** A student holds a bar magnet above a coil of wire connected to a sensitive voltmeter.
(a) The student drops the magnet so that it falls through the coil. Explain why the voltmeter gives a reading. [2]
(b) State two ways of increasing the reading. [2]
(c) The magnet is now held stationary inside the coil. State the voltmeter reading and explain your answer. [2]

**Q13.** The diagram of a simple d.c. motor shows a rectangular coil in a magnetic field, connected through a split-ring commutator.
(a) Explain why the coil experiences a turning effect when current flows. [2]
(b) State the function of the split-ring commutator. [2]
(c) State two ways of increasing the turning effect of the motor. [2]

**Q14.** Electricity is transmitted from a power station along cables at very high voltage.
(a) A step-up transformer at the power station has 4000 turns on its primary coil and an input of 25 000 V. The output voltage is 400 000 V. Calculate the number of turns on the secondary coil. [2]
(b) Explain why electrical power is transmitted at high voltage. [3]
(c) Explain why a transformer does not work with direct current. [2]

---

## 五、练习答案与解析

**Q1. A** —— 排斥只能发生在两个磁体之间；吸引则不能下结论。经典考点。

**Q2. A** —— 摩擦起电只转移电子；棒带负电说明它**得到**电子，电子由布转移到棒。质子（原子核）永不移动。

**Q3. A** —— $I = Q/t = 60 \div (2.0 \times 60) = 0.5\ \text{A}$。注意把分钟化成秒，单位换算是 Paper 2 常设陷阱。

**Q4. D** —— 串联电路电流处处相等。A 错；B 错（两灯分压）；C 错（串联一断全断）。

**Q5. A** —— $\frac{1}{R} = \frac{1}{6} + \frac{1}{3} = \frac{1}{2}$，$R = 2\ \Omega$。并联总电阻必小于最小的那个电阻（< 3 Ω），可用此规律快速排除 B、C、D。

**Q6. C** —— 热敏电阻温度升高电阻减小；电压不变时由 $I = V/R$ 知电流增大。

**Q7. B** —— 保险丝接火线，熔断后用电器与高电位（火线）断开，人触碰也不会触电。

**Q8. D** —— 增大感应电动势的三种方法：更快、更强磁体、更多匝数。导线绝缘层厚度与感应无关。

**Q9. C** —— $\dfrac{V_s}{V_p} = \dfrac{N_s}{N_p} = \dfrac{1000}{200} = 5$，$V_s = 12 \times 5 = 60\ \text{V}$。

**Q10.**
(a) $P = IV = 8.0 \times 230 = 1840\ \text{W} \approx 1.8\ \text{kW}$。
(b) $E = Pt = 1840 \times 180 = 3.3 \times 10^5\ \text{J}$（时间化为 180 s）。
(c) 选 **13 A**：保险丝额定电流须略大于正常工作电流 8 A；5 A 会在正常使用时熔断。解析：fuse rating slightly above normal current 是标准答案表述。

**Q11.**
(a) $R = 4.0 + 8.0 = 12\ \Omega$。
(b) $I = V/R = 12/12 = 1.0\ \text{A}$。
(c) $V = IR = 1.0 \times 8.0 = 8.0\ \text{V}$。
(d) 电流**增大（increases）**。并联总电阻（$\frac{4 \times 8}{4+8} \approx 2.7\ \Omega$）小于串联（12 Ω），电压不变时电流增大。答题要点：写出"combined resistance decreases, so current increases"。

**Q12.**
(a) 磁铁下落穿过线圈时，穿过线圈的磁场发生变化（线圈切割磁感线），线圈中产生感应电动势，电压表偏转。关键词：**changing magnetic field / cutting field lines → induced e.m.f.**。
(b) 任答两条：用更强的磁体；增加线圈匝数；让磁铁更快地穿过（从更高处落下）。
(c) 读数为**零**。磁铁静止时穿过线圈的磁场不变化，没有切割磁感线，故无感应电动势。"变化"才是产生感应的根本条件。

**Q13.**
(a) 线圈两条边中电流方向相反，在磁场中所受的力方向相反（用 Fleming 左手定则判断），两个反向的力形成转动力偶，使线圈转动。
(b) 换向器每转半圈将线圈中的电流方向反转一次，使线圈受到的转动力矩方向始终相同，保证连续同向旋转。注意与发电机的 slip rings 区分。
(c) 任答两条：增加线圈匝数；增大电流；使用更强的磁场（也可答：加装软铁芯）。

**Q14.**
(a) $\dfrac{N_s}{N_p} = \dfrac{V_s}{V_p} = \dfrac{400\,000}{25\,000} = 16$，$N_s = 4000 \times 16 = 64\,000$ 匝。
(b) 输送功率 $P = IV$ 一定时，电压越高电流越小；输电线发热损耗 $P_{loss} = I^2R$，电流减小使热损耗大幅降低，输电效率更高。三个采分点：high V → small I → small $I^2R$ loss。
(c) 直流电流恒定，铁芯中磁场不变化；副线圈中没有变化的磁场就不会产生感应电动势。变压器依赖**变化的磁场**工作，故只能用交流。

---

## 六、自学检查清单（Self-Check List）

- [ ] 我能解释为什么"排斥"是检验磁体的唯一可靠方法，并画出条形磁体的磁感线。 I can explain why repulsion is the only sure test for a magnet and draw the field lines of a bar magnet.
- [ ] 我能区分 e.m.f. 与 p.d.，并用 $E=W/Q$、$V=W/Q$ 进行计算。 I can distinguish e.m.f. from p.d. and use $E=W/Q$ and $V=W/Q$.
- [ ] 我能熟练运用 $I=Q/t$、$R=V/I$、$P=IV$、$E=IVt$ 解题，并正确换算单位。 I can use the formulas for current, resistance, power and energy with correct units.
- [ ] 我能计算串联和并联电路的总电阻，并说明并联总电阻小于任一支路电阻。 I can calculate combined resistance in series and parallel circuits.
- [ ] 我能描述 thermistor、LDR、diode、relay 的特性及其在控制电路中的应用。 I can describe the action and use of thermistors, LDRs, diodes and relays.
- [ ] 我能解释保险丝接火线和金属外壳接地的原因。 I can explain why the fuse is in the live wire and why metal cases are earthed.
- [ ] 我能说出增大感应电动势的三种方法，并区分发电机的滑环与电动机的换向器。 I can state three ways to increase an induced e.m.f. and distinguish slip rings from a split-ring commutator.
- [ ] 我能用变压器公式 $V_p/V_s = N_p/N_s$ 计算，并解释高压输电减少 $I^2R$ 损耗的原理。 I can use the transformer equation and explain high-voltage transmission.

---

*下一单元预告：Unit 5 Nuclear physics（核物理）——原子模型与放射性，对中国高一学生几乎全是新内容，请预留充足时间。*
