## 第六章 静电场

电磁运动是物质的又一种基本运动形式.电磁相互作用是自然界已知的四种基本相互作用之一,也是人们认识得较深入的一种相互作用.在日常生活和生产活动中,在对物质结构的深入认识过程中,都要涉及电磁运动.因此,理解和掌握电磁运动的基本规律,在理论上和实践上都有极重要的意义.

一般来说,运动电荷将同时激发电场和磁场,电场和磁场是相互关联的.但是,在某种情况下,例如当我们所研究的电荷相对某参考系静止时,电荷在这个静止参考系中就只激发电场,而无磁场.这个电场就是本章所要讨论的静电场.实际上,在静电场中总有导体或电介质(绝缘体)存在,而且在静电的应用中也都要涉及导体和电介质的影响,但本章只讨论静电场中的导体.

本章的主要内容有:静电场的基本定津——库仑定津、静电场的两条基本定理——高斯定理和环路定理、描述静电场的两个基本物理量——电场强度和电势、导体的静电平衡条件、电容、电场能量、电介质对电容的影响等.

## 章首问题

有一个不带电、开有小孔的绝缘金属壳，如图所示，问:

（1）将一个带正电的灯草小球放入金属壳内而不与其接触，金属壳上的电荷将如何分布？
(2) 将带正电的小球放入金属壳内后与其接触, 金属壳上的电荷将如何分布?
（3）将带正电的小球放入金属壳内并与其接触后再将小球移出，金属壳上的电荷将如何分布？
（4）将带正电的小球放入金属壳内并与其接触后将小球移出，再将金属壳接地，金属壳上的电荷分布如何？

![](images/page_170_image_11.webp)

<details>
<summary>natural_image</summary>

Simple line drawing of a battery with anode and cathode, no text or symbols present
</details>

![](images/page_171_image_2.webp)

<details>
<summary>text_image</summary>

电子云
原子核 ≈5×10⁻¹⁵ m
≈2×10⁻¹⁰ m
</details>

图6-1 电子云

# 6-1 电场强度

## 一 电荷

按照原子理论,在每个原子里,电子环绕由中子和质子组成的原子核运动,这些电子的状况可视为如图6-1所示的电子云.原子核的线度比电子云的线度要小得多.一般来说,原子核的线度约为 $5\times10^{-15}$  m,电子云的线度(即原子的直径)约为 $2\times10^{-10}$  m.这就是说,原子的线度约为原子核线度的 $10^{5}$ 倍.原子中的中子不带电,质子带正电,电子带负电,质子与电子所具有的电荷量(简称电荷)的绝对值是相等的.在正常情况下,每个原子中的电子数与质子数相等,故物体呈电中性,若电子过多,物体就带了负电;若是电子不足,则物体带了正电.

## 1 电荷的量子化

1897年J.J.汤姆孙从实验中测量阴极射线粒子的电荷与质量之比时，得出阴极射线粒子的电荷与质量之比较之氢离子要大约2000倍.这种粒子后来被称为电子.所以一般认为J.J.汤姆孙是电子的发现者.电子的电荷与质量之比称为电子的比荷①$(-e / m_{\mathrm{e}})$.通过数年努力，1913年R.A.密立根终于从实验中得出带电体的电荷是“±e”的整数倍的结论，即 $q = \pm ne, n$ 为 $1,2,3,\dots$.电荷的这种只能取离散的、不连续的量值的性质，叫做电荷的量子化.电子电荷的绝对值 $e$ 称为元电荷，或称为电荷的量子.

电荷的单位名称为库仑,简称库,符号为 C,在通常的计算中,电子电荷的绝对值的近似值为

$$
e = 1. 6 0 2 \times 1 0 ^ {- 1 9} \mathrm{C}
$$

现在知道的自然界中的微观粒子,包括电子、质子、中子在内,已有几百种,其中带电粒子所具有的电荷或者是+e、-e,或者是它们的整数倍 $^{②}$ .因此可以说,电荷量子化是一个普遍的量子化规则.

## 2 电荷守恒定律

前面已指出,在正常状态下,物体是电中性的,物体里正、负电荷的代数和为零.如果在一个系统中有两个电中性的物体,由于某些原因,使一些电子从一个物体移到另一个物体上,则前者带正电,后者带负电,不过两物体正、负电荷的代数和仍为零.总之,不管系统中的电荷如何迁移,系统的电荷的代数和保持不变,这就是电荷守恒定律.电荷守恒定律就像能量守恒定律、动量守恒定律和角动量守恒定律那样,也是自然界的基本守恒定律.无论是在宏观领域里,还是在原子、原子核和粒子范围内,电荷守恒定律都是成立的.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 按1996年全国自然科学名词审定委员会公布的《物理学名词》， $-e/m_{e}$  定名为电子比荷，又称电子荷质比（为不推荐用名）.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 近代物理从理论上预言:自然界存在电荷为分数 $\left(\text{例如}\pm\frac{1}{3}e\text{或}\pm\frac{2}{3}e\right)$ 的粒子,称为夸克,中子和质子等由夸克组成.</span></small>

## 二 库仑定律

1785年法国物理学家库仑用扭秤实验测定了两个带电球体之间相互作用的电力.库仑在实验的基础上提出了两个点电荷之间相互作用的规律,即库仑定律①.“点电荷”是一个抽象的模型.当两带电体本身的线度 $d$ 比问题中所涉及的距离 $r$ 小很多,即$d \ll r$ 时,带电体就可近似当成是“点电荷”.库仑定律的表述为:

在真空中,两个静止的点电荷之间的相互作用力,其大小与它们电荷的乘积成正比,与它们之间距离的二次方成反比;作用力的方向沿着两点电荷的连线,同号电荷相斥,异号电荷相吸.

库仑(Charles Augustin de Coulomb,1736—1806),法国物理学家.他使用自己创制的扭秤确定了电荷间作用力的库仑定律.他通过对滚动和滑动摩擦的实验研究,得出摩擦定律.

如图 6-2 所示, 两个点电荷  $q_{1}$  和  $q_{2}$ , 由电荷  $q_{1}$  指向电荷  $q_{2}$  的矢量用 r 表示. 那么, 电荷  $q_{2}$  受到电荷  $q_{1}$  的作用力 F 为

$$
F = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q _ {1} q _ {2}}{r ^ {2}} e _ {r} \tag {6-1}
$$

式中  $e_{r}$  为从电荷  $q_{1}$  指向电荷  $q_{2}$  的单位矢量，即  $e_{r}=r/r$ 。而  $\varepsilon_{0}$  叫做真空电容率 $^{②}$ ，是电学中常用到的一个物理量。一般计算时，其值为

$$
\begin{array}{l} \varepsilon_ {0} = 8. 8 5 \times 1 0 ^ {- 1 2} \mathrm{C} ^ {2} \cdot \mathrm{N} ^ {- 1} \cdot \mathrm{m} ^ {- 2} \\ = 8. 8 5 \times 1 0 ^ {- 1 2} \mathrm{F} \cdot \mathrm{m} ^ {- 1}③ \\ \end{array}
$$

① 比库仑的扭秤实验早12年的1773年，英国物理学家卡文迪许(H.Cavendish,1731—1810)也得出了电荷间作用力的二次方反比定律，但卡文迪许没有发表，直到1871年才被麦克斯韦发现而公之于世.关于库仑定律中二次方指数的偏差，即 $2+\delta$ 中 $\delta$ 的准确值，则是自卡文迪许、库仑以来，迄今为止许多著名实验室仍在研究的一个课题.1971年威廉斯等人的实验结果为:指数和2的偏差 $\delta$ 的上限为 $(2.7\pm3.1)\times10^{-16}$ .有关这方面的问题，读者如有兴趣可参阅郭奕玲编《大学物理中的著名实验》之80至87页，科学出版社，1994年；马文蔚等编《物理学发展史上的里程碑》之139至145页，江苏科学技术出版社，1992年.
② 1996 年全国自然科学名词审定委员会公布的物理学名词， $\varepsilon_{0}$  又称真空介电常量（为不推荐用名）.
③ 其中 F 是电容的单位法拉的符号.

![](images/page_172_image_15.webp)

<details>
<summary>natural_image</summary>

Portrait of a man in 18th-century attire holding a document (no visible text or symbols)
</details>

![](images/page_172_image_16.webp)

![](images/page_172_image_17.webp)

文档:库仑

![](images/page_172_image_19.webp)

<details>
<summary>text_image</summary>

q₁ eᵣ r q₂
</details>

图 6-2 库仑定律

![](images/page_172_image_21.webp)

![](images/page_172_image_22.webp)

文档:普利斯特利的猜想

![](images/page_173_image_2.webp)

<details>
<summary>text_image</summary>

F₁
A +q₀
+q₀
C
+Q
B +q₀
F₂
F₃
</details>

图 6-3 试验电荷在电场中不同位置受电场力的情况

由上式可以看出，当 $q_{1}$ 和 $q_{2}$ 同号时，$q_{1}q_{2} > 0, q_{2}$ 受到斥力作用；当 $q_{1}$ 和 $q_{2}$ 异号时，$q_{1}q_{2} < 0, q_{2}$ 受到引力作用。静止电荷间的电作用力，又称为库仑力。应当指出，两静止点电荷之间的库仑力遵守牛顿第三定律。由于我们所研究的电荷或是处于静止，或是其速率非常小（$v \ll c$），都属于低速的情况，牛顿第二定律以及由牛顿第二定律所导出的结论，也都能适用于有库仑力作用的情形。

## 三 电场强度

## 1 静电场

任何电荷在其周围都将激发起电场,电荷间的相互作用是通过电场对电荷的作用来实现的.静电场存在于静止电荷的周围,并分布在一定的空间.处于静电场中的电荷要受到电场力的作用,并且当电荷在电场中运动时电场力也要对它做功.针对这两方面的性质我们分别引入电场强度和电势这两个物理量来描述.下面我们先介绍电场强度,电势则在第6-3节中介绍.

## 2 电场强度

为了表述电场对处于其中的电荷施以作用力的这个性质,我们把一个试验电荷  $q_{0}$  放到电场中不同位置,观察电场对试验电荷  $q_{0}$  的作用力的情况.试验电荷必须满足如下要求:①试验电荷必须是点电荷;②它的电荷应足够小,以致把它放进电场中时对原有的电场几乎没有什么影响.为叙述方便,我们取试验电荷为正电荷  $+q_{0}^{①}$ .

如图6-3所示，在静止电荷 $+Q$ 周围的静电场中，先后将试验电荷 $+q_{0}$ 放到电场中 $A, B$ 和 $C$ 三个不同的位置处。我们发现，试验电荷 $+q_{0}$ 在电场中不同位置处所受到的电场力 $\pmb{F}$ 的大小和方向均不相同。另一方面，就电场中某一点而言，试验电荷 $q_{0}$ 在该处所受的电场力 $\pmb{F}$ 只与 $q_{0}$ 的大小有关；但 $\pmb{F}$ 与 $q_{0}$ 之比，则与 $q_{0}$ 无关，为一不变的矢量。显然，这个不变的矢量只与该点处的电场有关，所以该矢量叫做电场强度，用符号 $\pmb{E}$ 表示，有

$$
E = \frac {F}{q _ {0}} \tag {6-2}
$$

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 试验电荷也可取负电荷,负试验电荷在电场中的受力方向与正试验电荷的受力方向相反.本书提到的试验电荷都指正试验电荷.</span></small>

式(6-2)为电场强度的定义式.它表明,电场中某点处的电场强度E等于位于该点处的单位试验电荷所受的电场力.电场强度是空间位置的函数.由于我们取试验电荷为正电荷,故E的方向与正试验电荷所受力F的方向相同.

在国际单位制中,电场强度的单位为牛顿每库仑,符号为  $N \cdot C^{-1}$ ;电场强度的单位亦为伏特每米,符号为  $V \cdot m^{-1}$ .本章第6-3节将说明  $V \cdot m^{-1}$  与  $N \cdot C^{-1}$  是一样的.  $V \cdot m^{-1}$  比  $N \cdot C^{-1}$  使用得更普遍些.

应当指出,在已知电场强度分布的电场中,电荷 q 在场中某点处所受的力 F,可由式(6-2)算得

$$
\boldsymbol {F} = q \boldsymbol {E}
$$

## 3 点电荷的电场强度

由库仑定律及电场强度定义式,可求得真空中点电荷周围电场的电场强度.

如图 6-4(a) 所示, 在真空中, 点电荷 Q 位于直角坐标系的原点 O, 由原点 O 指向场点 P 的位矢为 r. 若把试验电荷  $q_{0}$  置于场点 P, 由库仑定律式 (6-1) 和电场强度定义式 (6-2) 可得场点 P 处的电场强度为

$$
\boldsymbol {E} = \frac {\boldsymbol {F}}{q _ {0}} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q}{r ^ {2}} \boldsymbol {e} _ {r} \tag {6-3}
$$

其中  $e_{r}$  为位矢 r 的单位矢量，即  $e_{r}=r/r$ 。上式是在真空中点电荷 Q 所激发的电场中，任意点 P 处的电场强度表示式。从式（6-3）可以看出，如果点电荷为正电荷（即 Q>0），E 的方向与  $e_{r}$  的方向相同；如点电荷为负电荷（即 Q<0），则 E 的方向与  $e_{r}$  的方向相反 [图 6-4(b)]。

从式(6-3)还可以看出,在真空中,若将正点电荷 Q 放在原点 O,并以 r 为半径作一球面,球面上各处 E 的大小相等,E 的方向均沿位矢 r,具有球对称性.故真空中点电荷的电场是非均匀场,但具对称性,如图 6-5 所示.

## 4 电场强度叠加原理

一般来说,空间可能存在由许多个点电荷组成的点电荷系,那么点电荷系的电场强度如何计算呢?下面从力的叠加原理引出电场强度的叠加原理.

设真空中一点电荷系由  $Q_{1}$ 、 $Q_{2}$  和  $Q_{3}$  三个点电荷组成 [图 6-6(a)]，在场点 P 处放置一试验电荷  $q_{0}$ ，且  $Q_{1}$ 、 $Q_{2}$  和  $Q_{3}$  到点 P 的矢量分别为  $r_{1}$ 、 $r_{2}$  和  $r_{3}$ 。若试验电荷  $q_{0}$  受到  $Q_{1}$ 、 $Q_{2}$  和  $Q_{3}$  的作用力分别为  $F_{1}$ 、 $F_{2}$  和  $F_{3}$ ，根据力的叠加原理可得作用在试验电荷  $q_{0}$  上的力 F 为

![](images/page_174_image_15.webp)

图 6-4 点电荷的电场强度

![](images/page_174_image_17.webp)

<details>
<summary>text_image</summary>

+Q
E
E
E
E
E
E
</details>

图6-5 点电荷的电场具有对称性

![](images/page_175_image_2.webp)

图6-6 电场强度的叠加原理

![](images/page_175_image_4.webp)

<details>
<summary>text_image</summary>

