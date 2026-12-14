# ICE2QR2280G · 30 W 准谐振反激辅源

**Rev B　|　220 VAC / 50 Hz　→　12 V / 2.5 A　|　2026-12-14**

满载电阻 4.8 Ω 时，仿真输出平均 11.983 V、2.497 A、29.92 W。R4 改为 0.68 Ω，反馈分压和变压器匝数保持不变。30 W 为设计目标，尚未验证实物连续带载能力。

[离线 HTML 报告](ICE2QR2280G-30W_仿真报告.html)　·　[嘉立创原理图](../../02_hardware/boards/ICE2QR2280G-30W.pdf)　·　[选型表](../02_hardware/ICE2QR2280G-30W_立创选型.html)　·　[三档测量数据](../../04_simulation/ltspice/results/load_sweep.csv)

## 三档负载结果

| 负载 | 电压均值 | 电流均值 | 功率均值 | 纹波峰峰值 | 频率 | 启动峰值 | 峰值时刻 |
|---|---:|---:|---:|---:|---:|---:|---:|
| 4.8 Ω | 11.9833 V | 2.4965 A | 29.917 W | 8.98 mV | 62.87 kHz | 12.645 V | 17.110 ms |
| 9.6 Ω | 11.9845 V | 1.2484 A | 14.961 W | 2.52 mV | 112.78 kHz | 12.973 V | 10.987 ms |
| 19.2 Ω | 11.9851 V | 0.6242 A | 7.481 W | 0.87 mV | 186.24 kHz | 13.031 V | 9.720 ms |

LTspice 26.2.1，Gear，最大时间步长 100 ns，仿真 0–50 ms。除启动峰值、全程峰值及末值外，统计区间为 40–50 ms。电压取 VOUT_12V 对 SGND，功率取输出电压与负载电流乘积的时间平均值。开关频率按 VGS 上穿 7 V 的平均间隔取倒数，间隔小于 0.5 µs 的重复边沿合并，避免把振铃计为开通。

## 启动与过冲

![三档启动波形](../../04_simulation/ltspice/results/startup_L1.png)

满载在 14.635 ms 首次达到 12 V，17.110 ms 达到 12.645 V，过冲约 5.38%。三档中最高为 19.2 Ω 的 13.031 V，较 12 V 高 8.59%。图中曲线按 1 µs 插值显示，峰值取原始数据。初始直流母线及 VCC 已预充，时间从模型启动算起。

## R4 与逐周期限流

R4 接在 CS 与 PGND 之间。选用国巨 RL2512FK-070R68L，立创编号 C705617，2512、1 W、±1%。按 U1 手册第 10 页公式 5 和图 8，用母线电压、辅助与原边匝比 14/88、R6 的 39 kΩ 在模型内估算 ZC 电流，再用分段表近似典型折返曲线。该模型适用于本次输入和绕组参数。

满载统计窗口内，母线为 288.6–309.1 V，折返上限约 0.730 V，对应 1.074 A。反馈关断阈值最高约 0.611 V，对应 0.899 A，较典型限流值低约 16.3%。这是比较器指令值，实际电流受开通尖峰、消隐和关断延迟影响。不能据此推断最坏条件下的过载点。

![满载开关周期](../../04_simulation/ltspice/results/cycle_L1.png)

图中以 45.001567 ms 为起点，VGS 上穿和下穿 7 V 分别标记开通与关断，I(D3) 回落到 30 mA 标记副边传能结束。一个周期约 15.933 µs，三个区间约为 3.67、11.20、1.06 µs。R4 开通尖峰落在前沿消隐期，不能用整段波形最大值反推持续限流。

## 器件应力与验证范围

| 负载 | VDS 峰值 | 全程 VDS 峰值 | D3 反压峰值 | R3 平均功耗 | R4 平均功耗 | VCC 末值 |
|---|---:|---:|---:|---:|---:|---:|
| 4.8 Ω | 461.1 V | 462.6 V | 53.58 V | 0.451 W | 44.3 mW | 17.007 V |
| 9.6 Ω | 431.4 V | 478.9 V | 53.61 V | 0.301 W | 11.7 mW | 17.007 V |
| 19.2 Ω | 419.9 V | 477.5 V | 53.61 V | 0.250 W | 3.9 mW | 17.007 V |

