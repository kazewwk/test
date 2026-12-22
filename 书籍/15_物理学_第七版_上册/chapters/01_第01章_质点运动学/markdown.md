## 第一章 质点运动学

物理学是研究物质运动中最普遍、最基本运动形式的规律的一门学科，这些运动形式包括机械运动、分子热运动、电磁运动、原子和原子核运动以及其他微观粒子运动等。机械运动是这些运动中最简单、最常见的运动形式，其基本形式有平动和转动。在力学中，研究物体的位置随时间而改变的范畴称为运动学。

本章讨论质点运动学,其主要内容为:位置矢量、位移、速度和加速度、质点的运动方程、切向加速度和法向加速度、相对运动等.

## 1-1 质点运动的描述

## 一、参考系 质点

## 1. 参考系

自然界中所有的物体都在不停地运动,绝对静止不动的物体是没有的.在观察一个物体的位置及位置的变化时,总要选取其他物体作为标准,选取的标准物不同,对物体运动情况的描述也就不同.这就是运动描述的相对性.

为描述物体的运动而选择的标准物,一般称为参考系.参考系的选择是任意的,而选择不同的参考系,对同一物体运动情况的描述是不同的.因此,在讲述物体运动情况时,必须指明是对什么参考系而言的.在讨论地面附近物体的运动时,通常选择地面作为参考系.

## 2. 质点

一般说来,物体的大小和形状的变化,对物体运动的影响是很大的.但在有些问题中,如能忽略这些影响,就可以把物体当作一个有质量的点(即质点)来处理.这将使所研究的问题大大简化.所以说,质点是一个理想模型.

把物体当作质点是有条件的、相对的，而不是无条件的、绝对的，因而对具体情况要作具体分析.例如,由于地球至太阳的平均距离约为地球直径的 $10^{4}$ 倍,地球上各点相对于太阳的运动可以看作是相同的,因此在研究地球绕太阳公转时,可以把地球当作质点.表1-1列出了一些物体的质量和长度的数量级,供研究问题时参考.

表 1-1 一些物体的质量和长度的数量级

| 物体质量 | 数量级 | 物体长度 | 数量级 |
| --- | --- | --- | --- |
| 电子质量 | $10^{-30}$ kg | 质子半径 | $10^{-15}$ m |
| 质子质量 | $10^{-27}$ kg | 原子半径 | $10^{-10}$ m |
| 血红蛋白质量 | $10^{-22}$ kg | 病毒线度 | $10^{-7}$ m |
| 流感病毒质量 | $10^{-19}$ kg | 阿米巴变形虫线度 | $10^{-4}$ m |
| 阿米巴变形虫质量 | $10^{-8}$ kg | 人的身高 | $10^{0}$ m |
| 雨滴质量 | $10^{-6}$ kg | 珠穆朗玛峰高度 | $10^{4}$ m |
| 人的质量 | $10^{2}$ kg | 地球半径 | $10^{6}$ m |
| “土星5号”运载火箭质量 | $10^{6}$ kg | 太阳半径 | $10^{8}$ m |
| 金字塔质量 | $10^{10}$ kg | 太阳与地球的距离 | $10^{11}$ m |
| 地球质量 | $10^{24}$ kg | 太阳与最近恒星的距离 | $10^{16}$ m |
| 太阳质量 | $10^{30}$ kg | 银河系尺度 | $10^{21}$ m |
| 银河系质量 | $10^{41}$ kg | 本星系群尺度 | $10^{23}$ m |

应当指出,把物体视为质点这种抽象的研究方法,在实践上和理论上都是有重要意义的.当我们所研究的运动物体不能视为质点时,可把整个物体看成是由许多质点所组成,弄清这些质点的运动,就可以弄清楚整个物体的运动.所以,研究质点的运动是研究物体运动的基础.

在本书有关力学的各章中,除“刚体转动和流体运动”一章外,都是把物体当作质点来处理的.

## 二、位置矢量 运动方程 位移

## 1. 位置矢量

上面已经指出,描述物体的运动必须选定参考系.在参考系选定以后,为定量地描述质点的位置及其随时间的变化,有时须在参考系上选择一个坐标系.坐标系有直角坐标系、极坐标系和自然坐标系①等.在如图1-1所示的直角坐标系中, 在时刻 $t$, 质点 $P$ 在坐标系里的位置可用位置矢量 $r(t)$ 来表示. 位置矢量简称位矢, 它是一个有向线段, 其始端位于坐标系的原点 $O$, 末端则与质点 $P$ 在时刻 $t$ 的位置相重合. 从图 1-1 中可以看出, 位矢 $r$ 在 $Ox$ 轴、$Oy$ 轴和 $Oz$ 轴上的投影 (即质点的坐标) 分别为 $x, y$ 和 $z$. 所以, 质点 $P$ 在 $Oxyz$ 的直角坐标系中的位置, 既可用位矢 $r$ 来表示, 也可用坐标 $x, y$ 和 $z$ 来表示. 如取 $i, j$ 和 $k$ 分别为沿 $Ox$ 轴、$Oy$ 轴和 $Oz$ 轴的单位矢量, 那么位矢 $r$ 亦可写成

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 有关平面极坐标和自然坐标的知识将在本章第1-2节中介绍.</span></small>

$$
r = x i + y j + z k \tag {1-1}
$$

其模为

$$
\mid r \mid = \sqrt {x ^ {2} + y ^ {2} + z ^ {2}}
$$

位矢 r 的方向余弦由下式确定:

$$
\cos \alpha = \frac {x}{| r |}, \quad \cos \beta = \frac {y}{| r |}, \quad \cos \gamma = \frac {z}{| r |}
$$

式中  $\alpha, \beta, \gamma$  分别是 r 与 Ox 轴、Oy 轴和 Oz 轴正向之间的夹角.

## 2. 运动方程

当质点运动时,它相对坐标原点 O 的位矢 r 是随时间而变化的(图 1-2),因此,r 是时间的函数,即

$$
r = r (t) = x (t) i + y (t) j + z (t) k \tag {1-2}
$$

式(1-2)叫做质点的运动方程；而 $x(t), y(t)$ 和 $z(t)$ 则是 $r(t)$ 在 $Ox$ 轴、$Oy$ 轴、$Oz$ 轴的分量，从中消去参量 $t$ 便得到了质点运动的轨迹方程，所以它们也是轨迹的参量方程。应当指出，运动学的重要任务之一就是找出各种具体运动所遵循的运动方程。关于这一点我们将在后面作较详细的论述。

![](images/page_23_image_13.webp)

<details>
<summary>text_image</summary>

y
y
P
r
j
i
O
x
x
z
k
z
</details>

图1-1 位置矢量

![](images/page_23_image_15.webp)

<details>
<summary>text_image</summary>

y
B
P
r(t)
A
z(t)
O
y(t)
x
z
x(t)
</details>

图 1-2 运动方程

## 3. 位移

在如图 1-3(a) 所示的 Oxy 平面直角坐标系中, 有一质点沿曲线从时刻  $t_{1}$  的点 A 运动到时刻  $t_{2}$  的点 B, 质点由相对原点 O 的位矢  $r_{A}$  变化到  $r_{B}$ . 显然, 在时间间隔  $\Delta t (=t_{2} - t_{1})$  内, 位矢的长度和方向都发生了变化. 我们将  $r_{B} - r_{A} = \Delta r$  称为在时间  $\Delta t$  内质点的位移矢量, 简称位移. 它反映了在时间  $\Delta t$  内质点位矢的变化.

![](images/page_24_image_4.webp)

<details>
<summary>text_image</summary>

y
Δs
Δr
A
B
rA
rB
O
x
</details>

(a)

![](images/page_24_image_6.webp)

<details>
<summary>text_image</summary>

y
yB
Δr
yA
A
B
yB-yA
rA
rB
O
xA
xB
xB
xB
xB
xB
xB
xB
</details>

(b)

图 1-3 位移矢量

由式(1-2)，可将 $A, B$ 两点的位矢 $\pmb{r}_A$ 与 $\pmb{r}_B$ 分别写成

$$
r _ {A} = x _ {A} i + y _ {A} j
$$

$$
\boldsymbol {r} _ {B} = x _ {B} \boldsymbol {i} + y _ {B} \boldsymbol {j}
$$

于是,位移  $\Delta r$  亦可写成

$$
\Delta \boldsymbol {r} = \boldsymbol {r} _ {B} - \boldsymbol {r} _ {A} = (x _ {B} - x _ {A}) \boldsymbol {i} + (y _ {B} - y _ {A}) \boldsymbol {j} \tag {1-3}
$$

上式表明,当质点在平面上运动时,它的位移等于在 Ox 轴和 Oy 轴上的位移的矢量和[图 1-3(b)].

若质点在三维空间中运动,则在直角坐标系 Oxyz 中其位移为

$$
\Delta \boldsymbol {r} = (x _ {B} - x _ {A}) \boldsymbol {i} + (y _ {B} - y _ {A}) \boldsymbol {j} + (z _ {B} - z _ {A}) \boldsymbol {k}
$$

应当注意,位移是描述质点位置变化的物理量,并非是指质点所经历的路程.如在图1-3(a)中,质点作曲线运动,从点A运动到点B,所经历的路程为 $\widehat{\Delta s}$ ,而位移则是 $\Delta r$ .显然,在一般情况下 $\widehat{\Delta s}\neq\left|\Delta r\right|$ .当质点经一闭合路径回到原来的起始位置时,其位移为零,而路程则不为零.所以,质点的位移和路程是两个完全不同的概念.只有在 $\Delta t\rightarrow0$ 的极限情况下,两者的大小才视为相同.

