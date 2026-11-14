---
title: "大学物理（下）PPT 期中复习全解：振动、机械波与波动光学"
date: "2026-11-15 00:59:22 +08:00"
category: 课程
tags:
  - 大学物理
  - PPT复习
  - 期中复习
  - 机械振动
  - 机械波
  - 波动光学
description: "按最新 PPT 纲要逐项梳理期中范围，详解振动、行波与驻波、光的干涉衍射和偏振，补齐 Michelson、相干长度、声强级与 Bragg 衍射。含 20 个例题、16 组闭卷自测、8 张示意图及范围验收表。"
cover:
  src: /images/physics-ppt-midterm/cover.svg
  alt: 从单点振动到机械波与波动光学的复习主线
  fit: contain
aigcRate: 100
aigcModels:
  - openai
  - gemini
source: codex
verified: false
---

振动、机械波、波动光学可以沿着一条线来学：**先问一个点如何振动，再问这一状态怎样传播，最后问多个波在相遇处如何叠加。** 贯穿其中的是相位，贯穿计算的是模型的成立条件。

本文以最新导出的《大学物理（下）期中考试核心大纲与全景学习指南》为范围基准，重新组织为适合从头读懂的复习长文。覆盖机械振动、机械波、干涉、衍射、偏振，并纳入这版纲要明确列出的迈克尔孙干涉仪、相干长度、声强级和 X 射线 Bragg 衍射。[^scope]

::: info 三遍读法
第一遍读定义、物理图景和推导，建立知识之间的联系；第二遍先独立完成正文例题，再核对条件和单位；第三遍做文末闭卷自测，用范围清单检查遗漏。折叠框里的解析可以最后打开。
:::

**Interpretation:** 本文的推导、数值例子、示意图与学习建议用于解释纲要。涉及理想化模型时会明确写出条件；“补充”段落服务于理解，考试范围仍以课件和教师通知为准。

## 先看全貌：这次复习需要掌握什么

### 从考点到能力

| 模块 | 纲要覆盖内容 | 学完后应能独立完成 |
| --- | --- | --- |
| 机械振动 | SHM、初相、旋转矢量、能量、同向与正交合成、拍、Lissajous、阻尼、受迫与共振 | 从力或初值写运动方程；判断象限和运动时间；分清三种频率 |
| 机械波 | 波的产生与类型、波函数、图像、能量、球面扩散、声强级、干涉、驻波与模态、Doppler | 从参考点推出任意点状态；用有符号相位差判干涉；计算单次与回波频移 |
| 光的干涉 | 相干、光程、相干长度、双缝、薄片、Lloyd 镜、薄膜、劈尖、牛顿环、Michelson | 识别两束光路；计入反射相位；计算条纹位置、移动和测量量 |
| 光的衍射 | Huygens–Fresnel、半波带、单缝、光栅、缺级、谱线重叠、圆孔分辨、Bragg | 区分暗纹与近似副极大；列出允许级次；辨认几种角的定义 |
| 光的偏振 | 自然光、线偏振、部分偏振、Malus、Brewster、玻璃片堆 | 逐片跟踪入射强度和透振方向；判断反射光偏振与起偏角 |
| 跨章节理解 | 振子与波能量、驻波局部能流、扩展光源、双缝并合、横波偏振与晶体衍射 | 用物理量和边界条件解释现象，避免背一句话代替推理 |

### 符号统一，先减少不必要的混淆

| 符号 | 本文约定 |
| --- | --- |
| $x$、$y$、$A$ | 位移与振幅；$A\ge0$，单位 $\mathrm m$ |
| $T$、$\nu$、$\omega$ | 周期、频率、角频率；$\omega=2\pi\nu=2\pi/T$ |
| $k_s$、$k$ | 弹簧劲度系数与角波数；$k=2\pi/\lambda$ |
| $u$、$v_y$ | 波速与质元振动速度；$v_y=\partial y/\partial t$ |
| $\lambda_0$、$n$ | 真空光波长、折射率；介质中波长 $\lambda_n=\lambda_0/n$ |
| $\Delta L$、$\Delta\phi$ | 光程差、相位差；会先说明比较顺序 |
| $h$、$a$、$d$ | 膜厚、缝宽、缝中心间距或光栅常数；光栅中 $d=a+b$ |
| $D_s$、$D_a$、$f$ | 缝屏距、圆孔直径、透镜焦距 |
| $\beta$、$\Omega$ | 阻尼系数、驱动角频率；避免和光程差或固有频率混用 |

三角函数里的相位用弧度。涉及 $\sin\theta\approx\tan\theta\approx\theta$ 的长度公式，默认近轴小角度；角度较大时应回到三角函数形式。

## 第一篇　机械振动：从受力到相位

### 1. 简谐振动的判据：线性回复力

简谐振动（Simple Harmonic Motion，SHM）满足

$$
F=-k_sx,\qquad \ddot x+\omega_0^2x=0,
\qquad \omega_0^2=\frac{k_s}{m}.
$$

这里的 $x$ 从**稳定平衡位置**量起。回复力方向与位移相反，大小与位移成正比。周期性本身不能保证 SHM：运动的具体时间规律也必须满足这个方程。

对于水平弹簧，平衡位置就是无外加恒力时的原长位置；对于竖直弹簧，先由 $k_sz_e=mg$ 找出平衡伸长，再令 $x=z-z_e$，方程为

$$
m\ddot z=mg-k_sz
\quad\Longrightarrow\quad m\ddot x=-k_sx.
$$

