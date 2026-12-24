---
title: "电机学习记录：电流采样失准和开尔文四线走线"
published: 2026-12-23
description: "记录在电机 FOC 调试中遇到 V、W 两相采样电流幅值不一致的排查过程，结合 PCB 寄生电阻与开尔文四线走线原理分析根因，并给出软件重新标定采样阻值与后续改板方案。"
image: ""
tags: [FOC, 电机控制, 电流采样, PCB, 开尔文四线, 嵌入式]
category: 技术分享
draft: false
---

## 问题现象：两相采样电流幅值不一致

最近在做电机 FOC（磁场定向控制）调试时，我采用在线两相电流采样方案：在电机的 V、W 两相串联 $10\text{ m}\Omega$ 采样电阻，配合 50 倍增益的电流检测运放采集相电流，U 相电流则根据基尔霍夫电流定律由软件计算得出：

$$
I_U = -(I_V + I_W)
$$

按标称参数计算，这条采样链路的理论灵敏度为：

$$
S = R_{\text{shunt}} \times G = 10\text{ m}\Omega \times 50 = 0.5\text{ V/A}
$$

上电让电机平稳运行后，采集到的三相电流波形如图 1 所示。绿色是实测 V 相电流，蓝色是实测 W 相电流，红色是计算出的 U 相电流。

![FOC 三相电流实测波形：绿色为 V 相，蓝色为 W 相，红色为计算出的 U 相](../../assets/images/foc-current-waveform.png)

*图 1　FOC 运行时的三相电流波形。绿色为 V 相，蓝色为 W 相，红色为计算出的 U 相。*

仔细读图可以看到，三条正弦波并不对称：

| 相别 | 曲线颜色 | 数据来源 | 峰值范围（约） | 估算幅值 |
| --- | --- | --- | --- | --- |
| W 相 | 蓝色 | 硬件实测 | $+0.24 \sim -0.22\text{ A}$ | $\approx 0.23\text{ A}$ |
| V 相 | 绿色 | 硬件实测 | $+0.19 \sim -0.17\text{ A}$ | $\approx 0.18\text{ A}$ |
| U 相 | 红色 | $-(I_V + I_W)$ | $+0.23 \sim -0.20\text{ A}$ | $\approx 0.21\text{ A}$ |

直观上看，**绿色 V 相的幅值明显比蓝色 W 相小一截**，两相幅值相差约 $20\% \sim 28\%$。

这也能直接解释为什么算出来的红色 U 相幅值正好卡在中间：当两相电流相位差 $120^\circ$、但测量幅值分别是 $A_V \approx 0.18\text{ A}$ 和 $A_W \approx 0.23\text{ A}$ 时，软件合成出的 U 相幅值为：

$$
A_U = \sqrt{A_V^2 + A_W^2 - A_V A_W} \approx \sqrt{0.18^2 + 0.23^2 - 0.18 \times 0.23} \approx 0.21\text{ A}
$$

和图 1 中红色波形的实测幅值基本吻合。排查完软件缩放系数和 ADC 配置后，问题最终定位到了 PCB 布局：**采样电阻走线没有严格遵循开尔文四线规范，引入了几毫欧的寄生电阻。**

## 为什么几毫欧寄生电阻会导致这么大的误差

