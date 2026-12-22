## 第四章 刚体转动和流体运动

前几章,我们讲述了质点这个理想模型的运动规律.一般说来,在外力作用下,物体的形状和大小是要发生变化的.但如果在外力作用下,物体的形状和大小不发生变化,也就是说,物体内任意两点间的距离都保持恒定,这种理想化了的物体就叫做刚体.如果在外力作用下,物体的形状和大小变化甚微,以至可忽略不计,这种物体也可近似地看作刚体.刚体虽然是一个特殊的质点系统,但我们仍然可以运用质点的运动规律来加以研究,从而使牛顿力学的研究范围从质点向刚体拓展开来.

本章将着重讲述刚体绕定轴的转动,其主要内容有:角速度和角加速度、转动惯量、力矩、转动动能、角动量等物理量,转动定律和角动量守恒定律;同时,简介流体运动、万有引力的牛顿命题.作为经典力学的结尾,最后一节简述经典力学的成就和局限性.

## 4-1 刚体的定轴转动

刚体的运动可分为平动和转动两种.而转动又可分为定轴转动和非定轴转动.若刚体中所有点的运动轨迹都保持完全相同,或者说刚体内任意两点间的连线总是平行于它们的初始位置间的连线,如图4-1(a)中的参考线,则刚体的这种运动叫做平动.当刚体中所有的点都绕某一直线作圆周运动时,这种运动叫做转动[图4-1(b)],这条直线叫做转轴.

如果转轴的位置或方向是随时间改变的(如旋转陀螺), 这个转轴为瞬时转轴. 如果转轴的位置或方向是固定不动而不随时间改变的(如车床上工件的转动), 这种转轴为固定转轴, 此时刚体的运动叫做刚体的定轴转动.

一般刚体的运动可看成平动和转动的合成运动.如图4-2所示,一密度均匀的圆盘在水平面上作无滑动的滚动.从图中可以看出,除圆盘的中心沿直线向前移动外,盘上其他各点既向前移动又绕通过圆盘中心且垂直盘面的轴转动.

![](images/page_122_image_2.webp)

<details>
<summary>text_image</summary>

参考线
C
C
C
</details>

(a) 平动

![](images/page_122_image_4.webp)

<details>
<summary>text_image</summary>

O
转轴
</details>

(b) 转动

图4-1 刚体的平动与转动

![](images/page_122_image_7.webp)

<details>
<summary>natural_image</summary>

Abstract line drawing with curved and straight lines on a textured background (no text or symbols)
</details>

图4-2 刚体的运动可看成平动与转动的合成运动

## 一、刚体定轴转动的角速度和角加速度

如图 4-3(a) 所示, 一刚体绕固定轴 Oz 转动, 刚体上各点都绕固定轴 Oz 作圆周运动. 为描述刚体绕定轴的转动, 我们在刚体内选取一个垂直于 Oz 轴的平面作为参考平面, 并在此平面上取一参考线, 且把这参考线作为坐标轴 Ox, 原点 O 为转轴与平面的交点, 如图 4-3(b) 所示. 这样, 刚体的方位可由原点 O 到参考平面上的任一点 P 的位矢 r 与 Ox 轴的夹角  $\theta$  确定. 角  $\theta$  也叫做角坐标. 当刚体绕固定轴 Oz 转动时, 角坐标  $\theta$  要随时间 t 改变. 也就是说, 角坐标  $\theta$  是时间 t 的函数, 即  $\theta = \theta(t)$ .

![](images/page_122_image_11.webp)

<details>
<summary>text_image</summary>

z
参考平面
O
ω
(a)
z
ω
O
r
θ
P
x
(b)
</details>

图 4-3 刚体绕定轴转动

刚体绕固定轴 $Oz$ 转动有两种情形, 从上向下看, 不是顺时针转动就是逆时针转动. 因此, 为区别这两种转动, 我们规定: 当 $r$ 从 $Ox$ 轴开始沿逆时针方向转动时, 角坐标 $\theta$ 为正; 当 $r$ 从 $Ox$ 轴开始沿顺时针方向转动时, 角坐标 $\theta$ 为负. 按照这个规定, 转动正方向为逆时针转向①. 于是对于绕定轴转动的刚体, 可由角坐标 $\theta$ 的正负来表示其方位.

如图 4-4 所示,一刚体绕固定轴 Oz 转动.在时刻 t, 刚体上点 P 的位矢 r 对

Ox 轴的角坐标为  $\theta$ . 经过时间 dt, 点 P 的角坐标为  $\theta + d\theta$ .  $d\theta$  为刚体在 dt 时间内的角位移. 于是, 刚体对转轴的角速度为

$$
\omega = \frac {\mathrm{d} \theta}{\mathrm{d} t} \tag {4-1}
$$

按照上面关于角坐标 $\theta$ 正、负的规定，如 $\mathrm{d}\theta > 0$ ，有 $\omega > 0$ ，这时刚体绕定轴作逆时针转动；如 $\mathrm{d}\theta < 0$ ，有 $\omega < 0$ ，这时刚体绕定轴作顺时针转动。图4-5是两个绕定轴转动的相同的圆盘，它们的角速度 $\omega$ 大小相等，但转动方向相反，轮A逆时针转动，轮B顺时针转动.这表明,角速度是一个有方向的量.应当指出,只有刚体在绕定轴转动的情况下,其转动方向才可用角速度的正负来表示.在一般情况下,刚体的转轴在空间的取向是随时间改变的(如旋转陀螺)②,这时刚体的转动方向就不能用角速度的正负来表示,而需要用角速度矢量 $\omega$ 来表示.

![](images/page_123_image_7.webp)

<details>
<summary>text_image</summary>

z
ω
O
P(t+dt)
r
dθ
θ
P(t)
x
</details>

图 4-4 角速度

![](images/page_123_image_10.webp)

<details>
<summary>text_image</summary>

A
ω>0
</details>

(a) 逆时针转动

![](images/page_123_image_12.webp)

<details>
<summary>text_image</summary>

B
ω<0
</details>

(b) 顺时针转动

图 4-5 绕定轴转动的刚体,用

$\omega$ 的正负来表示其转动方向

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 我们也可取顺时针转向为转动正方向.但为统一起见,本书取逆时针转向为转动正方向.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 参见本章第 4-6 节刚体的进动.</span></small>

角速度矢量  $\omega$  的方向可由右手螺旋定则确定: 如图 4-6 所示, 把右手的拇指伸直,其余四指弯曲,使弯曲的方向与刚体转动方向一致,这时拇指所指的方向就是角速度  $\omega$  的方向.

刚体绕定轴转动时,如果其角速度发生了变化,刚体就具有了角加速度.设在时刻 $t_{1}$ ,角速度为 $\omega_{1}$ ,在时刻 $t_{2}$ ,角速度为 $\omega_{2}$ ,则在时间间隔 $\Delta t=t_{2}-t_{1}$ 内,此刚体角速度的增量为 $\Delta\omega=\omega_{2}-\omega_{1}$ .当 $\Delta t$ 趋近于零时, $\Delta\omega/\Delta t$ 趋近于某一极限值,它为刚体绕定轴转动的角加速度 $\alpha$ ,即

$$
\alpha = \lim _ {\Delta t \to 0} \frac {\Delta \omega}{\Delta t} = \frac {\mathrm{d} \omega}{\mathrm{d} t} \tag {4-2}
$$

![](images/page_124_image_6.webp)

<details>
<summary>text_image</summary>

ω
O'
O
</details>

图 4-6 角速度矢量

对于绕定轴转动的刚体,角加速度  $\alpha$  的方向也可由其正

负来表示.在如图4-7(a)所示的情况下,角速度 $\omega_{2}$ 的方向与 $\omega_{1}$ 的方向相同,且 $\omega_{2}>\omega_{1}$ ,那么 $\Delta\omega>0,\alpha$ 为正值,刚体作加速转动;在如图4-7(b)所示的情况下, $\omega_{2}$ 的方向虽与 $\omega_{1}$ 的方向相同,但 $\omega_{2}<\omega_{1}$ ,那么 $\Delta\omega<0,\alpha$ 为负值,刚体作减速转动.

![](images/page_124_image_10.webp)

图 4-7 定轴转动的角加速度

## 二、匀变速转动公式

当刚体绕定轴转动时,如果在任意相等时间间隔  $\Delta t$  内,角速度的增量都相等,这种变速转动叫做匀变速转动.匀变速转动的角加速度为一常量,即  $\alpha=$  常量.

由式(4-1)和式(4-2)可求得刚体绕定轴作匀变速转动时角位移、角速度、角加速度与时间之间的关系式.它们与质点匀变速直线运动公式的对比如表4-1所示.

表 4-1 公式对比

| 质点作匀变速直线运动 | 刚体绕定轴作匀变速转动 |
| --- | --- |
| $v = v_0 + at$ | $\omega = \omega_0 + \alpha t$ |
| $x = x_0 + v_0t + \frac{1}{2}at^2$ | $\theta = \theta_0 + \omega_0t + \frac{1}{2}\alpha t^2$ |
| $v^2 = v_0^2 + 2a(x - x_0)$ | $\omega^2 = \omega_0^2 + 2\alpha(\theta - \theta_0)$ |

## 三、角量与线量的关系

当刚体绕定轴转动时,组成刚体的所有质点都绕定轴作圆周运动.因此,描述刚体运动状态的角量和线量之间的关系,可以用第一章第1-2节有关圆周运动中相应的角量和线量关系来表述.

如图 4-8 所示, 有一刚体以角速度  $\omega$  绕定轴  $OO'$  转动. 刚体内点 P 的线速度与角速度之间的关系为

$$
v = r \omega \tag {4-3}
$$

显然,刚体上各点的线速度 v 与各点到转轴的垂直距离 r 成正比,距轴越远,线速度越大.

点 $P$ 的切向加速度和法向加速度则分别为

![](images/page_125_image_11.webp)

<details>
<summary>text_image</summary>

ω
P
v
r'
O
O'
</details>

图 4-8 角量和线量的关系

$$
a _ {i} = r \alpha \tag {4-4}
$$

$$
a _ {\mathrm{n}} = r \omega^ {2} \tag {4-5}
$$

由上两式同样可以看出,对一绕定轴转动的刚体,距轴越远处,其切向加速度和法向加速度也越大.

例1

![](images/page_125_image_17.webp)

在高速旋转的微型电动机里，一圆柱形转子可绕垂直其横截面并通过中心的转轴旋转。开始启动时，其角速度为零。启动后其转速 $n$ 随时间的变化关系为 $n = n_{\mathrm{m}}(1 - \mathrm{e}^{-\nu /\tau})$ ，式中 $n_{\mathrm{m}}$ 称为正常转速，其值为 $n_{\mathrm{m}} = 540\mathrm{r}\cdot \mathrm{s}^{-1},\tau = 2\mathrm{s}$ 求:（1） $t = 6$ s时电动机转子的转速；（2）启动后，电动机转子在 $t = 6$ s时间内转过的圈数；（3）转子角加速度随时间变化的规律。

解 （1）由已知条件，并将  $t=6\ s$  代入式  $n=n_{m}(1-\mathrm{e}^{-t/\tau})$  中，可得

$$
n = 0. 9 5 n _ {\mathrm{m}} = 5 1 3 \mathrm{r} \cdot \mathrm{s} ^ {- 1}
$$

可见,此电动机转子只经过6 s的时间就达到正常转速 $n_{m}$ 的95%了.也就是说,启动6 s后就可认为此高速微型电动机已正常运行了.

(2) 电动机转子在 6 s 内转过的圈数为

$$
N = \int_ {0} ^ {6 \mathrm{s}} n \mathrm{d} t = \int_ {0} ^ {6 \mathrm{s}} n _ {\mathrm{m}} (1 - \mathrm{e} ^ {- t / \tau}) \mathrm{d} t = 2. 2 1 \times 1 0 ^ {3} \mathrm{r}
$$

（3）角速度和转速之间的关系为  $\omega=2\pi n$ ，由已知条件可得，电动机转子转动的角加速度为

$$
\alpha = \mathrm{d} \omega / \mathrm{d} t = 2 \pi \mathrm{d} n / \mathrm{d} t = 2 \pi n _ {\mathrm{m}} \mathrm{e} ^ {- t / \tau} / \tau = 5 4 0 \pi \mathrm{e} ^ {- t / 2} \mathrm{rad} \cdot \mathrm{s} ^ {- 2}
$$

从上式可以看出，t=0 时角加速度为  $540\pi \, rad \cdot s^{-2}$ ，随着时间的增加，角加速度按指数衰减，到 t=6 s 时，角加速度已减小到起始值的 5% 了。这时电动机已趋于稳定运行状态。

## 例2

![](images/page_126_image_11.webp)

高速旋转的电动机圆柱形转子可绕垂直其横截面且通过中心的轴转动. 开始时, 它的角速度  $\omega_{0}=0$ , 经 300 s 后, 其转速达到  $18\ 000\ r\cdot\min^{-1}$ . 设转子的角加速度  $\alpha$  与时间成正比. 问在这段时间内, 转子转过多少圈?

解 由题意知,设转子的角加速度为

$$
\alpha = c t
$$

式中 $c$ 为比例常量, 转子作变角加速定轴转动. 由角加速度定义及上式, 有

$$
\alpha = \frac {\mathrm{d} \omega}{\mathrm{d} t} = c t
$$

得

$$
\mathrm{d} \omega = c t \mathrm{d} t
$$

则有

$$
\int_ {0} ^ {\omega} \mathrm{d} \omega = c \int_ {0} ^ {t} t \mathrm{d} t
$$

积分得

$$
\omega = \frac {1}{2} c t ^ {2} \tag {1}
$$

由题条件知, 在  $t=300\ s$  时, 转速为  $18\ 000\ r\cdot\min^{-1}$ , 其  $\omega$  为  $600\pi\ rad\cdot s^{-1}$ . 由式(1)得

$$
c = \frac {2 \omega}{t ^ {2}} = \frac {2 \times 6 0 0 \pi}{3 0 0 ^ {2}} \mathrm{rad} \cdot \mathrm{s} ^ {- 3} = \frac {\pi}{7 5} \mathrm{rad} \cdot \mathrm{s} ^ {- 3}
$$

于是,式(1)为

$$
\omega = \frac {\pi}{1 5 0} t ^ {2}
$$

由角速度的定义及上式,有

$$
\int_ {0} ^ {\theta} \mathrm{d} \theta = \frac {\pi}{1 5 0} \int_ {0} ^ {t} t ^ {2} \mathrm{d} t
$$

得

$$
\theta = \frac {\pi}{4 5 0} t ^ {3}
$$

在 300 s 内, 转子转过的圈数为

$$
N = \frac{\theta}{2\pi} = \frac{\pi}{2\pi\times 450}\times 300^3 = 3\times 10^4
$$

## 4-2 力矩 转动定律 转动惯量

上一节只讨论了刚体定轴转动的运动学问题.这一节将讨论刚体定轴转动的动力学问题,即研究刚体绕定轴转动时所遵守的定律.为此,先引进力矩这个物理量,然后再讨论在力矩作用下转动状态的变化规律.

## 一、力矩

经验告诉我们,对绕定轴转动的刚体来说,外力对刚体转动的影响,不仅与力的大小有关,而且还与力的作用点的位置和力的方向有关.我们用力矩这个物理量来描述力对刚体转动的作用.

图 4-9 是刚体在 Oxy 平面上的一个横截平面, 它可绕通过点 O 且垂直于该平面的 Oz 轴旋转. 力 F 亦在此平面上, 且作用于点 P①, 点 P 相对点 O 的位矢为 r.F 和 r 之间的夹角为 θ, 而从点 O 到力 F 的作用线的垂直距离 d 叫做力对转

轴的力臂, 其值为  $d = r \sin \theta$ . 力 F 的大小和力臂 d 的乘积, 就叫做力 F 对转轴的力矩, 用 M 表示, 即

$$
M = F d = F r \sin \theta \tag {4-6}
$$

应当指出,力矩不仅有大小,而且有方向.如图4-10所示,两个一样的可绕定轴转动的圆盘,有大小相等、方向相反的力F分别作用于这两个静止圆盘的边缘上.这两个力的力矩所产生的转动效果是不同的.在图4-10(a)中,力矩驱使转盘沿转动正方向即逆时针方向旋转,而在图 4-10(b) 中,力矩则驱使转盘沿转动负方向即顺时针方向旋转.由此可见,力矩是有大小、有方向的矢量.对于绕定轴转动的刚体,力矩的正负反映了力矩的矢量性.

![](images/page_127_image_14.webp)

<details>
<summary>text_image</summary>

z
d
O
r
P
θ
F
</details>

图4-9 力矩

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 如果作用在刚体上的外力不在此平面内,那么 F 应当理解为外力在平面内的分矢量,这样该分矢量才会对刚体转动产生影响.</span></small>

![](images/page_128_image_3.webp)

<details>
<summary>text_image</summary>

r
ω
F
</details>

(a) $M > 0$

![](images/page_128_image_5.webp)

<details>
<summary>text_image</summary>

F
r
ω
</details>

(b) $M < 0$

图 4-10 绕定轴转动,力矩的正负

由矢量的矢积定义①,力矩矢量 M 可用 r 和 F 的矢积表示,即

$$
M = r \times F \tag {4-7}
$$

$\pmb{M}$ 的大小为

$$
M = F r \sin \theta
$$

M 的方向垂直于 r 与 F 所构成的平面,也可由如图 4-11 所示的右手螺旋定则确定:把右手拇指伸直,其余四指弯曲,弯曲的方向是由 r 通过小于  $180^{\circ}$  的角  $\theta$  转向 F 的方向,这时拇指所指的方向就是力矩的方向.

对定轴转动来说,用矢积表示力矩的方向,与先规定转动正方向,再按力矩的正负来确定力矩方向是一致的.

![](images/page_128_image_14.webp)

<details>
<summary>text_image</summary>

M
z
O
r
θ
F
M
</details>

图 4-11 确定力矩方向的右手螺旋定则

如图 4-12 所示, 如果有几个外力同时作用在一个绕定轴转动的刚体上, 而且这几个外力都在与转轴相垂直的平面内, 则它们的合外力矩等于这几个外力矩的代数和, 即

$$
M = - F _ {1} r _ {1} \sin \theta_ {1} + F _ {2} r _ {2} \sin \theta_ {2} + F _ {3} r _ {3} \sin \theta_ {3}
$$

若 $M > 0$ ，合力矩的方向沿 $Oz$ 轴正向；若 $M < 0$ ，合力矩的方向则沿 $Oz$ 轴负向.

在国际单位制中,力矩的单位名称是牛顿米,符号为  $N \cdot m$ . 力矩的量纲为  $ML^{2}T^{-2}$ .

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 参见附录一中矢量的矢积式(10).</span></small>

上面我们仅讨论了作用于刚体的外力的力矩,而实际上,刚体内各质点间还有内力作用,在讨论刚体的定轴转动时,这些内力的力矩要不要计算呢?

在图 4-13 中, 设刚体由 n 个质点组成, 其中第 1 个质点和第 2 个质点间相互作用力在与转轴 Oz 垂直的平面内的分力各为  $F_{12}^{\prime}$  和  $F_{21}^{\prime}$ , 它们大小相等、方向相反, 且在同一直线上, 即  $F_{12}^{\prime} = -F_{21}^{\prime}$ . 如取刚体为一系统, 那么这两个力属系统内力. 从图 4-13 中可以看出,  $r_{1}\sin\theta_{1}=r_{2}\sin\theta_{2}=d$ . 这两个力对转轴 Oz 的合内力矩为

$$
M = M _ {2 1} - M _ {1 2} = F _ {2 1} ^ {\prime} r _ {2} \sin \theta_ {2} - F _ {1 2} ^ {\prime} r _ {1} \sin \theta_ {1} = 0
$$

上述结果表明,沿同一作用线的大小相等、方向相反的两个质点间的相互作用力对转轴的合力矩为零.

由于刚体内质点间相互作用的内力总是成对出现的,并遵守牛顿第三定律,故刚体内各质点间的作用力对转轴的合内力矩亦应为零,即

$$
M = \sum M _ {i j} = 0
$$

![](images/page_129_image_8.webp)

<details>
<summary>text_image</summary>

z
F₂
θ₂
r₂
r₁
r₃
O
θ₃
F₃
θ₁
F₁
</details>

图4-12 几个力作用在绕定轴转动刚体上的合力矩

![](images/page_129_image_10.webp)

<details>
<summary>text_image</summary>

z
1
θ₁
d
r₁
F₁₂
F₂₁
θ₂
O
r₂
2
</details>

图 4-13 内力对转轴的力矩

## 例1

中国长江三峡大坝是世界上最大的水利工程,其总装机容量22 500 MW,坝体挡水前

沿总长 2335 m, 坝体总高 185 m, 正常蓄水高度 175 m. 假设水面与三峡大坝表面垂直①, 如图 4-14(a) 所示, 求正常蓄水时, 水作用在大坝上的力, 以及这个力对通过大坝基点 Q 且与 x 轴平行的轴的力矩.

解 如图 4-14(b) 所示, 设水深为 h、坝长为 L, 在坝面上取一面积元  $dA = Ldy$ . 若在此面积元上的压强为 p, 则作用在此面积元上的力为

$$
\mathrm{d} F = p \mathrm{d} A = p L \mathrm{d} y \tag {1}
$$

![](images/page_129_image_17.webp)