dq
er
P
dE
</details>

图 6-7 带电体的电场强度

$$
\boldsymbol {F} = \boldsymbol {F} _ {1} + \boldsymbol {F} _ {2} + \boldsymbol {F} _ {3}
$$

由库仑定律可知 $F_{1}, F_{2}$ 和 $F_{3}$ 分别为

$$
\boldsymbol {F} _ {1} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q _ {0} Q _ {1}}{r _ {1} ^ {2}} \boldsymbol {e} _ {1}, \quad \boldsymbol {F} _ {2} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q _ {0} Q _ {2}}{r _ {2} ^ {2}} \boldsymbol {e} _ {2}, \quad \boldsymbol {F} _ {3} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q _ {0} Q _ {3}}{r _ {3} ^ {2}} \boldsymbol {e} _ {3}
$$

式中  $e_{1}$ 、 $e_{2}$  和  $e_{3}$  分别为矢量  $r_{1}$ 、 $r_{2}$  和  $r_{3}$  的单位矢量.

另外,按照电场强度定义式(6-2),可得点 P 处的电场强度为

$$
\boldsymbol {E} = \frac {\boldsymbol {F}}{q _ {0}} = \frac {\boldsymbol {F} _ {1}}{q _ {0}} + \frac {\boldsymbol {F} _ {2}}{q _ {0}} + \frac {\boldsymbol {F} _ {3}}{q _ {0}} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q _ {1}}{r _ {1} ^ {2}} \boldsymbol {e} _ {1} + \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q _ {2}}{r _ {2} ^ {2}} \boldsymbol {e} _ {2} + \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q _ {3}}{r _ {3} ^ {2}} \boldsymbol {e} _ {3}
$$

上面等式中最右边第一项、第二项和第三项分别为  $Q_{1}$ 、 $Q_{2}$  和  $Q_{3}$  各自存在时点 P 处的电场强度 [图 6-6(b)]，即

$$
E _ {1} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q _ {1}}{r _ {1} ^ {2}} e _ {1}, \quad E _ {2} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q _ {2}}{r _ {2} ^ {2}} e _ {2}, \quad E _ {3} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q _ {3}}{r _ {3} ^ {2}} e _ {3}
$$

于是有

$$
\boldsymbol {E} = \boldsymbol {E} _ {1} + \boldsymbol {E} _ {2} + \boldsymbol {E} _ {3} \tag {6-4a}
$$

式(6-4a)表明,三个点电荷在点P处激发的电场强度等于各个点电荷单独存在时该处电场强度的矢量和.上述结论虽是从三个点电荷组成的点电荷系得出的,显然不难推广至由任意数目点电荷所组成的点电荷系,故可以得出普遍结论如下:点电荷系所激发的电场中某点处的电场强度等于各个点电荷单独存在时对该点所激发的电场强度的矢量和.这就是电场强度的叠加原理,其数学表达式为

$$
\boldsymbol {E} = \sum_ {i = 1} ^ {n} \boldsymbol {E} _ {i} = \frac {1}{4 \pi \varepsilon_ {0}} \sum_ {i = 1} ^ {n} \frac {Q _ {i}}{r _ {i} ^ {2}} \boldsymbol {e} _ {i} \tag {6-4b}
$$

根据电场强度叠加原理,我们可以计算电荷连续分布的电荷系的电场强度.

如图 6-7 所示, 有一体积为 V, 电荷连续分布的带电体, 现在来计算点 P 处的电场强度. 首先, 我们在带电体上取一电荷元 dq, 其线度相对于 V 可视为无限小, 从而可将 dq 作为一个点电荷对待. 于是, dq 在点 P 的电场强度为

$$
\mathrm{d} E = \frac {1}{4 \pi \varepsilon_ {0}} \frac {\mathrm{d} q}{r ^ {2}} e _ {r}
$$

式中  $e_{r}$  为由 dq 指向点 P 的单位矢量. 其次, 取各电荷元对点 P 处的电场强度, 并求矢量积分. 于是可得电荷系在点 P 处的电场强度 E 为

$$
\boldsymbol {E} = \int_ {V} \mathrm{d} \boldsymbol {E} ^ {(1)} = \int_ {V} \frac {1}{4 \pi \varepsilon_ {0}} \frac {\boldsymbol {e} _ {r}}{r ^ {2}} \mathrm{d} q \tag {6-5}
$$

对于电荷连续分布的带电体, 若  $\rho$  为其电荷体密度, dV 为电荷元 dq 的体积元, 则 dq =  $\rho$  dV. 同理, 对电荷连续分布的面带电体和线带电体, 若  $\sigma$  为电荷面密度, dS 为 dq 的面积元,  $\lambda$  为电荷线密度, dl 为 dq 的线段元, 则分别有 dq =  $\sigma$  dS 和 dq =  $\lambda$  dl, 于是式(6-5)亦可写成

$$
E = \int_ {V} \frac {1}{4 \pi \varepsilon_ {0}} \frac {\rho e _ {r}}{r ^ {2}} \mathrm{d} V
$$

$$
\boldsymbol {E} = \int_ {S} \frac {1}{4 \pi \varepsilon_ {0}} \frac {\sigma \boldsymbol {e} _ {r}}{r ^ {2}} \mathrm{d} S \tag {6-6}
$$

$$
E = \int_ {l} \frac {1}{4 \pi \varepsilon_ {0}} \frac {\lambda e _ {r}}{r ^ {2}} \mathrm{d} l
$$

例1

在直角三角形 AOB 中,  $AO = 3.0 \, cm$ ,  $BO = 4.0 \, cm$ , 点电荷  $q_{1} = 1.5 \times 10^{-9} \, C$ ,  $q_{2} = -2.5 \times 10^{-9} \, C$ , 分别放置在 A、B 两点上, 如图 6-8 所示, 求 O 点的电场强度.

[分析]  $q_{1}, q_{2}$  周围空间各点的电场由两个点电荷共同产生，根据叠加原理，O 点的电场强度等于  $q_{1}$  和  $q_{2}$  单独存在时在该点产生的场强的矢量和.

[解答] 由题目所给数据并取  $\varepsilon_{0}=8.85\times10^{-12}C^{2}\cdot N^{-1}\cdot m^{-2}$ ，则

$q_{1}$ 单独存在时在 $O$ 点的场强 $E_{1}$ 的大小为

$$
E _ {1} = \frac {q _ {1}}{4 \pi \varepsilon_ {0} (A O) ^ {2}} = 1. 5 \times 1 0 ^ {4} \mathrm{V} \cdot \mathrm{m} ^ {- 1}
$$

$E_{1}$  的方向沿 y 轴负向.

$q_{2}$  单独存在时在 O 点的场强  $E_{2}$  的大小为

$$
E _ {2} = \frac {q _ {2}}{4 \pi \varepsilon_ {0} (B O) ^ {2}} = 1. 4 \times 1 0 ^ {4} \mathrm{V} \cdot \mathrm{m} ^ {- 1}
$$

$E_{2}$  的方向沿 x 轴正向.

O 点的合场强为  $E=E_{1}+E_{2}$ ，代入前面的计算结果得

![](images/page_176_image_18.webp)

<details>
<summary>text_image</summary>

y
A
q₁
y
β
E₂
O
α
E₁
E
B
q₂
x
</details>

图6-8

$$
E = \sqrt {E _ {1} ^ {2} + E _ {2} ^ {2}} = 2. 1 \times 1 0 ^ {4} \mathrm{V} \cdot \mathrm{m} ^ {- 1}
$$

$E$ 对 $x$ 轴的夹角 $\alpha$ 的大小为

$$
\alpha = \arctan \frac {\mid E _ {1} \mid}{\mid E _ {2} \mid} = 4 7 ^ {\circ}
$$

[注意] 电场强度的叠加是矢量叠加,计算时要给出矢量的大小和方向.

[拓展] 若已知  $A_{y}$ 、 $B_{y}$ 、 $\beta$ 、 $q_{1}$ 、 $q_{2}$ ，则 y 点的电场强度怎样计算？

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 为简便计，本书的体积分用“ $\int_{V}$ ”表示；面积分和线积分亦仿此.</span></small>

例 2

如图 6-9 所示, 正电荷 q 均匀地分布在半径为 R 的圆环上. 计算在环的轴线上任一点 P 处的电场强度.

[分析] 设圆环在如图所示的 yz 平面上, 坐标原点与环心相重合. 点 P 与环心 O 的距离为 x. 由题意知圆环上的电荷是均匀分布的, 故其电荷线密度  $\lambda = q / 2\pi R$ . 在环上取线段元 dl, 其电荷元 dq =  $\lambda$  dl. 此电荷元在点 P 处激发的电场强度为

$$
\mathrm{d} E = \frac {1}{4 \pi \varepsilon_ {0}} \frac {\lambda \mathrm{d} l}{r ^ {2}} e _ {r}
$$

由于电荷分布的对称性,圆环上各电荷元在点 P 处激发的电场强度 dE 的分布也具有对称性,且 dE 在垂直于 x 轴方向上的分量  $dE_{1}$  将互相抵消;而各电荷元在点 P 的电场强度沿 x 轴的分量  $dE_{x}$  都具有相同的方向,且  $dE_{x}=dE\cos\theta$ .

[解答] 由以上分析知

$$
E _ {\perp} = \int_ {l} \mathrm{d} E _ {\perp} = 0
$$

$$
E = E _ {x} = \int_ {l} \mathrm{d} E _ {x} = \int_ {l} \mathrm{d} E \cos \theta \tag {1}
$$

因为

$$
\mathrm{d} E \cos \theta = \frac {1}{4 \pi \varepsilon_ {0}} \frac {\lambda \mathrm{d} l}{r ^ {2}} \frac {x}{r} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {\lambda x}{(x ^ {2} + R ^ {2}) ^ {3 / 2}} \mathrm{d} l
$$

代入式(1)，有

$$
E = \frac {1}{4 \pi \varepsilon_ {0}} \frac {\lambda x}{(x ^ {2} + R ^ {2}) ^ {3 / 2}} \int_ {0} ^ {2 \pi R} \mathrm{d} l
$$

故知

$$
E = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q x}{(x ^ {2} + R ^ {2}) ^ {3 / 2}} \tag {2}
$$

上式表明,均匀带电圆环在轴线上任意点处的电场强度,是该点距环心 O 的距离 x 的函数,即  $E = E(x)$ . 图 6-10 作出了带电圆环轴线上 E-x 的分布图线.

[注意] 值得注意的有如下几个特殊点的电场强度:

![](images/page_177_image_18.webp)

<details>
<summary>text_image</summary>

dl
R
O
x
e_r
r
θ
P
dE_x
x
dE_⊥
dE
</details>

图6-9

(1) 若  $x \gg R$ ，则  $(x^{2} + R^{2})^{3/2} \approx x^{3}$ ，这时有

$$
E \approx \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{x ^ {2}} \tag {3}
$$

亦即在远离圆环的地方,可以把带电圆环看成为点电荷.

(2) 若  $x \approx 0, E \approx 0$ ，这表明环心处的电场强度为零.
（3）由  $dE/dx=0$  可求得电场强度极大的位置，故有

$$
\frac {\mathrm{d}}{\mathrm{d} x} \left[ \frac {1}{4 \pi \varepsilon_ {0}} \frac {q x}{(x ^ {2} + R ^ {2}) ^ {3 / 2}} \right] = 0
$$

得  $x=\pm\frac{\sqrt{2}}{2}R$  (4)

这表明，圆环轴线上具有最大电场强度的位置，位于原点 O 两侧的  $+\sqrt{2}R/2$  和  $-\sqrt{2}R/2$  处，见图 6-10.

![](images/page_177_chart_29.webp)

<details>
<summary>contour</summary>

| X | E |
| --- | --- |
| 0 | 0 |
| ~0.15 | \(-\sqrt{2}/2 R\) |
| ~0.45 | \(+\sqrt{2}/2 R\) |
</details>

图6-10

[拓展] 如果将均匀带电圆环换成均匀带电薄圆盘, 其轴线上的电场强度将怎样计算?

## 本节练习

1 比较库仑定律和万有引力定律,简述它们的相似之处和不同之处.
2 处于静电场中的电荷要受到电场力的作用,当电荷在电场中运动时电场力要对其做功.为什么在描述静电场的上述性质时要引入电场强度,而不直接用电场力来描述呢?

3 在电场中某一点的电场强度定义为  $E=\frac{F}{q_{0}}$ ，若该点没有试验电荷，则该点的电场强度为（）

(A) 0

(B) F

(C)  $\frac{F}{q_{0}}$

(D) 不能确定

4 在地球表面上通常有一竖直方向的电场,电子在此电场中受到一个向上的力,则电场强度的方向为()

(A) 向上

(B) 向下

(C) 向左

(D) 向右

## 6-2 高斯定理

上一节我们研究了描述电场性质的一个重要物理量——电场强度，并从叠加原理出发讨论了点电荷系和带电体的电场强度。为了更形象地描述电场，本节将在介绍电场线 $^{①}$ 的基础上，引进电场强度通量的概念；并导出静电场的重要定理——高斯定理。

## 一 电场线

为了形象地描述电场的分布,我们可以在电场中描绘一系列叫电场线的假想曲线,并且规定:电场线上每一点的切线方向与该点电场强度E的方向一致;在电场中的任一点处,过垂直于电场强度E的单位面积上的电场线数目等于该点处E的量值.图6-11是几种带电系统的电场线.

电场线不仅可以描述电场中场强的方向,如图6-11(d)中M、N两点处E的方向均与该点电场线的切线方向相同,而且电场线的密度分布还能表示电场强度E的大小.如图6-12所示,在电场中任取一个垂直于该点场强的面积元dS.设通过dS的电场线数为dN,则根据电场线的规定有如下关系:

$$
\frac {\mathrm{d} N}{\mathrm{d} S} = E \tag {6-7}
$$

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 电场线曾称电力线，按1996年全国自然科学名词审定委员会公布的《物理学名词》改用现名.力线名称最早是由英国实验物理学家法拉第提出的.法拉第是第一位认识场的物质性的科学家.</span></small>

图 6-11 几种典型电场的电场线分布图形

![](images/page_179_image_3.webp)

<details>
<summary>text_image</summary>

电场线
dS
E
</details>

图6-12 电场线密度与电场强度

式中 $\frac{dN}{dS}$ 也叫做电场线密度.

![](images/page_179_image_6.webp)

<details>
<summary>natural_image</summary>

Radial diagram with a central plus sign and multiple directional arrows radiating outward (no text or symbols)
</details>

(a)正点电荷

![](images/page_179_image_8.webp)

<details>
<summary>natural_image</summary>

Radial diagram with a central negative sign and multiple outward arrows, no text or symbols present
</details>

(b) 负点电荷

![](images/page_179_image_10.webp)

<details>
<summary>text_image</summary>

Diagram illustrating electric field lines around two positive charges, with arrows indicating direction and a partial Chinese text at the bottom right.
</details>