满载时 D3 正向脉冲峰值约 9.02 A。L2 有效值约 2.50 A，峰值约 2.55 A。按两只并联电容均流、忽略吸收支路，取 I(D3) 与 I(L2) 差值的一半，估算 C8、C9 每只约 1.19 A RMS。R4 功耗按电流平方的时间均值乘 0.68 Ω 计算。

三档 VCC 均从预充的 18.6 V 降至约 17.01 V。50 ms 内未证实辅助绕组能够长期供电。样机需复核 VCC、过载保护、热态磁饱和、钳位尖峰、输出过冲与器件温升。本次未做宽输入扫描、热仿真和安规验证。

## 复现仿真

使用 LTspice 打开 [满载原理图](../../04_simulation/ltspice/QR2280_12V_P7_L1.asc)，右击 J2 位置的 **Rload** 修改阻值。按 Run 重新仿真。额定输入 220 Vac、50 Hz，默认仿真 50 ms。原理图和自定义元件使用相对路径，复制工程时请保留整个 `04_simulation/ltspice` 目录。

| 工况 | 负载 | 原理图 | 直接查看 45 ms 附近的波形 |
|---|---|---|---|
| 30 W · 2.5 A | 4.8 Ω | [满载](../../04_simulation/ltspice/QR2280_12V_P7_L1.asc) | [满载 RAW](../../04_simulation/ltspice/results/switching_L1.raw) |
| 15 W · 1.25 A | 9.6 Ω | [半载](../../04_simulation/ltspice/cases/QR2280_12V_P7_L1_half.asc) | [半载 RAW](../../04_simulation/ltspice/results/switching_L1_half.raw) |
| 7.5 W · 0.625 A | 19.2 Ω | [四分之一负载](../../04_simulation/ltspice/cases/QR2280_12V_P7_L1_quarter.asc) | [四分之一负载 RAW](../../04_simulation/ltspice/results/switching_L1_quarter.raw) |

[原理图预览](../../04_simulation/ltspice/results/schematic_L1.png)　·　[启动与过冲](../../04_simulation/ltspice/results/startup_L1.png)　·　[满载开关周期](../../04_simulation/ltspice/results/cycle_L1.png)　·　[三档数据](../../04_simulation/ltspice/results/load_sweep.csv)　·　[源图引脚对照](../../04_simulation/ltspice/results/pin_check.csv)

![满载 LTspice 原理图](../../04_simulation/ltspice/results/schematic_L1.png)

## 原图与模型的对应关系

本工程按嘉立创 [ACDC / P1](../../02_hardware/boards/sch/ACDC/P1.esch2) 和 [Rev B 原理图](../../02_hardware/boards/ICE2QR2280G-30W.pdf) 重画，保留整流、钳位、变压器、次级整流和反馈的相对位置。原边 PGND 对应 LTspice 的 0，副边 SGND 独立。CY1 跨接两侧，1 GΩ 并联电阻为浮地节点提供数值参考。

- J1 对应正弦源 Vline，J2 对应负载 Rload。RF1 是保险丝 F1 的等效电阻，RRT1 是 RT1 的估算热态电阻。RV1 仅表示正常市电下的漏电和电容。
- T1 采用 ETD29，原边 88 匝、副边 11 匝、辅助绕组 14 匝，同名端为 1、4、6。1.25 mH 原边电感拆成 1.24 mH 励磁电感与 10 µH 串联漏感。漏感、绕组电阻、阻尼、32 pF 寄生电容及滤波器 ESR 是估算值。
- U1 拆为 QR2280_CTL、Rg 和 Q1。U1 的 5 至 8 脚接同一 DRAIN，3、9、10 为 NC。DRV 和 GATE 只用于观察芯片内的等效驱动，10 Ω 是估算的串联栅极电阻。
- 原边 R3 47 kΩ、C2 4.7 nF、D1 UF4007 形成 RCD 钳位。副边 D3 MBR10100 并联 R8 22 Ω 和 C7 1 nF 的串联吸收支路。C8、C9 均为 680 µF，L2 为 2.2 µH，C10、C11 分别为 220 µF、1 µF。
- 反馈从 L2 后的 VOUT_12V 采样。R12 和 R13 为 9.53 kΩ、2.50 kΩ。R11 10 kΩ 串 C12 47 nF，整体与 C13 470 pF 并联。R10 1 kΩ 跨接光耦 LED，R9 2.2 kΩ 供电。未为压低过冲修改这些数值。

