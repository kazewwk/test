## 第五章 静电场

电磁运动是物质的又一种基本运动形式.电磁相互作用是已知的自然界四种基本相互作用之一,也是人们认识得较深入的一种相互作用.在日常生活和生产活动中,在对物质结构的深入认识过程中,我们都要涉及电磁运动.因此,理解和掌握电磁运动的基本规律,在理论上和实践上都有极其重要的意义.

一般来说,运动电荷将同时激发电场和磁场,电场和磁场是相互关联的.但是,在某种情况下,例如当我们所研究的电荷相对某参考系静止时,电荷在这个静止参考系中就只激发电场,而无磁场.这个电场就是本章所要讨论的静电场.

本章的主要内容有:静电场的基本定律——库仑定律,静电场的两条基本定理——高斯定理和环路定理,描述静电场的两个基本物理量——电场强度和电势等.

## 5-1 电荷的量子化 电荷守恒定律 库仑定律

按照原子理论,在每个原子里,电子环绕由中子和质子组成的原子核运动,这些电子的状况可视为如图5-1所示的电子云.原子核的线度比电子云的线度要小得多.一般来说,原子核的线度约为 $5\times10^{-15}$  m,电子云的线度(即原子的直径)约为 $2\times10^{-10}$  m.这就是说,原子的线度约为原子核线度的 $10^{5}$ 倍.原子中的中子不带电,质子带正电,电子带负电,质子与电子所具有的电荷量(简称电荷)的绝对值是相等的.在正常情况下,每个原子中的电子数与质子数相等,故物体呈电中性.当物体经受摩擦等作用而造成物体中的电子过多或不足时,我们说物体带了电.

![](images/page_179_image_6.webp)

<details>
<summary>text_image</summary>

原子核
≈5×10⁻¹⁵ m
电子云
≈2×10⁻¹⁰ m
</details>

图5-1 电子云

## 一、电荷的量子化

1897年J.J.汤姆孙从实验中测量阴极射线粒子的电荷值与质量之比时，得出阴极射线粒子的电荷值与质量之比较之氢离子要大约2000倍.这种粒子后来被称为电子.所以一般认为J.J.汤姆孙是电子的发现者.电子的电荷-e与质量 $m_{e}$ 之比称为电子的荷质比①(-e/m).通过数年努力，1913年R.A.密立根终于从实验中得出带电体的电荷是“±e”的整数倍的结论②，即 $q=\pm ne,n$ 为1,2,3,….这是自然界存在不连续性(即量子化)的又一个例子.电荷的这种只能取离散的、不连续的量值的性质，叫做电荷的量子化.电子电荷的绝对值e称为元电荷，或称为电荷的量子.

电荷的单位名称为库仑,简称库,符号为 C,在通常的计算中,电子电荷的绝对值的近似值为

$$
e = 1. 6 0 2 \times 1 0 ^ {- 1 9} \mathrm{C}
$$

现在知道的自然界中的微观粒子,包括电子、质子、中子在内,已有几百种,其中带电粒子所具有的电荷或者是+e、-e,或者是它们的整数倍.因此可以说,电荷量子化是一个普遍的量子化规则.量子化是近代物理学中的一个基本概念,当研究的范围达到原子线度大小时,很多物理量如角动量、能量等也都是量子化的.这些内容将在光的量子性、原子结构等章节中再加以介绍.

## 二、电荷守恒定律

前面已指出，在正常状态下，物体是电中性的，物体里正、负电荷的代数和为零。如果在一个系统中有两个电中性的物体，由于某些原因，使一些电子从一个物体移到另一个物体上，则前者带正电，后者带负电，不过两物体正、负电荷的代数和仍为零。总之，不管系统中的电荷如何迁移，系统的电荷的代数和保持不变，这就是电荷守恒定律。电荷守恒定律就像能量守恒定律、动量守恒定律和角动量守恒定律那样，也是自然界的基本守恒定律。无论是在宏观领域里，还是在原子、原子核和粒子范围内，电荷守恒定律都是成立的。

## 三、库仑定律

1785年法国物理学家库仑用扭秤实验测定了两个带电球体之间相互作用的电力.库仑在实验的基础上提出了两个点电荷之间相互作用的规律,即

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 按 2019 年全国科学技术名词审定委员会公布的物理学名词, -e/m 定名为电子荷质比.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 关于密立根实验可参见本章第5-4节.</span></small>

![](images/page_181_image_2.webp)

<details>
<summary>natural_image</summary>

Portrait of a man in 19th-century attire holding a document (no visible text or symbols)
</details>

库仑(Charles-Augustin de Coulomb, 1736—1806), 法国物理学家. 他使用自己创制的扭秤确定了电荷间作用力的库仑定律. 他通过对滚动和滑动摩擦的实验研究, 得出了摩擦定律.

![](images/page_181_image_4.webp)

文档:库仑

库仑定律①.“点电荷”是一个抽象的模型.当两带电体本身的线度 $d$ 比问题中所涉及的距离 $r$ 小很多,即 $d \ll r$ 时,带电体就可近似当成“点电荷”.库仑定律的表述为:

在真空中,两个静止的点电荷之间的相互作用力,其大小与它们电荷的乘积成正比,与它们之间距离的二次方成反比;作用力的方向沿着两点电荷的连线,同号电荷相斥,异号电荷相吸. $q_{2}$

如图 5-2 所示, 两个点电荷分别为  $q_{1}$  和  $q_{2}$ , 由电荷  $q_{1}$  指向电荷  $q_{2}$  的矢量用 r 表示. 那么, 电荷  $q_{2}$  受到电荷  $q_{1}$  的作用力 F 为

![](images/page_181_image_9.webp)

<details>
<summary>text_image</summary>

q₁ eᵣ r̄ q₂
</details>

图 5-2 库仑定律

$$
F = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q _ {1} q _ {2}}{r ^ {2}} e _ {r} \tag {5-1}
$$

式中  $e_{r}$  为从电荷  $q_{1}$  指向电荷  $q_{2}$  的单位矢量，即  $e_{r}=r/r.\varepsilon_{0}$  叫做真空电容率②，是电学中常用到的一个物理量。一般计算时，其值为

$$
\begin{array}{l} \varepsilon_ {0} = 8. 8 5 \times 1 0 ^ {- 1 2} \mathrm{C} ^ {2} \cdot \mathrm{N} ^ {- 1} \cdot \mathrm{m} ^ {- 2} \\ = 8. 8 5 \times 1 0 ^ {- 1 2} \mathrm{F} \cdot \mathrm{m} ^ {- 1} ③ \\ \end{array}
$$

![](images/page_181_image_14.webp)

文档:普利斯

特利的猜想

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 比库仑的扭秤实验早12年的1773年，英国物理学家卡文迪什(H.Cavendish,1731—1810)也得出了电荷间作用力的二次方反比定律，但卡文迪什没有发表，直到1871年才被麦克斯韦发现而公之于世.关于库仑定律中二次方指数的偏差，即 $2+\delta$ 中 $\delta$ 的准确值，则是自卡文迪什、库仑以来，迄今为止许多著名实验室仍在研究的一个课题.有关这方面的问题，读者如有兴趣可参阅郭奕玲编《大学物理中的著名实验》的第80—87页(科学出版社，1994年)；马文蔚等编《物理学发展史上的里程碑》的第139—145页（江苏科学技术出版社，1992年）.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 按 2019 年全国科学技术名词审定委员会公布的物理学名词, $\varepsilon_{0}$  又称真空介电常量(为不推荐用名).</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">③ 式中 F 是电容的单位名称法拉的符号.</span></small>

由上式可以看出, 当 $q_{1}$ 和 $q_{2}$ 同号时, $q_{1}q_{2}>0, q_{2}$ 受到斥力作用; 当 $q_{1}$ 和 $q_{2}$ 异号时, $q_{1}q_{2}<0, q_{2}$ 受到引力作用. 静止电荷间的电作用力, 又称为库仑力. 应当指出, 两静止点电荷之间的库仑力遵守牛顿第三定律. 由于我们所研究的电荷或是处于静止, 或是其速率非常小 $(v<<c)$, 都属于低速运动的情况, 牛顿第二定律以及由牛顿第二定律所导出的结论, 也都能适用于有库仑力作用的情形.

![](images/page_182_image_3.webp)

<details>
<summary>natural_image</summary>

Portrait of a man in historical attire (no visible text or symbols)
</details>

卡文迪什

## 5-2 电场强度

## 一、静电场

任何电荷在其周围都将激发起电场，电荷间的相互作用是通过电场对电荷的作用来实现的。场是一种特殊形态的物质，它和物质的另一种形态——实物一起，构成了物质世界非常丰富的图景。静电场存在于静止电荷的周围，并分布在一定的空间。场和实物的最明显区别在于:场分布范围非常广泛，具有分散性，而实物则集在有限范围内，具有集中性。所以对场的描述需要逐点进行，不像实物那样只需作整体描述。我们知道，处于万有引力场中的物体要受到万有引力的作用，并且当物体移动时，引力要对它做功。同样，处于静电场中的电荷也要受到电场力的作用，并且当电荷在电场中运动时电场力也要对它做功。我们将从施力和做功这两方面来研究静电场的性质，分别引出描述电场性质的两个物理量——电场强度和电势。

## 二、电场强度

为了表述电场对处于其中的电荷施以作用力的性质,我们把一个试验电荷 $q_{0}$ 放到电场中不同位置,观察电场对试验电荷 $q_{0}$ 的作用力的情况.试验电荷必须满足如下要求:①试验电荷必须是点电荷;②它的电荷量应足够小,以致把它放进电场中时对原有的电场几乎没有什么影响.为叙述方便,我们取试验电荷为正电荷 $(q_{0}>0)$ ①.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 试验电荷也可取负电荷, 负试验电荷在电场中的受力方向与正试验电荷的受力方向相反. 本书提到的试验电荷都指正试验电荷.</span></small>

如图5-3所示，在静止电荷 $Q$ 周围的静电场中，先后将试验电荷 $q_{0}$ 放到电

场中 A、B 和 C 三个不同的位置. 我们发现, 试验电荷  $q_{0}$  在电场中不同位置所受到的电场力 F 的值和方向均不相同. 另一方面, 就电场中某一点而言, 试验电荷  $q_{0}$  在该处所受的电场力 F 的值与  $q_{0}$  的大小有关; 但 F 与  $q_{0}$  之比, 则与  $q_{0}$  无关, 为一不变的矢量. 显然, 这个不变的矢量只与该处的电场有关, 所以该矢量称为电场强度, 用符号 E 表示, 有

![](images/page_183_image_4.webp)

<details>
<summary>text_image</summary>

F₁
A +q₀
+Q
B +q₀
+q₀
C
F₃
F₂
</details>

图5-3 试验电荷在电场中不同位置受电场力的情况

$$
E = \frac {F}{q _ {0}} \tag {5-2}
$$

式(5-2)为电场强度的定义式.它表明,电场中某点处的电场强度E等于位于该点处的单位试验电荷所受的电场力.电场强度是空间位置的函数.E的方向与正试验电荷所受力F的方向相同.

在国际单位制中,电场强度的单位为牛顿每库仑,符号为  $N \cdot C^{-1}$ ;电场强度的单位亦为伏特每米,符号为  $V \cdot m^{-1}$ .本章第5-8节中将说明  $V \cdot m^{-1}$  与  $N \cdot C^{-1}$  是一样的.不过  $V \cdot m^{-1}$  较  $N \cdot C^{-1}$  使用得更普遍些.

应当指出,在已知电场强度分布的电场中,若某点的电场强度为 E,那么由式(5-2)知点电荷 q 在该点所受的电场力 F 为

$$
\boldsymbol {F} = q \boldsymbol {E}
$$

## 三、点电荷的电场强度

由库仑定律及电场强度定义式,可求得真空中点电荷周围电场的电场强度.

如图 5-4(a) 所示, 在真空中, 点电荷 Q 位于直角坐标系的原点 O, 由原点 O 指向场点 P 的位矢为 r. 若把试验电荷  $q_{0}$  置于场点 P, 由库仑定律式 (5-1) 和电场强度定义式 (5-2) 可得场点 P 的电场强度为

$$
E = \frac {F}{q _ {0}} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q}{r ^ {2}} e _ {r} \tag {5-3}
$$

式中 $e_r$ 为位矢 $r$ 的单位矢量. 上式是在真空中点电荷 $Q$ 所激发的电场中, 任意点 $P$ 处的电场强度表示式. 从式(5-3)可以看出, 如果点电荷为正电荷 (即 $Q > 0$), $E$ 的方向与 $e_r$ 的方向相同; 如点电荷为负电荷 (即 $Q < 0$), 则 $E$ 的方向与 $e_r$ 的方向相反 [图 5-4(b)].

![](images/page_184_image_2.webp)

<details>
<summary>text_image</summary>

y
q₀
F
P
r
eᵣ
O
x
z
</details>

(a)

![](images/page_184_image_4.webp)

<details>
<summary>text_image</summary>

E
P
r
E
P
e_r
Q>0
e_r
Q<0
</details>

(b)

图 5-4 点电荷的电场强度

如图 5-5 所示, 若将正点电荷 Q 放在原点 O, 并以 r 为半径作一球面, 则球面上各处 E 的大小相等, E 的方向均沿径矢 r, 故真空中点电荷的电场是具有对称性的非均匀场.

![](images/page_184_image_8.webp)

<details>
<summary>text_image</summary>

E
E
E
E
E
E
E
</details>

图5-5 点电荷的电场具有对称性

## 四、电场强度叠加原理

一般来说,空间可能存在由许多个点电荷组成的点电荷系,那么点电荷系的电场强度如何计算呢?下面我们先介绍由力的叠加原理得到的电场强度叠加原理.

设真空中一点电荷系由正电荷 $Q_{1}, Q_{2}$ 和负电荷 $-Q_{3}$ 三个点电荷组成[图5-6(a)]，在场点 $P$ 处放置一试验电荷 $q_{0}$，且 $Q_{1}, Q_{2}$ 和 $-Q_{3}$ 到点 $P$ 的矢量为 $\boldsymbol{r}_{1}, \boldsymbol{r}_{2}$ 和 $\boldsymbol{r}_{3}$. 若试验电荷 $q_{0}$ 受到 $Q_{1}, Q_{2}$ 和 $-Q_{3}$ 的作用力分别为 $\boldsymbol{F}_{1}, \boldsymbol{F}_{2}$ 和 $\boldsymbol{F}_{3}$，根据力的叠加原理可得作用在试验电荷 $q_{0}$ 上的力 $\boldsymbol{F}$ 为

$$
\boldsymbol {F} = \boldsymbol {F} _ {1} + \boldsymbol {F} _ {2} + \boldsymbol {F} _ {3}
$$

由库仑定律可知  $F_{1}, F_{2}$  和  $F_{3}$  分别为

![](images/page_185_image_2.webp)

<details>
<summary>text_image</summary>

+Q₁
-Q₃
r₁
F₃
P
r₂
+F₂
q₀
F₁
+Q₂
</details>

(a)

![](images/page_185_image_4.webp)

<details>
<summary>text_image</summary>

+Q₁
e₁
-Q₃
e₃
E₃
P
q₀
+Q₂
e₂
E₂
E₁
</details>

![](images/page_185_image_5.webp)

<details>
<summary>text_image</summary>

E
E₃
E₁
E₂
</details>

(b)

图 5-6 电场强度的叠加原理

$$
F _ {1} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q _ {0} Q _ {1}}{r _ {1} ^ {2}} e _ {1}, \quad F _ {2} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q _ {0} Q _ {2}}{r _ {2} ^ {2}} e _ {2}, \quad F _ {3} = \frac {- 1}{4 \pi \varepsilon_ {0}} \frac {q _ {0} Q _ {3}}{r _ {3} ^ {2}} e _ {3}
$$

式中  $e_{1}$ 、 $e_{2}$  和  $e_{3}$  分别为矢量  $r_{1}$ 、 $r_{2}$  和  $r_{3}$  的单位矢量。

另外,按照电场强度定义式(5-2),可得点P处的电场强度为

$$
E = \frac {F}{q _ {0}} = \frac {F _ {1}}{q _ {0}} + \frac {F _ {2}}{q _ {0}} + \frac {F _ {3}}{q _ {0}}
$$

于是,点 P 处的电场强度为

$$
E = \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q _ {1}}{r _ {1} ^ {2}} e _ {1} + \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q _ {2}}{r _ {2} ^ {2}} e _ {2} - \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q _ {3}}{r _ {3} ^ {2}} e _ {3}
$$

式中等式右边第一项、第二项和第三项分别为 $Q_{1}, Q_{2}$ 和 $-Q_{3}$ 各自存在时点 $P$ 处的电场强度[图5-6(b)]，即

$$
E _ {1} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q _ {1}}{r _ {1} ^ {2}} e _ {1}, \quad E _ {2} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q _ {2}}{r _ {2} ^ {2}} e _ {2}, \quad E _ {3} = \frac {- 1}{4 \pi \varepsilon_ {0}} \frac {Q _ {3}}{r _ {3} ^ {2}} e _ {3}
$$

于是有 $E = E_{1} + E_{2} + E_{3}$ (5-4a)