(c)两个等量正点电荷

![](images/page_179_image_12.webp)

<details>
<summary>text_image</summary>

E N
- +
M
E
</details>

(d) 两个等量异号点电荷

![](images/page_179_image_14.webp)

<details>
<summary>text_image</summary>

+2q
-q
</details>

(e) 两个不等量异号点电荷

![](images/page_179_image_16.webp)

<details>
<summary>natural_image</summary>

Pure diagram of parallel arrows pointing in a rectangular field, no text or symbols present
</details>

(f)均匀带等值异号电荷的两平行板

静电场的电场线有如下特点:① 电场线总是始于正电荷,终止于负电荷,不形成闭合曲线;② 任何两条电场线都不能相交,这是因为电场中每一点处的电场强度只能有一个确定的方向.

由图 6-11(f) 可以看出, 带等值而异号电荷的两平行板中间部分电场的电场线密度处处相同, 而且方向一致. 这表明电场中的 E 处处相同 (方向处处一致, 大小处处相等), 这种电场叫做匀强电场或均匀电场. 而图 6-11 中其他几种电场则都是非均匀电场.

## 二 电场强度通量

我们把垂直通过电场中某一个面的电场线数叫做通过这个面的电场强度通量,用符号  $\Phi_{e}$  表示.下面先讨论匀强电场中电场强度通量  $\Phi_{e}$ .设在匀强电场中取一个平面 S,并使它和电场强度方向垂直[图 6-13(a)].由于匀强电场的电场强度处处相等,所以电场线密度也应处处相等.这样,通过面 S 的电场强度通量为

$$
\Phi_ {e} = E S \tag {6-8}
$$

如果平面 S 与匀强电场的 E 不垂直,那么面 S 在电场空间可取许多方位.为了把面 S 在电场中的大小和方位两者同时表示出来,我们引入面积矢量 S,规定其大小为 S,其方向用它的单位法线矢量  $e_{n}$  来表示,有  $S=Se_{n}$ .在图6-13(b)中, $e_{n}$  与 E 之间的夹角为  $\theta$ .因此,这时通过面 S 的电场强度通量为

$$
\Phi_ {\mathrm{e}} = E S \cos \theta \tag {6-9a}
$$

由矢量标积的定义可知, $ES\cos\theta$ 为矢量E和S的标积,故上式可用矢量表示为

$$
\Phi_ {\mathrm{e}} = \boldsymbol {E} \cdot \boldsymbol {S} = \boldsymbol {E} \cdot S \boldsymbol {e} _ {\mathrm{n}} \tag {6-9b}
$$

如果电场是非匀强电场,并且面 S 是任意曲面[图 6-13(c)],则可以把曲面分成无限多个面积元 dS,每个面积元 dS 都可看成是一个小平面,在面积元 dS 上,E 也处处相等.仿照上面的办法,若  $e_{n}$  为面积元 dS 的单位法线矢量,则  $dS = dSe_{n}$ .如  $e_{n}$  与 E 成  $\theta$  角,则通过面积元 dS 的电场强度通量为

$$
\mathrm{d} \Phi_ {\mathrm{e}} = E \mathrm{d} S \cos \theta = E \cdot \mathrm{d} S \tag {6-10}
$$

所以通过曲面 S 的电场强度通量  $\Phi_{e}$ ，就等于通过面 S 上所有面积元 dS 的电场强度通量  $d\Phi_{e}$  的总和，即

$$
\Phi_ {\mathrm{e}} = \int_ {S} \mathrm{d} \Phi_ {\mathrm{e}} = \int_ {S} E \cos \theta \mathrm{d} S = \int_ {S} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} \tag {6-11}
$$

式中“ $\int_{S}$ ”表示对整个曲面 S 进行积分.

如果曲面是闭合曲面,式(6-11)中的曲面积分应换成对闭合曲面积分,闭合曲面积分用“ $\oint_{S}$ ”表示,故通过闭合曲面的电场强度通量为

$$
\Phi_ {e} = \oint_ {S} E \cos \theta \mathrm{d} S = \oint_ {S} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} \tag {6-12}
$$

一般来说,通过闭合曲面的电场线,有些是“穿进”的,有些是“穿出”的.这也就是说,通过曲面上各个面积元的电场强度通量 $d\Phi_{e}$ 有正、有负.为此规定:曲面上某点的法线矢量的方向是垂

![](images/page_180_image_16.webp)

<details>
<summary>text_image</summary>

S
eₙ
E
</details>

(a) $\Phi_{\mathrm{e}} = ES$

![](images/page_180_image_18.webp)

<details>
<summary>text_image</summary>

S
e_n
θ
E
θ
</details>

(b)  $\Phi_{e}=E\cdot S$

![](images/page_180_image_20.webp)

<details>
<summary>text_image</summary>

S
dS
e_n
θ
E
</details>

(c) $\Phi_{\mathrm{e}} = \int_{S}E\cdot \mathrm{d}S$

图6-13 电场强度通量的计算

图 6-14 通过闭合曲面上不同地方面积元的电场强度通量正负的判别

直指向曲面外侧的 $^{①}$ .依照这个规定,如图6-14所示,在曲面的A处,电场线从外穿进曲面里, $\theta>90^{\circ}$ ,所以 $d\Phi_{e}$ 为负;在B处,电场线从曲面里向外穿出, $\theta<90^{\circ}$ ,所以 $d\Phi_{e}$ 为正;而在C处,电场线与曲面相切, $\theta=90^{\circ}$ ,所以 $d\Phi_{e}$ 为零.

![](images/page_181_image_4.webp)

<details>
<summary>flowchart</summary>

```mermaid
graph LR
  A["Path A"] --> B["Path B"]
  C["Point C"] --> D["Path C"]
  E["Path E"] --> F["Path E"]
  B --> G["Path B"]
  D --> H["Path D"]
  F --> I["Path E"]
```
</details>

## 三 高斯定理

![](images/page_181_image_6.webp)

<details>
<summary>natural_image</summary>

Portrait of an elderly man in 18th-century attire (no visible text or symbols)
</details>

![](images/page_181_image_7.webp)

![](images/page_181_image_8.webp)

文档:静电学的数学研究

既然可以用电场线来形象地描述电荷所激发的电场,那么,对一定量的电荷来说,通过空间某一给定闭合曲面的电场线数也应是一定的.可见,这两者之间必有确定的关系.高斯通过缜密运算论证了这个关系,这就是著名的高斯定理.

高斯(Carl Friedrich Gauss,1777—1855),德国数学家、天文学家和物理学家.高斯在数学上建树颇丰,有“数学王子”美称.他与另一位德国物理学家韦伯(Wilhelm Eduard Weber,1804—1891)制成第一台有线电报机和建立了地磁观测台.高斯还创立了电磁学量的绝对单位制.

设真空中有一个正点电荷 $q$ ，被置于半径为 $R$ 的球面中心(图6-15).由点电荷电场强度公式(6-3)可知，球面上各点电场强度 $\pmb{E}$ 的大小均等于

$$
E = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{R ^ {2}}
$$

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 我们知道，闭合曲面把空间分成两部分，即闭合曲面内和闭合曲面外。因此，闭合曲面上任意面积元 $\mathrm{d}S$ 的法线矢量，就有外法线矢量和内法线矢量之分。在研究诸如电场强度通量、高斯定理这类问题时，我们规定闭合曲面上面积元 $\mathrm{d}S$ 的外法线矢量为正法线矢量。</span></small>

E 的方向则沿径矢方向向外. 在球面上任取一面积元 dS, 其正单位法线矢量  $e_{n}$  与场强 E 的方向相同, 即 E 与面积元 dS 垂直 (与 dS 平行). 根据式 (6-11), 通过 dS 的电场强度通量为

$$
\mathrm{d} \varPhi_ {\mathrm{e}} = E \cdot \mathrm{d} S = E \mathrm{d} S = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{R ^ {2}} \mathrm{d} S
$$

于是通过整个球面的电场强度通量为

$$
\Phi_ {e} = \oint_ {S} \mathrm{d} \Phi_ {e} = \oint_ {S} \boldsymbol {E} \cdot \mathrm{d} S = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{R ^ {2}} \oint_ {S} \mathrm{d} S = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{R ^ {2}} \cdot 4 \pi R ^ {2}
$$

得  $\Phi_{e}=\oint_{S}E\cdot dS=\frac{q}{\varepsilon_{0}}$  (6-13)

即通过球面的电场强度通量等于球面所包围的电荷 q 除以真空电容率.从电场线的观点看来,若 q 为正电荷,从 +q 穿出球面的电场线数为  $q/\varepsilon_{0}$ ; 若 q 为负电荷,则穿入球面并会聚于 -q 的电场线数为  $q/\varepsilon_{0}$ .

如果被包围点电荷不在球心或闭合曲面形状是任意的,可以证明 $^{①}$ ,式(6-13)仍能成立.这就是说,在点电荷q的电场中,通过包围q的闭合曲面的电场强度通量与闭合曲面的形状无关,其值都等于 $q/\varepsilon_{0}$ .当q>0时, $\Phi_{e}>0$ ,这表示电场线从闭合曲面内向外穿出,或者说电场线从正电荷发出;当q<0时, $\Phi_{e}<0$ ,这表示电场线从外面穿进闭合曲面,或者说电场线会聚于负电荷.

如果点电荷位于闭合曲面之外(图6-16)，那么通过此闭合曲面的电场强度通量又将为多少呢？从图中可以看出，进入闭合曲面的电场线数与穿出闭合曲面的电场线数相等，故穿过闭合曲面的电场强度通量为零。由此不难推断，若在电场中所取的闭合曲面内不含有电荷，或者所含电荷的代数和为零时，穿过此闭合曲面的电场强度通量必为零，即

$$
\Phi_ {e} = \oint_ {S} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} = 0 \quad (\text {闭合曲面内不含净电荷})
$$

对于点电荷系激发的电场,穿过任意闭合曲面的电场强度通量为 $^{②}$

$$
\oint \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} = \frac {1}{\varepsilon_ {0}} \sum_ {i = 1} ^ {n} q _ {i} ^ {\mathrm{in}} \tag {6-14}
$$

式中 $\sum_{i=1}^{n} q_i^{\mathrm{in}}$ 是闭合曲面内所含电荷的代数和. 式 (6-14) 表明: 在真空静电场中, 穿过任意闭合曲面的电场强度通量等于该闭合曲面所包围的所有电荷的代数和除以  $\varepsilon_{0}$ . 这就是真空中静电场的高斯定理. 在高斯定理中, 我们常把所选取的闭合曲面称为高斯面, 所以, 穿过任意高斯面的电场强度通量只与高斯面所包围的电荷系有关, 而与高斯面的形状无关, 也与电荷系的电荷分布情况无关.

![](images/page_182_image_14.webp)

<details>
<summary>text_image</summary>

R
+ q
dS
e_n
E
</details>

图6-15 导出高斯定理用图

![](images/page_182_image_16.webp)

<details>
<summary>text_image</summary>

Diagram illustrating electric field lines around a charged particle with labeled electric field vector E
</details>

图6-16 点电荷在闭合曲面之外

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 参阅马文蔚等改编《物理学》(第六版)上册第5-4节,高等教育出版社,2014年.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 参阅马文蔚等编《物理学教程》(第三版)下册第9-4节,高等教育出版社,2016年.</span></small>

应当指出.虽然高斯定理是在库仑定律的基础上得出的,但库仑定律是从电荷间的作用反映静电场的性质,而高斯定理则是从场和场源电荷间的关系反映静电场的性质.从场的研究方面来看,高斯定理比库仑定律更基本,应用范围更广泛.库仑定律只适用于静电场,而高斯定理不但适用于静电场,对变化电场也是适用的,它是电磁场理论的基本方程之一.

## 四 高斯定理应用举例

高斯定理的一个重要应用就是计算带电体周围电场的电场强度 $^{①}$ .一般来说,高斯定理的数学表达式属于面积分,故而在计算上比较复杂.但如所论及的电场是均匀的电场,或者电场的分布是对称的,就为我们选取合适的闭合曲面提供了条件,从而使面积分变得简单易算.所以分析电场的对称性是应用高斯定理求电场强度的一个十分重要的问题,必须予以重视.下面举几个例子,说明如何应用高斯定理来计算对称分布的电场的电场强度.

例 1

设有一半径为 R，均匀带电荷为 Q 的球面。求球面内部和外部任意点的电场强度 E。

[分析] 电荷 Q 可近似认为均匀分布在半径为 R 的球面上.由于电荷分布是球对称的,所以 E 的分布也是球对称的.则在同一球面上各点 E 的大小相等,且 E 与球面上各处的 dS 相垂直.

[解答] 如果点 P 在如图 6-17(a) 所示的球面内部, 那么以球心到点 P 的距离  $r(r < R)$  为半径所作的球面——高斯面内没有电荷, 即  $\sum q = 0$ . 由高斯定理式 (6-14) 可得

$$
\oint_ {S} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} = E \cdot 4 \pi r ^ {2} = 0
$$

有

$$
E = 0 \quad (r <   R) \tag {1}
$$

上式表明,均匀带电球面内部的电场强度为零.

如图 6-17(b) 所示, 以球心到球面外部点 P 的距离  $r(r > R)$  为半径作一球面, 显然点 P 在此球面上. 以此球面为高斯面, 它所包围的电荷为 Q. 由高斯定理可得

$$
\oint_ {S} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} = E \cdot 4 \pi r ^ {2} = \frac {Q}{\varepsilon_ {0}}
$$

于是点 $P$ 的电场强度为

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 高斯定理还有其他方面的应用,如在第6-3节中将用之以讨论静电平衡时导体的电荷分布和电场强度分布等.</span></small>

![](images/page_184_image_2.webp)

<details>
<summary>text_image</summary>

带电球面
P
r
O
R
高斯面
</details>

(a) 高斯面在带电球面内部， $\Sigma q=0$

![](images/page_184_image_4.webp)

<details>
<summary>text_image</summary>

带电球面
P
r
O
R
高斯面
</details>

(b) 高斯面在带电球面外部， $\Sigma q = Q$

![](images/page_184_chart_6.webp)

<details>
<summary>line</summary>

| r | E |
| --- | --- |
| R | ~High Value |
</details>

(c) 均匀带电球面的E随r变化曲线

图 6-17

$$
E = \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q}{r ^ {2}} \quad (r > R) \tag {2}
$$

上式表明,均匀带电球面在其外部的电场强度,与等量电荷全部集中在球心时的电场强度相同.

由式(1)和式(2)可作如图6-17(c)的E-r曲线.从曲线上可以看出,球面内(r&lt;R)的E为零,球面外(r&gt;R)的E与 $r^{2}$ 成反比,球面处(r=R)的电场强度有跃变.

[注意] 之所以选与均匀带电球面同心的球面作为高斯面, 是因为电场的分布具有球对称性且所选高斯面上的场强大小是相等的.

[拓展] 若为一半径为 R 的均匀带电球体, 所带电荷量为 Q, 则其球内外的电场如何分布?