## 三、速度

在力学中,只有当质点的位矢和速度同时被确定时,其运动状态才被确知.所以,位矢和速度是描述质点运动状态的两个物理量.

如图1-4所示,一质点在平面上沿轨迹CABD作曲线运动.在时刻t,它处于点A,其位矢为 $r_{1}(t)$ ;在时刻 $t+\Delta t$ ,它处于点B,其位矢为 $r_{2}(t+\Delta t)$ .在时间 $\Delta t$ 内,质点的位移为 $\Delta r=r_{2}-r_{1}$ ,它的平均速度v为

$$
\overline {{v}} = \frac {r _ {2} - r _ {1}}{\Delta t} = \frac {\Delta r}{\Delta t}
$$

由于  $\Delta r$  是矢量, 而  $1/\Delta t$  是标量, 故平均速度  $\bar{v}$  是矢量, 且与  $\Delta r$  的方向相同.

![](images/page_25_image_7.webp)

<details>
<summary>text_image</summary>

y
D
B
r₂
Δr
v
O
A
r₁
C
x
</details>

(a)

![](images/page_25_image_9.webp)

<details>
<summary>text_image</summary>

y
y₂
r₂
Δr
y₁
O
x₁ x₂
x
</details>

(b)

图 1-4 平均速度

考虑到

$$
\Delta r = (x _ {2} - x _ {1}) i + (y _ {2} - y _ {1}) j = \Delta x i + \Delta y j
$$

平均速度可以写成

$$
\overline {{v}} = \frac {\Delta r}{\Delta t} = \frac {\Delta x}{\Delta t} i + \frac {\Delta y}{\Delta t} j = \overline {{v}} _ {x} i + \overline {{v}} _ {y} j
$$

其中  $\bar{v}_{x}$  和  $\bar{v}_{y}$  是平均速度  $\bar{v}$  在 Ox 轴和 Oy 轴上的分量. 当  $\Delta t \rightarrow 0$  时, 平均速度的极限值叫做瞬时速度(简称速度), 用 v 表示, 有

$$
v = \lim _ {\Delta t \to 0} \frac {\Delta r}{\Delta t} = \frac {\mathrm{d} r}{\mathrm{d} t} \tag {1-4a}
$$

或

$$
v = \lim _ {\Delta t \to 0} \frac {\Delta x}{\Delta t} i + \lim _ {\Delta t \to 0} \frac {\Delta y}{\Delta t} j = v _ {x} i + v _ {y} j \tag {1-4b}
$$

其中 $v_{x} = \frac{\mathrm{d}x}{\mathrm{d}t},\quad v_{y} = \frac{\mathrm{d}y}{\mathrm{d}t}$

$v_{x}$  和  $v_{y}$  是速度 v 在 Ox 轴和 Oy 轴上的分量. 显然, 如以  $v_{x}$  和  $v_{y}$  分别表示速度 v 在 Ox 和 Oy 轴上的分速度 (注意: 它们是分矢量!), 那么有  $v_{x}=v_{x}i$  和  $v_{y}=v_{y}j$ , 上式亦可写成

$$
\boldsymbol {v} = \boldsymbol {v} _ {x} + \boldsymbol {v} _ {y} \tag {1-4c}
$$

关于速度、分速度和速度分量之间的关系①,可用图1-5表示出来.

通常把速度 v 的值, 即  $|v|$  或 v 称为速率②. 由式(1-4a)可见, 速度 v 的方向与  $\Delta r$  在  $\Delta t \to 0$  时的极限方向一致. 从图 1-4(a) 可见, 当  $\Delta t \to 0$  时,  $\Delta r$  趋于和轨道相切, 即与点 A 的切线重合, 所以当质点作曲线运动时, 质点在某一点的速度方向就是沿该点曲线的切线方向. 这在日常生活中是经常可以观察到的. 拴在绳子上作圆周运动的小球, 如果绳子突然断开, 小球就会沿切线方向飞出去.

![](images/page_26_image_7.webp)

<details>
<summary>text_image</summary>

y
vy
vy
O
vx
vx
x
</details>

图 1-5 速度、分速度及其速度分量

显然,质点在三维直角坐标系中的速度为

$$
\boldsymbol {v} = \boldsymbol {v} _ {x} + \boldsymbol {v} _ {y} + \boldsymbol {v} _ {z} = v _ {x} \boldsymbol {i} + v _ {y} \boldsymbol {j} + v _ {z} \boldsymbol {k} \tag {1-5}
$$

概括地说,求解运动学问题有两类:一是已知运动方程求运动状态,另一是已知运动状态求运动方程.读者在阅读本书例题和求解本书习题的过程中对此应予以注意.

例1

![](images/page_26_image_13.webp)

设质点的运动方程为 $r(t) = x(t)i + y(t)j$，其中 $x(t) = 1.0t + 2.0, y(t) = 0.25t^2 + 2.0$，式中 $x, y$ 的单位为 $\mathrm{m}$（米），$t$ 的单位为 $\mathrm{s}$（秒）。（1）求 $t = 3\mathrm{s}$ 时的速度；（2）作出质点的运动轨迹图。

解（1）由题意可得速度分量分别为

$$
v _ {x} = \frac {\mathrm{d} x}{\mathrm{d} t} = 1. 0 \mathrm{m} \cdot \mathrm{s} ^ {- 1}, \quad v _ {y} = 0. 5 t
$$

故 $t = 3\mathrm{s}$ 时的速度分量为 $v_{x} = 1.0\mathrm{m}\cdot \mathrm{s}^{-1}$ 和 $v_{y} = 1.5\mathrm{m}\cdot \mathrm{s}^{-1}$. 于是 $t = 3\mathrm{s}$ 时，质点的速度为

$$
\boldsymbol {v} = (1. 0 \boldsymbol {i} + 1. 5 \boldsymbol {j}) \mathrm{m} \cdot \mathrm{s} ^ {- 1}
$$

速度的值为  $v=1.8\ m\cdot s^{-1}$ ，速度 v 与 x 轴之间的夹角为

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 关于矢量、分矢量和分量(投影)的区别,可参见附录一中“矢量在直角坐标轴上的分矢量和分量”.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 在不被混淆的情况下,有时速率也被称为速度.</span></small>

$$
\theta = \arctan \frac {1 . 5}{1 . 0} = 5 6. 3 ^ {\circ}
$$

(2) 已知运动方程  $x=1.0\ t+2.0,\gamma=0.25t^{2}+2.0$ ，消去 t 可得轨迹方程

$$
y = 0. 2 5 x ^ {2} - x + 3. 0
$$

并可作如图 1-6 所示的质点运动轨迹图.

![](images/page_27_chart_6.webp)

<details>
<summary>line</summary>

| Time (s) | x (m) | y (m) |
| --- | --- | --- |
| -4 | ~-2.5 | ~6 |
| -2 | 0 | 3 |
| 0 | 2 | 2 |
| 2 | 4 | 3 |
| 4 | 6 | 6 |
</details>

图1-6

例 2

![](images/page_27_image_9.webp)

如图 1-7 所示, A、B 两物体由一长为 l 的刚性细杆相连, A、B 两物体可在光滑轨道上滑行. 如物体 A 以恒定的速率 v 向左滑行. 当  $\alpha = 60^{\circ}$  时, 物体 B 的速度为多少?

解 按如图 1-7 所示的坐标轴, 物体 A 的速度为

$$
v _ {A} = v _ {x} = \frac {\mathrm{d} x}{\mathrm{d} t} i = - v i \tag {1}
$$

式中“-”号表示 A 沿 Ox 轴负方向运动,而物体 B 的速度则为

$$
v _ {B} = v _ {y} = \frac {\mathrm{d} y}{\mathrm{d} t} j \tag {2}
$$

由于 $\triangle OAB$ 为一直角三角形, 因此有 $x^{2} + y^{2} = l^{2}$. 考虑到细杆是刚性的, 其长度 $l$ 为一常量, 但 $x, y$ 是时间的函数, 故有

![](images/page_27_image_16.webp)

<details>
<summary>text_image</summary>

y
B
α
l
O
A
x
v
</details>

图1-7

$$
2 x \frac {\mathrm{d} x}{\mathrm{d} t} + 2 y \frac {\mathrm{d} y}{\mathrm{d} t} = 0
$$

可得

$$
\frac {\mathrm{d} y}{\mathrm{d} t} = - \frac {x}{y} \frac {\mathrm{d} x}{\mathrm{d} t}
$$

代入式(2)，物体 B 的速度为

$$
v _ {B} = - \frac {x}{y} \frac {\mathrm{d} x}{\mathrm{d} t} j
$$

因为

$$
\frac {\mathrm{d} x}{\mathrm{d} t} = - v, \quad \tan \alpha = \frac {x}{y}
$$

所以上式为

$$
v _ {B} = v \tan \alpha j
$$

$v_{B}$  的方向沿 y 轴正方向, 因此物体 B 的速度值为

$$
v _ {B} = v \tan \alpha
$$

当 $\alpha = 60^{\circ}$ 时

$$
v _ {B} = 1. 7 3 v
$$

## 四、加速度

上面已经指出,作为描述质点运动状态的一个物理量,速度是一个矢量,所

以,无论是速度的数值发生改变,还是其方向发生改变,都表示速度发生了变化.为衡量速度的变化,我们将引出加速度概念.