式(5-4a)表明,三个点电荷在点P处激发的电场强度等于各个点电荷单独存在时该处电场强度的矢量和. 上述结论虽是从三个点电荷组成的点电荷系得出的, 显然不难推广至由任意数目点电荷所组成的点电荷系, 故可以得出普遍结论如下: 点电荷系所激发的电场中某点处的电场强度等于各个点电荷单独存在时对该点所激发的电场强度的矢量和. 这就是电场强度的叠加原理, 其数学表达式为

$$
\boldsymbol {E} = \sum_ {i = 1} ^ {n} \boldsymbol {E} _ {i} = \frac {1}{4 \pi \varepsilon_ {0}} \sum_ {i = 1} ^ {n} \frac {Q _ {i}}{r _ {i} ^ {2}} \boldsymbol {e} _ {i} \tag {5-4b}
$$

根据电场强度叠加原理,我们可以计算电荷连续分布的电荷系的电场强度.这只是计算电场强度的一种方法,还有其他的方法,以后我们再陆续介绍.

如图 5-7 所示, 有一体积为 V, 电荷连续分布的带电体, 现在来计算点 P 处

的电场强度.首先,我们在带电体上取一电荷元 dq,其线度相对于 V 可视为无限小,从而可将 dq 作为一个点电荷对待.于是,dq 在点 P 处激发的电场强度为

$$
\mathrm{d} E = \frac {1}{4 \pi \varepsilon_ {0}} \frac {\mathrm{d} q}{r ^ {2}} e _ {r}
$$

![](images/page_186_image_8.webp)

<details>
<summary>text_image</summary>

dq
er
P
dE
</details>

图 5-7 带电体的电场强度

式中  $e_{r}$  为由 dq 指向点 P 的单位矢量. 其次,

取各电荷元对点 P 处的电场强度,并求矢量积分.于是可得电荷系在点 P 处激发的电场强度  $E^{①}$  为

$$
\boldsymbol {E} = \int_ {V} \mathrm{d} \boldsymbol {E} = \int_ {V} \frac {1}{4 \pi \varepsilon_ {0}} \frac {\boldsymbol {e} _ {r}}{r ^ {2}} \mathrm{d} q \tag {5-5}
$$

若 $\mathrm{d}V$ 为电荷元 $\mathrm{d}q$ 的体积元, $\rho$ 为其电荷体密度, 则 $\mathrm{d}q = \rho \mathrm{d}V$. 于是, 式(5-5)亦可写成

$$
E = \int_ {V} \frac {1}{4 \pi \varepsilon_ {0}} \frac {\rho e _ {r}}{r ^ {2}} \mathrm{d} V \tag {5-6a}
$$

顺便指出,对于电荷连续分布的线带电体和面带电体来说,电荷元 dq 可分别表示为  $dq=\lambda dl$  和  $dq=\sigma dS$ , 其中  $\lambda$  为电荷线密度,  $\sigma$  为电荷面密度, 则由式 (5-5) 可得它们的电场强度分别为

$$
E = \int_ {l} \frac {1}{4 \pi \varepsilon_ {0}} \frac {\lambda e _ {r}}{r ^ {2}} \mathrm{d} l, \quad E = \int_ {S} \frac {1}{4 \pi \varepsilon_ {0}} \frac {\sigma e _ {r}}{r ^ {2}} \mathrm{d} S \tag {5-6b}
$$

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 为简便起见,本书的体积分用“ $\int_{V}$ ”,面积分用“ $\int_{S}$ ”,线积分用“ $\int_{l}$ ”表示.</span></small>

## 五、电偶极子的电场强度

由两个电荷量相等、符号相反、相距为 $r_0$ 的点电荷 $+q$ 和 $-q (q > 0)$ 构成的电荷系称为电偶极子.从 $-q$ 指向 $+q$ 的矢量 $r_0$ 为电偶极子的轴, $qr_0$ 称为电偶极子的电偶极矩(简称电矩),用符号 $p$ 表示,则有 $p = qr_0$.在研究电介质的极化等问题时,常要用到电偶极子的概念,以及电偶极子对电场的影响.下面分别讨论:① 电偶极子轴线延长线上一点的电场强度;② 电偶极子轴线中垂线上一点的电场强度.

（1）如图5-8所示，以电偶极子轴线的中点为坐标原点 $O$ ，沿轴的延长线为$Ox$ 轴，轴上任意点 $A$ 到原点 $O$ 的距离为 $x.$ 由式(5-3)可得点电荷 $+q$ 和 $-q$ 在点$A$ 激发的电场强度分别为

![](images/page_187_image_5.webp)

<details>
<summary>text_image</summary>

-q O +q A
r₀/2 r₀/2 E_ - E_ +
x
</details>

图5-8

$$
E _ {+} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{\left(x - r _ {0} / 2\right) ^ {2}} i
$$

$$
E _ {-} = - \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{\left(x + r _ {0} / 2\right) ^ {2}} i
$$

上两式表明, $E_{+}$ 和 $E_{-}$ 的方向都沿Ox轴,但方向相反.由电场强度叠加原理可知,点A处的E为

$$
E = E _ {+} + E _ {-} = \frac {q}{4 \pi \varepsilon_ {0}} \frac {2 x r _ {0}}{\left(x ^ {2} - r _ {0} ^ {2} / 4\right) ^ {2}} i
$$

当场点 $A$ 到电偶极子的距离比电偶极子中 $-q$ 和 $+q$ 之间的距离大得多时，即 $x \gg r_0$ 时，则 $(x^2 - r_0^2 / 4) \approx x^2$ ，于是上式可写为

$$
E = \frac {1}{4 \pi \varepsilon_ {0}} \frac {2 q r _ {0}}{x ^ {3}} i
$$

由于电矩 $p = qr_0 = qr_0i$ ，所以上式为

$$
E = \frac {1}{4 \pi \varepsilon_ {0}} \frac {2 p}{x ^ {3}} \tag {5-7}
$$

式(5-7)表明,在电偶极子轴线的延长线上任意点A处的电场强度E的大小与电偶极子的电矩p的大小成正比,与电偶极子中点O到点A的距离x的三次方成反比;电场强度 E 的方向与电矩 p 的方向相同.

(2) 以电偶极子轴线的中点为坐标原点 O, 并取 Ox 轴和 Oy 轴如图 5-9 所

示.由式(5-3)可得点电荷+q和-q对中垂线上任意点B的电场强度分别为

$$
E _ {+} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{r _ {+} ^ {2}} e _ {+} \tag {1}
$$

$$
E _ {-} = - \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{r _ {-} ^ {2}} e _ {-} \tag {2}
$$

式中 $r_{+}$ 和 $r_{-}$ 分别是 $+q$ 和 $-q$ 与点 $B$ 间的距离，$e_{+}$ 和 $e_{-}$ 分别是从 $+q$ 和 $-q$ 指向点 $B$ 的单位矢量。从图中可以看出 $r_{-} = r_{+}$，且令其为 $r$，即有

$$
r _ {+} = r _ {-} = r = \sqrt {y ^ {2} + \left(\frac {r _ {0}}{2}\right) ^ {2}} \tag {3}
$$

而单位矢量 $e_{+} = r_{+} / r_{+} = r_{+} / r$ ，其中 $r_{+}$ 为

$$
r _ {+} = \left(- \frac {r _ {0}}{2} i + y j\right)
$$

![](images/page_188_image_11.webp)

<details>
<summary>text_image</summary>

y
E+
E
B
r-
E-
r+
e+
-e-
-q
O
+q
x
r₀
</details>

图5-9

所以,单位矢量  $\boldsymbol{e}_{+}=\left(-\frac{r_{0}}{2}\boldsymbol{i}+y\boldsymbol{j}\right)/r$ , 于是式(1)可写为

$$
\boldsymbol {E} _ {+} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{r ^ {3}} \left(y \boldsymbol {j} - \frac {r _ {0}}{2} \boldsymbol {i}\right) \tag {4}
$$

同时， $e_{-}=\left(\frac{r_{0}}{2}i+yj\right)/r$ ，所以式(2)可写为

$$
E _ {-} = - \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{r ^ {3}} \left(y j + \frac {r _ {0}}{2} i\right) \tag {5}
$$

根据电场强度叠加原理,可得点 B 处的电场强度 E 为

$$
\boldsymbol {E} = \boldsymbol {E} _ {+} + \boldsymbol {E} _ {-} = - \frac {1}{4 \pi \varepsilon_ {0}} \frac {q r _ {0} \boldsymbol {i}}{r ^ {3}}
$$

将式(3)代入上式,且电偶极矩 $p=qr_{0}i$ ,故有

$$
E = - \frac {1}{4 \pi \varepsilon_ {0}} \frac {p}{\left(y ^ {2} + \frac {r _ {0} ^ {2}}{4}\right) ^ {3 / 2}}
$$

当 $y \gg r_0$ 时，$y^2 + (r_0 / 2)^2 \approx y^2$，于是上式为

$$
E = - \frac {1}{4 \pi \varepsilon_ {0}} \frac {p}{y ^ {3}} \tag {5-8}
$$

式(5-8)表明,在电偶极子的中垂线上任意点 B 处的电场强度 E 的大小与电矩 p 的大小成正比,与电偶极子的中点到点 B 的距离 y 的三次方成反比;电场强度 E 的方向与电矩 p 的方向相反①.

例1

![](images/page_189_image_6.webp)

如图 5-10 所示, 正电荷 q 均匀地分布在半径为 R 的圆环上. 计算通过环心点 O, 并垂直圆环平面的轴线上任一点 P 处的电场强度.

解 设坐标原点与环心相重合, 点 P 与环心 O 的距离为 x. 由题意知圆环上的电荷是均匀分布的, 故其电荷线密度  $\lambda = q / 2\pi R$ . 在环上取线元 dl, 其电荷元 dq =  $\lambda dl$ . 此电荷元对点 P 处激起的电场强度为

$$
\mathrm{d} E = \frac {1}{4 \pi \varepsilon_ {0}} \frac {\lambda \mathrm{d} l}{r ^ {2}} e _ {r}
$$

![](images/page_189_image_10.webp)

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
dE_⊥
x
dE
</details>

图5-10

由于电荷分布的对称性,圆环上各电荷元对点 P 处激

起的电场强度 $\mathrm{d}E$ 的分布也具有对称性，且它们在垂直于 $x$ 轴方向上的分量 $\mathrm{d}E_{1}$ 将互相抵消，即 $\int \mathrm{d}E_{1} = 0$；而各电荷元在点 $P$ 的电场强度 $\mathrm{d}E$ 沿 $x$ 轴的分量 $\mathrm{d}E_{x}$ 都具有相同的方向，且 $\mathrm{d}E_{x} = \mathrm{d}E\cos \theta$。故点 $P$ 的电场强度为

$$
E = \int_ {l} \mathrm{d} E _ {x} = \int_ {l} \mathrm{d} E \cos \theta = \frac {\lambda x}{4 \pi \varepsilon_ {0} r ^ {3}} \int_ {0} ^ {2 \pi R} \mathrm{d} l \tag {1}
$$

式中 $r = (x^{2} + R^{2})^{1 / 2},\lambda = q / 2\pi R$ ，于是有

$$
E = \frac {1}{4 \pi \varepsilon_ {0}} \frac {\lambda x}{\left(x ^ {2} + R ^ {2}\right) ^ {3 / 2}} 2 \pi R
$$

即

$$
E = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q x}{\left(x ^ {2} + R ^ {2}\right) ^ {3 / 2}} \tag {2}
$$

上式表明,均匀带电圆环对轴线上任意点处的电场强度,是该点距环心 O 的距离 x 的函数,即  $E=E(x)$ . 下面对几个特殊点处的情况作一些讨论.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 如果点 $B$ 不在中垂线上, 而是在 $xy$ 平面上某任意点, 则对该点处电场强度的计算可参见本章第5-7节的例2.</span></small>

(1) 若 $x > R$, 则 $(x^{2} + R^{2})^{3 / 2} \approx x^{3}$, 这时有

$$
E \approx \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{x ^ {2}} \tag {3}
$$

即在远离圆环的地方,可把带电圆环看成点电荷.这与前面对点电荷的论述相一致.

(2) 若  $x \approx 0, E \approx 0$ ，这表明环心处的电场强度为零.
(3) 由  $dE/dx=0$  可求得电场强度极大的位置, 故有

$$
\frac {\mathrm{d}}{\mathrm{d} x} \left[ \frac {1}{4 \pi \varepsilon_ {0}} \frac {q x}{(x ^ {2} + R ^ {2}) ^ {3 / 2}} \right] = 0
$$

得

$$
x = \pm \frac {\sqrt {2}}{2} R \tag {4}
$$

这表明,圆环轴线上具有最大电场强度的位置,位于原点 O 两侧的  $+\frac{\sqrt{2}}{2}R$  和  $-\frac{\sqrt{2}}{2}R$  处.图 5-11 是带电圆环轴线上 E-x 的分布图.

![](images/page_190_chart_12.webp)

<details>
<summary>contour</summary>

| X | E |
| --- | --- |
| 0 | 0 |
| ~0.57 | \(-\sqrt{2}/2 R\) |
| ~1.33 | 0 |
</details>

图5-11

例2

![](images/page_190_image_15.webp)

如图 5-12 所示, 一半径为 R, 电荷均匀分布的薄圆盘的电荷面密度为  $\sigma$ . 求通过盘心且垂直盘面的轴线上任意一点处的电场强度.

解 取如图所示的坐标系, 薄圆盘的平面在 yz 平面内, 盘心位于坐标原点 O. 由于圆盘上的电荷分布是均匀的, 故圆盘上的电荷为  $q = \sigma \pi R^{2}$ .

我们把圆盘分成许多细圆环带,其中半径为 r、宽度为 dr 的环带面积为  $2\pi r dr$ , 此环带上的电荷为 dq =  $\sigma \cdot 2\pi r dr$ . 由例 1 可知, 环带上的电荷对 x 轴上点 P 处激起的电场强度为

$$
\mathrm{d} E _ {x} = \frac {x \mathrm{d} q}{4 \pi \varepsilon_ {0} (x ^ {2} + r ^ {2}) ^ {3 / 2}} = \frac {\sigma}{2 \varepsilon_ {0}} \frac {x r \mathrm{d} r}{(x ^ {2} + r ^ {2}) ^ {3 / 2}}
$$

![](images/page_190_image_20.webp)

<details>
<summary>text_image</summary>

R
(x²+r²)√2
r
O
x P x
dr
</details>

图5-12

由于圆盘上所有带电的环带在点 P 处的电场强度都沿 x 轴同一方向, 故由上式可得带电圆盘的轴线上点 P 处的电场强度为

$$
E = \int \mathrm{d} E _ {x} = \frac {\sigma x}{2 \varepsilon_ {0}} \int_ {0} ^ {R} \frac {r \mathrm{d} r}{\left(x ^ {2} + r ^ {2}\right) ^ {3 / 2}} = \frac {\sigma x}{2 \varepsilon_ {0}} \left(\frac {1}{\sqrt {x ^ {2}}} - \frac {1}{\sqrt {x ^ {2} + R ^ {2}}}\right) \tag {1}
$$

讨论:如果  $x \ll R$ , 带电圆盘可看作是“无限大”的均匀带电平面, 这时

$$
\left(\frac {1}{\sqrt {x ^ {2}}} - \frac {1}{\sqrt {x ^ {2} + R ^ {2}}}\right) \approx \frac {1}{\sqrt {x ^ {2}}}
$$

于是式(1)为