## 例 2

设有一无限大①的均匀带电平面,单位面积上所带的电荷即电荷面密度为  $\sigma$ . 求距离该平面为 r 处某点的电场强度.

[分析] 由于均匀带电平面是无限大的, 带电平面两侧附近的电场具有对称性, 所以平面两侧的电场强度垂直于该平面 [图 6-18(a)].

[解答] 取如图 6-18(b) 所示的高斯面, 此高斯面是个圆柱面, 它穿过带电平面, 且对带电平面是对称的. 其侧面的法线与电场强度垂直, 所以, 通过侧面的电场强度通量为零. 而底面的法线与电场强度平行, 且底面上电场强度大小相等, 所以通过两底面的电场强度通量各为 ES, 此处 S 是底面的面积. 已知带电平面的电荷面密度为  $\sigma$ , 根据高斯定理可有

![](images/page_184_image_18.webp)

<details>
<summary>text_image</summary>

+σ
E
E
</details>

(a)

![](images/page_184_image_20.webp)

<details>
<summary>text_image</summary>

E
S
E
</details>

(b)

图6-18

① 实际上并不存在数学意义上的“无限大”平面.但是,如果某平面中部附近有一点P,点P到平面的垂直距离r远小于平面的线度,那么从点P来看,看不到平面的边.因此所谓“无限大”平面是抽象的物理模型,只有当场点很接近带电平面时,才能把平面当成是“无限大”平面来处理.

$$
2 E S = \frac {\sigma S}{\varepsilon_ {0}}
$$

得 $E = \frac{\sigma}{2\varepsilon_0}$

上式表明,无限大均匀带电平面的 E 与场点到平面的距离无关,而且 E 的方向与带电平面垂直.无限大带电平面的电场为均匀电场.

[注意] 若均匀带电平面为有限大小,则高斯定理仍然成立,但不能方便地用高斯定理求得电场强度. [拓展] 对于两均匀带等量异号电荷的无限大平行平面,其两平面之外的电场强度

$$
E = 0
$$

而两平面之间的电场强度大小为

$$
E = \frac {\sigma}{\varepsilon_ {0}}
$$

E 的方向由带正电的平面指向带负电的平面, 见图 6-11(f) 中两平行板中间部分的电场分布.

试用场强叠加原理推导上述结果.

## 本节练习

1 高斯定理 $\oint E \cdot \mathrm{d}S = \sum q / \varepsilon_0$ 中的电场强度 $E$ 是由下述哪些电荷所激发的？（）

(A) 高斯面内的电荷
(B) 高斯面外的电荷
(C) 高斯面内外的所有电荷
(D) 高斯面内的正电荷

2 方便地应用高斯定理求电场强度需要什么条件？简述原因.

3 一个点电荷 q 放在球形高斯面的球心处,试问在下列哪种情况下,穿过这高斯面的电场强度通量会发生变化?()

(A) 将第二个点电荷放在高斯球面外附近
(B) 将第二个点电荷放在高斯球面内
(C) 将原来的点电荷移动使其离开球心,但仍在高斯球面内
(D) 将一对等量异号的点电荷放入高斯球面内

4 有一个球形的橡皮气球,电荷均匀地分布在表面上,在此气球被吹大的过程中若设电荷仍然均匀地分布在表面上,则电场强度发生变化的是下列哪个点?()

(A) 处于球心的点
(B) 始终在气球外部的点(相对于球心距离不变)
(C) 始终在气球内部的点
(D) 被气球表面掠过的点

## 6-3 静电场的环路定理 电势

在牛顿力学中,我们曾论证了保守力——万有引力和弹性力对质点做功只与起始和终了位置有关,而与路径无关这一重要特性,并由此而引入相应的势能概念.那么静电场力是否也具有保守力做功的特性？而由此可引入电势能的概念吗？

## 一 静电场力所做的功

如图6-19所示，有一正点电荷 $q$ 固定于原点 $O$ ，试验电荷 $q_{0}$ 在 $q$ 的电场中由点 $A$ 沿任意路径ACB到达点 $B.$ 在路径上点 $C$ 处取位移元 $\mathrm{d}l$ ，从原点 $O$ 到点 $C$ 的位矢为 $\pmb{r}$ .电场力对 $q_{0}$ 做的元功为

$$
\mathrm{d} W = q _ {0} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l}
$$

代入点电荷的电场强度,元功可写为

$$
\mathrm{d} W = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q q _ {0}}{r ^ {2}} e _ {r} \cdot \mathrm{d} l
$$

从图 6-19 可以看出, $e_{r} \cdot dl = dl\cos\theta = dr$ , 式中  $\theta$  是 E 与 dl 之间的夹角. 所以上式可写成

$$
\mathrm{d} W = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q q _ {0}}{r ^ {2}} \mathrm{d} r
$$

于是,在试验电荷  $q_{0}$  从点 A 移至点 B 的过程中,电场力所做的总功为

$$
W = \int \mathrm{d} W = \frac {q q _ {0}}{4 \pi \varepsilon_ {0}} \int_ {r _ {A}} ^ {r _ {B}} \frac {\mathrm{d} r}{r ^ {2}} = \frac {q q _ {0}}{4 \pi \varepsilon_ {0}} \left(\frac {1}{r _ {A}} - \frac {1}{r _ {B}}\right) \tag {6-15}
$$

式中  $r_{A}$  和  $r_{B}$  分别为试验电荷移动时的起点和终点距点电荷 q 的距离。上式表明，在点电荷 q 的非匀强电场中，电场力对试验电荷  $q_{0}$  所做的功，只与其移动时的起始和终了位置有关，与所经历的路径无关。

任意带电体都可看成由许多点电荷组成的点电荷系.由电场强度叠加原理已知,点电荷系的电场强度E为各点电荷电场强度的叠加,即 $E=E_{1}+E_{2}+\cdots$ ,因此任意点电荷系的电场力对试验电荷 $q_{0}$ 所做的功,等于组成此点电荷系的各点电荷的电场力所做功的代数和,即

$$
W = q _ {0} \int_ {l} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = q _ {0} \int_ {l} \boldsymbol {E} _ {1} \cdot \mathrm{d} \boldsymbol {l} + q _ {0} \int_ {l} \boldsymbol {E} _ {2} \cdot \mathrm{d} \boldsymbol {l} + \dots
$$

上式中每一项都与路径无关,所以它们的代数和也必然与路径无关.由此得出如下结论:一试验电荷 $q_{0}$ 在静电场中从一点沿任意路径运动到另一点时,静电场力对它所做的功,仅与试验电荷 $q_{0}$ 及路径的起点和终点的位置有关,而与该路径的形状无关.

应当指出,在静电场中,电场力对试验电荷做功与路径无关是静电场的一个重要性质,这与万有引力和弹性力做功的特性是一样的.

![](images/page_186_image_17.webp)

<details>
<summary>text_image</summary>

B
dr
dl
r_B
r'
C
e_r
θ
E
O
q
e_r
r_A
A
</details>

图 6-19 非匀强电场中电场力所做的功

![](images/page_187_image_2.webp)

<details>
<summary>text_image</summary>

A
B
C
D
E
</details>

图 6-20  $q_{0}$  沿闭合路径移动一周
电场力做功为零

## 二 静电场的环路定理

由上述静电场力做功与路径无关这一特点出发,可以得出静电场的另一重要定理——静电场环路定理.

如图 6-20 所示, 设试验电荷  $q_{0}$  在静电场中运动, 经历的闭合路径为 ABCDA, 电场力做的功为

$$
W = q _ {0} \oint_ {l} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = q _ {0} \int_ {A B C} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} + q _ {0} \int_ {C D A} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} \tag {6-16}
$$

由于电场力做功与路径无关,即

$$
q _ {0} \int_ {A D C} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = q _ {0} \int_ {A B C} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l}
$$

将上式代入式(6-16)得

$$
q _ {0} \oint_ {l} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = q _ {0} \int_ {A B C} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} - q _ {0} \int_ {A D C} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = 0
$$

由于 $q_{0}$ 不为零，故上式成立的条件为

$$
\oint_ {l} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = 0 \tag {6-17}
$$

上式表明,在静电场中,电场强度 E 沿任意闭合路径的线积分为零.E 沿任意闭合路径的线积分又叫做 E 的环流,故上式也表明,在静电场中电场强度 E 的环流为零,这叫做静电场的环路定理.它与高斯定理一样,也是表述静电场性质的一个重要定理.

至此,我们论证了静电场力与万有引力、弹性力一样,是保守力;静电场是保守场.

## 三 电势能

在力学中,由于重力、弹性力这一类保守力具有做功与路径无关的特点,曾引进重力势能和弹性势能.静电场力也是保守力,它对试验电荷所做的功也具有与路径无关的特性,因此也可以引进相应的势能.

与物体在重力场中具有重力势能,并且可以用重力势能的改变量来量度重力所做的功一样,我们可以认为,电荷在静电场中的一定位置上具有一定的电势能,这个电势能是属于电荷-电场系统的，而静电场力对电荷所做的功就等于电荷电势能的改变量.如果以 $E_{\mathrm{pA}}$ ①和 $E_{\mathrm{pB}}$ 分别表示试验电荷 $q_{0}$ 在电场中点$A$ 和点 $B$ 处的电势能，则试验电荷从 $A$ 移动到 $B$ ，静电场力对它做的功为

$$
W _ {A B} = E _ {\mathrm{pA}} - E _ {\mathrm{pB}} = - (E _ {\mathrm{pB}} - E _ {\mathrm{pA}})
$$

或

$$
q _ {0} \int_ {A B} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = E _ {\mathrm{pA}} - E _ {\mathrm{pB}} = - (E _ {\mathrm{pB}} - E _ {\mathrm{pA}}) \tag {6-18}
$$

在国际单位制中,电势能的单位是焦耳,符号为J.

电势能也和重力势能一样, 是一个相对的量. 在重力场中, 要决定某点的重力势能, 就必须先选择一个势能为零的参考点, 与此相似, 要决定电荷在电场中某一点电势能的值, 也必须先选择一个电势能参考点, 并设该点的电势能为零. 这个参考点的选择是任意的, 处理问题时怎样方便就怎样选取. 在式(6-18)中, 若选 $q_{0}$ 在点 $B$ 处的电势能为零, 即 $E_{\mathrm{pB}} = 0$, 则有

$$
E _ {\mathrm{pA}} = q _ {0} \int_ {A B} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} \quad (E _ {\mathrm{pB}} = 0) \tag {6-19}
$$

这表明,试验电荷  $q_{0}$  在电场中某点处的电势能,在数值上等于把它从该点移到零势能处静电场力所做的功.

## 四 电势

## 1 电势

电势是描述静电场性质的另一个重要物理量.在式(6-18)中,如取

$$
V _ {A} = E _ {\mathrm{pA}} / q _ {0}, \quad V _ {B} = E _ {\mathrm{pB}} / q _ {0}
$$

$V_{A}$ 和 $V_{B}$ 分别称为点 $A$ 和点 $B$ 的电势，那么式(6-18)可写成

$$
V _ {A} = \int_ {A B} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} + V _ {B} \tag {6-20}
$$

从上式可以看出,电场中点 A 的电势  $V_{A}$  在数值上等于将单位正试验电荷从点 A 移至点 B 时,电场力所做的功  $\int_{AB} E \cdot dl$  与点 B 的电势  $V_{B}$  之和.同样,电势也是一个相对的量,要确定点 A 的电势,必须知道参考点 B 的电势  $V_{B}$ .原则上  $V_{B}$  可取任意值.但是为方便起见,对电荷分布在有限空间的情况来说,通常取点 B 在无限远处,并令无限远处的电势能和电势为零,即  $E_{pB}=0, V_{B}=0$ . 于是,电场中点 A 的电势为

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 按照物理量符号国家标准的规定，电势能用符号 $E_{\mathrm{p}}$ 表示，电场强度用符号 $E$ 表示，请读者注意区别.</span></small>

$$
V _ {A} = \int_ {A \infty} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} \tag {6-21}
$$

上式表明,电场中某一点A的电势 $V_{A}$ ,在数值上等于把单位正试验电荷从点A移到无限远处时,静电场力所做的功.

电势是一个标量,它的单位是伏特,简称伏,它的符号为  $V^{①}$ .

电场中点 A 和点 B 两点间的电势差用符号  $U_{AB}$  表示. 式 (6-20) 可写成

$$
U _ {A B} = V _ {A} - V _ {B} = - (V _ {B} - V _ {A}) = \int_ {A B} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} \tag {6-22}
$$

<table><tr><td colspan="4">几种常见的电势差</td></tr><tr><td>生物电</td><td> $10^{-3}$  V</td><td>家用电源</td><td>110 V 或 220 V</td></tr><tr><td>普通干电池</td><td>1.5 V</td><td>高压输电线</td><td>已达  $5.5 \times 10^{5}$  V</td></tr><tr><td>汽车电源</td><td>12 V</td><td>闪电</td><td> $10^{8} \sim 10^{9}$  V</td></tr></table>

这就是说,静电场中 A、B 两点的电势差  $U_{AB}$ , 在数值上等于把单位正试验电荷从点 A 移到点 B 时, 静电场力所做的功. 因此, 如果把电荷 q 从点 A 移到点 B, 静电场力所做的功  $W_{AB}$  为

$$
W _ {A B} = q \int_ {A B} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = q U _ {A B} = q (V _ {A} - V _ {B}) = - q (V _ {B} - V _ {A}) \tag {6-23}
$$

顺便指出,在原子、原子核物理中,电子、质子等粒子的能量也常用电子伏作单位,符号为 eV.1 eV 表示 1 个电子通过 1 V 电势差时所获得的能量.电子伏与焦耳间的关系为

$$
1 \mathrm{eV} = 1. 6 0 2 \times 1 0 ^ {- 1 9} \mathrm{J}
$$

应当指出,电场中某一点的电势值与电势为零的参考点的选取有关,而电场中任意两点的电势差则与电势为零的参考点的选取无关.

在实用中,常取大地的电势为零.这样,任何导体接地后,就认为它的电势也为零.如某点相对于大地的电势差为380 V,那么该点的电势就为380 V.在电子仪器中,常取机壳或公共地线的电势为零,各点的电势值就等于它们与公共地线(或机壳)之间的电势差;只要测出这些电势差的数值,就很容易判定仪器工作是否正常.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 伏特这个单位名称,是为纪念意大利物理学家伏打(A.Volta,1745—1827)而命名的.他对电流的早期研究作出了重要贡献,率先提出了电的接触学说,发现了由两种不同的第一类导体(金属)和第二类导体(电解液)构成的最初电源,并由此发明伏打电堆和伏打电池,成功地实现了将化学能转化为电能.他的发明成为后一段时期内获得稳定电流的唯一手段,为后来的一些关键性实验(如奥斯特电流磁效应实验和法拉第电磁感应实验等)提供了必需的电源.</span></small>

## 2 点电荷电场的电势

