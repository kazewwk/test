![](images/page_16_image_0.webp)

<details>
<summary>natural_image</summary>

Abstract circular graphic with two triangular play icons inside, no text or symbols present.
</details>

## 第九章 振动

常见的振动是一种周期性的运动.所谓周期性运动是指在时间上具有重复性或往复性的一种运动,是遍及自然科学界及社会科学界的一种运动形式,例如行星的运动、血液的循环、生态的循环、消费指数的振荡等.非周期性运动可分解为若干个或无限多个周期性运动.如果周期性运动只限于物体在空间某位置附近的“一再往复出现”,就称为机械振动.例如心脏的跳动、钟摆的摆动、活塞的往复运动、固体中原子的振动等,都是机械振动.在物理学中,广义地说,凡描述物质运动状态的物理量,在某一数值附近作周期性的变化,都叫做振动.例如,交流电路中的电流在某一电流值附近作周期性的变化;光波、无线电波传播时,空间某点的电场强度和磁场强度随时间作周期性的变化等.这些振动常称为电磁振荡,虽然在本质上和机械振动不同,但对两者的描述却有着许多共同之处,所以,机械振动的基本规律也是研究其他振动以及波动、波动光学、无线电技术等的基础,在生产技术中有着广泛的应用.

本章主要研究简谐振动，并简要介绍阻尼振动、受迫振动和共振现象、电磁振荡等.

## 9-1 简谐振动 振幅 周期和频率 相位

## 一、简谐振动

振动的形式是多种多样的,情况大多比较复杂.如果振动可以用时间的单一谐和函数,即一个余弦或正弦函数来描述,就称为简谐振动.简谐振动是最简单、最基本的振动.下面以弹簧振子为例,研究简谐振动的运动规律.

如图9-1所示，轻弹簧（质量可以忽略不计）的左端固定，右端连一质量为$m$ 的物体（看作质点），放置在光滑的水平面上.物体所受的阻力略去不计.当物体在位置 $O$ 时，弹簧具有自然长度[图9-1(a)]，此时物体在水平方向所受的合外力为零,位置 O 叫做平衡位置.取平衡位置 O 为坐标原点,水平向右为 Ox 轴的正方向.现将物体向右移到位置 B[图 9-1(b)].此时,由于弹簧被拉长而使物体受到一个指向平衡位置的弹性力.撤去外力后,物体将会在弹性力的作用下向

左加速运动, 当抵达平衡位置时, 物体所受的弹性力减小到零. 但物体的惯性会使它继续向左运动, 致使弹簧被压缩, 因弹簧被压缩而出现的弹性力将阻碍物体的运动, 使物体的运动速度减小, 到达点 C 时, 速度减小到零 [图 9-1(c)]. 此时物体又将在弹性力的作用下, 从 C 点返回, 向右运动. 这样, 在弹性力作用下, 物体将在平衡位置附近作往复运动, 这一包含轻质弹簧和物体的振动系统就叫做弹簧振子.

![](images/page_17_image_4.webp)

<details>
<summary>text_image</summary>

(a)
O
x
(b)
B
x
(c)
C
x
</details>

图 9-1 弹簧振子的振动

由胡克定律可知,物体所受到的弹性力 F 与物体相对于平衡位置的位移 x 成正比,其方向与位移的方向相反,始终指向平衡位置,故此力常称为恢复力.于是有

$$
F = - k x
$$

式中比例常量 k 为弹簧的弹性系数, 它由弹簧本身的性质(材料、形状、大小等)所决定, 负号表示力与位移的方向相反. 根据牛顿第二定律, 物体的加速度为

$$
a = \frac {F}{m} = - \frac {k}{m} x \tag {9-1}
$$

对于一个给定的弹簧振子，k 与 m 都是常量，而且都是正值，其比值可用另一个常量  $\omega$  的二次方表示，即

$$
\frac {k}{m} = \omega^ {2} \tag {9-2}
$$

这样式(9-1)可写成

$$
a = - \omega^ {2} x \tag {9-3}
$$

上式说明,弹簧振子的加速度 a 与位移的大小 x 成正比,而且方向相反.人们把具有这种特征的振动叫做简谐振动.

式 $(9-3)$ 也可写成

$$
\frac {\mathrm{d} ^ {2} x}{\mathrm{d} t ^ {2}} = - \omega^ {2} x \tag {9-4}
$$

这就是简谐振动的运动微分方程,其解为

$$
x = A \cos (\omega t + \varphi) \tag {9-5}
$$

它是简谐振动的运动方程,简称简谐振动方程.式中 A 和  $\varphi$  是积分常量,它们的物理意义将在下面讨论.由上式可知,当物体作简谐振动时,其位移是时间的余弦函数 $^{①}$ .这也就是为什么把运动方程具有式(9-3)—式(9-5)形式的振动叫做简谐振动的原因.

将式(9-5)对时间求一阶、二阶导数,可分别得到简谐振动物体的速度 v 和加速度 a:

$$
v = \frac {\mathrm{d} x}{\mathrm{d} t} = - \omega A \sin (\omega t + \varphi) \tag {9-6}
$$

$$
a = \frac {\mathrm{d} ^ {2} x}{\mathrm{d} t ^ {2}} = - \omega^ {2} A \cos (\omega t + \varphi) \tag {9-7}
$$

由式(9-5)、式(9-6)和式(9-7)，可作出图9-2所示的x-t、v-t和a-t图.由图可以看出，物体作简谐振动时，它的位移、速度和加速度都是作相同周期性变化的.

现在我们来讨论式(9-5)中描述简谐振动特征的物理量 $A, \omega, (\omega t + \varphi)$ 及其相关概念: 振

![](images/page_18_chart_9.webp)

<details>
<summary>line</summary>

| Signal | Amplitude |
| --- | --- |
| (a) | \(\omega A\) |
| (b) | \(-\omega A\) |
| (c) | \(\omega^{2}A\) |
</details>

图9-2 简谐振动图解 $(\varphi = 0)$

幅、周期（频率、角频率）和相位（初相位），其中相位的概念尤为重要.

## 二、振幅

在简谐振动方程 $x = A\cos (\omega t + \varphi)$ 中，因为 $\cos (\omega t + \varphi)$ 的值在 $+1$ 和-1之间，所以物体的位移亦在 $+A$ 和 $-A$ 之间.我们把简谐振动物体离开平衡位置最大位移的绝对值 $A$ ，称为振幅

## 三、周期和频率

物体作一次完全振动所经历的时间叫做振动的周期,用 T 表示,周期的单位名称是秒,符号为 s.例如在图 9-1 中,物体自位置 B 经 O 到达 C,然后再回到 B,所经历的时间就是一个周期.所以物体在任意时刻 t 的位移和速度,应与物体在时刻  $t+T$  的位移和速度完全相同,于是有