<details>
<summary>natural_image</summary>

Aerial black-and-white photo of a long, narrow road or embankment extending into a valley with no visible text or symbols.
</details>

长江三峡大坝

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 实际大坝的迎水面并非平面,一般为凸面.请思考若为凸面,下述计算是否要作大的改动?</span></small>

![](images/page_130_image_2.webp)

<details>
<summary>text_image</summary>

y
x
O
Q
</details>

(a)

![](images/page_130_image_4.webp)

<details>
<summary>text_image</summary>

y
h
y
O
L
x
dA
dy
</details>

(b)

![](images/page_130_image_6.webp)

<details>
<summary>text_image</summary>

dF
h
dy
y
Q
</details>

(c)

图 4-14

$\mathrm{d}F$ 的方向与坝面(即 $Oxy$ 平面)垂直.如果大气压为 $p_0$ ，则有

$$
p = p _ {0} + \rho g (h - y)
$$

式中  $\rho$  为水的密度. 把上式代入式(1), 有

$$
\mathrm{d} F = p _ {0} L \mathrm{d} y + \rho g (h - y) L \mathrm{d} y \tag {2}
$$

由于作用在坝面上力的方向均相同,所以垂直作用在大坝坝面上的合力为

$$
F = \int_ {0} ^ {h} p _ {0} L \mathrm{d} y + \int_ {0} ^ {h} \rho g (h - y) L \mathrm{d} y
$$

得 $F = p_{0}Lh + \frac{1}{2}\rho gLh^{2}$ (3)

式中  $p_{0}=1.01\times10^{5}$  Pa, 代入已知数据, 得

$$
F = (1. 0 1 \times 1 0 ^ {5} \times 2 3 3 5 \times 1 7 5 + \frac {1}{2} \times 1. 0 \times 1 0 ^ {3} \times 9. 8 \times 2 3 3 5 \times 1 7 5 ^ {2}) \mathrm{N} \approx 3. 9 \times 1 0 ^ {1 1} \mathrm{N}
$$

下面我们来计算此作用力对通过大坝基点 $Q$ 且与 $x$ 轴平行的轴的力矩.

如图 4-14(c) 所示, dF 对通过点 Q 的轴的力矩为

$$
\mathrm{d} M = \gamma \mathrm{d} F
$$

把式(2)代入上式,有

$$
\mathrm{d} M = y [ p _ {0} L \mathrm{d} y + \rho g (h - y) L \mathrm{d} y ]
$$

由于水作用在大坝上各处的力矩都是顺时针方向,故其合力矩为

$$
M = \int \mathrm{d} M = \int_ {0} ^ {h} p _ {0} L y \mathrm{d} y + \int_ {0} ^ {h} \rho g L (h - y) y \mathrm{d} y
$$

得 $M = \frac{1}{2} p_0Lh^2 +\frac{1}{6} g\rho Lh^3$

代入已知数据, 得  $M=2.41\times10^{13}\ N\cdot m$ .

如遇特大洪水袭击,为保证大坝安全,你认为用什么措施可减小大坝所受的力矩?

## 二、转动定律

如图 4-15 所示, 刚体可看成由 n 个质点组成, 此刚体绕固定轴 Oz 转动. 在

刚体上取质点 $i$，其质量为 $\Delta m_{i}$，它绕 $Oz$ 轴作半径为 $r_{i}$ 的圆周运动。设质点 $i$ 受两个力作用，一个是外力 $F_{i}$，另一个是刚体中其他质点作用的内力 $F_{i}^{\prime}$，并设外力 $F_{i}$ 和内力 $F_{i}^{\prime}$ 均在与 $Oz$ 轴相垂直的同一平面内。由牛顿第二定律得，质点 $i$ 的运动方程为

$$
\mathbb {F} _ {i} + \mathbb {F} _ {i} ^ {\prime} = \Delta m _ {i} a _ {i}
$$

如以  $F_{it}$  和  $F_{it}'$  分别表示外力  $F_{i}$  和内力  $F_{i}'$  在切向的分力,那么质点 i 的切向运动方程为

![](images/page_131_image_7.webp)

<details>
<summary>text_image</summary>

z
F_i
F'_i
Δm_i
O
r_i
</details>

图4-15 转动定律

$$
F _ {i t} + F _ {i t} ^ {\prime} = \Delta m _ {i} a _ {i t}
$$

$a_{it}$ 为质点 $i$ 的切向加速度.由式(4-4)知切向加速度与角加速度 $\alpha$ 之间的关系为 $a_{t} = r\alpha .$ 所以上式可写为

$$
F _ {i t} + F _ {i t} ^ {\prime} = \Delta m _ {i} r _ {i} \alpha
$$

上式两边各乘以 $r_i$ ，得

$$
F _ {i t} r _ {i} + F _ {i t} ^ {\prime} r _ {i} = \Delta m _ {i} r _ {i} ^ {2} \alpha \tag {4-8}
$$

式中 $F_{it}r_i$ 和 $F_{it}'r_i$ 分别是外力 $F_{i}$ 和内力 $F_{i}'$ 切向分力的力矩.考虑到外力和内力在法向的分力 $F_{in}$ 和 $F_{in}'$ 均通过转轴 $Oz$, 所以其力矩为零.故上式左边也可理解为作用在质点 $i$ 上的外力矩与内力矩之和.

若遍及所有质点,由式(4-8)可得

$$
\sum F _ {i t} r _ {i} + \sum F _ {i t} ^ {\prime} r _ {i} = \sum \left(\Delta m _ {i} r _ {i} ^ {2}\right) \alpha
$$

由本节一的讨论知道,刚体内各质点间的内力对转轴的合内力矩为零,即
 $\sum F_{it}^{\prime}r_{i}=0.$  故上式为

$$
\sum F _ {i t} r _ {i} = \sum \left(\Delta m _ {i} r _ {i} ^ {2}\right) \alpha
$$

而 $\sum F_{it}r_i$ 则为刚体内所有质点所受的外力对转轴的力矩的代数和，即合外力矩，用 $M$ 表示，有 $M = \sum F_{it}r_i$。这样上式为

$$
M = \sum \left(\Delta m _ {i} r _ {i} ^ {2}\right) \alpha
$$

式中的  $\sum\Delta m_{i}r_{i}^{2}$  只与刚体的形状、质量分布以及转轴的位置有关,也就是说,它只与绕定轴转动的刚体本身的性质和转轴的位置有关,叫做转动惯量.对于绕定轴转动的刚体,它为一常量,以 J 表示,即

$$
J = \sum (\Delta m _ {i} r _ {i} ^ {2}) \tag {4-9}
$$

这样,就有

$$
M = J \alpha \quad \text {或} \quad \alpha = \frac {M}{J} \tag {4-10}
$$

式(4-10)表明,刚体绕定轴转动时,刚体的角加速度与它所受的合外力矩成正比,与刚体的转动惯量成反比,这个关系叫做定轴转动时刚体的转动定律,简称转动定律.如同牛顿第二定律是解决质点运动问题的基本定律一样,转动定律是解决刚体定轴转动问题的基本定律.

## 三、转动惯量

把式(4-10)与描述质点运动的牛顿第二定律的数学表达式相对比可以看出,它们的形式很相似:外力矩 M 和外力 F 相对应,角加速度  $\alpha$  与加速度 a 相对应,转动惯量 J 与质量 m 相对应.转动惯量的物理意义也可以这样理解:当以相同的力矩分别作用于两个绕定轴转动的不同刚体时,它们所获得的角加速度一般是不一样的.转动惯量大的刚体所获得的角加速度小,即角速度改变得慢,也就是保持原有转动状态的惯性大;反之,转动惯量小的刚体所获得的角加速度大,即角速度改变得快,也就是保持原有转动状态的惯性小.因此我们说,转动惯量是描述刚体在转动中的惯性大小的物理量.

由 $J = \sum (\Delta m_{i}r_{i}^{2})$ 可以看出，转动惯量 $J$ 等于刚体上各质点的质量与各质点到转轴的距离二次方的乘积之和.由于刚体上的质点是连续分布的，则其转动惯量可以用积分进行计算，即

$$
J = \int r ^ {2} \mathrm{d} m \tag {4-11}
$$

在国际单位制中,转动惯量的单位名称为千克二次方米,符号为  $kg \cdot m^{2}$ .转动惯量的量纲为  $ML^{2}$ .

必须指出,只有几何形状简单、质量连续且均匀分布的刚体,才能用积分的方法算出它们的转动惯量.对于任意刚体的转动惯量,通常是用实验的方法测定出来的.表4-2给出了几种刚体的转动惯量.

如以 $\rho$ 代表刚体的体密度, $\mathrm{d}V$ 为质量元 $\mathrm{dm}$ 的体积元, 于是转动惯量可写成 $J = \int_{V} \rho r^{2} \mathrm{~d} V$. 刚体的转动惯量与以下三个因素有关: ① 与刚体的体密度 $\rho$ 有关; ② 与刚体的几何形状 (及体密度 $\rho$ 的分布) 有关; ③ 与转轴的位置有关.

表 4-2 几种刚体的转动惯量

<table><tr><td><img src="images/page_133_table_image_3_1.jpg"/></td><td><img src="images/page_133_table_image_3_2.jpg"/></td><td><img src="images/page_133_table_image_3_3.jpg"/></td></tr><tr><td>细棒(转动轴通过中心与棒垂直) $J = \frac{ml^2}{12}$ (a)</td><td>圆柱体(转动轴沿几何轴) $J = \frac{mR^2}{2}$ (b)</td><td>薄圆环(转动轴沿几何轴) $J = mR^2$ (c)</td></tr><tr><td><img src="images/page_133_table_image_3_4.jpg"/></td><td><img src="images/page_133_table_image_3_5.jpg"/></td><td><img src="images/page_133_table_image_3_6.jpg"/></td></tr><tr><td>球体(转动轴沿球的任一直径) $J = \frac{2mR^2}{5}$ (d)</td><td>圆筒(转动轴沿几何轴) $J = \frac{m}{2}(R_1^2 + R_2^2)$ (e)</td><td>细棒(转动轴通过棒的一端与棒垂直) $J = \frac{ml^2}{3}$ (f)</td></tr></table>

## 四、平行轴定理

如图 4-16 所示, 设通过刚体质心的轴线为 $z_{C}$ 轴, 刚体相对这个轴线的转动惯量为 $J_{C}$. 如果另一轴线 $z$ 与通过质心的轴线 $z_{C}$ 相平行, 可以证明, 刚体对 $z$ 轴的转动惯量为

$$
J = J _ {c} + m d ^ {2} \tag {4-12}
$$

式中 $m$ 为刚体的质量, $d$ 为两平行轴之间的距离. 上述关系叫做转动惯量的平行轴定理. 由式(4-12)可以看出, 刚体对通过质心轴线的转动惯量最小, 而对任何与质心轴线相平行的轴线的转动惯量 $J$ 都大于$J_{c}$ ，即  $J > J_{c}$ 。平行轴定理不仅有助于计算转动惯量，而且对研究刚体的滚动也是很有帮助的。

![](images/page_133_image_8.webp)

<details>
<summary>text_image</summary>

zC
d
z
C
</details>

图 4-16 平行轴定理

## 例2

![](images/page_134_image_4.webp)

有一质量为 $m$ 、长为 $l$ 的均匀细长棒，求通过棒中心并与棒垂直的轴的转动惯量.

解 设细棒的线密度为  $\lambda$ ，如图 4-17 所示，取一距离转轴  $OO'$  为 r 的质量元 dm =  $\lambda dr$ ，由式(4-11)可得

$$
J = \int r ^ {2} \mathrm{d} m = \int \lambda r ^ {2} \mathrm{d} r
$$

由于转轴通过棒的中心,有

$$
J _ {c} = 2 \lambda \int_ {0} ^ {l / 2} r ^ {2} \mathrm{d} r = \frac {1}{1 2} \lambda l ^ {3} = \frac {m l ^ {2}}{1 2}
$$

利用平行轴定理,我们可以求得对通过细棒端点且与棒垂直的轴线  $AA'$  的转动惯量为

![](images/page_134_image_11.webp)

<details>
<summary>text_image</summary>

O
dm
r
dr
A
O'
A'
</details>

图4-17

$$
J = J _ {c} + m d ^ {2} = \frac {1}{1 2} m l ^ {2} + m \left(\frac {l}{2}\right) ^ {2} = \frac {1}{3} m l ^ {2}
$$

## 例3

![](images/page_134_image_15.webp)

如图4-18所示,质量为 $m_{A}$ 的物体A静止在光滑水平面上,它和一质量不计的绳索相

连接,此绳索跨过一半径为 R、质量为  $m_{c}$  的圆柱形滑轮 C, 并系在另一质量为  $m_{B}$  的物体 B 上, B 竖直悬挂. 圆柱形滑轮可绕其几何中心轴转动. 当滑轮转动时, 它与绳索间没有滑动, 且滑轮与轴承间的摩擦力可略去不计. 问: (1) 这两物体的线加速度为多少? 水平和竖直两段绳索的张力各为多少? (2) 物体 B 从静止下落距离 y 时, 其速率为多少?

解 （1）在第 2-4 节的例 1 中, 曾假设滑轮的质量略去不计, 然而, 在很多实际问题中, 滑轮的质量是不能忽略的. 在计及滑轮的

![](images/page_134_image_19.webp)

<details>
<summary>text_image</summary>

A
m_A
F_{T1}
C
m_C
P_C
F'_{T1}
F_{T2}
F_N
m_A
F_{T1}
B
m_B
F'_{T2}
m_B
P_A
P_B
</details>

图4-18

质量时, 就应考虑它的转动. 物体 A 和 B 是作平动, 它们加速度 a 的大小取决于每个物体所受的合力. 滑轮 C 作转动, 它的角加速度  $\alpha$  取决于作用在它上面的合外力矩. 首先将三个物体隔离出来, 并作如图 4-18 所示的示力图. 张力  $F_{T1}$  和  $F_{T2}$  的大小是不能假定相等的, 但  $F_{T2} = F_{T2}'$ ,  $F_{T1} = F_{T1}'$ .

应用牛顿第二定律,并考虑到绳索不伸长,故对 A、B 两物体,得

$$
F _ {\mathrm{T} 1} = m _ {\mathrm{A}} a \tag {1}
$$

$$
m _ {\mathrm{B}} g - F _ {\mathrm{T2}} = m _ {\mathrm{B}} a \tag {2}
$$

滑轮 C 受到重力  $P_{c}$ 、张力  $F_{T1}^{\prime}$  和  $F_{T2}$  以及轴对它的力  $F_{c}$  等的作用。由于  $P_{c}$  及  $F_{c}$  通过滑轮的中心轴，所以仅有张力  $F_{T1}^{\prime}$  和  $F_{T2}$  对它有力矩作用。因为  $F_{T1}^{\prime}=F_{T1}$ ，由转动定律有

$$
R F _ {\mathrm{T2}} - R F _ {\mathrm{T1}} = J \alpha \tag {3}
$$

滑轮 C 以其中心为轴的转动惯量是 $J = \frac{1}{2} m_{\mathrm{c}} R^{2}$. 因为绳索在滑轮上无滑动, 故在滑轮边缘上一点的切向加速度与绳索和物体的加速度大小相等, 它与滑轮转动的角加速度的关系为 $a = R\alpha$. 把上述各量代入式 (3), 有

$$
F _ {\mathrm{T2}} - F _ {\mathrm{T1}} = \frac {1}{2} m _ {\mathrm{c}} a \tag {4}
$$

解式(1)、式(2)和式(4)，得

$$
a = \frac {m _ {\mathrm{B}} g}{m _ {\mathrm{A}} + m _ {\mathrm{B}} + \frac {1}{2} m _ {\mathrm{C}}}
$$

$$
F _ {\mathrm{T1}} = \frac {m _ {\mathrm{A}} m _ {\mathrm{B}} g}{m _ {\mathrm{A}} + m _ {\mathrm{B}} + \frac {1}{2} m _ {\mathrm{C}}}
$$

$$
F _ {\mathrm{T2}} = \frac {\left(m _ {\mathrm{A}} + \frac {1}{2} m _ {\mathrm{C}}\right) m _ {\mathrm{B}} g}{m _ {\mathrm{A}} + m _ {\mathrm{B}} + \frac {1}{2} m _ {\mathrm{C}}}
$$

在上述方程中,如令  $m_{c}=0$ ,或滑轮的质量较之物体 A 和 B 的质量很小,即  $m_{c}$  可以略去不计时,就可得

$$
F _ {\mathrm{T1}} = F _ {\mathrm{T2}} = \frac {m _ {\mathrm{A}} m _ {\mathrm{B}}}{m _ {\mathrm{A}} + m _ {\mathrm{B}}} g \tag {5}
$$

若略去滑轮的质量,利用与第二章第2-4节例1相类似的解法,可以得到与上式相似的结果.

(2) 因为物体 B 由静止出发作匀加速直线运动, 所以它下落距离 y 时的速率为

$$
v = \sqrt {2 a y} = \sqrt {\frac {2 m _ {\mathrm{B}} g y}{m _ {\mathrm{A}} + m _ {\mathrm{B}} + \frac {1}{2} m _ {\mathrm{C}}}}
$$

例4

![](images/page_135_image_17.webp)

如图 4-19 所示, 一长为 l、质量为 m 的匀质细杆竖直放置, 其下端与一固定铰链 O 相接, 并可绕其转动. 由于此竖直放置的细杆处于非稳定平衡状态, 当其受到微小扰动时, 细杆将在重力作用下由静止开始绕铰链 O 转动. 试计算细杆转到与竖直线成  $\theta$  角时的角加速度和角速度.

解 细杆受到两个力作用,一个是重力 P,另一个是铰链对细杆的约束力  $F_{N}$ , 而且  $F_{N}$

始终是通过转轴 O 的, 其力矩为零. 由于细杆是匀质的, 所以重力 P 可视为作用于杆的质心 C. 细杆绕转轴 O 转动, 当细杆与竖直线成  $\theta$  角时, 重力 P 对转轴 O 的重力矩为  $\frac{1}{2} m g l \sin \theta$ . 故由转动定律, 有

$$
\frac {1}{2} m g l \sin \theta = J \alpha
$$

式中细杆绕转轴 O 的转动惯量  $J=\frac{1}{3}ml^{2}$ . 于是细杆转到与竖直线成  $\theta$  角时的角加速度为

$$
\alpha = \frac {3 g}{2 l} \sin \theta
$$

由角加速度定义,有

$$
\frac {\mathrm{d} \omega}{\mathrm{d} t} = \frac {3 g}{2 l} \sin \theta
$$

进行如下变换

$$
\frac {\mathrm{d} \omega}{\mathrm{d} \theta} \frac {\mathrm{d} \theta}{\mathrm{d} t} = \frac {3 g}{2 l} \sin \theta
$$

由于  $\omega = d\theta/dt$ ，上式为

$$
\omega \mathrm{d} \omega = \frac {3 g}{2 l} \sin \theta \mathrm{d} \theta
$$

对上式积分,并利用初始条件:t=0时, $\theta_{0}=0,\omega_{0}=0$ ,得

$$
\int_ {0} ^ {\omega} \omega \mathrm{d} \omega = \frac {3 g}{2 l} \int_ {0} ^ {\theta} \sin \theta \mathrm{d} \theta
$$

积分后化简,细杆转到与竖直线成  $\theta$  角时的角速度为

$$
\omega = \sqrt {\frac {3 g}{l} (1 - \cos \theta)}
$$

![](images/page_136_image_17.webp)

<details>
<summary>text_image</summary>

l/2
l
C
θ
O
C
P
</details>

图4-19

\*例 5

![](images/page_136_image_20.webp)

设有一个圆盘形的飞轮, 其质量为 $m = 10.0 \mathrm{~kg}$, 半径为 $r = 0.20 \mathrm{~m}$. 飞轮可绕通过盘心且垂直盘面的轴转动. 由于制造上的原因, 飞轮的质心不在转轴上, 质心距转轴的距离为 $d = 0.001 \mathrm{~m}$. 设飞轮在恒外力矩 $M = 5.0 \mathrm{~N} \cdot \mathrm{m}$ 的作用下由静止开始转动, 经 $t = 10.0 \mathrm{~s}$ 后撤去外力矩, 飞轮作匀速转动. 求由于飞轮的质心偏离转轴而引起的对转轴的力.

解 因飞轮的质心距转轴的距离远小于飞轮的半径, 即 $d \ll r$, 故飞轮绕转轴的转动惯量仍可视为 $J = \frac{1}{2} m r^2$. 由转动定律可得

$$
M = J \alpha = \frac {1}{2} m r ^ {2} \alpha \tag {1}
$$

由于在 $0 < t \leqslant 10$ s 的时间间隔内，飞轮在恒外力矩 $M$ 作用下作匀角加速转动，且考虑到在 $t = 0$ 时，$\omega_0 = 0$，所以有

$$
\omega = \alpha t \tag {2}
$$

将式(1)代入式(2)，有

$$
\omega = \frac {2 M t}{m r ^ {2}}
$$

将已知数据代入,可得飞轮作匀速转动时的角速度为

$$
\omega = \frac {2 \times 5 . 0 \times 1 0 . 0}{1 0 . 0 \times 0 . 2 0 ^ {2}} \mathrm{rad} \cdot \mathrm{s} ^ {- 1} = 2 5 0 \mathrm{rad} \cdot \mathrm{s} ^ {- 1}
$$