设在点电荷 q 的电场中, 点 P 距点电荷 q 的距离为 r, 因为电场力的功与路径无关, 取从 P 点到无限远的射线为积分路径, 由式(6-21)和式(6-3)可得点 P 的电势为

$$
V = \int_ {P} ^ {\infty} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = \int_ {r} ^ {\infty} E \mathrm{d} r = \frac {q}{4 \pi \varepsilon_ {0}} \frac {1}{r} \tag {6-24}
$$

上式表明, 当 q>0 时, 电场中各点的电势都是正值, 随 r 的增加而减小; 但当 q<0 时, 电场中各点的电势则是负值, 而在无限远处的电势虽为零, 但电势却最高.

## 3 电势的叠加原理

如图 6-21 所示, 真空中有一点电荷系  $q_{1}, q_{2}, \cdots, q_{i}, \cdots, q_{n}$ , 其中有的是正电荷, 有的是负电荷. 这个点电荷系所激发的电场中某点的电势如何计算呢?

从电场强度叠加原理我们知道,点电荷系的电场中某点的电场强度 E,等于各个点电荷独立存在时在该点建立的电场强度的矢量和,即

$$
\boldsymbol {E} = \boldsymbol {E} _ {1} + \boldsymbol {E} _ {2} + \dots + \boldsymbol {E} _ {i} + \dots + \boldsymbol {E} _ {n}
$$

于是,根据电势的定义式(6-21),可得点电荷系电场中点A的电势为

$$
\begin{array}{l} V _ {A} = \int_ {A \infty} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = \int_ {A \infty} \boldsymbol {E} _ {1} \cdot \mathrm{d} \boldsymbol {l} + \int_ {A \infty} \boldsymbol {E} _ {2} \cdot \mathrm{d} \boldsymbol {l} + \dots + \\ \int_ {A \infty} E _ {i} \cdot \mathrm{d} l + \dots + \int_ {A \infty} E _ {n} \cdot \mathrm{d} l \\ = V _ {1} + V _ {2} + \dots + V _ {i} + \dots + V _ {n} \\ \end{array}
$$

式中  $V_{1}, V_{2}, \cdots, V_{i}, \cdots, V_{n}$  分别为点电荷  $q_{1}, q_{2}, \cdots, q_{i}, \cdots, q_{n}$  独立激发的电场中点 A 的电势. 由点电荷电势的计算式 (6-24), 上式可写成

$$
V _ {A} = \sum_ {i = 1} ^ {n} \frac {1}{4 \pi \varepsilon_ {0}} \frac {q _ {i}}{r _ {i}} \tag {6-25}
$$

上式表明,点电荷系所激发的电场中某点的电势,等于各点电荷单独存在时在该点建立的电势的代数和.这一结论叫做静电场的电势叠加原理.式(6-25)是它的数学表达式.

若一带电体上的电荷是连续分布的,则可把它分成如图6-22所示的无限多个电荷元dq,每一电荷元在电场中点A建立的电势为

![](images/page_190_image_17.webp)

<details>
<summary>text_image</summary>

+q₁
r₁
A
E₂
r₂
-q₂
rₙ
+Eₙ
E₁
+qₙ
</details>

图 6-21 讨论电势叠加原理用图

![](images/page_190_image_19.webp)

<details>
<summary>text_image</summary>

dq
r
A
</details>

图 6-22 电荷连续分布带电体所建立的电势

$$
\mathrm{d} V = \frac {1}{4 \pi \varepsilon_ {0}} \frac {\mathrm{d} q}{r}
$$

而该点的电势则为这些电荷元电势的叠加,即

$$
V = \frac {1}{4 \pi \varepsilon_ {0}} \int \frac {\mathrm{d} q}{r} \tag {6-26}
$$

把式(6-26)和式(6-5)相比可以看出,求电势的积分是一个标量积分,而求电场强度的积分则是一个矢量积分.所以一般来说,求电势要比求电场强度来得简便一些.

例 1

在真空中,有一电荷为 Q, 半径为 R 的均匀带电球壳, 其电荷是面分布的. 试求其产生的电场中电势的分布.

[分析] 从第6-2节的例1,我们已知均匀带电球壳的场强分布为

$$
E = \left\{ \begin{array}{c c} \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q}{r ^ {2}} e _ {r} & (r > R) \\ 0 & (r <   R) \end{array} \right. \tag {1}
$$

场强 E 沿径矢方向,  $e_{r}$  为沿径矢的单位矢量. 由于已知场强 E 的分布函数, 可以利用式 (6-21) 选沿  $e_{r}$  方向的直线为积分路径求电势分布.

[解答] 在球壳外 $(r>R)$ 有

$$
\begin{array}{l} V (r) = \int_ {r} ^ {\infty} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = \int_ {r} ^ {\infty} \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q}{r ^ {2}} \mathrm{d} r \\ = \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q}{r} \tag {2} \\ \end{array}
$$

上式表明,均匀带电球壳外一点的电势,与球上电荷全部集中于球心时的电势是一样的.

在球壳内 $(r<R)$ ，则式(6-21)中的积分分为两段:

$$
\begin{array}{l} V (r) = \int_ {r} ^ {\infty} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = \int_ {r} ^ {R} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} + \int_ {R} ^ {\infty} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} \\ = 0 + \int_ {R} ^ {\infty} \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q}{r ^ {2}} \mathrm{d} r = \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q}{R} \tag {3} \\ \end{array}
$$

上式表明带电球壳为一等势体,球壳内各处的电势与球壳表面的电势相等.

由式(2)和式(3)可得均匀带电球壳内、外的电势分布曲线,如图6-23所示.

![](images/page_191_chart_18.webp)

<details>
<summary>line</summary>

| r | V |
| --- | --- |
| 0 | Constant |
| R | Constant |
| 2R | \(Q / (4\pi\varepsilon_{0}r)\) |
| 3R | \(Q / (4\pi\varepsilon_{0}r)\) |
</details>

图6-23

[注意] 应用式(6-21)时,应注意参考点的选取.只有当电荷分布在有限空间里时才能选取无限远处的电势为零($V_{\infty}=0$);还应注意,在积分路径上E的函数表达式必须是知道的.

[拓展] 若有半径分别为  $R_{A}$  和  $R_{B}(R_{A}<R_{B})$  的两个同心均匀带电球壳，所带电荷分别为  $Q_{A}$  和  $Q_{B}$ . 试求两球壳之间的电势差.

例 2

如图 6-24 所示, 正电荷 q 均匀地分布在半径为 R 的细圆环上. 计算在环的轴线上与环心 O 相距为 x 处点 P 的电势.

![](images/page_192_image_2.webp)

<details>
<summary>text_image</summary>

dl
R
O
r
P
x
</details>

(a)

![](images/page_192_chart_4.webp)

<details>
<summary>contour</summary>

| Variable | Formula |
| --- | --- |
| Function | \(q/(4\pi\epsilon_{0}R)\) |
| Derivative | \(1/(4\pi\epsilon_{0})/(x^{2}+R^{2})^{1}/^{2}\) |
</details>

(b)

图6-24

[分析] 由于电荷分布的对称性,可以方便地用点电荷电势的叠加原理求点 P 的电势.

[解答] 如图 6-24(a) 所示, 设圆环处于通过圆环中心 O 且与 Ox 轴相垂直的平面上. 在圆环上取一电荷元 dq, 其电荷线密度为  $\lambda$ , 故有  $dq = \lambda dl = \frac{q}{2\pi R} dl$ . 把它代入式 (6-26), 有

$$
V _ {p} = \frac {1}{4 \pi \varepsilon_ {0}} \int_ {l} \frac {q}{2 \pi R} \frac {1}{r} \mathrm{d} l = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{r} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{\sqrt {x ^ {2} + R ^ {2}}}
$$

图 6-24(b) 给出了 x 轴上的电势 V 随坐标 x 而变化的曲线.

[注意] 计算电势的方法有两种,上述结果也可以由式(6-21)积分求得.

[拓展] 用式(6-21)计算本题点 P 的电势.

## 五 等势面

前面,我们曾用电场线来形象地描绘电场中电场强度的分布.这里,我们将用等势面来形象地描绘电场中电势的分布,并指出两者的联系.

电场中电势相等的点所构成的面, 叫做等势面. 在电场中, 电荷 q 沿等势面运动时, 电场力对电荷不做功, 即  $qE \cdot dl = 0$ . 由于 q、E 和 dl 均不为零, 故上式成立的条件是: 电场强度 E 必须与 dl 垂直, 即某点的 E 与通过该点的等势面垂直.

前面曾用电场线的疏密程度来表示电场的强弱,这里我们也可以用等势面的疏密程度来表示电场的强弱.为此,对等势面的疏密作这样的规定:电场中任意两个相邻等势面之间的电势差都相等.根据这样的规定,图6-25示出了一些典型电场的等势面和电场线的图形.图中实线代表电场线,虚线代表等势面.从图可以看出,等势面愈密的地方,电场强度也愈大,这一点将在下面证明.

在实用中,由于电势差易于测量,所以常常是先测出电场中等电势的各点,并把这些点连起来,画出电场的等势面,再根据某点的电场强度与通过该点的等势面相垂直的特点而画出电场线,从而对电场有较全面的定性的直观了解.

![](images/page_192_image_18.webp)

![](images/page_192_image_19.webp)

视频:从等势面到电磁惯性

图 6-25 电场线与等势面虚线为等势面, 实线为电场线

![](images/page_193_image_3.webp)

<details>
<summary>text_image</summary>

V
V+ΔV
Δl
θ
A
B
E
I
II
</details>

图6-26 求 $E$ 和 $V$ 的关系

![](images/page_193_image_5.webp)

<details>
<summary>natural_image</summary>

Circular diagram with concentric dashed lines and arrows, no text or symbols present
</details>

(a) 正点电荷的电场

![](images/page_193_image_7.webp)

<details>
<summary>natural_image</summary>

Grid of parallel horizontal arrows with dashed vertical lines, no text or symbols present
</details>

(b) 匀强电场

![](images/page_193_image_9.webp)

<details>
<summary>text_image</summary>

Diagram illustrating magnetic field lines around a positive point charge, with Chinese watermark text at bottom left.
</details>

(c) 两等量异号点电荷的电场

## 六 电势梯度

如图 6-26 所示, 设想在静电场中有两个靠得很近的等势面 I 和 II, 它们的电势分别为 V 和  $V + \Delta V$ . 在两等势面上分别取点 A 和点 B, 这两点非常靠近, 间距为  $\Delta l$ , 因此, 它们之间的电场强度 E 可以认为是不变的. 设  $\Delta l$  与 E 之间的夹角为  $\theta$ , 则将单位正电荷由点 A 移到点 B, 由式 (6-22) 得电场力所做的功为

$$
- (V _ {B} - V _ {A}) = \boldsymbol {E} \cdot \Delta l = E \Delta l \cos \theta
$$

因为 $-\left(V_{B}-V_{A}\right)=-\Delta V$ ，电场强度E在 $\Delta l$ 上的分量为 $E\cos\theta=E_{l}$ ，所以有

$$
- \Delta V = E _ {l} \Delta l
$$

或

$$
E _ {l} = - \frac {\Delta V}{\Delta l} \tag {6-27}
$$

在式(6-27)中 $\frac{\Delta V}{\Delta l}$ 为电势沿 $\Delta l$ 方向上电势的变化率.式(6-27)中的负号表明, 当 $\frac{\Delta V}{\Delta l}<0$ 时, $E_{l}>0$ , 即沿着电场强度的方向, 电势由高到低; 逆着电场强度的方向, 电势由低到高. 还应指出, 根据式(6-27), 电场强度的单位也常用伏特每米 $(\mathrm{V}\cdot\mathrm{m}^{-1})$ 表示.

从式(6-27)可以看出,等势面密集处的电场强度大,等势面稀疏处的电场强度小.所以从等势面的分布可以定性地看出电场强度的强弱分布情况.

若把  $\Delta l$  取得极小, 式(6-27)为

$$
E _ {l} = - \lim _ {\Delta l \to 0} \frac {\Delta V}{\Delta l} = - \frac {\mathrm{d} V}{\mathrm{d} l} \tag {6-28}
$$

dV/dl 是沿 l 方向的电势变化率. 式(6-28)表明, 电场中某一点的电场强度沿任一方向的分量, 等于这一点的电势沿该方向电势变化率的负值. 这就是电场强度与电势的微分关系.

应当指出,电势 V 是标量,与矢量 E 相比,V 比较容易计算,所以,在实际计算时,常是先计算电势 V,然后再用式(6-28)来求出电场强度 E.

## 本节练习

1 在一个点电荷+Q 的电场中,一个试验电荷 q 从 A 点分别移动到 B、C、D 点,B、C、D 点在以+Q 为圆心的圆周上,如图所示,则电场力做的功为()

(A) 从 A 到 B 电场力做功最大
(B) 从 A 到 C 电场力做功最小
(C) 从 A 到 C 电场力做功最大
(D) 电场力做功一样大

2 下列说法正确的是()

(A) 带正电的物体电势一定是正的
(B) 电场强度为零的地方电势一定为零
(C) 等势面与电场线处处正交
(D) 等势面上的电场强度处处相等

3 如图所示, 在点电荷+q 的电场中, 若取图中 M 点为电势零点, 则 P 点的电势为( )

(A)  $q/4\pi\varepsilon_{0}a$

(B)  $q/8\pi\varepsilon_{0}a$

(C)  $-q/4\pi\varepsilon_{0}a$

(D) $-q / 8\pi \varepsilon_0a$

4 简述下列问题,能否单独用电场强度来描述电场的性质?为什么要引入电势?

![](images/page_194_image_27.webp)

<details>
<summary>text_image</summary>

+Q
q A
D C B
</details>

练习1图

![](images/page_194_image_29.webp)

练习3图

![](images/page_195_image_2.webp)

<details>
<summary>text_image</summary>

高斯面
</details>

图 6-27 带电导体的电荷分布在导体表面上

# 6-4 静电场中的导体

## 一 静电平衡条件

金属导体由大量带负电的自由电子和带正电的晶格格点上的原子实构成.当金属导体不带电或者不受外电场影响时,导体中的自由电子只作微观的无规热运动,而没有宏观的定向运动.若把金属导体放在外电场中,导体中的自由电子在作无规热运动的同时,还将在电场力作用下作宏观定向运动,从而使导体中的电荷重新分布.这个现象叫做静电感应现象.在电场中,导体电荷重新分布的过程一直延续到金属导体内部的电场强度等于零,即E=0时为止.这时,导体内没有电荷作定向运动,导体处于静电平衡状态.

在静电平衡时,不仅导体内部没有电荷作定向运动,导体表面也没有电荷作定向运动,这就要求导体表面电场强度的方向应与表面垂直,否则电场强度沿表面将有切向分量,自由电子受到与该切向分量相应的电场力的作用,将沿表面运动,这样就不是静电平衡状态了.所以,当导体处于静电平衡状态时,必须满足以下两个条件:

(1) 导体内部任何一点处的电场强度为零；
(2) 导体表面处电场强度的方向,都与导体表面垂直.

由于导体静电平衡时满足上述两个条件,而电场中任意两点A、B间的电势差为

$$
U = \int_ {A B} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l}
$$

因此，导体的静电平衡条件也可以用电势来表述为①:当导体处于静电平衡时，导体上的电势处处相等，导体为一等势体，导体表面是个等势面.

## 二 静电平衡时导体上电荷的分布

在静电平衡时,带电导体的电荷分布可运用高斯定理来进行讨论.如图6-27所示,有一带电导体处于平衡状态.由于在静电平衡时,导体内的E为零,所以通过导体内任意高斯面的电场强度

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 参阅马文蔚等编《物理学教程》(第三版)下册第10-1节,高等教育出版社,2016年.</span></small>

通量亦必为零，即

$$
\oint_ {S} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} = 0
$$

于是根据高斯定理,此高斯面内所包围的电荷的代数和必然为零.因为高斯面是任意作出的,所以可得到如下结论:在静电平衡时,导体所带的电荷只能分布在导体的表面上,导体内没有净电荷.

如果有一空腔的带电导体处于静电平衡状态,当腔内没有其他带电体时,则电荷只能全部分布在空腔导体的外表面上,空腔内表面不会出现任何形式的分布电荷,读者可试用高斯定理和静电平衡条件予以说明①.

当带电导体处于静电平衡时,带电导体表面的电荷面密度与其邻近处电场强度有如下的关系:

$$
E = \frac {\sigma}{\varepsilon_ {0}} \tag {6-29}
$$

上式表明,处于静电平衡态中的导体,其表面之外非常邻近表面处的电场强度E,数值与该处电荷面密度 $\sigma$ 成正比,方向与导体表面垂直.当 $\sigma>0$ 时,E垂直于表面向外;当 $\sigma<0$ 时,E垂直于表面指向导体.对于上述结果,读者同样可以试用高斯定理和静电平衡条件予以说明 $^{②}$ .

式(6-29)只给出导体表面的电荷面密度与表面附近的电场强度之间的关系.至于带电导体达到静电平衡后导体表面的电荷是如何分布的,则是一个复杂问题,定量研究是很困难的,因为导体表面的电荷分布不仅与导体本身的形状有关,而且还与导体周围的环境有关.即使对于孤立导体,其表面电荷面密度 $\sigma$ 与曲率半径 $\rho$ 之间也不存在单一的函数关系.实验表明,如把一定量的电荷放到如图6-28所示的带电非球形导体,当达到静电平衡时,导体虽为一等势体,导体表面为一等势面.但在点A附近,曲率半径较小,其电荷面密度和电场强度的值较大;而在点B附近,曲率半径较大,其电荷面密度和电场强度的值较小.图6-29给出带有等量异号电荷的一个非球形导体和一块平板导体的电场线图像.从图中可以看出,曲率半径较小的带电导体表面附近,电场线密集,电场较强,尖端附近的电场最强.

带电尖端附近的电场强度特别大,已可使尖端附近的空气发生电离而成为导体.在电场不过分强的情况下,带电尖端经由电离化的空气而放电的过程,是比较平稳地无声息地进行的;但在电场很强的情况下,放电就会以暴烈的火花放电的形式出现,并在短暂的时间内释放出大量的能量.这两种形式的放电现象就是所谓的尖端放电现象.例如,阴雨潮湿天气时常可在高压输电线表面附近看到淡蓝色辉光的电晕,就是一种平稳的尖端放电现象.

![](images/page_196_image_11.webp)

![](images/page_196_image_12.webp)

视频:点电荷与电中性的金属之间的静电力都是吸引力吗?

![](images/page_196_image_14.webp)

<details>
<summary>text_image</summary>

Diagram showing magnetic field lines around a curved surface with labeled points and arrows indicating direction
</details>

图 6-28 带电导体表面曲率半径较小处附近的电场要强些

![](images/page_196_image_16.webp)

<details>
<summary>natural_image</summary>

Abstract grayscale pattern with radial lines and a central dark shape (no text or symbols)
</details>

图 6-29 带电导体尖端附近的电场最强

![](images/page_196_image_18.webp)

![](images/page_196_image_19.webp)

视频:大气中的电现象

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">①② 参阅马文蔚等编《物理学教程》(第三版)下册第10-1节,高等教育出版社,2016年.</span></small>

![](images/page_197_image_2.webp)

<details>
<summary>natural_image</summary>

Diagram showing magnetic field lines around a toroidal conductor, with arrows indicating direction of flow (no text or symbols)
</details>

图 6-30 用空腔导体屏蔽外电场

![](images/page_197_image_4.webp)

动画:静电屏蔽

![](images/page_197_image_6.webp)

<details>
<summary>natural_image</summary>

Diagram of a circular conductor with magnetic field lines and a positive charge, connected to a ground symbol (no text or labels)
</details>

图 6-31 接地空腔导体屏蔽内电场

![](images/page_197_image_8.webp)

![](images/page_197_image_9.webp)

视频: 高压带电作业
(王玉凤老师提供)

尖端放电会使电能白白损耗,还会干扰精密测量和通信.因此在高压电器设备中,所有金属元件都应避免带有尖棱,最好做成球形,并尽量使导体表面光滑而平坦,这都是为了避免尖端放电的产生.然而尖端放电也有很广的用途,例如我们熟悉的避雷针,范德格拉夫(R.J.Vande Graaff,1901—1967)静电起电机 $^{①}$ 等.

## 三 静电屏蔽

在静电场中,因导体的存在使某些特定的区域不受电场影响的现象称为静电屏蔽.怎样才能实现静电屏蔽呢?在如图6-30所示的静电场中,放置一个空腔导体.由前面的讨论可知,在静电平衡时,由静电感应产生的感应电荷只分布在导体的外表面上,导体内和空腔中的电场强度处处为零.这就是说,空腔内的整个区域都将不受外电场的影响.这时导体和空腔内部的电势处处相等,构成为一个等势体.

此外,我们有时还需要屏蔽电荷激发的电场对外界的影响.这时可采用如图6-31所示的办法,在电荷+q外面放置一个外表面接地的空腔导体.这就使得导体外表面所产生的感应正电荷与从地上来的负电荷中和,使空腔导体外表面不带电,这样,接地的空腔导体内的电荷激发的电场对导体外就不会产生任何影响了.

综上所述,空腔导体(无论接地与否)将使腔内空间不受外电场的影响,而接地空腔导体将使外部空间不受空腔内的电场的影响.这就是空腔导体的静电屏蔽作用.

在实际工作中,常用编织得相当紧密的金属网来代替金属壳体.例如,高压设备周围的金属网,校测电子仪器的金属网屏蔽室都能起静电屏蔽作用.

利用静电平衡条件下空腔导体是等势体以及静电屏蔽的道理,人们可在高压输电线路上进行带电维修和检测等工作.当工作人员登上数十米高的铁塔,接近高压线(如500 kV)时,人体通过铁塔与大地相连接,人体与高压线间有非常大的电势差,因而它们之间存在很强的电场,能使人体周围的空气电离而放电,从而危及人体安全.利用空腔导体能屏蔽外电场的原理,用细铜丝(或导电纤维)和纤维编织制成导电性能良好的工作服(通常也叫屏蔽服、均压服)，并使同样材料做成的手套、帽子、衣裤和袜子连成一体，构成一导体网壳.工作人员工作时穿上它，就相当于把人体置于空腔导体内部，使电场不能深入人体，保证了工作人员的安全.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 参阅马文蔚等编《物理学教程》(第三版)下册第10-6节,高等教育出版社,2016年.</span></small>

## 本节练习

1 有一绝缘的金属筒,上面开有一小孔.通过小孔放进一用丝线悬挂的带正电荷 q 的小球,小球跟筒的内壁不接触,则()

(A) 金属筒内壁带-q 的电荷量, 外壁带电荷量为+q
(B) 金属筒内壁带电荷量为+q, 外壁带电荷量为-q
(C) 金属筒内壁带电荷量为 -q，外壁不带电
(D) 金属筒内壁不带电, 外壁带电荷量为 -q

2 若有一个带电荷量为 Q 的孤立导体球，则电荷 Q 在其表面上如何分布？导体内任一点的场强是多少？导体球外表面的场强沿什么方向？导体球表面是否等电势？

3 有一点电荷 q，附近有一不带电的导体 A，如图所示。当 A 处于静电平衡态时，导体内部 P 点的电场强度为（）

(A) 不为零
(B) 等于零
(C) 与 q 相对 A 的位置有关
(D) 无法确定

4 高压设备周围的金属网如果不接地,能否起到静电屏蔽作用?简述上述问题并说明为什么.

## 6-5 电容 电场的能量 电介质的相对电容率

## 一 电容器及其电容

如图 6-32 所示, 两个能够带有等值异号电荷的导体以及它们之间的电介质所组成的系统, 叫做电容器. 导体称为极板或电极. 当两极板 A、B 之间的电势差为 U 时, 两极板所带的电荷分别为 +Q 和 -Q. 电容器极板上电荷 Q 与两极板间的电势差 U 的比值, 定义为电容器的电容 C, 即

$$
C = \frac {Q}{U} \tag {6-30}
$$

![](images/page_198_image_22.webp)

![](images/page_198_image_23.webp)

文档: 电器接地与危险区域

![](images/page_198_image_25.webp)

<details>
<summary>text_image</summary>

P
A
</details>

练习3图

![](images/page_198_image_27.webp)

<details>
<summary>flowchart</summary>

```mermaid
graph LR
  A["A"] -->|"+Q"| B["B"]
  B -->|"-Q"| A
  A -->|"+Q"| B
  B -->|"-Q"| A
```
</details>

图6-32 电容器

在国际单位制中,电容的单位是法拉(法拉第),符号为 F. 在实际应用中,常用微法( $\mu F$ )、皮法(pF)等作为电容的单位, $1\ F=10^{6}\ \mu F=10^{12}\ pF$ .

电容器可以储存电荷和能量,是现代电工技术和电子技术中的重要元件,其大小、形状不一,种类繁多,有大到比人还高的巨型电容器,也有小到肉眼无法看见的微型电容器.在超大规模集成电路中, $1\ cm^{2}$ 的面积中可以容纳数以万计的电容器,而随着纳米材料的发展,更微小的电容器将会出现,电子技术正日益向微型化发展.同时,电容器的大型化也日趋成熟,利用高功率电容器可以获得高强度的激光束,为实现人工控制热核聚变的良好前景提供了条件.

根据不同需要,电容器有不同的形状,其两极板之间填充有绝缘介质,也可以填充空气或者为真空.

如果设电容器的两个极板分别带上等量异号电荷,通过计算两极板之间的电场强度与电势差,根据式(6-30)可以方便地计算几种电容器的电容表达式.例如对于极板面积为S.两极板距离为d,极板之间为真空且d比极板线度小得多的平行板电容器,可以算出 $C=\varepsilon_{0}S/d^{①}$ ,可见平板电容器的电容与极板面积成正比,与极板距离成反比.显然通过增加极板面积来加大电容是有限制的,通常的做法是改变电容器的形状(如圆柱形电容器)和结构,或者把电容器组合起来等.

例 1

圆柱形电容器.如图6-33所示,圆柱形电容器是由半径分别为 $R_{A}$ 和 $R_{B}$ 的两同轴圆柱导体面A和B所构成,且圆柱体的长度l比半径 $R_{B}$ 大得多.两圆柱面之间为真空,求此圆柱形电容器的电容.

![](images/page_199_image_8.webp)

<details>
<summary>text_image</summary>

R_B
A
R_A
l
B
</details>

![](images/page_199_image_9.webp)

<details>
<summary>text_image</summary>

R_A
R_B
O
r
</details>

图6-33 圆柱形电容器

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 参阅马文蔚等编《物理学教程》(第三版)下册第10-4节,高等教育出版社,2016年.</span></small>

[分析] 因为  $l \gg R_{B}$ ，所以可把 A、B 两圆柱面间的电场看成是无限长圆柱面的电场。由于电荷分布是均匀对称的，所以电场强度的方向垂直于圆柱轴线。根据上述对称性分析，可以作一半径为  $r(R_{A} < r < R_{B})$ 、长为 l、与圆柱面同轴的柱形高斯面求电场强度。

[解答] 设内、外圆柱面各带有电荷+Q和-Q，则电荷线密度  $\lambda=\frac{Q}{l}$ . 由于电场强度与柱形高斯面两底面的法线垂直，所以通过两底面的电场强度通量为零，由高斯定理

$$
\oint_ {S} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} = \frac {\lambda l}{\varepsilon_ {0}}
$$

得两圆柱面之间距圆柱的轴线为 r 的点 P 处的电场强度 E 的大小为

$$
E = \frac {\lambda}{2 \pi \varepsilon_ {0} r} = \frac {Q}{2 \pi \varepsilon_ {0} l} \frac {1}{r}
$$

电场强度 E 的方向垂直于圆柱轴线.于是,两圆柱面间的电势差为

$$
U = \int_ {l} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {r} = \int_ {R _ {\mathrm{A}}} ^ {R _ {\mathrm{B}}} \frac {Q}{2 \pi \varepsilon_ {0} l} \frac {\mathrm{d} r}{r} = \frac {Q}{2 \pi \varepsilon_ {0} l} \ln \frac {R _ {\mathrm{B}}}{R _ {\mathrm{A}}}
$$

根据式(6-30)，则得圆柱形电容器的电容为

$$
C = \frac {Q}{U} = \frac {2 \pi \varepsilon_ {0} l}{\ln \frac {R _ {\mathrm{B}}}{R _ {\mathrm{A}}}} \tag {1}
$$

可见,圆柱越长,电容 C 越大;两圆柱面间的间隙  $d=R_{B}-R_{A}$  越小,电容 C 也越大.

[注意] 当  $d \ll R_{A}$ ，即在两圆柱面之间的间隙远小于圆柱半径的条件下，圆柱形电容器可当作平板电容器.

[拓展] 在  $d \ll R_{A}$  的条件下, 试由式(1)导出平板电容器电容  $C \approx \varepsilon_{0} S / d$ .

## 二 电容器的并联和串联

在实际的电路设计和使用中,常需要把一些电容器组合起来才便于使用.电容器最基本的组合方式是并联和串联.下面讨论电容器并联或串联的等效电容.

## 1 电容器的并联

如图 6-34 所示, 将两个电容器  $C_{1}$ 、 $C_{2}$  的极板一一对应地连接起来, 这种连接叫做并联. 将它们接在电压为 U 的电路上, 则  $C_{1}$ 、 $C_{2}$  上的电荷分别为  $Q_{1}$ 、 $Q_{2}$ . 根据式 (6-30) 有

$$
Q _ {1} = C _ {1} U, \quad Q _ {2} = C _ {2} U
$$

两电容器上总电荷 Q 为