$$
E = \left\{ \begin{array}{l l} \frac {\sigma}{2 \varepsilon_ {0}}, & x > 0 \\ - \frac {\sigma}{2 \varepsilon_ {0}}, & x <   0 \end{array} \right. \tag {2}
$$

上式表明,很大的均匀带电平面附近的电场强度E的值是一个常量,E的方向与平面垂直.因此,很大的均匀带电平面附近的电场可看作均匀电场.

此外, 若有两个相互平行、彼此相隔很近的平面, 它们的电荷面密度各为  $\pm\sigma$ . 利用上述结论及电场强度的叠加原理, 很容易求得两平行带电平面中部的电场强度为  $E=\sigma/\varepsilon_{0}$ . 这是获得均匀电场的一种常用方法, 我们还将在电容器中提及. 均匀电场又称匀强电场, 在这种电场中 E 处处相等.

如果薄圆盘上的电荷面密度是不均匀的,但遵守以下规律: $\sigma=\sigma_{0}r/R$ ,式中r是盘上一点距盘心的距离,那么,通过盘心且垂直于盘面的轴线上任意点P的电场强度又是多少呢?读者如有兴趣,可自己算一下.

## 5-3 电场强度通量 高斯定理

上一节我们研究了描述电场性质的一个重要物理量——电场强度，并从叠加原理出发讨论了点电荷系和带电体的电场强度。为了更形象地描述电场，这一节将在介绍电场线①的基础上，引进电场强度通量的概念；并导出静电场的重要定理——高斯定理。

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 电场线以前称为电力线, 按 2019 年全国科学技术名词审定委员会公布的物理学名词改用现名. 力线名称最早是由英国实验物理学家法拉第提出的. 法拉第是第一位认识场的物质性的科学家.</span></small>

## 一、电场线

图 5-13 是几种带电系统的电场线. 在电场线上每一点处电场强度 E 的方向沿着该点的切线, 并以电场线箭头的指向表示电场强度的方向. 例如, 在图 5-13(a)、(b) 所示的点电荷附近, 电场线呈径向分布, 电场线是从正电荷出发会聚于负电荷; 图 5-13(d) 是电偶极子的电场线, 图中 M、N 两点处 E 的方向都与该点电场线的切线方向相同.

![](images/page_192_image_4.webp)

<details>
<summary>natural_image</summary>

Diagram showing a central plus sign surrounded by radiating arrows, no text or symbols present
</details>

(a) 正电荷

![](images/page_192_image_6.webp)

<details>
<summary>natural_image</summary>

Radial diagram with a central negative sign and multiple outward arrows, no text or symbols present
</details>

(b) 负电荷

![](images/page_192_image_8.webp)

<details>
<summary>text_image</summary>

Diagram showing electric field lines around two positive charges with directional arrows indicating field direction
</details>

(c)两个等量正电荷

![](images/page_192_image_10.webp)

<details>
<summary>text_image</summary>

Diagram illustrating electric field lines around two charged plates with labeled magnetic poles and field vectors
</details>

(d) 两个等量异号电荷

![](images/page_192_image_12.webp)

<details>
<summary>text_image</summary>

+2q
q
</details>

(e) 两个不等量异号电荷

![](images/page_192_image_14.webp)

<details>
<summary>natural_image</summary>

Pure diagram of parallel arrows within a rectangular boundary, no text or symbols present
</details>

(f) 带等值异号电荷的两平行板

图 5-13 几种典型电场的电场线分布图

静电场的电场线有如下特点:①电场线总是始于正电荷,终止于负电荷,不形成闭合曲线;②任何两条电场线都不能相交,这是因为电场中每一点处的电场强度只能有一个确定的方向.

电场线不仅能表示电场强度的方向,而且电场线在空间的密度分布还能表示电场强度的大小.在某区域内,电场线的密度较大,则该处E较强;电场线的密度较小,则该处E较弱.

为了给出电场线密度和电场强度间的数量关系,我们对电场线的密度作如下规定:在电场中任一点,想象地作一个面积元 dS,并使它与该点的 E 垂直(图 5-14),dS 面上各点的 E 可认为是相同的,则通过面积元 dS 的电场线数 dN 与该点的 E 的大小有如下关系:

$$
\frac {\mathrm{d} N}{\mathrm{d} S} = E \tag {5-9}
$$

这就是说,通过电场中某点垂直于 E 的单位面积的电场线数等于该点处电场强度 E 的大小. $dN/dS$  也叫做电场线密度.

虽然电场中并不存在电场线,但引入电场线概念可以形象地描绘出电场的总体情况,对于分析某些实际问题很有帮助.在研究

![](images/page_193_image_5.webp)

<details>
<summary>text_image</summary>

电场线
dS
E
</details>

图5-14 电场线密度与电场强度

某些复杂的电场时,常用模拟的方法把它们的电场线画出来,这对诸如研究电子管内部的电场、高压电器设备附近的电场分布是非常直观有用的.

## 二、电场强度通量

我们把通过电场中某一个面的电场线数目, 叫做通过这个面的电场强度通量, 用符号 $\Phi_{\mathrm{e}}$ 表示. 下面先讨论匀强电场中的电场强度通量 $\Phi_{\mathrm{e}}$. 设在匀强电场中取一个平面 $S$, 并使它和电场强度方向垂直 [图 5-15(a)]. 由于匀强电场的电场强度处处相等, 所以电场线密度也应处处相等. 这样, 通过面 $S$ 的电场强度通量为

$$
\Phi_ {\mathrm{e}} = E S \tag {5-10}
$$

![](images/page_193_image_11.webp)

图5-15 电场强度通量的计算

如果平面 $S$ 与匀强电场的 $\pmb{E}$ 不垂直, 那么面 $S$ 在电场空间可取许多方位. 为了把面 $S$ 在电场中的大小和方位同时表示出来, 我们引入面积矢量 $S$, 其大小为 $S$, 其方向用单位法线矢量 $e_{n}$ 来表示, 则有 $S = Se_{n}$. 在图5-15(b)中, $e_{n}$ 与 $\pmb{E}$ 之间的夹角为 $\theta$. 因此, 这时通过面 $S$ 的电场强度通量为

$$
\Phi_ {\mathrm{e}} = E S \cos \theta \tag {5-11a}
$$

由矢量标积的定义可知, $ES\cos\theta$ 为矢量E和S的标积,故上式可用矢量表示为

$$
\Phi_ {\mathrm{e}} = E \cdot S = E \cdot e _ {\mathrm{n}} S \tag {5-11b}
$$

如果电场是非匀强电场,并且面 S 是任意曲面[图 5-15(c)],则可以把曲面分成无限多个面积元 dS,每个面积元 dS 都可看成是一个小平面,在面积元 dS 上,E 也处处相等.仿照上面的办法,若  $e_{n}$  为面积元 dS 的单位法线矢量,则  $e_{n}dS=dS$ .如果  $e_{n}$  与 E 成  $\theta$  角,则通过面积元 dS 的电场强度通量为

$$
\mathrm{d} \varPhi_ {\mathrm{e}} = E \mathrm{d} S \cos \theta = E \cdot \mathrm{d} S \tag {5-12}
$$

所以通过曲面 S 的电场强度通量  $\Phi_{e}$ ，就等于通过面 S 上所有面积元 dS 电场强度通量  $d\Phi_{e}$  的总和，即

$$
\Phi_ {\mathrm{e}} = \int_ {S} \mathrm{d} \Phi_ {\mathrm{e}} = \int_ {S} E \cos \theta \mathrm{d} S = \int_ {S} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} \tag {5-13}
$$

如果曲面是闭合曲面,式(5-13)中的曲面积分应换成对闭合曲面积分,闭合曲面积分用“ $\oint_{s}$ ”表示,故通过闭合曲面的电场强度通量为

$$
\varPhi_ {\mathrm{e}} = \oint_ {S} E \cos \theta \mathrm{d} S = \oint_ {S} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} \tag {5-14}
$$

一般来说,通过闭合曲面的电场线,有些是“穿进”的,有些是“穿出”的.这也就是说,通过曲面上各个面积元的电场强度通量 $d\Phi_{e}$ 有正、有负.为此规定:曲面上某点的法线矢量的方向是垂直指向曲面外侧的①.依照这个规定,如图5-16所示,在曲面的A处,电场线从外穿进曲面里, $\theta>\pi/2$ ,所以 $d\Phi_{e}$ 为负;在B处,电场线从曲面里向外穿出, $\theta<\pi/2$ ,所以 $d\Phi_{e}$ 为正;而在C处,电场线与曲面相切, $\theta=\pi/2$ ,所以 $d\Phi_{e}$ 为零.

![](images/page_194_image_9.webp)

<details>
<summary>flowchart</summary>

```mermaid
graph LR
  Center["C"] -->|dS, θ=π/2| Outer1["En"]
  Center -->|e_n, θ=π/2| Outer2["En"]
  Center -->|dS, θ<π/2| Outer3["En"]
```
</details>

图5-16 通过闭合曲面上不同地方面积元的电场强度通量正负的判别

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 我们知道,闭合曲面把空间分成两部分,即闭合曲面内和闭合曲面外.因此,闭合曲面上任意面积元 dS 的法线矢量,就有外法线矢量和内法线矢量之分.在研究诸如电场强度通量、高斯定理这类问题时,我们规定闭合曲面上面积元 dS 的外法线矢量为正法线矢量.</span></small>

例1

![](images/page_195_image_3.webp)

三棱柱体放在如图5-17所示的匀强电场中.求通过此三棱柱体的电场强度通量.

解 三棱柱体的表面为一闭合曲面,由5个平面构成.其中MNPOM所围的面积为 $S_{1}$ ,MNQM和OPRO所围的面积为 $S_{2}$ 和 $S_{3}$ ,MORQM和NPRQN所围的面积为 $S_{4}$ 和 $S_{5}$ .那么,在此匀强电场中通过 $S_{1}$ 、 $S_{2}$ 、 $S_{3}$ 、 $S_{4}$ 和 $S_{5}$ 的电场强度通量分别为 $\Phi_{e1}$ 、 $\Phi_{e2}$ 、 $\Phi_{e3}$ 、 $\Phi_{e4}$ 和 $\Phi_{e5}$ ,故通过闭合曲面的电场强度通量为

$$
\Phi_ {\mathrm{e}} = \Phi_ {\mathrm{e1}} + \Phi_ {\mathrm{e2}} + \Phi_ {\mathrm{e3}} + \Phi_ {\mathrm{e4}} + \Phi_ {\mathrm{e5}}
$$

由式(5-13)可求得通过 $S_{1}$ 的电场强度通量为

![](images/page_195_image_8.webp)

<details>
<summary>text_image</summary>

y
P
e_n
θ
N
E
x
O
R
M
Q
z
e_n
</details>

图5-17

$$
\Phi_ {\mathrm{el}} = \int_ {S _ {1}} E \cdot \mathrm{d} S
$$

从图中可见, 面  $S_{i}$  的正法线矢量  $e_{n}$  的方向与 E 的方向之间夹角为  $\pi$ , 故

$$
\Phi_ {\mathrm{e1}} = E S _ {1} \cos \pi = - E S _ {1}
$$

而面 $S_{2}, S_{3}$ 和 $S_{4}$ 的正法线矢量 $\pmb{e}_{\mathrm{n}}$ 均与 $\pmb{E}$ 垂直，故

$$
\varPhi_ {\mathrm{e2}} = \varPhi_ {\mathrm{e3}} = \varPhi_ {\mathrm{c4}} = \int_ {S} E \cdot \mathrm{d} S = 0
$$

对于面 $S_{5}$, 其正法线矢量 $e_{n}$ 与 $\pmb{E}$ 的夹角 $0 < \theta < \pi / 2$, 故

$$
\Phi_ {e 5} = \int_ {S _ {5}} E \cdot \mathrm{d} S = E \cos \theta S _ {5}
$$

而 $S_{5}\cos \theta = S_{1}$ ，所以

$$
\Phi_ {5} = E S _ {1}
$$

把它们代入有

$$
\Phi_ {\mathrm{e}} = \Phi_ {\mathrm{e1}} + \Phi_ {\mathrm{e2}} + \Phi_ {\mathrm{e3}} + \Phi_ {\mathrm{e4}} + \Phi_ {\mathrm{e5}} = - E S _ {1} + E S _ {1} = 0
$$

上述结果表明,在匀强电场中穿入三棱柱体的电场线与穿出三棱柱体的电场线相等,即穿过闭合曲面(三棱柱体表面)的电场强度通量为零.

## 三、高斯定理

既然静电场是由电荷所激发的,那么,通过电场空间某一给定闭合曲面的电场强度通量与激发电场的场源电荷必有确定的关系.这就是著名的高斯定理.我们先从简单情况开始,逐步导出这个定理.

设真空中有一个正点电荷 q，被置于半径为 R 的球面中心处（图 5-18）。由点电荷电场强度公式(5-3)可知，球面上各点电场强度 E 的大小均等于

$$
E = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{R ^ {2}}
$$

E 的方向则沿径矢方向向外. 在球面上任取一面积元 dS, 其正单位法线矢量  $e_{n}$  与场强 E 的方向相同, 即 E 与面积元垂直. 根据式 (5-12), 通过 dS 的电场强度通量为

$$
\mathrm{d} \varPhi_ {\mathrm{e}} = E \cdot \mathrm{d} S = E \mathrm{d} S = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{R ^ {2}} \mathrm{d} S
$$

![](images/page_196_image_5.webp)

<details>
<summary>text_image</summary>

R
q
dS
e_n
E
</details>

图5-18 推导高斯定理用图

于是通过整个球面的电场强度通量为

$$
\varPhi_ {\mathrm{e}} = \oint_ {S} \mathrm{d} \varPhi_ {\mathrm{e}} = \oint_ {S} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{R ^ {2}} \oint_ {S} \mathrm{d} S = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{R ^ {2}} 4 \pi R ^ {2}
$$

得 $\Phi_{\mathrm{e}} = \oint_{S}E\cdot \mathrm{d}S = \frac{q}{\varepsilon_0}$ (5-15)

即通过球面的电场强度通量等于球面所包围的电荷 q 除以真空电容率. 于是, 从电场线的观点看来, 若 q 为正电荷, 从 q 穿出球面的电场线数为  $q/\varepsilon_{0}$ ; 若 q 为负电荷, 则穿入球面并会聚于 q 的电场线数为  $q/\varepsilon_{0}$ .

![](images/page_196_image_11.webp)

<details>
<summary>natural_image</summary>

Portrait of a man in historical attire (no visible text or symbols)
</details>

C. F. 高斯 (Carl Friedrich Gauss, 1777—1855), 德国数学家、天文学家和物理学家. 高斯在数学上建树颇丰, 有“数学王子”美称. 他与另一位德国物理学家 W.E. 韦伯 (Wilhelm Eduard Weber, 1804—1891) 制成第一台有线电报机和建立了地磁观测台. 高斯还创立了电磁学量的绝对单位制.

![](images/page_196_image_13.webp)

文档:静电学的数学研究

上面讨论的是一种很特殊的情况,包围点电荷的闭合曲面是以点电荷为球心的球面.如果包围点电荷的闭合曲面形状是任意的,式(5-15)仍能成立.下面小号字内容将予以证明.

如图5-19所示，点电荷 $q$ 放在点 $O$ 处，它被任意形状的闭合曲面所包围。我们将此闭合曲面分成许多面积元。设点电荷 $q$ 至某一面积元 $\mathrm{d}S$ 的矢量为 $\pmb{r}$，此面积元的正法线矢量 $\pmb{e}_{\mathrm{n}}$ 与面积元所在处电场强度 $\pmb{E}$ 之间的夹角为 $\theta$。由式(5-12)可知，穿过面积元 $\mathrm{d}S$ 的电场强度通量为

$$
\mathrm{d} \Phi_ {\mathrm{e}} = E \cdot \mathrm{d} S = E \mathrm{d} S \cos \theta
$$

将点电荷的电场强度公式(5-3)代入上式,有

![](images/page_197_image_2.webp)

图5-19 穿过包围点电荷的任意闭合曲面的电场强度通量

$$
\mathrm{d} \varPhi_ {\mathrm{e}} = \frac {q}{4 \pi \varepsilon_ {0}} \frac {\mathrm{d} S \cos \theta}{r ^ {2}} = \frac {q}{4 \pi \varepsilon_ {0}} \frac {\mathrm{d} S ^ {\prime}}{r ^ {2}}
$$

从数学上可知, $dS\cos\theta/r^{2}$ 为面积元dS对点O所张开的立体角 $d\Omega$ ,即 $d\Omega=dS\cos\theta/r^{2}$ ,故上式为

$$
\mathrm{d} \varPhi_ {\mathrm{e}} = \frac {q}{4 \pi \varepsilon_ {0}} \mathrm{d} \Omega
$$

由上式可以看出,在点电荷的电场中,通过任意面积元 dS 的电场强度通量,只与点电荷 q 以及面积元 dS 对 q 所在点张开的立体角的大小有关.于是包围 q 的任意闭合曲面的电场强度通量为

$$
\Phi_ {\mathrm{e}} = \oint_ {S} \mathrm{d} \Phi_ {\mathrm{e}} = \oint_ {S} E \cdot \mathrm{d} S = \frac {q}{4 \pi \varepsilon_ {0}} \oint_ {S} \mathrm{d} \Omega
$$

式中立体角对闭合曲面的积分 $\oint_{S} \mathrm{d}\Omega = 4\pi.$ 于是上式为

$$
\varPhi_ {e} = \oint_ {S} E \cdot \mathrm{d} S = \frac {q}{\varepsilon_ {0}}
$$

这与式(5-15)是相同的.

从以上讨论中可以看出,在点电荷 q 的电场中,通过包围 q 的闭合曲面的电

场强度通量与闭合曲面的形状无关,其值都等于 $q/\varepsilon_{0}$ .当q>0时, $\Phi_{e}>0$ ,这表示电场线从闭合曲面内向外穿出,或者说电场线从正电荷发出;当q<0时, $\Phi_{e}<0$ ,这表示电场线从外面穿进闭合曲面,或者说电场线会聚于负电荷.

如果点电荷位于闭合曲面之外(图 5-20)，那么通过此闭合曲面的电场强度通量又将为多少呢？从图中可以看出，进入闭合曲面的电场线数与穿出闭合曲面的电场线数相等，故穿过闭合曲面的电场强度通量为零.由此不难推断,若在电场中所取的闭合曲面内不含有电荷,或者所含电荷的代数和为零时,穿过此闭合曲面的电场强度通量必为零,即

![](images/page_197_image_15.webp)

<details>
<summary>text_image</summary>

Diagram illustrating electric field lines around a positive point charge, labeled with E and plus sign
</details>

图 5-20 点电荷在闭合曲面之外

$$
\Phi_ {\mathrm{e}} = \oint_ {S} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} = 0 \quad (\text {闭合曲面内不含净电荷})
$$

下面我们进一步讨论在闭合曲面内含有任意电荷系时,穿过闭合曲面的电场强度通量.

我们已知任意电荷系可看作诸点电荷的集合体,而由电场强度的叠加原理知道,诸点电荷在电场空间某点激发的电场强度应是各点电荷在该点激发的电场强度的矢量和,因此,穿过电场中任意闭合曲面的电场强度通量应为