质心也随飞轮一道以  $\omega=250\ rad\cdot s^{-1}$  的角速度绕转轴作圆周运动, 其向心加速度为  $a_{C}=v_{C}^{2}/d=d\omega^{2}$ . 由质心运动定理知, 作用在质心上的力为

$$
F _ {c} = m a _ {c} = m d \omega^ {2}
$$

力  $F_{c}$  的方向是指向转轴的. 把已知数据代入, 得

$$
F _ {c} = 1 0. 0 \times 0. 0 0 1 \times 2 5 0 ^ {2} \mathrm{N} = 6 2 5 \mathrm{N}
$$

所以,由于飞轮偏心而作用于转轴的力 $F_{c}^{\prime}$ 为625N.因为飞轮在转动过程中,质心绕转轴作圆周运动,故 $F_{c}^{\prime}$ 的方向也随时间作周期性变化.在工业生产中,飞轮的偏心常常会引起机器的振动,从而影响加工的精度和使用寿命,为此,常常要花许多时间把飞轮的质心调整到转轴上,以达到所谓“静平衡”.然而在有些工业生产中,又常利用飞轮偏心而引起的振动,如振动打夯机、振动筛和振动泵等.

## 4-3 角动量 角动量守恒定律

在第三章中,我们研究了力对改变质点运动状态所起的作用.我们曾从力对时间的累积作用出发,引出动量定理,从而得到动量守恒定律;还从力对空间的累积作用出发,引出动能定理,从而得到机械能守恒定律和能量守恒定律.对于刚体,上一节我们讨论了在外力矩作用下刚体绕定轴转动的转动定律,同样,力矩作用于刚体总是在一定的时间和空间里进行的.为此,这一节将讨论力矩对时间的累积作用,得出角动量定理和角动量守恒定律.下一节讨论力矩对空间的累积作用,得出刚体的转动动能定理.

## 一、质点的角动量定理和角动量守恒定律

## 1. 质点的角动量

如图 4-20 所示, 设有一个质量为 m 的质点位于直角坐标系中点 A, 该点相对原点 $O$ 的位矢为 $\pmb{r}$, 并具有速度 $\pmb{v}$ (即动量为 $\pmb{p} = m\pmb{v}$). 我们定义, 质点 $m$ 对原点 $O$ 的角动量为

![](images/page_138_image_3.webp)

<details>
<summary>text_image</summary>

z
L
v
θ
A
m
r
O
y
x
L
v
θ
r
</details>

图4-20 质点的角动量

$$
L = r \times p = r \times m v \tag {4-13}
$$

质点的角动量 L 是一个矢量, 它的方向垂直于 r 和 v (或 p) 构成的平面, 并遵守右手螺旋定则: 右手拇指伸直, 当四指由 r 经小于  $180^{\circ}$  的角  $\theta$  转向 v (或 p) 时, 拇指的指向就是 L 的方向. 至于质点角动量 L 的值, 由矢量的矢积运算法则知

$$
L = r m v \sin \theta \tag {4-14}
$$

式中  $\theta$  为 r 与 v（或 p）之间的夹角.

应当指出,质点的角动量是与位矢 r 和动量 p 有关的,也就是与参考点 O 的选择有关.因此在讲述质点的角动量时,必须指明是对哪一点的角动量.

若质点在半径为 $r$ 的圆周上运动时, 以圆心 $O$ 为参考点, 那么 $r$ 与 $\pmb{v}$ (或 $\pmb{p}$) 总是相垂直的. 于是质点对圆心 $O$ 的角动量 $\pmb{L}$ 的大小为

$$
L = r m v = m r ^ {2} \omega \tag {4-15}
$$

## 2. 质点的角动量定理

设质量为 m 的质点, 在合力 F 作用下, 其运动方程为

$$
\boldsymbol {F} = \frac {\mathrm{d} (m \boldsymbol {v})}{\mathrm{d} t}
$$

由于质点对参考点 $O$ 的位矢为 $\pmb{r}$, 故以 $\pmb{r}$ 叉乘上式两边, 有

$$
\boldsymbol {r} \times \boldsymbol {F} = \boldsymbol {r} \times \frac {\mathrm{d}}{\mathrm{d} t} (m \boldsymbol {v}) \tag {4-16}
$$

考虑到 $\frac{\mathrm{d}}{\mathrm{d}t} (\boldsymbol {r}\times m\boldsymbol {v}) = \boldsymbol {r}\times \frac{\mathrm{d}}{\mathrm{d}t} (m\boldsymbol {v}) + \frac{\mathrm{d}\boldsymbol{r}}{\mathrm{d}t}\times m\boldsymbol{v}$

而且

$$
\frac {\mathrm{d} r}{\mathrm{d} t} \times v = v \times v = 0
$$

故式(4-16)可写成

$$
r \times F = \frac {\mathrm{d}}{\mathrm{d} t} (  r \times m v  )
$$

比照式(4-7)的情形,式中  $r \times F$  称为合力 F 对参考点 O 的合力矩 M.于是上式为

$$
M = \frac {\mathrm{d}}{\mathrm{d} t} (r \times m v) = \frac {\mathrm{d} L}{\mathrm{d} t} \tag {4-17}
$$

上式表明,作用于质点的合力对参考点 O 的力矩,等于质点对该点的角动量随时间的变化率.这与牛顿第二定律  $F=\frac{dp}{dt}$  在形式上是相似的,只是用 M 代替了 F,用 L 代替了 p.

上式还可写成  $M dt = dL$ , M dt 为力矩 M 与作用时间 dt 的乘积, 叫做冲量矩. 取积分有

$$
\int_ {t _ {1}} ^ {t _ {2}} M \mathrm{d} t = L _ {2} - L _ {1} \tag {4-18}
$$

式中 $L_{1}$ 和 $L_{2}$ 分别为质点在时刻 $t_1$ 和 $t_2$ 对参考点 $O$ 的角动量，$\int_{t_1}^{t_2} M \, dt$ 为质点在时间间隔 $t_2 - t_1$ 内所受的冲量矩。因此，上式的物理意义是:对同一参考点 $O$，质点所受的冲量矩等于质点角动量的增量。这就是质点的角动量定理。

## 3. 质点的角动量守恒定律

由式(4-18)可以看出,若质点所受合力矩为零,即 M=0,则有

$$
L = r \times m v = \text {常矢量} \tag {4-19}
$$

上式表明,当质点所受对参考点 O 的合力矩为零时,质点对该参考点 O 的角动量为一常矢量.这就是质点的角动量守恒定律.

应当注意,质点的角动量守恒的条件是合力矩 M=0.这可能有两种情况:一种是合力 F=0;另一种是合力 F 虽不为零,但合力 F 通过参考点 O,致使合力矩为零.质点作匀速圆周运动就是这种例子,此时,作用于质点的合力是指向圆心的所谓有心力①,故其力矩为零,所以质点作匀速圆周运动时,它对圆心的角动量是守恒的.不仅如此,只要作用于质点的力是有心力,有心力对力心的力矩总是零,所以,在有心力作用下质点对力心的角动量都是守恒的.太阳系中行星的轨道为椭圆,太阳位于两焦点之一,太阳作用于行星的引力是指向太阳的有心力,因此如以太阳为参考点 O,则行星的角动量是守恒的①.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 如果质点在运动过程中所受的力, 总是指向某一给定点, 那么这种力就称为有心力, 而该点就叫做力心. 显然质点作圆周运动时所受的向心力, 就可称为有心力.</span></small>

在国际单位制中,角动量的单位名称为千克二次方米每秒,符号为  $kg \cdot m^{2} \cdot s^{-1}$ . 角动量的量纲为  $ML^{2}T^{-1}$ .

## 例1

![](images/page_140_image_5.webp)

如图4-21所示，一半径为 $R$ 的光滑圆环置于竖直平面内。一质量为 $m$ 的小球穿在圆环上，并可在圆环上滑动。小球开始时静止于圆环上的点 $A$（该点在通过环心 $O$ 的水平线上），然后从点 $A$ 开始下滑。设小球与圆环间的摩擦略去不计。求小球滑到点 $B$ 时对环心 $O$ 的角动量和角速度。

![](images/page_140_image_7.webp)

<details>
<summary>text_image</summary>

O
θ
R
A
B
</details>

(a)

![](images/page_140_image_9.webp)

<details>
<summary>text_image</summary>

O
θ
R'
FN
B
ω
v
P
</details>

(b)

图4-21

解 小球受支持力  $F_{N}$  和重力 P 的作用. 支持力  $F_{N}$  为指向环心 O 的有心力, 其对点 O 的力矩为零, 故小球所受的力矩仅为重力矩, 其大小为

$$
M = m g R \cos \theta
$$

由右手螺旋定则可确定,重力矩的方向垂直纸面向里.此外,小球从A向B滑动的过程中,角动量的大小是随时间改变的,但其方向总是垂直纸面向里.因此,由式(4-17),有

$$
m g R \cos \theta = \frac {\mathrm{d} L}{\mathrm{d} t}
$$

$$
\mathrm{d} L = m g R \cos \theta \mathrm{d} t \tag {1}
$$

考虑到  $\omega=d\theta/dt$  及  $L=Rmv=mR^{2}\omega$ ，有

$$
\mathrm{d} t = \frac {m R ^ {2}}{L} \mathrm{d} \theta \tag {2}
$$

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 参见本章问题 4-10, 关于开普勒第二定律的论证.</span></small>

将式(2)代入式(1)，得

$$
L \mathrm{d} L = m ^ {2} g R ^ {3} \cos \theta \mathrm{d} \theta
$$

由题设条件,有 t=0 时, $\theta_{0}=0,L_{0}=0$ .故上式的积分为

$$
\int_ {0} ^ {L} L \mathrm{d} L = m ^ {2} g R ^ {3} \int_ {0} ^ {\theta} \cos \theta \mathrm{d} \theta
$$

得 $L = mR^{3 / 2}(2g\sin \theta)^{1 / 2}$ (3)

将 $L = mR^{2}\omega$

代入式(3)又可得

$$
\omega = \left(\frac {2 g}{R} \sin \theta\right) ^ {1 / 2} \tag {4}
$$

应当指出,这道题也可以用质点的功能原理先求解出速度,再求出角速度,并根据角动量的定义再求出 L 的值.你不妨一试.

## \*例2

![](images/page_141_image_12.webp)

如图4-22所示，一质量为 $m = 1.20 \times 10^{4} \mathrm{~kg}$ 的登月飞船，在离月球表面高度 $h = 100 \mathrm{~km}$ 处

绕月球作圆周运动.飞船采用如下登月方式:当飞船位于图中点A时,它向外侧(即沿月球中心O到点A的位矢方向)短时间喷射出粒子流,使飞船与月球相切地到达点B,且OA与OB垂直.飞船所喷出的粒子流相对飞船的速度为 $u=1.00\times10^{4}\ m\cdot s^{-1}$ .已知月球的半径为R=1740km;在飞船登月过程中,月球的重力加速度可视为常量 $g_{M}=1.62\ m\cdot s^{-2}$ .试问登月飞船在登月过程中所需消耗燃料的质量 $\Delta m$ 是多少?

解 如图所示,飞船在点 A 的速度为  $v_{0}$ , 由万有引力定律和牛顿运动定律,有

![](images/page_141_image_16.webp)

<details>
<summary>text_image</summary>

v_B
B
R
O
h
Δv
v_A
v_0
u
A
</details>

图4-22

$$
G \frac {m _ {\mathrm{M}} m}{(R + h) ^ {2}} = m \frac {v _ {0} ^ {2}}{R + h}
$$

式中  $m_{M}$  为月球的质量. 又月球表面附近的重力加速度为

$$
g _ {\mathrm{M}} = G \frac {m _ {\mathrm{M}}}{R ^ {2}}
$$

由上两式可得

$$
v _ {0} ^ {2} = \left(\frac {R ^ {2} g _ {\mathrm{M}}}{R + h}\right)
$$

代入已知数据,有

$$
v _ {0} = \left[ \frac {(1 7 4 0 \times 1 0 ^ {3}) ^ {2} \times 1 . 6 2}{1 7 4 0 \times 1 0 ^ {3} + 1 0 0 \times 1 0 ^ {3}} \right] ^ {1 / 2} \mathrm{m} \cdot \mathrm{s} ^ {- 1} = 1 6 3 3 \mathrm{m} \cdot \mathrm{s} ^ {- 1} \tag {1}
$$

当飞船在点 A 以相对速度 u 向外侧喷出粒子流的短时间里, 飞船的质量减少了  $\Delta m$  而为  $m'$ , 并获得速度的增量  $\Delta v$ , 其方向与 u 相反, 且使飞船的速度变为  $v_{A}$ , 其大小为

$$
v _ {A} = \left(v _ {0} ^ {2} + \Delta v ^ {2}\right) ^ {1 / 2} \tag {2}
$$

在飞船即将喷出粒子流时,其质量由  $m'$  和  $\Delta m$  两部分组成,其中的  $m'$  由点 A 到点 B 的过程中只受有心力作用.故由角动量守恒定律,有

$$
m ^ {\prime} v _ {0} (R + h) = m ^ {\prime} v _ {B} R
$$

代入已知数据,得

$$
v _ {B} = \frac {R + h}{R} v _ {0} = 1 7 2 7 \mathrm{m} \cdot \mathrm{s} ^ {- 1} \tag {3}
$$

飞船在点 A 喷出粒子流后, 在到达月球表面的过程中, 飞船和月球系统的机械能是守恒的, 故得

$$
\frac {1}{2} m ^ {\prime} v _ {A} ^ {2} - G \frac {m _ {\mathrm{M}} m ^ {\prime}}{R + h} = \frac {1}{2} m ^ {\prime} v _ {B} ^ {2} - G \frac {m _ {\mathrm{M}} m ^ {\prime}}{R}
$$

即有 $v_{A}^{2} = v_{B}^{2} + 2G\frac{m_{\mathrm{M}}}{R + h} -2G\frac{m_{\mathrm{M}}}{R}$

式中引力常量 G 取  $6.67 \times 10^{-11} \, N \cdot m^{2} \cdot kg^{-2}$ ，月球质量  $m_{M}$  取  $7.35 \times 10^{22} \, kg$ ，并将已知量值代入上式，得

$$
v _ {A} = 1 6 3 6 \mathrm{m} \cdot \mathrm{s} ^ {- 1} \tag {4}
$$

将式(1) $v_{0}$ 的值和式(4) $v_{A}$ 的值,代入式(2)可得

$$
\Delta v = (v _ {A} ^ {2} - v _ {0} ^ {2}) ^ {1 / 2} \approx 1 0 0 \mathrm{m} \cdot \mathrm{s} ^ {- 1}
$$

若在飞船喷出粒子流的短时间内,不计月球的引力作用,则可认为飞船在喷出粒子流过程中动量是守恒的.于是,由式(3-6)有

$$
(\Delta m) u = m \Delta v
$$

可得 $\Delta m = \frac{m\Delta v}{u}$

代人已知数据,即得登月飞船从轨道上登上月球所需消耗燃料的质量为

$$
\Delta m = \frac {1 . 2 0 \times 1 0 ^ {4} \times 1 0 0}{1 . 0 0 \times 1 0 ^ {4}} \mathrm{kg} = 1 2 0 \mathrm{kg}
$$

## 二、刚体定轴转动的角动量定理和角动量守恒定律

## 1. 刚体定轴转动的角动量

如图 4-23 所示, 一刚体以角速度  $\omega$  绕定轴 Oz 转动. 由于刚体绕定轴转动,刚体上每一个质元都以相同的角速度绕轴 $Oz$ 作圆周运动.其中质元 $\Delta m_{i}$ 在轴 $Oz$ 方向的角动量为$\Delta m_{i}v_{i}r_{i} = \Delta m_{i}r_{i}^{2}\omega$ ，于是刚体上所有质元对轴 $Oz$ 的角动量，即刚体在轴 $Oz$ 方向的角动量为

$$
L = \sum_ {i} \Delta m _ {i} r _ {i} ^ {2} \omega = \Big (\sum_ {i} \Delta m _ {i} r _ {i} ^ {2} \Big) \omega
$$

式中  $\sum_{i}\Delta m_{i}r_{i}^{2}$  为刚体绕轴 Oz 的转动惯量 J. 于是刚体对定轴 Oz 的角动量为

$$
L = J \omega \tag {4-20}
$$

![](images/page_143_image_6.webp)

<details>
<summary>text_image</summary>

z
ω
O
r_i
Δm_i
v_i
</details>

图4-23 刚体的角动量

## 2. 刚体定轴转动的角动量定理

从式(4-17)可以知道,作用在质元  $\Delta m_{i}$  上的合力矩  $M_{i}$  应等于质元的角动量随时间的变化率,即

$$
M _ {i} = \frac {\mathrm{d} L _ {i}}{\mathrm{d} t}
$$

而合力矩  $M_{i}$  中含有外力作用在质元  $\Delta m_{i}$  的力矩, 即外力矩  $M_{i}^{ex}$ , 以及刚体内质元间作用力的力矩, 即内力矩  $M_{i}^{in}$ .

对绕定轴 $Oz$ 转动的刚体来说, 刚体内各质元间的内力矩之和应为零, 即 $\sum M_{i}^{\mathrm{in}} = 0$. 故由上式可得, 作用于绕定轴 $Oz$ 转动刚体的合外力对转轴的力矩为

$$
M = M ^ {\mathrm{ex}} = \sum M _ {i} ^ {\mathrm{ex}} = \frac {\mathrm{d}}{\mathrm{d} t} (\sum L _ {i}) = \frac {\mathrm{d}}{\mathrm{d} t} (\sum \Delta m _ {i} r _ {i} ^ {2} \omega)
$$

亦可写成

$$
M = \frac {\mathrm{d} L}{\mathrm{d} t} = \frac {\mathrm{d}}{\mathrm{d} t} (J \omega) \tag {4-21}
$$

上式表明, 刚体绕某定轴转动时, 作用于刚体的合外力矩等于刚体绕此定轴的角动量随时间的变化率. 对照式(4-10)可见, 式(4-21)是转动定律的另一表达方式, 但其意义更加普遍. 即使在绕定轴转动物体的转动惯量 J 因内力作用而发生变化时, 式(4-10)已不适用, 但式(4-21)仍然成立. 这与质点动力学中, 牛顿第二定律的表达式  $F = dp/dt$  较之 F = ma 更普遍是一样的.

设有一转动惯量为 $J$ 的刚体绕定轴转动，在合外力矩 $\pmb{M}$ 的作用下，在时间间隔 $\Delta t = t_2 - t_1$ 内，其角速度由 $\omega_{1}$ 变为 $\omega_{2}$. 由式(4-21)得

$$
\int_ {t _ {1}} ^ {t _ {2}} M \mathrm{d} t = \int_ {L _ {1}} ^ {L _ {2}} \mathrm{d} L = L _ {2} - L _ {1} = J \omega_ {2} - J \omega_ {1} \tag {4-22a}
$$

式中 $\int_{t_1}^{t_2}M\mathrm{d}t$ 叫做力矩对给定轴的冲量矩，又叫做角冲量.

如果物体在转动过程中,其内部各质点相对于转轴的位置发生了变化,那么物体的转动惯量 J 也必然随时间变化.若在  $\Delta t$  时间内,转动惯量由  $J_{1}$  变为  $J_{2}$ ,则式(4-22a)中的  $J\omega_{1}$  应改为  $J_{1}\omega_{1}, J\omega_{2}$  应改为  $J_{2}\omega_{2}$ .下面的关系式仍是成立的,即

$$
\int_ {t _ {1}} ^ {t _ {2}} M \mathrm{d} t = J _ {2} \omega_ {2} - J _ {1} \omega_ {1} \tag {4-22b}
$$

式(4-22)表明,当转轴给定时,作用在物体上的冲量矩等于角动量的增量.这个结论叫做角动量定理,它与质点的角动量定理在形式上很相似.

顺便注意一下,在物理学中,量纲相同的物理量,多数有物理意义上的内在联系,但有的则没有.例如,冲量矩和角动量的量纲相同,而且冲量矩是角动量增量的量度.同理,功和能的量纲相同,而且功是能量增量的量度.上述例子中的物理量在物理意义上都有内在联系.另外,功和力矩的量纲虽然相同,但物理意义不同.对于量纲虽相同,而物理意义不同的物理量,应特别注意它们之间的区别.

## 3. 刚体定轴转动的角动量守恒定律

当作用在质点上的合外力矩等于零时,由质点的角动量定理可以导出质点的角动量守恒定律.同样,当作用在绕定轴转动的刚体上的合外力矩等于零时,由角动量定理也可导出角动量守恒定律.

由式(4-22)可以看出,当合外力矩为零时,可得

$$
J \omega = \text {常量} \tag {4-23}
$$

这就是说,如果物体所受的合外力矩等于零,或者不受外力矩的作用,物体的角动量保持不变.这个结论叫做角动量守恒定律.