如图 1-8 所示, 质点在 Oxy 平面内作曲线运动. 设在时刻 t, 质点位于点 A, 其速度为  $v_{1}$ , 在时刻  $t + \Delta t$ , 质点位于点 B, 其速度为  $v_{2}$ , 则在时间间隔  $\Delta t$  内, 质点的速度增量为  $\Delta v = v_{2} - v_{1}$ , 它的平均加速度为

![](images/page_28_image_6.webp)

<details>
<summary>text_image</summary>

y
v₁
A
B
v₂
Δv
O
x
v₁
v₂
</details>

图1-8 曲线运动的加速度

$$
\overline {{a}} = \frac {\Delta \boldsymbol {v}}{\Delta t}
$$

当 $\Delta t\to 0$ 时，平均加速度的极限值叫做瞬时加速度，用 $a$ 表示，有

$$
\boldsymbol {a} = \lim _ {\Delta t \to 0} \frac {\Delta \boldsymbol {v}}{\Delta t} = \frac {\mathrm{d} \boldsymbol {v}}{\mathrm{d} t} \tag {1-6a}
$$

$a$ 的方向是 $\Delta t\to 0$ 时 $\Delta v$ 的极限方向，而 $a$ 的数值是 $|\Delta v / \Delta t|$ 的极限值，即

$$
\mid a \mid = \lim _ {\Delta t \to 0} \left| \frac {\Delta v}{\Delta t} \right|
$$

应当注意,加速度 a 既反映了速度方向的变化,又反映了速度数值的变化.所以质点作曲线运动时,任一时刻质点的加速度方向并不与速度方向相同,即加速度方向不沿曲线的切线方向.由图 1-8 中可以看出,在曲线运动中,加速度的方向指向曲线的凹侧.

利用式(1-4b)，式(1-6a)可写成

$$
\boldsymbol {a} = \frac {\mathrm{d}}{\mathrm{d} t} (v _ {x} \boldsymbol {i} + v _ {y} \boldsymbol {j})
$$

即 $a = a_{x}i + a_{y}j = a_{x} + a_{y}$ (1-6b)

其中 $a_{x} = \frac{\mathrm{d}v_{x}}{\mathrm{d}t},\quad a_{y} = \frac{\mathrm{d}v_{y}}{\mathrm{d}t}$

显然,质点在三维直角坐标系中的加速度为

$$
\boldsymbol {a} = \boldsymbol {a} _ {x} + \boldsymbol {a} _ {y} + \boldsymbol {a} _ {z} = a _ {x} \boldsymbol {i} + a _ {y} \boldsymbol {j} + a _ {z} \boldsymbol {k} \tag {1-7}
$$

例3

![](images/page_29_image_3.webp)

一个球体在某液体中竖直下落,球体的初速度为 $v_{0}=10j\ m\cdot s^{-1}$ .它在液体中的加速度为a=-1.0vj,式中a的单位为 $m\cdot s^{-2}$ ,v的单位为 $m\cdot s^{-1}$ .问:(1)经多少时间后可以认为小球已停止运动?(2)此球体在停止前经历的路程有多长?

解 由题意知,球体作变加速直线运动,加速度 a 的方向与球体的速度 v 的方向相反.由加速度的定义,有

$$
a = \frac {\mathrm{d} v}{\mathrm{d} t} = - 1. 0 v
$$

得 $\int_{v_0}^{v}\frac{\mathrm{d}v}{v} = -1.0\int_{0}^{t}\mathrm{d}t$

有 $v = v_{0}\mathrm{e}^{-1.0t}$ (1)

上式表明,球体的速率 v 随时间 t 的增长而减小.

又由速度的定义,有

$$
v = \frac {\mathrm{d} y}{\mathrm{d} t} = v _ {0} \mathrm{e} ^ {- 1. 0 t}
$$

得 $\int_0^y\mathrm{d}y = v_0\int_0^t\mathrm{e}^{-1.0t}\mathrm{d}t$

有 $y = 10\left[-\frac{1}{1.0} (\mathrm{e}^{-1.0t} - 1)\right] = 10(1 - \mathrm{e}^{-1.0t})$ (2)

从题意知道,球体停下来时其速度应当为零,而从式(1)可以看出,要使球体的速度为零,即v=0,时间t须无限长.从式(2)可知在 $t=\infty$ 时, $y=10\ m$ .下面作一些近似计算和分析.我们不妨利用式(1),先试求球体的速率v分别达到 $\frac{1}{10}v_{0}$ 、 $\frac{1}{100}v_{0}$ 、 $\frac{1}{1000}v_{0}$ 和 $\frac{1}{10000}v_{0}$ 时所经历的时间,然后再利用式(2)求出球体所经历的路程.我们把依据这个想法所得的计算结果列表如下:

| v | $v_0/10$ | $v_0/100$ | $v_0/1\ 000$ | $v_0/10\ 000$ |
| --- | --- | --- | --- | --- |
| t/s | 2.3 | 4.6 | 6.9 | 9.2 |
| y/m | 8.997 4 | 9.899 5 | 9.989 9 | 9.999 0 |

从上表可以看出,事实上,在 $t=6.9\ s$ 或 $t=9.2\ s$ 时,球体已几乎不再运动,而所经历的路程已显示出其极限值为10 m了.故本题的答案完全可以写成:小球运动了9.2 s,几乎接近停止,所经历的路程 $y\approx10\ m$.这种近似处理的方法是很重要的,也是足够准确的.

例4

![](images/page_29_image_18.webp)

如图1-9所示，一抛体在地球表面附近，从原点 $O$ 以初速度 $\pmb{v}_0$ 沿与水平面上 $Ox$ 轴正向成角度  $\alpha$  的方向抛出. 如略去抛体在运动过程中空气的阻力作用, 求抛体的轨迹方程和最大射程.

解 由题意知, 抛体运动过程中的加速度 $a = a_{y} = g = -gj$, 且 $a_{x} = 0$, 故抛体以恒定加速度 $a = g$ 作斜抛运动. 在 $t = 0$ 时抛体位于原点 $O$, 其位矢 $r_{0} = 0$. 在时刻 $t$, 抛体位于点 $P$, 其位

移为 r.

从图 1-9 可以看出, 在时间 t 内, 抛体的位移 r 为两矢量之和, 即沿与 Ox 轴成  $\alpha$  角方向的匀速直线运动所产生的位移  $v_{0}t$  与同时沿 Oy 轴的匀加速直线运动所产生的位移  $gt^{2}/2$  之和. 于是, 斜抛物体的运动方程为

$$
\boldsymbol {r} = \boldsymbol {v} _ {0} t + \frac {1}{2} g t ^ {2} \tag {1}
$$

按图1-9所选定的坐标轴及起始条件，在 $t = 0$ 时，有

![](images/page_30_image_8.webp)

<details>
<summary>text_image</summary>

y
v₀t
½gt²
P
r
α
O
x
</details>

图1-9