$$
\begin{array}{l} \oint_ {S} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} = \oint \boldsymbol {E} _ {1} \cdot \mathrm{d} \boldsymbol {S} + \oint \boldsymbol {E} _ {2} \cdot \mathrm{d} \boldsymbol {S} + \dots + \oint \boldsymbol {E} _ {n} \cdot \mathrm{d} \boldsymbol {S} \\ = \varPhi_ {\mathrm{e1}} + \varPhi_ {\mathrm{e2}} + \dots + \varPhi_ {\mathrm{en}} \\ \end{array}
$$

式中  $\Phi_{e1}, \Phi_{e2}, \cdots, \Phi_{en}$  是电荷  $q_{1}, q_{2}, \cdots, q_{n}$  各自激发的电场穿过闭合曲面的电场强度通量. 由上面的讨论已知, 当电荷  $q_{i}$  在闭合曲面内时, 电场强度通量  $\Phi_{ei} > 0$ ; 当电荷  $q_{i}$  在闭合曲面外时, 电场强度通量  $\Phi_{ei} = 0$ . 所以, 穿过闭合曲面的电场强度仅与此闭合曲面内的电荷有关. 于是, 有

$$
\oint \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} = \frac {1}{\varepsilon_ {0}} \sum_ {i = 1} ^ {n} q _ {i} ^ {\mathrm{in}} \tag {5-16}
$$

式中 $\sum_{i=1}^{n} q_i^{\mathrm{in}}$ 是闭合曲面内所含电荷的代数和. 式(5-16)表明: 在真空静电场中, 穿过任意闭合曲面的电场强度通量等于该闭合曲面所包围的所有电荷的代数和除以 $\varepsilon_0$. 这就是真空中静电场的高斯定理. 在高斯定理中, 我们常把所选取的闭合曲面称为高斯面, 所以, 穿过任意高斯面的电场强度通量只与高斯面所包围的电荷系有关, 而与高斯面的形状无关, 也与电荷系的电荷分布情况无关.

应当指出,虽然高斯定理是在库仑定律的基础上得出的,但库仑定律是从电荷间的作用反映静电场的性质,而高斯定理则是从场和场源电荷间的关系反映静电场的性质.从场的研究方面来看,高斯定理比库仑定律更基本,应用范围更广泛.库仑定律只适用于静电场,而高斯定理不但适用于静电场,而且对变化的电场也是适用的,它是电磁场理论的基本方程之一.关于这一点,我们将在第八章电磁感应与电磁场中论述.

## 四、高斯定理应用举例

高斯定理的一个应用就是计算带电体周围电场的电场强度①.当所论及的电场是均匀的电场,或者电场的分布是对称的时,这就为我们选取合适的闭合曲面(即高斯面)提供了条件,从而使面积分变得简单易算.所以分析电场的对称性是取高斯面求电场强度的一个重要的问题.下面举几个例子,说明如何应用高斯定理来计算对称分布的电场的电场强度或电荷分布.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 高斯定理还有许多其他方面的应用,如在本书第六章第6-1节中将用高斯定理讨论静电平衡时导体的电荷分布和电场分布.</span></small>

例2

![](images/page_199_image_4.webp)

设有一半径为 $R$ ，均匀带电荷量为 $Q$ 的球面.求球面内部和外部任意点的电场强度

解 电荷 $Q$ 可近似认为均匀分布在半径为 $R$ 的球面上. 由于电荷分布是球对称的, 所以 $E$ 的分布也是球对称的. 因此, 如以半径 $r$ 作一球面, 则在同一球面上各点 $E$ 的大小相等, 且 $E$ 与球面上各处的面积元相垂直.

取点 P 在如图 5-21(a) 所示的球面内部, 以球心到点 P 的距离为  $r(<R)$ , 以 r 为半径作的球面——高斯面内没有电荷, 即  $\sum q=0$ . 由高斯定理式 (5-16) 可得

$$
\oint_ {S} \boldsymbol {E} \cdot \mathrm{d} S = E \cdot 4 \pi r ^ {2} = 0
$$

有 $E = 0$ $(r < R)$ (1)

上式表明,均匀带电球面内部的电场强度为零.

如图 5-21(b) 所示, 因为电荷 Q 均匀分布在半径为 R 的球面上, 所以, 以球心到球面外部点 P 的距离 r (>R) 为半径作一球面. 此球面上的电场强度 E 的分布是对称分布, 故可取此球面为高斯面, 它所包围的电荷为 Q. 由高斯定理可得

$$
\oint_ {S} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} = \boldsymbol {E} \cdot 4 \pi r ^ {2} = \frac {Q}{\varepsilon_ {0}}
$$

于是点 P 的电场强度为

$$
E = \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q}{r ^ {2}} \quad (r > R) \tag {2}
$$

上式表明,均匀带电球面在其外部的电场强度,与等量电荷全部集中在球心时的电场强度相同.

![](images/page_199_image_16.webp)

图5-21

由式(1)和式(2)可作图5-21(c)所示的E-r曲线.从曲线上可以看出,球面内 $(r<R)$ 的E为零,球面外 $(r>R)$ 的E与 $r^{2}$ 成反比,球面处 $(r=R)$ 的电场强度有跃变.

## 例3

![](images/page_200_image_4.webp)

设有一无限长①均匀带电直线,单位长度上的电荷(即电荷线密度)为  $\lambda$ .求距离该直线为 r 处某点的电场强度.

解 由于带电直线无限长,且电荷分布是均匀的,所以其电场的 E 沿垂直于该直线的径矢方向,而且在距直线等距离处各点的 E 的大小相等.这就是说,无限长均匀带电直线的电场是轴对称的.如图 5-22 所示,直线沿 z 轴放置;点 P 在 xy 平面上,距 z 轴为 r.我们取以 z 轴为轴线的正圆柱面为高斯面,它的高度为 h,底面半径为 r.由于 E 与上、下底面的法线垂直,所以通过圆柱两个底面的电场强度通量为零,而通过圆柱侧面的电场强度通量为  $E \cdot 2\pi rh$ .又,此高斯面所包围的电荷为  $\lambda h$ .所以,根据高斯定理有

![](images/page_200_image_7.webp)

<details>
<summary>text_image</summary>

z
+
+
e_n
r
Σq=λh
h
O
P
y
x
E
</details>

图5-22

$$
E \cdot 2 \pi r h = \frac {\lambda h}{\varepsilon_ {0}}
$$

由此可得

$$
E = \frac {\lambda}{2 \pi \varepsilon_ {0} r}
$$

即无限长均匀带电直线外一点的电场强度,与该点到带电直线的垂直距离 r 成反比,与电荷线密度  $\lambda$  成正比.

## 例4

![](images/page_200_image_14.webp)

设有一无限大的均匀带电平面,单位面积上所带的电荷(即电荷面密度)为  $\sigma$ . 求距离该平面为 r 处某点的电场强度.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 实际上并不存在数学意义上的“无限长”直线、“无限大”平面。但是，如果在一长为 $l$ 的直线中部或在某平面中部附近有一点 $P$，点 $P$ 到直线（或平面）的垂直距离 $r$ 远小于线长（或平面的线度），即 $l \gg r$，那么从点 $P$ 来看，直线的两端似乎都向无限远处延伸，平面也看不到边。在这种情况下，直线可看作是“无限长”的，平面可看作是“无限大”的。因此所谓“无限长”直线或“无限大”平面都是抽象的物理模型，只有当场点很接近带电直线（或平面）时，才能把直线（或平面）当成是“无限长”直线（或“无限大”平面）来处理。</span></small>

解 本题曾在第5-3节例2中,用电场强度叠加原理进行过计算.现在用高斯定理再计算此题,就能体会到对具有对称性的电场,用高斯定理计算电场强度要方便多了.由于均匀带电平面是无限大的,带电平面两侧附近的电场具有对称性,所以平面两侧的电场强度垂直于该平面(图5-23).取如图所示的高斯面,此高斯面是个圆柱面,它穿过带电平面,且对带电平面是对称的.其侧面的法线与电场强度垂直,所以,通过侧面的电场强度通量为零.而底面的法线与电场强度平行,且底面上电场强度大小相等,所以通过两底面的电场强度通量各为 $ES$,此处 $S$ 是底面的面积.已知带电平面的电荷面密度为 $\sigma$,根据高斯定理可有

$$
2 E S = \frac {\sigma S}{\varepsilon_ {0}}
$$

得 $E = \frac{\sigma}{2\varepsilon_0}$ (1)

上式表明,无限大均匀带电平面的 E 与场点到平面的距离无关,而且 E 的方向与带电平面垂直.无限大带电平面两侧的电场为均匀电场.

利用上述结果,可求得两带等量异号电荷的无限大平行平面之间的电场强度.设两无限大平行平面 A 和 B 的电荷面密度分别为  $+\sigma$  和  $-\sigma$ . 它们所建立的电场强度分别为  $E_{A}$  和  $E_{B}$ , 大小均为  $\sigma/2\varepsilon_{0}$ ; 而它们的方向, 在两个平面之间是相同的, 在两平面之外则相反, 如图 5-23(b) 所示. 由电场强度叠加原理可得两无限大均匀带电平面之外的电场强度 E=0; 而两带电平面之间的电场强度 E 的大小为

$$
E = \frac {\sigma}{\varepsilon_ {0}} \tag {2}
$$

E 的方向由带正电的平面指向带负电的平面. 由上述结果可以看出, 两无限大均匀带电平面之间的电场是均匀电场.

![](images/page_201_image_9.webp)

<details>
<summary>text_image</summary>

E
S
</details>

(a)

![](images/page_201_image_11.webp)

<details>
<summary>text_image</summary>

+σ
-σ
EA
EA
EB
EB
A → B
E
</details>

(b)

![](images/page_201_image_13.webp)

<details>
<summary>text_image</summary>

+σ
E
E=0
E=0
A
B
</details>

(c)

图 5-23

## 例5

地球大气中电场强度的大小随高度的增加而减小.若在地面上方 $h_1 = 200\mathrm{m}$ 处， $E_{1} =$ $100\mathrm{N}\cdot \mathrm{C}^{-1}$ ，在 $h_2 = 300\mathrm{m}$ 处， $E_{2} = 50\mathrm{N}\cdot \mathrm{C}^{-1},E$ 的方向均垂直指向地面.试估算在此范围内地球大气中的平均电荷体密度.

解 设地球半径为 $R$，分别取半径为 $R + h_1$ 和 $R + h_2$ 的球形高斯面。若两高斯面包围的总电荷分别为 $Q_1$ 和 $Q_2$，则对两高斯面分别运用高斯定理，有

$$
- E _ {1} 4 \pi (R + h _ {1}) ^ {2} = \frac {Q _ {1}}{\varepsilon_ {0}} \tag {1}
$$

$$
- E _ {2} 4 \pi (R + h _ {2}) ^ {2} = \frac {Q _ {2}}{\varepsilon_ {0}} \tag {2}
$$

(1)、(2)两式相减,考虑到 $R\gg h_{1},R\gg h_{2}$ ,有

$$
- 4 \pi R ^ {2} (E _ {2} - E _ {1}) = \frac {Q _ {2} - Q _ {1}}{\varepsilon_ {0}} \approx \frac {\overline {{\rho}} \cdot 4 \pi R ^ {2} (h _ {2} - h _ {1})}{\varepsilon_ {0}}
$$

所以

$$
\bar {\rho} = \varepsilon_ {0} \frac {E _ {1} - E _ {2}}{h _ {2} - h _ {1}} = 8. 8 5 \times 1 0 ^ {- 1 2} \times \frac {1 0 0 - 5 0}{3 0 0 - 2 0 0} \mathrm{C} \cdot \mathrm{m} ^ {- 3} = 4. 4 3 \times 1 0 ^ {- 1 2} \mathrm{C} \cdot \mathrm{m} ^ {- 3}
$$

$\bar{\rho}>0$ , 表明大气带正电荷.

从上面所举的几个例子以及其他类似的问题可以看出,在应用高斯定理求电场强度时,高斯面上的电场分布必须具有对称性.只有在这种情况下,才能用式(5-16)形式的高斯定理较简便地求得电场强度.

## \*5-4 密立根测定电子电荷的实验

在历史上,电子的电荷最早是美国物理学家密立根(R.A.Millikan,1868—1953)领导的小组于1907—1913年从实验中测得的.为此,他于1923年获诺贝尔物理学奖.这个实验要观察

均匀电场中带电油滴的运动,实验装置如图5-24所示.油滴从喷雾器喷出,并通过平板顶上的一个小孔落到两个水平放置的平行平板之间的空间.由于喷嘴处的摩擦作用,或由于油滴受到X射线、γ射线等的作用,都会使得一些油滴带电.设一油滴带的电荷为-q,如果两板间没有电场,则油滴将在重力作用下下落.在下落过程中,油滴速度逐渐增加,此时它除受到向下的重力作用外,还要受到两板间的流体(即空气)对它的黏性力作用,黏性力方向是竖直向上的,因此油滴将很快地达到以恒定的速度(即终极速度) $v_{1}$ 下落.终极速度 $v_{1}$ 依赖于油滴的尺寸、油质和流体的性质等因素.如以P代表油滴所受的重力,

![](images/page_202_image_16.webp)

<details>
<summary>natural_image</summary>

Portrait of a man in formal attire (no visible text or symbols)
</details>

密立根

![](images/page_203_image_2.webp)

<details>
<summary>natural_image</summary>

Black-and-white photo of a portable scientific instrument case with open lid and control panel (no visible text or symbols)
</details>

MOD-5B 型密立根
油滴仪

![](images/page_203_image_4.webp)

<details>
<summary>text_image</summary>

喷雾器
油滴
电池
E
油滴
显微镜
</details>

图 5-24 测定电子电荷的密立根油滴实验装置示意图

$F_{f}$  代表油滴在空气中所受的黏性力, 当没有外电场作用, 且油滴达到终极速度时, 有

$$
P + F _ {\mathrm{f}} = 0
$$

式中 $F_{\mathrm{f}} = 6\pi \eta rv_{1}, r$ 为油滴的半径，$\eta$ 为气体的黏度。如以 $m$ 代表油滴的质量，于是有

$$
v _ {1} = \frac {m g}{6 \pi \eta r} \tag {5-17}
$$

油滴的质量 $m$ 很小, 不能从实验直接测得, 但是油滴的终极速度 $v_{1}$ 和半径 $r$ 可由显微镜观察测得, $\eta$ 是已知的, 所以由式(5-17)可算出油滴的质量.

当两板加以如图所示的给定电压时,两板间就存在电场强度大小为 E、方向竖直向下的静电场.这时带电的油滴又要受到  $F_{e} = -qE$  的电场力作用.在这种情况下,油滴将受到重力 P、黏性力  $F_{f}$  和电场力  $F_{e}$  三个力的作用.改变两板间的电压,即改变两板间的 E,可使油滴达到新的终极速度  $v_{2}$ .此时,作用在油滴上的合力又为零了,有

$$
P + F _ {\mathrm{f}} + F _ {\mathrm{e}} = 0
$$

即 $mg - 6\pi \eta rv_{2} - qE = 0$

于是有 $v_{2} = \frac{-qE + mg}{6\pi\eta r}$ (5-18)

从式(5-17)和式(5-18)中消去 $mg$ ，可求得油滴所带的电荷为

$$
q = \frac {6 \pi \eta r (v _ {1} - v _ {2})}{E} \tag {5-19}
$$

由于 $r, v_1, v_2$ 和 $E$ 均可由实验测定，而 $\eta$ 是已知的，故可由上式求出油滴所带的电荷.

应当指出,各个油滴所带电荷的符号和多少是很不相同的,所以,在实验过程中,必须改变加在两平行板间的电压,才能选出某个欲测的油滴来.量度具有不同电荷的油滴的终极速度 $v_{1}$ 和 $v_{2}$ 以及相应的电场强度,就可以算出油滴可能具有的电荷了.在1907年到1913年期间,密立根及其合作者经过长时期的实验研究,得出了所测电荷q是电子电荷的绝对值 $e=1.602\times10^{-19}C$ 的整数倍的结论,即

$$
q = n e, \quad n = 1, 2, 3, \dots
$$

在这以后,人们还做了很多其他实验,都得出了与密立根实验相同的结果.因此,可以认为在自然界中所观察到的电荷均为电子电荷的绝对值e的整数倍.这也是自然界中一条基本的定律,它表明电荷是量子化的.直到现在,还没有找到足够的实验证据来否定这条定律.①

最后讲述一些有关油滴实验的事.密立根在实验早期是用水滴进行测量的,因水滴易于蒸发,实验结果很不稳定.1913年密立根的博士生哈维·弗雷彻(Harvey Fletcher)用油滴替代水滴,并改进了实验设备.他们一起进行实验得出较水滴要稳定得多的结果.论文以密立根署名发表,后来弗雷彻以博士论文单独具名发表.

中国学者李耀邦(1884—1940)在芝加哥大学跟随密立根从事电荷的测定工作.1914年，他用紫胶替代油滴，测得的e平均值较之油滴实验结果要精确得多.他并于1914年以《以密立根方法利用固体球测定e值》为题发表了他的博士论文，刊登在《物理评论》上.

## 5-5 静电场的环路定理 电势能

在牛顿力学中,我们曾论证了保守力——万有引力和弹性力对质点做功只与起始和终了位置有关,而与路径无关这一重要特性,并由此而引入相应的势能概念.那么静电场力——库仑力的情况怎样呢?是否也具有保守力做功的特性而可引入电势能的概念?