$$
x = A \cos (\omega t + \varphi) = A \cos [ \omega (t + T) + \varphi ] = A \cos (\omega t + \varphi + \omega T)
$$

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 因为 $\cos (\omega t + \varphi) = \sin (\omega t + \varphi +\pi /2)$，若令 $\varphi^{\prime} = \varphi +\pi /2$，则式(9-5)可写成 $x = A\sin (\omega t + \varphi ')$. 所以也可以说，物体作简谐振动时，位移是时间的正弦函数. 单一的余弦或正弦函数都是简谐函数，但为统一起见，本书采用余弦函数.</span></small>

由于余弦函数的周期性,物体作一次完全振动后应有  $\omega T = 2\pi$ .于是,可得

$$
T = \frac {2 \pi}{\omega} \tag {9-8}
$$

由于弹簧振子的  $\omega=\sqrt{k/m}$ ，所以弹簧振子的周期为

$$
T = 2 \pi \sqrt {\frac {m}{k}} \tag {9-9}
$$

单位时间内物体所作的完全振动的次数叫做频率,用  $\nu$  表示,它的单位名称是赫兹,符号为 Hz.显然,频率与周期的关系为

$$
\nu = \frac {1}{T} = \frac {\omega}{2 \pi} \tag {9-10}
$$

由此还可知

$$
\omega = 2 \pi \nu \tag {9-11}
$$

即  $\omega$  等于物体在单位时间内所作的完全振动次数的  $2\pi$  倍,  $\omega$  叫做角频率（又称圆频率）, 单位是  $rad \cdot s^{-1}$  （弧度每秒）. 至于弹簧振子的频率, 不难得知为

$$
\nu = \frac {1}{2 \pi} \sqrt {\frac {k}{m}} \tag {9-12}
$$

由于弹簧振子的角频率  $\omega=\sqrt{k/m}$  是由弹簧振子的质量 m 和弹性系数 k 所决定的, 所以周期和频率只和振动系统本身的物理性质有关. 这种只由振动系统本身的固有属性所决定的周期和频率, 叫做振动的固有周期和固有频率.

## 四、相位

在力学中,物体在某一时刻的运动状态可用位矢和速度来描述,下面可以看到,对振幅和角频率都已给定的简谐振动,它的运动状态可用“相位”这一物理量来决定.由式(9-5)和式(9-6)可看出,当振幅A和角频率 $\omega$ 一定时,振动物体在任一时刻相对平衡位置的位移和速度都取决于物理量 $(\omega t+\varphi)$ .也就是说, $(\omega t+\varphi)$ 既决定了振动物体在任意时刻相对平衡位置的位移,也决定了它在该时刻的速度. $(\omega t+\varphi)$ 叫做振动的相位,它是决定简谐振动物体运动状态的物理量.例如图9-1中的弹簧振子,当相位 $(\omega t_{1}+\varphi)=\pi/2$ 时,x=0,v=- $\omega A$ ,即在 $t_{1}$ 时刻物体在平衡位置,并以速率 $\omega A$ 向左运动;而当相位 $(\omega t_{2}+\varphi)=3\pi/2$ 时,x=0,v= $\omega A$ ,即在 $t_{2}$ 时刻物体也在平衡位置,但以速率 $\omega A$ 向右运动.可见,在 $t_{1}$ 和 $t_{2}$ 两时刻,由于振动的相位不同,物体的运动状态也不相同.此外,当振动物体的相位经历了 $2\pi$ 的变化, 亦即相位由 $(\omega t + \varphi)$ 变为 $(\omega t + \varphi + 2\pi) = [\omega (t + T) + \varphi]$, 振动经历了一个周期时, 物体恢复到原来的运动状态. 由此可见, 用相位描述物体的运动状态, 还能充分体现出简谐振动的周期性.

当 $t = 0$ 时，相位 $(\omega t + \varphi) = \varphi$ ，故 $\varphi$ 叫做初相位，简称初相。它是决定初始时刻（即开始计时的起点）振动物体运动状态的物理量。例如，若 $\varphi = 0$ ，则在 $t = 0$ 时，由式(9-5)和式(9-6)可分别得出 $x_0 = A$ 及 $v_{0} = 0$ ，这表示我们所选的计时起点，是物体位于正最大位移处且速率为零的这一时刻。

## 五、常量 $A$ 和 $\varphi$ 的确定

如前所述,简谐振动方程  $x=A\cos(\omega t+\varphi)$  中的角频率  $\omega$  是由振动系统本身的性质所决定的.那么,现在来说明在角频率已经确定的条件下,如果已经知道了 t=0 时物体相对平衡位置的位移  $x_{0}$  和速度  $v_{0}$ , 就可确定出振动的振幅 A 和初相  $\varphi$ . 由式(9-5)和(9-6)可得

$$
x _ {0} = A \cos \varphi
$$

$$
v _ {0} = - \omega A \sin \varphi
$$

其中 $\omega A$ 即为简谐振动的最大速率. 当速率最大时振子的位移为零. 而由此两式可得 $A, \varphi$ 的解为

$$
A = \sqrt {x _ {0} ^ {2} + \frac {v _ {0} ^ {2}}{\omega^ {2}}} \tag {9-13}
$$

$$
\tan \varphi = \frac {- v _ {0}}{\omega x _ {0}} \tag {9-14}
$$

式中 $\varphi$ 所在象限可由 $x_0$ 及 $v_{0}$ 的正负号确定.

一般约定: 当  $x_{0}>0, v_{0}<0$  时的  $\varphi$  取在第一象限的值;  $x_{0}<0, v_{0}<0$  时的  $\varphi$  取在第二象限的值;  $x_{0}<0, v_{0}>0$  时的  $\varphi$  取在第三象限的值;  $x_{0}>0, v_{0}>0$  时的  $\varphi$  取在第四象限的值.

物体在 t=0 时的位移  $x_{0}$  和速度  $v_{0}$  叫做初始条件. 上述结果说明, 对一定的弹簧振子(即  $\omega$  为已知量), 它的振幅 A 和初相  $\varphi$  是由初始条件决定的.

总之,对于给定的振动系统,周期(或频率)由振动系统本身的性质决定,而振幅和初相则由初始条件决定.

## 9-2 旋转矢量

本节介绍简谐振动的旋转矢量表示法.如图9-3所示,自Ox轴的原点O作一矢量A,它的模等于振动的振幅A,使矢量A在Oxy平面内绕点O作逆时针方向的匀角速转动,其角速度与振动的角频率 $\omega$ 相等,这个矢量就叫做旋转矢量.设在t=0时,矢量A的矢端在位置 $M_{0}$ ,它与Ox轴的夹角为 $\varphi$ ;在时刻t,矢量A的矢端在位置M.在这过程中,矢量A沿逆时针方向转过了角度 $\omega t$ ,它与Ox轴间的夹角为 $\omega t+\varphi$ .由图可见,矢量A在Ox轴上的投影为 $x=A\cos(\omega t+\varphi)^{①}$ .与式(9-5)比较,它恰是沿Ox轴作简谐振动的物体在t时刻相对于原点O的位移.因此,旋转矢量A的矢端M在Ox轴上的投影点P的运动,可表示物体在Ox轴上的简谐振动.矢量A以角速度 $\omega$ 旋转一周,相当于物体在x轴上作一次完全振动.

在旋转矢量图上,不仅可以确定作简谐振动的物体的位移 x,而且也能确定它的速度 v 和加速度 a.由于作匀速圆周运动的物体的速度是  $v_{m} = \omega A$ , 在时刻 t, 它在 Ox 轴上的投影是  $v = v_{m} \cos(\omega t + \varphi + \pi / 2) = -\omega A \sin(\omega t + \varphi)$ , 这正是式 (9-6) 给出的物体作简谐振动的速度公式.作匀速圆周运动的物体的向心加速度是  $a_{n} = \omega^{2} A$ , 在时刻 t, 它在 Ox 轴上的投影是  $a = a_{n} \cos(\omega t + \varphi + \pi) = -\omega^{2} A \cos(\omega t + \varphi)$ , 这正是式 (9-7) 给出的物体作简谐振动的加速度公式(见图 9-4).

![](images/page_21_image_5.webp)

<details>
<summary>text_image</summary>

y
M
ω
A
ωt+φ
ωt
φ
M₀
O
x
P
x
</details>

图9-3 旋转矢量图

![](images/page_21_image_7.webp)

<details>
<summary>text_image</summary>

ωt+φ
ωt+φ+π/2
v_m
a_n
A
O
a
v
x
x
</details>

图 9-4 旋转矢量图中的速度和加速度

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 矢量 A 既可以在 Ox 轴上投影  $x = A \cos(\omega t + \varphi)$ ，也可以在 Oy 轴上投影  $y = A \sin(\omega t + \varphi)$ 。本书采用在 Ox 轴上的投影。</span></small>

必须强调指出,旋转矢量本身并不作简谐振动,我们是利用旋转矢量端点在 $Ox$ 轴上的投影点的运动,来形象地展示简谐振动的规律的.下面我们就用这个方法来描绘某一简谐振动 $x = A\cos (\omega t + \pi /4)$ 的位移-时间 $(x - t)$ 图线,并以此来帮助大家领会这层意思.如图9-5所示,若把旋转矢量图的 $Ox$ 轴正方向画成竖直向上,则可在其右侧作出简谐振动的 $x - t$ 图线,这只需平行地画出 $Ox$ 轴,并使 $t$ 轴水平向右就行了.在 $t = 0$ 时,矢量 $A$ 与 $Ox$ 轴的夹角为初相 $\varphi = \pi /4$,矢端位于 $a$ 点,而 $a$ 点在 $Ox$ 轴上的投影便是 $x - t$ 图中的 $a'$ 点,此时物体位于 $x = A / \sqrt{2}$ 处,并开始朝 $Ox$ 轴的负方向运动.经过 $T / 8$ 时间,$A$ 转过 $\pi /4$ 角度,使相位 $(\omega t + \varphi) = \pi /2$,则其矢端位于 $b$ 点,而 $b$ 点在 $Ox$ 轴上的投影点即是 $x - t$ 图中的 $b'$ 点,此时物体位于平衡位置,并继续朝 $Ox$ 轴的负方向运动……这样经过一个周期的时间,相位变化了 $2\pi$,一切又将重复进行下去.大家已经看到,旋转矢量图不仅为我们提供了一幅直观而清晰的简谐振动图像,而且借此我们能一目了然地弄清相位的概念和作用,对进一步研究振动问题十分有益.

![](images/page_22_image_3.webp)

<details>
<summary>text_image</summary>

a
π/4
b
O
c
d
e
x
a'
b' T/4 3T/8 T/2
O
T/8
c' 5T/8 3T/4 7T/8 T
d'
e'
t
</details>

图 9-5 旋转矢量图及简谐振动的 x-t 图线

利用旋转矢量还可以比较两个同频率简谐振动的“步调”如何.设有下列两个简谐振动:

$$
x _ {1} = A _ {1} \cos (\omega t + \varphi_ {1})
$$

$$
x _ {2} = A _ {2} \cos (\omega t + \varphi_ {2})
$$

它们的相位之差叫相位差，用 $\Delta \varphi$ 表示:

$$
\Delta \varphi = (\omega t + \varphi_ {2}) - (\omega t + \varphi_ {1}) = \varphi_ {2} - \varphi_ {1} \tag {9-15}
$$

即两个同频率的简谐振动在任意时刻的相位差,都等于其初相差.如果  $\Delta\varphi=\varphi_{2}-\varphi_{1}>0$  [图9-6(a)],我们就说  $x_{2}$  振动超前  $x_{1}$  振动  $\Delta\varphi$ ,或者说  $x_{1}$  振动落后  $x_{2}$  振动  $\Delta\varphi$ .另一方面,由于简谐振动具有连续性,所以为简便计,常把  $\left|\Delta\varphi\right|$  的值限定为  $\leqslant\pi$  的值.例如当  $\Delta\varphi=3\pi/2$  时[图9-6(b)],我们通常不说  $x_{2}$  振动超前  $x_{1}$  振动  $3\pi/2$ ,而说成  $x_{2}$  振动落后  $x_{1}$  振动  $\pi/2$ ,或说  $x_{1}$  振动超前  $x_{2}$  振动  $\pi/2$ .

![](images/page_23_image_2.webp)

<details>
<summary>text_image</summary>

A₂
φ₂
φ₁
O
x
A₁
</details>

(a)

![](images/page_23_image_4.webp)

<details>
<summary>text_image</summary>

3π/2
O
x
A₁
A₂
</details>

(b)

图9-6 两个简谐振动的相位差

如果 $\Delta \varphi = 0$ (或者 $2\pi$ 的整数倍), 我们就说两个振动是同相的, 即它们将同时到达正最大位移处, 同时到达平衡位置, 又同时到达负最大位移处, 两个振动的“步调”完全一致. 如果 $\Delta \varphi = \pi$ (或者 $\pi$ 的奇数倍), 就说两个振动是反相的, 即当它们中的一个到达正最大位移处时, 另一个却到达负最大位移处, 两个振动的“步调”完全相反. 同相和反相的旋转矢量及 $x - t$ 曲线如图9-7所示.

![](images/page_23_image_8.webp)

图9-7 同相和反相的旋转矢量及 $x - t$ 曲线

仿此,我们不难从相位上来比较简谐振动的位移、速度和加速度相互间的“步调”如何.事实上,这只需将简谐振动的速度式(9-6)改写成

$$
v = - \omega A \sin (\omega t + \varphi) = \omega A \cos \left(\omega t + \varphi + \frac {\pi}{2}\right)
$$

并将加速度式(9-7)改写成

$$
a = - \omega^ {2} A \cos (\omega t + \varphi) = \omega^ {2} A \cos (\omega t + \varphi + \pi)
$$

从而可以看出:加速度与位移反相,速度比位移超前  $\pi/2$ ,而比加速度落后  $\pi/2$ .

## 例

![](images/page_24_image_3.webp)

一质量为 0.01 kg 的物体作简谐振动, 其振幅为 0.08 m, 周期为 4 s, 起始时刻物体在 x=0.04 m 处, 向 Ox 轴负方向运动(图 9-8). 试求:

(1)  $t = 1.0 \, s$  时, 物体所处的位置和所受的力;
(2) 由起始位置运动到  $x = -0.04 \, m$  处所需要的最短时间.

![](images/page_24_image_8.webp)

<details>
<summary>text_image</summary>

-0.08 -0.04 O 0.04 0.08 x/m
</details>

图9-8

解 先求简谐振动方程.设

$$
x = A \cos (\omega t + \varphi)
$$

按题意, $A=0.08\ m$ .因为T=4 s,由式(9-8)有

$$
\omega = \frac {2 \pi}{T} = \frac {\pi}{2} \mathrm{rad} \cdot \mathrm{s} ^ {- 1}
$$

以 t=0 时, x=0.04 m, 代入简谐振动方程得

$$
0. 0 4 = 0. 0 8 \cos \varphi
$$

所以

$$
\varphi = \pm \frac {\pi}{3}
$$

作旋转矢量图 9-9, 从图中可知, 应取

$$
\varphi = \frac {\pi}{3}
$$

得 $x = 0.08\cos \left(\frac{\pi}{2} t + \frac{\pi}{3}\right)$

(1) 将  $t = 1.0 \, s$  代入上式, 得

$$
x = - 0. 0 6 9 \mathrm{m}
$$

![](images/page_24_image_23.webp)

<details>
<summary>text_image</summary>

t时刻
ωt
π/3
O
π/3
起始时刻
ω
-0.08 -0.04 0.04 x/m
</details>

图9-9

负号说明物体在平衡位置 O 的左方. 受力为

$$
\begin{array}{l} F = - k x = - m \omega^ {2} x \\ = - 0. 0 1 \times \left(\frac {\pi}{2}\right) ^ {2} \times (- 0. 0 6 9) \mathrm{N} \\ = 1. 7 0 \times 1 0 ^ {- 3} \mathrm{N} \\ \end{array}
$$

力的方向沿 Ox 轴的正方向, 指向平衡位置.

（2）设物体由起始位置运动到  $x = -0.04 \, m$  处所需的最短时间为 t. 把  $x = -0.04 \, m$  代入运动方程, 得

$$
- 0. 0 4 = 0. 0 8 \cos \left(\frac {\pi}{2} t + \frac {\pi}{3}\right)
$$

所以  $t=\frac{\arccos\left(-\frac{1}{2}\right)-\frac{\pi}{3}}{\frac{\pi}{2}}\quad s=\frac{2}{3}\quad s=0.667\quad s$

求 t 的另一个更简便的方法是, 直接从矢量图 9-9 中即可看出

$$
\omega t = \frac {\pi}{3}
$$

故  $t=\frac{\pi/3}{\pi/2}$  s= $\frac{2}{3}$  s=0.667 s

## 9- 3 单摆和复摆

## 一、单摆

如图 9-10 所示, 细线的一端固定在点 A, 另一端悬挂一体积很小、质量为 m 的重物, 细线的质量和伸长可忽略不计. 细线静止地处于竖直位置时, 重物在位置 O. 此时, 作用在重物上的合外力为零, 位置 O 即为平衡位置. 若把重物从平衡

位置略微移开后放手,重物就在平衡位置附近往复地运动.这一振动系统叫做单摆.通常把重物叫做摆锤,把细线叫做摆线.

设在某一时刻,单摆的摆线偏离竖直线的角位移为  $\theta$  (图 9-10),并规定摆锤在平衡位置的右方时  $\theta$  为正,在左方时  $\theta$  为负.若悬线长为 l,则重力 P 对点 A 的力矩为  $M = -mgl\sin \theta$ , 负号表示力矩方向与角位移  $\theta$  的方向相反.拉力  $F_{T}$  对该点的力矩为零.当角位移  $\theta$  很小时(小于  $5^{\circ}$ ),  $\sin \theta \approx \theta^{①}$ , 则摆锤所受的力矩为

$$
M = - m g l \theta
$$

![](images/page_25_image_12.webp)

<details>
<summary>text_image</summary>

A
θ
l
F_T
m
O
P
</details>

图9-10 单摆

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① $\sin \theta$ 可展开为级数 $\sin \theta = \theta -\frac{\theta^3}{3!} +\frac{\theta^5}{5!} -\dots .$ 如 $\theta = 15^{\circ} = 0.2618\mathrm{rad},\frac{\sin\theta}{\theta} = 0.9885$；如 $\theta = 5^{\circ} = 0.0873\mathrm{rad}$，$\frac{\sin\theta}{\theta} = 0.9987.$ 所以 $\theta < 5^{\circ}$ 时，可认为 $\sin \theta \approx \theta$。</span></small>

式中 M 与  $\theta$  的关系, 恰似弹性力 F 与位移 x 的关系 $^{①}$ . 根据转动定律  $M = J \frac{d^{2}\theta}{dt^{2}}$ , 单摆的角加速度为

$$
\frac {\mathrm{d} ^ {2} \theta}{\mathrm{d} t ^ {2}} = - \frac {m g l}{J} \theta
$$

式中 $J$ 是摆锤对悬挂点 $A$ 的转动惯量 $(J = ml^2)$. 因此, 上式可写成

$$
\frac {\mathrm{d} ^ {2} \theta}{\mathrm{d} t ^ {2}} = - \frac {g}{l} \theta \tag {9-16}
$$

上式表明,在  $\theta$  很小时,单摆的角加速度与角位移成正比但方向相反,这与式(9-4)的形式完全一样.可见单摆的运动具有简谐振动的特征,因而也是简谐振动.

把上式与式(9-4)比较,可得单摆的角频率和周期分别为

$$
\omega = \sqrt {\frac {g}{l}}, \quad T = 2 \pi \sqrt {\frac {l}{g}} \tag {9-17}
$$

可见,单摆的周期取决于摆长和该处的重力加速度.利用上式,可通过测量单摆的周期以确定该地点的重力加速度.

## 二、复摆

如图 9-11 所示, 质量为 m 的任意形状的物体, 被支持在无摩擦的水平轴 O 上. 将它拉开一个微小角位移  $\theta$  后释放, 物体将绕轴 O 作微小的自由摆动. 这样的装置叫做复摆. 复摆对轴 O 的转动惯量为 J, 复摆的质心 C 到 O 的距离 OC = l.

复摆在某一时刻受到的重力矩为  $M = -mgl \sin \theta$ . 当摆角很小时,  $\sin \theta \approx \theta$ , 有  $M = -mgl \theta$ , 若不计空气阻力, 则由转动定律得

$$
\frac {\mathrm{d} ^ {2} \theta}{\mathrm{d} t ^ {2}} = - \frac {m g l}{J} \theta \tag {9-18}
$$

![](images/page_26_image_14.webp)

<details>
<summary>text_image</summary>

O
l
θ
C
mg
</details>

图9-11 复摆

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 如果物体所受的力(或合力)F与位移x成正比,且方向相反,但力的本质不是弹性恢复力,那么这种力通常称为准恢复力.不难明白,物体在准恢复力的作用下也是作简谐振动的.</span></small>

把上式与式(9-4)及式(9-16)相比较, 可知复摆的运动在摆角很小时可视为简谐振动, 其角频率和周期分别为

$$
\omega = \sqrt {\frac {m g l}{J}}, \quad T = 2 \pi \sqrt {\frac {J}{m g l}} \tag {9-19}
$$

式(9-19)可以用于已知复摆对轴 O 的转动惯量 J 和复摆质心与该轴的距离 l, 通过实验测出复摆的周期 T, 求得该地点的重力加速度; 更多地用于已知 g 和 l, 由实验测得 T, 求得复摆对轴 O 的转动惯量 J.

## \* 例①

半径为 $r$ 的匀质圆球，可沿半径为 $R$ 的固定大球壳的内表面作纯滚动，如图9-12所示.试求圆球绕平衡位置作微小振动的运动方程及其周期

解 对小球作如图所示的受力分析,其中 mg 和  $F_{N}$  分别为匀质圆球所受重力和支持力.F 为大球壳作用于匀质圆球的静摩擦力,设其作用力沿切线方向.由质心运动定理及对质心轴的转动定律,得

$$
- (m g \sin \theta + F) = m a _ {t} \tag {1}
$$

$$
F r = \frac {2}{5} m r ^ {2} \alpha \tag {2}
$$

其中  $\alpha, a_{1}$  分别为小球相对于质心的角加速度和质心的切向加速度，且有

$$
a _ {\mathrm{t}} = (R - r) \frac {\mathrm{d} ^ {2} \theta}{\mathrm{d} t ^ {2}} \tag {3}
$$

又因小球沿球壳内表面作纯滚动,则有

$$
a _ {1} = r \alpha \tag {4}
$$

联立式(1)、式(2)、式(3)、式(4)，得运动方程

$$
\frac {7}{5} (R - r) \frac {\mathrm{d} ^ {2} \theta}{\mathrm{d} t ^ {2}} = - g \sin \theta
$$

在角 $\theta$ 很小的情况下，有 $\sin \theta \approx \theta$ ，上式写为

$$
\frac {\mathrm{d} ^ {2} \theta}{\mathrm{d} t ^ {2}} = - \omega^ {2} \theta
$$

式中 $\omega^2 = 5g / 7(R - r)$. 显然, 小球的运动方程为简谐振动方程, 所以小球的运动周期为

$$
T = 2 \pi \sqrt {\frac {7 (R - r)}{5 g}}
$$

![](images/page_27_image_20.webp)

<details>
<summary>text_image</summary>

O
R
θ
FN
r
F
mg
</details>

图9-12

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 该题用到刚体的平面平行运动,请读者参见本书上册第四章第4-5节有关内容.</span></small>

## 9-4 简谐振动的能量

我们仍以图9-1所示的弹簧振子为例来说明简谐振动系统的能量.设在某一时刻,物体的速度为v,则系统的动能为

$$
E _ {\mathrm{k}} = \frac {1}{2} m v ^ {2} = \frac {1}{2} m \omega^ {2} A ^ {2} \sin^ {2} (\omega t + \varphi) \tag {9-20}
$$

若在该时刻物体的位移为 $x$ ，则系统的弹性势能为

$$
E _ {\mathrm{p}} = \frac {1}{2} k x ^ {2} = \frac {1}{2} k A ^ {2} \cos^ {2} (\omega t + \varphi) \tag {9-21}
$$

由以上两式可知,系统的动能和势能都随时间 t 作周期性的变化.当物体的位移最大时,势能达到最大值,但此时动能为零;当物体的位移为零时,势能为零,但动能却达到最大值.

系统的总能量为

$$
E = E _ {\mathrm{k}} + E _ {\mathrm{p}} = \frac {1}{2} m \omega^ {2} A ^ {2} \sin^ {2} (\omega t + \varphi) + \frac {1}{2} k A ^ {2} \cos^ {2} (\omega t + \varphi)
$$

因 $\omega^2 = k / m$ ，所以有

$$
E = \frac {1}{2} m \omega^ {2} A ^ {2} = \frac {1}{2} k A ^ {2} \tag {9-22}
$$

上式表明,弹簧振子作简谐振动的总能量与振幅及固有角频率的二次方成正比.由于在简谐振动过程中,只有系统的保守内力(如弹性力)做功,其他非保守内力和外力均不做功,所以系统作简谐振动的总能量必然守恒,即系统的动能 $E_{k}$ 与势能 $E_{p}$ 不断地相互转化,总能量却保持恒定,如图9-13所示(设 $\varphi=0$ ).

![](images/page_28_chart_13.webp)

<details>
<summary>line</summary>

| Time | Energy (Solid Line) | Energy (Dashed Line 1) | Energy (Dashed Line 2) |
| --- | --- | --- | --- |
| 0 | 0 | E = Ek + Ep = 1/2 kA^2 | E = Ek + Ep = 1/2 kA^2 cos^2ωt |
| T/4 | Peak | — | — |
| T/2 | 0 | Peak | — |
| 3T/4 | Peak | — | — |
| T | 0 | Peak | — |
</details>

图9-13 弹簧振子的能量和时间的关系曲线 $(\varphi = 0)$

在近代物理中采用弹簧振子模型研究微观粒子运动时,常采用如图9-14所示的弹簧振子的势能曲线.图中横轴表示位移,纵轴表示势能,曲线BOC是势能 $E_{p}$ 随位移x的变化关系,而对应于任意位移x,总能量与势能之差就表示动能,见例1.

![](images/page_29_image_3.webp)

<details>
<summary>text_image</summary>

E_p
C
E
E_k
B
-E
O
x
+E_p
+A
x
</details>

图9-14 简谐振动的势能曲线

例1

![](images/page_29_image_6.webp)

弹簧振子的动能  $E_{k}$  与位移 x 的关系如图 9-15 所示, 如果其最大动能为  $E_{k,\max}=32\ J$ , 弹簧振子质量为 m=1 kg, 则弹簧振子的角频率  $\omega$  是多少?

解 由图可知, 弹簧振子的振幅 A = 2 m, 而弹簧振子的最大速度为  $\omega A$ , 所以有

$$
\frac {1}{2} m (\omega A) ^ {2} = E _ {\mathrm{k,max}}
$$

则得  $\omega=\sqrt{\frac{2E_{k,\max}}{mA^{2}}}=4\ rad\cdot s^{-1}$

![](images/page_29_chart_11.webp)

<details>
<summary>contour</summary>

| x/m | Ek/J |
| --- | --- |
| -2 | 0 |
| 0 | ~35 |
| 2 | 0 |
</details>

图9-15

对一定的弹簧振子系统来说,振动的总能量与振幅的二次方成正比,这个结论不仅对弹簧振子,而且对非弹簧振子系统也是适用的.简谐振动的总能量保持恒定,体现在振动过程中就是振幅保持不变,换句话说,简谐振动是一种等幅振动.在第9-1节,我们曾讲过振幅A的值由初始条件决定,这个初始条件实际上就是起始时刻的总能量.假设起始时刻的动能 $E_{k0}=\frac{1}{2}mv_{0}^{2}$ ,势能 $E_{p0}=\frac{1}{2}kx_{0}^{2}$ ,那么总能量为

$$
E = E _ {\mathrm{k0}} + E _ {\mathrm{p0}} = \frac {1}{2} m v _ {0} ^ {2} + \frac {1}{2} k x _ {0} ^ {2} = \frac {1}{2} k A ^ {2}
$$

利用 $\omega^2 = k / m$ ，从而即得

$$
A = \sqrt {x _ {0} ^ {2} + \frac {v _ {0} ^ {2}}{\omega^ {2}}}
$$

这与式(9-13)给出的振幅相同.

我们还可以根据能量守恒来推导出简谐振动的微分方程.已知系统能量为

$$
E = \frac {1}{2} m v ^ {2} + \frac {1}{2} k x ^ {2} = \mathrm{常量}
$$

将上式对时间求导,有

$$
\frac {\mathrm{d}}{\mathrm{d} t} \bigg (\frac {1}{2} m v ^ {2} + \frac {1}{2} k x ^ {2} \bigg) = 0
$$

即 $mv\frac{\mathrm{d}v}{\mathrm{d}t} + kx\frac{\mathrm{d}x}{\mathrm{d}t} = 0$

由于 $v = \frac{\mathrm{d}x}{\mathrm{d}t},\quad \frac{\mathrm{d}v}{\mathrm{d}t} = \frac{\mathrm{d}^2x}{\mathrm{d}t^2}$

故得 $\frac{\mathrm{d}^2x}{\mathrm{d}t^2} +\frac{k}{m} x = 0$

这与式(9-4)给出的简谐振动的微分方程是一样的.这种从能量守恒导出简谐振动方程的思路,对于研究其他形式的振动十分有利,只不过那时已不采用受力分析的方法了,如第9-7节中的无阻尼电磁振荡方程.

## 例2

![](images/page_30_image_10.webp)

如图9-16所示，轻质弹簧的弹性系数为 $k$ ，一端固定在墙上，另一端连接质量为 $m^{\prime}$ 的

容器.容器可在光滑水平面上运动,当弹簧处于原长时容器位于点 O.现使容器自点 O 左端 l 处从静止开始运动,每经过点 O 一次时,从上方滴管中滴入一滴质量为 m 的油滴.当容器被滴入 n 滴油滴后,问:

![](images/page_30_image_13.webp)

<details>
<summary>text_image</summary>

k
m'
O
l
x
</details>

图9-16

(1) 容器运动到离点 O 的最远距离 A 是多少?
(2) 容器运动到被滴入  $n+1$  滴油滴的时间 t 是多少?

解（1）因容器、弹簧与油滴系统在运动方向不受外力，所以水平方向动量始终守恒，则在第 $n$ 滴油滴滴入容器后的动量一定与容器初始运动到点 $O$ 时的动量相等，有

$$
m ^ {\prime} v _ {0} = (m ^ {\prime} + n m) v _ {n}
$$

此外,容器初始运动到点 O 时的动能与容器初始势能相等,则有

$$
\frac {1}{2} m ^ {\prime} v _ {0} ^ {2} = \frac {1}{2} k l ^ {2}
$$

最后,因第 n 滴油滴滴入后,其系统的动能等于系统的最大势能,则有

$$
\frac {1}{2} k A ^ {2} = \frac {1}{2} (m ^ {\prime} + n m) v _ {n} ^ {2}
$$

由上述三式可得离点 $O$ 的最远距离 $A$ 为

$$
A = l \sqrt {\frac {m ^ {\prime}}{m ^ {\prime} + n m}}
$$

（2）从第 n 滴油滴滴入容器到第  $n+1$  滴油滴滴入容器，所经历的时间为质量为  $(m'+nm)$  的弹簧系统振动周期的 1/2，所以有

$$
t = \frac {1}{2} T = \pi \sqrt {\frac {m ^ {\prime} + n m}{k}}
$$

## 9-5 简谐振动的合成

振动的合成有实际意义.例如,轮船中悬挂的钟摆在船体破浪行驶时,摆的运动就是多种振动合成的运动.一般的振动合成是比较复杂的,下面讨论几种简单的但属基本的简谐振动的合成,往往更为复杂的振动都可看作是由若干个或无限多个简谐振动合成而得.

## 一、两个同方向同频率简谐振动的合成

若两个同方向的简谐振动的角频率都是 $\omega$ ，振幅分别为 $A_{1}$ 和 $A_{2}$ ，初相分别为 $\varphi_{1}$ 和 $\varphi_{2}$ ，则它们的振动方程分别为

$$
x _ {1} = A _ {1} \cos (\omega t + \varphi_ {1})
$$

$$
x _ {2} = A _ {2} \cos (\omega t + \varphi_ {2})
$$

因振动是同方向的,所以这两个简谐振动在任一时刻的合位移 x 仍应在同一直线上,而且等于这两个分振动位移的代数和,即

$$
x = x _ {1} + x _ {2}
$$

合位移 $x$ 也可以用旋转矢量法求出.如图9-17所示,两分振动的旋转矢量分别为 $\mathbf{A}_1$ 和 $\mathbf{A}_2$, 开始时 $(t = 0)$, 它们与 $Ox$ 轴的夹角分别为 $\varphi_1$ 和 $\varphi_2$, 在 $Ox$ 轴上的投影分别为 $x_1$ 及 $x_2$. 由平行四边形法则, 可得合矢量 $A = A_1 + A_2$. 由于 $A_1, A_2$ 以相同的 $\omega$ 绕点 $O$ 作逆时针旋转, 它们的夹角 $(\varphi_2 - \varphi_1)$ 在旋转过程中保持不变, 所以矢量 $A$ 的大小也保持不变, 并以相同的角速度 $\omega$ 绕点 $O$ 作逆时针旋转. 从

图 9-17 中可以看出,任一时刻合矢量 A 在 Ox 轴上的投影  $x = x_{1} + x_{2}$ , 因此合矢量 A 即为合振动所对应的旋转矢量, 而开始时矢量 A 与 Ox 轴的夹角即为合振动的初相  $\varphi$ . 由图可得合位移为

$$
x = A \cos (\omega t + \varphi)
$$

这就表明合振动仍是简谐振动,它的角频

![](images/page_31_image_16.webp)

<details>
<summary>text_image</summary>

A₂
φ₂
φ
φ₁
O
x₂
x₁
A₁
x
x
</details>

图9-17 用旋转矢量法求振动的合成

率与分振动的角频率相同,而其合振幅由平行四边形对角线求得:

$$
A = \sqrt {A _ {1} ^ {2} + A _ {2} ^ {2} + 2 A _ {1} A _ {2} \cos (\varphi_ {2} - \varphi_ {1})} \tag {9-23}
$$

合振动的初相为

$$
\tan \varphi = \frac {A _ {1} \sin \varphi_ {1} + A _ {2} \sin \varphi_ {2}}{A _ {1} \cos \varphi_ {1} + A _ {2} \cos \varphi_ {2}} \tag {9-24}
$$

从式(9-23)可以看出,合振幅与两分振动的振幅以及它们的相位差 $(\varphi_{2}-\varphi_{1})$ 有关.下面我们讨论两个特例:

(1) 若相位差 $(\varphi_{2}-\varphi_{1})=2k\pi(k=0,\pm1,\pm2,\cdots)$ ，则

$$
A = \sqrt {A _ {1} ^ {2} + A _ {2} ^ {2} + 2 A _ {1} A _ {2}} = A _ {1} + A _ {2} \tag {9-25}
$$

即当两分振动的相位相同或相位差为  $2\pi$  的整数倍时, 合振幅等于两分振动的振幅之和, 合成结果为相互加强.

(2) 若相位差  $(\varphi_{2}-\varphi_{1})=(2k+1)\pi(k=0,\pm1,\pm2,\cdots)$ ，则

$$
A = \sqrt {A _ {1} ^ {2} + A _ {2} ^ {2} - 2 A _ {1} A _ {2}} = \left| A _ {1} - A _ {2} \right| \tag {9-26}
$$

即当两分振动的相位相反或相位差为  $\pi$  的奇数倍时, 合振幅等于两分振动振幅之差的绝对值, 合成结果为相互减弱.

在一般情形下，相位差 $(\varphi_{2}-\varphi_{1})$ 可取任意值，而合振幅值则在 $A_{1}+A_{2}$ 和 $|A_{1}-A_{2}|$ 之间.

## 二、两个相互垂直同频率简谐振动的合成

设有两个相互垂直的同频率的简谐振动,它们分别在 x、y 轴上运动,其简谐振动方程为

$$
x = A _ {1} \cos (\omega t + \varphi_ {1})
$$

$$
y = A _ {2} \cos (\omega t + \varphi_ {2})
$$

将上两式中的 t 消去, 可得到合振动的轨迹方程:

$$
\frac {x ^ {2}}{A _ {1} ^ {2}} + \frac {y ^ {2}}{A _ {2} ^ {2}} - \frac {2 x y}{A _ {1} A _ {2}} \cos (\varphi_ {2} - \varphi_ {1}) = \sin^ {2} (\varphi_ {2} - \varphi_ {1}) \tag {9-27}
$$

这是一个椭圆方程,它的形状由两分振动的振幅及相位差  $\varphi_{2}-\varphi_{1}$  的值决定.下面讨论几种特殊情况.

若相位差  $\Delta\varphi=\varphi_{2}-\varphi_{1}=0$ ，则式(9-27)写为

$$
y = \frac {A _ {2}}{A _ {1}} x
$$

此时合振动的轨迹是一条通过坐标原点的直线,其斜率等于两个分振动振幅之比[图9-18(a)、(b)].

![](images/page_33_image_3.webp)

图9-18 两个相互垂直的同频率的简谐振动的合成

若 $\Delta \varphi = \varphi_{2} - \varphi_{1} = \pi /2$ ，则式(9-27)写为

$$
\frac {x ^ {2}}{A _ {1} ^ {2}} + \frac {y ^ {2}}{A _ {2} ^ {2}} = 1
$$

合振动的轨迹为一正椭圆[图9-18(d)]. 当 $A_{1} = A_{2}$ 时, 上式变为圆方程, 合振动的轨迹为一圆[图9-18(c)].

两个分振动的相位差为  $\pi/4$  时, 合振动的轨迹为斜椭圆 [图 9-18(e)、(f)].

现在我们借助旋转矢量,用作图法来描绘  $\Delta\varphi=\pi/4(\varphi_{1}=\pi/4,\varphi_{2}=\pi/2)$ , $A_{2}/A_{1}=2$ 时合振动的轨迹.如图9-19所示,取原点为O,画出Ox、Oy坐标轴,在Oy轴的延长线上取一点 $O_{1}$ ,以 $O_{1}$ 为圆心、 $A_{1}$ 为半径画一圆.作起始时刻振幅矢量 $\overrightarrow{O_{1}a}$ ,使它与Ox轴正向成 $\varphi_{1}=\pi/4$ 角.从a开始将圆周分成若干等份(图中分成8等份),各分点沿逆时针方向依次标以a,b,c, $\cdots$ ,h,而后过各分点画一组平行于Oy轴的直线,这组平行直线与Ox轴的交点,表示矢量 $A_{1}$ 的端点每隔T/8(T为周期)在Ox轴上的投影,即各时刻x方向分振动的坐标.再在Ox轴的延长线上取一点 $O_{2}$ ,以 $O_{2}$ 为圆心、 $A_{2}(=2A_{1})$ 为半径画一圆.作起始时刻振幅矢量 $\overrightarrow{O_{2}a'}$ ,使它与Oy轴正向成 $\varphi_{2}=\pi/2$ 角.从 $a'$ 开始沿逆时针方向也将圆周分成8等份,并将各分点依次标以 $a',b',c',\cdots,h'$ .而后过各分点画一组平行于Ox轴的直线,这些直线与Oy轴的交点,即为每隔T/8矢量 $A_{2}$ 的端点在Oy轴上的投影,亦即各时刻y方向分振动的坐标.上述两组互相垂直的直线的交点 $aa',bb',cc',\cdots,hh'$ ,即为 $t=0,T/8,2T/8,\cdots,7T/8$ 等时刻合振动的位置,把它们用曲线连起来,就得到合振动的轨迹,这就是图9-18(f)所给出的斜椭圆.从图上还可以看出该椭圆是按顺时针方向旋转的,称为右旋椭圆运动.

![](images/page_34_image_3.webp)

<details>
<summary>text_image</summary>

g'
h'
f'
ff'
gh'
a'
O₂
e'
ee'
O
aa'
x
b'
d'
c'
cc'
bb'
φ₂
φ₁
d
b
a
φ₁
O₁
h
e
f
g
</details>

图 9-19 借助旋转矢量描绘两个相互垂直的同频率的简谐振动合成的轨迹

图 9-20 为两个相互垂直的同频率的简谐振动在不同相位差下的合成轨迹. 在  $\pi < \Delta\varphi < 2\pi$  的情形下, 椭圆作逆时针方向旋转, 称为左旋椭圆运动.

![](images/page_35_image_2.webp)

<details>
<summary>text_image</summary>

Δφ=φ₂-φ₁ 0 π/4 π/2 3π/4 π 5π/4 3π/2 7π/4 2π
(a)
A₁=A₂ 2A₂
(b)
A₁≠A₂ 2A₂
2A₁
</details>

图9-20 两个相互垂直的同频率而不同相位差的简谐振动的合成

## \* 三、多个同方向同频率简谐振动的合成

上面所讲的用旋转矢量求简谐振动合成的方法,可以推广到 N 个简谐振动的合成.这里我们只讨论一种有用的特殊情况(在第十一章讨论光的衍射时将用到),即这 N 个简谐振动不仅振动方向相同、频率相同、振幅相同,而且依次间的相位差恒为  $\Delta\varphi$ .如果适当选择计时起点,使某个简谐振动的初相为零,则可写出这 N 个简谐振动分别为

$$
\begin{array}{l} x _ {1} = A _ {1} \cos \omega t \\ x _ {2} = A _ {2} \cos (\omega t + \Delta \varphi) \\ x _ {3} = A _ {3} \cos (\omega t + 2 \Delta \varphi) \\ \dots \\ x _ {N} = A _ {N} \cos [ \omega t + (N - 1) \Delta \varphi ] \\ \end{array}
$$

式中  $A_{1}=A_{2}=\cdots=A_{N}=A_{0}$ . 由前面的讨论可以推知, 这 N 个简谐振动的合振动仍为简谐振动, 设其表达式为

$$
x = A \cos (\omega t + \varphi)
$$

现在的任务是求出合振动的振幅 A 和初相  $\varphi$ .

如图9-21所示，N个旋转矢量 $A_{1},A_{2},\cdots,A_{N}$ 依次相接， $\angle OPB=\Delta\varphi,PO=PB=\cdots=PQ=R$ 。现在过点P作 $A_{1}$ 和 $A_{2}$ 的垂线，则两条垂线对P所张的角就等于 $\Delta\varphi$ 。根据多个矢量合成的法则，由点O指向点Q的矢量A就是合矢量。显然，合矢量A对P所张的角 $\angle OPQ=N\Delta\varphi$ 。于是由几何关系，有

$$
A = 2 R \sin \left(\frac {N \Delta \varphi}{2}\right)
$$

$$
A _ {0} = 2 R \sin \left(\frac {\Delta \varphi}{2}\right)
$$

两式相比,得合振动的振幅

![](images/page_35_image_14.webp)

<details>
<summary>text_image</summary>

Q
R
P
A
Δφ
O
A₁
B
x
A₂
A₃
Δφ
Δφ
</details>

图 9-21 用矢量法求 N 个同方向同频率且依次间相位差为  $\Delta\varphi$  的等幅简谐振动之合振动的 A 和  $\varphi$

$$
A = A _ {0} \frac {\sin \left(\frac {N \Delta \varphi}{2}\right)}{\sin \left(\frac {\Delta \varphi}{2}\right)} \tag {9-28}
$$

又从等腰三角形 POQ 及 POB 可得

$$
2 \angle P O Q = \pi - N \Delta \varphi
$$

$$
2 \angle P O B = \pi - \Delta \varphi
$$

从而得合振动的初相

$$
\varphi = \angle P O B - \angle P O Q = \frac {N - 1}{2} \Delta \varphi
$$

下面讨论两种特殊情况:

(1) 若  $\Delta\varphi=2k\pi(k=0,\pm1,\pm2,\cdots)$ ，即 N 个同相位简谐振动的合成，由式(9-28)给出

$$
A = \lim _ {\Delta \varphi \to 0} A _ {0} \frac {\sin \left(\frac {N \Delta \varphi}{2}\right)}{\sin \left(\frac {\Delta \varphi}{2}\right)} = N A _ {0}
$$

这种情况在矢量图中就是 N 个矢量  $A_{1}, A_{2}, \cdots, A_{N}$  的方向都相同 [图 9-22(a)]，因而合振动的振幅最大， $A = NA_{0}$ .

（2）若  $N\Delta\varphi=2k'\pi(k'=\pm1,\pm2,\cdots,$  但不含 N 的整数倍），这时，在矢量图中 N 个矢量依次相接而构成了一个闭合的图形 [图 9-22(b)]，显然合振幅应为零.

![](images/page_36_image_13.webp)

<details>
<summary>text_image</summary>

A₁ A₂ Aₙ
A
</details>

(a)

![](images/page_36_image_15.webp)

<details>
<summary>flowchart</summary>

```mermaid
graph LR
  A1["A1"] --> B["B"]
  A1 --> C["C"]
  B --> D["D"]
  C --> E["E"]
  D --> F["F"]
  E --> G["G"]
  F --> H["H"]
  G --> I["I"]
  H --> J["J"]
  I --> K["K"]
  J --> L["L"]
  K --> M["M"]
  L --> N["N"]
  M --> O["O"]
```
</details>

(b)

图9-22

## 四、两个同方向不同频率简谐振动的合成 拍

当两个同方向、不同频率的简谐振动合成时，由于这两个分振动的频率不同，因此它们的相位差随时间改变，合振动一般不再是简谐振动，情况比较复杂。

这里只讨论两个简谐振动的频率  $\nu_{1}, \nu_{2}$  都比较大，而两频率之差却很小，即  $\left|\nu_{2}-\nu_{1}\right| \ll (\nu_{2}+\nu_{1})$  的情况.

如果两个频率相差很小的音叉同时振动,就会听到时而加强和时而减弱的声音,这叫做“拍音”.在吹奏双簧管时,簧管两个簧片的频率略有差别,因此人们就能听到时强时弱的悦耳的拍音.

上述现象可用位移-时间曲线来说明.为简明计,设两简谐振动的振幅分别为 $A_{1}$ 和 $A_{2}(= A_{1})$ ，初相分别为 $\varphi_{1}$ 和 $\varphi_{2}$ ，角频率分别为 $\omega_{1}$ 和 $\omega_{2}$ ，并设 $\omega_{2} > \omega_{1}$ ，且呈简单的两整数比（图9-23).图(a)和图(b)分别表示两个分振动的位移-时间曲线，图(c)表示合振动的位移-时间曲线.由图可知，在 $t_1$ 时刻，两分振动的相位相同，合振幅最大；在 $t_2$ 时刻，两分振动的相位相反，合振幅最小；在 $t_3$ 时刻，两分振动的相位相同，合振幅又最大.图(c)中的虚线表示合振动的振幅随时间作周期性缓慢变化.这种频率较大而频率之差很小的两个同方向简谐振动合成时，其合振动的振幅时而加强时而减弱的现象叫做拍.下面从合振动方程出发对拍现象作定量讨论.

![](images/page_36_image_23.webp)

视频:从双

簧管的吹奏

看拍现象

![](images/page_37_image_3.webp)

<details>
<summary>text_image</summary>

(a)
x₁
O
t
(b)
x₂
O
t
(c)
x=x₁+x₂
T
O
t
</details>

图9-23 拍

设两简谐振动不仅振幅相同 $(A_{1}=A_{2})$ ，而且初相都为零，它们的振动方程分别为

$$
x _ {1} = A _ {1} \cos \omega_ {1} t = A _ {1} \cos 2 \pi \nu_ {1} t
$$

$$
x _ {2} = A _ {2} \cos \omega_ {2} t = A _ {2} \cos 2 \pi \nu_ {2} t
$$

合振动的位移为

$$
x = x _ {1} + x _ {2} = A _ {1} \cos 2 \pi \nu_ {1} t + A _ {2} \cos 2 \pi \nu_ {2} t
$$

已知 $A_{1} = A_{2}$ ，故合振动的振动方程为

$$
x = \left(2 A _ {1} \cos 2 \pi \frac {\nu_ {2} - \nu_ {1}}{2} t\right) \cos 2 \pi \frac {\nu_ {2} + \nu_ {1}}{2} t \tag {9-29}
$$

由于 $|\nu_{2} - \nu_{1}| < (\nu_{2} + \nu_{1})$ ，因此可将式中 $\frac{\nu_2 + \nu_1}{2}$ 看成是合振动的频率，$\left|2A_{1}\cos 2\pi \frac{\nu_{2} - \nu_{1}}{2} t\right|$ 看成是合振动的振幅.这样，合振动的振幅随时间作缓慢的周期性变化,从而出现振幅时大时小的现象,合振幅在  $0 \sim 2A_{1}$  范围内.因为余弦函数的绝对值以  $\pi$  为周期,所以有

$$
\begin{array}{l} \left| 2 A _ {1} \cos 2 \pi \frac {\nu_ {2} - \nu_ {1}}{2} t \right| = \left| 2 A _ {1} \cos \left(2 \pi \frac {\nu_ {2} - \nu_ {1}}{2} t + \pi\right) \right| \\ = \left| 2 A _ {1} \cos 2 \pi \frac {\nu_ {2} - \nu_ {1}}{2} \left(t + \frac {1}{\nu_ {2} - \nu_ {1}}\right) \right| \\ \end{array}
$$

可见，合振幅变化的周期 $T = 1 / (\nu_{2} - \nu_{1})$ .因此合振幅变化的频率，即拍频为

$$
\nu = \nu_ {2} - \nu_ {1} \tag {9-30}
$$

拍频为两个分振动的频率之差.

上述结果也可用旋转矢量合成法求得.在图9-24中,因为 $A_{1}$ 和 $A_{2}$ 的角速度不同,所以在旋转过程中, $A_{1}$ 和 $A_{2}$ 的方向有时一致,合振幅最大;有时相反,合振幅最小.设 $\omega_{2}>\omega_{1}$ ,则 $A_{2}$ 相对于 $A_{1}$ 的旋转角速度为 $\omega_{2}-\omega_{1}$ ,那么, $A_{2}$ 前后相邻两次与 $A_{1}$ 方向一致时所需的时间 $T=\frac{2\pi}{\omega_{2}-\omega_{1}}=$

![](images/page_38_image_8.webp)

<details>
<summary>text_image</summary>

ω₂
A₂
(ω₂−ω₁)t
O
x
ω₁
A₁
</details>

图9-24 两个同方向不同频率简谐振动的合成

$\frac{1}{\nu_2 - \nu_1}, T$ 为相邻两次振动最强之间的时间（图9-23），亦即拍的周期.因此，拍频 $\nu = \frac{1}{T} = \nu_2 - \nu_1.$

对于两个频率相近的振动,若其中一个振动频率已知,那么通过拍频的测量就可以知道另一个待测振动的频率.例如,乐队里的“定音”就是根据此法.此法在声学、速度测量、无线电技术和卫星跟踪等领域也得到了应用.

## \* 9-6 阻尼振动 受迫振动 共振

## 一、阻尼振动

前面所讨论的简谐振动,在振动过程中系统的机械能是守恒的,是一种无阻尼的自由振动.然而实际的振动总要受到阻力的影响,由于克服阻力做功,振动系统的能量不断地减少.同时,由于振动系统与其周围弹性介质的相互作用向外传播形成波(参阅第十章),随着波的传播,振动系统的能量也不断地减少.由于能量与振幅的二次方成正比,因此振幅将逐渐地减小.这种振幅随时间而减小的振动叫做阻尼振动.

实验指出,当物体以不太大的速率在黏性介质中运动时,物体受到的阻力与其运动的速率成正比,即

$$
F _ {\mathrm{r}} = - C v
$$

式中比例系数 C 叫做阻力系数, 它与物体的形状、大小及介质的性质有关, 负号表示阻力与速度方向相反. 对弹簧振子, 在弹性力 F = -kx 及阻力  $F_{r} = -Cv$  的作用下, 根据牛顿第二定律有

$$
- k x - C v = m a
$$

或  $m\frac{d^{2}x}{dt^{2}}+C\frac{dx}{dt}+kx=0$

对一给定的振动系统， $m, k, C$ 均为常量. 若令 $k / m = \omega_0^2, C / m = 2\delta$ ，则上式可写成

$$
\frac {\mathrm{d} ^ {2} x}{\mathrm{d} t ^ {2}} + 2 \delta \frac {\mathrm{d} x}{\mathrm{d} t} + \omega_ {0} ^ {2} x = 0 \tag {9-31}
$$

式中  $\omega_{0}=\sqrt{k/m}$  是振动系统的固有角频率, 它由系统本身的性质决定;  $\delta=C/2m$  叫做阻尼系数, 对一给定的振动系统, 它由阻力系数决定. 显然,  $\delta$  值越大, 阻力影响就越大. 理论与实验研究都表明, 当阻尼系数较小即  $\delta^{2}<\omega_{0}^{2}$  时, 系统的振幅是逐渐减小的, 因而方程(9-31) 的解可写为

$$
x = A \mathrm{e} ^ {- \delta t} \cos (\omega t + \varphi) \tag {9-32}
$$

将式(9-32)代入式(9-31)即可确定出式中  $\omega=\sqrt{\omega_{0}^{2}-\delta^{2}}$  $^{①}$ ，而 A、 $\varphi$  是积分常量，由初始条件决定。以 x 为纵坐标、t 为横坐标作阻尼振动的位移-时间曲线，如图 9-25 和图 9-26 曲线 a 所示。它可以看成是振幅为  $Ae^{-\delta t}$ 、角频率为  $\omega$  的振动。

![](images/page_39_chart_13.webp)

<details>
<summary>line</summary>

| Variable | Description |
| --- | --- |
| x-axis | Time (t) |
| y-axis | Signal (x) |
| Curve 1 | \(Ae^{-\delta t}cos \omega t\) |
| Curve 2 | \(Ae^{-\delta t}\) |
| Oscillation | Decaying oscillation with period T |
</details>

图 9-25 阻尼振动的位移-时间曲线 ( $\varphi=0$ )

![](images/page_39_chart_15.webp)

<details>
<summary>line</summary>

| t | Curve a | Curve b | Curve c |
| --- | --- | --- | --- |
| 0 | Max | Max | Max |
| ~0.25 | Min | — | — |
| ~0.5 | — | Max | — |
| ~0.75 | — | — | Max |
| ~1.0 | — | — | — |
</details>

图 9-26 三种阻尼的比较
a—欠阻尼；b—过阻尼；c—临界阻尼

可以看出，阻尼振动的振幅 $A\mathrm{e}^{-\delta t}$ 是随时间 $t$ 作指数衰减的，阻尼越大，振幅衰减得越快。因此，阻尼振动不是简谐振动，但在阻尼不大时，可近似地看作一种振幅逐渐减小的简谐振动，它的周期 $T = 2\pi /\omega = 2\pi /\sqrt{\omega_0^2 - \delta^2}$ ，即有阻尼时的振动周期 $T$ 大于无阻尼时的自由振动周期 $T_{0}(= 2\pi /\omega_{0})$

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 在式(9-2)中固有角频率曾用  $\omega=(k/m)^{1/2}$  表示. 在这里, 固有角频率用  $\omega_{0}$  表示, 而  $\omega$  则为有阻尼时振动系统的角频率.</span></small>

若阻尼很大, 当  $\delta^{2} \geqslant \omega_{0}^{2}$  时, 则式(9-32)就不再是式(9-31)的解了. 若  $\delta^{2} > \omega_{0}^{2}$ , 物体从开始的最大位移处缓慢地逼近平衡位置, 完全不可能再作往复运动了. 这种情况称为过阻尼, 见图9-26中曲线 b.

若  $\delta^{2}=\omega_{0}^{2}$ ，则  $\omega=0$ ，这是物体不能作往复运动的临界情况，这时物体将从最大位移处逐渐回到平衡位置并静止下来。这种情况称为临界阻尼，见图9-26中曲线c.

在生产和技术上,人们可以根据实际需要用不同的办法改变阻尼的大小,以控制系统的振动情况.如在灵敏电流计内,表头中的指针是和通电线圈相连的,当它在磁场中运动时,会受到电磁阻尼的作用;若电磁阻尼过小或过大,会使指针摆动不停或到达平衡点的时间过长,而不便于测量读数,因此必须调整电路电阻,使电表在  $\delta^{2}=\omega_{0}^{2}$  的临界阻尼状态下工作.类似的情况在使用精密天平时也会遇到,故在精密天平中一般都加有阻尼气垫,以防止其长时间摆动,因而可节约时间,便于测量.再如各类机器的避震器 $^{①}$ ,大都采用一系列的阻尼装置,目的是使频繁的撞击变为缓慢的振动,并迅速衰减,从而达到保护机器的目的.

## 例

![](images/page_40_image_7.webp)

一单摆在空气(室温为  $20^{\circ}C$ ) 中来回摆动, 其摆线长 l = 1.0 m, 摆锤是一个半径  $r = 5.0 \times 10^{-3}$  m 的铅球. 求:

(1) 摆动周期；
(2) 振幅减小 10% 所需的时间；
(3) 能量减小 10% 所需的时间；
(4) 从以上所得结果说明空气的黏性对单摆周期、振幅和能量的影响.

(已知铅球密度为  $\rho=2.65\times10^{3}\ kg\cdot m^{-3}$ ,  $20^{\circ}C$  时空气黏度为  $\eta=1.78\times10^{-5}\ Pa\cdot s.$ )

解（1）单摆的固有角频率为

$$
\omega_ {0} = \sqrt {\frac {g}{l}} = \sqrt {\frac {9 . 8 \mathrm{m} \cdot \mathrm{s} ^ {- 2}}{1 . 0 \mathrm{m}}} = 3. 1 3 \mathrm{s} ^ {- 1}
$$

空气作用在铅球上的黏性阻力为

$$
F _ {\mathrm{r}} = - C v
$$

此处

$$
C = 6 \pi r \eta
$$

阻尼系数为

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 参阅马文蔚等主编《物理学原理在工程技术中的应用》(第四版)之“弹簧减振”(高等教育出版社,2015年).</span></small>

$$
\begin{array}{l} \delta = \frac {C}{2 m} = \frac {6 \pi r \eta}{2 \left(\frac {4}{3} \pi r ^ {3}\right) \rho} = \frac {9 \eta}{4 r ^ {2} \rho} \\ = \frac {9 \times 1 . 7 8 \times 1 0 ^ {- 5} \mathrm{Pa} \cdot \mathrm{s}}{4 \times (5 \times 1 0 ^ {- 3} \mathrm{m}) ^ {2} (2 . 6 5 \times 1 0 ^ {3} \mathrm{kg} \cdot \mathrm{m} ^ {- 3})} = 6. 0 4 \times 1 0 ^ {- 4} \mathrm{s} ^ {- 1} \\ \end{array}
$$

可见 $\delta \ll \omega_0$ ，于是 $\omega = \sqrt{\omega_0^2 - \delta^2} \approx \omega_0$ ，因而有阻尼时摆的周期为

$$
T = \frac {2 \pi}{\omega} \approx \frac {2 \pi}{\omega_ {0}} = \frac {2 \pi}{3 . 1 3 \mathrm{s} ^ {- 1}} \approx 2 \mathrm{s}
$$

(2) 在有阻尼的情况下, 单摆的振幅为

$$
A ^ {\prime} = A \mathrm{e} ^ {- \delta t}
$$

设振幅减小 10% 所需的时间为  $t_{1}$ ，则有

$$
0. 9 A = A \mathrm{e} ^ {- \delta t _ {1}}
$$

$$
t _ {1} = \frac {\ln \frac {1}{0 . 9}}{\delta} = \frac {\ln \frac {1}{0 . 9}}{6 . 0 4 \times 1 0 ^ {- 4} \mathrm{s} ^ {- 1}} = 1 7 4 \mathrm{s} \approx 3 \mathrm{min}
$$

(3) 因为能量与振幅的二次方成正比 $^{①}$ ，所以有

$$
\frac {E ^ {\prime}}{E} = \left(\frac {A ^ {\prime}}{A}\right) ^ {2} = \mathrm{e} ^ {- 2 \delta t}
$$

设能量减小 10% 所需的时间为  $t_{2}$ ，则有

$$
0. 9 = \mathrm{e} ^ {- 2 \delta t _ {2}}
$$

$$
t _ {2} = \frac {\ln \frac {1}{0 . 9}}{2 \delta} = 8 7 \mathrm{s} \approx 1. 5 \mathrm{min}
$$

（4）从以上所求结果可见，空气的黏性对单摆的周期几乎没有影响，而对振幅和能量有显著的影响， $t_{2}<t_{1}$  表明能量比振幅减小得快。 $t_{2}\approx44T$ ，即单摆振动大约44次，其能量就减小了10%，因此要维持等幅振动，就需要设法补充能量。下面将介绍的受迫振动就是在有阻尼的情况下，靠外界补充能量以维持等幅振动。

## 二、受迫振动

在实际的振动系统中,阻尼总是客观存在的.要使振动持续不断地进行,须对系统施加一周期性的外力.系统在周期性外力作用下所进行的振动,叫做受迫振动.如停泊在水面上的渔船被水浪反复冲撞而引起的左右摆动、机器运转时引起的基座的振动,都是受迫振动.

设一系统在弹性力-kx，阻力-Cv和周期性外力 $F\cos\omega_{p}t$ 的作用下作受迫振动。周期性外力也叫驱动力，F是驱动力的最大值，叫做力幅， $\omega_{p}$ 是驱动力的角频率。根据牛顿第二定律，有

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 注意,能量计算时通常取时间平均值,且角频率(近似)相等,因此只考虑振幅对能量的影响.</span></small>

$$
- k x - C v + F \cos \omega_ {\mathrm{p}} t = m a
$$

或 $m\frac{\mathrm{d}^2x}{\mathrm{d}t^2} +C\frac{\mathrm{d}x}{\mathrm{d}t} +kx = F\cos \omega_{\mathrm{p}}t$

对一定的振动系统、一定的环境介质、一定的驱动力，$m, k, C, F, \omega_{\mathrm{p}}$ 分别为常量. 令 $k / m = \omega_0^2$，$C / m = 2\delta$ 和 $F / m = f$，则上式可写成

$$
\frac {\mathrm{d} ^ {2} x}{\mathrm{d} t ^ {2}} + 2 \delta \frac {\mathrm{d} x}{\mathrm{d} t} + \omega_ {0} ^ {2} x = f \cos \omega_ {\mathrm{p}} t \tag {9-33}
$$

上述微分方程的解为

$$
x = A _ {0} \mathrm{e} ^ {- \delta t} \cos (\omega t + \varphi) + A \cos (\omega_ {\mathrm{p}} t + \psi) \tag {9-34}
$$

即受迫振动是由阻尼振动 $A_0\mathrm{e}^{-\delta t}\cos (\omega t + \varphi)$ 和简谐振动 $A\cos (\omega_{\mathrm{p}}t + \psi)$ 合成的.

实际上,在驱动力刚开始作用时,受迫振动的情况是相当复杂的,经过不太长的时间,阻尼振动就衰减到可以忽略不计,即式(9-34)右方第一项趋于零,受迫振动达到稳定状态.这时,振动的周期即是驱动力的周期,振动的振幅保持稳定不变.于是受迫振动变为简谐振动,有

$$
x = A \cos (\omega_ {\mathrm{p}} t + \psi) \tag {9-35}
$$

式中振动的角频率就是驱动力的角频率  $\omega_{p}$ ，而振幅 A、初相  $\psi$  既和振动系统的性质及阻尼情况有关，也和驱动力的频率及力幅有关。把式(9-35)代入式(9-33)中可定出 A 和  $\psi$ :

$$
A = \frac {f}{\sqrt {\left(\omega_ {0} ^ {2} - \omega_ {\mathrm{p}} ^ {2}\right) ^ {2} + 4 \delta^ {2} \omega_ {\mathrm{p}} ^ {2}}} \tag {9-36}
$$

$$
\tan \psi = \frac {- 2 \delta \omega_ {\mathrm{p}}}{\omega_ {0} ^ {2} - \omega_ {\mathrm{p}} ^ {2}} \tag {9-37}
$$

从能量的角度看,当受迫振动达到稳定后,周期性外力在一个周期内对振动系统做功而提供的能量,恰好用来补偿系统在一个周期内克服阻力做功所消耗的能量,因而受迫振动的振幅保持稳定不变.

## 三、共振

由式(9-36)可知,稳定状态下受迫振动的一个重要特点是:振幅A的大小与驱动力的角频率 $\omega_{p}$ 有很大的关系.图9-27是对应于不同 $\delta$ 值的 $A-\omega_{p}$ 曲线,即在不同阻尼时,振幅A随外力的角频率 $\omega_{p}$ 变化的关系曲线,图中 $\omega_{0}$ 是振动系统的固有角频率.当驱动力的角频率 $\omega_{p}$ 与固有角频率 $\omega_{0}$ 相差较大时,受迫振动的振幅A比较小;而当 $\omega_{p}$ 接近 $\omega_{0}$ 时,振幅A将随之增大;在 $\omega_{p}$ 为某一定值时,振幅A达到最大值.我们把驱动力的角频率为某一定值时,受迫振动的振幅达到极大的现象叫做共振.共振时的角频率叫做共振角频率,以 $\omega_{r}$ 表示.将式(9-36)对 $\omega_{p}$ 求导数,并令其为零,即

![](images/page_42_chart_17.webp)

<details>
<summary>line</summary>

| Category | Peak Amplitude |
| --- | --- |
| 大阻尼 | ~Medium |
| 小阻尼 | ~High |
| 阻尼 \(\to\) 0 | ~Low |
</details>

图 9-27 共振频率

$$
\begin{array}{l} \frac {\mathrm{d} A}{\mathrm{d} \omega_ {\mathrm{p}}} = \frac {\mathrm{d}}{\mathrm{d} \omega_ {\mathrm{p}}} \left[ \frac {f}{\sqrt {\left(\omega_ {0} ^ {2} - \omega_ {\mathrm{p}} ^ {2}\right) ^ {2} + 4 \delta^ {2} \omega_ {\mathrm{p}} ^ {2}}} \right] \\ = \frac {2 \omega_ {\mathrm{p}} f}{\left[ \left(\omega_ {0} ^ {2} - \omega_ {\mathrm{p}} ^ {2}\right) ^ {2} + 4 \delta^ {2} \omega_ {\mathrm{p}} ^ {2} \right] ^ {3 / 2}} (\omega_ {0} ^ {2} - 2 \delta^ {2} - \omega_ {\mathrm{p}} ^ {2}) = 0 \\ \end{array}
$$

可见当 $(\omega_{0}^{2}-2\delta^{2}-\omega_{p}^{2})=0$ 时，振幅A有最大值。这时驱动力的角频率 $\omega_{p}$ 等于共振角频率 $\omega_{r}$ ，即

$$
\omega_ {\tau} = \sqrt {\omega_ {0} ^ {2} - 2 \delta^ {2}} \tag {9-38}
$$

因此,系统的共振频率是由固有角频率  $\omega_{0}$  和阻尼系数  $\delta$  决定的,将式(9-38)代入式(9-36)可得共振时的振幅

$$
A _ {\mathrm{r}} = \frac {f}{2 \delta \sqrt {\omega_ {0} ^ {2} - \delta^ {2}}} \tag {9-39}
$$

由上两式可知，阻尼系数越小，共振角频率  $\omega_{r}$  越接近于系统的固有角频率  $\omega_{0}$ ，同时共振的振幅  $A_{r}$  也越大；若阻尼系数趋近于零，则  $\omega_{r}$  趋近于  $\omega_{0}, A_{r}$  将趋于无限大（图 9-27）.

共振现象在实际中有着广泛的应用，例如钢琴、小提琴等乐器的木质琴身，就是利用了共振现象使其成为一共鸣盒，将优美悦耳的音乐发送出去，以提高音响效果。收音机的调谐装置也是利用了共振现象，以接收某一频率的电台广播。再如用超声波发生器测量金属的厚度，则是利用超声波发生器的频率可均匀地改变，当该发生器与金属壁接触时，若发生器的振荡频率正好等于金属壁的固有频率，金属壁所产生的振动就特别强烈，根据金属壁的振动强度可测出其厚度。但是共振现象也有其危害性，例如共振时振动系统的振幅过大，建筑物、机器设备等就会受到严重的破坏；又如汽车行驶时，若发动机运转的频率接近车身的固有频率，车身也会产生强烈的共振而受到损坏。因此，为了不产生共振现象或减小共振的影响，可采取一些办法，如破坏外力的周期性，改变物体的固有频率，改变外力的频率，增大系统的阻尼等来达到目的①。

![](images/page_43_image_9.webp)

1940年11月7日美国Tacoma海峡大桥因共振而坍塌

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 有关许多具体的减振方法如“穿孔板共振消声”等,可参阅马文蔚等主编《物理学原理在工程技术中的应用》(第四版).</span></small>

## 9-7 电磁振荡

电磁振荡的物理原理是谐振器、电磁波以及许多电子技术的基础,对今后学习相关课程会有帮助.同时,它也是理解物理学中振荡偶极子这一理想模型的基础.

## 一、振荡电路 无阻尼自由电磁振荡

在电路中,电流和电荷以及与之相伴随的电场和磁场的振动,就是电磁振荡.本节介绍最简单最基本的无阻尼自由电磁振荡,它由LC电路(即电容C和自感L组成的电路)产生.如图9-28所示,先由电源对电容器充电,使两极板间

的电势差 $U_{0}$ 等于电源的电动势 $\mathcal{E}$, 这时电容器两极板A、B上分别带有等量异号的电荷 $+Q_{0}$ 和 $-Q_{0}$, 然后用转换开关S使电容器和自感线圈相连接. 在电容器放电之前瞬间, 电路中没有电流, 电场的能量全部集中在电容器的两极板间[图9-29(a)].

![](images/page_44_image_7.webp)

<details>
<summary>text_image</summary>

L
C
A
B
S
E
</details>

图9-28 LC电磁振荡电路

当电容器放电时,电流就在自感线圈中激起磁场,由电磁感应定律可知,在自感线圈中将激起感应电动势,以反抗电流的增大.因此在放电过程中,电路中

的电流将逐渐增大到最大值,两极板上的电荷也相应地逐渐减少到零.在放电终了时,电容器两极板间的电场能量全部转化成了线圈中的磁场能量[图9-29(b)].

在电容器放电完毕时,电路中的电流达到最大值.这时,由于线圈的自感作用,就要对电容器作反方向的充电.结果,使B板带正电,A板带负电.随着电流的逐渐减弱到零,电容器两极板上的电荷也相应地逐渐增加到最大值.这时,磁场能量又全部转化成电场能量[图9-29(c)].

然后,电容器又通过线圈放电,电路中的电流逐渐增大,不过这时电流的方向与图9-29(b)中的相反,电场能量又转化成了磁场能量[图9-29(d)].

![](images/page_44_image_13.webp)

<details>
<summary>text_image</summary>

L
+Q0 A E
C
-Q0 B
(a)
B L I0 C A B
(b)
L
-Q0 A E
C
+Q0 B
(c)
B L I0 C A B
(d)
</details>

图9-29 无阻尼自由电磁振荡

此后,电容器又被充电,恢复到原状态,完成了一个完全的振荡过程.

由上所述可知,在只有电容 C 和自感 L 组成的 LC 电路中,电荷和电流都随时间作周期性的变化,相应地电场能量和磁场能量也都随时间作周期性变化,而且不断地相互转化着.这种电荷和电流、电场和磁场随时间作周期性变化的现象,叫做电磁振荡.如电路中没有任何能量耗散(转化为焦耳热、电磁辐射等),那么这种变化过程将在电路中一直继续下去,这种电磁振荡叫做无阻尼自由电磁振荡,亦称 LC 电磁振荡.

## 二、无阻尼电磁振荡的方程

下面来定量讨论 LC 电磁振荡电路中,电荷和电流随时间变化的规律.在图 9-28 中,设某一时刻电路中的电流为 i.根据欧姆定律,在无阻尼的情形下,任一瞬时的自感电动势为

$$
- L \frac {\mathrm{d} i}{\mathrm{d} t} = V _ {\mathrm{A}} - V _ {\mathrm{B}} = \frac {q}{C}
$$

由于 $i = \mathrm{d}q / \mathrm{d}t$ ，上式可写成

$$
\frac {\mathrm{d} ^ {2} q}{\mathrm{d} t ^ {2}} = - \frac {1}{L C} q \tag {9-40}
$$

令 $\omega^2 = 1 / LC$ ，有

$$
\frac {\mathrm{d} ^ {2} q}{\mathrm{d} t ^ {2}} = - \omega^ {2} q
$$

这正是我们已在第9-1节中所熟知的简谐振动微分方程,其解为

$$
q = Q _ {0} \cos (\omega t + \varphi) \tag {9-41}
$$

式中 $q$ 为任一时刻电容器极板上的电荷，$Q_{0}$ 是其最大值，叫做电荷振幅，$\varphi$ 是初相，$Q_{0}$ 和 $\varphi$ 的数值是由初始条件决定的；$\omega$ 是振荡的角频率，而频率和周期分别为

$$
\nu = \frac {\omega}{2 \pi} = \frac {1}{2 \pi \sqrt {L C}}, \quad T = 2 \pi \sqrt {L C} \tag {9-42}
$$

将 q 对时间求导数, 可得电路中任意时刻的电流为

$$
i = \frac {\mathrm{d} q}{\mathrm{d} t} = - \omega Q _ {0} \sin (\omega t + \varphi)
$$

令 $I_{0}$ 为电流的最大值,叫做电流振幅,则 $\omega Q_{0}=I_{0}$ ,上式为

$$
i = - I _ {0} \sin (\omega t + \varphi) = I _ {0} \cos \left(\omega t + \varphi + \frac {\pi}{2}\right) \tag {9-43}
$$

由式(9-41)和式(9-43)可以看出,在LC电磁振荡电路中,电荷和电流都随时间作相同周期的变化,但电流的相位比电荷的相位超前 $\pi/2$ .当电容器的两板上所带的电荷最大时,电路中的电流为零,反之,电流最大时,电荷为零.图9-30表示电荷和电流随时间变化的情况.

由式(9-42)可以看出,LC电路电磁振荡的频率 $\nu$ 是由振荡电路本身的性质,即由线圈的自感L和电容器的电容C所决定的.图9-31为一简单的半导体收音机调谐电路,改变电路中的电容C或自感L就可得到所需的频率或周期.

![](images/page_46_chart_6.webp)

<details>
<summary>line</summary>

| Time | i (Current) | q (Charge) |
| --- | --- | --- |
| 0 | 0 | q |
| \(\pi/2\) | ~\(-\pi/4\) | 0 |
| \(\pi\) | 0 | 0 |
| \(3/2\pi\) | ~\(\pi/4\) | 0 |
| \(2\pi\) | 0 | q |
| \((\omega t+\phi)\) | ~\(\pi/4\) | 0 |
</details>

图 9-30 无阻尼电磁振荡中的电荷和电流随时间的变化

![](images/page_46_image_8.webp)

<details>
<summary>text_image</summary>

Electrical circuit diagram showing capacitors, inductor, transformer, and diode connected to a power source
</details>

图9-31 调谐电路

## 三、无阻尼电磁振荡的能量

我们进而可定量讨论 LC 电磁振荡电路中的电场能量、磁场能量和总能量.
设电容器的极板上带有电荷 q，则电容器中的电场能量为

$$
W _ {\mathrm{e}} = \frac {q ^ {2}}{2 C} = \frac {Q _ {0} ^ {2}}{2 C} \cos^ {2} (\omega t + \varphi) \tag {9-44}
$$

上式表明 LC 振荡电路中电场能量是随时间作周期性变化的. 当自感线圈中通过电流 i 时, 线圈中的磁场能量为

$$
W _ {\mathrm{m}} = \frac {1}{2} L i ^ {2} = \frac {1}{2} L I _ {0} ^ {2} \sin^ {2} (\omega t + \varphi) = \frac {Q _ {0} ^ {2}}{2 C} \sin^ {2} (\omega t + \varphi) \tag {9-45}
$$

这表明,LC 振荡电路中的磁场能量也是随时间作周期性变化的.于是 LC 振荡电路中的总能量为

$$
W _ {\mathrm{总}} = W _ {\mathrm{e}} + W _ {\mathrm{m}} = \frac {1}{2} L I _ {0} ^ {2} = \frac {Q _ {0} ^ {2}}{2 C} \tag {9-46}
$$

可见,在无阻尼自由电磁振荡过程中,电场能量和磁场能量不断地相互转化,但在任何时刻,其总和保持不变.在电场能量最大时,磁场能量为零;反之,在磁场能量最大时,电场能量为零.

应当指出，LC振荡电路中的电磁场能量守恒是有条件的。首先，电路中的电阻必须为零，这样在电路中才能避免因电阻产生的焦耳热而损耗电磁能；其次，电路中不存在任何电动势，即没有其他形式的能量在电路中交换；最后，电磁能还不能以电磁波的形式辐射出去。但实际上任何振荡电路都有电阻，电磁能量不断地转化为焦耳热，而且在振荡过程中，电磁能量不可避免地还会以电磁波的形式辐射出去。因此LC电磁振荡电路是一个理想化的振荡电路模型。

## 例

![](images/page_47_image_6.webp)

在 LC 电路中, 已知  $L = 260 \mu H, C = 120 pF$ , 初始时电容器两极板间的电势差  $U_{0} = 1 V$ , 且电流为零. 试求:

(1) 振荡频率；
(2) 最大电流；
(3) 电容器两极板间的电场能量随时间变化的关系；
(4) 自感线圈中的磁场能量随时间变化的关系；
(5) 试证明在任意时刻电场能量与磁场能量之和总是等于初始时的电场能量.

解（1）由式(9-42)得振荡频率为

$$
\nu = \frac {1}{2 \pi \sqrt {L C}}
$$

将已知数据代入,得

$$
\nu = 9. 0 1 \times 1 0 ^ {5} \mathrm{Hz}
$$

(2) 已知 t=0 时， $i_{0}=0, q_{0}=CU_{0}$ ，代入式(9-41)和式(9-43)，得

$$
C U _ {0} = Q _ {0} \cos \varphi , \quad 0 = - \omega Q _ {0} \sin \varphi
$$

解得

$$
\varphi = 0, \quad Q _ {0} = C U _ {0}
$$

而电流的最大值  $I_{0}=\omega Q_{0}=\omega CU_{0}=\sqrt{\frac{C}{L}}U_{0}$ ，代入数据，有

$$
I _ {0} = 0. 6 7 9 \mathrm{mA}
$$

(3) 由式(9-44)可知,电容器两极板间的电场能量为

$$
W _ {e} = \frac {1}{2} C U _ {0} ^ {2} \cos^ {2} \omega t = (6. 0 \times 1 0 ^ {- 1 1} \mathrm{J}) \cos^ {2} \omega t
$$

(4) 由式(9-45)可知, 线圈中的磁场能量为

$$
\begin{array}{l} W _ {\mathrm{m}} = \frac {1}{2} L I _ {0} ^ {2} \sin^ {2} \omega t \\ = (6. 0 \times 1 0 ^ {- 1 1} \mathrm{J}) \sin^ {2} \omega t \\ \end{array}
$$

(5) 由以上计算结果可知

$$
W _ {\mathrm{e}} + W _ {\mathrm{m}} = 6. 0 \times 1 0 ^ {- 1 1} \mathrm{J}
$$

而初始电场能量  $W_{e0}=\frac{1}{2}CU_{0}^{2}=6.0\times10^{-11}$  J, 所以在任一时刻电场能量与磁场能量之和总是等于初始电场能量.

## \* 9-8 简述非线性系统

人们时常习惯于这样的结果: 使用两台功率相同的扬声器, 在同一广播条件下, 收听到的声音强度是其中任意一台的两倍. 依此类推: 若质量为 m 的物体, 受力 F 作用而获得的加速度为 a, 则当 n 个同样大小、方向相同的力 F 同时作用在此物体上, 所获得的加速度就应是 na, 这也是依照牛顿第二定律得出的结论. 其实上述结果之所以成立, 更深一层的原因就在于它们都属于线性系统. 凡线性系统均有如下特征: 动力学行为可由(一组)线性微分方程表示, 其解满足线性叠加原理; 结合初始条件或边界条件, 其解能够精确反映动力学的过程.

例如,在第9-3节中介绍过的小角度单摆就是一个线性系统.其线性微分方程为

$$
\frac {\mathrm{d} ^ {2} \theta}{\mathrm{d} t ^ {2}} + \omega_ {0} ^ {2} \theta = 0
$$

若此摆同时参与两个振动，并各自满足上式，即对  $\theta_{1}$  有

$$
\frac {\mathrm{d} ^ {2} \theta_ {1}}{\mathrm{d} t ^ {2}} + \omega_ {0} ^ {2} \theta_ {1} = 0 \tag {9-47}
$$

对 $\theta_{2}$ 有

$$
\frac {\mathrm{d} ^ {2} \theta_ {2}}{\mathrm{d} t ^ {2}} + \omega_ {0} ^ {2} \theta_ {2} = 0 \tag {9-48}
$$

当将式(9-47)与式(9-48)相加并令 $\theta = \theta_{1} + \theta_{2}$ 时，则 $\theta$ 仍满足

$$
\frac {\mathrm{d} ^ {2} \theta}{\mathrm{d} t ^ {2}} + \omega_ {0} ^ {2} \theta = 0
$$

这就是线性叠加原理.此外,上述线性方程的解为

$$
\theta = \theta_ {0} \cos (\omega_ {0} t + \varphi)
$$

当由任一初始条件决定了 $\theta_0$ 和 $\varphi$ 的值以后，此式就能精确地描述以后所有时刻该线性系统

的一切物理状态(位置、速度、加速度、能量等).

但是,线性系统只是理想的或者说是近似的(上例中就是小角度近似),它是真实系统在特定状态附近的线性化结果.绝大多数实际系统是非线性的,比如大角度摆.那么,非线性会有些什么特点呢?

下面就以大角度摆为例来讨论.由于大角度摆的 $\theta$ 较大,这时 $\sin \theta$ 并不近似等于 $\theta$,所以式(9-16)或式(9-18)应写成

$$
\frac {\mathrm{d} ^ {2} \theta}{\mathrm{d} t ^ {2}} + \omega_ {0} ^ {2} \sin \theta = 0 \tag {9-49}
$$

式中 $\omega_0$ 是由式(9-17)或式(9-19)表示的角频率.将 $\sin \theta$ 展开为级数:

$$
\sin \theta = \theta - \frac {\theta^ {3}}{3 !} + \frac {\theta^ {5}}{5 !} + \dots
$$

上式第三项及以后的各项,相对前两项都是很小的量,可以忽略不计,故可仅取前两项并代入式(9-49),得

$$
\frac {\mathrm{d} ^ {2} \theta}{\mathrm{d} t ^ {2}} + \omega_ {0} ^ {2} \theta = \omega_ {0} ^ {2} \frac {\theta^ {3}}{6} \tag {9-50}
$$

式(9-49)或式(9-50)均已是非线性方程了,显然已不再满足叠加原理,而且很难求得精确的解析解.但研究表明可以应用迭代法求得其一次迭代的近似解为

$$
\theta = A \cos \omega t + \frac {A ^ {3}}{1 9 2} \cos 3 \omega t \tag {9-51}
$$

式中 $\omega = \omega_0\left(1 - \frac{A^2}{16}\right)$

式(9-51)表明,此时摆的运动已不是前述那种单一的简谐振动,而是一种较为复杂的、由两种振动组成的合振动,即由一个以  $\omega$  为角频率的简谐振动与一个以  $3\omega$  为角频率的振动叠加而成的合振动,并且初始条件将会影响摆的运动形式.

图9-32示出了三种不同的起始能量所导致的摆的三种不同运动.图(a)是起始能量较小的情况,摆在偏离一定角度 $\theta$ 后,摆锤将沿原路摆回作往复性运动;图(b)所示的起始能量较大,摆锤将不会沿原路返回,运动将不再具有往复性;图(c)表示起始能量更大时,摆锤将在竖直平面内作圆周运动,而这已不是通常意义上的摆动了.

![](images/page_49_image_15.webp)

(a)

![](images/page_49_image_17.webp)

(b)

![](images/page_49_image_19.webp)

<details>
<summary>natural_image</summary>

Simple circular diagram with a central point and two blue arrows indicating rotation (no text or symbols)
</details>

(c)

图9-32 起始能量不同导致大角度摆的三种不同运动

物体的运动状态可以在所谓相图中表示出来.因为描述质点运动状态的量是 $x$ 和 $v$, 则以 $x, v$ 为坐标可作如图9-33所示的相图.图中点 $P(x, v)$ 表示质点在某一时刻的运动状态, 而图中的曲线则描述了质点在给定时间内运动状态的变化.于是可用相图9-34中的(a)、(c)来表示图9-32中的(a)、(c)两种运动(振动和转动), 而轨迹(b)是振动(a)和转动(c)两种运动形式的分界线.

![](images/page_50_chart_3.webp)

<details>
<summary>line</summary>

| X | Y |
| --- | --- |
| ~0.2 | ~0.3 |
| ~0.4 | ~0.7 |
| ~0.6 | ~0.5 |
| ~0.8 | ~0.9 |
| ~1.0 | ~0.4 |
</details>

图9-33 相图

![](images/page_50_image_5.webp)

<details>
<summary>text_image</summary>

dθ/dt
-π
π
(a)
(b)
(c)
</details>

图9-34 不同初始条件的相轨迹

对于非线性系统,可能还会出现更复杂的“混沌”运动状态.这是在确定性动力学系统中存在的一种随机运动,其特征是:初始条件的微小差异就会导致极不相同的后果,使系统的未来运动状态无法预料而呈现为随机的运动.

当然,不是所有非线性系统都会出现混沌,比如式(9-49)或式(9-50)所描述的运动系统并不会出现混沌,即便考虑了该系统具有的阻尼也不会出现混沌.为了看到混沌,可以对摆施加周期性的外力,使它成为受迫摆.施加周期性外力的方法很多,如果质点由铁磁材料制成,可以把摆放在交变外磁场里;也可以设法周期性地改变摆的有效长度,小孩荡秋千时不断地蹲下和立起,就是在改变摆的有效长度使摆的频率发生周期性的变化,相当于对摆施加了周期性外力.当周期性外力沿重力方向,则大摆角方程式(9-49)成为

$$
\frac {\mathrm{d} ^ {2} \theta}{\mathrm{d} t ^ {2}} + 2 \delta \frac {\mathrm{d} \theta}{\mathrm{d} t} + \omega_ {0} ^ {2} [ 1 + A \sin (\Omega t) ] \sin \theta = 0 \tag {9-52}
$$

这是一个由参量 A（即外驱动力的力幅，代表着能量，体现了初始条件）驱动的阻尼摆， $\Omega$ 是外驱动力的角频率。研究表明，当参量 A 在某些区域里，可以出现不同的振动或转动，或者两者

交替出现;但在另外一些区域内,则可能出现很随机的混沌运动.图9-35就是相平面上一条混沌轨道的一小段,对比图9-34可以看到,在A值的某些区域内,摆的运动形式已不能严格区分了,而状态则呈现为永不重复的绕来绕去,并最终会把相平面的一大片涂成黑色.这意味着大角度摆此时的运动已经无法预料.

归纳起来,非线性系统具有如下特征:

(1) 叠加原理不再成立；

![](images/page_50_chart_14.webp)

<details>
<summary>contour</summary>

| \(\theta\) | \(d\theta/\)dt |
| --- | --- |
| \(-\pi\) | ~0.5 |
| 0 | 0 |
| \(\pi\) | ~0.5 |
</details>

图 9-35 混沌图

(2) 初始条件的不同,会导致很不相同的运动形式;

(3) 可能出现完全随机的混沌运动.

应当指出,对于多数显示出混沌的非线性系统来说,要给它精确选定初始条件并确定其结果,在实际上是办不到的,因为这种系统的运动具有显著的随机性.例如地球表面附近的大气层就是个相当复杂的非线性系统,而大气环流、海洋潮汐、太阳活动等因素的某些偶然变化,都会使仅仅靠求解气象方程来精确预报长期天气成为不可能和不现实的事.

## 问题

9-1 有人说谐振子是指作简谐振动的物体;也有人说谐振子是指一个振动系统.你的看法如何?试表述之.

9-2 符合什么规律的运动是简谐振动？说明下列运动是不是简谐振动:（1）完全弹性球在硬地面上的跳动；（2）活塞的往复运动；（3）如图所示，一小球沿半径很大的光滑凹球面滚动（设小球所经过的弧线很短）；（4）竖直悬挂的弹簧上

![](images/page_51_image_8.webp)

<details>
<summary>natural_image</summary>

Simple diagram showing a blue sphere resting on a curved gray surface (no text or symbols)
</details>

问题9-2图

挂一重物,把重物从静止位置拉下一段距离(在弹性限度内),然后放手任其运动.

9-3 一质量未知的物体挂在一弹性系数未知的弹簧上, 只要测得此物体所引起的弹簧的静平衡伸长量, 就可以知道此弹性系统的振动周期, 试讨论其原因, 并阐述其科学方法的意义所在.

9-4 弹簧的弹性系数 $k$ 是材料常量吗？若把一个弹簧均分为两段，则每段弹簧的弹性系数还是 $k$ 吗？将一质量为 $m$ 的物体分别挂在分割前、后的弹簧下面，问分割前、后两个弹簧振子的振动频率是否一样？其关系如何？

9-5 如果弹簧的质量不像轻弹簧那样可以略去不计,那么该弹簧的周期与轻弹簧的周期相比是否有变化,试定性说明之.

9-6 同一弹簧振子,在光滑水平面上作一维简谐振动与在竖直悬挂情况下作简谐振动,其振动频率是否相同?如把它放在光滑斜面上,是否还作简谐振动,振动频率是否改变?当斜面倾角不同时又如何?

9-7 伽利略曾提出和解决了这样一个问题:一根线挂在又高又暗的城堡中,看不见它的上端而只能看见它的下端,如何测量此线的长度?此测量方式有何实际意义?

9-8 把一单摆从其平衡位置拉开,使悬线与竖直方向成一小角度  $\varphi$ , 然后放手任其摆动. 如果从放手时开始计算时间, 此角  $\varphi$  是否为振动的初相? 单摆的角速度是否为振动的角频率?

9-9 把单摆从平衡位置拉开,使摆线与竖直方向成  $\theta$  角,然后放手任其振动,试判断图中所示五种运动状态所对应的相位.

9-10 指出在弹簧振子中,物体处在下列位置时的位移、速度、加速度和所受的弹性力的数值和方向:(1)正方向的端点;(2)平衡位置且向负方向运动;(3)平衡位置且向正方向运动;(4)负方向的端点.

![](images/page_52_image_2.webp)

<details>
<summary>text_image</summary>

θ
t=0
t=T/4
θ
t=T/2
t=3T/4
θ
t=T
</details>

问题9-9图

9-11 一个单摆的摆长为 $l$, 摆球的质量为 $m$, 当其作小角度摆动时, 试问在下列情况下的周期各为多少 (设地球上的重力加速度为 $g$): (1) 在月球上, 已知月球上的重力加速度 $g_0 = \frac{1}{6} g$; (2) 在环绕地球的同步卫星上; (3) 在以加速度 $a$ 上升的升降机中; (4) 在以加速度 $g$ 下降的升降机中.

9-12 两个相同的弹簧挂着质量不同的物体,当它们以相同的振幅作简谐振动时,振动的能量是否相同?这说明了什么?请在同一张图中画出各自振动能与位移的定性关系图.

9-13 弹簧振子作简谐振动时,如果振幅增为原来的两倍而频率减小为原来的一半,它的总能量怎样改变?

9-14 怎样利用拍音来测定一音叉的频率？

9-15 受迫振动的稳定状态频率由什么决定？这个频率与振动系统本身的性质有何关系？

9-16 弹簧振子的无阻尼自由振动是简谐振动,同一弹簧在简谐驱动力的作用下的稳态受迫振动也是简谐振动,这两种简谐振动有什么不同?

9-17 在 LC 电磁振荡中,电场能量和磁场能量是怎样交替转化的?

9-18 无阻尼自由电磁振荡系统在振荡过程中,哪些量随时间作正弦(或余弦)变化?哪些量是常量?与弹簧振子简谐振动比较的对应关系是哪些?请列举.

## 习题

9-1 一个质点作简谐振动,振幅为 A,在起始时刻质点的位移为 -A/2,且向 x 轴正方向运动,代表此简谐振动的旋转矢量为()

![](images/page_52_image_14.webp)

习题9-1图

9-2 已知某简谐振动的振动曲线如图所示, 则此简谐振动的运动方程 (x 的单位为 cm, t 的单位为 s) 为 ( )

(A) $x = 2\cos \left(\frac{2}{3}\pi t - \frac{2}{3}\pi\right)$

(B) $x = 2\cos \left(\frac{2}{3}\pi t + \frac{2}{3}\pi\right)$

(C) $x = 2\cos \left(\frac{4}{3}\pi t - \frac{2}{3}\pi\right)$

(D) $x = 2\cos \left(\frac{4}{3}\pi t + \frac{2}{3}\pi\right)$

![](images/page_53_chart_7.webp)

<details>
<summary>line</summary>

| t/s | x/cm |
| --- | --- |
| 0 | -1 |
| ~0.5 | -2 |
| 1 | 0 |
</details>

习题9-2图

![](images/page_53_chart_9.webp)

<details>
<summary>line</summary>

| Time (t) | Waveform 1 (x) | Waveform 2 (x) |
| --- | --- | --- |
| \(x_{1}\) | Peak | — |
| \(x_{2}\) | — | Peak |
</details>

习题9-3图

9-3 两个同周期简谐振动的曲线如图所示, $x_{1}$ 的相位比 $x_{2}$ 的相位()

(A) 落后 $\frac{\pi}{2}$

(B) 超前 $\frac{\pi}{2}$

(C) 落后 $\pi$

(D) 超前  $\pi$

9-4 一质点作简谐振动,其周期为 T. 当质点由平衡位置向 x 轴正方向运动时,从 1/2 最大位移处运动到最大位移处这段路程所需要的时间为()

(A) T/12

(B) T/8

(C) T/6

(D) T/4

9-5 当质点以频率  $\nu$  作简谐振动时, 它的动能的变化频率为()

(A) $\frac{\nu}{2}$

(B)  $\nu$

(C)  $2\nu$

(D) $4\nu$

9-6 图中所示为两个简谐振动的曲线,若这两个简谐振动叠加,则合成的余弦振动的初相位为()

(A) $\frac{3}{2}\pi$

(B) $\frac{1}{2}\pi$

(C)  $\pi$

(D) 0

9-7 一弹簧振子的振幅 $A = 2.0 \times 10^{-2} \mathrm{~m}$, 周期 $T = 1.0 \mathrm{~s}$, 初相 $\varphi = 3\pi / 4$. 试写出它的运动方程, 并作出 $x - t$ 图、$v - t$ 图和 $a - t$ 图.

![](images/page_53_chart_32.webp)

<details>
<summary>line</summary>

| Point | x1 | x2 |
| --- | --- | --- |
| 0 | A | -A/2 |
| 1 | 0 | 0 |
| 2 | 0 | -A/2 |
| 3 | A | -A/2 |
</details>

习题9-6图

9-8 若简谐振动方程为 $x = 0.10\cos \left(20\pi t + \frac{\pi}{4}\right)$，式中 $x$ 的单位为 $\mathrm{m}, t$ 的单位为 $\mathrm{s}$，求:（1）振幅、频率、角频率、周期和初相；（2）$t = 2\mathrm{s}$ 时的位移、速度和加速度。

9-9 一远洋货轮的质量为 $m$，浮在水面时其水平截面积为 $S$. 设在水面附近货轮的水平截面积近似相等，水的密度为 $\rho$，且不计水的黏性阻力，证明货轮在水中作的振幅较小的竖直自由运动是简谐振动，并求振动周期.

9-10 设地球是一个半径为 $R$ 的均匀球体, 密度 $\rho = 5.5 \times 10^{3} \mathrm{~kg} \cdot \mathrm{m}^{-3}$. 现假定沿直径凿通一条隧道, 一质量为 $m$ 的质点在此隧道内只受地球的引力作用. (1) 证明此质点的运动是简谐振动; (2) 计算其周期.

9-11 如图所示,两个轻弹簧的弹性系数分别为  $k_{1}$  和  $k_{2}$ , 物体在光滑斜面上振动.
(1) 证明其运动仍是简谐振动；(2) 求系统的振动频率.

9-12 在如图所示的装置中,一弹性系数为 k 的轻弹簧,一端固定在墙上,另一端连接一质量为  $m_{1}$  的物体 A,置于光滑水平桌面上.现通过一质量为 m、半径为 R 的定滑轮 B(可视为匀质圆盘)用细绳连接另一质量为  $m_{2}$  的物体 C.设细绳不可伸长,且与滑轮间无相对滑动,求系统的振动角频率.

![](images/page_54_image_5.webp)

<details>
<summary>text_image</summary>

k₁
k₂
θ
</details>

习题 9-11 图

![](images/page_54_image_7.webp)

<details>
<summary>text_image</summary>

k
A
B
C
</details>

习题9-12图

9-13 一放置在水平桌面上的弹簧振子, 振幅 $A = 2.0 \times 10^{-2} \mathrm{~m}$, 周期 $T = 0.50 \mathrm{~s}$. 当 $t = 0$ 时: (1) 物体在正方向端点; (2) 物体在平衡位置, 向负方向运动; (3) 物体在 $x = 1.0 \times 10^{-2} \mathrm{~m}$ 处, 向负方向运动; (4) 物体在 $x = -1.0 \times 10^{-2} \mathrm{~m}$ 处, 向正方向运动. 求以上各种情况的运动方程.

9-14 一弹簧下端挂一质量为 $m$ 的物体时，伸长量为 $9.8 \times 10^{-2} \mathrm{~m}$. 使物体上下振动，且规定向下为正方向。（1）当 $t = 0$ 时，物体在平衡位置上方 $8.0 \times 10^{-2} \mathrm{~m}$ 处，由静止开始向下运动，求运动方程；（2）当 $t = 0$ 时，物体在平衡位置并以 $0.60 \mathrm{~m} \cdot \mathrm{s}^{-1}$ 的速度向上运动，求运动方程。

9-15 某振动质点的 x-t 曲线如图所示, 试求:
(1) 运动方程; (2) 点 P 对应的相位; (3) 到达点 P 相应位置所需的时间.

9-16 作简谐振动的物体,由平衡位置向 x 轴正方向运动,试问经过下列路程所需的最短时间各为周期的几分之几?(1)由平衡位置到最大位移处;(2)由平衡位置到 x=A/2 处;(3)由 x=A/2 处到最大位移处.

![](images/page_54_chart_13.webp)

<details>
<summary>line</summary>

| t/s | x/m |
| --- | --- |
| 0 | 0.05 |
| 2.5 | 0.10 |
| 4.0 | 0 |
</details>

习题9-15图

9-17 在一块平板下装有弹簧,平板上放一质量为 $1.0 \mathrm{~kg}$ 的重物.现使平板沿竖直方向作上下简谐振动,周期为 $0.50 \mathrm{~s}$,振幅为 $2.0 \times 10^{-2} \mathrm{~m}$.求:(1) 平板到最低点时,重物对平板的作用力;(2) 若频率不变,则平板以多大的振幅振动时,重物会跳离平板?(3) 若振幅不变,则平板以多大的频率振动时,重物会跳离平板?

9-18 一个物体放在水平木板上, 木板沿水平直线作简谐振动, 运动方程为 $y = 0.03\cos (\pi t + \pi)$, 式中 $y$ 的单位为 $m, t$ 的单位为 $s$. 求物体在木板上不产生相对滑动需要的静

摩擦因数 $\mu_{\mathrm{s}}$ 的值.

9-19 两质点作同频率同振幅的简谐振动. 第一个质点的运动方程为 $x_{1} = A\cos (\omega t + \varphi)$, 当第一个质点自振动正方向回到平衡位置时, 第二个质点恰在振动正方向的端点. 试用旋转矢量图表示它们, 并求第二个质点的运动方程及它们的相位差.

9-20 如图所示为一简谐振动质点的速度与时间的关系曲线,且振幅为  $2 \, cm$ , 求:
(1) 振动周期; (2) 加速度的最大值; (3) 运动方程.

9-21 一单摆摆长为 $1.0 \mathrm{~m}$, 最大摆角为 $5^{\circ}$, 如图所示. (1) 求摆的角频率和周期; (2) 设开始时摆角最大, 试写出此单摆的运动方程; (3) 当摆角为 $3^{\circ}$ 时, 摆球的角速度和线速度各为多少?

![](images/page_55_chart_6.webp)

<details>
<summary>line</summary>

| t/s | \(v/(cm \cdot s^{-1})\) |
| --- | --- |
| 0 | 1.5 |
| ~1.57 | ~2.8 |
| 3 | 0 |
| ~4.69 | -3 |
| 5 | 0 |
</details>

习题9-20图

![](images/page_55_image_8.webp)

<details>
<summary>text_image</summary>

θ
</details>

习题9-21图

9-22 为了测月球表面的重力加速度,宇航员将地球上的“秒摆”(周期为 $2.00 \mathrm{~s}$) 拿到月球上去,如测得周期为 $4.90 \mathrm{~s}$, 则月球表面的重力加速度是多少? (地球表面的重力加速度为 $g = 9.80 \mathrm{~m} \cdot \mathrm{s}^{-2}$.)

9-23 如图所示, 将质量为 m、半径为 R 的均匀圆柱体中心系于一水平的轻弹簧上, 使它可以在水平面上无滑动地滚动. 弹簧的弹性系数为  $k = 3 \, N \cdot m^{-1}$ . 假设将圆柱体从弹簧原长处拉开  $x_{0} = 0.20 \, m$  后, 由静止释放.

![](images/page_55_image_12.webp)

<details>
<summary>text_image</summary>

k
m
O
R
</details>

习题9-23图

(1) 求圆柱体通过平衡位置时的平动动能和转动动能；
(2) 证明圆柱体质心 O 的运动是简谐振动, 并求振动周期.

9-24 如图所示,一弹性系数为 k 的轻弹簧,其下挂有一质量为  $m_{1}$  的空盘.现有一质量为  $m_{2}$  的物体从盘上方高为 h 处自由落到盘中,并和盘黏在一起振动.问:(1)此时的振动周期与空盘作振动的周期有何不同?(2)此时的振幅为多大?

9-25 如图所示, 弹性系数为 $k$ 的轻弹簧系一质量为 $m_{1}$ 的物体, 在水平面上作振幅为 $A$ 的简谐振动. 一质量为 $m_{2}$ 的黏土从高度为 $h$ 处自由下落, 正好在 (a) 物体通过平衡位置时, (b) 物体在最大位移处时, 落在物体上. 在这两种情况下, 问: (1) 振动周期有何变化? (2) 振幅有何变化?

![](images/page_56_image_2.webp)

<details>
<summary>text_image</summary>

m₁
m₂
h
</details>

习题9-24图

![](images/page_56_image_4.webp)

<details>
<summary>text_image</summary>

m₂
h
m₁
</details>

习题 9-25 图

9-26 一飞轮质量为 $12\mathrm{kg}$, 内缘半径 $r = 0.6\mathrm{m}$, 如图所示. 为了测定其对质心轴的转动惯量, 现让其绕内缘刃口摆动, 在摆角较小时, 测得周期为 $2.0\mathrm{s}$, 试求其绕质心轴的转动惯量.

9-27 如图所示, 质量为  $1.00 \times 10^{-2}$  kg 的子弹以  $500 \, m \cdot s^{-1}$  的速度射入并嵌在木块中, 同时使弹簧压缩从而开始作简谐振动. 设木块的质量为 4.99 kg, 弹簧的弹性系数为  $8.00 \times 10^{3} \, N \cdot m^{-1}$ . 若以弹簧原长时物体所在处为坐标原点, 向左为 x 轴正向, 求简谐振动的运动方程.

![](images/page_56_image_8.webp)

<details>
<summary>natural_image</summary>

Circular diagram with four radial segments and a blue triangular symbol above, resembling a mechanical or electrical component (no text or labels)
</details>

习题 9-26 图

![](images/page_56_image_10.webp)

<details>
<summary>text_image</summary>

v
m₁
m₂
k
</details>

习题 9-27 图

9-28 质量为 $0.10 \mathrm{~kg}$ 的物体以振幅 $1.0 \times 10^{-2} \mathrm{~m}$ 作简谐振动, 其最大加速度为 $4.0 \mathrm{~m} \cdot \mathrm{s}^{-2}$. 求: (1) 振动的周期; (2) 物体通过平衡位置时的总能量与动能; (3) 物体在何处时其动能和势能相等? (4) 当物体的位移大小为振幅的一半时, 动能、势能各占总能量的多少?

9-29 一氢原子在分子中的振动可视为简谐振动.已知氢原子质量 $m = 1.68 \times 10^{-27} \mathrm{~kg}$, 振动频率 $\nu = 1.0 \times 10^{14} \mathrm{~Hz}$, 振幅 $A = 1.0 \times 10^{-11} \mathrm{~m}$. 试计算: (1) 此氢原子的最大速度; (2) 与此振动相联系的能量.

9-30 质量 $m = 10\mathrm{g}$ 的小球与轻弹簧组成一振动系统，按 $x = 0.5\cos \left(8\pi t + \frac{\pi}{3}\right)$ （式中 $x$ 的单位为 $\mathrm{cm},t$ 的单位为s）的规律作自由振动，求:（1）振动的角频率、周期、振幅和初相；（2）振动的能量；（3）一个周期内的平均动能和平均势能.

9-31 已知两同方向同频率的简谐振动的运动方程分别为  $x_{1}=0.05\cos(10t+0.75\pi)$ ,  $x_{2}=0.06\cos(10t+0.25\pi)$ ，式中  $x_{1}$ 、 $x_{2}$  的单位为 m, t 的单位为 s. 求:（1）合振动的振幅及初相；

（2）若有另一同方向同频率的简谐振动 $x_{3} = 0.07\cos (10t + \varphi_{3})$ ，式中 $x_{3}$ 的单位为 $\mathrm{m}, t$ 的单位为s，则 $\varphi_{3}$ 为多少时，$x_{1} + x_{3}$ 的振幅最大？又 $\varphi_{3}$ 为多少时，$x_{2} + x_{3}$ 的振幅最小？

9-32 将频率为  $348 \, Hz$  的标准音叉振动和一待测频率的音叉振动合成, 测得拍频为  $3.0 \, Hz$ . 若在待测频率音叉的一端加上一小块物体, 则拍频将减小, 求待测音叉的固有频率.

9-33 示波管的电子束受到两个互相垂直的电场的作用. 电子在两个方向上的位移分别为 $x = A\cos \omega t$ 和 $y = A\cos (\omega t + \varphi)$. 求在 $\varphi = 0, \varphi = 30^{\circ}$ 及 $\varphi = 90^{\circ}$ 各种情况下, 电子在荧光屏上的轨迹方程.

9-34 手电筒和屏幕质量均为 $m$，且均被弹性系数为 $k$ 的轻弹簧悬挂于同一水平面上，

如图所示.平衡时,手电筒的光恰好照在屏幕中心.设手电筒和屏幕相对于地面上下振动的表达式分别为 $x_{1}=A\cos(\omega t+\varphi_{1})$ 和 $x_{2}=A\cos(\omega t+\varphi_{2})$ .试求在下述两种情况下初相位 $\varphi_{1}$ 和 $\varphi_{2}$ 应满足什么条件？(1)光点在屏幕上相对于屏静止不动；(2)光点在屏幕上相对于屏作振幅 $A^{\prime}=2A$ 的振动.并说明用何种方式启动,才能得到上述结果.

![](images/page_57_image_7.webp)

<details>
<summary>text_image</summary>

Diagram of a spring-mass system with two masses and an object labeled 'O' at position x
</details>

习题 9-34 图

9-35 两个同频率简谐振动1和2的振动曲线如图所示,求:(1)两简谐振动的运动方程 $x_{1}$ 和 $x_{2}$ ;(2)在

同一图中画出两简谐振动的旋转矢量,并比较两振动的相位关系;(3)若两简谐振动叠加,求合振动的运动方程.

9-36 测量液体阻尼系数的装置简图如图所示, 将一质量为 m 的物体挂在轻弹簧上, 在空气中测得振动的频率为  $\nu_{1}$ , 置于液体中测得振动的频率为  $\nu_{2}$ , 求此液体的阻尼系数.

![](images/page_57_chart_12.webp)

<details>
<summary>line</summary>

| Time (s) | Displacement \(x/(10^{-2}m)\) (Series 1) | Displacement \(x/(10^{-2}m)\) (Series 2) |
| --- | --- | --- |
| 0 | 5 | 0 |
| ~0.375 | 10 | — |
| 1 | 0 | 0 |
| ~1.375 | — | 10 |
| 2 | — | 0 |
| ~2.375 | — | 10 |
</details>

习题9-35图

![](images/page_57_image_14.webp)

<details>
<summary>natural_image</summary>

Simple diagram of a spring-mass system in a container with liquid, no text or symbols present
</details>

习题9-36图

9-37 一弹簧振子系统中,物体的质量 $m = 1.0 \mathrm{~kg}$, 弹簧的弹性系数 $k = 900 \mathrm{~N} \cdot \mathrm{m}^{-1}$. 系统振动时受到阻尼作用, 其阻尼系数为 $\delta = 10.0 \mathrm{~s}^{-1}$. 为了使振动持续, 现加一周期性外力 $F = 100 \cos(30t)$ (式中 $F$ 的单位为 $\mathrm{N}, t$ 的单位为 $\mathrm{s}$). (1) 求振子达到稳定时的振动角频率; (2) 若外力的角频率可以改变, 则当其值为多少时系统出现共振现象? 系统共振的振幅为多少?

9-38 在铁轨上行驶的火车,每次经过铁轨连接处即受到一次振动,并引起车厢在消振弹簧上振动.设弹簧的弹性系数为  $k=3.90\times10^{6}\ N\cdot m^{-1}$ ，所承受的车厢负载为  $3.44\times10^{4}\ kg$ ，系统阻尼系数约为  $\delta=2.5\ s^{-1}$ ，每段铁轨长为 12.5 m.问:火车速度多大时振动最强烈？

9-39 在一个 $LC$ 振荡电路中, 若电容器两极板上的交变电压 $u = 50\cos (10^{4}\pi t)$ (式中 $u$ 的单位为 $\mathrm{V}, t$ 的单位为 $\mathrm{s}$), 电容 $C = 1.0 \times 10^{-7}\mathrm{F}$, 电路中的电阻可以忽略不计, 求: (1) 振荡的周期; (2) 电路的自感; (3) 电路中电流随时间变化的规律.

9-40 用一个电容可在 $10.0\mathrm{pF}$ 到 $360.0\mathrm{pF}$ 范围内变化的电容器和一个自感线圈并联组成无线电收音机的调谐电路.(1) 求该调谐电路可以接收的最大和最小频率之比是多少? (2) 为了使调谐频率能在 $5.0\times 10^{5}\mathrm{Hz}$ 到 $1.5\times 10^{6}\mathrm{Hz}$ 的范围内, 需在原电容器上并联一个多大的电容? 此电路选用的自感应为多大?

9-41 已知一振荡电路 $C = 0.025\mu \mathrm{F}, L = 1.015\mathrm{H}$, 电路中的电阻可忽略不计, 电容器上电荷的最大值为 $Q_{0} = 2.5 \times 10^{-6}\mathrm{C}$. (1) 写出电路接通后, 电容器两极板间的电势差随时间而变化的方程和电路中电流随时间而变化的方程; (2) 写出电场能量、磁场能量及总能量随时间而变化的方程; (3) 求 $t_{1} = T / 8$ 和 $t_{2} = T / 4$ 时, 电容器两极板间的电势差、电路中的电流、电场能、磁场能.

9-42 如图所示, 电容 $C_{1} = 1600 \mu \mathrm{F}, C_{2} = 100 \mu \mathrm{F}$. 先将电容器 $C_{1}$ 充电到 $100 \mathrm{~V}$, 然后通过图示中的开关 $\mathrm{S}_{1}, \mathrm{S}_{2}$ 给电容器 $C_{2}$ 充电. 设电容器 $C_{1}$ 上的电能全部转化为电容器 $C_{2}$ 上的电能. 问 $C_{2}$ 两端的电压为多少? 如何调节 $\mathrm{S}_{1}, \mathrm{S}_{2}$ 才能实现电能的上述转化?

9-43 如图所示,一电荷量为 $Q = -3.00 \times 10^{-6} \mathrm{C}$ 、质量为 $m = 0.800 \mathrm{~kg}$ 的小球外表面包裹一层绝缘塑料,被竖直悬挂在弹性系数为 $k = 126 \mathrm{~N} \cdot \mathrm{m}^{-1}$ 的轻质弹簧下面,小球正下方有一桌子.当系统初始保持平衡状态时,小球的中心位于桌面上方 $15 \mathrm{~cm}$ 处.现将小球从平衡位置正上方 $5 \mathrm{~cm}$ 处静止释放,当不考虑电荷的运动效应时,写出小球正下方桌面上点 $P$ 处的电场强度关于时间的函数表达式.思考:若点 $P$ 处放置一半径可忽略、电荷量为 $q = 1.50 \times 10^{-10} \mathrm{C}$ 、质量为 $m'$ 的小球,问如果该小球恰好能周期性地脱离桌面,小球质量的最大值 $m_{\max}'$ 应等于多少?

![](images/page_58_image_8.webp)

<details>
<summary>text_image</summary>

S₁
S₂
C₂
L
C₁
</details>

习题9-42图

![](images/page_58_image_10.webp)

<details>
<summary>text_image</summary>

10.0 cm
15.0 cm
P
</details>

习题9-43图