所以理想线性弹簧的重力只改变平衡位置，周期仍为 $T=2\pi\sqrt{m/k_s}$。这是建模时“先找平衡点”的原因。[OpenStax：SHM 与竖直弹簧](https://openstax.org/books/university-physics-volume-1/pages/15-1-simple-harmonic-motion)

对小角度单摆，切向运动方程为

$$
ml\ddot\theta=-mg\sin\theta
\approx-mg\theta,
\qquad \omega_0\approx\sqrt{g/l},
\quad T\approx2\pi\sqrt{l/g}.
$$

用到的是 $\sin\theta\approx\theta$，因此角度须以弧度计且足够小。大幅单摆不能直接按这个近似计算精确周期。

**Interpretation:** 陌生振动题也可以依次做三件事：确定平衡点，选偏离平衡点的坐标，再把净力写成 $-k_{\mathrm{eff}}x$。若只能在平衡附近这样写，得到的是小振动近似。

### 2. 位移、速度和加速度：同一状态的三种描述

统一写成

$$
x=A\cos\psi,\qquad \psi=\omega_0t+\varphi.
$$

逐次求导：

$$
v=-A\omega_0\sin\psi
=A\omega_0\cos(\psi+\pi/2),
$$

$$
a=-A\omega_0^2\cos\psi=-\omega_0^2x.
$$

$A$ 决定最大位移；$\nu$ 表示每秒全振动次数；$\omega_0$ 表示相位每秒增加的弧度数；$\varphi$ 表示零时刻状态。初相可相差 $2\pi$ 的整数倍，选 $(-\pi,\pi]$ 只是表示约定。

| 状态 | 速度 | 加速度 | 能量特征 |
| --- | --- | --- | --- |
| $x=+A$ | $0$ | 指向负方向，大小最大 | 势能最大 |
| $x=0$ | 大小为 $A\omega_0$ | $0$ | 动能最大 |
| $x=-A$ | $0$ | 指向正方向，大小最大 | 势能最大 |

“速度为零”不等于“受力为零”。端点是瞬时转向处，回复力恰好最大。相位相差 $\pi/2$ 也不意味着两个量的数值可以不顾单位直接相比。

### 3. 初始条件怎样决定振幅和初相

由

$$
x_0=A\cos\varphi,\qquad v_0=-A\omega_0\sin\varphi
$$

平方相加，得到

$$
A=\sqrt{x_0^2+\left(\frac{v_0}{\omega_0}\right)^2}.
$$

再联合正弦、余弦的符号确定象限：

$$
\varphi=\operatorname{atan2}\!\left(-\frac{v_0}{\omega_0},x_0\right).
$$

只计算 $\arctan[-v_0/(\omega_0x_0)]$ 会丢失象限，而且 $x_0=0$ 时该比值不存在。若 $A=0$，系统静止，初相没有物理意义。

::: note 例题 1｜用初值反求振动方程
质量 $m=0.20\,\mathrm{kg}$，劲度系数 $k_s=20\,\mathrm{N/m}$。零时刻 $x_0=-0.030\,\mathrm m$、$v_0=+0.40\,\mathrm{m/s}$。

$\omega_0=10\,\mathrm{rad/s}$，$A=\sqrt{0.030^2+0.040^2}=0.050\,\mathrm m$。

$\cos\varphi=-0.6$、$\sin\varphi=-0.8$，矢量在第三象限，可取 $\varphi=-2.2143$，所以

$$
x=0.050\cos(10t-2.2143)\,\mathrm m.
$$

回代求导检查 $v(0)=+0.40\,\mathrm{m/s}$，象限判断才算完成。
:::

### 4. 旋转矢量：把运动时间换成转角

令长度为 $A$ 的辅助矢量以 $\omega_0$ 逆时针转动，其在水平轴的投影就是 $x=A\cos\psi$。辅助矢量在上半圆时，投影向左，$v<0$；在下半圆时投影向右，$v>0$。注意真实质点沿直线运动，圆周运动只是几何表示。

![旋转矢量与四个特殊相位](/images/physics-ppt-midterm/phasor.svg "先用位移和速度圈定矢量，再沿逆时针方向数转角")

从状态 1 到状态 2，若相位按实际时间向前增加 $\Delta\psi>0$，则

$$
\Delta t=\frac{\Delta\psi}{\omega_0}
=\frac{\Delta\psi}{2\pi}T.
$$

同一位置对应两个速度方向，不能只凭 $\cos\psi=x/A$ 选一支反余弦。所谓最短时间，是满足**目标位置和运动方向**的最小正转角。

::: note 例题 2｜为什么同样走半个振幅，时间不一样
从 $x=+A$ 静止释放。首次到 $x=A/2$ 时 $\psi=\pi/3$，故用时 $T/6$；再首次到平衡位置时 $\psi=\pi/2$，这一段只用 $T/12$。

两段路程同为 $A/2$，时间却不同，因为向平衡位置运动时速度逐渐增大。
:::

### 5. 振动能量：参考点和周期要分清

以平衡位置的有效势能为零：

$$
E_p=\frac12k_sx^2=\frac12k_sA^2\cos^2\psi,
\qquad E_k=\frac12mv^2=\frac12k_sA^2\sin^2\psi,
$$

$$
E=E_k+E_p=\frac12k_sA^2,
\qquad \overline E_k=\overline E_p=\frac E2.
$$

由于平方函数的周期为 $\pi$，两种能量的变化周期为 $T/2$。位移的周期是 $T$，不要把能量周期直接当成振动周期。

竖直弹簧的 $\frac12k_sx^2$ 表示弹性势能与重力势能相加、去掉常数后的有效势能；它不是把弹簧相对原长的伸长量省略不管。

[OpenStax：Energy in SHM](https://openstax.org/books/university-physics-volume-1/pages/15-2-energy-in-simple-harmonic-motion) 可用于核对上述能量图景。

从能量还可以得到

$$
v^2=\omega_0^2(A^2-x^2),
\qquad E_k=E_p\Longleftrightarrow |x|=\frac A{\sqrt2}.
$$

一个周期内共有四次动、势能相等，不是两次。以上代数关系也可用来避开求初相直接计算某处速率。

### 6. 同向同频合成：相加的是矢量

设 $x_j=A_j\cos(\omega t+\varphi_j)$。把余弦展开后，合位移为

$$
x=C\cos\omega t-S\sin\omega t,
$$

其中 $C=\sum_jA_j\cos\varphi_j$、$S=\sum_jA_j\sin\varphi_j$，故

$$
A=\sqrt{C^2+S^2},\qquad \varphi=\operatorname{atan2}(S,C).
$$

对两个振动：

$$
A^2=A_1^2+A_2^2+2A_1A_2\cos(\varphi_2-\varphi_1).
$$

同相时 $A=A_1+A_2$；反相时 $A=|A_1-A_2|$；相差 $\pi/2$ 时 $A=\sqrt{A_1^2+A_2^2}$。只有等幅反相才完全抵消。

::: note 例题 3｜相差 120° 的两个等幅振动
$x_1=0.020\cos\omega t$、$x_2=0.020\cos(\omega t+2\pi/3)$。两矢量和的长度为 $0.020\,\mathrm m$，方向为 $\pi/3$：

$$
x=0.020\cos(\omega t+\pi/3)\,\mathrm m.
$$

合振幅既不是两者之和，也不是“不同相就减去”。
:::

### 7. 不同频率与拍：强弱变化的周期

等幅、同初相且频率接近的两振动满足

$$
x=2A\cos\!\left(\frac{\omega_2-\omega_1}{2}t\right)
\cos\!\left(\frac{\omega_1+\omega_2}{2}t+\varphi\right).
$$

快速因子对应平均角频率 $\overline\omega=(\omega_1+\omega_2)/2$，非负振幅包络为

$$
A_{\mathrm{env}}(t)=2A\left|\cos\!\left(\frac{\omega_2-\omega_1}{2}t\right)\right|.
$$

因此

$$
\nu_{\mathrm{beat}}=|\nu_2-\nu_1|,
\qquad T_{\mathrm{beat}}=\frac1{|\nu_2-\nu_1|}.
$$

绝对值使包络周期比带正负号的慢余弦周期小一半。若 $\nu_1=80\,\mathrm{Hz}$、$\nu_2=83\,\mathrm{Hz}$，每秒出现三轮强弱变化，拍周期为 $1/3\,\mathrm s$。这个合运动一般不能视为一个具有恒定振幅的 SHM。

### 8. 正交合成与 Lissajous 图形

令 $x=A_x\cos\omega t$、$y=A_y\cos(\omega t+\delta)$。消去时间得到

$$
\frac{x^2}{A_x^2}+\frac{y^2}{A_y^2}
-\frac{2xy}{A_xA_y}\cos\delta=\sin^2\delta.
$$

| 相位差 | 轨迹 | 如何判断 |
| --- | --- | --- |
| $0$ | 正斜率直线 | $y/A_y=x/A_x$ |
| $\pi$ | 负斜率直线 | $y/A_y=-x/A_x$ |
| $+\pi/2$ | 轴对齐椭圆；等幅时为圆 | 从 $(A_x,0)$ 出发向下，顺时针 |
| $-\pi/2$ | 同形椭圆或圆 | 从 $(A_x,0)$ 出发向上，逆时针 |
| 其他非退化值 | 一般倾斜椭圆 | 用上式，旋向再看一个点的速度 |

转向结论依赖 $\delta=\varphi_y-\varphi_x$ 的定义。若题目用正弦或交换相位顺序，要重新检查初始速度。

频率不同时形成 Lissajous 图形。若 $\omega_x/\omega_y=p/q$ 为最简正整数比，令 $\omega_x=p\Omega_c$、$\omega_y=q\Omega_c$，则两坐标经过 $2\pi/\Omega_c$ 后都回到原状态，轨迹闭合。频率比无理时无共同周期。依图数切点的口诀会受轴、相位及重合点影响；先写两个频率的共同周期更稳妥。

### 9. 阻尼：振幅衰减和能量衰减不一样

线性黏滞阻力 $F_r=-C\dot x$ 导致

$$
\ddot x+2\beta\dot x+\omega_0^2x=0,
\qquad \beta=\frac C{2m}.
$$

| 条件 | 响应形式 | 主要特征 |
| --- | --- | --- |
| $0<\beta<\omega_0$ | $x=A_0e^{-\beta t}\cos(\omega_dt+\varphi)$ | 欠阻尼，$\omega_d=\sqrt{\omega_0^2-\beta^2}$ |
| $\beta=\omega_0$ | $x=(c_1+c_2t)e^{-\beta t}$ | 临界阻尼，无持续往复振荡 |
| $\beta>\omega_0$ | 两个衰减实指数之和 | 过阻尼，无持续往复振荡 |

临界阻尼常用于兼顾快速回稳与抑制振荡；“最快”是针对给定系统及通常回稳条件的工程描述，并不表示任意初始速度下都不会穿越平衡点。[OpenStax：Damped Oscillations](https://openstax.org/books/university-physics-volume-1/pages/15-5-damped-oscillations)

精确的瞬时机械能满足

$$
\frac{\mathrm dE}{\mathrm dt}=-C\dot x^2\le0.
$$

它不必每一瞬间严格等于 $E_0e^{-2\beta t}$。弱阻尼下，周期平均能量近似按 $e^{-2\beta t}$ 衰减；相隔整周期的对应相位能量也有同样的指数比。振幅包络则严格为 $A_0e^{-\beta t}$。

::: note 例题 4｜衰减时间怎样比较
弱阻尼振动的振幅降为原来的 $80\%$ 用了 $60\,\mathrm s$。

$\beta=\ln(1/0.8)/60=3.719\times10^{-3}\,\mathrm{s^{-1}}$。同样降到 $80\%$ 的周期平均能量只需 $30\,\mathrm s$；而 $60\,\mathrm s$ 后能量约剩 $0.8^2=64\%$。区分“减少百分之几”和“剩下百分之几”。
:::

#### 黏滞小球模型怎样给出阻尼系数

纲要还用球形摆锤说明阻尼来源。低 Reynolds number 的 Stokes 模型中，$C=6\pi\eta r$，球质量 $m=(4/3)\pi r^3\rho_s$，所以

$$
\beta=\frac{C}{2m}=\frac{9\eta}{4\rho_sr^2}.
$$

$\eta$ 是流体动力黏度，$\rho_s$ 是球的密度。先检验模型的低速、低 Reynolds number 条件，再由 $\beta/\omega_0$ 判断是否弱阻尼。空气阻力不总是线性，不能把这个表达式当成任意摆速下的通式。

### 10. 受迫振动和共振：区分三个频率

外力 $F_0\cos\Omega t$ 对应

$$
\ddot x+2\beta\dot x+\omega_0^2x=\frac{F_0}{m}\cos\Omega t.
$$

瞬态衰减后，稳态可写成 $x=B\cos(\Omega t-\delta_f)$：

$$
B(\Omega)=\frac{F_0/m}{\sqrt{(\omega_0^2-\Omega^2)^2+4\beta^2\Omega^2}},
$$

$$
\delta_f=\operatorname{atan2}(2\beta\Omega,\omega_0^2-\Omega^2).
$$

稳态频率由驱动决定。低频位移近同相，高频近反相，在 $\Omega=\omega_0$ 时落后 $\pi/2$。通过让分母平方对 $\Omega$ 的导数为零，可以得到非零的位移共振峰位置：

$$
\Omega_r=\sqrt{\omega_0^2-2\beta^2},
\qquad \beta<\frac{\omega_0}{\sqrt2}.
$$

若不满足这个条件，没有非零频率的位移峰。固有频率 $\omega_0$、欠阻尼频率 $\omega_d$、位移共振频率 $\Omega_r$ 各有定义，弱阻尼时才数值接近。在线性模型中，速度振幅与平均吸收功率的峰位为 $\Omega=\omega_0$。[OpenStax：Forced Oscillations](https://openstax.org/books/university-physics-volume-1/pages/15-6-forced-oscillations)

**Interpretation:** 这里的峰位差异可以直接由上面的响应函数求导验证。若题目只说“共振”，应先确认它问的是位移、速度还是吸收功率。

弱阻尼品质因数 $Q\approx\omega_0/(2\beta)$ 衡量衰减慢、共振峰尖锐的程度。$\beta\to0$ 的理想共振极限要谨慎：恰好共振且完全无阻尼时，响应随时间增长，不存在有限振幅的稳态解。

## 第二篇　机械波：让相位在空间传播

### 11. 波的产生、横波纵波与波速

机械波需要扰动源以及能把扰动传给邻近位置的介质。介质质元主要在各自平衡位置附近运动，向远处传递的是扰动和能量；不能把波峰的移动当成同一个质元迁移。

横波的质元振动方向垂直于传播方向，纵波则平行。绷紧弦上的小振幅波是横波，流体中的体声波是纵波；不能由此断言液体表面不存在横向运动，表面波有自己的边界机制。

波的三个基本量满足

$$
u=\lambda\nu=\frac\lambda T,\qquad k=\frac{2\pi}{\lambda},\qquad \omega=uk.
$$

这里左侧的 $u$ 是波速。波通过静止介质界面时，稳态驱动频率通常保持不变，波速变了，波长随之改变。理想弦波的 $u=\sqrt{F_T/\mu}$，其中 $F_T$ 为张力、$\mu$ 为线密度；流体小振幅声速为 $u=\sqrt{B/\rho}$，$B$ 为体积弹性模量。不同模型的弹性参数不能互换。

### 12. 从传播延迟写出波函数

参考点在 $x=x_0$，振动为 $y(x_0,t)=A\cos(\omega t+\varphi_0)$。向右传播时，右侧位置收到的是参考点更早的状态：

$$
y(x,t)=y\!\left(x_0,t-\frac{x-x_0}{u}\right)
=A\cos[\omega t-k(x-x_0)+\varphi_0].
$$

向左传播则是

$$
y(x,t)=A\cos[\omega t+k(x-x_0)+\varphi_0].
$$

在时间项写成 $+\omega t$ 的约定下，空间项负号对应右行，正号对应左行。更通用的判断是保持相位不变：$\mathrm d\psi=0$，解出相位位置的 $\mathrm dx/\mathrm dt$。[OpenStax：Mathematics of Waves](https://openstax.org/books/university-physics-volume-1/pages/16-2-mathematics-of-waves)

如果波源从某一时刻才开始运动，波前尚未到达的位置不能无条件套用已经建立的周期波函数。上述形式描述波已经到达后的理想稳态区域。

::: note 例题 5｜波源不在原点
$x_0=0.40\,\mathrm m$ 处的振动为 $y=0.010\cos(20\pi t+\pi/6)\,\mathrm m$，波以 $u=2.0\,\mathrm{m/s}$ 向右传播。

$\nu=10\,\mathrm{Hz}$，$\lambda=0.20\,\mathrm m$，$k=10\pi\,\mathrm{rad/m}$。波函数为

$$
y=0.010\cos[20\pi t-10\pi(x-0.40)+\pi/6]\,\mathrm m.
$$

$x=0.45\,\mathrm m$ 比参考点落后 $k(0.05)=\pi/2$，所以当地初相为 $-\pi/3$。若直接把 $x$ 写成原点距离，会遗漏参考点相位。
:::

### 13. 波形图、振动图和质元速度

| 图或物理量 | 固定什么 | 横轴或计算方式 |
| --- | --- | --- |
| 波形图 $y(x,t_0)$ | 时刻 | 横轴是位置，读出空间周期 $\lambda$ |
| 振动图 $y(x_0,t)$ | 位置 | 横轴是时间，读出时间周期 $T$ |
| 质元速度 $v_y$ | 某位置，随时间求导 | $v_y=\partial_ty$ |
| 质元加速度 $a_y$ | 同上 | $a_y=\partial_t^2y=-\omega^2y$ |
| 波速 $u$ | 追踪同一相位 | $u=\omega/k$，与 $v_y$ 含义不同 |

右行波 $y=f(x-ut)$ 满足

$$
\partial_ty=-u\partial_xy;
$$

左行波则为 $\partial_ty=+u\partial_xy$。所以右行波在波形图的上升斜坡处，质元此刻向下；下降斜坡处，质元向上。

![右行波的两张快照与固定质元](/images/physics-ppt-midterm/traveling-wave.svg "同一个横坐标上的点上下运动，整条波形向右平移")

波峰处 $v_y=0$，但 $a_y$ 向下且大小最大；平衡位置处 $a_y=0$，但 $|v_y|$ 最大。区分“波峰向哪里走”和“此处质元往哪里动”是图像题的核心。

从波形反写方程时，可以先读 $A$、$\lambda$，用 $u$ 求 $\omega$，选传播方向符号，最后用某点位移与速度确定初相。只有单张波形图、没有传播方向或速度信息时，通常不能唯一确定时间演化。

### 14. 时空相位差：用一条式子统一

右行简谐波 $\psi=\omega t-kx+\varphi$ 的两事件相位差为

$$
\Delta\psi=\omega(t_2-t_1)-k(x_2-x_1).
$$

同一位置只剩 $\omega\Delta t$；同一时刻只剩 $-k\Delta x$；沿波以 $\Delta x=u\Delta t$ 跟随同一相位时，差为零。沿右行波向右走，相位在同一时刻递减，也就是离参考波源更远的点滞后。

两点同相要求 $\Delta x=m\lambda$，反相要求 $\Delta x=(m+1/2)\lambda$，但这两个距离条件是针对**同一时刻、同一行波**而言。

补充：波函数是具体解；波动方程是介质的演化规律。理想一维波满足

$$
\partial_t^2y=u^2\partial_x^2y.
$$

$A\cos(\omega t-kx+\varphi)$ 只有在 $\omega=uk$ 时满足这个方程。驻波也是该方程的解，不能把“满足波动方程”直接等同于“是单向行波”。

### 15. 行波能量：为何动能和势能同时最大

先用弦模型看清能量来源。小振幅弦波的单位长度动、势能为

$$
\varepsilon_k=\frac12\mu(\partial_ty)^2,
\qquad \varepsilon_p=\frac12F_T(\partial_xy)^2.
$$

取 $y=A\cos(\omega t-kx)$，并用 $F_T=\mu u^2$、$\omega=uk$：

$$
\varepsilon_k=\varepsilon_p
=\frac12\mu\omega^2A^2\sin^2(\omega t-kx).
$$

因此对这种**单向简谐行波**，动能与弹性势能同相，质元过平衡位置时都最大，在位移极值处都为零。这与单个弹簧振子不同：弦上势能来自相邻点的相对形变 $\partial_xy$，不是来自当地的位移平方 $y^2$。[OpenStax：Energy and Power of a Wave](https://openstax.org/books/university-physics-volume-1/pages/16-4-energy-and-power-of-a-wave)

**Interpretation:** 当地微元并不封闭，邻近弦段不断对它做功。微元能量变化来自能流差，所以当地能量不守恒与整个理想系统能量守恒并不矛盾。这个结论不能无条件推广为驻波或任意多波叠加场的动、势能处处相等。

相应的体积描述中，若 $A$ 为介质位移振幅，理想平面简谐行波有

$$
\overline w=\frac12\rho\omega^2A^2,
\qquad I=\overline wu=\frac12\rho\omega^2A^2u,
\qquad \overline P=IS.
$$

$w$ 单位 $\mathrm{J/m^3}$，$I$ 单位 $\mathrm{W/m^2}$，$P$ 单位 $\mathrm W$。弦的线密度 $\mu$ 则给出 $\overline P=\frac12\mu\omega^2A^2u$，它是功率而不是每平方米的强度。

### 16. 球面扩散、声强级与超声

无吸收、各向同性点源辐射时，总功率穿过各半径球面保持不变：

$$
I(r)=\frac{\overline P}{4\pi r^2},
\qquad \frac{I_2}{I_1}=\frac{r_1^2}{r_2^2},
\qquad A(r)\propto\frac1r.
$$

平面波理想化中不发生这样的几何扩散，不能一见波动就套 $1/r^2$。实际介质若存在吸收，还需另计衰减。

声强级定义为

$$
L_I=10\log_{10}\!\left(\frac I{I_{\mathrm{ref}}}\right)\,\mathrm{dB},
\qquad I_{\mathrm{ref}}=10^{-12}\,\mathrm{W/m^2}.
$$

两处声强级的差为 $\Delta L_I=10\log_{10}(I_2/I_1)$。同介质、同频率下 $I\propto A^2$，也可写 $\Delta L_I=20\log_{10}(A_2/A_1)$。独立非相干声源先加声强再取对数，不能把 dB 数字直接相加。[OpenStax：Sound Intensity](https://openstax.org/books/university-physics-volume-1/pages/17-3-sound-intensity)

::: note 例题 6｜距离和分贝如何相连
同一球面声波在 $r_1=2.0\,\mathrm m$ 处为 $70\,\mathrm{dB}$。忽略吸收，到 $r_2=8.0\,\mathrm m$ 时声强为原来的 $1/16$，声强级下降 $10\log_{10}16=12.04\,\mathrm{dB}$，约为 $57.96\,\mathrm{dB}$。

反过来，两台独立等强声源同时工作，声强翻倍，只增加约 $3.01\,\mathrm{dB}$。
:::

通常把低于约 $20\,\mathrm{Hz}$ 称为次声、高于约 $20\,\mathrm{kHz}$ 称为超声，中间是人耳常用可闻范围。超声在同介质中波长短，给定孔径下更易形成窄波束；但“频率高”本身不能保证功率更大或穿透更强，后两者还取决于振幅、介质吸收和工作条件。

### 17. 两波干涉：初相差必须跟传播相位一起算

若波源到观察点的距离分别为 $r_1,r_2$，取

$$
\Delta\phi=\phi_2(P)-\phi_1(P)
=(\varphi_2-\varphi_1)-\frac{2\pi}{\lambda}(r_2-r_1).
$$

这条式子先算出两束波**抵达同一点时**的相位差，再决定如何叠加：

$$
A_P^2=A_1^2+A_2^2+2A_1A_2\cos\Delta\phi,
$$

$$
I_P=I_1+I_2+2\sqrt{I_1I_2}\cos\Delta\phi.
$$

后式用于相干、同偏振或同振动方向、同介质的标量叠加模型。稳定图样要求频率相同、相对相位稳定；横波还需要可相互投影的振动分量，正交偏振分量不产生通常的干涉交叉项。

相长：$\Delta\phi=2m\pi$；相消极小：$\Delta\phi=(2m+1)\pi$。只有 $I_1=I_2$ 时极小强度才为零。若两波源不同初相，即使波程差为整数波长，也不必相长。

::: note 例题 7｜有初相差的两波相遇
$\lambda=0.80\,\mathrm m$，波源 2 初相超前波源 1 为 $\pi/2$，到观察点的路程多 $0.20\,\mathrm m$。

$$
\Delta\phi=\frac\pi2-\frac{2\pi}{0.80}(0.20)=0.
$$

两束波抵达时同相。若该点分振幅为 $2.0\,\mathrm{mm}$ 与 $3.0\,\mathrm{mm}$，合振幅为 $5.0\,\mathrm{mm}$。源初相超前与传播多走的相位滞后恰好抵消。
:::

### 18. 驻波：固定波节与分段相位

两列反向、同频、等幅相干波

$$
y_1=A\cos(\omega t-kx),\qquad y_2=A\cos(\omega t+kx)
$$

叠加为

$$
y=2A\cos kx\cos\omega t.
$$

空间因子给出振幅 $A_s(x)=2A|\cos kx|$。对这个选定原点的表达式：

$$
x_{\mathrm{antinode}}=m\lambda/2,
\qquad x_{\mathrm{node}}=(2m+1)\lambda/4.
$$

若采用 $2A\sin kx\cos\omega t$，原点就是波节，位置公式随之改变。**间距规律不变**：相邻节或相邻腹相距 $\lambda/2$，相邻节与腹相距 $\lambda/4$。

同一对相邻波节之间，空间因子同号，各点同相；跨越一个波节，因子变号，相位相差 $\pi$。波节振幅恒为零，不能赋予它一个可观测的振动初相。

### 19. 驻波能量：平均无净输运，瞬时仍有能流

**Interpretation:** 直接把驻波代入弦的能量表达式，可以比“能量集中在波节”这句话看得更清楚：

$$
\varepsilon_k=2\mu A^2\omega^2\cos^2kx\sin^2\omega t,
$$

$$
\varepsilon_p=2\mu A^2\omega^2\sin^2kx\cos^2\omega t.
$$

位移幅度最大的一瞬间，全弦速度为零，能量为弹性势能，势能密度在波节附近最大；全弦通过平衡线时，弹性势能为零，动能密度在波腹附近最大。“集中”说的是分布峰值，不是能量变成孤立的点状物。

弦上的瞬时功率为

$$
P(x,t)=-F_T(\partial_xy)(\partial_ty)
=-F_TA^2k\omega\sin(2kx)\sin(2\omega t).
$$

它的周期平均值为零，但一般时刻并非处处为零。能量在局部来回交换；节点处该能流恒为零。等幅对向行波输入相等而相反的平均功率，解释了驻波没有单向的平均净能流。

### 20. 反射边界与允许模态

理想固定端必须满足 $y=0$，位移反射波相对入射波反相，形成波节；理想自由端的小振幅弦满足斜率为零，位移反射不反相，形成波腹。若是有限阻抗的两介质界面，通常既反射又透射，不一定形成理想的完全波节或波腹。[^reflection]

两端固定、长 $L$ 的弦，边界要求

$$
L=n\lambda_n/2,
\qquad \nu_n=\frac{nu}{2L},\quad n=1,2,3,\ldots
$$

$n=1$ 是基频，具有一个波腹和两个端点波节。第 $n$ 个模态有 $n$ 个波腹、$n+1$ 个波节。补充：一端固定一端自由时 $L=(2n-1)\lambda_n/4$，只允许奇数倍基频。

![两端固定弦的前三个驻波模态](/images/physics-ppt-midterm/standing-waves.svg "判断模态先用边界条件，再数完整的半波长")

::: note 例题 8｜从驻波图反推张力
弦长 $1.20\,\mathrm m$，线密度 $0.0050\,\mathrm{kg/m}$。某驻波有三个波腹，频率为 $150\,\mathrm{Hz}$。

$n=3$，$\lambda=2L/3=0.80\,\mathrm m$，$u=\lambda\nu=120\,\mathrm{m/s}$，因此张力

$$
F_T=\mu u^2=72\,\mathrm N.
$$

图中相邻两个波节是半个波长，不是一个波长。
:::

### 21. Doppler：观察者改变遇波速度，波源改变波长

对经典声波，以静止介质为参考系，取从波源指向接收者的传播方向为正。源和接收者沿该方向的有符号速度为 $v_S,v_O$，则

$$
\lambda_{\mathrm{front}}=\frac{u-v_S}{\nu_S},
\qquad \nu_O=\frac{u-v_O}{\lambda_{\mathrm{front}}}
=\frac{u-v_O}{u-v_S}\nu_S.
$$

源向接收者运动时 $v_S>0$，分母变小；接收者迎着波运动时 $v_O<0$，分子变大。这同时解释了通常的“靠近升频”。若改用速度大小与加减号的写法，仍应逐项还原这个物理过程。[OpenStax：Doppler Effect](https://openstax.org/books/university-physics-volume-1/pages/17-7-the-doppler-effect)

公式适用于这里的均匀介质、经典运动和相应亚声速情形。斜向运动只取相关传播方向的分量；真空光不能直接照搬这个机械介质公式。

::: note 例题 9｜源和接收者同时运动
声速 $u=340\,\mathrm{m/s}$，源以 $20\,\mathrm{m/s}$ 朝右侧的接收者移动，接收者以 $10\,\mathrm{m/s}$ 迎向声源，源频率 $800\,\mathrm{Hz}$。

取向右为正，则 $v_S=+20$、$v_O=-10$：

$$
\nu_O=\frac{340-(-10)}{340-20}\,800=875\,\mathrm{Hz}.
$$

两者都向对方靠近，结果应高于 $800\,\mathrm{Hz}$，可用来检查符号。
:::

### 22. 回波测速、光 Doppler 与马赫锥

固定发射器向迎面接近、速率为 $v$ 的目标发出超声。目标先作为运动接收者，再作为反射波的运动波源：

$$
\nu_1=\frac{u+v}{u}\nu_0,
\qquad \nu_{\mathrm{echo}}=\frac{u}{u-v}\nu_1
=\frac{u+v}{u-v}\nu_0.
$$

所以

$$
v=u\frac{\nu_{\mathrm{echo}}-\nu_0}{\nu_{\mathrm{echo}}+\nu_0}.
$$

例如 $u=340\,\mathrm{m/s}$、$\nu_0=40.0\,\mathrm{kHz}$、$\nu_{\mathrm{echo}}=44.0\,\mathrm{kHz}$，得到 $v=16.19\,\mathrm{m/s}$。这两步是声学回波模型；若题目说电磁雷达，传播机制和相对论修正要另行处理。

纲要还涉及真空光的一维纵向 Doppler。相对靠近速率为 $v$ 时

$$
\nu_R=\nu_S\sqrt{\frac{1+v/c}{1-v/c}}.
$$

远离时将 $v$ 改成负值。横向情况与宇宙学红移不能不加条件地代入这条纵向公式。

波源超过声速时，先前发出的球面波前形成包络锥面。稳态超声速几何模型的马赫锥半角满足 $\sin\mu_M=u/v_S=1/M$。这属于纲要中的概念联系，不能再用上述亚声速的前方波长公式解释全部空间。

## 第三篇　光的干涉：先追光路，再数条纹

### 23. 相干光从哪里来

两束光在探测时间内保持可预测的相位关系，才会留下稳定干涉条纹。相同平均频率是基本条件，偏振还须有共同分量。独立普通光源的相位随机变化，交叉项在长时间平均后消失，通常只能看到光强相加。

常见做法是把同一束光分成两路：**分波面法**从同一波面选取不同区域，如 Young 双缝、Fresnel 双面镜、Lloyd 镜；**分振幅法**通过反射、透射分光，如薄膜、劈尖、牛顿环和 Michelson 干涉仪。光源是否独立不能代替具体的相干性判断，特殊锁相光源需另作分析。

对于两束同偏振光，相干叠加仍遵循

$$
I=I_1+I_2+2\sqrt{I_1I_2}\cos\Delta\phi.
$$

两束强度相等、同相时，局部光强是单束的四倍；这来自空间中光能的重新分布。暗纹处的“少”与亮纹处的“多”相对应，不能凭局部极大声称产生了额外能量。[OpenStax：Mathematics of Interference](https://openstax.org/books/university-physics-volume-3/pages/3-2-mathematics-of-interference)

### 24. 光程与反射相位：一套统一记账方法

均匀介质中光程 $L=ns$；分段介质为 $L=\sum_jn_js_j$，连续介质可写 $L=\int n\,\mathrm ds$。使用真空波长 $\lambda_0$ 后，传播相位为 $2\pi L/\lambda_0$。

固定比较“光路 2 减光路 1”，并使用 $\cos(\omega t-2\pi L/\lambda_0+\varphi)$ 的时间约定：

$$
\Delta\phi=\Delta\varphi_{\mathrm{source}}
-\frac{2\pi}{\lambda_0}(L_2-L_1)
+\Delta\varphi_{\mathrm{reflection}}.
$$

判明暗用 $\cos\Delta\phi$，所以整体换号不会改变明暗；但是条纹的移动方向依赖你对坐标、光路顺序的定义，不能半途换符号。

::: tip 光学题的四步
画出实际参与干涉的两束光；比较光程而不是只比较几何长度；加入反射相位差；最后把相位条件和几何关系联立。若只问条纹变化，常能直接用 $|\Delta N|=|\Delta(\Delta L)|/\lambda_0$。
:::

透镜的作用也需这样理解：理想薄透镜将同方向的平行光聚到焦平面同一点，等相位参考面到该焦点的总光程按成像条件相配。它不意味着“任意两条光经过透镜，透镜都不改变相位差”。

### 25. 相干时间、相干长度与条纹可见度

时间相干性描述同一场相隔一段时间后相位关系还能维持多久。谱线越窄，通常相干时间越长。数量级关系为

$$
\tau_c\sim\frac1{\Delta\nu},
\qquad L_c=c\tau_c\sim\frac{c}{\Delta\nu}
\approx\frac{\lambda_0^2}{\Delta\lambda}.
$$

最后一步需要相对谱宽较小。具体常数依赖谱线形状和相干时间的定义，不能把所有关系都当成无条件的精确等号。两路光程差远大于相干长度时，时间平均后的条纹对比度通常很低；相干长度不是普适的突然截止边界。[UNSW：Coherence Length](https://www.animations.physics.unsw.edu.au/jw/light/coherence-length.html)

::: note 例题 10｜谱宽能容许多大光程差
中心波长 $600\,\mathrm{nm}$、谱宽 $0.20\,\mathrm{nm}$。估算

$$
L_c\sim\frac{(600\,\mathrm{nm})^2}{0.20\,\mathrm{nm}}
=1.8\,\mathrm{mm}.
$$

若 Michelson 两臂长度差为 $2.0\,\mathrm{mm}$，往返光程差约为 $4.0\,\mathrm{mm}$，已超过这一相干长度量级。比较时要记住往返因子 2。
:::

补充：可见度定义为

$$
V=\frac{I_{\max}-I_{\min}}{I_{\max}+I_{\min}}.
$$

完全相干、同偏振时 $V=2\sqrt{I_1I_2}/(I_1+I_2)$，即使相干性很好，强度悬殊也会让条纹不鲜明。部分相干时还要乘以相干度的模。

### 26. Young 双缝：位置、间距和白光

在空气中，缝中心距为 $d$、屏距为 $D_s$，取上缝 $S_1$、下缝 $S_2$，屏幕坐标 $X$ 向上。近轴时

$$
L_2-L_1\approx\frac{dX}{D_s}.
$$

两缝同相且无其他相位差时

$$
X_{m,\mathrm{bright}}=m\frac{\lambda_0D_s}{d},
\quad
X_{m,\mathrm{dark}}=(m+1/2)\frac{\lambda_0D_s}{d},
\quad m\in\mathbb Z,
$$

$$
\Delta X=\frac{\lambda_0D_s}{d}.
$$

长波长条纹较宽，屏移远条纹较宽，缝距增大条纹变密。若装置整体浸入折射率 $n_0$ 的均匀介质，替换为介质波长 $\lambda_0/n_0$，间距缩小为原来的 $1/n_0$。

白光中中央零光程差处各波长共同加强，呈白色；两侧同一级通常短波长在内、长波长在外，较高级次相互重叠后不再是清楚分开的彩色线。

### 27. 薄片移纹与 Lloyd 镜

若在下缝 $S_2$ 光路加入厚度 $t$、折射率 $n$ 的薄片，替代同厚空气，该路新增光程 $(n-1)t$：

$$
\Delta L=\frac{dX}{D_s}+(n-1)t.
$$

原零级明纹继续要求 $\Delta L=0$，所以

$$
X_0=-\frac{D_s}{d}(n-1)t,
\quad |\Delta N|=\frac{(n-1)t}{\lambda_0}.
$$

负号就是向下、向放片的缝移动。薄片均匀、近轴条件下它增加常量光程差，因此移动整个条纹系，间距不变；若替代的是折射率 $n_0$ 的介质，增加量改为 $(n-n_0)t$。

::: note 例题 11｜把“几条”换成“多远”
$\lambda_0=500\,\mathrm{nm}$，$d=0.25\,\mathrm{mm}$，$D_s=1.50\,\mathrm m$。下缝放入 $n=1.50$、$t=4.0\,\mu\mathrm m$ 薄片。

条纹间距为 $3.0\,\mathrm{mm}$；增加光程 $2.0\,\mu\mathrm m$，相当于四个波长；原零级明纹向下移 $12\,\mathrm{mm}$。用四倍间距也能复核。
:::

Lloyd 镜把一条直达光和一条镜面反射光叠加，可等效成真实光源与镜中虚像的双源干涉。反射相位会改变通常的中心明暗关系；在课程采用的半波损失模型下，几何路程相等处反而是暗纹。这个例子提醒我们：等几何路程并不必然等相位。

### 28. 薄膜：不要机械追加半个波长

设入射介质、膜、基底的折射率依次为 $n_1,n_2,n_3$，膜厚 $h$，膜内折射角 $r$。参与干涉的两束反射光，其传播光程差大小为

$$
\Delta L_{\mathrm{prop}}=2n_2h\cos r
=2h\sqrt{n_2^2-n_1^2\sin^2i}.
$$

再分别看两界面的电场反射相位。在近法向、透明非磁介质的通常模型下，从低折射率到高折射率反射发生 $\pi$ 相变，反向则无此相变。全反射、吸收介质和一般斜入射需更完整的 Fresnel 系数，不能不加条件地只看 $n$ 大小。[OpenStax：Thin-Film Interference](https://openstax.org/books/university-physics-volume-3/pages/3-4-interference-in-thin-films)

| 两束反射光之间的额外相位差 | 反射明纹条件 | 反射暗纹条件 |
| --- | --- | --- |
| $\pi$，仅一次相位反转 | $2n_2h\cos r=(m+1/2)\lambda_0$ | $2n_2h\cos r=m\lambda_0$ |
| $0$，两次都反转或都不反转 | $2n_2h\cos r=m\lambda_0$ | $2n_2h\cos r=(m+1/2)\lambda_0$ |

$m$ 取使膜厚非负的整数。$n_1<n_2>n_3$ 或 $n_1>n_2<n_3$ 属于第一行；单调升序或降序属于第二行。简并的无反射界面另论。

均匀膜厚、不同入射角形成**等倾干涉**；近法向照明、膜厚随位置变化形成**等厚干涉**。前者比较角度，后者比较厚度，观察面也不同。

### 29. 增透膜：相位对上，还要振幅匹配

空气—膜—玻璃满足 $n_1<n_2<n_3$，两束反射光都反相，彼此没有额外 $\pi$ 差。反射相消的最小正膜厚为

$$
h_{\min}=\frac{\lambda_0}{4n_2}
$$

（法向入射、设计波长）。例如 $\lambda_0=550\,\mathrm{nm}$、$n_2=1.38$，最薄厚度为 $99.64\,\mathrm{nm}$。

这保证相位条件；理想单层膜想在设计波长实现完全消反，还要求折射率匹配 $n_2^2=n_1n_3$。常见膜材料未必精确满足，所以应说降低反射，而不自动宣称反射严格为零。单层的相长条件也不等于能制造任意高反射率的镜子，多层膜设计还涉及多束叠加。

**Interpretation:** 这些条件都来自“相位决定加减、振幅决定能否完全抵消”的同一原则，和前面的不等幅机械波干涉完全一致。

### 30. 劈尖：把厚度差变成水平距离

取膜厚 $h(X)\approx\alpha X$，$\alpha\ll1$，膜折射率 $n$；反射光恰有一次相位反转。法向入射时暗纹满足

$$
2nh=m\lambda_0.
$$

于是相邻同类条纹对应

$$
\Delta h=\frac{\lambda_0}{2n},
\qquad \Delta X=\frac{\lambda_0}{2n\alpha}.
$$

接触棱边 $h=0$ 为暗纹。若劈尖长为 $L$，末端厚度为 $H$，$\alpha\approx H/L$，则

$$
H=\frac{\lambda_0L}{2n\Delta X}.
$$

::: note 例题 12｜用条纹测细丝直径
空气劈尖长 $L=5.0\,\mathrm{cm}$，入射波长 $600\,\mathrm{nm}$，相邻暗纹间距 $0.50\,\mathrm{mm}$。

$H=30\,\mu\mathrm m$。如果原来保持几何夹角不变，向间隙填入折射率 $1.50$ 的液体，同类条纹间距变为 $0.333\,\mathrm{mm}$。改变的是薄层介质，不是外部玻璃板的折射率。
:::

平面度检测题中，某条纹向哪边弯要先定义膜厚增长方向。保持同一暗纹级次，要求该处总厚度不变：表面凸起若使间隙减小，就需要移向原本更厚的位置补偿。不要脱离装置图背“凸向哪边”。

### 31. 牛顿环：等半径不是等间距

平凸透镜与平板之间的薄层厚度为

$$
h(r)=h_0+R-\sqrt{R^2-r^2}
\approx h_0+\frac{r^2}{2R}.
$$

近似要求 $r\ll R$。通常空气薄层、反射观察、恰一次反射相位反转，且理想接触 $h_0=0$：

$$
r_{m,\mathrm{dark}}^2=mR\lambda_0,
\qquad r_{m,\mathrm{bright}}^2=(m+1/2)R\lambda_0,
\quad m=0,1,2,\ldots
$$

中心为暗斑，环向外越来越密；等差的是 $r^2$，不是 $r$。如果用第一个明环编号为 1，则明环式应改写为 $(m-1/2)R\lambda_0$，只是编号不同。

![劈尖直条纹与牛顿环的几何对照](/images/physics-ppt-midterm/thin-films.svg "同一等厚干涉条件，线性厚度给直条纹，平方厚度给同心环")

若薄层折射率为 $n$，暗环为 $r_m^2=mR\lambda_0/n$。利用两环消去未知零级偏移：

$$
R=\frac{n(r_{m+p}^2-r_m^2)}{p\lambda_0}
=\frac{n(D_{m+p}^2-D_m^2)}{4p\lambda_0}.
$$

**Interpretation:** $D_m$ 是环的直径，平方后必须除以 4。只要中心间隙 $h_0$ 对各环相同，其常量项可通过平方差消去；局部严重形变仍需避开。

::: note 例题 13｜利用环直径平方差
空气膜中两暗环相隔五级，测得 $D_{m+5}^2-D_m^2=12.0\,\mathrm{mm^2}$，波长 $600\,\mathrm{nm}$。

$$
R=\frac{12.0\times10^{-6}}{4\times5\times600\times10^{-9}}
=1.00\,\mathrm m.
$$

用 $\mathrm{mm^2}$ 换为 $\mathrm{m^2}$ 时因子为 $10^{-6}$。
:::

若提起透镜，$h_0$ 增大。对同一暗环级次，$r_m^2=R(m\lambda_0/n-2h_0)$ 减小，环向中心收缩，最终从中心消失；压近时反向运动。中心有非零间隙时明暗由 $2nh_0$ 决定，不能再断言中心永远暗。无吸收理想系统的透射与反射图样明暗互补。

### 32. Michelson 干涉仪：往返光程是关键

分光板把入射光分成两臂，分别经镜面反射后合束；补偿板用于平衡两路经过玻璃的厚度及相关色散。等效图景是两反射镜经分光映射后构成的空气层：等效面平行时可形成等倾圆环，略有夹角时可形成近似等厚直条纹。

沿法向移动一面镜子 $\Delta l$，光走过去又回来，因此光程差改变 $2\Delta l$：

$$
|\Delta N|=\frac{2|\Delta l|}{\lambda_0},
\qquad |\Delta l|=|\Delta N|\frac{\lambda_0}{2}.
$$

若某臂中长 $L$ 的气室折射率从 $n_a$ 变成 $n_b$，双程通过气室产生

$$
|\Delta N|=\frac{2L|n_b-n_a|}{\lambda_0}.
$$

这些式子计算变化量，装置中固定反射相位只改变初始条纹位置，不改变每条纹对应的镜移量。[OpenStax：Michelson Interferometer](https://openstax.org/books/university-physics-volume-3/pages/3-5-the-michelson-interferometer)

::: note 例题 14｜镜移和折射率测量
使用 $500\,\mathrm{nm}$ 光，某镜移动使十字线处有 120 条明纹依次通过，则镜移 $30\,\mu\mathrm m$。

保持镜面不动，若长 $5.0\,\mathrm{cm}$ 的单臂气室从真空充气时移过 60 条，则 $n-1=60\lambda_0/(2L)=3.0\times10^{-4}$，得到 $n=1.00030$。双缝插片通常单程，Michelson 气室通常双程，应分别画光路。
:::

![Michelson 双臂往返光路](/images/physics-ppt-midterm/michelson.svg "镜移与光程变化之间差一个往返因子 2")

### 33. 扩展光源：为什么双缝易模糊，薄膜有时仍清晰

扩展光源可看成许多彼此不相干的点源。每个点源能与自身分出的两束光干涉，但不同点源的**强度图样相加**。如果各自条纹横向错开，叠在一起就会抹平明暗；这解释了双缝对空间相干性的要求。[TU Delft：Interference and Coherence](https://interactivetextbooks.tudelft.nl/tn2421/content/Chap5_Interference/InterferenceCoherence_2022_01Clean.html)

**Interpretation:** 对角宽约 $\Delta\alpha$ 的光源，双缝两路的附加光程差随入射方向变化约为 $d\Delta\alpha$。若它接近一个波长，条纹已可能明显错位；要保持良好对比，通常需 $d\Delta\alpha\ll\lambda_0$ 的量级条件。时间相干性则另要求每个点源对应两路的光程差不要远超 $L_c$，两者不能互相替代。

薄膜干涉中两路由同一局部入射束分出，适当薄膜厚度、照明角范围和观察面可让不同点源产生的条纹较好重合，因此可以使用一定扩展度的光源。它不意味着任意宽角度照明、任意膜厚、任意观察位置都无损对比；还须考虑 $2nh\cos r$ 随角度的变化。[St Andrews：Michelson 与 Thin-Film Interference](https://www.st-andrews.ac.uk/~bds2/optics/lec12.html)

## 第四篇　光的衍射：有限波面的相位叠加

### 34. 衍射与干涉，共用一个叠加原理

Huygens–Fresnel 原理把波面上各点视为次波源，观察点的场是各次波的相干叠加。孔径截断了波面，传播后相位在不同方向以不同方式相加，就形成衍射图样。

干涉常从有限条可区分光路出发，衍射常从连续孔径上的许多微小区域出发；两者在数学上都要加振幅，再取模平方求强度。孔径越窄，其远场图样通常越宽，这不是边缘把光粒子机械撞散。

Fraunhofer 衍射使用远场近似：可把入射与出射视为平行光，再用透镜在焦平面观察；无透镜时，传播距离须足够大。Fresnel 衍射则保留波面曲率，不能把所有近场问题直接按以下远场公式处理。[OpenStax：Single-Slit Diffraction](https://openstax.org/books/university-physics-volume-3/pages/4-1-single-slit-diffraction)

### 35. 单缝半波带：暗纹精确，副极大近似

缝宽 $a$，法向入射、衍射角 $\theta$。缝边缘两点到同一远场方向的光程差为 $a\sin\theta$。

若 $a\sin\theta=m\lambda_0$、$m=1,2,\ldots$，整个缝宽可分成 $2m$ 个半波带；相邻带的对应点相位差 $\pi$，两两抵消：

$$
a\sin\theta_m=\pm m\lambda_0,\qquad m=1,2,3,\ldots
$$

这就是单缝暗纹。$m=0$ 不是暗纹，正中央各点同相，反而最亮。

奇数半波带意味着有未成对抵消的贡献，可估计副亮纹位置约在

$$
a\sin\theta\approx\pm(m+1/2)\lambda_0,
\qquad m=1,2,3,\ldots
$$

这个式子是近似，不能称为精确副极大条件。原理上的差别是：偶数带可严格配对抵消，剩一个带并不保证对角度的强度导数恰好为零。

### 36. 单缝强度与中央亮纹宽度

**Interpretation:** 把缝内等振幅次波积分，便能把上述近似边界说清。令

$$
\gamma=\frac{\pi a\sin\theta}{\lambda_0},
\qquad
E(\theta)\propto\int_{-a/2}^{a/2}
 e^{i(2\pi/\lambda_0)\xi\sin\theta}\,\mathrm d\xi,
$$

得到

$$
\frac{I(\theta)}{I(0)}=\left(\frac{\sin\gamma}{\gamma}\right)^2.
$$

在 $\gamma=0$ 处取连续极限 1。非零副极大满足 $\tan\gamma=\gamma$，第一个正根约 $4.4934$，并非 $3\pi/2$；因此对应 $a\sin\theta\approx1.4303\lambda_0$，强度约为中央的 $4.72\%$。[OpenStax：Intensity in Single-Slit Diffraction](https://openstax.org/books/university-physics-volume-3/pages/4-2-intensity-in-single-slit-diffraction)

焦平面坐标为 $X=f\tan\theta$，中央亮纹从负一阶暗纹跨到正一阶暗纹，全宽为

$$
W_0=2f\tan\!\left[\arcsin\!\left(\frac{\lambda_0}{a}\right)\right]
\approx\frac{2f\lambda_0}{a}.
$$

后面的近似须 $\lambda_0/a\ll1$。近轴相邻暗纹距离约 $f\lambda_0/a$，中央亮纹是它的两倍；其他亮纹若按“相邻暗纹间的区域”定义，宽度约为这个值。暗纹本身是理想零强度的位置，不应把它说成具有同样的有限线宽。

::: note 例题 15｜单缝变窄，中央亮纹怎样变
$a=0.10\,\mathrm{mm}$，$f=0.50\,\mathrm m$，$\lambda_0=500\,\mathrm{nm}$，则 $W_0\approx5.0\,\mathrm{mm}$。缝宽减半，中央亮纹约变为 $10\,\mathrm{mm}$。

均匀平行照明、孔径始终位于有效光束内时，平移单缝只改变远场振幅的相位因子，焦平面强度图样不随之平移；改变入射角则会改变图样中心。不要把两种操作混为一谈。
:::

### 37. 有限缝宽的双缝：细条纹乘上宽包络

两个同宽狭缝的中心距离为 $d$、宽度为 $a$。远场强度可写为

$$
I(\theta)=4I_{1,0}
\left(\frac{\sin\gamma}{\gamma}\right)^2
\cos^2\eta,
\qquad \eta=\frac{\pi d\sin\theta}{\lambda_0}.
$$

其中 $I_{1,0}$ 是单条缝在中央的强度。$\cos^2\eta$ 给细密的双缝干涉，$\operatorname{sinc}^2\gamma$ 给单缝包络。即使双缝干涉本来想加强，若方向正好落在单缝暗纹，强度仍为零。[OpenStax：Double-Slit Diffraction](https://openstax.org/books/university-physics-volume-3/pages/4-3-double-slit-diffraction)

![单缝包络、双缝与多缝光栅](/images/physics-ppt-midterm/interference-diffraction.svg "细条纹由缝间相位关系决定，包络由每条缝自身的有限宽度决定")

**Interpretation:** 纲要提出的“双缝并合”可以用恒等式直接检验。当 $d\to a$，中间不透光的间隙消失，两个宽 $a$ 的孔径合成一个宽 $2a$ 的单缝。此时 $\eta=\gamma$，所以

$$
4\left(\frac{\sin\gamma}{\gamma}\right)^2\cos^2\gamma
=4\left(\frac{\sin2\gamma}{2\gamma}\right)^2.
$$

右边就是宽 $2a$ 单缝的图样与正确的中央强度比例。这不是原先一条宽 $a$ 的单缝，而是总透光宽度加倍后的单缝。

### 38. 光栅：主极大、包络与缺级

光栅常数 $d=a+b$，$a$ 为透光宽度、$b$ 为不透光间隙。法向入射时主极大条件为

$$
d\sin\theta=m\lambda_0,\qquad m\in\mathbb Z.
$$

$N$ 条同样的缝，在主极大处场振幅为单缝同方向振幅的 $N$ 倍，强度为其 $N^2$ 倍；峰变窄使能量分布相应集中，并不违反总能量守恒。[OpenStax：Diffraction Gratings](https://openstax.org/books/university-physics-volume-3/pages/4-4-diffraction-gratings)

补充的完整形式为

$$
I=I_{1,0}\left(\frac{\sin\gamma}{\gamma}\right)^2
\left(\frac{\sin N\eta}{\sin\eta}\right)^2,
\qquad \eta=\frac{\pi d\sin\theta}{\lambda_0}.
$$

$\eta=m\pi$ 处不能直接把 $0/0$ 当成零，应取极限 $N^2$。

缺级要求同一方向同时满足

$$
d\sin\theta=m\lambda_0,
\qquad a\sin\theta=p\lambda_0,\quad p\ne0.
$$

因此 $m=(d/a)p$。若 $d/a=q$ 为整数，每逢非零 $q$ 的整数倍级次就缺级。若 $d/a=P/Q$ 为最简有理数，须令 $p$ 为 $Q$ 的倍数，才得到整数缺级 $m=\pm P,\pm2P,\ldots$。零级中央峰不缺。

### 39. 谱线条数：先限制范围，再排除缺级

要观察到某一级，首先需要 $|m\lambda_0/d|\le1$。在有限平面屏上，掠射的 $|\sin\theta|=1$ 对应无穷远位置，一般实际计数取严格小于；若题目把数学允许方向也算进去，应说明端点约定。

**Interpretation:** 计数最可靠的顺序是先枚举满足角度范围的整数 $m$，再去掉满足缺级关系的非零级次，最后根据题意数单侧或双侧。只凭 $2m_{\max}+1$ 容易漏掉缺级或端点问题。

若只问单缝中央包络内的主极大，范围为 $|a\sin\theta|<\lambda_0$，代入光栅式得到

$$
|m|<\frac da.
$$

这个严格不等式已把位于第一暗纹边界的缺级排除，但还须满足整体可传播角度条件。

::: note 例题 16｜总谱线与中央包络不是一个问题
$a=2.0\,\mu\mathrm m$，$d=6.0\,\mu\mathrm m$，$\lambda_0=0.50\,\mu\mathrm m$，双侧有限屏观察。

允许级次先取 $|m|<12$，即 $-11$ 到 $11$ 共 23 个。$d/a=3$，排除 $m=\pm3,\pm6,\pm9$，还剩 17 条。

只看单缝中央包络则要求 $|m|<3$，实际为 $m=0,\pm1,\pm2$，共 5 条。题目中的“中央明纹内”是重要限制。
:::

谱线重叠要求 $m_1\lambda_1=m_2\lambda_2$；例如 $2\times600\,\mathrm{nm}=3\times400\,\mathrm{nm}$，二级红光可与三级紫光同向。还要核验该方向能传播且没有缺级。

补充：固定级次的角分散率为 $\mathrm d\theta/\mathrm d\lambda_0=m/(d\cos\theta)$；理想光栅分辨本领 $R_g=\lambda_0/\Delta\lambda_0=|m|N$。色散强调不同波长分开多少，分辨本领还考虑峰有多窄，两者不是同一个量。

### 40. 圆孔与 Rayleigh 判据

直径为 $D_a$ 的理想圆孔形成 Airy 图样。第一暗环的角半径满足

$$
\sin\theta_1\approx1.22\frac{\lambda_0}{D_a},
\qquad \theta_1\approx1.22\frac{\lambda_0}{D_a}
$$

（通常的小角度情形）。焦平面中央明斑半径 $r_A\approx1.22f\lambda_0/D_a$，直径为它的两倍。

Rayleigh 判据将两个等强非相干点源刚好可分辨的角距取为

$$
\theta_{\min}\approx1.22\frac{\lambda_0}{D_a}.
$$

它是实际点源之间的最小角距，也是单个 Airy 斑的第一暗环角半径，不能多乘 2。物体距仪器 $L$ 时，小角度最小横向间距约为 $s_{\min}=L\theta_{\min}$。[OpenStax：Circular Apertures and Resolution](https://openstax.org/books/university-physics-volume-3/pages/4-5-circular-apertures-and-resolution)

::: note 例题 17｜放大图像能否代替增大孔径
$D_a=5.0\,\mathrm{cm}$，$\lambda_0=500\,\mathrm{nm}$，得到 $\theta_{\min}=1.22\times10^{-5}\,\mathrm{rad}$。在 $1.0\,\mathrm{km}$ 处，对应约 $1.22\,\mathrm{cm}$ 的横向间距。

单纯把已有图像放大不会改变这个角分辨极限；增大有效孔径或缩短波长才能改善此理想衍射限制。
:::

### 41. X 射线与 Bragg：角是从晶面量起的

X 射线波长可以与晶面间距同量级，晶体的周期结构能产生明显的衍射方向选择。Bragg 模型比较来自相邻平行晶面的散射波：其中一束多走入射和出射各一段，两段光程差相加得到

$$
\Delta L=2d_c\sin\theta_B.
$$

加强条件为

$$
2d_c\sin\theta_B=m\lambda_0,
\qquad m=1,2,3,\ldots
$$

$d_c$ 是晶面间距，**$\theta_B$ 是射线与晶面的夹角**；入射和衍射束的夹角通常为 $2\theta_B$。它与透射光栅中从光栅法线量起的 $\theta$ 不同。[OpenStax：X-Ray Diffraction](https://openstax.org/books/university-physics-volume-3/pages/4-6-x-ray-diffraction)

::: note 例题 18｜仪器读数 2θ，代公式时要除以二
波长 $\lambda_0=0.150\,\mathrm{nm}$ 的 X 射线，一级峰出现在 $2\theta_B=60^\circ$，则

$$
d_c=\frac{0.150}{2\sin30^\circ}\,\mathrm{nm}=0.150\,\mathrm{nm}.
$$

若误把 $60^\circ$ 当作 $\theta_B$，就会得到错误的晶面间距。
:::

**Interpretation:** Bragg 条件是允许方向的几何条件，真实晶体某个反射是否出现还受原子排列的结构因子等影响。入门题未给晶体结构信息时按该条件求解即可，不要把晶面间距直接等同于任何方向的晶格常数。

![Bragg 晶面与角度定义](/images/physics-ppt-midterm/bragg.svg "Bragg 角从晶面量起，散射角读数通常是它的两倍")

## 第五篇　偏振：波的方向也参与计算

### 42. 自然光、线偏振与部分偏振

光在各向同性介质中作为横波传播，电场在垂直传播方向的平面内变化；偏振描述这个横向电场的方向规律。

| 光的状态 | 电场方向的规律 | 经过可旋转理想线检偏器 |
| --- | --- | --- |
| 自然光 | 统计上无优势方向，可分成两个等强、互不相干的正交分量 | 平均透射强度为入射的一半，转动不变 |
| 线偏振光 | 沿固定横向直线振动 | 明暗按 $\cos^2$ 变化，正交时消光 |
| 部分偏振光 | 随机部分之外有一定方向性 | 通常随转角变化，但不完全消光 |
| 圆偏振光（补充辨析） | 等幅正交分量相差 $\pi/2$，矢量端点画圆 | 透射强度也可不随转角变化 |
| 椭圆偏振光（补充辨析） | 端点画椭圆，线偏振和圆偏振是特殊情况 | 可随转角变化，一般不完全消光 |

因此仅凭“转动线检偏器，亮度不变”不能唯一确定是自然光，圆偏振也是可能。需要波片等进一步鉴别。[OpenStax：Polarization](https://openstax.org/books/university-physics-volume-3/pages/1-7-polarization)

**Interpretation:** 纵波只有沿传播方向的位移，不存在同一传播方向下可选择的多个横向振动方向；偏振现象由横向自由度解释。圆、椭圆偏振的类比正对应前面的正交 SHM 合成，不能把“完全偏振光”只当作线偏振光的同义词。

### 43. Malus 定律：每一片都重新定义出射方向

强度为 $I_{\mathrm{in}}$ 的线偏振光，其电场与检偏器透振轴夹角为 $\alpha$。通过投影，场振幅乘 $\cos\alpha$，强度为

$$
I_{\mathrm{out}}=I_{\mathrm{in}}\cos^2\alpha.
$$

理想自然光经过第一片偏振片先变为强度 $I_0/2$ 的线偏振光。后续每过一片，出射方向都沿着**当前片**的透振轴：

$$
I_{\mathrm{final}}=\frac{I_0}{2}
\prod_{j=2}^{N}\cos^2(\alpha_j-\alpha_{j-1}).
$$

若入射本来已经是线偏振光，首片也用 Malus 定律，不自动除以 2。半强度来自对自然光的统计平均，不是所有偏振片的固定损耗率。

![三片偏振片逐级投影](/images/physics-ppt-midterm/polarizers.svg "自然光依次过 0°、45°、90°，强度依次为 I₀/2、I₀/4、I₀/8")

对于首末正交的三片，中间片与第一片夹角 $\alpha$：

$$
I_3=\frac{I_0}{2}\cos^2\alpha\sin^2\alpha
=\frac{I_0}{8}\sin^2(2\alpha).
$$

$\alpha=45^\circ$ 时最大，为 $I_0/8$。插入中间片能使本来正交消光的两片组合出现透射，因为中间片改变了接下来入射光的偏振方向。

::: note 例题 19｜检查入射类型和相邻夹角
自然光依次经过 $0^\circ$、$20^\circ$、$90^\circ$ 三片：

$$
\frac{I_3}{I_0}=\frac12\cos^220^\circ\cos^270^\circ
=\frac18\sin^240^\circ\approx0.05165.
$$

末片比较的是 $90^\circ-20^\circ$，不是直接比较原始的 $0^\circ$。
:::

### 44. Brewster 角与玻璃片堆

光从透明非磁介质 $n_1$ 入射到 $n_2$，Brewster 角满足

$$
\tan i_B=\frac{n_2}{n_1},
\qquad i_B+r=90^\circ.
$$

入射面由入射光线和界面法线确定。$s$ 分量的电场垂直入射面，$p$ 分量平行入射面；在起偏角处 $p$ 反射为零，所以反射光为 $s$ 线偏振，折射光一般仍有两个分量，不自动完全偏振。

::: note 例题 20｜正反方向的起偏角不同
空气入射玻璃，$n_1=1.00$、$n_2=1.50$，$i_B=\arctan1.50=56.31^\circ$，折射角 $r=33.69^\circ$。

从同种玻璃反向射向空气时，起偏角是 $\arctan(1/1.50)=33.69^\circ$，应从当前入射侧的法线量起。
:::

玻璃片堆在适当角度连续透射，会较强地削弱 $s$ 分量，使透射光逐渐以 $p$ 分量为主。界面数、材料、角度、吸收与多次反射都会影响效率，不能给所有玻璃套一个固定的反射百分比。

### 45. 补充：双折射和波片怎样连接正交合成

新版纲要的偏振正文以起偏检偏和 Brewster 为主；下面只用于衔接旧笔记与正交合成。各向异性晶体中，两个本征偏振分量可具有不同传播速度，累积相位差。简单波片模型给出

$$
\delta_w=\frac{2\pi}{\lambda_0}(n_e-n_o)h_w.
$$

四分之一波片使相位差改变 $\pi/2$，合适方向的线偏振可变成圆或椭圆偏振；半波片使相位差改变 $\pi$，可以旋转线偏振方向。具体快慢轴、传播方向与晶体性质决定符号和有效折射率。[RP Photonics：Waveplates，Rüdiger Paschotta](https://www.rp-photonics.com/waveplates.html)

**Interpretation:** 这段的核心是“把两个正交振动分开传播，再按相位差合成”，无需为阅读正文先掌握完整晶体光学。它是补充，不据此追加教师未说明的考试范围。

## 第六篇　把所有题型接起来

### 46. 三种能量图景必须分开

| 系统 | 动能由什么决定 | 势能由什么决定 | 结论的条件 |
| --- | --- | --- | --- |
| 孤立弹簧振子 | $v^2$ | 自身位移 $x^2$ | 无阻尼时二者互换，总能量恒定 |
| 单向简谐行波 | 当地 $(\partial_ty)^2$ | 邻点相对形变 $(\partial_xy)^2$ | 理想线性模型中同相、当地相等，微元能量不封闭 |
| 等幅对向波形成驻波 | 空间、时间因子都参与 | 与动能不同的空间、时间因子 | 周期平均净能流为零，瞬时局部能流通常非零 |

**Interpretation:** 一个好用的判断是先写模型的能量密度，再代入具体解。直接从“质点位移最大”推断所有波场势能最大，混淆了振子自身的位移与连续介质的形变。

### 47. 各类光学公式的“相同外形”和不同对象

| 装置或现象 | 几何关系 | 最容易漏的条件 |
| --- | --- | --- |
| Young 双缝 | $\Delta L\approx dX/D_s$ | 两路初相、介质波长、薄片加程 |
| 薄膜反射 | $\Delta L_{\mathrm{prop}}=2nh\cos r$ | 两界面的反射相位差 |
| 劈尖 | $h\approx\alpha X$ | 把厚度间隔换为水平条纹间距 |
| 牛顿环 | $h\approx h_0+r^2/(2R)$ | 级次、中心间隙、半径与直径 |
| Michelson | $\Delta(\Delta L)=2\Delta l$ | 光路往返，计数一条对应镜移半波长 |
| 单缝暗纹 | $a\sin\theta=m\lambda_0$，$m\ne0$ | 中央为亮；副极大不是同一个精确公式 |
| 光栅主极大 | $d\sin\theta=m\lambda_0$ | 单缝包络缺级、允许角、屏幕范围 |
| Bragg 极大 | $2d_c\sin\theta_B=m\lambda_0$ | 角从晶面量；仪器常给 $2\theta_B$ |
| 圆孔分辨 | $\theta_{\min}\approx1.22\lambda_0/D_a$ | 孔径为直径，角为最小点源角距 |

同样出现“整数倍波长”，不代表这些公式能互换。必须先回答这个光程差是由两条光路、孔径两端、相邻缝，还是相邻晶面构成。

### 48. 考前易错点逐条回查

| 容易出现的写法或判断 | 应如何修正 |
| --- | --- |
| 角频率就是每秒振动次数 | 每秒次数是 $\nu$；$\omega$ 是每秒相位增量，单位 $\mathrm{rad/s}$ |
| 一次反正切就能定初相 | 位移、速度符号同时确定象限 |
| 端点速度为零，所以没有回复力 | 端点回复力与加速度大小最大 |
| 正交振动相差 $\pi/2$ 一定合成圆 | 还须两个振幅相等 |
| 拍频等于频差的一半 | 非负包络的拍频等于频差绝对值 |
| 阻尼后仍只有一个“频率” | 区分 $\omega_0$、$\omega_d$、$\Omega_r$ 和驱动频率 |
| 欠阻尼一定有非零位移共振峰 | 还须 $\beta<\omega_0/\sqrt2$ |
| 行波质元向传播方向一起移动 | 质元围绕平衡位置振动，波形传播另算 |
| 任意波动都有当地动能等于势能 | 这属于特定的单向行波模型，不适用于一般叠加 |
| 驻波没有任何瞬时能流 | 周期平均净能流为零；当地仍可往返交换 |
| 两介质反射一定出现理想波节或波腹 | 纯固定端、自由端才是相应理想极限 |
| 两波程差为整波长就必然加强 | 还须计入源初相、反射相位和偏振 |
| 相干长度是超过即严格无条纹的开关 | 可见度随光谱与延迟变化，无统一硬截止 |
| 每个薄膜题都附加 $\lambda_0/2$ | 只看两束之间相对反射相位，可能为零 |
| 牛顿环半径等间隔 | 等差的是平方半径；外侧更密 |
| Michelson 镜移一波长通过一条纹 | 法向双程下镜移半波长就通过一条同类条纹 |
| 单缝奇数半波带给精确明纹位置 | 只是估算，精确副极大来自 $\tan\gamma=\gamma$ |
| 光栅几何允许级次全都可见 | 还要排缺级，并检查角度与观察范围 |
| 自然光过每一片都减半 | 只首片按统计平均减半，后面用相邻轴夹角 |
| 透射亮度不随检偏器转动就一定是自然光 | 圆偏振也可能；需进一步鉴别 |
| 起偏角是两条光线的夹角 | 从入射侧界面法线量起；反射与折射线在此互相垂直 |
| Bragg 角就是通常法向入射角 | Bragg 角从晶面量，常与常规法向角互余 |

### 49. 原创闭卷自测：先列模型，再打开答案

下面各题为本篇重新设计的练习，用于检查纲要中的解题能力。题干、数值和解析均不据导出中的“历年真题”说法冒充真实考题，也不预判本次试卷权重。

#### 自测 1｜正交初值与动势能

$\omega_0=5.0\,\mathrm{rad/s}$，$x_0=0$、$v_0=-0.20\,\mathrm{m/s}$。写出位移方程，并求动、势能相等时的位移。

::: details 展开解析 1
$A=|v_0|/\omega_0=0.040\,\mathrm m$。$\cos\varphi=0$、$\sin\varphi=1$，故 $\varphi=\pi/2$：$x=0.040\cos(5t+\pi/2)\,\mathrm m$。

动、势能相等要求 $x=\pm A/\sqrt2=\pm0.02828\,\mathrm m$。初始点是平衡位置，不代表振幅为零。
:::

#### 自测 2｜合振幅与拍频

两个同频振动幅值分别为 $3\,\mathrm{mm}$、$4\,\mathrm{mm}$，相差 $\pi/2$，求合振幅。另有两等幅振动频率 $120\,\mathrm{Hz}$、$124\,\mathrm{Hz}$，求拍周期。

::: details 展开解析 2
同频合振幅为 $\sqrt{3^2+4^2}=5\,\mathrm{mm}$。第二个问题的拍频为 $4\,\mathrm{Hz}$，拍周期为 $0.25\,\mathrm s$。两者分属同频相量合成与近频振幅调制，不能混用同一恒定合振幅表达式。
:::

#### 自测 3｜阻尼频率与共振峰

$\omega_0=10\,\mathrm{rad/s}$、$\beta=8.0\,\mathrm{s^{-1}}$。系统是否欠阻尼？是否有非零频率的位移共振峰？

::: details 展开解析 3
$8<10$，所以欠阻尼，$\omega_d=\sqrt{100-64}=6.0\,\mathrm{rad/s}$。

但是 $8>10/\sqrt2$，$\omega_0^2-2\beta^2<0$，没有非零频率的位移共振峰。这是“会自由振荡”与“位移响应有共振峰”并不等价的例子。
:::

#### 自测 4｜由波函数读传播和运动

$y=0.020\cos(8\pi t+2\pi x-\pi/3)\,\mathrm m$，$x$ 以米计。求传播方向、波速，以及原点零时刻的速度正负。

::: details 展开解析 4
时间项与空间项同号，向左传播。$\omega=8\pi$、$k=2\pi$，故波速大小 $u=4.0\,\mathrm{m/s}$。

$v_y(0,0)=-0.020(8\pi)\sin(-\pi/3)>0$，大小约 $0.4353\,\mathrm{m/s}$。波向左并不妨碍此处质元此刻向上。
:::

#### 自测 5｜空间衰减和声强级

无吸收点声源在某处产生 $I=10^{-6}\,\mathrm{W/m^2}$，求声强级。若距离增大为原来十倍，新声强级是多少？

::: details 展开解析 5
初始 $L_I=10\log_{10}(10^6)=60\,\mathrm{dB}$。距离十倍，声强降为百分之一，下降 $20\,\mathrm{dB}$，所以是 $40\,\mathrm{dB}$。注意反平方的是强度，不是振幅。
:::

#### 自测 6｜不同初相的干涉

两波在观察点分振幅相等，波长 $1.20\,\mathrm m$，源初相差 $\varphi_2-\varphi_1=\pi$，路程差 $r_2-r_1=0.60\,\mathrm m$。该点是加强还是完全相消？

::: details 展开解析 6
$\Delta\phi=\pi-2\pi(0.60/1.20)=0$，所以加强；合振幅为单束的两倍。半波长的传播相位差补偿了源的反相，不能只看路程差。
:::

#### 自测 7｜驻波节点和模态

$y=0.040\sin(4\pi x)\cos(40\pi t)\,\mathrm m$。求相邻波节间距；若弦两端固定在 $x=0$ 和 $x=1.0\,\mathrm m$，是第几模态？

::: details 展开解析 7
$k=4\pi$，$\lambda=0.50\,\mathrm m$，相邻波节间距 $0.25\,\mathrm m$。$L=n\lambda/2$ 给出 $n=4$，共有四个波腹、五个波节（含两端）。当地最大振幅并不处处为 $0.040\,\mathrm m$，而是 $0.040|\sin4\pi x|$。
:::

#### 自测 8｜超声回波反演

静止发射器发出 $30.0\,\mathrm{kHz}$ 超声，迎面目标回波为 $33.0\,\mathrm{kHz}$，声速 $336\,\mathrm{m/s}$。求目标速率。

::: details 展开解析 8
双次频移给 $v=336(33-30)/(33+30)=16.0\,\mathrm{m/s}$。只算运动接收者会得到不同错误结果；目标反射时还扮演运动波源。
:::

#### 自测 9｜双缝薄片与浸液

空气中双缝某波长的条纹间距为 $2.0\,\mathrm{mm}$。给一缝加薄片，新增光程为三个真空波长。求原零级条纹移动量及方向。另将无薄片装置整体浸入 $n=4/3$ 的介质，间距变成多少？

::: details 展开解析 9
均匀薄片移过三条纹，原零级明纹向该缝移动 $6.0\,\mathrm{mm}$，间距保持 $2.0\,\mathrm{mm}$。整体浸液是另一种操作，波长缩小，间距变为 $2.0/(4/3)=1.5\,\mathrm{mm}$。
:::

#### 自测 10｜薄膜到底该用哪一行条件

空气—膜—玻璃的折射率依次为 $1.00,1.25,1.60$，法向照射，设计波长 $500\,\mathrm{nm}$。求反射相消的最薄正厚度，并判断能否仅凭该厚度宣称完全消反。

::: details 展开解析 10
两次反射均从低折射率到高折射率，彼此反射相位差为零。相消要求 $2nh=\lambda_0/2$，故 $h=100\,\mathrm{nm}$。

完全消反还须 $n^2=n_1n_3$；这里 $1.25^2=1.5625\ne1.60$，因此相位条件满足，但不能宣称反射严格为零。
:::

#### 自测 11｜劈尖与牛顿环的变化

某空气劈尖的相邻暗纹间距为 $0.60\,\mathrm{mm}$，夹角不变，将间隙填入 $n=1.50$ 的液体。新间距多少？另一个空气牛顿环装置若缓慢抬起透镜，同级暗环向外还是向内？

::: details 展开解析 11
间距与 $n$ 成反比，新间距为 $0.40\,\mathrm{mm}$。牛顿环抬起时中心间隙增加；为满足同级所需厚度，环半径减小，向内收缩。此处区分的是两种几何装置。
:::

#### 自测 12｜Michelson 与相干长度

用 $600\,\mathrm{nm}$ 光，镜面沿法向移动 $9.0\,\mu\mathrm m$，有多少条同类条纹通过？如果相干长度约为 $0.50\,\mathrm{mm}$，两臂几何长度差为 $1.0\,\mathrm{mm}$，能否预期高对比条纹？

::: details 展开解析 12
条纹数 $N=2\times9.0/0.600=30$。两臂光程差约 $2.0\,\mathrm{mm}$，远超 $0.50\,\mathrm{mm}$ 的相干长度量级，通常不应预期高对比条纹。移动条纹数反映变化量，相干要求关注绝对光程差，两者不同。
:::

#### 自测 13｜单缝与光栅计数

$a=3.0\,\mu\mathrm m$、$d=7.5\,\mu\mathrm m$、$\lambda_0=0.50\,\mu\mathrm m$。中央单缝包络内有几个光栅主极大？哪些非零级次会缺级？

::: details 展开解析 13
中央包络要求 $|m|<d/a=2.5$，所以 $m=0,\pm1,\pm2$，共五条，均满足角度可传播。

$d/a=5/2$，最简有理数关系给缺级 $m=\pm5,\pm10,\ldots$，不是“第 2.5 级”。单缝一阶暗纹是 $a\sin\theta=\lambda_0$，不要与这些光栅级次混称。
:::

#### 自测 14｜圆孔与 Bragg 角

圆孔直径翻倍、波长不变，最小分辨角如何变化？X 射线 $\lambda_0=0.20\,\mathrm{nm}$，某晶面间距 $d_c=0.20\,\mathrm{nm}$，一级 Bragg 峰的 $\theta_B$ 和 $2\theta_B$ 各多少？

::: details 展开解析 14
最小分辨角减半。Bragg 条件给 $\sin\theta_B=\lambda_0/(2d_c)=1/2$，所以 $\theta_B=30^\circ$，仪器散射角读数为 $60^\circ$。
:::

#### 自测 15｜偏振片顺序

自然光先过 $0^\circ$，再过 $60^\circ$，最后过 $90^\circ$ 的理想偏振片。出射强度是多少？若最后一片移到中间，结果如何？

::: details 展开解析 15
原顺序为 $I=(I_0/2)\cos^260^\circ\cos^230^\circ=3I_0/32$。改成 $0^\circ\to90^\circ\to60^\circ$ 时，第二片已经完全消光，末片不能恢复光强，因此输出为零。
:::

#### 自测 16｜Brewster 与概念解释

从空气以 $i_B=60^\circ$ 入射某透明介质，其折射率是多少？反射光电场相对于入射面是什么方向？为何旋转检偏器亮度不变还不能唯一认定自然光？

::: details 展开解析 16
$n=\tan60^\circ=\sqrt3\approx1.732$，反射光为 $s$ 线偏振，电场垂直入射面。圆偏振光通过旋转线检偏器也保持恒定平均透射强度，因此至少需要额外的偏振鉴别步骤。
:::

### 50. 学完后的范围验收

把下面每行当作一个闭卷复述任务。能清楚讲出前提、画出必要图像，并独立完成对应计算，才算把这一块复习到位。

| 对照最新纲要 | 本文入口 | 验收任务 |
| --- | --- | --- |
| §2.1–2.3 SHM、旋转矢量与能量 | 第一篇 1–5 | 由受力/初值写方程，数相位转角，解释能量周期 |
| §2.4 四类振动合成 | 第一篇 6–8 | 求合振幅、拍频、正交轨迹和共同周期 |
| §2.5 阻尼、受迫与共振 | 第一篇 9–10 | 判断阻尼类型，区分频率，给出非零位移峰条件 |
| §3.1 波函数与图像 | 第二篇 11–14 | 延迟法建方程，图像判断传播与质元速度 |
| §3.2 行波能量、球面波、声强级 | 第二篇 15–16 | 解释当地动势能同相，计算功率、距离衰减和 dB |
| §3.3 相干叠加 | 第二篇 17 | 用源初相与路程差共同判极值 |
| §3.4 驻波、半波损失、模态 | 第二篇 18–20 | 节腹位置与相位、边界模态、平均与瞬时能流 |
| §3.5 Doppler、光频移、超声速 | 第二篇 21–22 | 单次频移、两次回波、介质与真空模型边界 |
| §4.1 相干、光程、相干长度 | 第三篇 23–25 | 分波面/分振幅，时间相干与空间相干辨析 |
| §4.2 双缝、薄片、Lloyd 镜 | 第三篇 26–27 | 算位置和间距，画出移纹方向，解释反射相位 |
| §4.3 薄膜、劈尖、牛顿环、Michelson | 第三篇 28–32 | 从两束光路推出厚度/位移/折射率，判断动态条纹 |
| §4.4 单缝与半波带 | 第四篇 34–36 | 暗纹、近似副极大、中央全宽及平移条件 |
| §4.5 光栅与缺级、谱线重叠 | 第四篇 37–39 | 分清包络，列允许整数级次，再排除缺级 |
| §4.6 圆孔分辨 | 第四篇 40 | 区分角半径、角直径、最小分辨角 |
| §4.7 偏振、Malus、Brewster | 第五篇 42–44 | 逐片跟踪强度和方向，辨反射与透射偏振 |
| §4.8 Bragg 衍射 | 第四篇 41 | 从晶面量角，由峰位求晶面间距 |
| §6 五组综合讨论 | 第二篇 15、18–19；第三篇 33；第四篇 37、41；第五篇 42 | 解释振子与行波能量、驻波局部交换、扩展光源、双缝并合、横波偏振与 Bragg 几何 |
| §7 术语表 | 全文符号表、各节定义、本篇回查 | 每个公式说清变量、单位、使用条件 |

如果时间紧，可以先做自测题定位薄弱处，再回读相应章节。单纯浏览答案很容易产生熟悉感；能自己画图、定方向、写出带条件的第一条方程，才是可以迁移到新题目的理解。

## 材料与公开核查说明

范围来源为 2026 年 11 月 15 日更新的 NotebookLM 导出《大学物理（下）期中考试核心大纲与全景学习指南》。导出中关于命题逻辑与真题来源的描述没有附可核查的历年试卷或题型统计，因此本文不将其写成确定的考试预测；自测与例题均重新编写。

正文已在相应位置链接公开教材与大学课程材料，用于核查基础模型、相位条件和公式边界。本文没有复制课件段落、教材例题或真实试题。范围按用户提供的 PPT 纲要逐项覆盖；公式推导和带 **Interpretation:** 标记的解释为本次整理，不等同于教师原话。

光 Doppler 与马赫锥的模型边界另参见 [OpenStax：Doppler Effect for Light](https://openstax.org/books/university-physics-volume-3/pages/5-7-doppler-effect-for-light) 和 [OpenStax：Shock Waves](https://openstax.org/books/university-physics-volume-1/pages/17-8-shock-waves)。

[^scope]: 本文依据这版 PPT 复习纲要覆盖考点；目前可访问的是 NotebookLM 导出，未直接获得教师原始课件与考试通知，因而不会把未知的实际出题范围或权重写成已核实事实。旧版文章仍可作为补充阅读：[[大学物理（下）期中复习：从机械振动到波动光学]]。
[^reflection]: “半波损失”是相位差为 $\pi$ 的记忆方式，不表示波真的少传播了半个波长或损失了一半能量。还要区分弦位移反射与声压反射，二者不能不分变量地套同一口诀。