## 一、静电场力所做的功

如图 5-25 所示, 一正点电荷 q 固定于原点 O, 试验电荷  $q_{0}$  在 q 的电场中由点 A 沿任意路径 ACB 到达点 B. 在路径上的点 C 处取位移元 dl, 从原点 O 到点 C 的位矢为 r. 电场力对  $q_{0}$  做的元功为

$$
\mathrm{d} W = q _ {0} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l}
$$

已知点电荷的电场强度为

$$
E = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{r ^ {2}} e _ {r}
$$

![](images/page_204_image_12.webp)

<details>
<summary>text_image</summary>

B
dr
dl
E
θ
C
r
O
q
er
rA
A
</details>

图5-25 非匀强电场中电场力所做的功

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 在粒子物理学的研究中,从现有的理论认识上提出了一种叫做夸克(quark)的粒子,它的电荷可为2e/3或e/3.虽然可以通过实验手段观察到夸克的存在和它的一些行为,但自由状态下的夸克至今尚未在实验中被观测到.</span></small>

式中  $e_{r}$  为沿位矢的单位矢量,于是元功可写为

$$
\mathrm{d} W = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q q _ {0}}{r ^ {2}} e _ {r} \cdot \mathrm{d} l
$$

从图 5-25 可以看出, $e_{r}\cdot dl=dl\cos\theta=dr$ , 式中  $\theta$  是 E 与 dl 之间的夹角. 所以上式可写成

$$
\mathrm{d} W = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q q _ {0}}{r ^ {2}} \mathrm{d} r
$$

于是,在试验电荷  $q_{0}$  从点 A 移至点 B 的过程中,电场力所做的功为

$$
W = \int \mathrm{d} W = \frac {q q _ {0}}{4 \pi \varepsilon_ {0}} \int_ {r _ {A}} ^ {r _ {B}} \frac {\mathrm{d} r}{r ^ {2}} = \frac {q q _ {0}}{4 \pi \varepsilon_ {0}} \left(\frac {1}{r _ {A}} - \frac {1}{r _ {B}}\right) \tag {5-20}
$$

式中  $r_{A}$  和  $r_{B}$  分别为试验电荷移动时的起点和终点距点电荷 q 的距离. 上式表明, 在点电荷 q 的非匀强电场中, 电场力对试验电荷  $q_{0}$  所做的功, 只与其移动时的起始和终了位置有关, 而与所经历的路径无关.

任意带电体都可看成由许多点电荷组成的点电荷系.由电场强度叠加原理已知,点电荷系的电场强度E为各点电荷电场强度的叠加,即 $E=E_{1}+E_{2}+\cdots$ ,因此任意点电荷系的电场力对试验电荷 $q_{0}$ 所做的功,等于组成此点电荷系的各点电荷的电场力所做功的代数和,即

$$
W = q _ {0} \int_ {l} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = q _ {0} \int_ {l} \boldsymbol {E} _ {1} \cdot \mathrm{d} \boldsymbol {l} + q _ {0} \int_ {l} \boldsymbol {E} _ {2} \cdot \mathrm{d} \boldsymbol {l} + \dots
$$

上式中每一项都与路径无关,所以它们的代数和也必然与路径无关.由此得出如下结论:一试验电荷 $q_{0}$ 在静电场中从一点沿任意路径运动到另一点时,静电场力对它所做的功,仅与试验电荷 $q_{0}$ 及路径的起点和终点位置有关,而与该路径的形状无关.

## 二、静电场的环路定理

在静电场中,若将试验电荷  $q_{0}$  沿闭合路径移动一周,电场力做的功可表示为

$$
W = \oint_ {l} q _ {0} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = q _ {0} \oint_ {l} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l}
$$

由电场力做功与路径无关,只与起始和终了位置有关这一性质出发,下面即将证明:将试验电荷沿闭合路径移动一周,电场力的功为零,即

$$
q _ {0} \oint_ {l} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = 0 \tag {5-21}
$$

如图 5-26 所示, 设试验电荷  $q_{0}$  在静电场中运动, 经历的闭合路径为 ABCDA, 电场力的功为

$$
W = q _ {0} \oint_ {l} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = q _ {0} \int_ {A B C} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} + q _ {0} \int_ {C D A} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} \tag {5-22}
$$

由于 $\int_{CDA}E\cdot \mathrm{d}l = -\int_{ADC}E\cdot \mathrm{d}l$

而且电场力做功与路径无关,即

$$
q _ {0} \int_ {A D C} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = q _ {0} \int_ {A B C} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l}
$$

这样,把它们代入式(5-22)得

$$
q _ {0} \oint_ {l} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = q _ {0} \int_ {A B C} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} - q _ {0} \int_ {A D C} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = 0
$$

此结果即式(5-21).

在式(5-21)中,由于试验电荷  $q_{0}$  不为零,故式(5-21)成立的条件必须为

![](images/page_206_image_11.webp)

<details>
<summary>text_image</summary>

A
B
C
D
E
</details>

图5-26 $q_{0}$ 沿闭合路径移动一周电场力做功为零

$$
\oint_ {l} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = 0 \tag {5-23}
$$

上式表明,在静电场中,电场强度 E 沿任意闭合路径的线积分为零.E 沿任意闭合路径的线积分又叫做 E 的环流,故上式也表明,在静电场中电场强度 E 的环流为零,这叫做静电场的环路定理.它与高斯定理一样,也是表述静电场性质的一个重要定理.

至此,我们明白了静电场力与万有引力、弹性力一样,也都是保守力;静电场也是保守场.

## 三、电势能

在力学中,由于重力、弹性力这一类保守力做功具有与路径无关的特点,我们曾引进重力势能和弹性势能.从上面的讨论中我们知道,静电场力也是保守力,它对试验电荷所做的功也具有与路径无关的特性,因此电荷在静电场中的一定位置上具有一定的电势能,这个电势能是属于电荷-电场系统的.这样静电场力对电荷所做的功就等于电荷电势能的改变量.如果以 $E_{pA}$ ①和 $E_{pB}$ 分别表示试验电荷  $q_{0}$  在电场中点 A 和点 B 处的电势能, 则试验电荷从 A 移动到 B, 静电场力对它做的功为

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 按照国家标准《量和单位》的规定,电势能的符号用  $E_{p}$  表示,电场强度用符号 E 表示,请读者注意区别.</span></small>

$$
W _ {A B} = E _ {\mathrm{p} A} - E _ {\mathrm{p} B} = - \left(E _ {\mathrm{p} B} - E _ {\mathrm{p} A}\right)
$$

或 $q_{0}\int_{AB}E\cdot \mathrm{d}l = E_{\mathrm{p}A} - E_{\mathrm{p}B} = -(E_{\mathrm{p}B} - E_{\mathrm{p}A})$ (5-24)

电势能也和重力势能一样,是一个相对的量.因此,要决定电荷在电场中某一点电势能的值,也必须先选择一个电势能参考点,并设电荷在该点的电势能为零.这个参考点的选择是任意的,处理问题时怎样方便就怎样选取.在式(5-24)中,若选 $q_{0}$ 在点B处的电势能为零,即 $E_{pB}=0$ ,则有

$$
E _ {\mathrm{pA}} = q _ {0} \int_ {A B} E \cdot \mathrm{d} l \quad (E _ {\mathrm{pB}} = 0) \tag {5-25}
$$

这表明,试验电荷  $q_{0}$  在电场中某点处的电势能,就等于把它从该点移到零电势能处静电场力所做的功.

在国际单位制中,电势能的单位名称是焦耳,符号为 J.

## 5-6 电势

## 一、电势

电势是描述静电场性质的另一个重要物理量.在式(5-24)中,如取

$$
V _ {A} = E _ {\mathrm{p} A} / q _ {0}, \quad V _ {B} = E _ {\mathrm{p} B} / q _ {0}
$$

$V_{A}$  和  $V_{B}$  分别称为点 A 和点 B 的电势,那么式(5-24)可写成

$$
V _ {A} = \int_ {A B} E \cdot \mathrm{d} l + V _ {B} \tag {5-26}
$$

从上式可以看出,要确定点 A 的电势,不仅要知道将单位正试验电荷从点 A 移至点 B 时电场力所做的功,而且还要知道点 B 的电势.所以点 B 的电势  $V_{B}$  常叫做参考电势.原则上参考电势  $V_{B}$  可取任意值.但是为方便起见,对电荷分布在有限空间的情况来说,点 B 通常取在无限远处,并令无限远处的电势能和电势为零,即  $E_{pB}=0, V_{B}=0$ .于是,电场中点 A 的电势为

$$
V _ {A} = \int_ {A \infty} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} \tag {5-27}
$$

上式表明,电场中某一点 A 的电势  $V_{A}$ , 在数值上等于把单位正试验电荷从点 A 移到无限远处时, 静电场力所做的功. 上式亦可写成

$$
V _ {A} = - \int_ {\infty A} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l}
$$

这样,电场中某一点 A 的电势,在数值上也等于把单位正试验电荷从无限远处移到点 A 时,静电场力所做功的负值.

电势是标量.在国际单位制中,电势的单位名称是伏特,简称伏,符号为 V①.
电场中点 A 和点 B 两点间的电势差用符号  $U_{AB}$  表示.则式(5-26)可写成

$$
U _ {A B} = V _ {A} - V _ {B} = - (V _ {B} - V _ {A}) = \int_ {A B} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} \tag {5-28}
$$

这就是说,静电场中 A、B 两点的电势差  $U_{AB}$ , 在数值上等于把单位正试验电荷从点 A 移到点 B 时, 静电场力做的功. 因此, 如果知道了 A、B 两点间的电势差  $U_{AB}$ , 就可以很方便地求得把电荷 q 从点 A 移到点 B 时, 静电场力所做的功  $W_{AB}$ . 即

$$
W _ {A B} = q \int_ {A B} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = q U _ {A B} = q (V _ {A} - V _ {B}) = - q (V _ {B} - V _ {A}) \tag {5-29}
$$

表 5-1 显示生物电的常见电势差只有  $10^{-3}$  V 的量级, 医学上心电图测量的基本原理就是, 通过测量心脏活动引起的人体体表不同部位的微小电势差随时间的变化情况, 来检查心脏功能有无异常.

表 5-1 几种常见的电势差

| 生物电 | $10^{-3}$ V |
| --- | --- |
| 普通干电池 | 1.5 V |
| 汽车电源 | 12 V |
| 家用电源 | 110 或 220 V |
| 特高压交流输电 | 已达 $1.0 \times 10^{6}$ V |
| 特高压直流输电 | 已达 $1.1 \times 10^{6}$ V |
| 闪电 | $10^{8} \sim 10^{9}$ V |

![](images/page_208_image_11.webp)

<details>
<summary>natural_image</summary>

Medical imaging device with exposed tissue and cables, no visible text or symbols
</details>

心电图测量仪

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 伏特这个单位名称, 是为纪念意大利物理学家伏打(A. Volta, 1745—1827)而命名的. 他对电流的早期研究作出了重要贡献, 率先提出了电的接触学说, 发现了由两种不同的第一类导体(金属)和第二类导体(电解液)构成的最初电源, 并由此发明伏打电堆和伏打电池, 成功地实现了将化学能转化为电能. 他的发明成为后一段时期内获得稳定电流的唯一手段, 为后来的一些关键性实验(如奥斯特电流磁效应实验和法拉第电磁感应实验等)提供了必需的电源.</span></small>

顺便指出,在原子物理、核物理中,电子、质子等粒子的能量常以电子伏(符号为eV)为单位,1 eV表示电子通过1 V电势差时所获得的能量.eV与J间的关系为

$$
1 \mathrm{eV} = 1. 6 0 2 \times 1 0 ^ {- 1 9} \mathrm{J}
$$

在实用中,常取大地的电势为零.这样,任何导体接地后,就认为它的电势也为零.如某点相对于大地的电势差为380 V,那么该点的电势就为380 V.在电子仪器中,常取机壳或公共地线的电势为零,各点的电势值就等于它们与公共地线(或机壳)之间的电势差;只要测出这些电势差的数值,就可判定仪器工作是否正常.

我国于 2008 年投入运行的长治—荆门 1 000 kV 交流输电系统,仍是目前世界上电压等级最高的交流输电系统.

![](images/page_209_image_6.webp)

<details>
<summary>natural_image</summary>

Exterior view of a high-voltage substation with transmission towers and electrical lines (no visible text or signage)
</details>

特高压交流输电

![](images/page_209_image_8.webp)

<details>
<summary>natural_image</summary>

Aerial black-and-white photo of a mountainous landscape with power transmission towers and a central building (no visible text or symbols)
</details>

特高压直流输电

2018年,我国自主设计建设的世界首个±1 100 kV特高压直流输电工程淮东—皖南特高压输电工程启用送电.它是目前世界上电压等级最高、输送距离最远的直流输电系统.

## 二、点电荷电场的电势

设在点电荷 $q$ 的电场中，点 $A$ 距点电荷 $q$ 的距离为 $r$. 由式(5-27)和式(5-3)可得点 $A$ 的电势为

$$
V = \int_ {r} ^ {\infty} E \cdot \mathrm{d} l = \frac {q}{4 \pi \varepsilon_ {0}} \frac {1}{r} \tag {5-30}
$$

上式表明, 当 q>0 时, 电场中各点的电势都是正值, 随 r 的增加而减小; 但当 q<0 时, 电场中各点的电势则都是负值, 而在无限远处的电势虽为零, 但电势却最高.

## 三、电势的叠加原理

如图 5-27 所示, 真空中有一点电荷系, 各电荷分别为  $q_{1}, q_{2}, \cdots, q_{i}, \cdots, q_{n}$ , 其中有的是正电荷, 有的是负电荷. 这个点电荷系所激发的电场中某点的电势如何计算呢?

从电场强度叠加原理我们知道,点电荷系的电场中某点的电场强度 E,等于各个点电荷单独存在时在该点建立的电场强度的矢量和,即

$$
\boldsymbol {E} = \boldsymbol {E} _ {1} + \boldsymbol {E} _ {2} + \dots + \boldsymbol {E} _ {i} + \dots + \boldsymbol {E} _ {n}
$$

于是,根据电势的定义式(5-27),可得点电荷系电场中点A的电势为

$$
\begin{array}{l} V _ {A} = \int_ {A \infty} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} \\ = \int_ {A \infty} \boldsymbol {E} _ {1} \cdot \mathrm{d} \boldsymbol {l} + \int_ {A \infty} \boldsymbol {E} _ {2} \cdot \mathrm{d} \boldsymbol {l} + \dots + \int_ {A \infty} \boldsymbol {E} _ {n} \cdot \mathrm{d} \boldsymbol {l} \\ = V _ {1} + V _ {2} + \dots + V _ {n} \\ \end{array}
$$

式中  $V_{1}, V_{2}, \cdots, V_{n}$  分别为点电荷  $q_{1}, q_{2}, \cdots, q_{n}$  独立激发的电场中点 A 的电势. 由点电荷电势的计算式(5-30)，上式可写成

$$
V _ {A} = \sum_ {i = 1} ^ {n} \frac {1}{4 \pi \varepsilon_ {0}} \frac {q _ {i}}{r _ {i}} \tag {5-31}
$$

上式表明,点电荷系所激发的电场中某点的电势,等于各点电荷单独存在时在该点建立的电势的代数和.这一结论叫做静电场的电势叠加原理.

若一带电体上的电荷是连续分布的,则可把它分成如图 5-28 所示的无限多个电荷元,电荷元 dq 在电场中点 A 的电势为

![](images/page_210_image_12.webp)

<details>
<summary>text_image</summary>

+q₁
r₁
E₂
A
E₁
r₂
-q₂
rn
+qₙ
En
</details>

图 5-27 电势叠加原理用图

![](images/page_210_image_14.webp)

<details>
<summary>text_image</summary>

dq
r
A
</details>

图 5-28 电荷连续分布带电体的电势

$$
\mathrm{d} V = \frac {1}{4 \pi \varepsilon_ {0}} \frac {\mathrm{d} q}{r}
$$

而该点的电势则为这些电荷元电势的叠加,即

$$
V = \frac {1}{4 \pi \varepsilon_ {0}} \int \frac {\mathrm{d} q}{r} \tag {5-32}
$$

在真空中,当电荷系的电荷分布已知时,计算电势的方法有两种.

(1) 利用式(5-26)

$$
V _ {A} = \int_ {A B} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} + V _ {B}
$$

计算点 $A$ 的电势. 但应注意参考点 $B$ 的电势的选取, 只有电荷分布在有限空间里, 才能选点 $B$ 在无限远处, 且其电势为零 $(V_{\infty} = 0)$; 还应注意, 在积分路径上 $\pmb{E}$ 的函数表达式必须是知道的.

(2) 利用式 $(5-32)$ 所表达的点电荷电势的叠加原理计算, 即

$$
V = \frac {1}{4 \pi \varepsilon_ {0}} \int \frac {\mathrm{d} q}{r}
$$

下面举几个用上述两种方法计算电势的例子,供大家分析比较.

## 例1

在玻尔的氢原子模型中①,处于最低能量状态的电子位于以原子核(一个质子)为中心的半径为 $0.529\times10^{-10}$ m 的圆轨道上.求质子在该轨道处产生的电势和电子在此轨道上的电势能.