$$
\left\{ \begin{array}{l l} x _ {0} = 0, & v _ {0 x} = v _ {0} \cos \alpha \\ y _ {0} = 0, & v _ {0 y} = v _ {0} \sin \alpha \end{array} \right.
$$

和 $a_{x} = 0, a_{y} = -g$

可得 $\left\{ \begin{array}{l} x = v_0 t \cos \alpha \\ y = v_0 t \sin \alpha - \frac{1}{2} g t^2 \end{array} \right.$ (2)

消去方程中的 t, 有

$$
y = x \tan \alpha - \frac {g}{2 v _ {0} ^ {2} \cos^ {2} \alpha} x ^ {2} \tag {3}
$$

这就是斜抛物体的轨迹方程.它表明在略去空气阻力的情况下,抛体在空间所经历的路径为一抛物线(图 1-10).

![](images/page_30_image_16.webp)

<details>
<summary>text_image</summary>

y
v
v
P(x,y)
v₀
v₀
α
O
v₀ₓ
d₀
x
vₓ
vᵧ
v
</details>

图1-10

从图 1-10 可以看出, 当抛体落回水平面上时, y=0. 若把抛体落地点与原点 O 间的距离  $d_{0}$  称为射程, 那么由式(3)可得

$$
d _ {0} = \frac {2 v _ {0} ^ {2}}{g} \sin \alpha \cos \alpha = \frac {v _ {0} ^ {2}}{g} \sin 2 \alpha
$$

从上式可看出,在给定初速度 $v_{0}$ 的情况下,射程 $d_{0}$ 是抛射角 $\alpha$ 的函数.由最大射程的条件,有

$$
\frac {\mathrm{d} d _ {0}}{\mathrm{d} \alpha} = \frac {2 v _ {0} ^ {2}}{g} \cos 2 \alpha = 0
$$

得 $2\alpha = \pi / 2$ 或 $\alpha = \pi / 4$

这就是说, 当  $\alpha = \pi / 4$  时, 抛体的射程最大①, 其值为

$$
d _ {0 \mathrm{m}} = \frac {v _ {0} ^ {2}}{g}.
$$

在上述的讨论中,忽略了空气阻力.若空气阻力较大,则物体经过的路径为一不对称的曲线②,实际射程d往往比真空中射程 $d_{0}$ 小很多(图1-11).表1-2给出了弹丸在真空中和在空气中射程的情况.

![](images/page_31_image_9.webp)

<details>
<summary>text_image</summary>

y
真空中路径
实际路径
O
d
x
d₀
</details>

图1-11

表 1-2 弹丸在真空和空气中射程的情况

| 弹丸 | 初速度$v_0/(m·s^{-1})$ | 抛射角$\alpha$ | 真空中射程$d_0/m$ | 实际射程d/m |
| --- | --- | --- | --- | --- |
| 7.6 mm枪弹 | 800 | 15° | 32 700 | 3 970 |
| 85 mm炮弹 | 700 | 45° | 50 000 | 16 000 |
| 82 mm迫击炮弹 | 60 | 45° | 367 | 350 |

利用斜抛物体的运动方程式(2)，经适当修正，可粗略估算出洲际导弹的射程③.

![](images/page_31_image_14.webp)

<details>
<summary>natural_image</summary>

Portrait of a bearded man in historical attire (no visible text or symbols)
</details>

伽利略（Galileo Galilei，1564—1642），杰出的意大利物理学家和天文学家，实验物理学的先驱者，提出著名的相对性原理、惯性原理、抛体的运动定律、摆振动的等时性等。伽利略捍卫哥白尼的日心学说。《关于两门新科学的对话》一书，总结了他最成熟的科学思想以及在物理学和天文学方面的研究成果。

![](images/page_31_image_16.webp)

文档:伽利略

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 伽利略最早对斜抛运动作了论述,他指出:在略去空气阻力的情况下,当抛射角为 $45^{\circ}$ 时,抛体抛得最远.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 关于空气阻力对抛体运动轨迹的影响将在本书第二章第2-4节的例4中讨论.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">③ 参阅马文蔚等主编《物理学原理在工程技术中的应用》(第四版)之“洲际导弹的射程”(高等教育出版社,2015年).</span></small>

![](images/page_31_image_22.webp)

## 1-2 圆周运动

这一节讨论一种较为简单的曲线运动——圆周运动.

## 一、平面极坐标

设有一质点在如图1-12所示的Oxy平面内运动.某时刻它位于点A,它相对原点O的位矢r与Ox轴之间的夹角为 $\theta$ .于是,质点在点A的位置可由 $(r,\theta)$ 来确定.这种以 $(r,\theta)$ 为坐标的坐标系称为平面极坐标系.而在平面直角坐标系内,点A的坐标则为 $(x,y)$ .这两种坐标系的坐标之间的变换关系为 $x=r\cos\theta$ 和 $y=r\sin\theta$ .

## 二、圆周运动的角速度

如图1-13所示,一质点在Oxy平面上作半径为r的圆周运动,某时刻它位于点A,位矢为r.当质点在圆周上运动时,位矢r与Ox轴之间的夹角θ随时间而改变,即θ是时间t的函数.

![](images/page_32_image_8.webp)

<details>
<summary>text_image</summary>

y
A
r
θ
O
x
</details>

图 1-12 平面极坐标

![](images/page_32_image_10.webp)

<details>
<summary>text_image</summary>

y
B
A
r
Δθ
r
θ
O
x
</details>

图1-13 质点在平面上作圆周运动

我们定义: 角坐标  $\theta(t)$  随时间的变化率, 即  $d\theta/dt$ , 叫做角速度, 用符号  $\omega$  表示, 则有

$$
\omega = \frac {\mathrm{d} \theta}{\mathrm{d} t} \tag {1-8}
$$

通常  $\theta$  用弧度(rad)来量度,所以角速度  $\omega$  的单位名称为弧度每秒,符号为  $rad \cdot s^{-1}$ .

如果在时间  $\Delta t$  内, 质点由图上的点 A 运动到点 B, 所经过的圆弧则为  $\Delta s = r \Delta \theta, \Delta \theta$  为时间  $\Delta t$  内位矢 r 所转过的角度. 当  $\Delta t \to 0$  时,  $\Delta s / \Delta t$  的极限值为

$$
\lim _ {\Delta t \to 0} \frac {\Delta s}{\Delta t} = \frac {\mathrm{d} s}{\mathrm{d} t} = r \frac {\mathrm{d} \theta}{\mathrm{d} t}
$$

而质点在点 A 的线速度的大小为  $v = ds/dt$ ，所以，由式(1-8)可得质点作圆周运动时速率和角速度之间的瞬时关系为

$$
v = r \omega \tag {1-9}
$$

## 三、圆周运动的切向加速度和法向加速度 角加速度

如图1-14所示,质点在圆周上点A的速度为v,它的值为 $|v|=v$ ,方向与点A

处圆的切线方向相同.为了便于表示速度v的方向,我们在点A处圆的切线沿速度方向上取一单位矢量 $e_{t}$ ,叫做切向单位矢量,于是点A的速度v可写为

$$
v = v e _ {i} \tag {1-10}
$$

一般来说,质点作圆周运动时,不仅速度的方向要改变,而且速度的值也会改变,即质点作变速圆周运动.由式(1-10)可得质点作变速圆周运动时,它在圆周上任意点的加速度为

![](images/page_33_image_10.webp)

<details>
<summary>text_image</summary>

O
R
A
e_t
v
</details>

图 1-14 切向单位矢量  $e_{t}$

$$
a = \frac {\mathrm{d} v}{\mathrm{d} t} = \frac {\mathrm{d} v}{\mathrm{d} t} e _ {t} + v \frac {\mathrm{d} e _ {t}}{\mathrm{d} t} \tag {1-11}
$$

从上式可以看出,加速度 a 具有两个分矢量,式中第一项  $\frac{dv}{dt}e_{t}$  是由于速度大小变化而引起的,其方向为  $e_{t}$  的方向,即与速度 v 的方向相同.因此,此项加速度分矢量称为切向加速度,用  $a_{t}$  表示,有

$$
a _ {\mathrm{t}} = \frac {\mathrm{d} v}{\mathrm{d} t} e _ {\mathrm{t}}, \quad a _ {\mathrm{t}} = \frac {\mathrm{d} v}{\mathrm{d} t} \tag {1-12}
$$

另外,由式(1-9)可得

$$
\frac {\mathrm{d} v}{\mathrm{d} t} = r \frac {\mathrm{d} \omega}{\mathrm{d} t}
$$

式中  $d\omega/dt$  为角速度随时间的变化率, 叫做角加速度, 用符号  $\alpha$  表示, 有

$$
\alpha = \frac {\mathrm{d} \omega}{\mathrm{d} t} = \frac {\mathrm{d} ^ {2} \theta}{\mathrm{d} t ^ {2}} \tag {1-13}
$$

角加速度  $\alpha$  的单位名称为弧度每二次方秒, 符号为  $rad \cdot s^{-2}$ . 把上面两式代入式 (1-12), 可得

$$
a _ {\mathrm{t}} = r \alpha e _ {\mathrm{t}} \tag {1-14}
$$

上式是质点作变速圆周运动时,切向加速度与角加速度之间的瞬时关系.

至于式(1-11)中的第二项 $\mathrm{d}\boldsymbol{e}_{\mathrm{t}} / \mathrm{d}t$ ，则表示切向单位矢量随时间的变化率.这一点从图1-15(a)中可以看出.设在时刻 $t$ ，质点位于圆周上点 $A$ ，其速度为 $\pmb{v}_{1}$ ，切向单位矢量为 $\pmb{e}_{\mathrm{t1}}$ ；在时刻 $t + \Delta t$ ，质点位于圆周上点 $B$ ，速度为 $\pmb{v}_{2}$ ，切向单位矢量为 $\pmb{e}_{\mathrm{t2}}$ .在时间间隔 $\Delta t$ 内， $\pmb{r}$ 转过的角度为 $\Delta \theta$ ，切向单位矢量的增量则为 $\Delta e_{\mathrm{t}} = e_{\mathrm{t2}} - e_{\mathrm{t1}}$ .由于切向单位矢量的值为1，即 $\left|\boldsymbol{e}_{\mathrm{t1}}\right| = \left|\boldsymbol{e}_{\mathrm{t2}}\right| = 1$ ，因而，从图1-15(b)可以知道$|\Delta e_{\mathrm{t}}| = \Delta \theta \times 1 = \Delta \theta .$ 当 $\Delta t\to 0$ 时， $\Delta \theta$ 亦趋于零，这时 $\Delta e_{\mathrm{t}}$ 的方向趋于与 $e_{\mathrm{t1}}$ 垂直，且趋于指向圆心.如果我们在指向圆心的法线方向上取单位矢量 $e_{\mathrm{n}}$ ，称为法向单位矢量(图1-16)，那么当 $\Delta t\rightarrow 0$ 时， $\Delta e_{\mathrm{t}} / \Delta t$ 的极限值为

![](images/page_34_image_4.webp)

<details>
<summary>text_image</summary>

v₂
eₜ₂
B
Δθ
O
r
A
v₁
eₜ₁
</details>

(a)

![](images/page_34_image_6.webp)

(b)

图 1-15 切向单位矢量随时间的变化率  $de_{t}/dt$

$$
\lim _ {\Delta t \to 0} \frac {\Delta e _ {t}}{\Delta t} = \frac {\mathrm{d} e _ {t}}{\mathrm{d} t} = \frac {\mathrm{d} \theta}{\mathrm{d} t} e _ {n}
$$

这样,式(1-11)中第二项可以写成

$$
v \frac {\mathrm{d} e _ {\mathrm{t}}}{\mathrm{d} t} = v \frac {\mathrm{d} \theta}{\mathrm{d} t} e _ {\mathrm{n}}
$$

此项加速度沿法线方向,故叫做法向加速度,用 $a_{n}$ 表示,有

$$
a _ {\mathrm{n}} = v \frac {\mathrm{d} \theta}{\mathrm{d} t} e _ {\mathrm{n}} \tag {1-15a}
$$

考虑到  $\omega=d\theta/dt, v=r\omega$ ，故上式为

$$
\boldsymbol {a} _ {\mathrm{n}} = r \omega^ {2} \boldsymbol {e} _ {\mathrm{n}} = \frac {v ^ {2}}{r} \boldsymbol {e} _ {\mathrm{n}}, \quad a _ {\mathrm{n}} = \frac {v ^ {2}}{r} \tag {1-15b}
$$

由式(1-12)和式(1-15)，可将质点作变速圆周运动时的加速度 a 的表示式(1-11)写成

$$
\boldsymbol {a} = \boldsymbol {a} _ {\mathrm{t}} + \boldsymbol {a} _ {\mathrm{n}} = \frac {\mathrm{d} v}{\mathrm{d} t} \boldsymbol {e} _ {\mathrm{t}} + \frac {v ^ {2}}{r} \boldsymbol {e} _ {\mathrm{n}} \tag {1-16a}
$$

或

$$
a = r \alpha e _ {\mathrm{t}} + r \omega^ {2} e _ {\mathrm{n}} \tag {1-16b}
$$

其中切向加速度  $a_{t}$  是由于速度值的变化而引起的, 法向加速度  $a_{n}$  则是由于速度方向的变化而引起的.

在变速圆周运动中,速度的大小和方向都在变化,所以加速度  $\alpha$  的方向不再指向圆心,其大小和方向(图1-17)为

$$
a = \left(a _ {\mathrm{n}} ^ {2} + a _ {\mathrm{t}} ^ {2}\right) ^ {1 / 2}, \quad \tan \varphi = \frac {a _ {\mathrm{n}}}{a _ {\mathrm{t}}}
$$

![](images/page_35_image_7.webp)

<details>
<summary>text_image</summary>

v
e_t
e_n
A
r
O
</details>

图 1-16 法向单位矢量  $e_{n}$

与切向单位矢量 $e_{1}$ 相垂直

![](images/page_35_image_10.webp)

<details>
<summary>text_image</summary>

a_t
φ
a_n
O
r
</details>

图 1-17 变速圆周

运动的加速度

上述结果虽然是从变速圆周运动中得出的,但对于一般的曲线运动,式(1-11)、式(1-12)、式(1-15)仍然适用.此时可以把一段足够小的曲线看成是一段圆弧.这样包含这段圆弧的圆周就称为曲线在给定点的曲率圆,从而可用曲率半径  $\rho$  来替代圆的半径 r.则式(1-16a)可变为

$$
a = \frac {\mathrm{d} v}{\mathrm{d} t} e _ {\mathrm{t}} + \frac {v ^ {2}}{\rho} e _ {\mathrm{n}} \tag {1-16c}
$$

上式适用于一般的曲线运动.

## 四、自然坐标系

在图 1-16 中, 如以动点 A 为原点, 则以切向单位矢量  $e_{t}$  和法向单位矢量  $e_{n}$  建立的二维坐标系称为自然坐标系. 在讨论圆周运动及曲线运动时, 我们经常采用这种坐标系, 可参见第二章第 2-4 节例 2 和例 3.

## 五、匀速率圆周运动和匀变速率圆周运动

## 1. 匀速率圆周运动

质点作匀速率圆周运动时,其速率 v 和角速度  $\omega$  都为常量,故角加速度  $\alpha = 0$ , 切向加速度  $a_{t} = dv/dt = 0$ , 而法向加速度的值  $a_{n} = r\omega^{2} = v^{2}/r$  为常量. 于是匀速

率圆周运动的加速度为

$$
\boldsymbol {a} = \boldsymbol {a} _ {\mathrm{n}} = r \omega^ {2} \boldsymbol {e} _ {\mathrm{n}}
$$

由式(1-8)可得

$$
\mathrm{d} \theta = \omega \mathrm{d} t
$$

如取 t=0 时, $\theta=\theta_{0}$ ,则有

$$
\theta = \theta_ {0} + \omega t
$$

## 2. 匀变速率圆周运动

质点作匀变速率圆周运动时,其角加速度  $\alpha=$  常量,故圆周上某点的切向加速度的值为  $a_{t}=r\alpha=$  常量,而法向加速度的值为  $a_{n}=r\omega^{2}=v^{2}/r$ ,但不为常量.于是匀变速率圆周运动的加速度为

$$
\boldsymbol {a} = \boldsymbol {a} _ {\mathrm{t}} + \boldsymbol {a} _ {\mathrm{n}} = r \alpha \boldsymbol {e} _ {\mathrm{t}} + r \omega^ {2} \boldsymbol {e} _ {\mathrm{n}} \tag {1-17}
$$

如果 $t = 0$ 时，$\theta = \theta_0, \omega = \omega_0$，那么由式(1-13)和式(1-8)可得

$$
\left. \begin{array}{l} \omega = \omega_ {0} + \alpha t \\ \theta = \theta_ {0} + \omega_ {0} t + \frac {1}{2} \alpha t ^ {2} \\ \omega^ {2} = \omega_ {0} ^ {2} + 2 \alpha (\theta - \theta_ {0}) \end{array} \right\} \tag {1-18}
$$

这三个公式与在中学物理中已学过的匀变速直线运动的公式在形式上是相似的.

从以上对加速度的讨论中可以看出,速度的变化要用加速度来描述.加速度也是可以变化的,为什么不用某个物理量来描述其变化呢?这个问题单从质点运动学的角度是找不出答案的,学过了质点动力学,读者就会明白其中的道理了.

## 例

如图1-18所示，一超声速歼击机在高空点 $A$ 时的水平速率为 $1940\mathrm{km}\cdot \mathrm{h}^{-1}$，沿近似

于圆弧的曲线俯冲到点 B 时速率为  $2192 \, km \cdot h^{-1}$ ，所经历的时间为 3 s。设圆弧  $\widehat{AB}$  的半径约为 3.5 km，且飞机从 A 到 B 的俯冲过程可视为匀变速率圆周运动。求:（1）飞机在点 B 的加速度；（2）飞机由点 A 到达点 B 所经历的路程。

解（1）由于飞机在 $AB$ 之间作匀变速率圆周运动，因此切向加速度 $\pmb{a}_{i}$ 的值为常量，有

$$
a _ {1} = \frac {v _ {B} - v _ {A}}{t}
$$

![](images/page_36_image_20.webp)

<details>
<summary>text_image</summary>

A
v_A
B
a_t
r
a_n
a
θ
O
v_B
</details>

图1-18

而在点 $B$ 时的法向加速度为

$$
a _ {n} = \frac {v _ {B} ^ {2}}{r}
$$

由题意知， $v_{A}=1\ 940\ km\cdot h^{-1}=539\ m\cdot s^{-1},v_{B}=2\ 192\ km\cdot h^{-1}=609\ m\cdot s^{-1},t=3\ s,r=3.5\times10^{3}\ m$ .将它们代入上两式，可得飞机在点B的切向加速度和法向加速度分别为

$$
a _ {\mathrm{t}} = 2 3. 3 \mathrm{m} \cdot \mathrm{s} ^ {- 2}, \quad a _ {\mathrm{n}} = 1 0 6 \mathrm{m} \cdot \mathrm{s} ^ {- 2}
$$

故飞机在点 B 时的加速度的值为

$$
a = (a _ {\mathrm{t}} ^ {2} + a _ {\mathrm{n}} ^ {2}) ^ {1 / 2} = 1 0 9 \mathrm{m} \cdot \mathrm{s} ^ {- 2}
$$

而 $a$ 与 $a_{n}$ 之间夹角 $\beta$ 为

$$
\beta = \arctan \frac {a _ {\mathrm{t}}}{a _ {\mathrm{n}}} = 1 2. 4 ^ {\circ}
$$

(2) 在时间 t 内, r 所转过的角度  $\theta$  为

$$
\theta = \omega_ {A} t + \frac {1}{2} \alpha t ^ {2}
$$

其中  $\omega_{A}$  是飞机在点 A 的角速度. 故在此时间内, 飞机经过的路程为

$$
s = r \theta = r \omega_ {A} t + \frac {1}{2} r \alpha t ^ {2} = v _ {A} t + \frac {1}{2} a _ {t} t ^ {2}
$$

代入已知数据,有

$$
s = \left(5 3 9 \times 3 + \frac {1}{2} \times 2 3. 3 \times 3 ^ {2}\right) \mathrm{m} = 1 7 2 2 \mathrm{m}
$$

## 1-3 相对运动

## 一、时间与空间

在图1-19中，小车以通常的速度 $v$ 沿水平轨道先后通过点 $A$ 和点 $B$. 如站在地面的人测得通过点 $A$ 和点 $B$ 的时间为 $\Delta t = t_B - t_A$；而站在车上的人测得通过 $A$、$B$ 两点的时间为 $\Delta t' = t_B' - t_A'$. 两者是相等的，即 $\Delta t = \Delta t'$. 也就是说，在两个作相对直线运动的参考系（地面和小车）中，时间的测量是绝对的，与参考系无关.

同样,在地面上的人和在车上的人测得 A、B 两点之间的距离相等,都等于 AB.这也就是说,两个作相对运动的参考系中,长度的测量也是绝对的,与参考系无关.在人们的日常生活和一般生产活动中,上述关于时间和空间量度的结论是毋庸置疑的.时间和长度的绝对性是经典力学或牛顿力学的基础.以后我们将介绍, 当相对运动的速度接近于光速时, 时间和空间的测量将依赖于相对运动的速度①. 只是由于牛顿力学所涉及物体的运动速度远小于光速, 即 $v \ll c$, 所以在牛顿力学范围内, 时间与空间的测量才可以视为与参考系的选取无关. 然而, 在牛顿力学范围内, 运动质点的位移、速度和运动轨迹则与参考系的选择有关. 本节将着重讨论这方面的问题.

![](images/page_38_image_2.webp)

<details>
<summary>text_image</summary>

A
B
v
v
</details>

图 1-19 在低速运动时,时间和空间的测量是绝对的

## 二、相对运动

质点的运动轨迹依赖于观察者(即参考系)的例子是很多的.例如一个人站在作匀速直线运动的车上,竖直向上抛出一个钢球,车上的观察者看到钢球竖直上升并竖直下落[图1-20(a)],但是,站在地面上的另一人却看到钢球的运动轨迹为一抛物线[图1-20(b)].从这个例子可以看出,钢球的运动情况依赖于参考系.这个例子也就是第1-1节中所述的运动描述的相对性.

![](images/page_38_image_7.webp)

<details>
<summary>text_image</summary>

Diagram illustrating two physics setups with light bulbs and objects on a cart, showing velocity vectors labeled 'v'
</details>

(a) 车作匀速直线运动时，车上的人观察到钢球作直线运动

![](images/page_38_image_9.webp)

<details>
<summary>text_image</summary>

Diagram illustrating particle motion in a physics experiment with labeled velocity vectors and particle trajectories
</details>

(b) 车作匀速直线运动时，地面上的人观察到钢球作抛物线运动

图1-20 物体运动的轨迹依赖于观察者所处的参考系

设有两个参考系,一个为 S 系(即 Oxy 坐标系),另一个为 S' 系(即  $O'x'y'$  坐标系).开始时(即 t=0),这两个参考系相重合.有一个质点在 S 系中的位置以点 P 表示,而在 S' 系中的位置以点  $P'$  表示.显然,在 t=0 时,点 P 与点  $P'$  共居于一点[图 1-21(a)].