- 原理图 D1、D3 的库引脚均为 1 脚阴极、2 脚阳极。模型按阳极到阴极列出节点，分别为 DRAIN → CLAMP、SEC → RECT。C1、C8/C9 的模型 ESR 分别为 350、34 mΩ，L2 模型 DCR 为 18 mΩ，沿用估计值。选型表对应值分别为 550、38、29 mΩ，仿真损耗和纹波仅作估算。

## 查看波形

| 信号 | LTspice 表达式 | 说明 |
|---|---|---|
| 输出 | V(VOUT_12V,SGND) | 输出电压用差分读数 |
| MOS 驱动 | V(GATE,CS) | Q1 的源极为 CS |
| 漏源电压 | V(DRAIN,CS) | 叠加 I(D1) 观察钳位区间 |
| 副边整流 | I(D3)、V(RECT,SEC) | 正向电流与反向电压 |
| 电流与过零 | I(R4)、V(ZC) | 观察限流与谷底检测 |
| 供电与反馈 | V(VCC)、V(FB) | 核对辅助供电和反馈 |
| 峰值电流控制 | V(U1:th)、V(U1:lim) | 比较器关断阈值与折返上限，单位 V |
| 选谷 | V(U1:target)、V(U1:count) | 目标谷序和本次关断后的有效过零计数，1 V 代表一谷 |

`results/` 下的 RAW 为 44.985–45.030 ms 的原始采样切片，同名 PLT 预置 VGS、VDS、D1 电流和 ZC。重新运行会在原理图同目录生成完整 RAW、LOG 等文件。在波形窗口加载 [全程波形设置](../../04_simulation/ltspice/results/startup_L1.plt) 可查看输出、电流、反馈和开关波形。

## 模型范围

1. [控制器与等效元件](../../04_simulation/ltspice/models/QR.lib) 参考 [ICE2QR2280G 手册](../08_reference/Infineon_ICE2QR2280G_Datasheet.pdf) 第 3.3、3.4、4.3 节和 [QR 设计指南](../08_reference/Infineon_AN-PS0053_ICE2QR_Design_Guide.pdf)。行为模型实现 18 V / 10.5 V 欠压锁定、12 ms 分级软启动、峰值电流控制、330 ns 前沿消隐、过零检测和 1 至 7 谷计数。模型固定采用高线选谷阈值，选谷窗口 48 ms，关断计时器超过 42 µs 重启判据后在接近 48 µs 时平滑限幅。驱动级参照 [ICE2QS03G](https://www.infineon.com/assets/row/public/documents/24/49/infineon-ice2qs03g-datasheet-en.pdf#page=21) 估算，不从 VCC 扣除栅极驱动电荷。
2. [功率管模型](../../04_simulation/ltspice/models/P7_LT.lib) 取自 [英飞凌 800 V CoolMOS P7 库](https://www.infineon.cn/assets/row/public/documents/24/50/infineon-power-coolmos-p7-mosfet-800v-spice-simulationmodels-en.zip)。[IPD80R2K4P7](https://www.infineon.com/assets/row/public/documents/24/49/infineon-ipd80r2k4p7-datasheet-en.pdf) 是分立替代器件，导通电阻最大值 2.4 Ω，芯片内置管典型值 2.26 Ω，二者的电容和栅电荷可能不同。适配时将四个串联受控电压源与电容支路按 Q(V) = C × [V − E(V)] 改写为电荷形式。体二极管指数函数自变量超过 40 后按切线延拓，结果表仅统计已保存时间点。
3. U3 使用 [TI TL431 宏模型](../../04_simulation/ltspice/models/TL431.lib) 的标称参数。U2 使用 [Vishay 光耦族模型](../../04_simulation/ltspice/models/BJT_10mA.lib) 近似 PC817B，REL_CTR 设为 1.8，未按实物小电流曲线校准。桥堆、UF4007、ES1D 和 MBR10100 采用估算曲线。
4. 先求带初值的工作点。母线 309 V、VCC 18.6 V、输出 0 V，市电从峰值起步。没有模拟从零充电的高压启动、完整低线控制、完整突发模式、磁饱和、热效应或全部保护逻辑。50 ms 只覆盖首个完整选谷窗口，且该窗口含启动，轻载频率不能作为长期稳态频率。此模型适合检查闭环和波形，不能据此确定硬件耐压、温升或安规裕量。