$$
Q = Q _ {1} + Q _ {2} = (C _ {1} + C _ {2}) U
$$

若用一个电容器来等效地代替这两个电容器,使它在电压为 U 时,所带电荷也为 Q,那么这个等效电容器的电容 C 为

$$
C = \frac {Q}{U}
$$

把它与前式相比较可得

$$
C = C _ {1} + C _ {2} \tag {6-31}
$$

![](images/page_200_image_25.webp)

图 6-34  $C_{1}$  和  $C_{2}$  两个电容器并联, C 为它们的等效电容

![](images/page_201_image_2.webp)

<details>
<summary>text_image</summary>

C₁
C₂
+Q -Q +Q -Q -
U₁ U₂
U
→
+Q -Q
C
U
</details>

图 6-35  $C_{1}$  和  $C_{2}$  两个电容器串联, C 为它们的等效电容

这说明,当几个电容器并联时,其等效电容等于这几个电容器电容之和.

可见,并联电容器组的等效电容比电容器组中任何一个电容器的电容都要大,但各电容器上的电压却是相等的.

## 2 电容器的串联

如图 6-35 所示, 将两个电容器的极板首尾相连接, 这种连接叫做串联. 设加在串联电容器组上的电压为 U, 则两端的极板分别带有 +Q 和 -Q 的电荷. 由于静电感应使虚线框内的两块极板所带的电荷分别为 -Q 和 +Q. 这就是说, 串联电容器组中每个电容器极板上所带的电荷是相等的. 根据式 (6-30) 可得每个电容器的电压为

$$
U _ {1} = \frac {Q}{C _ {1}}, \quad U _ {2} = \frac {Q}{C _ {2}}
$$

而总电压 U 则为各电容器上的电压  $U_{1}$ 、 $U_{2}$  之和，即

$$
U = U _ {1} + U _ {2} = \left(\frac {1}{C _ {1}} + \frac {1}{C _ {2}}\right) Q
$$

如果用一个电容为 C 的电容器来等效地代替串联电容器组,使它两端的电压为 U 时,它所带的电荷也为 Q,则有

$$
U = \frac {Q}{C}
$$

把它与前式相比较,可得

$$
\frac {1}{C} = \frac {1}{C _ {1}} + \frac {1}{C _ {2}} \tag {6-32}
$$

这说明,串联电容器组等效电容的倒数等于电容器组中各电容倒数之和.

如果把式(6-32)改写为

$$
C = \frac {C _ {1} C _ {2}}{C _ {1} + C _ {2}}
$$

容易看出,串联电容器组的等效电容比电容器组中任何一个电容器的电容都小,但每一电容器上的电压却小于总电压.

## 三 静电场的能量 能量密度

下面我们将以平行平板电容器的带电过程为例,讨论通过外力做功把其他形式的能量转化为电能的机理.

## 1 电容器的电能

如图 6-36 所示, 有一电容为 C 的平行平板电容器正处于充电过程中,在带电过程中,平板电容器内建立起电场,设在某时刻两极板之间的电势差为 u,此时若继续把+dq 电荷从带负电的极板移到带正电的极板时,外力因克服静电力而需做的功为

$$
\mathrm{d} W = u \mathrm{d} q = \frac {1}{C} q \mathrm{d} q
$$

当电容器两极板的电势差为 U，并分别带有  $\pm Q$  的电荷时，则外力做的总功为

$$
W = \frac {1}{C} \int_ {0} ^ {Q} q \mathrm{d} q = \frac {Q ^ {2}}{2 C} = \frac {1}{2} Q U = \frac {1}{2} C U ^ {2} \tag {6-33a}
$$

我们知道,功是能量变化的量度,这功将使电容器的能量增加,也就是电容器贮存了电能 $W_{e}^{①}$ .于是有

$$
W _ {\mathrm{e}} = \frac {1}{2} \frac {Q ^ {2}}{C} = \frac {1}{2} C U ^ {2} = \frac {1}{2} Q \hat {U} \tag {6-33b}
$$

从上述讨论可见,在电容器的带电过程中,外力通过克服静电场力做功,把非静电能转化为电容器的电能了.

## 2 静电场的能量 能量密度

电容器的能量贮存在哪里呢？我们仍以两极板之间为真空的平行平板电容器为例进行讨论.

对于极板面积为 S，间距为 d 的平板电容器，若不计边缘效应，则电场所占有的空间体积为 Sd，于是此电容器贮存的能量也可以写成

$$
W _ {e} = \frac {1}{2} C U ^ {2} = \frac {1}{2} \frac {\varepsilon_ {0} S}{d} (E d) ^ {2} = \frac {1}{2} \varepsilon_ {0} E ^ {2} S d \tag {6-34}
$$

两相比较,式(6-33)和式(6-34)的物理意义是不同的.式(6-33)表明,电容器之所以贮存有能量,是因为在外力作用下将电荷Q从一个极板移至另一极板,因此电容器能量的携带者是电荷.而式(6-34)却表明,在外力做功的情况下,使原来没有电场的电容器的两极板间建立了有确定电场强度的静电场,因此电容器能量的携带者应当是电场.我们知道,静电场总是伴随着静止电荷而产生,所以在静电学范围内,上述两种观点是等效的,没有区别.但对于变化的电磁场来说,情况就不如此了.我们知道电磁波是变化的电场和磁场在空间的传播.电磁波不仅含有电场能量 $W_{e}$ 而且含有磁场能量 $W_{m}$ .理论和实验都已确认,在电磁波的传播过程中,并没有电荷伴随着传播,所以不能说电磁波能量的携带者是电荷,而只能说电磁波能量的携带者是电场和磁场.因此如果某一空间具有电场,那么该空间就具有电场能量.电场强度是描述电场性质的物理量,电场的能量应以电场强度来表述.基于上述理由,我们说式(6-34)比式(6-33)更具有普遍的意义.

![](images/page_202_image_14.webp)

<details>
<summary>text_image</summary>

+dq
E
+
-
+
-
+
-
+
-
u
</details>

图 6-36 把+dq 电荷从带负电极板移到带正电极板, 外力做的功为  $dW = u \, dq$

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 前面能量的符号为 E. 在电磁学中, 由于电场强度的符号取为 E, 所以为区分起见, 电场能量的符号取  $W_{e}$ , 后面内容中磁场能量的符号取  $W_{m}$ .</span></small>

单位体积电场内所具有的电场能量

$$
w _ {\mathrm{e}} = \frac {1}{2} \varepsilon_ {0} E ^ {2} \tag {6-35}
$$

叫做电场的能量密度.式(6-35)表明,电场的能量密度与电场强度的二次方成正比.电场强度越大的区域,电场的能量密度也越大.式(6-35)虽然是从平板电容器这个特例中求得的,但可以证明,对任意电场,这个结论也是正确的.

我们知道,物质与运动是不可分的,凡是物质都在运动,都具有能量.电场具有能量,表明电场确是一种物质.

例 2

求本节例 1 中的圆柱形电容器贮存的电场能量.

[分析] 对于均匀电场,由式(6-34)可直接求电场能量.对于非均匀电场则要由式(6-35)积分求电场能量.本节例1中的电场强度大小为

$$
E = \frac {Q}{2 \pi \varepsilon_ {0} l} \frac {1}{r}
$$

场强与 r 有关且分布具有对称性. 所以可取如图 6-37 所示的半径为 r. 厚度为 dr、变为 l 的圆柱薄层为体积元 dV, dV = 2πrldr, 然后积分求电场能量

![](images/page_203_image_12.webp)

<details>
<summary>text_image</summary>

dr
r
l
</details>

图 6-37 圆柱薄层体积元

[解答] 电场的能量密度为

$$
w _ {e} = \frac {1}{2} \varepsilon_ {0} E ^ {2} = \frac {Q ^ {2}}{8 \pi^ {2} \varepsilon_ {0} l ^ {2}} \frac {1}{r ^ {2}}
$$

体积元 dV 中的电场能量为

$$
\mathrm{d} W _ {\mathrm{e}} = w _ {\mathrm{e}} \mathrm{d} V = \frac {Q ^ {2}}{4 \pi \varepsilon_ {0} l} \frac {\mathrm{d} r}{r}
$$

电容器两极板之间总的电场能量为

$$
W _ {\mathrm{e}} = \int \mathrm{d} W _ {\mathrm{e}} = \int_ {R _ {\mathrm{A}}} ^ {R _ {\mathrm{B}}} \frac {Q ^ {2}}{4 \pi \varepsilon_ {0} l} \frac {\mathrm{d} r}{r} = \frac {Q ^ {2}}{4 \pi \varepsilon_ {0} l} \ln \frac {R _ {\mathrm{B}}}{R _ {\mathrm{A}}}
$$

由电容器的贮能公式(6-33b)

$$
W _ {e} = \frac {1}{2} \frac {Q ^ {2}}{C}
$$

得

$$
C = \frac {2 \pi \varepsilon_ {0} l}{\ln \frac {R _ {\mathrm{B}}}{R _ {\mathrm{A}}}}
$$

上式与本节例1的答案相同.从上述讨论中可以明确,电容器的能量是贮存于电容器内的电场之中的.

[注意] 这里给出了求电容器电容的另一种方法，即求出电容器贮存的电场能量，再由电容器的贮能公式(6-33b)求出电容.

[拓展] 试计算半径为 R、所带电荷为 Q 的孤立导体球激发的电场所贮存的能量.

## 四 电介质

电介质就是绝缘体, 常见的电介质有空气、水、油、玻璃、云母等. 放入电场中的电介质在电场的作用下会发生极化, 从而改变其自身的电荷分布并对电场产生影响, 电介质的极化机制和对电场的影响我们不进行详细的讨论 $^{①}$ , 而仅以平行板电容器为例说明电介质的影响.

对本节例 1 给出的平行板电容器, 已求得其极板之间为真空时的电容为

$$
C _ {0} = \frac {\varepsilon_ {0} S}{d}
$$

若在两极板之间充满均匀电介质,则由实验测得其电容为

$$
C = \varepsilon_ {\mathrm{r}} C _ {0} = \frac {\varepsilon_ {\mathrm{r}} \varepsilon_ {0} S}{d} = \frac {\varepsilon S}{d} \tag {6-36}
$$

式中，$\varepsilon_{\mathrm{r}}$ 叫做电介质的相对电容率；相对电容率 $\varepsilon_{\mathrm{r}}$ 与真空电容率 $\varepsilon_0$ 的乘积叫做电容率 $\varepsilon^{②}$，即 $\varepsilon = \varepsilon_{\mathrm{r}}\varepsilon_{0}$。表6-1给出了一些常见电介质的相对电容率。当电容器两极板之间填充电介质以后，可以提高电容器的容电能力和耐压能力③。

由式(6-36)，仍然以充满电介质的平行平板电容器为例，可以导出电介质中的电场能量密度，即式(6-35)可改写成

$$
w _ {\mathrm{e}} = \frac {1}{2} \varepsilon E ^ {2} \tag {6-37}
$$

表 6-1 几种常见电介质的相对电容率

| 电介质 | 相对电容率$\varepsilon_r$ | 电介质 | 相对电容率$\varepsilon_r$ |
| --- | --- | --- | --- |
| 真空 | 1 | 氯丁橡胶 | 6.60 |
| 空气(0°C) | 1.000 59 | 硼硅酸玻璃 | 5~10 |
| 水(20°C) | 80.2 | 云母 | 5.4 |
| 变压器油 | 2.2~2.5 | 陶瓷 | 6 |
| 纸 | 2.5 | 二氧化钛 | 173 |
| 聚四氟乙烯 | 2.1 | 钛酸锶 | 约250 |
| 聚乙烯 | 2.26 | 钛酸钡锶 | 约$10^4$ |

① 电介质的极化机制和对电场的影响的讨论，参阅马文蔚等编《物理学教程》（第三版）下册第10-2节，高等教育出版社，2016年.
② 按1996年全国自然科学名词审定委员会公布的《物理学名词》，$\varepsilon$、$\varepsilon_0$ 和 $\varepsilon_r$ 分别又称为介电常量、真空介电常量和相对介电常量，这些名词均为不推荐用名.
③ 参阅马文蔚等编《物理学教程》(第三版)下册第10-4节,高等教育出版社,2016年.

![](images/page_205_image_2.webp)

<details>
<summary>text_image</summary>

C₁
C₂
</details>

练习1图

![](images/page_205_image_4.webp)

<details>
<summary>chemical</summary>

Simple RC circuit diagram with two capacitors C1 and C2 in parallel and a single battery
</details>

练习2图

## 本节练习

1 如图所示,两个电容器  $C_{1}$  和  $C_{2}$ ,串联后与电源连接,则()

(A) $C_1$ 上的电荷量大于 $C_2$ 上的电荷量
(B) $C_1$ 上的电荷量小于 $C_2$ 上的电荷量
(C) $C_1$ 上的电荷量与 $C_2$ 上的电荷量相等
(D) 电容器组的电容大于  $C_{1}$  或  $C_{2}$

2 如图所示,两个电容器  $C_{1}$  和  $C_{2}$  并联在一起,则()

(A) $C_1$ 与 $C_2$ 上的电荷量相等
(B) $C_1$ 和 $C_2$ 两端的电压不相等
(C) 电容器组的电容大于  $C_{1}$  或  $C_{2}$
(D) 电容器组的电容小于  $C_{1}$  或  $C_{2}$

3 一空气平板电容器, 其电容 C=1.0 pF, 充电到电荷为  $Q=1.0 \times 10^{-6}$  C 后将电源切断, 则极板之间的电势差为 \_\_\_\_, 电场能量为 \_\_\_\_.
4 保持平板电容器极板上的电荷量不变(充电后切断电源),若使两极板间的距离增大,电容是增大还是减小?两极板之间的电势差有何变化?两极板之间的场强有何变化?为什么?

## 章首问题答案

由导体静电平衡时的性质,可以得到如下结论:

（1）在第一种情况下，带电小球将在金属壳内表面感应出等量的负电荷；根据电荷守恒定律，金属壳外表面将感应出与内表面等量的正电荷，如图(a)所示.
（2）在第二种情况下，金属壳内表面与带电小球上均无电荷分布，带电小球上的电荷量将全部分布在金属壳的外表面上，如图(b)所示.
(3) 第三种情况与第二种情况的电荷分布相同, 如图(c) 所示.
（4）由于金属壳接地，所以在第四种情况下，金属壳内外表面上均无电荷分布，如图(d)所示.

![](images/page_205_image_29.webp)

<details>
<summary>natural_image</summary>

Simple electrical circuit diagram with a positive terminal and negative terminals, no text or symbols present.
</details>

(a)

![](images/page_205_image_31.webp)

<details>
<summary>natural_image</summary>

Simple electrical circuit diagram with a vertical line and two terminals (+/-), no text or symbols present.
</details>

(b)

![](images/page_205_image_33.webp)

<details>
<summary>natural_image</summary>

Pure electrical circuit lines without any symbols
</details>

(c)

![](images/page_205_image_35.webp)