许多现象都可以用角动量守恒定律来说明.如在图4-24中,一人坐在能绕竖直轴转动的凳子上(摩擦忽略不计),开始时人平举两臂,两手各握一哑铃,并使人与凳一起以一定的角速度旋转,当人放下两臂使转动惯量变小时,人与凳的转动角速度就会增大.又如芭蕾舞蹈演员跳舞时,先把两臂张开,并绕通过足尖的竖直转轴以角速度 $\omega_{0}$ 旋转,然后迅速把两臂和腿朝身边靠拢,这时由于转动惯量变小,根据角动量守恒定律,角速度必增大,因而旋转更快.跳水运动员常在空中先把手臂和腿蜷缩起来,以减小转动惯量而增大转动角速度,在快到水面时,则又把手、腿伸直,以增大转动惯量而减小转动角速度,并以一定的角度落入水中.

![](images/page_144_image_13.webp)

图 4-24 角动量守恒定律的演示

最后还应再次指出,前面关于角动量守恒定律、动量守恒定律和能量守恒定律,都是在不同的理想化条件(如质点、刚体……)下,用经典的牛顿力学原理“推证”出来的.但它们的使用范围,却远远超出原有条件的限制.它们不仅适用于牛顿力学所研究的宏观、低速(远小于光速)领域,而且通过相应的扩展和修正后也适用于牛顿力学失效的微观、高速(接近光速)领域,即量子力学和相对论领域.这就充分说明,上述三条守恒定律有其时空特征,是近代物理理论的基础,是更为普适的物理定律.

下面简述一点有关空间各向同性与角动量守恒定律的问题.如图4-25所示,在一孤立系统内有相距为r的A、B两个粒子,粒子B固定,粒子A沿着半径为r的圆弧 $\Delta s$ 运动到A'.如果系统内两粒子之间的作用力只是保守力,则系统的势能仅与粒子A和B之间的相对位置有关,而与相对位置的取向无关.所以粒子从A移动到A'后,粒子间的势能没有改变,即 $\Delta E_{p,AB}=0$ .这也就是说,在弧 $\Delta s$ 上的切向力 $F_{t}=0$ ,两粒子之间的作用力沿着它们的连线方向,即通过它们的质心,所以它们的角动量守恒.这样,我们就从空间的各向同性给出了角动量守恒定律.

![](images/page_145_image_5.webp)

<details>
<summary>text_image</summary>

A'
Δs
Ft
A
B
r
</details>

图4-25 空间各向同性

## 例3

![](images/page_145_image_8.webp)

如图 4-26 所示,一根质量很小的长度为 l 的均匀细杆,可绕通过其中心点 O 且与纸平面垂直的轴在竖直平面内转动.当细杆静止于水平位置时,一只小虫以较大速率  $v_{0}$  从高

处竖直落在距点 O 为 l/4 处，并背离点 O 向细杆的端点 A 爬行。设小虫的质量与细杆的质量均为 m。问:欲使细杆以恒定的角速度转动，小虫应以多大速率向细杆端点爬行？

解 小虫落在细杆上,可视完全非弹性碰撞,且碰撞时间极短,重力的冲量矩可略去不计.于是,细杆带着小虫一起以角速度  $\omega$  转动.在碰撞前后,小虫和细杆

![](images/page_145_image_12.webp)

<details>
<summary>text_image</summary>

m
v₀
l/4
O
θ
r
P
A
ω
</details>

图 4-26

系统的角动量守恒,故有

$$
m v _ {0} \frac {l}{4} = \left[ \frac {1}{1 2} m l ^ {2} + m \left(\frac {l}{4}\right) ^ {2} \right] \omega
$$

由上式可得细杆的角速度为

$$
\omega = \frac {1 2 v _ {0}}{7 l} \tag {1}
$$

因细杆对轴 O 的重力矩始终为零, 当小虫爬到距点 O 为 r 的点 P 时, 作用在细杆和小虫系统的外力矩仅为小虫所受的重力矩, 即

$$
M = m g r \cos \theta \tag {2}
$$

由于要求角速度恒定,故从角动量定理可得

$$
M = \frac {\mathrm{d} L}{\mathrm{d} t} = \frac {\mathrm{d}}{\mathrm{d} t} (J \omega) = \omega \frac {\mathrm{d} J}{\mathrm{d} t} \tag {3}
$$

而小虫在点 P 时, 细杆和小虫系统绕轴的转动惯量为

$$
J = \frac {1}{1 2} m l ^ {2} + m r ^ {2}
$$

即得 $\frac{\mathrm{d}J}{\mathrm{d}t} = 2mr\frac{\mathrm{d}r}{\mathrm{d}t}$ (4)

将式(2)和式(4)代入式(3)，有

$$
m g r \cos \theta = 2 m r \omega \frac {\mathrm{d} r}{\mathrm{d} t}
$$

考虑到  $\theta=\omega t$ ，上式为

$$
\frac {\mathrm{d} r}{\mathrm{d} t} = \frac {g}{2 \omega} \cos \omega t = \frac {7 l g}{2 4 v _ {0}} \cos \left(\frac {1 2 v _ {0}}{7 l} t\right)
$$

式中 $\mathrm{dr} / \mathrm{dt}$ 即为保持细杆以恒定角速度 $\omega$ 转动时，小虫必须具有的爬行速率。从上式可以看出，小虫的爬行速率是时间的周期函数，小虫必须不断按上式的规律调整其速率才能既到达端点 $A$ ，又能保持细杆以恒定角速度转动。当然，对小虫来说这是难以做到的，但对用现代微电子技术制造的微型机器人来说却是不难实现的。

## 例4

如图 4-27 所示, 一杂技演员 M 由距水平跷板高为 h 处自由下落到跷板的一端 A, 并把跷板另一端的演员 N 弹了起来. 设跷板是匀质的, 长度为 l, 质量为  $m'$ , 支撑点在板的中部点 C, 跷板可绕点 C 在竖直平面内转动, 演员 M、N 的质量都是 m. 假定演员 M 落在跷板上, 与跷板的碰撞是完全非弹性碰撞. 问演员 N 可弹起多高?

解 为使讨论简化, 把演员视为质点. 演员 M落在板 $A$ 处的速率为 $v_{\mathrm{M}} = (2gh)^{1/2}$, 这个速率也就是演员 $\mathbf{M}$ 与板 $A$ 处刚碰撞时的速率, 此时演员 $\mathbf{N}$ 的速率 $v_{\mathrm{N}} = 0$. 在碰撞后的瞬时, 演员 $\mathbf{M}, \mathbf{N}$ 具有相同的线速率 $u$, 其值为 $u = \frac{l}{2} \omega$, $\omega$ 为演员和跷板绕点 $C$ 的角速度. 现把演员 $\mathbf{M}, \mathbf{N}$ 和跷板作为一个系统, 并以通过点 $C$ 且垂直纸平面的轴为转轴. 由于 $\mathbf{M}, \mathbf{N}$ 两演员的质量相等, 所以当演员 $\mathbf{M}$ 碰撞板 $A$ 处时, 作用在系统上的合外力矩为零, 故系统的角动量守恒, 有

![](images/page_146_image_21.webp)

<details>
<summary>text_image</summary>

M
h
N C A
B l/2 l
</details>

图4-27

$$
m v _ {\mathrm{M}} \frac {l}{2} = J \omega + 2 m u \frac {l}{2} = J \omega + \frac {1}{2} m l ^ {2} \omega
$$

其中 $J$ 为跷板的转动惯量，若把跷板看成是窄长条形状的，则 $J = \frac{1}{12} m' l^2$. 于是由上式可得

$$
\omega = \frac {m v _ {\mathrm{M}} \frac {l}{2}}{\frac {1}{1 2} m ^ {\prime} l ^ {2} + \frac {1}{2} m l ^ {2}} = \frac {6 m (2 g h) ^ {1 / 2}}{(m ^ {\prime} + 6 m) l}
$$

这样演员 N 将以速率  $u=\frac{l}{2}\omega$  跳起, 达到的高度  $h'$  为

$$
h ^ {\prime} = \frac {u ^ {2}}{2 g} = \frac {l ^ {2} \omega^ {2}}{8 g} = \left(\frac {3 m}{m ^ {\prime} + 6 m}\right) ^ {2} h
$$

## 4-4 力矩做功 刚体绕定轴转动的动能定理

## 一、力矩做功

质点在外力作用下发生位移时,我们说力对质点做了功.当刚体在外力矩的作用下绕定轴转动而发生角位移时,我们就说力矩对刚体做了功.这就是力矩的空间累积作用.

如图 4-28 所示, 设刚体在切向力  $F_{t}$  的作用下, 绕转轴  $OO'$  转过的角位移为

$\mathrm{d}\theta$ .这时力 $F_{\mathrm{t}}$ 的作用点的位移为 $\mathrm{ds} = r\mathrm{d}\theta$ 根据功的定义，力 $F_{\mathrm{t}}$ 在这段位移内所做的功为

$$
\mathrm{d} W = F _ {\mathrm{t}} \mathrm{d} s = F _ {\mathrm{t}} r \mathrm{d} \theta
$$

由于力  $F_{t}$  对转轴的力矩为  $M = F_{t} r$ ，所以

$$
\mathrm{d} W = M \mathrm{d}\theta
$$

上式表明, 力矩所做的元功 dW 等于力矩 M 与角位移 dθ 的乘积.

![](images/page_147_image_17.webp)

<details>
<summary>text_image</summary>

O
O'
Ft
dθ
r
ds
Ft
</details>

图 4-28 力矩做功

如果力矩的大小和方向都不变,则当刚体在此力矩作用下转过角  $\theta$  时,力矩做的功为

$$
W = \int_ {0} ^ {\theta} \mathrm{d} W = M \int_ {0} ^ {\theta} \mathrm{d} \theta = M \theta \tag {4-24}
$$

即力矩对绕定轴转动的刚体所做的功,等于力矩的大小与转过的角度  $\theta$  的乘积.

如果作用在绕定轴转动的刚体上的力矩是变化的,那么,变力矩所做的功则为

$$
W = \int M \mathrm{d} \theta \tag {4-25}
$$

应当指出,式(4-24)和式(4-25)中的M是作用在绕定轴转动刚体上的合外力矩,故上述两式应理解为合外力矩对刚体所做的功.

## 二、力矩的功率

单位时间内力矩对刚体所做的功称为力矩的功率,用 P 表示.设刚体在力矩作用下绕定轴转动时,在时间 dt 内转过角  $d\theta$ ,则力矩的功率为

$$
P = \frac {\mathrm{d} W}{\mathrm{d} t} = M \frac {\mathrm{d} \theta}{\mathrm{d} t} = M \omega \tag {4-26}
$$

即力矩的功率等于力矩与角速度的乘积.当功率一定时,转速越低,力矩越大;反之,转速越高,力矩越小.

## 三、转动动能

刚体可看成是由许许多多的质元所组成的. 刚体的转动动能等于各质元动能的总和. 设刚体上各质元的质量与线速率分别为  $\Delta m_{1}, \Delta m_{2}, \cdots, \Delta m_{i}$  与  $v_{1}, v_{2}, \cdots, v_{i}$ ，各质元到转轴的垂直距离为  $r_{1}, r_{2}, \cdots, r_{i}$ . 当刚体以角速度  $\omega$  绕定轴转动时，第 i 个质量元的动能为

$$
\frac {1}{2} \Delta m _ {i} v _ {i} ^ {2} = \frac {1}{2} \Delta m _ {i} r _ {i} ^ {2} \omega^ {2}
$$

整个刚体的动能为

$$
E _ {\mathrm{k}} = \sum_ {i} \frac {1}{2} \Delta m _ {i} r _ {i} ^ {2} \omega^ {2} = \frac {1}{2} \left(\sum_ {i} \Delta m _ {i} r _ {i} ^ {2}\right) \omega^ {2}
$$

式中  $\sum_{i}\Delta m_{i}r_{i}^{2}$  为刚体的转动惯量, 故

$$
E _ {\mathrm{k}} = \frac {1}{2} J \omega^ {2} \tag {4-27}
$$

即刚体绕定轴转动的转动动能等于刚体的转动惯量与角速度二次方的乘积的一半.这与质点的动能 $E_{k}=\frac{1}{2}mv^{2}$ ，在形式上是完全相似的.

## 四、刚体绕定轴转动的动能定理

设在合外力矩 M 的作用下, 刚体绕定轴转过角位移  $d\theta$ , 则合外力矩对刚体所做的元功为

$$
\mathrm{d} W = M \mathrm{d} \theta
$$

由转动定律 $M = J\alpha = J\frac{\mathrm{d}\omega}{\mathrm{d}t}$ ，上式亦可写成

$$
\mathrm{d} W = J \frac {\mathrm{d} \omega}{\mathrm{d} t} \mathrm{d} \theta = J \frac {\mathrm{d} \theta}{\mathrm{d} t} \mathrm{d} \omega = J \omega \mathrm{d} \omega
$$

上式中的 J 为常量, 在时间  $\Delta t$  内合外力矩对刚体做功, 使得刚体的角速度从  $\omega_{1}$  变到  $\omega_{2}$ , 合外力矩对刚体所做的功为

$$
W = \int \mathrm{d} W = J \int_ {\omega_ {1}} ^ {\omega_ {2}} \omega \mathrm{d} \omega
$$