解 电子在圆轨道上各点与核的距离  $r=0.529\times10^{-10}$  m, 因此, 质子在该处产生的电势为

$$
\begin{array}{l} V = \frac {e}{4 \pi \varepsilon_ {0} r} = \frac {1 . 6 0 \times 1 0 ^ {- 1 9}}{4 \times 3 . 1 4 \times 8 . 8 5 \times 1 0 ^ {- 1 2} \times 0 . 5 2 9 \times 1 0 ^ {- 1 0}} \mathrm{V} \\ = 2 7. 2 \mathrm{V} \\ \end{array}
$$

电子在该轨道上的电势能为

$$
\begin{array}{l} E _ {\mathrm{p}} = (- e) V = - 2 7. 2 \mathrm{eV} \\ = - 1. 6 0 \times 1 0 ^ {- 1 9} \times 2 7. 2 \mathrm{J} = - 4. 3 5 \times 1 0 ^ {- 1 8} \mathrm{J} \\ \end{array}
$$

在讨论电子等微观粒子时,常用电子伏(eV)作为能量单位。

## 例2

如图 5-29 所示, 正电荷 q 均匀地分布在半径为 R 的细圆环上, 环心在点 O. 试计算在环的轴线上坐标为 x 处点 P 的电势.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 参见本书下册第十五章第15-4节.</span></small>

![](images/page_212_image_2.webp)

<details>
<summary>text_image</summary>

dl
R
O
r
x
P
x
</details>

(a).

![](images/page_212_chart_4.webp)

<details>
<summary>contour</summary>

| Function | Formula |
| --- | --- |
| Left curve | \(4\pi\varepsilon_{0}R\) |
| Right curve | \(1/4\pi\varepsilon_{0} \frac{q}{(x^{2}+R^{2})^{1/2}}\) |
</details>

(b)

图5-29

解 设圆环在如图 5-29(a) 所示的 yz 平面上, 坐标原点与环心 O 相重合. 在圆环上取一线元 dl, 其电荷线密度为  $\lambda$ , 故电荷元  $dq = \lambda dl = \frac{q}{2\pi R} dl$ . 把它代入式 (5-32), 有

$$
V _ {P} = \frac {1}{4 \pi \varepsilon_ {0}} \int_ {l} \frac {q}{2 \pi R} \frac {1}{r} \mathrm{d} l = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{r} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{\sqrt {x ^ {2} + R ^ {2}}} \tag {1}
$$

图 5-29(b) 给出了 x 轴上的电势 V 随坐标 x 而变化的曲线.

利用上述结果,容易计算出通过一均匀带电圆平面中心且垂直圆平面的轴线上任意点的电势.

如图 5-30 所示, 圆平面的半径为 R, 其中心与坐标原点 O 相重合, 点 P 距原点为 x. 圆

平面的电荷面密度为  $\sigma = Q / \pi R^{2}$ . 把它分成许多个小圆环, 图中画出了一个半径为 r、宽为 dr 的小圆环, 该圆环的电荷为  $dq = \sigma 2\pi r dr$ .

利用本例式(1)的结果,可得带电圆平面在点P的电势为

$$
\begin{array}{l} V = \frac {1}{4 \pi \varepsilon_ {0}} \int_ {0} ^ {R} \frac {\sigma 2 \pi r \mathrm{d} r}{\sqrt {x ^ {2} + r ^ {2}}} = \frac {\sigma}{2 \varepsilon_ {0}} \int_ {0} ^ {R} \frac {r \mathrm{d} r}{\sqrt {x ^ {2} + r ^ {2}}} \\ = \frac {\sigma}{2 \varepsilon_ {0}} (\sqrt {x ^ {2} + R ^ {2}} - x) \tag {2} \\ \end{array}
$$

![](images/page_212_image_15.webp)

<details>
<summary>text_image</summary>

√r²+x²
O
x
P
x
</details>

图 5-30

显然，当 $x > R$ 时，$\sqrt{x^2 + R^2} \approx x + \frac{R^2}{2x}$. 由式(2)，有

$$
V \approx \frac {\sigma}{2 \varepsilon_ {0}} \frac {R ^ {2}}{2 x} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {\sigma \pi R ^ {2}}{x} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q}{x} \quad (x > > R)
$$

式中  $Q=\sigma\pi R^{2}$  为圆平面所带的电荷.由这个结果可以看出,场点 P 距场源很远时,也可以把带电圆平面视为点电荷.

例3

![](images/page_213_image_3.webp)

在真空中,有一电荷为 $Q$, 半径为 $R$ 的均匀带电球面. 试求: (1) 球面外任意两点间的电势差; (2) 球面内任意两点间的电势差; (3) 球面外任意点的电势; (4) 球面内任意点的电势.

解（1）从第5-3节的例2，已知均匀带电球面外任意点的电场强度为

$$
E = \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q}{r ^ {2}} e _ {r} \tag {1}
$$

$e_{r}$ 为沿径矢的单位矢量.若在如图5-31(a)所示的径向取 $A,B$ 两点，它们与球心的距离分别为 $r_A$ 和 $r_B$ ，那么，由式(5-28)可得 $A,B$ 两点之间的电势差为

$$
V _ {A} - V _ {B} = \int_ {r _ {A}} ^ {r _ {B}} E \cdot \mathrm{d} r
$$

从图 5-31(a) 中可见  $dr = dr e_{r}$ ，把式(1)代入上式，积分后得

$$
V _ {A} - V _ {B} = \frac {Q}{4 \pi \varepsilon_ {0}} \int_ {r _ {A}} ^ {r _ {B}} \frac {\mathrm{d} r}{r ^ {2}} e _ {r} \cdot e _ {r} = \frac {Q}{4 \pi \varepsilon_ {0}} \int_ {r _ {A}} ^ {r _ {B}} \frac {\mathrm{d} r}{r ^ {2}} = \frac {Q}{4 \pi \varepsilon_ {0}} \left(\frac {1}{r _ {A}} - \frac {1}{r _ {B}}\right) \tag {2}
$$

![](images/page_213_image_11.webp)

<details>
<summary>text_image</summary>

R
O
e_r
r_A
A
dr
B
r
r
r_B
</details>

(a)

![](images/page_213_image_13.webp)

<details>
<summary>text_image</summary>

O A dr B
R
r
</details>

(b)

图5-31

上式表明,均匀带电球面外两点的电势差,与球面上电荷全部集中于球心时该两点的电势差是一样的.

(2) 从第 5-3 节的例 2, 已知均匀带电球面内部任意点的电场强度为

$$
\boldsymbol {E} = 0 \tag {3}
$$

故由式(5-28)可得如图5-31(b)所示的球面内 $A, B$ 两点间的电势差为

$$
V _ {A} - V _ {B} = \int_ {r _ {A}} ^ {r _ {B}} E \cdot \mathrm{d} r = 0 \tag {4}
$$

这表明,球面内各处的电势均相等,球面为一等势体.至于这个等电势的值,下面将要给出.

(3) 若取 $r_{B} \approx \infty$ 时, $V_{\infty} = 0$, 那么由式 (2) 可得, 均匀带电球面外任意点的电势为

$$
V (r) = \frac {Q}{4 \pi \varepsilon_ {0} r} \quad (r \geqslant R) \tag {5}
$$

上式表明,均匀带电球面外任意点的电势,与球面上电荷全部集中于球心时的电势是一样的.

(4) 由于带电球面为一等势体, 故球面内的电势应与球面上的电势相等. 球面上的电势为

$$
V (R) = \frac {Q}{4 \pi \varepsilon_ {0} R} \tag {6}
$$

这也就是球面内各处的电势.由式(5)和式(6)可得均匀带电球面内、外的电势分布曲线,如图5-32所示.

![](images/page_214_chart_6.webp)

<details>
<summary>line</summary>

| r | V |
| --- | --- |
| 0 | Constant |
| R | Constant |
| 2R | \(Q / (4\pi\varepsilon_{0}r)\) |
| 3R | \(Q / (4\pi\varepsilon_{0}r)\) |
</details>

图5-32

例4

![](images/page_214_image_9.webp)

“无限长”带电直导线的电势.在第5-3节的例3,我们曾用高斯定理计算了电荷线密度为 $\lambda$ 的“无限长”均匀带电直导线的电场强度.这里我们来计算该带电直导线的电势.

解 由第5-6节的式(5-26)

$$
V _ {A} = \int_ {A B} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} + V _ {B}
$$

要确定电场中点 $A$ 的电势, 必须要选定参考点 $B$ 的电势 $V_{B}$. 前面在计算电荷分布在有限空间 (如带电球面、电偶极子等) 的电势时, 曾选取“无限远”处作为电势为零的参考点, 这种选取也是符合实际的. 但是, 对“无限长”带电直导线所建立的电场, 其中任意点的电势是否仍能选取“无限远”处为零电势的参考点呢？显然这是不能允许的。因为，我们不能使带电直导线伸至“无限远”的同时，又把“无限远”处选定为电势为零的参考点，所以必须另选零电势的参考点。从原则上来说，除“无限远”处外，其他地方都可选。但就本题而言，可选取图5-33中点 $B$ 处的电势 $V_{B}$ 为零电势的参考点，即 $V_{B} = 0$ ，则点 $P$ 的电势为

$$
V _ {P} = \int_ {r} ^ {r _ {B}} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {r} \tag {1}
$$

由第 5-3 节的例 3 中已知，“无限长”均匀带电直导线的电场强度为

![](images/page_214_image_17.webp)

<details>
<summary>text_image</summary>

+λ
O B P
r
r_B
</details>

图5-33

$$
E = \frac {\lambda}{2 \pi \varepsilon_ {0} r} e _ {r}
$$

把它代入式(1)，可得选点 $B$ 为零电势的参考点时，点 $P$ 的电势为

$$
V _ {P} = \frac {\lambda}{2 \pi \varepsilon_ {0}} \int_ {r} ^ {r _ {B}} \frac {\mathrm{d} r}{r} = \frac {\lambda}{2 \pi \varepsilon_ {0}} \ln \frac {r _ {B}}{r} (V _ {B} = 0)
$$

# 5-7 电场强度与电势梯度

## 一、等势面

前面,我们曾用电场线来形象地描绘电场中电场强度的分布.这里,我们将用等势面来形象地描绘电场中电势的分布,并指出两者的联系.

电场中电势相等的点所构成的面, 叫做等势面. 当电荷 $q$ 沿等势面运动时, 电场力对电荷不做功, 即 $qE \cdot \mathrm{d}l = 0$. 由于 $q$、$E$ 和 $\mathrm{d}l$ 均不为零, 故上式成立的条件是: $E$ 必须与 $\mathrm{d}l$ 垂直, 即某点的电场强度与通过该点的等势面垂直.

前面曾用电场线的疏密程度来表示电场的强弱,这里我们也可以用等势面的疏密程度来表示电场的强弱.为此,对等势面的疏密作这样的规定:电场中任意两个相邻等势面之间的电势差都相等.根据这样的规定,图5-34示出了一些典型电场的等势面和电场线的图形.图中实线代表电场线,虚线代表等势面.从图可以看出,等势面愈密的地方,电场强度也愈大,这一点将在下面证明.

![](images/page_215_image_7.webp)

<details>
<summary>natural_image</summary>

Diagram showing radial arrows converging toward a central point, enclosed by concentric dashed circles (no text or labels)
</details>

(a)

![](images/page_215_image_9.webp)

<details>
<summary>natural_image</summary>

Pure diagram of parallel dashed lines with arrows, no text or symbols present
</details>

(b)

![](images/page_215_image_11.webp)

<details>
<summary>natural_image</summary>

Diagram of magnetic field lines around a current-carrying conductor, showing radial and tangential field directions (no text or labels)
</details>

(c)

图 5-34 电场线与等势面

虚线为等势面,实线为电场线

在实用中,由于电势差易于测量,因此常常是先测出电场中等电势的各点,并把这些点连起来,画出电场的等势面,再根据某点的电场强度与通过该点的等势面相垂直的特点而画出电场线,从而对电场有较全面的定性的直观了解.

## 二、电场强度与电势梯度

如图 5-35 所示, 设想在静电场中有两个靠得很近的等势面 I 和 II, 它们的

电势分别为 $V$ 和 $V + \Delta V$. 在两等势面上分别取点 $A$ 和点 $B$, 这两点非常靠近, 间距为 $\Delta l$, 因此, 它们之间的电场强度 $\pmb{E}$ 可以认为是不变的. 设 $\Delta l$ 与 $\pmb{E}$ 之间的夹角为 $\theta$, 则将单位正电荷由点 $A$ 移到点 $B$, 电场力所做的功由式(5-28)得

$$
- \Delta V = E \cdot \Delta l = E \Delta l \cos \theta \tag {5-33}
$$

而电场强度 E 在  $\Delta l$  上的分量为  $E \cos \theta = E_{l}$ ，所以有

$$
E _ {l} = - \frac {\Delta V}{\Delta l} \tag {5-34}
$$

式中  $\Delta V/\Delta l$  为电势沿  $\Delta l$  方向的单位长度上电势的变化率.

![](images/page_216_image_9.webp)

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

图5-35 $E$ 和 $V$ 的关系

从式(5-34)可以看出,等势面密集处的电场强度大,等势面稀疏处的电场强度小.因此从等势面的分布可以定性地看出电场强度的强弱分布情况.

若把  $\Delta l$  取得极小, 则  $\Delta V/\Delta l$  的极限值可写作

$$
\lim _ {\Delta l \to 0} \frac {\Delta V}{\Delta l} = \frac {\mathrm{d} V}{\mathrm{d} l}
$$

于是,式(5-34)可写为

$$
E _ {l} = - \frac {\mathrm{d} V}{\mathrm{d} l} \tag {5-35}
$$

dV/dl 是沿 l 方向单位长度的电势变化率. 式(5-35)表明, 电场中某一点的电场强度沿任一方向的分量, 等于这一点的电势沿该方向的电势变化率的负值. 这就是电场强度与电势的关系.

显然,电势沿不同方向的单位长度的变化率是不同的.这里,我们只讨论电势沿两个有代表性方向的单位长度的变化率.我们知道,等势面上各点的电势是相等的.因此,电场中某一点的电势在沿等势面任一方向上的 $dV/dl_{t}=0$ .这说明,等势面上任一点电场强度的切向分量为零,即 $E_{t}=0$ .此外,如图5-36所示,由于两等势面相距很近,且两等势面法线方向的单位矢量为 $e_{n}$ ,它的方向通常规定由低电势指向高电势.于是由式(5-35)可知,电场强度沿法线方向的分量 $E_{n}$ 为

$$
E _ {\mathrm{n}} = - \frac {\mathrm{d} V}{\mathrm{d} l _ {\mathrm{n}}}
$$

式中 $\mathrm{d}V / \mathrm{d}l_{\mathrm{n}}$ 是沿法线方向长度上电势的变化率；而且不难明白，它比任何方向上的空间变化率都大，是电势空间变化率的最大值。此外，因为等势面上任一点电场强度的切向分量为零，所以，电场中任意点 $E$ 的大小就是该点 $E$ 的法向分量 $E_{\mathrm{n}}$ 。于是，有

$$
E = - \frac {\mathrm{d} V}{\mathrm{d} l _ {\mathrm{n}}}
$$

式中负号表示, 当  $\frac{dV}{dl_{n}}<0$  时, E>0, 即 E 的方向

![](images/page_217_image_5.webp)

<details>
<summary>text_image</summary>

V
V+dV
E
eₙ
低电势
高电势
</details>

图 5-36 电场中一点的场强方向与等势面法线方向相反

总是由高电势指向低电势，E 的方向与  $e_{n}$  的方向相反。写成矢量式，则有

$$
E = - \frac {\mathrm{d} V}{\mathrm{d} l _ {\mathrm{n}}} e _ {\mathrm{n}} \tag {5-36}
$$

上式表明,在电场中任意一点的电场强度 E,等于该点的电势沿等势面法线方向的变化率的负值.这也就是说,在电场中任一点 E 的大小,等于该点电势沿等势面法线方向的空间变化率,E 的方向与法线方向相反.式(5-36)是电场强度与电势关系的矢量表达式,较之式(5-35)更具普遍性.式(5-36)也是电场强度常用伏每米(即  $V \cdot m^{-1}$ )作为其单位名称的缘由.

一般说来,在直角坐标系中,电势 V 是坐标 x、y 和 z 的函数.因此,如果把 x 轴、y 轴和 z 轴正方向分别取作  $\Delta l$  的方向,则由式(5-35)可得,电场强度在这三个方向上的分量分别为

$$
E _ {x} = - \frac {\partial V}{\partial x}, \quad E _ {y} = - \frac {\partial V}{\partial y}, \quad E _ {z} = - \frac {\partial V}{\partial z} \tag {5-37}
$$

于是电场强度与电势关系的矢量表达式可写成

$$
E = - \left(\frac {\partial V}{\partial x} i + \frac {\partial V}{\partial y} j + \frac {\partial V}{\partial z} k\right) = - \frac {\mathrm{d} V}{\mathrm{d} l _ {\mathrm{n}}} e _ {\mathrm{n}} \tag {5-38}
$$

应当指出,电势 V 是标量,与矢量 E 相比,V 比较容易计算,因此在实际计算时,常是先计算电势 V,然后再用式(5-38)来求出电场强度 E.

在数学上, 常把标量函数  $f(x,y,z)$  的梯度 grad f 定义为