<details>
<summary>natural_image</summary>

Simple line drawing of a rectangular container with a small protrusion and a separate base (no text or symbols)
</details>

(d)

[拓展] 关于点电荷相互作用和距离的平方成反比的一点历史资料.

我们知道电学中第一个定量的基本定律是点电荷间相互作用的库仑定律,它是库仑在1785年利用扭秤从实验中发现电荷间的作用力与它们间距离的平方成反比而得到的.其实早在库仑之前已有一些人从事这方面的研究,其有一位名叫富兰克林(Benjamin Franklin,1706—1790)的美国人,他从实验中观察到:把用丝线悬挂的带电灯草球放在带电空腔表面附近时,小球会受到电力作用;而把灯草球放在带电空腔内则不受电力作用.富兰克林百思不得其解,为何同为带电的灯草球在空腔内外有如此显著的差别呢?于是富兰克林把这一现象函告远在大洋彼岸的好友英国人普利斯特利(Joseph Priestley,1733—1804),普利斯特利在1766年12月21日重复了富兰克林的实验,所得结果相同.虽然普利斯特利是一位化学家,但他博学多才,对物理学亦有很深造诣.经过认真思考,他想到从牛顿的万有引力定律可以算得,质点放在球壳外面,质点与球壳间有引力作用;而若把质点放在球壳内任意位置,质点不受引力作用.之所以得出上述结果是因为质点间引力与它们间的距离平方成反比.于是普利斯特利猜想电荷之间的作用力是否也是与距离成反比呢?这是人类首次提出电荷间相互作用的电力与距离成反比的猜想.这个猜想虽然是合乎逻辑的,但要有实验证明才行.直到1785年才由库仑直接利用实验对电力与距离成反比予以了证明.这时富兰克林的疑问得以解决,普利斯特利的猜想变为现实.值得指出的是库仑测微小力所用扭秤的精度竟达 $9\times10^{-9}$ N.

当然，由库仑定律和电场强度叠加原理得出的高斯定理可以说明带电导体在静电平衡时的电荷分布，使问题(2)和(3)的结论成立，并具有特别重要的意义.

## 总结

## 一 静电场

![](images/page_207_image_4.webp)

<details>
<summary>flowchart</summary>

```mermaid
graph TD
  A["静止电荷激发静电场"] --> B["场的描述"]
  B --> C["库仑定律\nF = (1/4πε₀ q₁q₂/r²)eᵣ"]
  C --> D["电场强度定义\nE = F/q₀"]
  D --> E["点电荷\nE = (1/4πε₀ Q/r²eᵣ)"]
  D --> F["点电荷系\nE = (1/4πε₀ ∑i=1ⁿ Qᵢrᵢeᵣᵢ)"]
  D --> G["连续分布带电体\nE = ∫(1/4πε₀ eᵣ/r²dq)"]
  G --> H["电荷线分布 dq = λdl"]
  G --> I["电荷面分布 dq = σdS"]
  G --> J["电荷体分布 dq = ρdV"]
  
  subgraph sg["\"场的性质场的图示\""]
  K["高斯定理∫sE·dS = 1/ε₀ ∑i=1ⁿ qᵢⁱⁿ"] --> L["有源有势场"]
  M["环路定理∫lE·dI = 0"] --> N["用E线描述，E线是起始于正电荷、终止于负电荷而不闭合的曲线"]
  end
  
  K --> K
  M --> M
  
  subgraph sg_2["\"场的计算\""]
  O["已知电荷分布，由点电荷系的场强求矢量和或对连续分布带电体的场强求积分"] --> P["场强的计算"]
  P --> O
  O --> Q["对于电荷高度对称分布的问题由高斯定理求场强"]
  Q --> R["先求出带电体系的电势，再由场强与电势的关系（电势梯度）求场强"]
  R --> S["已知场强E，由 V_A = ∫_A^∞ E·dI 积分计算电势"]
  S --> T["已知电荷分布，由 V = (1/4πε₀ ∫dq/r)，即电势叠加原理计算电势"]
  T --> U["先求出带电体系的场强，再由场强与电势的关系求电势"]
  U --> V["先求出带电体系的场强，再由场强与电势的关系求电势"]
  end
```
</details>

## 二 静电场中的导体

![](images/page_208_image_3.webp)

<details>
<summary>flowchart</summary>

```mermaid
graph LR
  A["静电感应现象"] --> B["静电平衡:导体内没有电荷作定向运动时,导体处于静电平衡态"]
  A --> C["静电平衡时导体上的电荷分布"]
  A --> D["静电平衡时导体表面附近的电场分布"]
  A --> E["静电屏蔽"]
  
  B --> F["推论一:导体内部任何一点处的电场强度为零"]
  B --> G["推论二:导体表面处电场强度的方向均与导体表面垂直"]
  
  C --> H["电荷只分布在导体表面上,导体内没有净电荷"]
  C --> I["如果导体内部有空腔且空腔内部没有其他带电体,则空腔内表面上没有电荷分布"]
  D --> J["导体表面附近的场强大小为σ/ε₀,导体曲率半径较小的表面附近场强较大,尖端附近的场强最强"]
  D --> K["导体表面附近的电场强度垂直于表面"]
  E --> L["空腔导体将使腔内空间不受外电场的影响"]
  E --> M["接地空腔导体使空腔外部不受腔内电场的影响"]
  
  J --> N["尖端放电及应用"]
  L --> O["静电屏蔽的应用"]
  M --> O
```
</details>

## 三 电容器和电容

![](images/page_208_image_5.webp)

<details>
<summary>flowchart</summary>

```mermaid
graph LR
  A["电容器"] --> B["容电能力的描述"]
  B --> C["定义电容 C = Q/U"]
  C --> D["平行板电容器 C = ε₀S/d"]
  C --> E["圆柱形电容器 C = 2πε₀l / ln(R_B/R_A)"]
  F["电容器的串并联"] --> G["串联\nQ₁ = Q₂ = Q\nU = U₁ + U₂\n1/C = 1/C₁ + 1/C₂"]
  F --> H["并联\nU₁ = U₂ = U\nQ = Q₁ + Q₂\nC = C₁ + C₂"]
```
</details>

## 四 电场能量

能量密度  $w_{e}=\frac{1}{2}\varepsilon E^{2}$ ，电容器贮存的能量  $W_{e}=\frac{1}{2}\frac{Q^{2}}{C}=\frac{1}{2}CU^{2}=\frac{1}{2}QU$

## 问题

6-1 设电荷均匀分布在一空心均匀带电的球面上, 若把另一点电荷放在球心上, 这个电荷能处于平衡状态吗? 如果把它放在偏离球心的位置上, 又将如何呢?
6-2 我们分别介绍了静电场的库仑力的叠加原理和电场强度的叠加原理. 这两个叠加原理是彼此独立没有联系的吗?
6-3 有两个相距为 $r$ 的同号点电荷 $q$ 和 $2q$. 在它们激发的电场中, 电场强度 $E = 0$ 的场点在何处? 如上述两点电荷为异号电荷 $+q$ 和 $-2q, E = 0$ 的点又在何处?
6-4 如果穿过曲面的电场强度通量  $\Phi_{e}=0$ ，那么，能否说此曲面上每一点的电场强度 E 也必为零呢？
6-5 若穿过一闭合曲面的电场强度通量不为零, 是否在此闭合曲面上每一点的电场强度一定都不为零?
6-6 一点电荷放在球形高斯面的球心处.试讨论下列情形下电场强度通量的变化情况:(1)若此球形高斯面被一与它相切的正方体表面所代替;(2)点电荷离开球心,但仍在球内;(3)有另一个电荷放在球面外;(4)有另一个电荷放在球面内.
6-7 在高斯定理  $\oint_{S} E \cdot dS = \sum q / \varepsilon_{0}$  中， $\sum q$  是（1）高斯面内的电荷；（2）高斯面外的电荷；（3）高斯面内外的所有电荷.
6-8 已知无限长带电直线的电场强度为  $E(r)=\frac{1}{2\pi\varepsilon_{0}}\frac{\lambda}{r}$ . 我们能否利用

$$
V _ {A} = \int_ {A =} E \cdot \mathrm{d} l + V _ {\infty}
$$

并使无限远处的电势为零 $(V_{\infty}=0)$ ，来计算“无限长”带电直线附近点A的电势？

6-9 在电场中,电场强度为零的点,电势是否一定为零?电势为零的点,电场强度是否一定为零?试举例说明.
6-10 电场中,有两点的电势差为零,如在两点间选一路径,在这路径上,电场强度也处处为零吗?试说明.
6-11 有人说:“某一高压输电线的电压有 500 kV, 因此你不可与之接触”.这句话是对还是不对? 维修工人在高压输电线路上是如何工作的呢?
6-12 有人说:“由电容的定义式 $C = Q / U$ ，可知电容器的电容与极板上的电荷成正比”.对这个说法，你有何评论.
6-13 在下列情况下,平行平板电容器的电势差、电荷、电场强度和所贮的能量将如何变化.(1)断开电源,并使极板间距加倍,此时极板间为真空;(2)保持电源与电容器两极相连,使极板间距加倍,此时极板间为真空.
6-14 一平行平板电容器被一电源充电后,将电源断开,然后将一厚度为两极板间距一半的金属板放在两极板之间.试问下述各量如何变化?(1)电容;(2)极板上面电荷;(3)极板间的电势差;(4)极板间的电场强度;(5)电场的能量.

## 习题

6-1 电荷面密度均为 $+\sigma$ 的两块“无限大”均匀带电的平行平板如图(a)所示放置, 其周围空间各点电场强度 $E$ (设电场强度方向向右为正、向左为负)随位置坐标 $x$ 变化的关系曲线为( )

![](images/page_209_image_23.webp)

<details>
<summary>text_image</summary>

+σ
y
+σ
-a O a x
</details>

(a)

![](images/page_210_image_2.webp)

<details>
<summary>text_image</summary>

E
σ/ε₀
σ/2ε₀
-a O +a x
</details>

(A)

![](images/page_210_image_4.webp)

<details>
<summary>text_image</summary>

E
-σ/ε₀
O
+σ/ε₀
x
</details>

(B)

![](images/page_210_image_6.webp)

<details>
<summary>text_image</summary>

E
σ/ε₀
-a O +a x
</details>

(C)

![](images/page_210_image_8.webp)

<details>
<summary>text_image</summary>

E
σ/ε₀
-a O +a x
</details>

(D)

(b)

习题6-1图

6-2 下列说法正确的是()

（A）闭合曲面上各点电场强度都为零时，曲面内一定没有电荷；
（B）闭合曲面上各点电场强度都为零时，曲面内电荷的代数和必定为零；
（C）闭合曲面的电场强度通量为零时，曲面上各点的电场强度必定为零；
（D）闭合曲面的电场强度通量不为零时，曲面上任意一点的电场强度都不可能为零.

6-3 下列说法正确的是()

(A) 电场场强为零的点, 电势也一定为零;
(B) 电场强度不为零的点, 电势也一定不为零;
(C) 电势为零的点, 电场强度也一定为零;
（D）电势在某一区域内为常量，则电场强度在该区域内必定为零.

6-4 点电荷如图所示分布,试求 P 点的电场强度.

![](images/page_210_image_25.webp)

<details>
<summary>text_image</summary>

+q
a
P
+2.0q
a
+q
</details>

习题6-4图

6-5 一半径为 R 的半球壳, 均匀地带有电荷, 电荷面密度为  $\sigma$ . 求球心处电场强度的大小.

6-6 地球周围的大气犹如一部大电机,由于雷雨云和大气气流的作用.在晴天区域大气电离层总是带有大量的正电荷,地球表面必然带有负电荷.晴天大气电场平均电场强度约为  $120 \, V \cdot m^{-1}$ ,方向指向地面.试求地球表面单位面积所带的电荷(以每平方厘米的电子数表示).

6-7 两个带有等量异号电荷的无限长同轴圆柱面，半径分别为 $R_{1}$ 和 $R_{2}(R_{1} < R_{2})$ ，电荷线密度为 $\lambda$ .求离轴线为$r$ 处的电场强度:(1） $r <   R_{1};$ (2） $R_{1} <   r <   R_{2};$ (3） $r > R_{2}$

6-8 两个同心球面的半径分别为 $R_{1}$ 和 $R_{2}$, 各自带有电荷 $Q_{1}$ 和 $Q_{2}$. 求: (1) 各区域电势的分布, 并画出分布曲线; (2) 两球面上的电势差为多少?

6-9 一圆盘半径 $R = 3.00 \times 10^{-2} \mathrm{~m}$, 圆盘均匀带电, 电荷面密度 $\sigma = 2.00 \times 10^{-5} \mathrm{C} \cdot \mathrm{m}^{-2}$. (1) 求轴线上的电势分布; (2) 根据电场强度和电势梯度的关系求电场分布; (3) 计算离盘心 $30.0 \mathrm{~cm}$ 处的电势和电场强度.

6-10 在一次典型的闪电中,如图所示,两个放电点间的电势差约为 $10^{9}$ V,被迁移的电荷约为30 C.(1)如果释放出来的能量都用来使0℃的冰熔化成0℃的水,则可熔化多少冰?(冰的熔化热 $L=3.34\times10^{5}\ J\cdot kg^{-1}$).(2)假设每一个家庭1年消耗的能量为3000 kW·h,则可为多少个家庭提供1年的能量消耗?

![](images/page_210_image_33.webp)

<details>
<summary>natural_image</summary>

Nighttime photo of a person emitting a lightning bolt over a building, with no visible text or symbols.
</details>

习题6-10图

6-11 一真空二极管, 其主要构件是一个半径 $R_{1} = 5.0 \times 10^{-4} \mathrm{~m}$ 的圆柱形阴极和一个套在阴极外、半径为 $R_{2} = 4.5 \times 10^{-3} \mathrm{~m}$ 的同轴圆筒形阳极. 阳极电势比阴极电势高 $300 \mathrm{~V}$, 阴极与阳极的长均为 $L = 2.5 \times 10^{-2} \mathrm{~m}$. 假设电子从阴极射出时的初速度为零, 求: (1) 该电子到达阳极时所具有的动能和速率; (2) 电子刚从阴极射出时所受的力.

6-12 一导体球半径为 $R_{1}$, 外罩一半径为 $R_{2}$ 的同心薄导体球壳, 外球壳所带总电荷为 $Q$, 而内球的电势为 $V_{0}$. 求此系统的电势和电场分布.

6-13 两线输电线的线径为 $3.26 \mathrm{~mm}$, 两线中心相距 $0.50 \mathrm{~m}$. 输电线位于地面上空很高处, 因而大地影响可以忽略. 求输电线单位长度的电容.
6-14 半径为 0.10 cm 的长直导线, 外面套有内半径为 1.0 cm 的共轴导体圆筒, 导线与圆筒间为空气. 略去边缘效应, 求: (1) 导线表面最大电荷面密度; (2) 沿轴线单位长度的最大电场能量.