如果在时间  $\Delta t$  内, S' 系沿 x 轴以速度 u 相对 S 系运动的同时, 质点运动到点 Q. 在这段时间内, S' 系沿 x 轴相对 S 系的位移为  $\Delta D = u \Delta t$ . 在同样的时间内,在 S 系中, 质点从点 P 运动到点 Q, 其位移为  $\Delta r$ ; 而在 S' 系中, 质点则由点  $P'$  运动

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 详见本书下册第十四章第14-4节时间的延缓和长度的收缩.</span></small>

到点 $Q$ ，其位移为 $\Delta r^{\prime}$ [图1-21(b)].在相等的时间内，显然 $\Delta r$ 和 $\Delta r^{\prime}$ 是不相等的.因为在图1-21(b)中可以看出，从S系看来，质点犹如同时参与两种运动:质点除随 $\mathrm{S}^{\prime}$ 系以速度 $u$ 沿 $x$ 轴运动外，还要从点 $P^{\prime}$ 运动到点 $Q$ .质点在S系中的位移 $\Delta r$ 应等于 $\mathrm{S}^{\prime}$ 系相对S系的位移 $\Delta D$ 与质点在 $\mathrm{S}^{\prime}$ 系中的位移 $\Delta r^{\prime}$ 之和，即

$$
\Delta r = \Delta r ^ {\prime} + \Delta D = \Delta r ^ {\prime} + u \Delta t \tag {1-19}
$$