对于常规几千欧的信号电阻，PCB 上几毫欧的走线和焊锡电阻完全可以忽略。但在电流采样里，采样电阻本身只有 $10\text{ m}\Omega$，一旦有额外寄生电阻 $R_{\text{stray}}$ 串联进运放的差分采样环路，运放实际输出的电压就会变成：[TI 低边电流检测 PCB 布局指南（SSZT805）](https://www.ti.com/lit/ta/sszt805/sszt805.pdf)

$$
V_{\text{out}} = I_{\text{phase}} \cdot (R_{\text{shunt}} + R_{\text{stray}}) \cdot G
$$

由此引入的相对增益误差为：

$$
\varepsilon = \frac{R_{\text{stray}}}{R_{\text{shunt}}} \times 100\%
$$

在 $R_{\text{shunt}} = 10\text{ m}\Omega$ 的前提下，**每多串入 $1\text{ m}\Omega$ 寄生电阻，就会带来整整 $10\%$ 的增益误差**。要把一相读数拉高 $20\% \sim 30\%$，只需要多出 $2 \sim 3\text{ m}\Omega$。

在普通 PCB 上，凑出 $2 \sim 3\text{ m}\Omega$ 非常容易：

- **铜箔方块电阻**：常规 $1\text{ oz}$（厚 $35\ \mu\text{m}$）铜箔在 $25\ ^\circ\text{C}$ 下的方块电阻约为 $0.49\text{ m}\Omega/\square$。只要大电流多流过 $3 \sim 4$ 个方块的铜皮（例如长 $3\text{ mm}$、宽 $0.8\text{ mm}$ 的走线），铜箔自身就有约 $1.5 \sim 2.0\text{ m}\Omega$。
- **焊盘与焊锡电阻**：焊料（锡铅或无铅 SAC 合金）的电阻率远高于纯铜，加上焊点厚度和过孔颈缩，很容易再叠加零点几到 $1\text{ m}\Omega$ 的接触电阻。在 ADI 对 $0.5\text{ m}\Omega$ 2512 采样电阻的 $20\text{ A}$ 实测中，仅从大电流主焊盘直接取压、未使用开尔文布局，焊料电阻一项就引入了 **$22.8\%$** 的测量误差；改用优化的四线/开尔文焊盘布局后，误差降到了 **$1\%$ 以内**。[ADI《模拟对话》：改进低值分流电阻的焊盘布局](https://www.analog.com/cn/resources/analog-dialogue/articles/optimize-high-current-sensing-accuracy.html)
- **铜的高温漂**：合金采样电阻的温度系数通常在几十 $\text{ppm}/^\circ\text{C}$ 以内，而纯铜的电阻温度系数高达约 $+3900\text{ ppm}/^\circ\text{C}$（约 $0.39\%/^\circ\text{C}$）。一旦铜皮电阻串进采样环路，板子温升 $50\ ^\circ\text{C}$ 时，这部分寄生阻值还会再涨近 $20\%$，带来随温度漂移的增益误差。

### 对 FOC 闭环控制的影响

在 FOC 中，零点偏置误差（Offset）经 Clarke / Park 变换后会在 $I_d, I_q$ 中引入**一倍电频率**（$1f_e$）纹波；而相电流之间的**增益误差**（Gain Mismatch）经坐标变换后，会在 $I_d, I_q$ 中引入**二倍电频率**（$2f_e$）的交流波动。由于电磁转矩直接与 $I_q$ 成正比，这会导致电机出现二倍频转矩脉动、低速抖动，也会给电流环 PI 控制器增加不必要的调节负担。

## 复盘我的 PCB 布局：为什么 V 相看起来比 W 相小

回到我这块板子的实际 PCB 布局（图 2），上面是 W 相采样电路（运放 `U7`），下面是 V 相采样电路（运放 `U8`），左侧斜放的是 U、V、W 三相电机接线端子。

![我的电机驱动板 V、W 相电流采样电阻与运放 PCB 布局](../../assets/images/foc-shunt-pcb-layout.png)

*图 2　当前板卡的 V、W 相采样电阻及运放（`U7` 为 W 相，`U8` 为 V 相）PCB 走线布局。*

顺着主电流（Force）和采样线（Sense）逐段排查后，原因就非常清楚了：**并不是 V 相真的采小了，而是 W 相把一段大电流铜皮直接串进了采样环路，导致 W 相读数被“虚高”了约 $20\% \sim 30\%$。**

### 1. 主因：W 相（`U7`）的 `W_P` 主电流直接穿过了运放 2 脚

看图 2 上半部分的 W 相采样电阻和 `U7`：

- **1 号焊盘（`W` 侧）**：主电流从焊盘左侧流向电机端子 3 脚，去往 `U7` 3 脚的细采样线从焊盘右上角单独引出，这一侧没有共用大电流走线。
- **2 号焊盘（`W_P` 侧，图中高亮白段）**：来自逆变桥臂的大电流走线从底层蓝色铜皮向上走，经 `U7` 下方的过孔切到顶层红色铜皮后，**并没有先进入采样电阻 2 号焊盘，而是先拐进了 `U7` 的 2 脚，再由 `U7` 2 脚向左经一段较长且进入焊盘前有颈缩的走线连到采样电阻 2 号焊盘**。

这意味着，整条 W 相电流 $I_W$ 必须先经过“`U7` 2 脚 $\leftrightarrow$ 采样电阻 2 号焊盘”这段铜箔和焊点，再流进 $10\text{ m}\Omega$ 采样电阻。`U7` 的 `IN+` 和 `IN-` 之间实际采到的阻抗变成了：

$$
R_{\text{eff,W}} = R_{\text{shunt}} + R_{\text{trace,W\_P}} + R_{\text{solder,W}}
$$

按图 2 中那段高亮走线的长宽比和焊盘连接颈缩估算，大约多串入了 $2 \sim 3\text{ m}\Omega$，于是 W 相等效采样阻值从 $10\text{ m}\Omega$ 变成了约 $12 \sim 13\text{ m}\Omega$，波形幅值自然比真实值高出一截。

### 2. 对比：V 相（`U8`）避开了主干路，但布局仍不够标准

再看图 2 下半部分的 V 相采样电阻和 `U8`：

- `V_P` 大电流从采样电阻**左侧过孔**直接进入 2 号焊盘，电机相线 `V` 从 1 号焊盘**左侧**直接流向电机端子 2 脚。
- 去往 `U8` 2 脚（`V_P`）和 3 脚（`V`）的两条细采样线是从两个焊盘**右侧**单独拉出的，没有承载主电流。

因此 V 相没有像 W 相那样把整段大电流走线串进采样环路，测得的幅值更接近真实电流；两相对比时，就在图 1 里表现为“绿色 V 相看起来比蓝色 W 相小”。

不过严格对照开尔文规范，V 相布局也有两处可以一起修掉的问题：

- 主电流从两焊盘**同侧**（左侧）进出、采样线从右侧外缘引出，电阻焊盘内部存在电流集中偏向左侧的现象，并非标准的对称内侧取压。
- 两根细采样线彼此间距偏大、未紧耦合等长平行走线，且 V、W 两相整体拓扑不对称，后续大电流高频 PWM 开关时两相抗干扰和温漂一致性也会受影响。

## 什么是标准的开尔文四线走线

开尔文连接（Kelvin Connection，又称四线制测量）的核心思想只有一句话：**把承载大电流的功率路径（Force）和提取微弱压降的电压采样路径（Sense）在物理上彻底分离。**

- **Force（大电流路径）**：用宽铜皮把电机相电流送入和送出采样电阻两端。这段路径允许有铜皮压降和焊点压降。
- **Sense（电压采样路径）**：从采样电阻本体焊盘的指定取压点单独拉出两条细线，接到高输入阻抗的电流检测运放 `IN+`、`IN-`。由于运放输入偏置电流极小（通常在微安级），采样线和采样焊点上几乎没有电流流过，压降 $I_{\text{sense}} \cdot R_{\text{sense\_trace}} \approx 0$，运放就能只测出电阻本体的真实压降 $I_{\text{phase}} \cdot R_{\text{shunt}}$。

ADI 在《模拟对话》中给出了经典的开尔文四线路径分离原理图（图 3）：红色箭头表示大电流主路径，蓝色箭头表示极微小的检测电流，焊锡电阻 $R_{\text{SOLDER}}$ 虽然客观存在，但因为被隔绝在检测回路之外，不会叠加入采样电压。[ADI《模拟对话》图 3：开尔文检测](https://www.analog.com/cn/resources/analog-dialogue/articles/optimize-high-current-sensing-accuracy.html)

![ADI 标准开尔文四线检测原理示意图：大电流路径与电压采样路径分离](https://www.analog.com/cn/_/media/images/analog-dialogue/en/volume-46/number-2/articles/optimize-high-current-sensing-accuracy/optimize-high-current-sensing-accuracy_fig_03.jpg)

*图 3　开尔文四线检测中功率电流（红）与检测电流（蓝）的物理分离示意。图源为 [ADI《模拟对话》](https://www.analog.com/cn/resources/analog-dialogue/articles/optimize-high-current-sensing-accuracy.html)。*

对于电机驱动板上最常见的**两端子贴片采样电阻 + 电流检测运放**（如 TI INA240 系列等），TI 在数据手册的开尔文连接规范（Section 9.3.2 Figure 9-7 与 Section 11 Layout Example）中明确给出了推荐与禁止的走线对比。结合本文的 50 倍运放和 $10\text{ m}\Omega$ 电阻，标准走线与图 2 错误走线的对比如图 4 所示：[TI INA240 数据手册：开尔文连接与布局示例](https://www.ti.com/lit/ds/symlink/ina240.pdf#page=23)

![两端子采样电阻的标准开尔文四线走线（推荐）与主电流串入引脚（错误）对比示意图](../../assets/images/kelvin-shunt-routing-comparison.svg)

*图 4　两端子贴片采样电阻接入电流检测运放的标准开尔文走线（左）与主电流绕经运放引脚的错误走线（右）对照。规范参考 [TI INA240 数据手册](https://www.ti.com/lit/ds/symlink/ina240.pdf#page=23)。*

综合 ADI 与 TI 的应用指南，两端子采样电阻在 PCB 布局时应尽量满足下面五条规则：[TI 低阻值分流电阻并联布局最佳实践（ZHCAFZ7）](https://www.ti.com.cn/cn/lit/an/zhcafz7/zhcafz7.pdf) · [TI 电流检测指南（SLYY154B）](https://www.ti.com/lit/eb/slyy154b/slyy154b.pdf)

1. **内侧取压，绝不借道主干路**：`Sense+` 与 `Sense-` 必须从采样电阻两个焊盘**相对的内侧中心**单独引出，禁止从大电流铜皮外侧或中途分叉，更不能让大电流穿过运放引脚后再进电阻焊盘。
2. **紧耦合、等长差分走线**：两根采样线尽量短、等宽等长并紧邻平行布线，减小差分环路面积，利用运放的共模抑制比（CMRR）抵消 PWM 开关磁场耦合噪声。
3. **运放紧贴采样电阻**：电流检测运放尽量靠近采样电阻摆放，电源退耦电容（如 $0.1\ \mu\text{F}$）紧靠芯片电源与地引脚。
4. **功率铜皮与散热对称**：大电流铜皮从电阻两端外侧对称进出，避免焊盘内电流分布不均，也减少两端温差带来的热电势（Thermal EMF）失调。
5. **远离高 $dv/dt$ 干扰源**：采样差分线避开 MOSFET 开关节点、栅极驱动线和大电流相线并行区域；多层板必要时用完整地层隔离。

## 当前解决方案与后续改板规划

### 当前方案：软件分别标定 V、W 相采样电阻阻值

由于这块驱动板已经完成打板、焊接并进入 FOC 调试阶段，现阶段我采用**软件分别标定各相等效采样电阻阻值**的方式来解决两相幅值不一致的问题：不再让 V、W 两相共用同一个标称值 $10\text{ m}\Omega$，而是按各自的实际等效阻抗分别换算相电流：

$$
I_{\text{phase}} = \frac{V_{\text{adc}} - V_{\text{offset}}}{G \cdot R_{\text{shunt,cal}}}
$$

具体标定可以分两种方式进行：

- **方式一：恒流注入实测（推荐，同时校准绝对精度）**。用可调电源设为恒流模式（例如 $1\text{ A}$），分别单相通入 V 相和 W 相采样回路，读取运放输出电压变化量 $\Delta V_{\text{out}}$（或直接读 MCU 的 ADC 差值），按 $R_{\text{eff}} = \Delta V_{\text{out}} / (G \cdot I_{\text{test}})$ 分别算出两相的实际等效阻值填入软件。
- **方式二：按稳态波形幅值比例对齐（快速恢复三相对称）**。在电机空载平稳运行时记录 V、W 两相峰峰值。以本次图 1 的波形为例，V 相走线避开了主干路，相对更接近标称 $10\text{ m}\Omega$；W 相实测幅值约 $0.23\text{ A}$，V 相约 $0.18\text{ A}$，据此可以先把 W 相的软件采样阻值修正为：

$$
R_{\text{shunt,W}} \approx 10\text{ m}\Omega \times \frac{0.23}{0.18} \approx 12.8\text{ m}\Omega
$$

在固件电流解算处，把原来的单一宏定义拆成独立通道参数即可（实际数值以本板实测为准）：

```c
#define CSA_GAIN        50.0f
#define R_SHUNT_V_OHM   0.0100f  // V 相实测等效采样电阻（Ω）
#define R_SHUNT_W_OHM   0.0128f  // W 相实测等效采样电阻（Ω，含串联铜皮寄生）

float i_v = (v_adc_v - v_offset_v) / (CSA_GAIN * R_SHUNT_V_OHM);
float i_w = (v_adc_w - v_offset_w) / (CSA_GAIN * R_SHUNT_W_OHM);
float i_u = -(i_v + i_w);
```

重新标定等效阻值后，V、W 两相的测量幅值会趋于一致，重构出来的 U 相波形也会恢复三相对称，从而大幅减轻由增益失配引起的 $d\text{-}q$ 轴二倍频波动。

需要注意的是，软件标定属于**已打板阶段的实用工程补救**：因为 W 相串入的那段铜皮寄生电阻温度系数高达约 $+3900\text{ ppm}/^\circ\text{C}$，大电流长时间运行、PCB 明显发热后，等效阻值仍会有小幅温漂。常温调试和小电流测试阶段完全够用，但如果要做大功率长期稳定运行，还是要在下一版硬件里从根本上修掉。

### 后续改板：按开尔文四线从硬件根治

1. **切断 W 相大电流借道运放引脚**：把 `W_P` 从底层上来的过孔移到 W 相采样电阻 2 号焊盘外侧（左侧或上方），确保大电流从电阻焊盘外侧直接进出，绝不绕经 `U7` 2 脚。
2. **让 V、W 两相完全对称并采用内侧差分走线**：把两颗采样电阻和 `U7`、`U8` 的相对位置排成一致的镜像/平移结构；功率铜皮从两焊盘外侧对称进出，两条细采样线从焊盘**相对的内侧中心**拉出后紧靠平行直达运放的 2、3 脚。
3. **需要更高精度时升级焊盘或电阻**：如果后续想把增益误差压到 $1\%$ 以内，可以按 ADI 推荐给 2512 两端子电阻画专用的 **4 焊盘 / 6 焊盘开尔文封装**（在 PCB 焊盘上将大电流区与中间取压区做阻焊/开缝隔离），或者直接换用 **4 端子专用开尔文采样电阻**。

## 参考资料

- [ADI《模拟对话》：改进低值分流电阻的焊盘布局，优化高电流检测精度（中文）](https://www.analog.com/cn/resources/analog-dialogue/articles/optimize-high-current-sensing-accuracy.html) · [英文原文](https://www.analog.com/en/resources/analog-dialogue/articles/optimize-high-current-sensing-accuracy.html)
- [Texas Instruments INA240 数据手册（SBOS662C）：Section 9.3.2 & Section 11 开尔文连接与推荐布局](https://www.ti.com/lit/ds/symlink/ina240.pdf#page=23)
- [Texas Instruments 技术文章（SSZT805）：How to Lay Out a PCB for High-performance, Low-side Current-sensing Designs](https://www.ti.com/lit/ta/sszt805/sszt805.pdf)
- [Texas Instruments 应用报告（ZHCAFZ7 / SDAA115）：低阻值电流感应电阻器的并联布局最佳实践](https://www.ti.com.cn/cn/lit/an/zhcafz7/zhcafz7.pdf)
- [Texas Instruments 电子书（SLYY154B）：Simplifying Current Sensing](https://www.ti.com/lit/eb/slyy154b/slyy154b.pdf)