即 $W = \frac{1}{2} J\omega_{2}^{2} - \frac{1}{2} J\omega_{1}^{2}$ (4-28）

上式表明,合外力矩对绕定轴转动的刚体所做的功等于刚体转动动能的增量.这就是刚体绕定轴转动的动能定理①.

在第三章第3-6节中曾指出质点系的动能的增量是作用在质点系上所有外力和质点系内所有内力做功的结果,然而对刚体来说,虽然任意两质元间亦有作用力与反作用力这一对内力,但两质元间却没有相对位移,故内力矩不做功.所以刚体内力矩做功的总和也就为零了.因此对于绕定轴转动的刚体,其转动动能的增量就等于合外力矩做的功.

![](images/page_149_image_12.webp)

视频:单杠运动中有关转速、受力的模型选择及计算

例

![](images/page_149_image_15.webp)

如图 4-29 所示, 一长为 l、质量为  $m'$  的杆可绕支点 O 自由转动. 一质量为 m、速率为 v 的子弹射入杆内距支点为 a 处, 使杆的偏转角为  $30^{\circ}$ . 问子弹的初速率为多少?

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 在研究车辆的运动时,不是都能把车辆当作质点看待的.在许多情形下,必须考虑车轮的转动动能和车辆的载重.同学们如有兴趣,可参阅马文蔚等主编《物理学原理在工程技术中的应用》(第四版)之“重车和空车同时到吗?”“关于荡秋千的能量分析”和“单杠运动中旋转的有关物理问题”.</span></small>

![](images/page_149_image_18.webp)

![](images/page_149_image_19.webp)

![](images/page_149_image_20.webp)

解 把子弹和杆看作一个系统,系统所受的外力有重力和轴对细杆的约束力.在子弹射入杆的极短时间里,重力和约束力均通过轴 O,因此它们对轴 O 的力矩均为零,系统的角动量应当守恒.于是有

$$
m v a = \left(\frac {1}{3} m ^ {\prime} l ^ {2} + m a ^ {2}\right) \omega \tag {1}
$$

子弹射入杆后,细杆在摆动过程中只有重力做功,故如以子弹、细杆和地球为一系统,则此系统机械能守恒.于是有

$$
\frac {1}{2} \left(\frac {1}{3} m ^ {\prime} l ^ {2} + m a ^ {2}\right) \omega^ {2} = m g a (1 - \cos 3 0 ^ {\circ}) + m ^ {\prime} g \frac {l}{2} (1 - \cos 3 0 ^ {\circ}) \tag {2}
$$

解式(1)和式(2)，得

$$
v = \frac {1}{m a} \sqrt {\frac {g}{6} (2 - \sqrt {3}) (m ^ {\prime} l + 2 m a) (m ^ {\prime} l ^ {2} + 3 m a ^ {2})}
$$

![](images/page_150_image_8.webp)

<details>
<summary>text_image</summary>

O
m'
a
l
v
m
</details>

图4-29

为了便于理解刚体绕定轴转动的规律性,必须注意规律形式和研究思路的类比方法.下面我们把质点运动与刚体定轴转动的一些重要物理量和重要公式类比,列成表4-3供大家使用.

表 4-3 质点运动与刚体定轴转动对照表

<table><tr><td colspan="2">质点运动</td><td colspan="2">刚体定轴转动</td></tr><tr><td>速度</td><td> $\boldsymbol{v} = \frac{\mathrm{d}\boldsymbol{r}}{\mathrm{d}t}$ </td><td>角速度</td><td> $\omega = \frac{\mathrm{d}\theta}{\mathrm{d}t}$ </td></tr><tr><td>加速度</td><td> $a = \frac{\mathrm{d}\boldsymbol{v}}{\mathrm{d}t}$ </td><td>角加速度</td><td> $\alpha = \frac{\mathrm{d}\omega}{\mathrm{d}t}$ </td></tr><tr><td>力</td><td> $\boldsymbol{F}$ </td><td>力矩</td><td> $M$ </td></tr><tr><td>质量</td><td> $m$ </td><td>转动惯量</td><td> $J = \int r^{2} \mathrm{d}m$ </td></tr><tr><td>动量</td><td> $p = mv$ </td><td>角动量</td><td> $L = J\omega$ </td></tr><tr><td>牛顿第二定律</td><td> $F = ma$  $F = \frac{\mathrm{d}p}{\mathrm{d}t}$ </td><td>转动定律</td><td> $M = J\alpha$  $M = \frac{\mathrm{d}L}{\mathrm{d}t}$ </td></tr><tr><td>动量定理</td><td> $\int F \mathrm{d}t = mv_{2} - mv_{1}$ </td><td>角动量定理</td><td> $\int M \mathrm{d}t = J\omega_{2} - J\omega_{1}$ </td></tr><tr><td>动量守恒定律</td><td> $F=0, mv=常矢量$ </td><td>角动量守恒定律</td><td> $M=0, J\omega=常量$ </td></tr><tr><td>动能</td><td> $\frac{1}{2}mv^{2}$ </td><td>转动动能</td><td> $\frac{1}{2}J\omega^{2}$ </td></tr><tr><td>力做的功</td><td> $W=\int F\cdot dr$ </td><td>力矩做的功</td><td> $W=\int M\mathrm{d}\theta$ </td></tr><tr><td>动能定理</td><td> $W=\frac{1}{2}mv_{2}^{2}-\frac{1}{2}mv_{1}^{2}$ </td><td>转动动能定理</td><td> $W=\frac{1}{2}J\omega_{2}^{2}-\frac{1}{2}J\omega_{1}^{2}$ </td></tr></table>

## \* 4-5 刚体的平面平行运动

如果刚体上各质点都在平行于一固定参考平面的平面内运动,这种运动称为刚体的平面平行运动.如图4-2所显示的圆盘在平面上作无滑动的滚动(也叫纯滚动),就是刚体的平面平行运动的一个例子.

经仔细分析可知,刚体的平面平行运动可归结为质心的运动和绕过质心的轴的转动.由第3-9节的质心运动定理可知,质心的运动方程为

$$
F = m \alpha_ {c} = m \frac {\mathrm{d} v _ {c}}{\mathrm{d} t} \tag {4-29}
$$

式中 F 为作用在刚体上的合外力,  $v_{c}$  和  $a_{c}$  为质心的速度和加速度, m 为刚体的质量.

另外,若刚体绕通过质心的轴转动时的力矩为合外力矩 $M_{Cz}$ ,则由转动定律式(4-10),有

$$
M _ {C z} = J _ {C} \alpha = J _ {C} \frac {\mathrm{d} \omega}{\mathrm{d} t} \tag {4-30}
$$

式中 $M_{Cz}$ 为对通过质心而垂直于运动平面的轴 $z$ 的合外力矩，$J_{c}$ 和 $\alpha$ 为对通过质心而垂直于运动平面的轴 $z$ 的转动惯量和角加速度。应当指出的是:在质心参考系中由于惯性力是通过质心的，故其力矩为零。

而刚体的平面平行运动的动能亦可写成

$$
E _ {\mathrm{k}} = \frac {1}{2} m v _ {c} ^ {2} + \frac {1}{2} J _ {c} \omega^ {2} \tag {4-31a}
$$

上式表明,刚体的平面平行运动动能等于质心的平动动能与刚体绕质心的转动动能之和.对于以半径为 R 的圆球、圆柱体或圆环等刚体,在平面上作无滑动的滚动时,其质心的速度  $v_{c}=R\omega$ .于是上式也可以写成

$$
E _ {k} = \frac {1}{2} m R ^ {2} \omega^ {2} + \frac {1}{2} J _ {c} \omega^ {2}
$$

刚体的势能则可视为质心的势能,即

$$
E _ {\mathrm{p}} = m g h _ {c} \tag {4-31b}
$$

利用上面四个式子,可以求解刚体的平面平行运动问题.

## 例1

![](images/page_152_image_6.webp)

一绳索缠绕在半径为 R、质量为 m 的均匀圆盘的圆周上，绳的另一端悬挂在天花板上（图 4-30）。设绳的质量不计，圆盘由静止释放，求圆盘质心的加速度和绳的张力。

解 作用在圆盘上的力有重力 P 和绳索的张力  $F_{T}$ . 选竖

直向下的方向为 $y$ 轴的正向.对于质心的平动,由式(4-29)有

$$
P - F _ {\mathrm{T}} = m g - F _ {\mathrm{T}} = m a _ {c} \tag {1}
$$

其中  $a_{c}$  是圆盘质心相对天花板的加速度.

如果以通过圆盘质心且垂直盘面的轴为转轴,由式(4-30)有

$$
F _ {\mathrm{T}} R = \frac {1}{2} m R ^ {2} \alpha \tag {2}
$$

其中  $\alpha$  为通过圆盘质心的转轴的角加速度. 当圆盘滚动时, 绳索相对于圆盘质心的加速度为  $a = R\alpha$ , 这个加速度与圆盘的质心相对天花板的加速度  $a_{c}$  相同, 即  $a = a_{c}$ . 把以上各量代入式 (2), 有

![](images/page_152_image_15.webp)

<details>
<summary>text_image</summary>

h
F_T
C
R
P
y
</details>

图4-30

$$
F _ {\mathrm{T}} R = \frac {1}{2} m R ^ {2} \frac {a _ {c}}{R}
$$

即

$$
F _ {\mathrm{T}} = \frac {1}{2} m a _ {c}
$$

代入式(1)可得

$$
a _ {c} = \frac {2}{3} g, \quad F _ {\mathrm{T}} = \frac {1}{3} m g.
$$

## 例2

![](images/page_152_image_23.webp)

如图 4-31 所示, 质量为 m、半径为 R 的密度均匀的圆盘, 由静止从斜面的顶端沿斜面作纯滚动. 求圆盘到达斜面底端时速度的值.

解 由于圆盘在斜面上作无滑动的滚动, 故圆盘、斜面和地球系统的机械能守恒. 如设圆盘到达斜面底端时质心的速度为  $v_{c}$ , 通过圆盘质心且垂直纸平面的轴的角速度为  $\omega$ , 那么有

$$
m g h = \frac {1}{2} m v _ {c} ^ {2} + \frac {1}{2} J \omega^ {2}
$$

把  $\omega=v_{c}/R$  和  $J=mR^{2}/2$  代入上式, 可算得

![](images/page_152_image_28.webp)

<details>
<summary>text_image</summary>

R
h
C
θ
ω
v_C
</details>

图4-31

$$
v _ {c} = \left(\frac {4 g h}{3}\right) ^ {1 / 2}
$$

这里我们是用能量方法求解的,当然也可用动力学方法求解;但在纯滚动的情况下,用能量方法要简便得多.读者不妨比较一下,从而可有较深入的理解.

读者可用圆球、圆柱筒和圆环来替代圆盘并进行求解，但保持它们的质量相等，外半径相同，将所得的结果比较一下，看看能得出一些什么规律性的结论。

例3

一质量为 $m$ 、半径为 $R$ 的圆柱体在一质量为 $m_{\text{木}}$ 的木板上作纯滚动.(1)如图4-32(a)所示,木板固定在水平面上,圆柱体受水平外力 $F$ 的作用,求圆柱体的质心加速度和所受的摩擦力;(2)如图4-32(b)所示,木板在水平恒力 $F'$ 的作用下沿水平面运动,木板与平面之间的摩擦因数为 $\mu$,求木板的加速度 $a$.

![](images/page_153_image_7.webp)

<details>
<summary>text_image</summary>

m
r
O
R
F
Ff
m木
</details>

(a)

![](images/page_153_image_9.webp)

<details>
<summary>text_image</summary>

O
F'
</details>

(b)

![](images/page_153_image_11.webp)

<details>
<summary>text_image</summary>

F_N
mg
F_f
F''_N
F'_N
F'_f
m_木g
F'
</details>

(c)

图 4-32 圆柱体的纯滚动

解 （1）设圆柱体沿顺时针方向转动,其质心加速度  $a_{c}$  水平向右,角加速度为  $\alpha$ ,其在接触点受到的静摩擦力  $F_{t}$  水平向左,如图 4-32(a) 所示.由质心运动定理得

$$
F - F _ {1} = m a _ {c}
$$

在质心系观察,圆柱体绕过质心的“固定”转轴转动.根据刚体的定轴转动定律,有

$$
r F + R F _ {\mathrm{f}} = J _ {c} \alpha = \frac {1}{2} m R ^ {2} \alpha
$$

由纯滚动条件  $v_{c}=\omega R$  得

$$
a _ {c} = \frac {\mathrm{d} v _ {c}}{\mathrm{d} t} = R \frac {\mathrm{d} \omega}{\mathrm{d} t} = R \alpha
$$

联立上述各式,求解可得

$$
a _ {c} = \frac {2 F (R + r)}{3 m R}
$$

$$
F _ {\mathrm{r}} = \frac {R - 2 r}{3 R} F
$$

由此可见，摩擦力的方向与外力作用点的位置有关:若 $r < R / 2$ ，则摩擦力的方向与假设方向相同；若 $r > R / 2$ ，则摩擦力的方向与假设方向相反；若 $r = R / 2$ ，则 $F_{\mathrm{f}} = 0$

(2) 首先, 分析两物体的运动情况: 木板向右作平动, 圆柱体相对木板作纯滚动. 然后, 隔离物体进行受力分析, 如图 4-32(c) 所示, 木板受水平拉力、重力、平面对它的支持力和摩擦力, 以及圆柱体对它的正压力和摩擦力, 圆柱体受重力、木板对它的支持力和摩擦力. 最后, 设圆柱体沿逆时针方向转动, 其质心速度和加速度分别为 $v_{c}$ 和 $a_{c}$, 木板的速度为 $v$, 我们列木板和圆柱体的运动方程:

$$
\begin{array}{l} F ^ {\prime} - F _ {\mathrm{f}} ^ {\prime} - F _ {\mathrm{f}} ^ {\prime \prime} = m _ {\text {木}} a \\ F _ {\mathrm{f}} ^ {\prime} = \mu (m _ {\text {木}} + m) g \\ F _ {\mathrm{f}} = m a _ {c} \\ F _ {\mathrm{f}} = J _ {c} \alpha = \frac {1}{2} m R ^ {2} \alpha \\ F _ {\mathrm{f}} = F _ {\mathrm{f}} ^ {\prime \prime} \\ \end{array}
$$

圆柱体作纯滚动的条件是,它与木板接触点相对于木板的速度为零,即

由此可得

$$
v _ {c} + \omega R = v
$$

$$
a _ {c} + R \alpha = a
$$

联立上述方程,可解得木板的加速度为

$$
a = \frac {F ^ {\prime} - \mu (m _ {\text {木}} + m) g}{m _ {\text {木}} + m / 3}
$$

## \* 4-6 刚体的进动

只有在刚体定轴转动的情况下,作用在刚体上的外力矩 M(或  $dL/dt$ ) 才有可能与角动量 L 的方向相平行,都在同一轴线上.从本质上来说,刚体绕定轴转动属一维运动.而在陀螺的运动中,M 与 L 的方向就不再沿同一轴线了.通过对陀螺运动的研究可使我们对力矩 M 和角动量 L 的矢量性有较深入的了解.

图 4-33(a) 是一个较简单的陀螺示意图. 图中 Ox 轴沿水平方向, 陀螺轴的一端为球形, 可将它放在竖直杆顶部 O 处的球形凹槽内. 当它以较大的角速度绕自旋轴转动时, 陀螺不仅不会倒下, 而且还能绕竖直轴旋转, 陀螺的这种运动称为刚体的进动. 这是什么道理呢?

在图4-33(a)中,如略去摩擦力的作用,陀螺受到两个外力作用,一个是作用在陀螺质心$C$ 向下的重力 $P = mg$, 另一个是竖直杆顶部对其作用的向上支持力 $F_{\mathrm{N}}$. 当陀螺按图所示的方向以角速度 $\omega$ 绕自旋轴转动时, 其角动量 $\pmb{L}$ 的方向沿 $Ox$ 轴正向(设陀螺为重陀螺, 且自转角速度 $\omega$ 很大). 由于力 $F_{\mathrm{N}}$ 对点 $O$ 的力矩为零, 故外力矩 $M$ 仅为重力矩, 有

$$
M = m g r j
$$

即 M 的方向沿 Oy 轴正向. 在 M 的作用下, 在 dt 时间内, 陀螺绕通过点 O 竖直轴的角动量由

L 改变为  $L+dL$ . 由角动量定理知, 在此无限小时间间隔内陀螺角动量的变化量为

$$
\mathrm{d} \mathcal {L} = \mathcal {M} \mathrm{d} t = (m g r \mathrm{d} t) j
$$

这表明陀螺的自旋轴绕通过点 O 的竖直轴 Oz 沿逆时针方向进动. 此外, 由图 4-33(b) 可以看出, 经时间 dt 后, 陀螺的角动量由 L 改变为  $L + dL$ , 并转过角  $d\varphi$ ,

$$
\mathrm{d} \varphi = \mathrm{d} L / L \approx (m g r) \mathrm{d} t / J \omega
$$

式中 J 为陀螺绕自旋轴的转动惯量.于是可得陀螺的进动角速度的值为

$$
\Omega = \mathrm{d} \varphi / \mathrm{d} t = m g r / J \omega
$$

由上可知,陀螺的自转角速度  $\omega$  越大,进动角速度  $\Omega$  越小.

进动的现象是很普遍的,其应用也十分广泛.在远离地球的深空宇宙中航行的航天器,经常需要改变姿态或变更轨道.为实现这一目的,人们常启动航天器携带的小火箭,我们在本章第4-3节的例2中讲述了航天器变轨的问题.现在介绍另一个办法,就是利用陀螺来实现.如图4-34所示,在航天器里装置一个陀螺.在正常情况下,此陀螺不自旋,陀螺的角动量为零,由于在深空没有外力矩的作用,此孤立系统(航天器和陀螺)的角动量守恒,因此,航天器相对于质心的角动量也为零.如果地面控制人员发出指令使陀螺逆时针旋转,那么航天器将顺时针旋转,以调整姿态,从而改变航向.实际上,航天器里的陀螺是可以绕三维垂直轴转动的,地面控制人员根据需要来控制陀螺的自旋,从而实现航天器的调姿或变轨的目的.此外,为了直升机飞行时的稳定,也必须考虑机翼旋转时所产生的进动效应.

在微观世界中,也会遇到进动问题.原子中的电子绕核运动和自旋时会产生角动量,当外加磁场时,电子受磁力矩作用,从而产生绕磁场方向的进动,这称为拉莫尔进动.这种进动可用来解释物质的抗磁性.

![](images/page_155_image_11.webp)

<details>
<summary>text_image</summary>

r
z
F_N
O
M
y
x
L
L+dL
ω
P
(a)
L
dφ
dL
L+dL
(b)
</details>

图 4-33 陀螺进动示意图

![](images/page_155_image_13.webp)

<details>
<summary>text_image</summary>

顺时针旋转
陀螺逆时针旋转
</details>

图4-34 利用陀螺进动实现航天器调姿示意图

## \*4-7 流体 伯努利方程

至此,我们已经研究过质点、质点系的运动,以及刚体绕定轴的转动.与刚体一样,流体也是一种连续的质点系,它与刚体最大的不同在于,它具有流动性.液体是流体的一种.本节以液体为例介绍流体的基本性质和运动规律.

## 一、理想流体的运动

## 1. 流体的基本性质及描述

## (1) 理想流体的定义

在研究流体运动时,在大多数情况下,可以近似地认为,液体是不可压缩的;又因流体的许多液层之间的相对移动所引起的黏性很弱,常可忽略流体运动过程中引起的内摩擦力.这种不可压缩而且没有黏性的流体,叫做理想流体.

## (2) 流体运动的描述

在稳定流动(简称“稳流”)的情况下,流体中各点的速度不随时间而变.为了形象地描述流体的运动情况,可以人为地画出一些线,线上每一点的切线都和液体微元在该点的速度方向一致,如图4-35所示.这样的线叫做流线.流线的画法通常是这样:在液体流速较大的地

方,流线比较密;在液体流速较小的地方,流线比较稀.流体在稳定流动时,流线与液体微元的运动轨迹一致,并保持流线的连续性不变.图4-36是流体分别流过圆柱体、垂直于流体的平板以及流线型鱼形截面的物体的流线图.

从图 4-36 中显示的连续流线可判断,流体是稳定流过上述物体的.实际上,当流体以较大速度流过一般物体,特别是物体端截面为平面时,液体会出现紊乱情况,即流速会出现突变等,表现在流线上就是:流线会断裂、回旋,如图 4-37 所示.

![](images/page_156_image_12.webp)

<details>
<summary>text_image</summary>

v
</details>

图 4-35 流线的画法

在稳定流动的流体中,以一组连续分布的流线为边界线,这些流线包围而成的管子叫做流管.因为流线就是液体微元的运动轨迹,每一点都有确定的流速,所以流线不能相交,即位于流管内的流体,在流动过程中不能逸出管外,同样也没有任何管外流体进入管内.

![](images/page_156_image_15.webp)

<details>
<summary>natural_image</summary>

Diagram showing parallel arrows converging toward a central circular region, no text or symbols present
</details>

(a)

![](images/page_156_image_17.webp)

<details>
<summary>natural_image</summary>

Diagram showing parallel arrows flowing around a central rectangular object, no text or symbols present
</details>

(b)

![](images/page_156_image_19.webp)

<details>
<summary>natural_image</summary>

Diagram showing fluid flow around a central object with streamlines (no text or symbols)
</details>

(c)

图 4-36 流体的流线

![](images/page_157_image_2.webp)

<details>
<summary>natural_image</summary>

Diagram showing fluid flow around a central channel with streamlines and loops (no text or symbols)
</details>

图 4-37 紊流

![](images/page_157_image_4.webp)

<details>
<summary>text_image</summary>

ΔS₁ → v₁
ΔS₂ → v₂
</details>

图 4-38 流管

## 2. 流体连续性方程

取一流管,并任意截取两个垂直截面,其面积记作  $\Delta S_{1}$  和  $\Delta S_{2}$ ,如图4-38所示.设  $v_{1}, v_{2}$  分别为所取截面  $\Delta S_{1}$  和  $\Delta S_{2}$  处的流体流速的平均值,若截面无限小,它们就是截面上微元的速度.单位时间内流过截面  $\Delta S_{1}$  和  $\Delta S_{2}$  的流体体积分别为  $\Delta S_{1}v_{1}$  和  $\Delta S_{2}v_{2}$ ,对于不可压缩的流体来说,流过截面  $\Delta S_{1}$  和  $\Delta S_{2}$  的流体体积相同,由此即得

$$
\Delta S _ {1} v _ {1} = \Delta S _ {2} v _ {2} \tag {4-32a}
$$

只要流体稳定流动,式(4-32a)对流管内任意两个和流管垂直的截面都成立,于是有

$$
\Delta S v = \text {常量} \tag {4-32b}
$$

也就是说,对于给定的流管,不可压缩的流体的流速和流管截面积的乘积是一个常量,这个量称为体积流量,单位为  $m^{3} \cdot s^{-1}$  或  $cm^{3} \cdot s^{-1}$ . 这一关系叫做流体连续性方程.

按照流体连续性方程,在流管较粗的地方,流体流得较慢;在流管较细的地方,流体流得较快.如果在式(4-32a)两侧分别乘以流体的密度 $\rho$ ,则可看到在单位时间内流入 $\Delta S_{1}$ 的流体的质量与流出 $\Delta S_{2}$ 的流体的质量是相等的.

## 二、伯努利方程

把牛顿力学的功能原理用于理想流体,可以得到流体力学的基本方程式——伯努利方程.

如图4-39所示，从流体中取一段质量为 $\Delta m$ 的流体元，这部分流体元先后流过流管截面 $\Delta S_{1}$ 和 $\Delta S_{2}$. 在截面 $\Delta S_{1}$ 处，流体长度为 $\Delta l_{1}$，速度为 $v_{1}$，压强为 $p_{1}$; 在截面 $\Delta S_{2}$ 处，流体长度为 $\Delta l_{2}$，速度为 $v_{2}$，压强为 $p_{2}$. 它们距水平面的高度分别为 $h_{1}, h_{2}$. 由于流体是不可压缩的，在流动过程中其密度均为 $\rho$. 设 $\Delta t$ 时间内，$\Delta m$ 分别通过截面 $\Delta S_{1}$ 和 $\Delta S_{2}$ 的距离为 $\Delta l_{1}$ 和 $\Delta l_{2}$，而作用在截面 $\Delta S_{1}$ 和 $\Delta S_{2}$ 上的压强分别为 $p_{1}$ 和 $p_{2}$，这样压强差所做的功为①

$$
W = p _ {1} \Delta S _ {1} \Delta l _ {1} - p _ {2} \Delta S _ {2} \Delta l _ {2} \tag {4-33}
$$

![](images/page_157_image_17.webp)

<details>
<summary>text_image</summary>

a₁ Δl₁
b₁
p₁
ΔS₁
v₁
h
ΔS₂
a₂ Δl₂
b₂
h₁
h₂
p₂
v₂
</details>

图 4-39 推导伯努利方程用图

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 流管侧面的压强(力)与速度垂直,它并不做功.</span></small>

由连续性方程(4-32)可知

$$
\Delta S _ {1} \Delta l _ {1} = \Delta S _ {2} \Delta l _ {2} = \Delta V
$$

其中  $\Delta V$  是  $\Delta m$  对应的体积. 所以式(4-33)变为

$$
W = (p _ {1} - p _ {2}) \Delta V \tag {4-34}
$$

由功能原理可得, $\Delta m$ 从截面 $\Delta S_{1}$ 运动到截面 $\Delta S_{2}$ 过程中的功能关系为

$$
W = E _ {2} - E _ {1} \tag {4-35}
$$

式中  $E_{1}$  及  $E_{2}$  是流体元  $\Delta m$  分别处于截面  $\Delta S_{1}, \Delta S_{2}$  时的机械能，即

$$
E _ {1} = \frac {\Delta m v _ {1} ^ {2}}{2} + \Delta m g h _ {1}
$$

$$
E _ {2} = \frac {\Delta m v _ {2} ^ {2}}{2} + \Delta m g h _ {2}
$$

将上式及式(4-34)一同代入式(4-35)，并注意 $\Delta m / \Delta V$ 就是液体的密度 $\rho$ ，即得

$$
\frac {\rho v _ {1} ^ {2}}{2} + \rho g h _ {1} + p _ {1} = \frac {\rho v _ {2} ^ {2}}{2} + \rho g h _ {2} + p _ {2} \tag {4-36}
$$

这一方程叫做伯努利方程①

若流管水平 $(h_{1}=h_{2})$ ，则伯努利方程变为

$$
\frac {\rho v _ {1} ^ {2}}{2} + p _ {1} = \frac {\rho v _ {2} ^ {2}}{2} + p _ {2} \tag {4-37}
$$

由式(4-37)可知,速度小的地方,压强大;而速度大的地方,压强小.

我们再强调一下,伯努利方程适用于理想流体,而且流体稳定流动.

![](images/page_158_image_18.webp)

文档:伯努利

## 三、伯努利方程的应用

伯努利方程在流体中的作用是非常重要的,它不仅在液体中适用,而且在气体中也适用.它的应用很广泛.下面举两个例子.

## 1. 喷雾器

喷雾器的构造如图 4-40 所示,由于水平管中的活塞向右运动,管中产生的气流,在截面大的 A 处,速度小,压强近似等于大气压  $p_{0}$ , 在截面缩小的 B 处,速度大,压强 p 小于大气压  $p_{0}$ . 结果储液器 C 中的液面上的大气压  $p_{0}$  将液体压上去,液体在 B 处混入气流,被吹散成雾,由喷嘴喷出. 内燃机的挥发器、农药喷雾器以及香水瓶、沐浴液压缩喷口和空气升力演示仪等都是利用这个原理.

## 2. 小孔流速

设在大容器的水面下 h 处的器壁上有一小孔, 水由此处流出,如图4-41(a)所示.因容器截面积 $S_{1}$ 比小孔面积 $S_{2}$ 大得多,水面下降极缓,在短时间内高度差h几乎不发生改变.水的流动可看作理想流体的稳定流动.取流线AB,A点在水面上,压强可看成大气压 $p_{0}$ ,速度可看成零,若取过B点的水平面作为参考面,A点的高度为h;B点的压强近似为 $p_{0}$ ,高度为0,流速为 $v_{2}$ .将这六个量代入式(4-36)得

![](images/page_158_image_26.webp)

<details>
<summary>text_image</summary>

Diagram illustrating fluid flow through a pipe with pressure measurement at point B, showing two parallel streams A and C with particle distribution.
</details>

图 4-40 喷雾器

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 式(4-36)是由出生于荷兰的瑞士人、卓越的数学家和物理学家丹尼尔·伯努利(D. Bernoulli, 1700—1782)导出来的，当时他正在俄国工作。他曾是柏林、巴黎科学院院士，英国皇家学会会员。</span></small>

$$
v _ {2} = \sqrt {2 g h}
$$

这个结果是在理想流体的假设下求出的,实际上,由于内摩擦的作用,流出的速度较 $\sqrt{2gh}$ 要小1%\~2%.

此外，小孔附近的实际流线分布大致如图4-41(b).所示，在截面 $S_{2}^{\prime}$ 处，流线才是相互平行的，由于流体中质点在这里基本沿水平方向运动，垂直于流线方向的各点的速度相同（无加速度），因此在此竖直方向可按静止液体计算压强差，若忽略微小的高差，则 $B^{\prime}$ 点的压强就与流管上下边缘的压强一致，为 $p_0$ .严格说，前端的 $B$ 点应移到 $B^{\prime}$ 点，上面计算的 $\nu_{2}$ 是 $B^{\prime}$ 点的速度.实验结果，截面积 $S_{2}^{\prime}\approx 0.62S_{2}$ ，故小孔的水流量约为 $0.62S_{2}\sqrt{2gh}$ .这一结果可近似地用于实际问题，如水库放水发电时，就可用来计算出水口的流速和流量.

![](images/page_159_image_6.webp)

<details>
<summary>text_image</summary>

p₀ A S₁
h
B p₀ v
S₂
</details>

(a)

![](images/page_159_image_8.webp)

<details>
<summary>text_image</summary>

S₂
S₂'
B
B'
</details>

(b)

图 4-41 小孔流速

严格来说,伯努利方程不适用于黏性液体,因为黏性摩擦力做功,使流管内部的一部分能量转化为热能.但是,实际上只有对于黏性极大的液体,伯努利方程才不适用.水这一类液体实际上可以足够精确地满足伯努利方程.此外,伯努利方程用于气体一类流体中,会有一系列有趣的现象发生,例如飞行体的升力、旋转球的弧线运动等.

## \* 4-8 万有引力的牛顿命题

万有引力定律的发现是人类认识自然、了解宇宙天体运动、理解开普勒定律的一项伟大而具有里程碑性质的重大事件，也是人们首次用统一的观点研究宇宙万物之间引力作用所取得的重大成果。

牛顿关于引力问题的研究起自于1665年.他从行星绕太阳运动的圆轨道出发,导出了行星与太阳间的引力与它们距离的二次方成反比.开普勒定律则指出行星运动的轨道是椭圆而不是圆,开普勒所提出的椭圆轨道是分析了第谷留给他的数千张星象图得出的.第谷从观测得到这些星象图耗去了长达20年的时间.因此,必须从椭圆轨道得出引力的二次方反比律,或者从引力的二次方反比律得到椭圆轨道.只有做到这点,万有引力定律才是符合客观实际的定律.此外,宇宙中天体的大小较之天体间的距离总是小得多,故可以把它们视为质点,也就可用万有引力定律计算它们间的引力.然而,物体不总是能看作质点的,例如地球上的物体间的引力、地球与地球表面附近物体间的引力等,又该如何计算呢?万有引力定律除了能计算宇宙中天体间的引力,是否也能适用于地面上的物体呢?天上的引力和地上的引力是否能统一于一个定律呢?这就是历史上著名的关于万有引力定律的两个牛顿命题.

牛顿在导师巴罗思想的影响下开始研究变量数学,发明了微积分,使上述两个命题得到了解决,从而使具有概括性和统一性的牛顿万有引力定律最终被确立下来.下面对这两个命题的解决分别作一点介绍.

## 一、物体间引力的计算

## 1. 引力与引力势能

万有引力定律指出,两质点之间的引力与它们间的距离的二次方成反比,而与质点周围是否有介质无关.那么引力是如何传递的呢?这个问题一直困扰着人们,直到20世纪爱因斯坦在引力理论中明确指出,在物体周围存在引力场.在第二章中,万有引力定律表示为

$$
F = - G \frac {m m ^ {\prime}}{r ^ {2}} e _ {r}
$$

而在第三章中知道,质点 m 在质点  $m'$  的引力场中的引力势能为

$$
E _ {\mathrm{p}} = - G m m ^ {\prime} \frac {1}{r} \tag {4-38}
$$

它们之间的关系为

$$
F = - \frac {\mathrm{d} E _ {\mathrm{p}}}{\mathrm{d} r} e _ {r} \tag {4-39}
$$

计算质点 $m$ 在引力场中所受引力有两种方法:一是先分别求出 $n$ 个质点中每一个对质点 $m$ 的引力,再求这些引力的矢量和,对连续分布的物体则要用积分运算;二是先求出 $n$ 个质点中每一个对质点 $m$ 的引力势能,再求这些引力势能的代数和,并利用上式求导数即可.显然在一般情况下,用第二种方法要简便些.

## 2. 匀质球壳与质点间的引力

如图 4-42 所示,有一半径为 R、质量为  $m'$  的匀质薄球壳,在距球心 O 为 r 的点 P 处放置一质量为 m 的质点,此球壳对质点 m 的引力是多少呢?

从球壳上取一细环带,环带的宽度为  $Rd\theta$ . 环带所在的平面与 OP 垂直. 此环带的面积为

$$
\mathrm{d} A = 2 \pi (R \sin \theta) R \mathrm{d} \theta = 2 \pi R ^ {2} \sin \theta \mathrm{d} \theta
$$

由于球壳是匀质的,故若以  $\sigma$  代表球壳的质量面密度,则此环带的质量为

$$
\mathrm{d} m ^ {\prime} = 2 \pi R ^ {2} \sigma \sin \theta \mathrm{d} \theta
$$

![](images/page_161_image_2.webp)

<details>
<summary>text_image</summary>

R
dθ
O
θ
s
r
P
</details>

图 4-42 匀质球壳与球外质点间的引力

由于环带上各点到点 P 的距离都为 s，故由式(4-38)可得，质点 m 在环带所产生的引力场中点 P 处的引力势能为

$$
\mathrm{d} E _ {\mathrm{p}} = - G \frac {m \mathrm{d} m ^ {\prime}}{s}
$$

把  $dm'$  代入上式,有

$$
\mathrm{d} E _ {\mathrm{p}} = - G m \cdot 2 \pi R ^ {2} \sigma \frac {\sin \theta \mathrm{d} \theta}{s} \tag {4-40}
$$

式中 $s$ 与 $\theta$ 随所取环带不同而改变.由图4-42可以看出，$R, r$ 与 $s$ 之间有如下关系:

$$
s ^ {2} = R ^ {2} + r ^ {2} - 2 r R \cos \theta
$$

取微商,有

$$
\frac {\sin \theta \mathrm{d} \theta}{s} = \frac {\mathrm{d} s}{R r}
$$

代入式(4-40)，得

$$
\mathrm{d} E _ {\mathrm{p}} = - \frac {G m \cdot 2 \pi R \sigma}{r} \mathrm{d} s
$$

于是,质点 m 在匀质球壳外的引力场中点 P 处的引力势能为

$$
E _ {\mathrm{p}} = - \frac {G m \cdot 2 \pi R \sigma}{r} \int \mathrm{d} s
$$

上式积分的上下限可以这样来确定.当点 $P$ 在球壳外面时，从图4-42中可以看出，环带到点$P$ 的距离 $s$ 的变化范围随 $\theta$ 而变化.当 $\theta = 0$ 时， $s$ 的值最小为 $r - R$ ;当 $\theta = \pi$ 时， $s$ 的值最大为 $r+$ $R.$ 故上式的积分为

$$
E _ {\mathrm{p}} = - \frac {G m \cdot 2 \pi R \sigma}{r} \int_ {r - R} ^ {r + R} \mathrm{d} s
$$

即 $E_{\mathrm{p}} = -\frac{Gm \cdot 2\pi R\sigma}{r} 2R = -G\frac{m \cdot 4\pi R^2\sigma}{r}$

其中 $4\pi R^2\sigma = m'$ 为球壳质量.故质点 $m$ 在球壳外点 $P$ 处的引力势能为

$$
E _ {\mathrm{p}} = - G \frac {m m ^ {\prime}}{r} \quad (r > R) \tag {4-41}
$$

$r$ 为球壳中心到球壳外点 $P$ 的距离.上式表明，质点 $m$ 放在匀质球壳外，其引力势能如同球壳

的质量全部集中于球心的情况.

利用式(4-41)，可得球壳外质点 $m$ 所受的引力为

$$
\boldsymbol {F} = - \frac {\mathrm{d} E _ {\mathrm{p}}}{\mathrm{d} r} \boldsymbol {e} _ {r} = - G \frac {m m ^ {\prime}}{r ^ {2}} \boldsymbol {e} _ {r} \quad (r > R)
$$

上式表明,匀质球壳外面的质点所受的引力,与把球壳的质量集中于球心时的情况一样.这是万有引力与距离二次方成反比的一个必然结论.

## 3. 匀质球体间的引力

匀质球体可看作是由许多同心的薄球壳所组成的.质点 $m$ 与匀质球体间的引力势能,等于质点 $m$ 与各个球壳的引力势能之和.因此,由式(4-41)可得,在匀质球体外面,质点 $m$ 的引力势能为

$$
E _ {\mathrm{p}} = - G \frac {m m ^ {\prime}}{r} \quad (r > R)
$$

式中 $m'$ 为匀质球体的质量, $R$ 为匀质球体的半径, $r$ 为匀质球体的球心与质点 $m$ 的距离. 而球体外面质点 $m$ 所受的引力为

$$
F = - \frac {\mathrm{d} E _ {p}}{\mathrm{d} r} e _ {r} = - G \frac {m m ^ {\prime}}{r ^ {2}} e _ {r} \quad (r > R)
$$

这样,不难得出,质量分别为  $m_{1}^{\prime}$  和  $m_{2}^{\prime}$  的两匀质球体之间的引力势能和引力为

$$
E _ {\mathrm{p}} = - G \frac {m _ {1} ^ {\prime} m _ {2} ^ {\prime}}{r}
$$

$$
F = - G \frac {m _ {1} ^ {\prime} m _ {2} ^ {\prime}}{r ^ {2}} e _ {r}
$$

式中 r 为两球体球心间的距离.从上述结果可以看出,两匀质球体之间的引力,与把两球体的质量集中于球心——即视为质点之间的引力相同.

由于微积分的发明,人们不仅能计算天体间的引力,而且原则上可计算不能当作质点的物体间的引力.这样,万有引力定律不仅能研究宇宙中天体的运动,而且可研究地球上的物体由引力引起的运动.这是牛顿发明微积分的一项重大成果.

## 二、椭圆轨道的论证

开普勒给出了太阳系中行星运动的椭圆轨道,这是开普勒的最伟大的发现之一,因此他被誉为天空的制法者.作为质点间相互作用的二次方反比律的万有引力定律能否导出行星的椭圆轨道,在某种程度上决定了万有引力定律的命运.这就是1684年哈雷从牛顿那里知道,牛顿已能用万有引力定律计算出行星轨道是椭圆后,竟会产生非凡的惊喜和激动之情的缘故.

下面我们对这一问题作简略介绍.

如图 4-43 所示, 设太阳  $m'$  位于原点 O, 行星 m 位于平面极坐标系中的点 P, 它对原点 O 的位矢为 r, 而 r 与参考轴的夹角为  $\theta$ , 故点 P 的坐标为  $(r, \theta)$ .

按万有引力定律,太阳  $m'$  对行星 m 的引力为

![](images/page_163_image_2.webp)

<details>
<summary>text_image</summary>

v
P
m
aθ
eθ
ar
e_r
θ
参考轴
O
m'
</details>

图 4-43 行星的运动

$$
F = - G \frac {m ^ {\prime} m}{r ^ {2}} e _ {r}
$$

取  $c = Gm' m$ ，上式可写为

$$
F = - \frac {c}{r ^ {2}} e _ {r} \tag {4-42}
$$

另由牛顿第二定律可知,在行星的运动方程

$$
F = m a
$$

中，加速度 $a$ 为两个分矢量 $a_{r}$ 与 $a_{\theta}$ 之和，$a_{r}$ 叫径向加速度，$a_{\theta}$ 叫横向加速度，即

$$
a = a _ {r} + a _ {\theta} = a _ {r} e _ {r} + a _ {\theta} e _ {\theta}
$$

其中  $e_{r}$  为径向单位矢量, 而  $e_{\theta}$  为横向单位矢量. 这样行星的运动方程为

$$
\boldsymbol {F} = m a _ {r} \boldsymbol {e} _ {r} + m a _ {\theta} \boldsymbol {e} _ {\theta}
$$

在 dt 时间内行星的位移为 dr，如图 4-44 所示，从图中可以看出，行星的位移 dr 为径向位移  $dre_{r}$  与横向位移  $rd\theta e_{\theta}$  之和，即

$$
\mathrm{d} r = \mathrm{d} r e _ {r} + r \mathrm{d} \theta e _ {\theta}
$$

![](images/page_163_image_15.webp)

图 4-44 行星的径向速度与横向速度

按速度的定义  $v = dr/dt$ ，行星的速度为

$$
v = \frac {\mathrm{d} r}{\mathrm{d} t} = \frac {\mathrm{d} r}{\mathrm{d} t} e _ {r} + r \frac {\mathrm{d} \theta}{\mathrm{d} t} e _ {\theta} \tag {4-43}
$$

现令 $v_{r} = \frac{\mathrm{d}r}{\mathrm{d}t} e_{r},\quad v_{\theta} = r\frac{\mathrm{d}\theta}{\mathrm{d}t} e_{\theta}$

$v_{r}$  叫做行星的径向速度, $v_{\theta}$  叫做行星的横向速度.式(4-43)表明,行星在轨道上点 P 的速度为

径向速度与横向速度之和.

因为行星所受的力是指向太阳的有心力,故这个力对原点 O 的力矩为零,行星的角动量守恒,即行星的角动量为

$$
L = m r ^ {2}   \frac {\mathrm{d} \theta}{\mathrm{d} t} = \text {常量} \tag {4-44}
$$

其次,按机械能守恒定律,行星的能量为

$$
E = \frac {1}{2} m v ^ {2} - G \frac {m m ^ {\prime}}{r} = \text {常量}
$$

由式(4-43)可得

$$
v ^ {2} = \left(\frac {\mathrm{d} r}{\mathrm{d} t}\right) ^ {2} + \left(r \frac {\mathrm{d} \theta}{\mathrm{d} t}\right) ^ {2}
$$

于是,上式为

$$
E = \frac {1}{2} m \left(\frac {\mathrm{d} r}{\mathrm{d} t}\right) ^ {2} + \frac {1}{2} m r ^ {2} \left(\frac {\mathrm{d} \theta}{\mathrm{d} t}\right) ^ {2} - G \frac {m m ^ {\prime}}{r} = \text {常量} \tag {4-45}
$$

式(4-44)和式(4-45)是求解行星运动问题的基本方程.下面,我们用它们来求行星运动的轨道方程.

由式(4-45)，有

$$
\frac {\mathrm{d} r}{\mathrm{d} t} = \sqrt {\frac {2 E}{m} + \frac {2 G m ^ {\prime}}{r} - r ^ {2} \left(\frac {\mathrm{d} \theta}{\mathrm{d} t}\right) ^ {2}}
$$

另由式(4-44)，有

$$
\frac {\mathrm{d} \theta}{\mathrm{d} t} = \frac {L}{m r ^ {2}}
$$

且由于

$$
\frac {\mathrm{d} \theta}{\mathrm{d} t} = \frac {\mathrm{d} \theta}{\mathrm{d} r} \frac {\mathrm{d} r}{\mathrm{d} t} = \frac {\mathrm{d} \theta}{\mathrm{d} r} \sqrt {\frac {2 E}{m} + \frac {2 G m ^ {\prime}}{r} - \frac {L ^ {2}}{m ^ {2} r ^ {2}}}
$$

所以,由以上两式可得

$$
\frac {L / r ^ {2}}{\sqrt {2 m \left(E + G m m ^ {\prime} \frac {1}{r}\right) - \frac {L ^ {2}}{r ^ {2}}}} \mathrm{d} r = \mathrm{d} \theta
$$

上式经积分运算后,可得①

$$
\frac {1}{r} = A (1 + e \cos \theta) \tag {4-46}
$$

其中 $A = \frac{Gm'm^2}{L^2}$

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 此积分较烦琐,读者如有兴趣可参阅肖士珣编《理论力学简明教程》的第82页(高等教育出版社,1979年).</span></small>

$$
e = \left(1 + \frac {2 E L ^ {2}}{G ^ {2} m ^ {\prime 2} m ^ {3}}\right) ^ {1 / 2} \tag {4-47}
$$

式(4-46)是典型的圆锥曲线方程，e叫做偏心率.行星在太阳引力场中的轨道形状取决于偏心率e的值.我们知道，式(4-47)中L、G、 $m^{\prime}$ 、m等量的值都是正值，而行星又始终在太阳引力场中运动，其机械能E<0（因取无限远处的引力势能为零），故由式(4-47)可得e<1.由几何学的知识知道，e<1时，式(4-46)所表述的方程是椭圆方程.由此可得，行星m在太阳 $m^{\prime}$ 的引力作用下绕以太阳为焦点的椭圆轨道运动，这样我们就用万有引力定律论证了开普勒第一定律.这正是人们对二次方反比定律所期待的结果.

## \* 4-9 经典力学的成就和局限性

前述的质点力学和刚体力学都是在牛顿运动定律的基础上建立起来的.此外，在牛顿运动定律基础上人们还建立了诸如流体力学、弹性力学、结构力学等多门工程力学学科.所有这些在理论体系上都属于牛顿力学或经典力学的范畴.经典力学在物理学中较早地发展成为理论严密、体系完整、应用广泛的一门学科，并且还是经典电磁学和经典统计力学的基础.可见，经典力学的应用极为广泛，取得的成就也非常巨大.它曾促进了蒸汽机和电动机的发明，为产业革命和电力技术革命奠定了基础.当今科学技术发展很快，尤其是智能技术和信息技术正飞速发展，而材料科学已深入到分子和原子层次，形成了纳米材料技术.然而时至今日，小到微型机器人，大到宇宙飞船，经典力学还是极为重要的基础之一.而且可以肯定，在今后科学技术的发展中，它仍将发挥不可替代的作用.

但是,在经典力学不断取得辉煌成就的同时,在物理学的发展中,特别是从20世纪初叶以来,人们就已发现一些现象是与经典力学的一些概念和定律相抵触的.这说明经典力学只具有相对的真理性,或者说经典力学是有局限性的.

概括地讲,牛顿力学在20世纪受到了三次具有革命性的严重挑战,这就是1905年爱因斯坦建立的狭义相对论,1925年前后建立起来的量子力学和20世纪60年代发现的混沌现象.进入21世纪,在技术领域有望在不久的将来制成量子计算机,其在几秒内处理的信息,现在的超级计算机需要运算数百万年;人们还有望在近期内制成纳米级的机器人,获得常温下超导材料.在物质结构方面,由于新的高能加速器的建成,新的粒子希格斯玻色子已于2012年7月2日被美国费米国家加速器实验室找到.为此预言存在希格斯粒子的希格斯(P.Higgs,1929—)和恩格勒(F.Englert,1932—)两位理论物理学家,共获2013年诺贝尔物理学奖……这就向人们明确地揭示了牛顿力学局限性之所在.本节对此仅作简略的介绍,即关于物体作高速运动时的力学行为,运动规律的确定性和随机性——混沌现象,以及能量量子化的概念.至于对相对论、量子力学和原子核与基本粒子的较详细的介绍,将在本书下册第十四至十六章论及.

## 一、经典力学只适用于处理物体的低速运动问题,而不能用于处理高速运动问题

经典力学把时间和空间看作是彼此无关的；把时间和空间的基本属性也看作与物质的运动没有任何关系而是绝对的、永远不变的。这就是所谓经典力学中的“绝对时间”和“绝对空间”的观点，也称为牛顿绝对时空观。

但是,随着物理学的发展,特别是19世纪末有了新的实验发现,结果使经典力学和经典电磁理论遇到了很大的困难,牛顿的绝对时空观和建立在这一基础上的经典力学开始陷入了无法解决某些问题的困境.

在这种情况下,20世纪初的1905年,爱因斯坦提出了狭义相对论.这一理论描述了一种新的时空观,认为时间和空间是相互联系的,而且时间的流逝和空间的延拓也与物质和运动有不可分割的联系.例如运动物体的长度和所经历的时间,就与它相对于惯性系的运动速度有密切的关联,这种关联在物体的速度v接近光速c时尤为显著①.下面我们仅概略地介绍几个力学中的物理量在高速运动与低速运动时的差异.

## 1. 高速运动时速度的相对性

如图 4-45 所示,有两个惯性参考系 S 和 S', 它们的 Ox 轴和  $Ox'$  轴相重合, Oy 轴与  $Oy'$  轴

相平行, $Oz$ 轴与 $Oz'$ 轴亦平行.其中 $\mathrm{S}'$ 系沿 $Ox$ 轴以速度 $v_{x}$ 相对S系运动.若在 $\mathrm{S}'$ 系中有一质点 $P$, 以速度 $u_{x}'$ 沿 $Ox'$ 轴运动, 则这个质点在S系中沿 $Ox$ 轴运动的速度 $u_{x}$ 是多少呢? 按照爱因斯坦的狭义相对论可知②

$$
u _ {x} = \frac {u _ {x} ^ {\prime} + v _ {x}}{1 + \frac {u _ {x} ^ {\prime} v _ {x}}{c ^ {2}}} \tag {4-48}
$$

式中 c 为光速. 上式为狭义相对论的速度变换式, 也称为洛伦兹速度变换式.

![](images/page_166_image_11.webp)

<details>
<summary>text_image</summary>

y S y' S'
v_x
P
O O' xx'
z z'
</details>

图4-45 速度的相对性

如果质点 $P$ 在 $S'$ 系中的速度远小于光速，即 $u_x' \ll c$，那么式(4-48)中，$1 + (u_x' v_x)/c^2 \approx 1$. 于是，由式(4-48)有

$$
u _ {x} = u _ {x} ^ {\prime} + v _ {x} \tag {4-49}
$$

此式即第一章第1-3节所提到的伽利略速度变换式.显然式(4-49)所表达的经典力学的伽利略速度变换式,是洛伦兹速度变换式在 $u_{x}^{\prime}<c$ 时的近似情形.这也表明,经典力学关于不同惯性参考系间的速度变换式,并没有正确地表达出物体运动间的时空关系;它只能近似地(尽管是相当令人满意的近似)适用于质点的速度远小于光速时的低速运动情况.当质点的运动速度可与光速相比较时,式(4-49)就根本不适用了,此时必须用式(4-48)来进行惯性参

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 参见本书下册第十四章第 14-3 节狭义相对论的基本原理和洛伦兹变换式.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 参见本书下册第十四章第 14-3 节洛伦兹速度变换式.</span></small>

考系间的速度变换.

## 2. 高速运动时的动量和质量

在经典力学中,质量为  $m_{0}$  、速度为 v 的质点的动量为  $p = m_{0}v$ . 但是, 当质点的速度 v 接近于光速 c 时, 爱因斯坦的狭义相对论则指出, 质点的动量应为

$$
p = \frac {m _ {0} v}{\left(1 - \frac {v ^ {2}}{c ^ {2}}\right) ^ {1 / 2}} \tag {4-50}
$$

若质点的速度 $v$ 远小于光速 $c$, 即 $v \ll c$, 则上式中的二项式 $(1 - v^2 / c^2)^{-1/2} \approx 1$ ①. 于是, 由式(4-50)可得, 在远小于光速的低速运动情况下, 质点的动量为

$$
p = m _ {0} v \tag {4-51}
$$

这就是经典力学中的动量表达式.它是在 $v \ll c$ 时,狭义相对论性动量式(4-50)的近似情形.

由式(4-50)可知,质点在高速运动时的质量为

$$
m = \frac {m _ {0}}{\left(1 - \frac {v ^ {2}}{c ^ {2}}\right) ^ {1 / 2}} \tag {4-52}
$$

式中 $m_0$ 称为静质量, $m$ 可称为动质量或相对论性质量. 从式(4-52)可以看出, 质点的质量是依赖于其运动速度的, 也就是说, 物质的基本属性是与运动紧密相连的. 只有在 $v \ll c$ 时, $m \approx m_0$, 质点的质量才可近似视为常量, 这就是经典力学中将物体的质量视为常量, 而与实际情况没有可察觉差异的缘故. 然而, 现代已有许多粒子加速器可使电子、质子等微观粒子的速度达到 $0.8c$ 以上, 这时粒子的质量就必须用式(4-52)来表述了.

## 3. 高速运动时的动能

在经典力学中, 质量为  $m_{0}$  、速度为 v 的质点, 其动能为  $\frac{1}{2}m_{0}v^{2}$ . 但是, 当质点的速度 v 接近于光速 c 时, 狭义相对论指出质点的动能应为

$$
E _ {\mathrm{k}} = m _ {0} c ^ {2} \left[ \frac {1}{\left(1 - \frac {v ^ {2}}{c ^ {2}}\right) ^ {1 / 2} - 1} \right] \tag {4-53}
$$

由前面的脚注①可得 $\left(1-v^{2}/c^{2}\right)^{-1/2}=1+\frac{1}{2}\frac{v^{2}}{c^{2}}+\frac{3}{8}\frac{v^{4}}{c^{4}}+\cdots$ ，将它代入式(4-53)，可得

$$
E _ {\mathrm{k}} = m _ {0} c ^ {2} \left(\frac {1}{2} \frac {v ^ {2}}{c ^ {2}} + \frac {3}{8} \frac {v ^ {4}}{c ^ {4}} + \dots\right) \approx \frac {1}{2} m _ {0} v ^ {2} \left(1 + \frac {3}{4} \frac {v ^ {2}}{c ^ {2}}\right) \tag {4-54}
$$

若质点的速度 $v$ 远小于光速 $c$, 即 $v << c$, 那么式 (4-54) 中的 $(1 + 3v^2 / 4c^2) \approx 1$. 于是, 由式 (4-54) 可得

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 二项式 $(1-x^{2})^{-1/2}$ 在 $x^{2}\ll1$ 的情形下，可展开为 $\left(1+\frac{1}{2}x^{2}+\frac{1\times3}{2\times4}x^{4}+\frac{1\times3\times5}{2\times4\times6}x^{6}+\cdots\right)$ . 现 x=v/c，且 $v\ll c$ ，所以可有 $(1-v^{2}/c^{2})^{-1/2}\approx1$ .</span></small>

$$
E _ {\mathrm{k}} \approx \frac {1}{2} m _ {0} v ^ {2} \tag {4-55}
$$

这就是经典力学的动能表达式.它是在 $v \ll c$ 时,狭义相对论性动能式(4-53)的近似情形.

现在我们来考虑这样一个问题:如果一个物体以声速运动,即  $v=300\ m\cdot s^{-1}$ , 这时物体的动能是必须用狭义相对论的动能式(4-54)来计算呢, 还是可以用经典力学的动能式(4-55)来计算? 在日常生活中,  $300\ m\cdot s^{-1}$  这个速度是不算小的了, 如火车以这个速度运行, 1 小时多一些就可从南京到达北京了. 但这个速度与光速  $(3\times10^{8}\ m\cdot s^{-1})$  相比那就小得多了, 有  $v^{2}/c^{2}\approx10^{-12}$ . 将它代入式(4-54), 得

$$
E _ {\mathrm{k}} \approx \frac {1}{2} m _ {0} v ^ {2} \left[ 1 + \frac {3}{4} \left(\frac {3 \times 1 0 ^ {2}}{3 \times 1 0 ^ {8}}\right) ^ {2} \right] \approx \frac {1}{2} m _ {0} v ^ {2} (1 + 1 0 ^ {- 1 2})
$$

显然， $10^{-12}$ 与1相比较完全可以略去不计。顺便指出，某些电子速度达到 $10^{6}\ m\cdot s^{-1}$ ，但其动能也完全可以用经典力学动能表达式来计算，而不会发生不能允许的误差。读者可以试算一下。

## 4. 质量与能量之间的关系

从狭义相对论还可以得出另一重要结果,即质量与能量的关系:

$$
E = m c ^ {2} \tag {4-56}
$$

式中 E 是物体的能量, m 是物体的质量, c 是光速, 上式又可写成

$$
m = \frac {E}{c ^ {2}}
$$

这个关系式深刻地反映了物质与其运动的不可分割性；有质量必有能量，有能量必有质量，任何物质都具有质量和与之相对应的能量.

应当指出,质量和能量是表示物质不同属性的物理量,质能关系式给出的是它们之间的联系.它说明,质量和能量并不是相互独立的量,物质有什么样的运动状态,它就必然具有与之相应的质量和能量.因此,任何能量的改变同时有对应的质量的改变,或任何质量的改变同时必有相应的能量的改变.也就是说,这两种改变永远是同时发生的.我们不能把质量与能量的这种联系误解为质量与能量间的相互转变.

由式(4-56)可得物体的质量有  $\Delta m$  的变化时, 其能量的相应变化为

$$
\Delta E = c ^ {2} \Delta m \tag {4-57}
$$

下面我们举一个例子,以说明上式的应用.设太阳每秒向外辐射的能量为  $4 \times 10^{26}$  J,那么太阳因对外辐射而每秒减少的质量为

$$
\Delta m = \frac {\Delta E}{c ^ {2}} = \frac {4 \times 1 0 ^ {2 6}}{(3 \times 1 0 ^ {8}) ^ {2}} \mathrm{kg} \approx 4 \times 1 0 ^ {9} \mathrm{kg}
$$

这样,太阳因辐射而每年减少的质量约为  $1.3 \times 10^{17}$  kg. 据估计太阳的质量约为  $2.0 \times 10^{30}$  kg, 那么, 因对外辐射能量, 太阳在 1 年内减少的质量与原有质量的比率约为  $6.5 \times 10^{-14}$ . 可见, 太阳因辐射而每年减少的质量是很少很少的, 或者说若太阳一直按此规模向外辐射, 它将能持续  $10^{12}$  年 (1 万亿年) 以上.

## 二、确定性与随机性

经典力学的研究对象是宏观低速运动的物体,遵循的研究思想是确定论.所谓确定论是指:如果我们知道物体初始的运动状态(即 $r_{0}$ 和 $v_{0}$ ),又知道物体在运动过程中的受力情况,那么,就可以根据牛顿运动定律列出物体的运动方程,从而可以确知物体在任意时刻的运动状态(即r和v).换句话说,经典力学认为,运动物体今后的行为,是由过去(或现在)的运动状态以及物体所受的作用力决定的,这就是牛顿力学(或经典力学)的确定性.事实上,确定性取得了大量令人感动的成就,特别是对哈雷彗星回归时间的预测、海王星的发现、宇宙飞船与空间站的对接和返回地球等这样一系列的大课题,都得到完美的解决.正因为经典力学的确定性取得了如此辉煌的成就,于是有人就认为,如果得知所有作用于物体系统的力,而且知道组成这个系统所有物体的初始状态,那么,大到宇宙,小到分子、原子的运动都可以凝聚到经典力学之中,也就是说,不仅机械运动,而且分子热运动、原子运动等都可以涵盖在牛顿力学的确定性之中,而没有什么事是不能被确知的.在相当一段时期里,特别是19世纪中叶以前,许多人认为牛顿力学确定性的观点是绝无疑义的.

然而事实上,物体的运动并非都是只按照确定性进行的,在许多情况下,物体的运动还表现出相当明显的偶然性、随机性.也就是说,像经典力学那样仅仅承认运动规律的必然性是不够的;绝对的确定性并不足以囊括运动规律的全部内容.例如,即使初始条件给定的抛体,它的运动轨迹仍然是多变的.表现物体运动随机性的最典型的例子是布朗运动.图4-46是藤黄粒子在水中运动的轨迹图线.从图中可看到藤黄粒子的轨迹是一些无规则的折线.这表明,藤黄粒子的运动除了与其起始运动状态以及所受的浮力、黏性力有关外,更重要的是与水分子对其碰撞有关.由于水分子对藤黄粒子碰撞的偶然性,藤黄粒子因碰撞而受到冲力的大小和方向也都具有偶然性.这就告诉我们,藤黄粒子在水中运动轨迹的无规性,既反映了确定性,又反映了随机性.或者说藤黄粒子的运动既不是完全确定性的,也不是完全随机性的.由此可见,自然界存在的运动应是确定性和随机性兼而有之的.人们把确定性运动具有的这种不确定性的现象称为混沌①.

![](images/page_169_image_4.webp)

<details>
<summary>natural_image</summary>

Abstract geometric line drawing on grid background, no text or symbols present
</details>

图 4-46 藤黄粒子在水中运动的随机性

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 有关这方面的知识,可参阅蔡枢等编《大学物理(当代物理前沿专题部分)》(第2版)的“混沌现象”(高等教育出版社,2004年).</span></small>

在自然界中混沌现象是很普遍的,除了上面所述的以外,还有许多.例如,给定摆长的单摆的运动是遵守牛顿力学方程的,但其周期常因偶然的因素影响而在一定范围内振荡①;甚至有人说墨西哥的飓风,也许只是由于一只蝴蝶拍一下翅膀而引起的.混沌虽是20世纪60年代才被提出的,然而混沌的研究对象却已远远超出物理学的范围.生物学、天文学、社会学等领域内的一些现象都显示出混沌的存在.

## 三、能量的连续性与能量量子化

经典力学是在研究宏观物体(在 $v \ll c$ 时)的机械运动时总结出来的.在经典力学中,物体

的运动状态是用它的位置和动量(或速度)来描述的,而且物体的位置和动量在任何时刻都可具有各种可能的数值,即它们的变化是连续的.由此可知,在经典力学中,物体的能量变化亦是连续的.这就是经典力学的能量连续性.在生活中,这方面的例子很多.如图4-47所示,一单摆开始时,其摆角为 $\theta_{0}$ ,然后任其自由摆动.由于在运动过程中受到空气阻力等耗散力做功,单摆的能量连续不断地减少,从而其摆角也连续不断地减小,直至能量全部耗散掉,摆角为零.

1900 年以前,能量连续性一直没有遇到有力的挑战.可是刚进入 20 世纪,普朗克在说明黑体辐射的规律时,就首先冲破了能量连续性这一传统观念的束缚,提出了能量量子化的设想②,并因此而

![](images/page_170_image_7.webp)

<details>
<summary>text_image</summary>

θ₀
θ
</details>

图 4-47 经典力学的单摆能量的连续性

获得诺贝尔物理学奖.他认为基元频率为  $\nu$  的一维振子的能量,只能是其基元能量  $h\nu$  的整数倍,即

$$
E = n h \nu \quad (n = 0, 1, 2, 3, \dots) \tag {4-58}
$$

式中 $h$ 称为普朗克常量. 按照普朗克的说法, 基元频率为 $\nu$ 的一维振子的能量是不连续的, 而是量子化的. 普朗克运用上述设想解决了当时经典物理学遇到的一个重大难题——“紫外灾难”. 在一般计算时, 取 $h = 6.63 \times 10^{-34} \mathrm{~J} \cdot \mathrm{s}$, 这个值是非常小的. 对宏观领域的谐振子来说, 如能引起人们听觉的最高频率约为 $\nu = 20000 \mathrm{~Hz}$. 那么, 具有 $\nu = 20000 \mathrm{~Hz}$ 的一维谐振子的基元能量为 $h\nu = 6.63 \times 10^{-34} \times 20000 \mathrm{~J} = 1.33 \times 10^{-29} \mathrm{~J}$. 这个能量值确实是太小了. 因此, 声波的能量变化就可视为是连续变化的. 然而, 当我们深入到微观领域中时, 能量量子化却是不能不考虑的了. 在普朗克提出能量量子化之后不久, 1905 年, 爱因斯坦在研究光与物质相互作用时, 他更前进了一步, 提出光是由光子组成的学说, 并指出光子的能量为 $\varepsilon = h\nu$. 爱因斯坦据此完满地解释了光电效应现象, 并因此而获得诺贝尔物理学奖. 不久, 1913 年, 玻尔提出了原子的能级概念, 即原子能量的高低犹如阶梯那样是不连续的, 而是量子化的. 他还提出当原子从高能级 $E_{i}$ 向低能级 $E_{f}$ 跃迁时, 发射出的光子的能量为

$$
h \nu = E _ {\mathrm{i}} - E _ {\mathrm{f}} \tag {4-59}
$$

据此玻尔解释了氢原子光谱的规律性.这是运用能量量子化思想的又一重大成果.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 有关大角度单摆所引起的混沌现象,可参见本书下册第九章第9-8节.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 参见本书下册第十五章第15-1节.</span></small>

能量量子化是微观粒子的重要性质之一.它指出经典力学不能用来描述像电子、光子、质子等微观粒子的运动.这样,继狭义相对论之后,德布罗意、薛定谔等人的工作逐步建立了符合微观粒子特点的新的力学——量子力学①.

量子力学还指出,描述物体(微观粒子)运动状态的位置和动量相互有联系,但不能同时精确确定,而且一般作不连续的变化.对于诸如电子、光子等微观粒子,一般要用量子力学来描述它们的运动规律.但是,对于宏观物体,用量子力学和用经典力学所得的结果则相差极微.所以说,经典力学一般不适用于微观粒子,而只适用于宏观物体.

由上可知,以牛顿运动定律为基础建立起来的经典力学,只对宏观物体,且其运动速度比较小时才适用.幸而,在一般工程技术问题中,物体的运动速度与光速相比都很小,而且如果采取适当修正,以尽可能减小由随机性带来的不确定度,那么经典力学是可以适用的.不仅如此,人们完全有理由相信,经典力学还会在科学技术的新进展中继续发挥其处理问题简捷的特长,取得更大的成就.

## 问题

4-1 以恒定角速度转动的飞轮上有两个点,一个点在飞轮的边缘,另一个点在转轴与边缘之间的一半处.试问:在时间  $\Delta t$  内,哪一个点运动的路程较长?哪一个点转过的角度较大?哪一个点具有较大的线速度、角速度、线加速度和角加速度?

4-2 如果一个刚体所受合外力为零,其合外力矩是否也一定为零?如果一个刚体所受合外力矩为零,其合外力是否也一定为零?

\* 4-3 在某一瞬时,物体在力矩作用下,其角速度可以为零吗?其角加速度可以为零吗?

4-4 两个飞轮,一个是木制的,周围镶上铁制的轮缘,另一个是铁制的,周围镶上木制的轮缘.若这两个飞轮的半径相同,总质量相等,以相同的角速度绕通过飞轮中心的轴转动,哪一个飞轮的动能较大?

4-5 为什么质点系动能的改变不仅与外力有关,而且也与内力有关,而刚体绕定轴转动动能的改变只与外力矩有关,而与内力矩无关呢?

4-6 斜面与水平面的夹角为 $\theta$. 在斜面上分别放置一个薄圆盘和一个细圆环, 它们的质量均为 $m$、半径均为 $R$. 它们分别从斜面上同一点自由向下作无滑动滚动. 试问它们滚到斜面底部时的角加速度、角速度是否相同? 它们边缘上一点的线加速度和线速度是否相同? 其原因何在?

4-7 对一个绕定轴转动的刚体来说,如果它受到两个外力的合力为零,这两个力的力矩也为零吗?反之,如两外力的力矩为零,它们的合力也为零吗?

4-8 两个质量和半径均相同的轮子,一个为质量均匀分布的圆盘形,另一个为质量均匀分布的圆环形.它们的转轴均通过中心且垂直于盘面或环面.如果它们的角动量相同,哪个转得快些?如果它们的角速度相同,哪个角动量要大些呢?

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 有关量子力学简介的内容,可参见本书下册第十五章第15-8节.</span></small>

4-9 一人手持长为 $l$ 的棒的一端打击岩石, 但又要避免手受到剧烈的冲击. 请问: 此人应当用棒的哪一点去打击岩石?

4-10 开普勒第二定律指出:“太阳系里的行星在椭圆轨道上运动时，在相等的时间内，太阳到行星的位矢扫过的面积是相等的。”你能用质点的角动量守恒定律予以证明吗？

4-11 如果一个质点系的总角动量等于零,能否说此质点系中每一个质点都是静止的?如果一个质点系的总角动量为一常量,能否说作用在质点系上的合外力为零?

4-12 一人坐在角速度为 $\omega_0$ 的转台上, 手持一个旋转着的飞轮, 其转轴垂直地面, 角速度为 $\omega'$. 如果突然使飞轮的转轴倒转, 将会发生什么情况? 设转台和人的转动惯量为 $J$, 飞轮的转动惯量为 $J'$.

4-13 下面几个物理量中,哪些与原点的选择有关,哪些与原点的选择无关:(1)位矢;(2)位移;(3)速度;(4)角动量.

4-14 卫星绕地球运动.设想卫星上有一个窗口,此窗口背离地球.若欲使卫星中的宇航员依靠自己的能力,从窗口看到地球,这位宇航员怎样做才能使窗口朝向地球呢?

\*4-15 一密度均匀的小球,沿两个高度相同、倾角不同的斜面无滑动地滚下.在这两种情况下,它们到达斜面底部的速率是否相同?

4-16 图 4-2 中的圆盘在平面上滚动时, 若以圆盘与平面的接触点来计算, 其动能为多少?

\*4-17 水在截面均匀的管中流动,若改变管的方位,会不会影响各截面处的流速?

4-18 在时间 $\Delta t$ 内, 组合刚体的定轴转动惯量由 $J_{1}$ 变为 $J_{2}$, 转速由 $\omega_{1}$ 变为 $\omega_{2}$. 由角动量定理可知, 合外力矩 $M$ 的冲量为 $\int_{t_{1}}^{t_{2}} M \mathrm{d}t = J_{2} \omega_{2} - J_{1} \omega_{1}$, 即式 (4-22b) 成立. 那么, 请思考在同样情况下, 合外力矩所做的功是否可写为 $\int_{\theta_{1}}^{\theta_{2}} M \mathrm{d}\theta = \frac{1}{2} J_{2} \omega_{2}^{2} - \frac{1}{2} J_{1} \omega_{1}^{2}$, 即式 (4-28) 是否还成立?

## 习题

4-1 两个力作用在一个有固定转轴的刚体上:

(1) 这两个力都平行于轴作用时, 它们对轴的合力矩一定是零;
(2) 这两个力都垂直于轴作用时, 它们对轴的合力矩可能是零;
(3) 当这两个力的合力为零时, 它们对轴的合力矩也一定是零;
(4) 当这两个力对轴的合力矩为零时, 它们的合力也一定是零.

对上述说法,下述判断正确的是().

(A) 只有(1)是正确的

(B) (1)、(2) 正确，(3)、(4) 错误

(C)(1)、(2)、(3)都正确,(4)错误

(D)(1)、(2)、(3)、(4)都正确

4-2 关于力矩有以下几种说法:

(1) 对某个定轴转动刚体而言, 内力矩不会改变刚体的角加速度;

(2) 一对作用力和反作用力对同一轴的力矩之和必为零；
(3) 质量相等, 形状和大小不同的两个刚体, 在相同力矩的作用下, 它们的运动状态一定相同.

对上述说法,下述判断正确的是().

(A) 只有(2)是正确的

(B) (1)、(2) 是正确的

(C)(2)、(3)是正确的

(D) (1)、(2)、(3)都是正确的

4-3 均匀细棒 $OA$ 可绕通过其一端 $O$ 而与棒垂直的水平固定光滑轴转动, 如图所示, 今使棒从水平位置由静止开始自由下落, 在棒摆到竖直位置的过程中, 下述说法正确的是( ).

(A) 角速度从小到大, 角加速度不变

(B) 角速度从小到大, 角加速度从小到大

(C) 角速度从小到大, 角加速度从大到小

(D) 角速度不变, 角加速度为零

![](images/page_173_image_15.webp)

<details>
<summary>text_image</summary>

O
A
</details>

习题4-3图

![](images/page_173_image_17.webp)

<details>
<summary>text_image</summary>

m
O
m
</details>

习题4-4图

4-4 一圆盘绕通过盘心且垂直于盘面的水平轴转动,轴承间摩擦不计.如图所示,射来两个质量相同、速度大小相同、方向相反并在一条直线上的子弹,它们同时射入圆盘并且留在盘内,在子弹射入后的瞬间,对于圆盘和子弹系统的角动量 L 以及圆盘的角速度  $\omega$ , 则().

(A) L 不变,  $\omega$  增大

(B) 两者均不变

(C) L 不变,  $\omega$  减小

(D) 两者均不确定

4-5 假设卫星环绕地球中心作椭圆运动,则在运动过程中,卫星对地球中心的().

(A) 角动量守恒, 动能守恒

(B) 角动量守恒, 机械能守恒

(C) 角动量不守恒, 机械能守恒

(D) 角动量不守恒, 动量也不守恒

(E) 角动量守恒, 动量也守恒

4-6 一汽车发动机曲轴的转速在 $12\mathrm{s}$ 内由 $1.2\times 10^{3}\mathrm{r}\cdot \mathrm{min}^{-1}$ 均匀地增加到 $2.7\times$ $10^{3}\mathrm{r}\cdot \mathrm{min}^{-1}$. (1) 求曲轴转动的角加速度; (2) 在此时间内, 曲轴转了多少圈?

4-7 某种电动机启动后转速随时间的变化关系为 $\omega = \omega_0(1 - \mathrm{e}^{-t / \tau})$，式中 $\omega_0 = 9.0\mathrm{rad}\cdot \mathrm{s}^{-1},\tau = 2.0\mathrm{s}$. 求:(1) $t = 6.0\mathrm{s}$ 时的转速；(2) 角加速度随时间的变化规律；(3) 启动后 $6.0\mathrm{s}$ 内转过的圈数.

4-8 水分子的形状如图所示.从光谱分析得知水分子对 $AA'$ 轴的转动惯量 $J_{AA'} = 1.93 \times 10^{-47} \mathrm{~kg} \cdot \mathrm{m}^2$, 对 $BB'$ 轴的转动惯量 $J_{BB'} = 1.14 \times 10^{-47} \mathrm{~kg} \cdot \mathrm{m}^2$. 试由此数据和各原子的质量求出氢和氧原子间的距离 $d$ 和夹角 $\theta$. 假设各原子都可视为质点.

4-9 一飞轮由一直径为 $30\mathrm{cm}$, 厚度为 $2.0\mathrm{cm}$ 的圆盘和两个直径都为 $10\mathrm{cm}$, 长为 $8.0\mathrm{cm}$ 的共轴圆柱体组成, 设飞轮的密度为 $7.8 \times 10^{3} \mathrm{~kg} \cdot \mathrm{m}^{-3}$, 求飞轮对轴的转动惯量.

4-10 如图所示, 圆盘的质量为 $m$, 半径为 $R$. 求: (1) 以 $O$ 为中心, 将半径为 $R/2$ 的部分挖去, 剩余部分对 $OO$ 轴的转动惯量; (2) 剩余部分对 $O'O'$ 轴 (即通过圆盘边缘且平行于盘中心轴) 的转动惯量.
4-11 一燃气轮机在试验时, 燃气作用在涡轮上的力矩为 $2.03 \times 10^{3} \mathrm{~N} \cdot \mathrm{m}$, 涡轮的转动惯量为 $25.0 \mathrm{~kg} \cdot \mathrm{m}^{2}$. 当轮的转速由 $2.80 \times 10^{3} \mathrm{r} \cdot \mathrm{min}^{-1}$ 增大到 $1.12 \times 10^{4} \mathrm{r} \cdot \mathrm{min}^{-1}$ 时, 所经历的时间 $t$ 为多少?

![](images/page_174_image_5.webp)

<details>
<summary>text_image</summary>

B
H
d
θ
A'
O
θ
A
d
B'
H
</details>

习题4-8图

![](images/page_174_image_7.webp)

<details>
<summary>text_image</summary>

O'
R
m
O'
O
</details>

习题4-10图

![](images/page_174_image_9.webp)

<details>
<summary>text_image</summary>

RA
O
</details>

习题4-12图

4-12 用落体观察法测定飞轮的转动惯量, 是将半径为 R 的飞轮支承在 O 点上, 然后在绕过飞轮的绳子的一端挂一质量为 m 的重物, 令重物以初速度零开始下落, 并带动飞轮转动, 如图所示. 记下重物下落的距离和时间, 就可算出飞轮的转动惯量. 试写出它的计算式. (假设轴承间无摩擦.)
4-13 如图所示, 质量  $m_{1}=16\ kg$  的实心圆柱体 A, 其半径为  $r=15\ cm$ , 可以绕其固定水平轴转动, 阻力忽略不计. 一条轻的柔绳绕在圆柱体上, 其另一端系一个质量为  $m_{2}=8.0\ kg$  的物体 B, 求: (1) 物体 B 由静止开始下降 1.0 s 后的距离; (2) 绳的张力.
4-14. 质量为 $m_{1}$ 和 $m_{2}$ 的两物体A、B分别悬挂在如图所示的组合轮两端.设两轮的半径分别为 $R$ 和 $r$, 两轮的转动惯量分别为 $J_{1}$ 和 $J_{2}$, 轮与轴承间的摩擦力略去不计, 绳的质量也略去不计.试求两物体的加速度和绳的张力.

![](images/page_174_image_15.webp)

<details>
<summary>text_image</summary>

A
B
</details>

习题4-13图

![](images/page_174_image_17.webp)

<details>
<summary>text_image</summary>

Diagram of a pulley system with labeled components A and B, showing force application at point K
</details>

习题4-14图

4-15 如图所示装置, 定滑轮的半径为 $r$, 绕转轴的转动惯量为 $J$, 滑轮两边分别悬挂质量为 $m_{1}$ 和 $m_{2}$ 的物体 A、B.A 置于倾角为 $\theta$ 的斜面上, 它和斜面间的摩擦因数为 $\mu$, 若 B 向下作加速运动, 求: (1) 其下落的加速度; (2) 滑轮两边绳子的张力. (设绳的质量及伸长均不计, 绳与滑轮间无滑动, 滑轮轴光滑.)
4-16 如图所示, 飞轮的质量为 $60 \mathrm{~kg}$, 直径为 $0.50 \mathrm{~m}$, 转速为 $1.0 \times 10^{3} \mathrm{r} \cdot \mathrm{min}^{-1}$. 现用闸瓦制动使其在 $5.0 \mathrm{~s}$ 内停止转动, 求制动力 $F$. 设闸瓦与飞轮之间的摩擦因数 $\mu = 0.40$, 飞轮的质量全部分布在轮缘上.
4-17 一半径为 $R$、质量为 $m$ 的匀质圆盘，以角速度 $\omega$ 绕其中心轴转动，现将它平放在一水平板上，盘与板表面的摩擦因数为 $\mu$.（1）求圆盘所受的摩擦力矩；（2）问经过多少时间后，圆盘才能停止转动？
4-18 如图所示,一通风机的转动部分以初角速度  $\omega_{0}$  绕其轴转动,空气的阻力矩与角速度成正比,比例系数 c 为一常量.若转动部分对其轴的转动惯量为 J,问:(1) 经过多少时间后其角速度减少为初角速度的一半? (2) 在此时间内共转过多少圈?

![](images/page_175_image_7.webp)

<details>
<summary>text_image</summary>

A
θ
B
</details>

习题4-15图

![](images/page_175_image_9.webp)

<details>
<summary>text_image</summary>

0.50 m
0.75 m
F
ω
O
</details>

习题4-16图

![](images/page_175_image_11.webp)

<details>
<summary>natural_image</summary>

Circular diagram of a three-blade fan or impeller with rotational direction labeled ω₀ (no text or symbols beyond basic geometry)
</details>

习题4-18图

4-19 如果质点在  $r=(-3.5i+1.4j)$  m 的位置时的速度为  $v=(-2.5i-6.3j)$  m·s $^{-1}$ ，求此质点对坐标原点的角动量。已知质点的质量为 4.1 kg。
4-20 如图所示,一长为 $2l$ 的细棒 $AB$, 其质量不计, 它的两端牢固地连接着质量各为 $m$ 的小球, 棒的中点 $O$ 焊接在竖直轴 $z$ 上, 并且棒与 $z$ 轴成 $\alpha$ 角. 若棒在外力作用下绕 $z$ 轴 (正向为竖直向上) 以角速度 $\omega = \omega_0(1 - e^{-t})$ 转动, 其中 $\omega_0$ 为常量, 求: (1) 棒与两球构成的系统在 $t$ 时刻对 $z$ 轴的角动量; (2) 在 $t = 0$ 时刻系统所受外力对 $z$ 轴的合外力矩.
4-21 一质量为 $m'$、半径为 $R$ 的均匀圆盘，绕通过其中心且与盘面垂直的水平轴以角速度 $\omega$ 转动。若在某时刻，一质量为 $m$ 的小碎块从盘边缘裂开，且恰好沿竖直方向上抛，问它可能到达的高度是多少？破裂后圆盘的角动量为多少？
4-22 在光滑的水平面上有一木杆, 其质量  $m_{1}=1.0\ kg$ , 长 l=40 cm, 可绕通过其中点并与之垂直的轴转动. 一质量为  $m_{2}=10\ g$  的子弹, 以  $v=2.0\times10^{2}\ m\cdot s^{-1}$  的速度射入杆端, 其方向与杆及轴正交. 若子弹陷入杆中, 试求所得到的角速度.
4-23 半径分别为  $r_{1}$ 、 $r_{2}$  的两个薄伞形轮，各自对通过盘心且垂直盘面转轴的转动惯量为  $J_{1}$  和  $J_{2}$ . 开始时轮 I 以角速度  $\omega_{0}$  转动，与轮 II 成正交啮合后（如图所示），两轮的角速度分别为多少？

![](images/page_176_image_2.webp)

<details>
<summary>text_image</summary>

z
ω
α
O
l
A
m
l
B
m
</details>

习题4-20图

![](images/page_176_image_4.webp)

<details>
<summary>text_image</summary>

I
ω₀
r₁
r₂
II
</details>

习题4-23图

4-24 一质量为 $20.0 \mathrm{~kg}$ 的小孩, 站在一半径为 $3.00 \mathrm{~m}$ 、转动惯量为 $450 \mathrm{~kg} \cdot \mathrm{m}^{2}$ 的静止水平转台边缘上, 此转台可绕通过转台中心的竖直轴转动, 转台与轴间的摩擦不计. 如果小孩相对转台以 $1.00 \mathrm{~m} \cdot \mathrm{s}^{-1}$ 的速率沿转台边缘行走, 求转台的角速度.
4-25 一转台绕其中心的竖直轴以角速度 $\omega_0 = \pi \mathrm{rad} \cdot \mathrm{s}^{-1}$ 转动，转台对转轴的转动惯量为 $J_0 = 4.0 \times 10^{-3} \mathrm{~kg} \cdot \mathrm{m}^2$。今有砂粒以 $Q = 2t$（$Q$ 的单位为 $\mathrm{g} \cdot \mathrm{s}^{-1}, t$ 的单位为 s）的流量竖直落至转台，并黏附于台面形成一圆环，若环的半径为 $r = 0.10 \mathrm{~m}$，求砂粒下落 $t = 10 \mathrm{~s}$ 时转台的角速度。
4-26 为使运行中的飞船停止绕其中心轴转动,可在飞船的侧面对称地安装两个切向

控制喷管(如图所示)，利用喷管高速喷射气体来制止旋转.若飞船绕其中心轴的转动惯量为 $J=2.0\times10^{3}\ kg\cdot m^{2}$ ，旋转的角速度为 $\omega=0.2\ rad\cdot s^{-1}$ ，喷口与轴线之间的距离为 $r=1.5\ m$ ；喷气以恒定的流量 $Q=1.0\ kg\cdot s^{-1}$ 和速率 $u=50\ m\cdot s^{-1}$ 从喷口喷出.问为使该飞船停止旋转，喷气应喷射多长时间？

![](images/page_176_image_11.webp)

<details>
<summary>text_image</summary>

ω
r
</details>

习题4-26图

4-27 一位滑冰者伸开双臂以 $1.0 \mathrm{r} \cdot \mathrm{s}^{-1}$ 绕身体中心轴转动, 此时她的转动惯量为 $1.44 \mathrm{~kg} \cdot \mathrm{m}^{2}$. 为了增加转速, 她收起了双臂, 转动惯量变为 $0.48 \mathrm{~kg} \cdot \mathrm{m}^{2}$. 求: (1) 她收起双臂后的转速; (2) 她收起双臂前后绕身体中心轴转动的转动动能.
4-28 一质量为 $m'$、半径为 $R$ 的转台以角速度 $\omega_{\mathrm{a}}$ 转动，转轴的摩擦略去不计，(1) 有一质量为 $m$ 的蜘蛛竖直地落在转台边缘上，此时转台的角速度 $\omega_{\mathrm{b}}$ 为多少？(2) 若蜘蛛随后慢慢地爬向转台中心，当它离转台中心的距离为 $r$ 时，转台的角速度 $\omega_{\mathrm{c}}$ 为多少？设蜘蛛下落前距离转台很近.
4-29 一质量为 $1.12 \mathrm{~kg}$, 长为 $1.0 \mathrm{~m}$ 的均匀细棒, 支点在棒的上端点, 开始时棒自由悬挂. 当以 $100 \mathrm{~N}$ 的力打击它的下端点, 打击时间为 $0.02 \mathrm{~s}$ 时, 若打击前棒是静止的, 求: (1) 打击时其角动量的变化; (2) 棒的最大偏转角.
4-30 我国 1970 年 4 月 24 日发射的第一颗人造地球卫星, 其近地点为 $4.39 \times 10^{5} \mathrm{~m}$, 远地点为 $2.38 \times 10^{6} \mathrm{~m}$. 试计算卫星在近地点和远地点的速率. (设地球半径为 $6.38 \times 10^{6} \mathrm{~m}$.)

\* 4-31 地球对自转轴的转动惯量为 $0.33m_{\mathrm{E}}R^{2}$, 其中 $m_{\mathrm{E}}$ 为地球的质量, $R$ 为地球的半径. (1) 求地球自转时的动能; (2) 由于潮汐的作用, 地球自转的角速度逐渐减小, 1 年内自转周期增加 $3.5 \times 10^{-5} \mathrm{s}$, 求潮汐对地球的平均力矩.
4-32 如图所示, 一质量为 $m$ 的小球由一绳索系着, 以角速度 $\omega_0$ 在无摩擦的水平面上作半径为 $r_0$ 的圆周运动. 如果在绳的另一端作用一竖直向下的拉力 $F$, 使小球作半径为 $r_0 / 2$ 的圆周运动, 试求: (1) 小球新的角速度; (2) 拉力所做的功.
4-33 质量为 $0.50 \mathrm{~kg}$, 长为 $0.40 \mathrm{~m}$ 的均匀细棒, 可绕垂直于棒的一端的水平轴转动. 如将此棒放在水平位置, 然后任其落下, 求: (1) 当棒转过 $60^{\circ}$ 时的角加速度和角速度; (2) 下落到竖直位置时的动能; (3) 下落到竖直位置时的角速度.
4-34 如图所示,两飞轮 A 与 B 的轴杆可由摩擦啮合器连接起来. A 轮的转动惯量为  $J_{1}=10.0\ kg\cdot m^{2}$ , 开始时 B 轮静止, A 轮以  $n_{1}=600\ r\cdot min^{-1}$  的转速转动, 然后使 A 与 B 连接, 因此 B 轮得到加速而 A 轮减速, 直到两轮的转速都等于  $n=200\ r\cdot min^{-1}$  为止. 求: (1) B 轮的转动惯量; (2) 在啮合过程中损失的机械能.

![](images/page_177_image_7.webp)

<details>
<summary>text_image</summary>

ω₀
m
r₀
F
</details>

习题 4-32 图

![](images/page_177_image_9.webp)

<details>
<summary>text_image</summary>

A
ω
B
</details>

习题4-34图

4-35 在习题 3-33 的冲击摆问题中, 若以质量为 $m'$ 的均匀细棒代替柔绳, 子弹速率的最小值应为多少?
4-36 质量为 $m_0$ 的门, 其宽为 $L$. 若有质量为 $m$ 的小球, 以速度 $v$ 垂直于门平面撞到门的边缘上, 设碰撞是完全弹性碰撞, 试求碰撞后门和小球的运动速度 (门的转动惯量为

$$
J = \frac {1}{3} m _ {0} L ^ {2})
$$

4-37 如图所示,一空心圆环可绕竖直轴  $OO'$  自由转动,转动惯量为  $J_{0}$ , 环的半径为 R, 初始的角速度为  $\omega_{0}$ . 今有一质量为 m 的小球静止在环内点 A, 由于微小扰动小球向下滑动. 问小球到达点 B、C 时, 环的角速度与小球相对于环的速度各为多少? (假设环内壁光滑.)
4-38 为使运行中的飞船停止绕其中心轴转动,一种可能的方案是将质量均为 m 的两质点 A、B,用长为 l 的两根轻线系于圆盘状飞船的直径两端(如图所示).开始时轻线拉紧两质点靠在圆盘的边缘,圆盘与质点一起以角速度旋转;当质点离开圆盘边缘逐渐伸展至连线沿径向拉直的瞬时,割断质点与飞船的连线.为使此时的飞船正好停止转动,连线应取何长度?(设飞船可看作质量为 $m'$ 、半径为R的匀质圆盘.)

![](images/page_177_image_18.webp)

<details>
<summary>text_image</summary>

O
ω₀
A
B
R
C
O'
</details>

习题 4-37 图

![](images/page_178_image_3.webp)

<details>
<summary>text_image</summary>

R
A
B
</details>

习题4-38图

![](images/page_178_image_5.webp)

<details>
<summary>text_image</summary>

v₀
m
l₀
m'
O
l
u
</details>

习题4-39图

\*4-39 如图所示,在光滑的水平面上有一轻质弹簧(其弹性系数为 $k$),它的一端固定,另一端系一质量为 $m'$ 的滑块.最初滑块静止时,弹簧呈自然长度 $l_0$,今有一质量为 $m$ 的子弹以速度 $\pmb{v}_0$ 沿水平方向并垂直于弹簧轴线射向滑块且留在其中.滑块在水平面内滑动,当弹簧被拉伸至长度 $l$ 时,求滑块速度的大小和方向(用已知量和 $\pmb{v}_0$ 表示).

\*4-40 一长为 $l$、质量为 $m$ 的均匀细棒，在光滑的平面上绕质心轴作转动，其角速度为 $\omega$. 若棒突然改绕其一端转动，求:（1）以端点为转轴的角速度 $\omega'$；（2）在此过程中转动动能的改变量.

4-41 如图所示,一绕有细绳的大木轴放置在水平面上,木轴质量为 $m$, 外轮半径为 $R_{1}$, 内柱半径为 $R_{2}$, 木轴对中心轴 $O$ 的转动惯量为 $J_{c}$. 现用一恒定外力 $\pmb{F}$ 拉细绳一端, 设细绳与水平面夹角 $\theta$ 保持不变, 木轴滚动时与地面无相对滑动, 求木轴滚动时的质心加速度 $a_{c}$ 和木轴绕中心轴 $O$ 的角加速度 $\alpha$.

4-42 如图所示, 质量为 $m$ 、半径为 $R$ 、高为 $h = R$ 的均匀圆柱体可绕其对称轴转动, 在圆柱侧面开有与水平面成 $\alpha = 45^{\circ}$ 的螺旋槽. 一质量也为 $m$ 的小球放在槽内, 从静止开始由圆柱体顶端在重力作用下下滑, 圆柱体同时发生转动. 设摩擦均可不计, 求当小球落到圆柱体底端时, 小球相对于圆柱体的速率和圆柱体的角速度.

\*4-43 匀速地将水注入一容器中, 注入的流量为 $Q = 150 \mathrm{~cm}^{3} \cdot \mathrm{s}^{-1}$. 容器底部有面积为 $S = 0.5 \mathrm{~cm}^{2}$ 的小孔, 水不断流出. 当容器中的水达到稳定状态后, 求容器中的水的深度 $h$.

4-44 一所公寓进水管的内径为 $2\mathrm{cm}$, 在地面进水口处水的流速为 $1.5\mathrm{m} \cdot \mathrm{s}^{-1}$, 压强为 $4.0 \times 10^{5}\mathrm{Pa}$. 公寓二楼卫生间出水管距地面 $5\mathrm{m}$, 其内径为 $1\mathrm{cm}$, 求在出水口处水的流速和压强.

![](images/page_178_image_13.webp)

<details>
<summary>text_image</summary>

F
θ
R₂
O
R₁
</details>

习题4-41图

![](images/page_178_image_15.webp)

<details>
<summary>text_image</summary>

O
ω
A
R
h
α
B
O'
</details>

习题4-42图