$$
\mathrm{grad} f = \frac {\partial f}{\partial x} i + \frac {\partial f}{\partial y} j + \frac {\partial f}{\partial z} k
$$

grad $f$ 是坐标 $x, y, z$ 的矢量函数，也可以写成 $\nabla f$. 因此式(5-38)可写为

$$
E = - \text {grad} V = - \nabla V
$$

即电场强度 E 等于电势梯度的负值.

例1

![](images/page_218_image_5.webp)

用电场强度与电势的关系,求均匀带电细圆环轴线上一点的电场强度.

解 在第 5-6 节的例 2 中, 我们已求得在 x 轴上点 P 的电势为

$$
V = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{\left(x ^ {2} + R ^ {2}\right) ^ {1 / 2}}
$$

式中 $R$ 为圆环的半径.由式(5-37)可得点 $P$ 的电场强度为

$$
\begin{array}{l} E = E _ {z} = - \frac {\partial V}{\partial x} = - \frac {\partial}{\partial x} \left[ \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{(x ^ {2} + R ^ {2}) ^ {1 / 2}} \right] \\ = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q x}{\left(x ^ {2} + R ^ {2}\right) ^ {3 / 2}} \\ \end{array}
$$

这个结果虽与第5-2节例1的结果相同,但计算要简便得多.

例2

![](images/page_218_image_13.webp)

求电偶极子电场中任意一点 A 的电势和电场强度.

解 图 5-37 所示的电偶极子的电偶极矩为  $p=qr_{0}$ . 设点 A 与 -q 和 +q 均在 Oxy 平面内，

点 $A$ 到 $-q$ 和 $+q$ 的距离分别为 $r_{-}$ 和 $r_{+}$, 点 $A$ 到电偶极子中心点 $O$ 的距离为 $r_{+} + q$ 及 $-q$ 在点 $A$ 的电势分别为

$$
V _ {+} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{r _ {+}}
$$

和

$$
V _ {-} = - \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{r _ {-}}
$$

根据电势的叠加原理,点 A 的电势为

$$
V = V _ {+} + V _ {-} = \frac {q}{4 \pi \varepsilon_ {0}} \left(\frac {1}{r _ {+}} - \frac {1}{r _ {-}}\right) = \frac {q}{4 \pi \varepsilon_ {0}} \left(\frac {r _ {-} - r _ {+}}{r _ {+} r _ {-}}\right)
$$

对电偶极子来说, $r_{0}<<r$ ,所以 $r_{-}-r_{+}\approx r_{0}\cos\theta$ ,及 $r_{-}r_{+}\approx r^{2}$ .于是,上式可写成

$$
V \approx \frac {q}{4 \pi \varepsilon_ {0}} \frac {r _ {0} \cos \theta}{r ^ {2}} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {p \cos \theta}{r ^ {2}} \tag {1}
$$

![](images/page_218_image_24.webp)

<details>
<summary>text_image</summary>

y
A
r-
r
r+
θ
-q O +q x
r₀
</details>

图 5-37

这表明,在电偶极子的电场中,远离电偶极子一点的电势与电偶极矩 p 的大小成正比,与 p 和 r 之间夹角的余弦成正比,而与 r 的二次方成反比.

式(1)也可用点 $A$ 的坐标 $x, y$ 写成

$$
V = \frac {p}{4 \pi \varepsilon_ {0}} \frac {x}{\left(x ^ {2} + y ^ {2}\right) ^ {3 / 2}}
$$

故由上式和式(5-37)可得点 $A$ 的电场强度 $E$ 在 $x, y$ 轴的分量分别为

$$
E _ {x} = - \frac {\partial V}{\partial x} = - \frac {p}{4 \pi \varepsilon_ {0}} \frac {y ^ {2} - 2 x ^ {2}}{\left(x ^ {2} + y ^ {2}\right) ^ {5 / 2}}
$$

$$
E _ {y} = - \frac {\partial V}{\partial y} = \frac {p}{4 \pi \varepsilon_ {0}} \frac {3 x y}{(x ^ {2} + y ^ {2}) ^ {5 / 2}}
$$

于是, 点 A 的电场强度 E 的值为

$$
E = \frac {p}{4 \pi \varepsilon_ {0}} \frac {\left(4 x ^ {2} + y ^ {2}\right) ^ {1 / 2}}{\left(x ^ {2} + y ^ {2}\right) ^ {2}} \tag {2}
$$

当 y=0 时, 即点 A 在电偶极子的延长线上, 有

$$
E = \frac {2 p}{4 \pi \varepsilon_ {0}} \frac {1}{x ^ {3}} \tag {3}
$$

当 x=0 时, 即点 A 在电偶极子的中垂线上, 有

$$
E = \frac {p}{4 \pi \varepsilon_ {0}} \frac {1}{y ^ {3}} \tag {4}
$$

式(3)和式(4)与第5-2节所得的结果也是相同的.

## \* 5-8 静电场中的电偶极子

在研究电介质的极化机理、电场对有极分子的作用等问题时,电场对电偶极子的作用以及电偶极子对电场的影响都是十分重要的问题.

## 一、外电场对电偶极子的力矩和取向作用

如图5-38所示，在电场强度为 $E$ 的均匀电场中，放置一电偶极矩为 $p = qR_0$ 的电偶极子.电场作用在 $+q$ 和 $-q$ 上的力分别为 $F_{+} = qE$ 和 $F_{-} = -qE$.于是作用在电偶极子上的合力为

$$
\boldsymbol {F} = \boldsymbol {F} _ {+} + \boldsymbol {F} _ {-} = q \boldsymbol {E} - q \boldsymbol {E} = 0
$$

这表明，在均匀电场中，电偶极子不受电场力的作用。但是，由于力 $F_{+}$ 和 $F_{-}$ 的作用线不在同一直线上，它们构成力矩。根据力矩的定义，电偶极子所受的力矩为

$$
M = q r _ {0} E \sin \theta = p E \sin \theta \tag {5-39}
$$

上式的矢量形式为

$$
M = p \times E \tag {5-40}
$$

在力矩作用下，电偶极子将在图示情况下作顺时针转动。当 $\theta = 0$ ，即电偶极子的电矩 $p$ 的方向与电场强度 $E$ 的方向相同时，电偶极子所受力矩为零，这个位置是电偶极子的稳定平衡位置.应当指出,当  $\theta=\pi$ , 即 p 的方向与 E 的方向相反时, 电偶极子所受的力矩虽也为零, 但这时电偶极子处于非稳定平衡位置, 只要  $\theta$  稍微偏离这个位置, 电偶极子将在力矩作用下, 使 p 的方向转至与 E 的方向相一致.关于这一点, 下面我们还将从电势能的角度作些讨论.

![](images/page_219_image_22.webp)

<details>
<summary>text_image</summary>

+q
F+
r₀
θ
E
F-
-q
</details>

图 5-38 在均匀电场中电偶极子所受的力矩

如果电偶极子放在不均匀电场中,这时作用在+q和-q上的力为

$$
\boldsymbol {F} = \boldsymbol {F} _ {+} + \boldsymbol {F} _ {-} = q \boldsymbol {E} _ {+} - q \boldsymbol {E} _ {-} \neq 0
$$

所以,在非均匀电场中,电偶极子不仅要转动,而且还会在电场力作用下发生移动.

## 二、电偶极子在电场中的电势能和平衡位置

仍如图5-38所示，电矩为 $p = qr_0$ 的电偶极子处于电场强度为 $\pmb{E}$ 的均匀电场中.设 $+q$ 和$-q$ 所在处的电势分别为 $V_{+}$ 和 $V_{-}$，则此电偶极子的电势能为

$$
E _ {\mathrm{p}} = q V _ {+} - q V _ {-} = - q \left(- \frac {V _ {+} - V _ {-}}{r _ {0} \cos \theta}\right) r _ {0} \cos \theta = - q r _ {0} E \cos \theta
$$

有 $E_{\mathrm{p}} = -\boldsymbol{p}\cdot \boldsymbol{E}$ (5-41)

上式表明,在均匀电场中电偶极子的电势能与电偶极矩在电场中的方位有关.当电偶极子的电偶极矩 $\pmb{p}$ 的方向与 $E$ 一致时 $(\theta = 0)$, 其电势能 $E_{\mathrm{p}} = -pE$, 此时, 电势能最低; 当 $\pmb{p}$ 与 $E$ 垂直时 $(\theta = \pi / 2)$, 其电势能为零; 当 $\pmb{p}$ 的方向与 $E$ 的相反时 $(\theta = \pi)$, 其电势能 $E_{\mathrm{p}} = pE$, 此时, 电势能最大.从能量的观点来看, 能量越低, 系统的状态越稳定.由此可见, 电偶极子电势能最低的位置, 即为稳定平衡位置.这就是说, 在电场中的电偶极子, 一般情况下总具有使自己的 $\pmb{p}$ 转向 $\theta = 0$ 的趋势.电偶极子的这个特性对理解电介质中有极分子的极化现象是非常重要的, 我们将在第六章第6-2节中讲到.

## 问题

5-1 什么是电荷的量子化？你能举出其他量子化的物理量吗？
5-2 两静止点电荷之间的相互作用力遵守牛顿第三定律吗？
5-3 设电荷均匀分布在一空心的球面上,若把另一点电荷放在球心上,这个电荷能处于平衡状态吗?如果把它放在偏离球心的位置上,又将如何呢?
5-4 在电场中某一点的电场强度定义为 $E = \frac{F}{q_0}$. 若该点没有试验电荷, 那么该点的电场强度又如何? 为什么?
5-5 有人说,点电荷在电场中一定是沿电场线运动的,电场线就是电荷的运动轨迹,这样说对吗?为什么?
5-6 我们分别介绍了静电场的库仑力的叠加原理和电场强度的叠加原理. 这两个叠加原理是彼此独立没有联系的吗?

5-7 在点电荷的电场强度公式

$$
E = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{r ^ {2}} e _ {r}
$$

中,如果  $r \rightarrow 0$ , 则电场强度 E 将趋于无限大. 对此, 你有什么看法呢?

5-8 电场是矢量场,你能举出另外两个矢量场的名字来吗?你如果目前尚举不出,学完大学物理后应当能举出来,对吗?

5-9 在均匀电场中,一点电荷由静止释放,它能沿电场线运动吗?如把点电荷放在非均匀电场中,结果又如何呢?

5-10 电场线能相交吗？为什么？

5-11 如果在一曲面上每点的电场强度 $E = 0$，那么穿过此曲面的电场强度通量 $\Phi_{\mathrm{e}}$ 也为零吗？如果穿过曲面的电场强度通量 $\Phi_{\mathrm{e}} = 0$，那么，能否说此曲面上每一点的电场强度 $E$ 也必为零呢？

5-12 若穿过一闭合曲面的电场强度通量不为零,则在此闭合曲面上的电场强度是否一定处处不为零?

5-13 在高斯定理 $\oint_{S} E \cdot \mathrm{d}S = \sum q / \varepsilon_0$ 中, $\sum q$ 是闭合曲面内的电荷代数和, 那么, 闭合曲面上每一点的电场强度 $E$ 是否仅由 $\sum q$ 所确定?

5-14 如果在一高斯面内没有净电荷,那么,此高斯面上每一点的电场强度 E 必为零吗?穿过此高斯面的电场强度通量又如何呢?

5-15 一点电荷放在球形高斯面的球心处.试讨论下列情形中电场强度通量的变化情况:(1) 若此球形高斯面被一与它相切的正方体表面所代替;(2) 点电荷离开球心,但仍在球内;(3) 另一个电荷放在球面外;(4) 另一个电荷放在球面内.

5-16 在应用高斯定理计算电场强度时,高斯面应怎样选取?

5-17 下列几个带电体能否用高斯定理来计算电场强度？为什么？作为近似计算，应如何考虑呢？

(1) 电偶极子;
(2) 长为 l 的均匀带电直线；
(3) 半径为 R 的均匀带电圆盘.

5-18 静电场与万有引力场一样,都是保守场.你能像得出静电场的高斯定理那样,也得出万有引力场的高斯定理吗?

5-19 你能对描述静电场和万有引力场的物理量以及研究方法作一比较,从而认识它们之间的异同吗?若将万有引力场的高斯定理写成 $\Phi_{\mathrm{g}} = \oint_{S} g \cdot \mathrm{d}S = -C \sum m_{i}, \sum m_{i}$ 表示什么? $g$ 表示什么? $C$ 等于多少?

5-20 在点电荷的电场中,一正电荷在电场力作用下沿径向运动,其电势是增加、减少还是不变?

5-21 电荷 $q$ 从电场中的点 $A$ 移到点 $B$, 若使点 $B$ 的电势比点 $A$ 的电势低, 而点 $B$ 的电势能又比点 $A$ 的电势能要大, 这可能吗? 说明之.

5-22 当我们认为地球的电势为零时,是否意味着地球没有净电荷呢?

5-23 在雷雨季节,两带正、负电荷的云团间的电势差可达 $10^{10}\mathrm{V}$,在它们之间产生闪电可通过 $30\mathrm{C}$ 的电荷.请说明在此过程中闪电所消耗的电能相当于 $10\mathrm{kW}$ 发电机在多长时间里发出的电能.

5-24 已知无限长带电直线的电场强度为 $E(r) = \frac{1}{2\pi\varepsilon_0}\frac{\lambda}{r}$. 我们能否利用

$$
V _ {A} = \int_ {A \infty} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} + V _ {\infty}
$$

并使无限远处的电势为零 $(V_{\infty} = 0)$，来计算“无限长”带电直线附近点 $A$ 的电势？

5-25 在电场中,电场强度为零的点,电势是否一定为零?电势为零的点,电场强度是否一定为零?试举例说明.
5-26 利用 $E_{t} = -\frac{\mathrm{d}V}{\mathrm{d}l}$ 讨论:若某空间内电场强度处处为零，则该空间内各点的电势必处处相等.
5-27 在电场中,两点的电势差为零,如在两点间选一路径,在这路径上,电场强度也处处为零吗?试说明.
5-28 设有两个电偶极矩分别为  $p_{1}$  和  $p_{2}$  的电偶极子, 如果它们重叠在一起, 此带电系统的电偶极矩为多少?
\*5-29 电偶极子在均匀电场中总要使自己转向稳定平衡的位置.若此电偶极子处在非均匀电场中,它将怎样运动呢?你能说明吗?
5-30 富兰克林从实验中发现:在一带电的空腔导体球壳内,放置一带电的通草球,通草球不受电力作用,而放在球壳外面则要受电力作用.富兰克林不得其解.化学家普利斯特利则猜想,这是电荷间的作用力和万有引力一样也与距离的二次方成反比的缘故.你同意这个看法吗?你能否试着用第四章第4-8节的方法来帮助富兰克林解决困惑并证明普利斯特利的猜想呢?
\*5-31 假想两点电荷之间的库仑力与它们之间距离的三次方成反比,那么,库仑力是否仍然是保守力?静电场的高斯定理是否仍然成立?静电场的环路定理是否仍然成立?

## 习题

5-1 电荷面密度均为 $+\sigma$ 的两块“无限大”均匀带电的平行平板如图(a)所示放置, 其周围空间各点电场强度 $\pmb{E}$ (设电场强度方向向右为正、向左为负)随位置坐标 $x$ 变化的关系曲线为( ).

5-2 下列说法正确的是().

(A) 闭合曲面上各点电场强度都为零时, 曲面内一定没有电荷
(B) 闭合曲面上各点电场强度都为零时, 曲面内电荷的代数和必定为零
(C) 闭合曲面的电场强度通量为零时,曲面上各点的电场强度必定为零
(D) 闭合曲面的电场强度通量不为零时, 曲面上任意一点的电场强度都不可能为零

![](images/page_223_image_2.webp)

<details>
<summary>text_image</summary>

+σ
-a O a x
y
+σ
</details>

(a)

![](images/page_223_chart_4.webp)

<details>
<summary>contour</summary>

| x | \(E (\sigma/\epsilon_{0})\) | \(E (\sigma/2\epsilon_{0})\) |
| --- | --- | --- |
| < -a | — | \(\sigma/\epsilon_{0}\) |
| -a to +a | \(\sigma/\epsilon_{0}\) | — |
| +a to +a | — | \(\sigma/2\epsilon_{0}\) |
</details>

(A)

![](images/page_223_image_6.webp)

<details>
<summary>text_image</summary>

E
-σ/ε₀
σ/ε₀
-a
O
+a
x
</details>

(B)

![](images/page_223_image_8.webp)

<details>
<summary>text_image</summary>

E
σ/ε₀
-a O +a x
</details>

(C)

![](images/page_223_image_10.webp)

<details>
<summary>text_image</summary>

E
σ/ε₀
-a O +a x
</details>

(D)

(b)

习题5-1图

5-3 下列说法正确的是().

(A) 电场场强为零的点,电势也一定为零
(B) 电场强度不为零的点,电势也一定不为零
(C) 电势为零的点,电场强度也一定为零
(D) 电势在某一区域内为常量, 则电场强度在该区域内必定为零

\*5-4 在一个带负电的带电棒附近有一个电偶极子, 其电偶极矩 $p$ 的方向如图所示. 当

电偶极子被释放后,该电偶极子将().