上式表明,质点的位移取决于参考系的选择.若  $S'$  系相对 S 系处于静止状态(即 u=0),那么,质点在两参考系中的位移应相等,即  $\Delta r=\Delta r'$ .

由位移的相对性可得出速度的相对性.用时间  $\Delta t$  除式(1-19),有

$$
\frac {\Delta r}{\Delta t} = \frac {\Delta r ^ {\prime}}{\Delta t} + u
$$

取  $\Delta t \rightarrow 0$  时的极限值, 得

$$
\frac {\mathrm{d} r}{\mathrm{d} t} = \frac {\mathrm{d} r ^ {\prime}}{\mathrm{d} t} + u
$$

即 $v = v' + u$ (1-20)

![](images/page_39_image_11.webp)

图1-21 质点在相对作匀速直线运动的两个坐标系中的位移

式中 u 为 S' 系相对 S 系的速度,  $v'$  为质点相对 S' 系的速度, v 为质点相对 S 系的速度. 上式的物理意义是: 质点相对 S 系的速度等于它相对 S' 系的速度与 S' 系相对 S 系的速度之矢量和 (图1-22).

习惯上,常把视为静止的参考系 S 作为基本参考系,把相对 S 系运动的参考系 S'作为运动参考系.这样,质点相对基本参考系 S 的速度 v 就叫做绝对速度,质点相对运动参考系 S'的速度 v' 叫做相对速度,而运动参考系 S' 相对基本参考系 S 的速度 u 叫做牵连速度.于是式(1-20)可理解为:质点相对基本参考系的

绝对速度 v，等于运动参考系相对基本参考系的牵连速度 u 与质点相对运动参考系的相对速度  $v'$  之和。例如，在匀速前进的平板车上，一人在车上行走。取地面为基本参考系，车为运动参考系，若车相对地的速度（即牵连速度）为  $v_{TG}$ ，人对车的速度（即相对速度）

![](images/page_39_image_16.webp)

<details>
<summary>text_image</summary>

(绝对速度)v
u(牵连速度)
v'(相对速度)
</details>

图 1-22 速度的相对性

为 $v_{MT}$ ，那么人对地的速度（即绝对速度） $v_{MG}$ 为

$$
\boldsymbol {v} _ {\mathrm{MG}} = \boldsymbol {v} _ {\mathrm{MT}} + \boldsymbol {v} _ {\mathrm{TG}}
$$

式中 M、G 和 T 分别代表人、地和车.

式(1-20)给出了质点在两个以恒定的速度作相对运动的参考系中速度与参考系间的关系,即质点的速度变换关系式.这个式子叫做伽利略速度变换式,需要指出的是,当质点的速度接近光速时,伽利略速度变换式就不适用了.此时速度的变换应当遵循洛伦兹速度变换式①.

## 例

![](images/page_40_image_7.webp)

如图1-23所示，一实验者A在以 $10\mathrm{m}\cdot \mathrm{s}^{-1}$ 的速率沿水平轨道前进的平板车上控制一台弹射器.此弹射器以与车前进的反方向呈 $60^{\circ}$ 角斜向上射出一弹丸.此时站在地面上的另一实验者B看到弹丸竖直向上运动.求弹丸上升的高度.

![](images/page_40_image_9.webp)

<details>
<summary>text_image</summary>

y
y'
v'
60°
A
O'
B
O
u
x'
x
v'
v
α
u
</details>

图1-23

解 设地面参考系为 S 系, 其坐标系为 Oxy, 平板车参考系为 S' 系, 其坐标系为  $O'x'y'$ , 且 S' 系以速率  $u=10\ m\cdot s^{-1}$  沿 Ox 轴正向相对 S 系运动. 由图中所选定的坐标系可知, 在 S' 系中的实验者 A 射出弹丸的速度  $v'$  在  $x'$ 、 $y'$  轴上的分量分别为  $v_{x}'$  和  $v_{y}'$ . 它们与抛出角  $\alpha$  的关系为

$$
\tan \alpha = \frac {v _ {y} ^ {\prime}}{v _ {*} ^ {\prime}} \tag {1}
$$

若以 $\pmb{v}$ 代表弹丸相对S系的速度，那么它在 $x, y$ 轴上的分量则为 $v_{x}$ 和 $v_{y}$. 由速度变换式(1-20)及题意可得

$$
v _ {x} = u + v _ {x} ^ {\prime} \tag {2}
$$

$$
v _ {y} = v _ {y} ^ {\prime} \tag {3}
$$

由于 S 系(地面)的实验者 B 看到弹丸是竖直向上运动的, 故  $v_{x}=0$ . 于是, 由式(2)有

$$
v _ {x} ^ {\prime} = - u = - 1 0 \mathrm{m} \cdot \mathrm{s} ^ {- 1}
$$

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 洛伦兹速度变换式将在本书下册第十四章第14-3节中讨论.</span></small>

另由式(3)和式(1)可得

$$
\left| v _ {y} \right| = \left| v _ {y} ^ {\prime} \right| = \left| v _ {x} ^ {\prime} \tan \alpha \right| = 1 0 \tan 6 0 ^ {\circ} \mathrm{m} \cdot \mathrm{s} ^ {- 1} = 1 7. 3 \mathrm{m} \cdot \mathrm{s} ^ {- 1}
$$

由匀变速直线运动公式可得弹丸上升的高度为

$$
y = \frac {v _ {y} ^ {2}}{2 g} = 1 5. 3 \mathrm{m}
$$

## 问题

1-1 在一艘内河轮船中,两个旅客有这样的对话:

甲:我静静地坐在这里好半天了,我一点也没有运动.

乙:不对,你看看窗外,河岸上的物体都飞快地向后掠去,船在飞快前进,你也在很快地运动.

试把他们讲话的含义阐述得确切一些.究竟旅客甲是运动,还是静止?你如何理解运动和静止这两个概念.

1-2 有人说:“分子很小，可将其当作质点；地球很大，不能当作质点。”你说对吗？

1-3 已知质点的运动方程为 $r = x(t)i + y(t)j$ ，有人说其速度和加速度分别为

$$
v = \frac {\mathrm{d} r}{\mathrm{d} t}, \quad a = \frac {\mathrm{d} ^ {2} r}{\mathrm{d} t ^ {2}}
$$

其中  $r=\sqrt{x^{2}+y^{2}}$ . 你说对吗?

1-4 回答并举例说明下列问题:

（1）质点能否具有恒定的速率而速度却是变化的呢？（2）质点在某时刻其速度为零，而其加速度是否也为零呢？（3）有没有这样的可能，质点的加速度在变小，而其速度在变大呢？

1-5 在习题 1-5 中,有人认为船速为 $v = v_0 \cos \theta$, 由此得出的答案是错的.你知道错在哪里吗?

1-6 如果一质点的加速度与时间的关系是线性的,那么该质点的速度和位矢与时间的关系是否也是线性的呢?

1-7 一人站在地面上用枪瞄准悬挂在树上的木偶.当子弹从枪口射出时,木偶正好从树上由静止自由下落.试问为什么子弹总可以射中木偶?

1-8 一质点作匀速率圆周运动,取其圆心为坐标原点.试问:质点的位矢与速度、位矢与加速度、速度与加速度的方向之间有何关系?

1-9 在《关于两门新科学的对话》一书中,伽利略写道:“仰角(即抛射角)比45°增大或减小一个相等角度的抛体,其射程是相等的.”你能证明吗?

1-10 下列说法是否正确:

(1) 质点作圆周运动时的加速度指向圆心；
(2) 匀速圆周运动的加速度为常量；
(3) 只有法向加速度的运动一定是圆周运动；

(4) 只有切向加速度的运动一定是直线运动.

1-11 在地球的赤道上,有一质点随地球自转的加速度为  $a_{E}$ ;而此质点随地球绕太阳公转的加速度为  $a_{s}$ .假设地球绕太阳的轨道可视为圆形,你知道这两个加速度之比是多少吗?
1-12 一半径为 $R$ 的圆筒中盛有水, 水面低于圆筒的顶部. 当它以角速度 $\omega$ 绕竖直轴旋转时, 水面呈平面还是抛物面? 试证之.
1-13 把一小钢球放在大钢球的顶部,让两钢球自距地面高为 $h$ 处由静止自由下落,与地面上钢板相碰撞.相碰后,小钢球可弹到 $9h$ 的高度.你能用相对运动的概念给予说明吗?设钢球间和钢球与钢板间的碰撞均为完全弹性碰撞.
1-14 如果两个质点分别以初速 $v_{10}$ 和 $v_{20}$ 抛出，$v_{10}$ 和 $v_{20}$ 在同一平面内且与水平面的夹角分别为 $\theta_1$ 和 $\theta_2$. 有人说，在任意时刻，两质点的相对速度是一常量. 你说对吗？

## 习题

1-1 质点作曲线运动,在时刻 t 质点的位矢为 r,速度为 v,速率为 v,t 至  $(t+\Delta t)$  时间内的位移为  $\Delta r$ ,路程为  $\Delta s$ ,位矢大小的变化量为  $\Delta r$  (或称  $\Delta |r|$ ),平均速度为  $\overline{v}$ ,平均速率为  $\overline{v}$ .

(1) 根据上述情况, 则必有().

(A) $|\Delta r| = \Delta s = \Delta r$
(B) $\left|\Delta r\right| \neq \Delta s \neq \Delta r$, 当 $\Delta t \to 0$ 时有 $\left|\mathrm{d}r\right| = \mathrm{d}s \neq \mathrm{d}r$
(C) $|\Delta r| \neq \Delta r \neq \Delta s$, 当 $\Delta t \to 0$ 时有 $|\mathrm{d}r| = \mathrm{d}r \neq \mathrm{d}s$
(D) $\left|\Delta r\right|=\Delta s\neq\Delta r$, 当 $\Delta t\to0$ 时有 $\left|dr\right|=dr=ds$

(2) 根据上述情况, 则必有().

(A) $\left|\boldsymbol{v}\right|=v,\left|\overline{\boldsymbol{v}}\right|=\overline{v}$
(B) $|\pmb {v}|\neq v,|\overline{\pmb{v}} |\neq \overline{v}$
(C) $|\pmb{v}| = v, |\overline{\pmb{v}}| \neq \overline{v}$
(D) $|\pmb {v}|\neq v,\mid \overline{\pmb{v}}\mid = \overline{v}$

1-2 一运动质点在某瞬时位于位矢 $r(x,y)$ 的端点处，对其速度的大小有四种意见，即

(1) $\frac{\mathrm{d}r}{\mathrm{d}t}$;

(2) $\frac{\mathrm{d}r}{\mathrm{d}t}$;

(3) $\frac{\mathrm{ds}}{\mathrm{dt}}$;

(4) $\sqrt{\left(\frac{\mathrm{d}x}{\mathrm{d}t}\right)^2 + \left(\frac{\mathrm{d}y}{\mathrm{d}t}\right)^2}$.

下述判断正确的是( ).

(A) 只有(1)(2)正确

(B) 只有(2)正确

(C) 只有(2)(3)正确

(D) 只有(3)(4)正确

1-3 质点作曲线运动, r 表示位置矢量, v 表示速度, a 表示加速度, s 表示路程,  $a_{t}$  表示切向加速度. 对下列表达式, 即

(1) $\mathrm{d}v / \mathrm{d}t = a$;

(2) $\mathrm{dr} / \mathrm{dt} = v$;

(3) $\mathrm{ds} / \mathrm{dt} = v$;

(4) $\left|\mathrm{d}\boldsymbol{v}/\mathrm{d}t\right|=a_{t}.$

下述判断正确的是( ).

(A) 只有(1)、(4)是对的

(B) 只有(2)、(4)是对的

(C) 只有(2)是对的

(D) 只有(3)是对的

1-4 一个质点在作圆周运动时,则().

(A) 切向加速度一定改变, 法向加速度也改变
(B) 切向加速度可能不变, 法向加速度一定改变
(C) 切向加速度可能不变, 法向加速度不变
(D) 切向加速度一定改变, 法向加速度不变

1-5 如图所示,湖中有一小船,有人用绳绕过岸上一定高度处的定滑轮,拉湖中的船向岸

边运动.设该人以匀速率 $v_{0}$ 收绳,绳不伸长且湖水静止,小船的速率为v,则小船作().

![](images/page_43_image_9.webp)

<details>
<summary>text_image</summary>

v₀
θ
v
a
</details>

习题1-5图

(A) 匀加速运动, $v=\frac{v_{0}}{\cos\theta}$
(B) 匀减速运动, $v=v_{0}\cos\theta$
(C) 变加速运动, $v=\frac{v_{0}}{\cos\theta}$
(D) 变减速运动, $v=v_{0}\cos\theta$
(E) 匀速直线运动, $v=v_{0}$

1-6 已知质点沿 $x$ 轴作直线运动, 其运动方程为 $x = 2 + 6t^2 - 2t^3$, 式中 $x$ 的单位为 $\mathrm{m}, t$ 的单位为 $\mathrm{s}$. 求: (1) 质点在运动开始后 $4.0 \mathrm{~s}$ 内的位移大小; (2) 质点在该时间内所通过的路程; (3) $t = 4 \mathrm{~s}$ 时质点的速度和加速度.
1-7 一质点沿 $x$ 轴方向作直线运动, 其速度与时间的关系如图所示. 设 $t = 0$ 时, $x = 0$. 试根据已知的 $v - t$ 图, 画出 $a - t$ 图以及 $x - t$ 图.
1-8 已知质点的运动方程为 $r = 2ti + (2 - t^2)j$，式中 $r$ 的单位为 $\mathrm{m}, t$ 的单位为 s. 求:（1）质点的轨迹；（2）$t = 0$ 及 $t = 2\mathrm{s}$ 时质点的位矢；（3）由 $t = 0$ 到 $t = 2\mathrm{s}$ 时质点的位移 $\Delta r$ 和径向增量 $\Delta r$；\*（4）$2\mathrm{s}$ 内质点所经过的路程 $s$。
1-9 质点的运动方程为  $x = -10t + 30t^{2}$  和  $y = 15t - 20t^{2}$ ，式中 x、y 的单位为 m, t 的单位为 s. 试求:（1）初速度的大小和方向；（2）加速度的大小和方向.
1-10 一质点 $P$ 沿半径 $R = 3.0 \mathrm{~m}$ 的圆周作匀速率运动，运动一周所需时间为 $20.0 \mathrm{~s}$. 设 $t = 0$ 时，质点位于点 $O$. 按图中所示 $Oxy$ 坐标系，求:(1) 质点 $P$ 在任意时刻的位矢；(2) $5 \mathrm{~s}$ 时的速度和加速度.

![](images/page_43_chart_23.webp)

<details>
<summary>line</summary>

| t/s | \(v/(m \cdot s^{-1})\) |
| --- | --- |
| 0 | -20 |
| 1 | 0 |
| 2 | 20 |
| 4 | 20 |
| 6 | 0 |
</details>

习题1-7图

![](images/page_43_image_25.webp)

<details>
<summary>text_image</summary>

y/m
P
3
R
O
x/m
</details>

习题1-10图