（A）沿逆时针方向旋转至电偶极矩 p 水平指向棒尖端而停止
（B）沿逆时针方向旋转至电偶极矩 p 水平指向棒尖端, 同时沿电场线方向朝着棒尖端移动
(C) 沿逆时针方向旋转至电偶极矩 p 水平指向棒尖端, 同时逆电场线方向远离棒尖端移动
(D) 沿顺时针方向旋转至电偶极矩 p 水平方向沿棒尖端朝外, 同时沿电场线方向朝着棒尖端移动

5-5 精密实验表明,电子与质子电荷之差值的最大范围不会超过 $\pm10^{-21}e$ ,而中子电荷与零之差值的最大范围也不会超过 $\pm10^{-21}e$ .从最极端的情况考虑,一个由8个电子、8个质子和8个中子构成的氧原子所带的最大可能净电荷是多少?若将原子视作质点,试比较两个氧原子间的库仑力和万有引力的大小.

5-6 1964年,盖耳曼等人提出粒子由更基本的夸克构成,中子就由一个带2e/3的上夸克和两个带-e/3的下夸克构成.将夸克作为经典粒子处理(夸克线度约为 $10^{-20}$ m),中子内的两个下夸克之间相距  $2.60 \times 10^{-15}$  m, 求它们之间的相互作用力.

![](images/page_223_image_29.webp)

<details>
<summary>natural_image</summary>

Simple 3D diagram of a cylindrical object with a dashed line and an upward arrow labeled 'p' (no text or symbols on the object itself)
</details>

习题5-4图

5-7 质量为 $m$ 、电荷为 $-e$ 的电子以圆轨道绕氢核旋转，其动能为 $E_{\mathrm{k}}$ 。证明电子的旋转频率满足

$$
\nu^ {2} = \frac {3 2 \varepsilon_ {0} ^ {2} E _ {\mathrm{k}} ^ {3}}{m e ^ {4}}
$$

式中  $\varepsilon_{0}$  是真空电容率. 电子的运动可视为遵守经典力学定律.

5-8 在氯化铯晶体中,一价氯离子  $Cl^{-}$  与其最邻近的八个一价铯离子  $Cs^{+}$  构成如图所示的立方晶格结构.(1) 求氯离子所受的库仑力;(2) 假设图中箭头所指处缺少一个铯离子(称为晶格缺陷),求此时氯离子所受的库仑力.
\*5-9 如图所示,电荷 $Q$ 均匀分布在半径为 $R$ 的圆环上,现在环中央放置一个电荷量为 $q$ 的点电荷,试求由于 $q$ 的出现而在环中出现的张力.

![](images/page_224_image_9.webp)

<details>
<summary>chemical</summary>

Crystal structure diagram of Cs²⁺ with Cl⁻ ions, showing unit cell dimensions and bonding interactions
</details>

习题5-8图

![](images/page_224_image_11.webp)

<details>
<summary>text_image</summary>

F
R
q
FT
FT
</details>

习题 5-9 图

5-10 若电荷 $Q$ 均匀地分布在长为 $L$ 的细棒上, 求证:

(1) 在棒的延长线上,且离棒中心为 r 处的电场强度为

$$
E = \frac {1}{\pi \varepsilon_ {0}} \frac {Q}{4 r ^ {2} - L ^ {2}}
$$

(2) 在棒的垂直平分线上, 且离棒为 r 处的电场强度为

$$
E = \frac {1}{2 \pi \varepsilon_ {0} r} \frac {Q}{\sqrt {4 r ^ {2} + L ^ {2}}}
$$

若棒为无限长(即  $L \rightarrow \infty$ )，试将结果与无限长均匀带电直导线的电场强度相比较.

5-11 一半径为 R 的半球壳均匀地带有电荷, 电荷面密度为  $\sigma$ . 求球心处电场强度的大小.

5-12 水分子 $\left(\mathrm{H}_{2}\mathrm{O}\right)$ 中氧原子和氢原子的等效电荷中心如图所示.假设氧原子和氢原子的等效电荷中心间距为 $r_{0}$ ，试计算在分子的对称轴线上，距分子较远处的电场强度.

5-13 两根无限长平行直导线相距为 $r$，均匀带有等量异号电荷,电荷线密度为  $\lambda$ .(1) 求两导线构成的平面上任意一点的电场强度(设该点到其中一导线的垂直距离为 x);(2) 求一根导线上单位长度导线受到另一根导线上电荷作用的电场力.

![](images/page_224_image_22.webp)

<details>
<summary>chemical</summary>

Molecular diagram showing oxygen atom bonded to three hydrogen atoms with bond angle θ and bond length r₀, and pressure vector P
</details>

习题5-12图

5-14 如图所示为电四极子, 电四极子是由两个大小相等、方向相反的电偶极子组成的. 试求在两个电偶极子延长线上距中心为 $z$ 的一点 $P$ 的电场强度 (假设 $z \gg d$).

![](images/page_225_image_4.webp)

<details>
<summary>text_image</summary>

z
d
d
p
q
-q
-q
p
+
+
q
P
</details>

习题5-14图

5-15 设匀强电场的电场强度 $E$ 与半径为 $R$ 的半球面的对称轴平行, 试计算通过此半球面的电场强度通量.
5-16 如图所示,边长为 a 的立方体的表面分别平行于 Oxy、Oyz 和 Ozx 平面,立方体的

一个顶点为坐标原点.现将立方体置于电场强度为 $E=(E_{1}+kx)i+E_{2}j$ 的非均匀电场中,求立方体各表面及立方体的电场强度通量 $(k,E_{1},E_{2}$ 均为常量).

5-17 地球周围的大气犹如一部大电机,由于雷雨云和大气气流的作用,在晴天区域大气电离层总是带有大量的正电荷,地球表面必然带有负电荷.晴天大气电场的平均电场强度约为  $120 \, V \cdot m^{-1}$ ,方向指向地面.试求地球表面单位面积所带的电荷(以每平方厘米的电子数表示).

5-18 设在半径为 $R$ 的球体内, 其电荷对称分布, 电荷体密度为

$$
\left\{ \begin{array}{l l} \rho = k r, & 0 \leqslant r \leqslant R \\ \rho = 0, & r > R \end{array} \right.
$$

式中 k 为一常量.试分别用高斯定理和电场叠加原理求电场强度 E 与 r 的函数关系.

5-19 如图所示,一无限大均匀带电薄平板的电荷面密度为  $\sigma$ . 在平板中部有一个半径为 r 的小圆孔. 求圆孔中心轴线上与平板相距为 x 的一点 P 的电场强度.
5-20 如图所示, 在电荷体密度为  $\rho$  的均匀带电球体中, 存在一个球形空腔. 如将带电体球心 O 指向球形空腔球心  $O'$  的矢量用 a 表示, 试证明球形空腔中任意点的电场强度为

![](images/page_225_image_17.webp)

<details>
<summary>natural_image</summary>

3D cube diagram with x, y, z axes labeled (no additional text or symbols)
</details>

习题 5-16 图

![](images/page_225_image_19.webp)

<details>
<summary>text_image</summary>

r
σ
x
P
</details>

习题5-19图

$$
E = \frac {\rho}{3 \varepsilon_ {0}} a
$$

5-21 如图所示, 空间有两个球, 球心间距离小于它们的半径之和, 因而两球部分重叠, 且 $\overrightarrow{OO'} = a$. 若让两个球都均匀充满电荷, 电荷体密度分别为 $\rho$ 和 $-\rho$, 则重叠部分由于正负电荷中和而无电荷. 求重叠区域内的电场强度.

![](images/page_226_image_4.webp)

<details>
<summary>text_image</summary>

O
a
O'
</details>

习题5-20图

![](images/page_226_image_6.webp)

<details>
<summary>text_image</summary>

ρ
O'
ρ
O
</details>

习题 5-21 图

5-22 一个内外半径分别为 $R_{1}$ 和 $R_{2}$ 的均匀带电球壳, 其电荷为 $Q_{1}$, 球壳外同心罩一个半径为 $R_{3}$ 的均匀带电球面, 其电荷为 $Q_{2}$. 求电场分布. 电场强度是否为与球心距离 $r$ 的连续函数? 试分析.
5-23 半径为 $R$ 的无限长直圆柱体内均匀分布着电荷, 电荷体密度为 $\rho$. 试求离轴线为 $r$ 处的电场强度 $E$, 并画出 $E - r$ 曲线.
5-24 两个带有等量异号电荷的无限长同轴圆柱面, 半径分别为 $R_{1}$ 和 $R_{2}(R_{2} > R_{1})$, 单位长度所带的电荷为 $\lambda$. 求离轴线为 $r$ 处的电场强度: (1) $r < R_{1}$, (2) $R_{1} < r < R_{2}$, (3) $r > R_{2}$.
5-25 如图所示,三个点电荷  $Q_{1}$ 、 $Q_{2}$ 、 $Q_{3}$  沿一条直线等间距分布,且  $Q_{1}=Q_{3}=Q$ .已知其

中任一点电荷所受合力均为零,求在固定  $Q_{1}$ 、 $Q_{3}$  的情况下,将  $Q_{2}$  从点 O 移到无穷远处外力所做的功.

![](images/page_226_image_14.webp)

<details>
<summary>text_image</summary>

Q₁ Q₂ Q₃
d d
O
</details>

习题5-25图

5-26 已知均匀带电直线附近的电场强度近似为

$$
E = \frac {\lambda}{2 \pi \varepsilon_ {0} r} e _ {r}
$$

式中 $\lambda$ 为电荷线密度.(1) 求在 $r = r_{1}$ 和 $r = r_{2}$ 两点间的电势差;(2) 在点电荷的电场中, 我们曾取 $r \to \infty$ 处的电势为零, 求均匀带电直线附近的电势时能否这样取? 试说明.

5-27 水分子电偶极矩 p 的大小为  $6.17 \times 10^{-30} \, C \cdot m$ . 求在下述情况下, 距离分子为  $r = 5.00 \times 10^{-9} \, m$  处的电势. (1)  $\theta = 0^{\circ}$ ; (2)  $\theta = 45^{\circ}$ ; (3)  $\theta = 90^{\circ}$ .  $\theta$  为 r 与 p 之间的夹角.
5-28 一个球形雨滴半径为 $0.40 \mathrm{~mm}$, 带有电荷量 $1.6 \mathrm{pC}$, 它表面的电势有多大? 两个这样的雨滴相遇后合并为一个较大的雨滴, 这个雨滴表面的电势又是多大?
5-29 卢瑟福曾提出原子的一种早期模型, 其中具有-Ze电荷的电子形成均匀带电球体, 属于核的+Ze点电荷在球心. 对于氢原子(Z=1), 这种模型中电子的球体半径为 $r_0 = 0.53 \times 10^{-10} \mathrm{~m}$. (1) 试求电荷量 $Q = -e = -1.6 \times 10^{-19} \mathrm{C}$, 半径 $r_0 = 0.53 \times 10^{-10} \mathrm{~m}$ 的均匀带电球体在球心

产生的电势;(2) 原子核的电势能是多少?

5-30 电荷面密度分别为 $+\sigma$ 和 $-\sigma$ 的两块“无限大”均匀带电的平行平板，如图所示放

置,取坐标原点 O 为零电势点,求空间各点的电势分布,并画出电势随位置坐标 x 变化的关系曲线.

5-31 两个同心球面的半径分别为 $R_{1}$ 和 $R_{2}$, 各自带有电荷 $Q_{1}$ 和 $Q_{2}$. 求: (1) 各区域电势的分布, 并画出分布曲线; (2) 两球面上的电势差.

5-32 一半径为 R 的无限长带电细棒, 其内部的电荷均匀分布, 电荷体密度为  $\rho$ . 现取棒表面为零电势, 求空间电势分布, 并画出电势分布曲线.

![](images/page_227_image_7.webp)

<details>
<summary>text_image</summary>

+σ
y
-σ
-a O a x
</details>

习题5-30图

\*5-33 一圆盘半径 $R = 3.00 \times 10^{-2} \mathrm{~m}$, 圆盘均匀带电, 电荷面密度 $\sigma = 2.00 \times 10^{-5} \mathrm{C} \cdot \mathrm{m}^{-2}$. (1) 求轴线上的电势分布; (2) 根据电场强度和电势梯度的关系求电场分布; (3) 计算离盘心 $30.0 \mathrm{~cm}$ 处的电势和电场强度.

5-34 两根同长的同轴圆柱面 $(R_{1}=3.00\times10^{-2}\mathrm{~m},R_{2}=0.10\mathrm{~m})$ ，带有等量异号的电荷，两者的电势差为450 V.求:(1) 圆柱面单位长度所带的电荷；(2) r=0.05 m处的电场强度.

\*5-35 盖革计数器是一种探测电离辐射的装置,如图所示,金属圆筒和与之同轴的金属丝之间加有很高的电压.当 $\alpha$ 粒子等带电粒子进入圆筒内时,能够使筒内惰性气体电离,释放出的自由电子在电场的作用下飞向金属筒中央的金属丝,并在途中电离出更多的电子.由此形成的电流经由外电路检测并直接转化为计数,这就是盖革计数器的基本原理.设一盖革计数器金属丝的半径为 $1.45 \times 10^{-4} \mathrm{~m}$, 金属圆筒的半径为 $1.80 \times 10^{-2} \mathrm{~m}$, 若要在距离中心轴线 $1.20 \times 10^{-2} \mathrm{~m}$ 处产生 $2.00 \times 10^{4} \mathrm{~V} \cdot \mathrm{m}^{-1}$ 的电场,圆筒与金属丝之间需要施加多大的电压?圆筒内最大的电场强度为多少?

![](images/page_227_image_12.webp)

<details>
<summary>text_image</summary>

辐射
自由电子
计数器
U
</details>

习题5-35图

5-36 轻原子核(如氢及其同位素氘、氚的原子核)结合成为较重原子核的过程叫做核聚变.核聚变可以释放出巨大的能量.例如四个氢原子核(质子)结合成一个氦原子核( $\alpha$  粒子)时,可以放出25.9 MeV的能量,即

$$
4 _ {1} ^ {1} \mathrm{H} \longrightarrow_ {2} ^ {4} \mathrm{He} + 2 _ {1} ^ {0} \mathrm{e} + 2 5. 9 \mathrm{MeV}
$$

这类聚变反应提供了太阳发光、发热的能源.如果我们能够在地球上实现核聚变,就能获得丰富的廉价清洁能源.但是要实现核聚变难度相当大,只有在极高的温度下,原子热运动的速率非常大时,才能使原子核相碰而结合,故核聚变又称热核反应.试估算:(1)一个质子 $\left(\frac{1}{1}\mathrm{H}\right)$ 以怎样的动能(用电子伏表示)才能从很远处到达与另一个质子相接触的距离;(2)平均热运动动能达到此值时,气体温度有多高(质子的平均半径约为 $1.0\times10^{-15}\ m$ ).

5-37 如图所示,在一次典型的闪电中,两个放电点间的电势差约为  $10^{9}$  V,被迁移的电

荷约为30 C.(1) 如果释放出来的能量都用来使0℃的冰熔化成0℃的水, 则可熔化多少冰? (冰的熔化热 $L = 3.34 \times 10^{5} \mathrm{~J} \cdot \mathrm{kg}^{-1}$.)(2) 假设每一个家庭1年消耗的能量为3000 kW·h, 则可为多少个家庭提供1年的能量消耗?

\*5-38 两个半径为 $R$ 的圆环分别带有等量异号电荷 $\pm q$, 圆环如图所示相对点 $O$ 对称平行放置, 其间距为 $l$, 并且有 $l \ll R$. (1) 以两环的对称中心 $O$ 为坐标原点, 两环圆心连线为 $x$ 轴, 试求 $x$ 轴上的电势分布; (2) 若取无穷远处为零电势, 证明当 $x \gg R$ 时, 轴线上的电势 $V = \frac{ql}{4\pi\varepsilon_0x^2}$.

5-39 如图所示, 在 $Oxy$ 平面上倒扣着半径为 $R$ 的半球面, 在半球面上电荷均匀分布, 其电荷面密度为 $\sigma$. 点 $A$ 的坐标为 $(0, R/2)$, 点 $B$ 的坐标为 $(3R/2, 0)$, 求电势差 $U_{AB}$.

![](images/page_228_image_7.webp)

习题 5-37 图

5-40 在玻尔的氢原子模型中,电子沿半径为  $0.53 \times$

$10^{-10}$ m 的圆周绕原子核旋转.(1) 若把电子从原子中拉出来,则需要克服电场力做多少功?
(2) 电子的电离能为多少?

\*5-41 质子的半径约为 $1.0 \times 10^{-15} \mathrm{~m}$, 假设两个具有大小相等、方向相反的动量的质子发生对撞, 试估算每个质子最少需要多少动能? (不考虑相对论效应.)

![](images/page_228_image_12.webp)

<details>
<summary>text_image</summary>

-q
+q
R
O
x
z
l
</details>

习题 5-38 图

![](images/page_228_image_14.webp)

<details>
<summary>text_image</summary>

R
O
B
x
y
</details>

习题 5-39 图

5-42 有人设想用月球上的材料在地球周围轨道上建立空间站.假定在月球表面用电子枪将这些材料发射出去,并限制每次发射的最大质量为 $m$, 电子枪的加速电压为 $U$, 且这些材料加速后正好能达到脱离月球的逃逸速度.问每次发射出去的材料需带有多少电荷量? (设月球质量为 $m_{\text{月}}$, 半径为 $R_{\text{月}}$.)