1-11 一气球以匀速率 $v_{0}$ 从地面上升.由于风的影响，它获得了一个水平速度 $v_{x} = by(b$ 为常量，$y$ 为上升高度).以气球出发点为坐标系原点，竖直向上为 $y$ 轴正向，沿水平风向为 $x$轴正向.求:(1)气球的运动方程;(2)气球的轨迹方程.

1-12 一升降机以加速度 $1.22 \mathrm{~m} \cdot \mathrm{s}^{-2}$ 上升, 当上升速度为 $2.44 \mathrm{~m} \cdot \mathrm{s}^{-1}$ 时, 有一螺丝自升降机的天花板上松脱, 天花板与升降机的底面相距 $2.74 \mathrm{~m}$. 求: (1) 螺丝从天花板落到底面所需要的时间; (2) 螺丝相对升降机外固定柱子的下降距离.
1-13 设一列动车有九节长度相等的车厢.如动车匀加速地从站台驶出,一观察者站在第一节车厢的最前端,他测到第一节车厢驶过他的时间是4.0 s.问第九节车厢驶过他时用时多少?
1-14 地面上垂直竖立一高 20.0 m 的旗杆, 已知正午时分太阳在旗杆的正上方, 求在下午 2:00 时杆顶在地面上影子速度的大小. 在何时刻杆影将伸展至 20.0 m?
1-15 一质点具有恒定加速度 $a = (6i + 4j)\mathrm{m}\cdot \mathrm{s}^{-2}$. 在 $t = 0$ 时, 其速度为零, 位置矢量 $r_0 = 10i\mathrm{m}$. 求: (1) 在任意时刻的速度和位置矢量; (2) 质点在 $Oxy$ 平面上的轨迹方程, 并画出轨迹的示意图.
1-16 质点沿直线运动的加速度 $a = 4 - t^2$，式中 $a$ 的单位为 $\mathrm{m} \cdot \mathrm{s}^{-2}$，$t$ 的单位为 $\mathrm{s}$。当 $t = 3\mathrm{s}$ 时，$x = 9\mathrm{m}, v = 2\mathrm{m} \cdot \mathrm{s}^{-1}$，求质点的运动方程。
1-17 一石子从空中由静止下落,由于空气阻力,石子并非作自由落体运动.现已知加速度 a=A-Bv,式中 A、B 为常量.试求石子的速度和运动方程.
1-18 一质点沿 $x$ 轴运动, 其加速度 $a$ 与位置坐标 $x$ 的关系为 $a = 2 + 6x^2$, 式中 $a$ 的单位为 $\mathrm{m} \cdot \mathrm{s}^{-2}, x$ 的单位为 $\mathrm{m}$. 如果质点在原点处的速度为零, 试求其在任意位置处的速度.
1-19 如图所示, 一小型迫击炮架设在一斜坡的底端 O 处, 已知斜坡倾角为  $\alpha$ , 炮身与

斜坡的夹角为  $\beta$ ，炮弹的出口速度为  $v_{0}$ ，忽略空气阻力。求:
(1) 炮弹落地点 P 与点 O 的距离 OP；(2) 欲使炮弹能垂直击中坡面，证明  $\alpha$  和  $\beta$  必须满足  $\tan \beta = \frac{1}{2\tan \alpha}$ ，并与  $v_{0}$  无关。

![](images/page_44_image_13.webp)

<details>
<summary>text_image</summary>

β
α
P
</details>

习题1-19图

1-20 一足球运动员在正对球门前 25.0 m 处以  $20.0 \, m \cdot s^{-1}$

的初速率罚任意球.已知球门高为 3.44 m, 若要在垂直于球门的竖直平面内将足球直接踢进球门, 问他应在与地面成什么角度的范围内踢出足球? (足球可视为质点.)

1-21 如图所示,一质点在半径为 R 的圆周上以恒定的速率运动,质点由位置 A 运动到

位置 B, OA 和 OB 所夹的圆心角为  $\Delta\theta$ . (1) 试证 A 和 B 位置之间平均加速度为  $\overline{a} = \sqrt{2(1 - \cos \Delta\theta)} v^{2}/(R\Delta\theta)$ ; (2) 当  $\Delta\theta$  分别等于  $90^{\circ}$ 、 $30^{\circ}$ 、 $10^{\circ}$  和  $1^{\circ}$  时，平均加速度各为多少？并对结果加以讨论.

1-22 质点在 $Oxy$ 平面内运动, 其运动方程为 $r = 2.0ti + (19.0 - 2.0t^2)j$, 式中 $r$ 的单位为 $\mathrm{m}, t$ 的单位为 $\mathrm{s}$. 求: (1) 质点的轨迹方程; (2) 在 $t_1 = 1.0\mathrm{s}$ 到 $t_2 = 2.0\mathrm{s}$ 时间内的平均速度; (3) $t_1 = 1.0\mathrm{s}$ 时的速度及切向和法向加速度; (4) $t_1 = 1.0\mathrm{s}$ 时质点所在处轨道的曲率半径 $\rho$.

![](images/page_44_image_20.webp)

<details>
<summary>text_image</summary>

A
Δθ
O
B
v₁
v₂
</details>

习题1-21图

1-23 飞机以 $100\mathrm{m}\cdot \mathrm{s}^{-1}$ 的速度沿水平直线飞行，在离地面高为 $100\mathrm{m}$ 时，驾驶员要把物品空投到前方某一地面目标处，问:（1）此时目标在飞机下方前多远？（2）投放物品时，驾驶员看目标的视线和水平线成何角度？（3）物品投出 $2.0~\mathrm{s}$ 后，它的法向加速度和切向加速度各为多少？

1-24 一质点沿半径为 $R$ 的圆周按规律 $s = v_0t - \frac{1}{2} bt^2$ 运动，式中 $v_{0}, b$ 都是常量。(1) 求 $t$ 时刻质点的总加速度；(2) $t$ 为何值时总加速度在数值上等于 $b$? (3) 当加速度达到 $b$ 时，质点已沿圆周运行了多少圈？

1-25 一半径为 $0.50 \mathrm{~m}$ 的飞轮在启动时的短时间内, 其角速度与时间的二次方成正比. 在 $t = 2.0 \mathrm{~s}$ 时测得轮缘一点的速度值为 $4.0 \mathrm{~m} \cdot \mathrm{s}^{-1}$. 求: (1) 该轮在 $t' = 0.5 \mathrm{~s}$ 时的角速度, 轮缘一点的切向加速度和总加速度; (2) 该点在 $2.0 \mathrm{~s}$ 内所转过的角度.

1-26 一质点在半径为 $0.10\mathrm{m}$ 的圆周上运动，其角位置为 $\theta = 2 + 4t^3$ ，式中 $\theta$ 的单位为rad, $t$ 的单位为s.(1）求在 $t = 2.0\mathrm{s}$ 时质点的法向加速度和切向加速度；(2）当切向加速度的大小恰等于总加速度大小的一半时，$\theta$ 值为多少？(3）$t$ 为多少时，法向加速度和切向加速度的值相等？

1-27 在半径为 $R$ 的圆周上运动的质点, 其速率与时间的关系为 $v = ct^2$, 式中 $c$ 为常量. 求: (1) 从 $t = 0$ 时刻到 $t$ 时刻质点经过的路程 $s(t)$; (2) 在 $t$ 时刻质点的切向加速度 $a_{\mathrm{t}}$ 和法向加速度 $a_{\mathrm{n}}$.

1-28 一直立的雨伞张开后,其边缘圆周的半径为 R, 离地面的高度为 h.(1) 当伞绕伞柄以匀角速  $\omega$  旋转时, 求证水滴沿边缘飞出后落在地面上半径为  $r = R \sqrt{1 + 2h\omega^{2}/g}$  的圆周上;
(2) 读者能否由此定性构想一种草坪或农田灌溉用的旋转式洒水器的方案？

1-29 在无风的下雨天,一列火车以  $v_{1}=20.0\ m\cdot s^{-1}$  的速度匀速前进,车内的旅客看见玻璃窗外的雨滴和竖直线成  $75^{\circ}$  角下降.求雨滴下落的速度  $v_{2}$ .(设下降的雨滴作匀速运动.)

1-30 如图所示,一汽车在雨中沿直线行驶,其速率为  $v_{1}$ , 下落雨滴的速度方向偏于竖直方向之前  $\theta$  角, 速率为  $v_{2}$ . 若车后有一长方形物体, 问车速  $v_{1}$  为多大时, 此物体正好不会被雨水淋湿?

1-31 一人能在静水中以 $1.10 \mathrm{~m} \cdot \mathrm{s}^{-1}$ 的速度划船前进, 今欲横渡一宽为 $1.00 \times 10^{3} \mathrm{~m}$ 、水流速度为 $0.55 \mathrm{~m} \cdot \mathrm{s}^{-1}$ 的

![](images/page_45_image_11.webp)

<details>
<summary>text_image</summary>

l
h
v₁
</details>

习题1-30图

大河.(1) 他若要从出发点横渡该河而到达正对岸的一点, 应如何确定划行方向? 船到达正对岸需多少时间? (2) 如果希望用最短的时间过河, 应如何确定划行方向? 船到达对岸的位置在什么地方?

1-32 一质点相对观察者 $O$ 运动, 在任意时刻 $t$, 其位置为 $x = vt, y = gt^2 / 2$, 质点运动的轨迹为抛物线. 若另一观察者 $O'$ 以速率 $v$ 沿 $x$ 轴正向相对 $O$ 运动, 试问质点相对 $O'$ 的轨迹和加速度如何?