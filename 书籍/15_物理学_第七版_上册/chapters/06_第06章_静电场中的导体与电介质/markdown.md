## 第六章 静电场中的导体与电介质

在上一章中,我们讨论了真空中的静电场.实际上,在静电场中总有导体或电介质(也叫绝缘体)存在,而且在静电的应用中也都要涉及导体和电介质对电场的影响.

本章的主要内容有:导体的静电平衡条件,静电场中导体的电学性质,电介质的极化现象和相对电容率  $\varepsilon_{r}$  的物理意义,有电介质时的高斯定理,电容器及其连接,电场的能量等,最后还将介绍静电的一些应用.由此可以看到,本章所讨论的问题,不仅在理论上有重大意义,使我们对静电场的认识更加深入,而且在应用上也有重大意义.

## 6-1 静电场中的导体

## 一、静电平衡条件

金属导体由大量带负电的自由电子和带正电的晶格格点构成.当导体不带电或者不受外电场影响时,导体中的自由电子只作微观的无规热运动,而没有宏观的定向运动.若把金属导体放在外电场中,导体中的自由电子在作无规热运动的同时,还将在电场力作用下作宏观定向运动,从而使导体中的电荷重新分布.这个现象叫做静电感应现象.在电场中,导体电荷重新分布的过程一直持续到导体内部的电场强度等于零,即E=0时为止.这时,导体内没有电荷作定向运动,导体处于静电平衡状态.

在静电平衡时,不仅导体内部没有电荷作定向运动,导体表面也没有电荷作定向运动,这就要求导体表面电场强度的方向应与表面垂直.假若导体表面处电场强度的方向与导体表面不垂直,则电场强度沿表面将有切向分量,自由电子受到与该切向分量相应的电场力的作用,将沿表面运动,这样就不是静电平衡状态了.所以,导体处于静电平衡状态时,必须满足以下两个条件:

(1) 导体内部任何一点处的电场强度为零；
(2) 导体表面处电场强度的方向,都与导体表面垂直.

导体的静电平衡条件也可以用电势来表述.由于在静电平衡时,导体内部的电场强度为零,因此,如在导体内取任意两点A和B,这两点间的电势差U为零,即

$$
U = \int_ {A B} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = 0
$$

这表明,在静电平衡时,导体内任意两点间的电势是相等的.至于导体的表面,由于在静电平衡时,导体表面的电场强度E与表面垂直,其切向分量 $E_{t}$ 为零,因此导体表面上任意两点的电势差亦应为零.故在静电平衡时,导体表面为一等势面.不言而喻,在静电平衡时导体内部与导体表面的电势是相等的,否则就仍会发生电荷的定向运动.总之,当导体处于静电平衡时,导体上的电势处处相等,导体为一等势体.

## 二、静电平衡时导体上电荷的分布

在静电平衡时,带电导体的电荷分布可运用高斯定理来进行讨论.如图6-1所示,一带电实心导体处于平衡状态.由于在静电平衡时,导体内的E为零,所以通过导体内任意高斯面的电场强度通量亦必为零,即

$$
\oint_ {S} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} = 0
$$

于是,此高斯面内所包围的电荷的代数和必然为零.因为高斯面是任意作出的,所以可得到如下结论:在静电平衡时,导体所带的电荷只能分布在导体的表面上,导体内没有净电荷.

如果一空腔导体带有电荷+q(图6-2)，这些电荷在空腔导体的内外表面上如何分布呢？若在导体内取高斯面S，由于在静电平衡时，导体内的电场强度为零，所以有

![](images/page_230_image_14.webp)

<details>
<summary>text_image</summary>

高斯面
</details>

图 6-1 带电导体的电荷分布在导体表面上

![](images/page_230_image_16.webp)

<details>
<summary>text_image</summary>

高斯面S
</details>

图 6-2 带电空腔导体的电荷只分布在导体的外表面上

$$
\oint_ {S} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} = \frac {\sum q _ {i}}{\varepsilon_ {0}} = 0
$$

这说明在空腔的内表面上没有净电荷.然而在空腔内表面上是否有可能出现符号相反的正、负电荷,而使内表面上净电荷为零的情况呢?按静电平衡条件可知,空腔内表面不会出现任何形式的分布电荷.电荷只能全部分布在空腔导体的外表面上.读者试按静电平衡条件给予说明.

下面讨论带电导体表面的电荷面密度与其邻近处电场强度的关系.如图6-3所示,设空间有A、B、C等许多导体处于静电平衡状态.在导体A表面上取一圆形面积元 $\Delta S$ ,当 $\Delta S$ 足够小时, $\Delta S$ 上的电荷分布可当作是均匀的,其电荷面密度为 $\sigma$ ,于是 $\Delta S$ 上的电荷为 $\Delta q=\sigma\Delta S$ .以面积元 $\Delta S$ 为底面积作一如图6-3所示的扁圆柱形高斯面,下底面处于导体A内部.由于导体内电场强度为零,所以通

过下底面的电场强度通量为零；在侧面上，电场强度要么为零，要么与侧面的法线垂直，所以通过侧面的电场强度通量也为零；只有在上底面上，电场强度 $E$ 与 $\Delta S$ 垂直，所以通过上底面的电场强度通量为 $E\Delta S$ ，这也就是通过扁圆柱形高斯面的电场强度通量.根据高斯定理可有

![](images/page_231_image_6.webp)

<details>
<summary>text_image</summary>

B
E
ΔS
E=0
A
C
</details>

图 6-3 带电导体表面外的电场

$$
\oint_ {S} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} = E \Delta S = \frac {\sigma \Delta S}{\varepsilon_ {0}}
$$

得 $E = \frac{\sigma}{\varepsilon_0}$ (6-1)

上式表明,带电导体处于静电平衡时,导体表面之外非常邻近表面处总的电场强度E虽与其他带电导体有关,但其数值仅与该处电荷面密度 $\sigma$ 成正比,其方向与导体表面垂直.当表面带正电荷时,E的方向垂直表面向外;当表面带负电荷时,E的方向则垂直表面指向导体.

式(6-1)只给出导体表面的电荷面密度与表面附近的电场强度之间的关系.至于带电导体达到静电平衡后导体表面的电荷是如何分布的,则是一个复杂问题,定量研究是很困难的,因为导体表面的电荷分布不仅与导体本身的形状有关,而且还与导体周围的环境有关.即使对于孤立导体,其表面电荷面密度  $\sigma$  与曲率半径  $\rho$  之间也不存在单一的函数关系.实验表明,图6-4所示的带电非球形导体达到静电平衡时,导体虽为一等势体,导体表面为一等势面,但在A附近,曲率半径较小,其电荷面密度和电场强度的值较大,而在B附近,曲率半径较大,其电荷面密度和电场强度的值较小.图6-5给出带有等量异号电荷的一个非球形导体和一块平板导体的电场线图像.从图中可以看出,曲率半径较小的带电导体表面附近,电场线密集,电场较强,尖端附近的电场最强.

![](images/page_232_image_3.webp)

<details>
<summary>natural_image</summary>

Diagram of a curved surface with directional arrows indicating field or vector fields, no text or symbols present
</details>

图 6-4 带电导体表面曲率半径较小处附近的电场要强些

![](images/page_232_image_5.webp)

<details>
<summary>natural_image</summary>

Abstract pattern of radial lines and a central dark shape on textured background (no text or symbols)
</details>

图 6-5 带电导体尖端附近的电场最强

带电尖端附近的电场强度特别大,可使尖端附近的空气发生电离而成为导体.在电场不过分强的情况下,带电尖端经由电离化的空气而放电的过程,是比较平稳地无声息地进行的;但在电场很强的情况下,放电就会以暴烈的火花放电的形式出现,并在短暂的时间内释放出大量的能量.这两种形式的放电现象就是所谓的尖端放电现象.例如,阴雨潮湿天气时常可在高压输电线表面附近看到淡蓝色的辉光(电晕),这就是一种平稳的尖端放电现象.

尖端放电会使电能白白损耗,还会干扰精密测量和通信.因此在许多高压电器设备中,所有金属元件都应避免带有尖棱,最好做成球形,并尽量使导体表面光滑而平坦,这都是为了避免尖端放电的产生.然而尖端放电也有很广的用途,在本章第6-7节中还将作一点介绍.

## 三、静电屏蔽

在静电场中,因导体的存在使某些特定的区域不受电场影响的现象称为静电屏蔽.怎样才能实现静电屏蔽呢?在如图6-6所示的静电场中,放置一个空腔导体.由前面的讨论可知,在静电平衡时,由静电感应产生的感应电荷只分布在导体的外表面上,导体内和空腔中的电场强度处处为零.这就是说,空腔内的整个区域都将不受外电场的影响.这时导体和空腔内部的电势处处相等,构成一个等势体.

此外,我们有时还需要屏蔽电荷激发的电场对外界的影响.这时可采用如图6-7所示的方法,在电荷+q外面放置一个外表面接地的空腔导体.这就使得导体外表面所产生的感应正电荷与从地上来的负电荷中和,使空腔导体外表面不带电,这样,接地的空腔导体内的电荷激发的电场对导体外就不会产生任何影响了.

![](images/page_233_image_3.webp)

<details>
<summary>text_image</summary>

Diagram illustrating magnetic field lines around a toroidal conductor with positive and negative charges, showing field direction and current flow.
</details>

图 6-6 用空腔导体屏蔽外电场

![](images/page_233_image_5.webp)

<details>
<summary>text_image</summary>

+q
</details>

图 6-7 接地空腔导体屏蔽内电场

综上所述,空腔导体(无论接地与否)将使空腔内空间不受外电场的影响,而接地空腔导体将使外部空间不受空腔内电场的影响.这就是空腔导体的静电屏蔽作用.

在实际工作中,常用编织得相当紧密的金属网来代替金属壳体.例如,高压设备周围的金属网,校测电子仪器的金属网屏蔽室都能起到静电屏蔽的作用.

利用静电平衡条件下空腔导体是等势体以及静电屏蔽的道理,人们可在高压输电线路上进行带电维修和检测等工作.我们设想若工作人员没有采取防护措施登上数十米高的铁塔,接近特高压直流输电线(如800 kV)时,人体通过铁塔与大地相连接,人体与高压线间有非常大的电势差,因而它们之间存在很强的电场,电场能使人体周围空气电离而放电,从而危及人体安全.然而,利用空腔导体屏蔽外电场的原理,工作人员穿上用细铜丝(或导电纤维)和纤维编织制成的

导电性能良好的工作服(通常也叫屏蔽服、均压服),使之构成一导体网壳.这就相当于把人体置于空腔导体内部,使电场不能深入到人体,从而保证了工作人员的人身安全.即使在工作人员接触电线的瞬间,放电也只在手套与电线之间发生.之后,人体与电线便有了相同的电势,检修人员就可以在不停电的情况下,安全地、自由地在特高压输电线上工作了.此外,即使输电线通过的是交流电,在输电线周围存在很强的交变电磁场,但电磁场所产生的感应电流也只在屏蔽服上流过,从而也能避免感应电流对人体的危害.

![](images/page_233_image_11.webp)

<details>
<summary>natural_image</summary>

Close-up of a mechanical assembly with tangled wires and components (no visible text or symbols)
</details>

检修人员身穿屏蔽服在 800 kV
特高压输电线上检修

例

![](images/page_234_image_4.webp)

有一外半径  $R_{1}$  为 10 cm，内半径  $R_{2}$  为 7 cm 的金属球壳，在球壳中放一半径  $R_{3}$  为

5 cm的同心金属球(图6-8).若使球壳和球均带有 $q=10^{-8}$ C的正电荷,问两球体上的电荷如何分布?球心的电势为多少?

解 为了计算球心的电势,必须先计算出各点的电场强度.由于在所讨论的范围内,电场具有球对称性,因此可用高斯定理计算各点的电场强度.

先从球内开始.如取以  $r<R_{3}$  的球面  $S_{1}$  为高斯面,则由导体的静电平衡条件知,球内的电场强度为

$$
E _ {1} = 0 \quad (r <   R _ {3}) \tag {1}
$$

在球与球壳之间,作  $R_{3}<r<R_{2}$  的球面  $S_{2}$  为高斯面,在此高斯面内的电荷仅是半径为  $R_{3}$  的球上的电荷+q.由高斯定理,得

![](images/page_234_image_11.webp)

<details>
<summary>text_image</summary>

S₄
S₂
+q
S₁
R₃
R₁
R₂
</details>

图6-8

$$
\oint_ {S _ {2}} E _ {2} \cdot \mathrm{d} S = E _ {2} \cdot 4 \pi r ^ {2} = \frac {q}{\varepsilon_ {0}}
$$

则球与球壳间的电场强度为

$$
E _ {2} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{r ^ {2}} \quad (R _ {3} <   r <   R _ {2}) \tag {2}
$$

而对于所有  $R_{2}<r<R_{1}$  的球面  $S_{3}$  上的各点，由静电平衡条件知其电场强度应为零，即

$$
E _ {3} = 0 \quad (R _ {2} <   r <   R _ {1}) \tag {3}
$$

由高斯定理可知,球面  $S_{3}$  内所含有电荷的代数和  $\sum q=0$ . 已知球的电荷为 +q, 所以球壳的内表面上的电荷必为 -q. 这样, 球壳的外表面上的电荷就应是 +2q.

再在球壳外面取 $r > R_{1}$ 的球面 $S_{4}$ 为高斯面，在此高斯面内含有的电荷为 $\sum q = q - q + 2q = 2q$. 所以由高斯定理可得 $r > R_{1}$ 处的电场强度为

$$
E _ {4} = \frac {1}{4 \pi \varepsilon_ {0}} \frac {2 q}{r ^ {2}} \quad (r > R _ {1}) \tag {4}
$$

由电势的定义式(5-27)，球心 O 的电势为

$$
V _ {0} = \int_ {0} ^ {\infty} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = \int_ {0} ^ {R _ {3}} \boldsymbol {E} _ {1} \cdot \mathrm{d} \boldsymbol {l} + \int_ {R _ {3}} ^ {R _ {2}} \boldsymbol {E} _ {2} \cdot \mathrm{d} \boldsymbol {l} + \int_ {R _ {2}} ^ {R _ {1}} \boldsymbol {E} _ {3} \cdot \mathrm{d} \boldsymbol {l} + \int_ {R _ {1}} ^ {\infty} \boldsymbol {E} _ {4} \cdot \mathrm{d} \boldsymbol {l}
$$

把式(1)、式(2)、式(3)、式(4)代入上式,可得

$$
\begin{array}{l} V _ {o} = 0 + \int_ {R _ {3}} ^ {R _ {2}} \frac {1}{4 \pi \varepsilon_ {0}} \frac {q}{r ^ {2}} \mathrm{d} r + 0 + \int_ {R _ {1}} ^ {\infty} \frac {1}{4 \pi \varepsilon_ {0}} \frac {2 q}{r ^ {2}} \mathrm{d} r \\ = \frac {q}{4 \pi \varepsilon_ {0}} \left(\frac {1}{R _ {3}} - \frac {1}{R _ {2}} + \frac {2}{R _ {1}}\right) \\ \end{array}
$$

将已知数据代入上式,有

$$
V _ {o} = 9 \times 1 0 ^ {9} \times 1 0 ^ {- 8} \times \left(\frac {1}{0 . 0 5} - \frac {1}{0 . 0 7} + \frac {2}{0 . 1}\right) \mathrm{V} = 2. 3 1 \times 1 0 ^ {3} \mathrm{V}
$$

## 6-2 静电场中的电介质

静电场与物质的相互作用,既表现在静电场对物质的影响,也表现在物质对静电场的影响.前一节我们主要讨论了静电场中的导体对电场的影响,这一节在讨论电介质对静电场的影响以后,再讨论电介质的极化机理、电极化强度的概念以及极化电荷与自由电荷的关系.

## 一、电介质对电场的影响 相对电容率

从第五章第5-3节的例4中式(2)已知,在真空中,两无限大电荷面密度分别为 $+\sigma$ 和 $-\sigma$ 的平行平板之间的电场强度为 $E_{0}=\sigma/\varepsilon_{0}$ ,其中 $\varepsilon_{0}$ 为真空电容率.现若维持两板上的电荷面密度 $\sigma$ 不变,而在两板之间充满均匀的各向同性的电介质①,则从实验测得两板间电场强度E的值仅为真空时两板间电场强度 $E_{0}$ 的 $1/\varepsilon_{\mathrm{r}}(\varepsilon_{\mathrm{r}}>1)$ ,即

$$
E = \frac {E _ {0}}{\varepsilon_ {\mathrm{r}}} \tag {6-2}
$$

式中 $\varepsilon_{\mathrm{r}}$ 叫做电介质的相对电容率. 相对电容率 $\varepsilon_{\mathrm{r}}$ 与真空电容率 $\varepsilon_0$ 的乘积 $\varepsilon_0\varepsilon_{\mathrm{r}} = \varepsilon$ 就叫做电容率②. 几种常见电介质的相对电容率见第6-4节的表6-2.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 各个方向物理性质都相同的物质叫做各向同性物质；否则，就叫做各向异性物质，如晶体。本章讨论各向同性电介质。</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 按2019年全国科学技术名词审定委员会公布的物理学名词，$\varepsilon$、$\varepsilon_0$和$\varepsilon_{\mathrm{r}}$分别又称为介电常量、真空介电常量和相对介电常量（为不推荐用名）.</span></small>

## 二、电介质的极化

从物质的微观结构来看,金属中存在自由电子,它们在外电场作用下可在金属中作定向运动;而在构成电介质的分子中,电子和原子核结合得较为紧密,电子处于束缚状态,所以,在电介质内几乎不存在自由电子(或正离子).当把电介质放到外电场中时,电介质中的电子等带电粒子,也只能在电场力的作用下作微观的相对位移.只有在击穿的情形下,电介质中的一些电子才被解除束缚而作宏观定向运动,使电介质丧失绝缘性.这就是电介质和导体在电学性能上的主要区别.

电介质可分成两类:有些材料,如氢、甲烷、石蜡、聚苯乙烯等,它们的分子正、负电荷中心在无外电场时是重合的,这种分子叫做无极分子(图6-9);有些材料,如水、有机玻璃、纤维素、聚氯乙烯等,即使在外电场不存在时,它们的分子正、负电荷中心也是不重合的,这种分子相当于一个有着固有电偶极矩的电偶极子,所以这种分子叫做有极分子(图6-10).表6-1列出了几种分子的电偶极矩.下面分别对无极分子和有极分子予以讨论.

![](images/page_236_image_5.webp)

<details>
<summary>chemical</summary>

Molecular structure diagram showing a central carbon atom bonded to four hydrogen atoms and one methyl group
</details>

图 6-9 甲烷分子正、负电荷中心重合

![](images/page_236_image_7.webp)

<details>
<summary>chemical</summary>

Hydrogen bond diagram showing oxygen ion (O²⁻) and hydrogen ions (H⁺) with bond angles and pressure points
</details>

图 6-10 水分子正、负电荷中心不重合,相当于一个电偶极子

表 6-1 几种分子的电偶极矩

| 分子 | 电偶极矩/$(10^{-30} \text{ C} \cdot \text{m})$ | 分子 | 电偶极矩/$(10^{-30} \text{ C} \cdot \text{m})$ |
| --- | --- | --- | --- |
| HCl | 3.43 | $SO_{2}$ | 5.30 |
| CO | 0.40 | $NH_{3}$ | 5.0 |
| $H_{2}O$ | 6.20 | $CO_{2}, H_{2}, CCl_{4}$ | 0 |

## 1. 无极分子

如图6-11(b)所示,在外电场E的作用下,无极分子中的正、负电荷将偏离原来的位置,正、负电荷中心将产生相对位移 $r_{0}$ [图6-11(c)],位移的大小与电场强度大小有关.这时,每个分子可以看作一个电偶极子.电偶极子的电偶极矩p的方向和外电场E的方向将大体一致,这种电偶极矩叫做诱导电偶极矩.这样,在电介质内,如果电介质的密度是均匀的,任一小体积内所含有的异号电荷数量相等,即电荷体密度仍然保持为零.但在电介质与外电场垂直的两个表面上却要分别出现正电荷和负电荷[图6-11(e)].必须注意,这种正电荷或负电荷是不能用诸如接地之类的导电方法使它们脱离电介质中原子核的束缚而单独存在的,所以把它们叫做极化电荷或束缚电荷,以与自由电荷相区别.这种在外电场作用下电介质表面产生极化电荷的现象,叫做电介质的极化现象.

![](images/page_237_image_4.webp)

图 6-11 无极分子介质的极化

(a) $E = 0$ 时，正负电荷中心重合；(b)在外电场中，正、负电荷中心发生相对位移；

(c) 在外电场中的无极分子等效为一个电偶极子；(d) 无极分子的电偶极矩趋于

外电场方向；(e) 电介质表面出现极化电荷

当外电场撤销后,无极分子的正、负电荷中心一般又将重合而恢复原状,极化现象也随之消失.

## 2. 有极分子

对于由有极分子构成的电介质来说,产生极化的过程则与上述无极分子的极化过程有所不同.虽然每个分子都可当作一个电偶极子,并有一定的

固有电偶极矩,但在没有外电场的情况下,由于分子的热运动,电介质中各电偶极子的电偶极矩的排列是无序的,所以电介质对外不呈现电性[图6-12(a)].在有外电场作用的情况下,电偶极子都要受到力矩 $(M=p\times E)$ 的作用.在此力矩的作用下,电介质中各电偶极子的电偶极矩将转向外电场的方向[图6-12(b)].我们在第5-9节已讨论过只有当电偶极矩p的方向与外电场的电场强度E的方向相同时,作用于电偶极子的力矩才为零,电偶极子才处于稳定平衡状态.然而,由于分子的热运动,各电偶极矩并不能十分整齐地依照外电场的方向排列起来.尽管如此,对整个电介质来说,如果电介质是均匀的,则在电介质表面上,也还是有极化电荷出现的[如图6-12(c)、(d)所示的匀强电场中的两垂直于电场方向的表面].若撤去外电场,由于分子的热运动,这些电偶极子的电偶极矩的排列又将变成无序状态了.

![](images/page_238_image_3.webp)

<details>
<summary>flowchart</summary>

```mermaid
graph LR
  A["Node 1"] --> B["Node 2"]
  C["Node 3"] --> D["Node 4"]
  E["Node 5"] --> F["Node 6"]
  G["Node 7"] --> H["Node 8"]
  I["Node 9"] --> J["Node 10"]
  K["Node 11"] --> L["Node 12"]
  M["Node 13"] --> N["Node 14"]
  O["Node 15"] --> P["Node 16"]
  Q["Node 17"] --> R["Node 18"]
  S["Node 19"] --> T["Node 20"]
  U["Node 21"] --> V["Node 22"]
  W["Node 23"] --> X["Node 24"]
  Y["Node 25"] --> Z["Node 26"]
  AA["Node 27"] --> AB["Node 28"]
  AC["Node 29"] --> AD["Node 30"]
  AE["Node 31"] --> AF["Node 32"]
  AG["Node 33"] --> AH["Node 34"]
  AI["Node 35"] --> AJ["Node 36"]
  AK["Node 37"] --> AL["Node 38"]
  AM["Node 39"] --> AN["Node 40"]
  AO["Node 41"] --> AP["Node 42"]
  AQ["Node 43"] --> AR["Node 44"]
  AS["Node 45"] --> AT["Node 46"]
  AU["Node 47"] --> AV["Node 48"]
  AW["Node 49"] --> AX["Node 50"]
  A --> B
  B --> C
  C --> D
  D --> E
  E --> F
  F --> G
  G --> H
  H --> I
  I --> J
  J --> K
  K --> L
  L --> M
  M --> N
  N --> O
  O --> P
  P --> Q
  Q --> R
  R --> S
  S --> T
  T --> U
  U --> V
  V --> W
  W --> X
  X --> Y
  Y --> Z
  Z --> AA
  AA --> AB
  AB --> AC
  AC --> AD
  AD --> AE
  AE --> AF
  AF --> AG
  AG --> AH
  AH --> AI
  AI --> AJ
  AJ --> AK
  AK --> AL
  AL --> AM
  AM --> AN
  AN --> AO
  AO --> AP
  AP --> AQ
  AQ --> AR
  AR --> AS
  AS --> AT
```
</details>

(a)

![](images/page_238_image_5.webp)

(b)

![](images/page_238_image_7.webp)

<details>
<summary>flowchart</summary>

```mermaid
graph LR
  Input["Input"] --> State1["State 1"]
  State1 --> Output["Output (E)"]
  State2["State 2"] --> State3["State 3"]
  State3 --> Output
```
</details>

(c)

![](images/page_238_image_9.webp)

<details>
<summary>text_image</summary>

Diagram showing electric field lines with labeled positive and negative charges, likely from a physics or electromagnetism context.
</details>

(d)

图 6-12 有极分子介质的极化

(a) E=0 时,有极分子的无序排列;(b) 在外电场中,有极分子受到力矩作用;

(c) 在外电场中,有极分子趋于沿外电场方向排列;(d) 电介质表面出现极化电荷

综上所述,在静电场中,虽然不同电介质极化的微观机理不尽相同,但是在宏观上,都表现为在电介质表面上出现极化面电荷,即产生极化现象(在不均匀电介质内部还会出现极化体电荷).所以,在静电学范围内,我们如果不去更深入地讨论电介质的极化机理,就不需要把这两类电介质分开讨论.

## 3. 电晕现象

在潮湿或阴雨的日子里,高压输电线(如 220 kV、550 kV 等)附近常可看到有淡蓝色辉光的放电现象,这称为电晕现象.关于电晕现象的产生可作如下定性解释.阴雨天气的大气中存在着较多的水分子,水分子是具有固有电偶极矩的有极分子.此外,由第 5-3 节的例 3 可知,长直带电的输电线附近的电场是非均匀电场.水分子在此非均匀电场的作用下,一方面要使其固有电偶极矩转向外电场方向,同时还要向输电线移动(参见第 5-8 节),从而凝聚在输电线的表面上形成细小的水滴.由于重力和电场力的共同作用,水滴的形状因而变长并出现尖端.而带电水滴的尖端附近的电场强度特别大,可使大气中的气体分子电离,以致形成放电现象.这就是在阴雨天常看到高压输电线附近有淡蓝色辉光,即出现

电晕现象的原因①.

## 三、电极化强度

在电介质中任取一宏观小体积 $\Delta V$，在没有外电场时，电介质未被极化，此小体积中所有分子的电偶极矩 $p$ 的矢量和为零，即 $\sum p = 0$。当外电场存在时，电介质将被极化，此小体积中分子电偶极矩 $p$ 的矢量和将不为零，即 $\sum p \neq 0$。外电场越强，分子电偶极矩的矢量和越大。因此，我们用单位体积中分子电偶极矩的矢量和来表示电介质的极化程度，有

$$
P = \frac {\sum p}{\Delta V}
$$

式中 P 叫做电极化强度, 它的单位是  $C \cdot m^{-2}$ . 如果电介质中各处的 P 均相同, 则这种电介质是被均匀极化了.

电介质极化时,极化的程度越高(即 P 越大),电介质表面上的极化电荷面密度  $\sigma'$  也越大.它们之间的关系是怎样的呢?我们仍以电荷面密度分别为  $+\sigma_{0}$

和 $-\sigma_{0}$ 的两平行平板间充满均匀电介质为例来进行讨论.

如图 6-13 所示, 在电介质中取一长为 l、底面积为  $\Delta S$  的柱体, 柱体两底面的极化电荷面密度分别为  $-\sigma'$  和  $+\sigma'$ . 柱体内所有整齐排列的分子电偶极矩的矢量和的大小为

$$
\Sigma p = \sigma^ {\prime} \Delta S l
$$

因此,由电极化强度的定义可知,电极化强度的大小为

![](images/page_239_image_12.webp)

<details>
<summary>text_image</summary>

P
ΔS
l
-σ'
+σ'
-σ₀
+σ'
</details>

图 6-13 电极化强度与极化电荷面密度的关系

$$
P = \frac {\sum p}{\Delta V} = \frac {\sigma^ {\prime} \Delta S l}{\Delta S l} = \sigma^ {\prime} \tag {6-3}
$$

上式表明,两平行平板间电介质的电极化强度的大小,与电介质表面极化电荷面密度的大小相等.

## 四、极化电荷与自由电荷的关系

如图 6-14 所示, 在两无限大平行平板之间放入电介质, 两板上自由电荷的电荷面密度分别为 $\pm \sigma_0$。在放入电介质以前，自由电荷在两板间激发的电场强度 $E_0$ 的值为 $E_0 = \sigma_0 / \varepsilon_0$。当两板间充满电介质后，如两板上的 $\pm \sigma_0$ 保持不变，则电介质由于极化，就在它的两个垂直于 $E_0$ 的表面上分别出现正、负极化电荷，其电荷面密度为 $\sigma'$。极化电荷建立的电场强度 $E'$ 的值为 $E' = \sigma'/\varepsilon_0$。电介质中的电场强度 $E$ 应为

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 较详细的讨论可参阅马文蔚等主编《物理学原理在工程技术中的应用》(第四版)之“高压输电线的电晕放电”.</span></small>

$$
\boldsymbol {E} = \boldsymbol {E} _ {0} + \boldsymbol {E} ^ {\prime}
$$

![](images/page_240_image_4.webp)

<details>
<summary>text_image</summary>

+σ₀
-σ'
d
εᵣ
E
E₀
E'
+σ′
-σ₀
</details>

图6-14 电介质中的电场强度 $\pmb{E}$ 是自由电荷电场强度$\pmb{E}_0$ 与极化电荷电场强度 $E^{\prime}$ 的叠加

考虑到  $E'$  的方向与  $E_{0}$  的方向相反, 以及 E 与  $E_{0}$  的关系式(6-2), 可得电介质中电场强度 E 的值为

$$
E = E _ {0} - E ^ {\prime} = \frac {E _ {0}}{\varepsilon_ {\mathrm{r}}}
$$

有 $E^{\prime} = \frac{\varepsilon_{\mathrm{r}} - 1}{\varepsilon_{\mathrm{r}}} E_{0}$

从而可得 $\sigma^{\prime} = \frac{\varepsilon_{\mathrm{r}} - 1}{\varepsilon_{\mathrm{r}}} \sigma_{0}$ (6-4a)

由于 $Q_{0} = \sigma_{0}S, Q^{\prime} = \sigma^{\prime}S$ ，故上式亦可写成

$$
Q ^ {\prime} = \frac {\varepsilon_ {\mathrm{r}} - 1}{\varepsilon_ {\mathrm{r}}} Q _ {0} \tag {6-4b}
$$

式(6-4a)给出了在两平板间电介质中,极化电荷的电荷面密度  $\sigma'$  与自由电荷的电荷面密度  $\sigma_{0}$  和电介质的相对电容率  $\varepsilon_{r}$  之间的关系.大家知道,电介质的  $\varepsilon_{r}$  总是大于1的,所以  $\sigma'$  总比  $\sigma_{0}$  要小.

将  $E_{0}=\sigma_{0}/\varepsilon_{0}, E=E_{0}/\varepsilon_{r}$  以及  $\sigma^{\prime}=P$  代入式(6-4a)，可得电介质中电极化强度 P 与电场强度 E 之间的关系为

$$
P = \left(\varepsilon_ {\mathrm{r}} - 1\right) \varepsilon_ {0} E
$$

写成矢量有

$$
P = (\varepsilon_ {\mathrm{r}} - 1) \varepsilon_ {0} E \tag {6-5}
$$

尽管这里的式(6-5)是从两平板间电介质的特殊情形下得到的,但它对于各向同性的电介质均适用.式(6-5)表明:电介质中的 P 与 E 呈线性关系.如取  $\chi_{e}=\varepsilon_{r}-1$ , 上式亦为

$$
P = \chi_ {\mathrm{e}} \varepsilon_ {0} E
$$

式中 $\chi_{e}$ 称为电介质的电极化率.

顺便指出,上面讨论的是电介质在静电场中极化的情形.在交变电场中,情形就有些不同.以有极分子为例,由于电偶极子的转向需要时间,在外电场变化频率较低时,电偶极子还来得及跟上电场的变化而不断转向,故  $\varepsilon_{r}$  的值和在恒定电场下的数值相比差别不大.但当频率大到某一程度时,电偶极子就来不及跟随电场方向的改变而转向,这时相对电容率  $\varepsilon_{r}$  就要下降.所以在高频条件下,电介质的相对电容率  $\varepsilon_{r}$  是和外电场的频率 f 有关的.

## 6-3 电位移 有电介质时的高斯定理

上一章我们只研究了真空中静电场的高斯定理.当静电场中有电介质时,在

高斯面内不仅会有自由电荷,而且还会有极化电荷.这时,高斯定理应有些什么变化呢?

我们仍以两平行带电平板间充满均匀电介质为例来进行讨论.在如图6-15所示的情形中，取一闭合的正柱面作为高斯面，高斯面的两端面与极板平行，其中一个端面在电介质内，端面的面积为S.设平板上的自由电荷的电荷面密度

![](images/page_241_image_10.webp)

<details>
<summary>text_image</summary>

高斯面S
+σ₀
-σ'
D
P
E
+σ'
-σ₀
</details>

图 6-15 有电介质时的高斯定理

为  $\sigma_{0}$ ，电介质表面上的极化电荷的电荷面密度为  $\sigma'$ 。对此高斯面来说，由高斯定理，有

$$
\oint_ {S} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} = \frac {1}{\varepsilon_ {0}} (Q _ {0} - Q ^ {\prime}) \tag {6-6}
$$

式中 $Q_{0}$ 和 $Q^{\prime}$ 分别为 $Q_{0} = \sigma_{0}S$ 和 $Q^{\prime} = \sigma^{\prime}S.$ 我们不希望在式(6-6)中出现极化电荷，由式(6-4b)可知 $Q_{0} - Q^{\prime} = Q_{0} / \varepsilon_{\mathrm{r}}$ ，把它代入上式有

$$
\oint_ {S} \boldsymbol {E} \cdot \mathrm{d} S = \frac {Q _ {0}}{\varepsilon_ {0} \varepsilon_ {\mathrm{r}}}
$$

或 $\oint_{S} \varepsilon_{0} \varepsilon_{\mathrm{r}} E \cdot \mathrm{d} S = Q_{0} \tag{6-7a}$

现在不妨令

$$
D = \varepsilon_ {0} \varepsilon_ {\mathrm{r}} E = \varepsilon E \tag {6-8}
$$

式中  $\varepsilon_{0}\varepsilon_{r}=\varepsilon$  为电介质的电容率.那么式(6-7a)可写成

$$
\oint_ {S} \boldsymbol {D} \cdot \mathrm{d} \boldsymbol {S} = Q _ {0} \tag {6-7b}
$$

式中 D 称为电位移，它的单位为  $C \cdot m^{-2}$ ，而  $\oint_{S} D \cdot dS$  则是通过任意闭合曲面 S 的电位移通量.

式(6-7b)虽是从两平行带电平板间充有电介质这一情形得出的,但可以证明在一般情况下它也是正确的.所以,有电介质时的高斯定理可叙述为:在静电场中,通过任意闭合曲面的电位移通量等于该闭合曲面内所包围的自由电荷的代数和,其数学表达式为

$$
\oint_ {S} \boldsymbol {D} \cdot \mathrm{d} \boldsymbol {S} = \sum_ {i = 1} ^ {n} Q _ {0 i} \tag {6-9}
$$

由式(6-9)可以看出,通过闭合曲面的电位移通量只和自由电荷联系在一起.

在电场中放入电介质以后,电介质中电场强度的分布既和自由电荷分布有关,又和极化电荷分布有关,而极化电荷分布常是很复杂的.现在引入电位移这一物理量后,电介质高斯定理只与自由电荷有关了,所以用式(6-9)来处理电介质中电场的问题就比较简单.但要注意,从描述有电介质时的电场规律来说,$D$ 只是一个辅助矢量.在我们的教学范围内,描述电场基本性质的物理量仍是电场强度 $E$ 和电势 $V$.若把一试验电荷 $q_{0}$ 放到电场中去,决定它受力的是电场强度 $E$,而不是电位移 $D$.①

下面简述一下电介质中电场强度 E、电极化强度 P 和电位移 D 之间关系.从电位移和电场强度的关系

$$
D = \varepsilon_ {0} \varepsilon_ {\mathrm{r}} E
$$

及式(6-5)

$$
P = (\varepsilon_ {\mathrm{r}} - 1) \varepsilon_ {0} E
$$

可得

$$
\boldsymbol {D} = \boldsymbol {P} + \varepsilon_ {0} \boldsymbol {E}
$$

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 有关电介质应用的一个例子,可参阅马文蔚等主编《物理学原理在工程技术中应用》(第四版)之“宇宙飞船中燃料的控制”.</span></small>

上式表明 $D$ 是两个矢量之和. 可见, $D$ 是在考虑了电介质极化这个因素的情形下, 被用来简化对电场规律的描述和应用的.

例1

![](images/page_243_image_4.webp)

把一块相对电容率  $\varepsilon_{r}=3$  的电介质, 放在间距  $d=1\ mm$  的两平行带电平板之间. 放入之前, 两板间的电势差是 1000 V. 若放入电介质后两平板上的电荷面密度保持不变, 试求两板间电介质内的电场强度 E、电极化强度 P、平板和电介质的电荷面密度、电介质内的电位移 D.

解放入电介质前,两板间的电场强度为

$$
E _ {0} = \frac {U}{d} = 1 0 ^ {3} \mathrm{kV} \cdot \mathrm{m} ^ {- 1}
$$

放入电介质后,电介质中的电场强度为

$$
E = \frac {E _ {0}}{\varepsilon_ {\mathrm{r}}} = 3. 3 3 \times 1 0 ^ {2} \mathrm{kV} \cdot \mathrm{m} ^ {- 1}
$$

由式(6-5)知,电介质的电极化强度为

$$
P = (\varepsilon_ {\mathrm{r}} - 1) \varepsilon_ {0} E = 5. 8 9 \times 1 0 ^ {- 6} \mathrm{C} \cdot \mathrm{m} ^ {- 2}
$$

无论两板间是否放入电介质,两板上自由电荷的电荷面密度的值均为

$$
\sigma_ {0} = \varepsilon_ {0} E _ {0} = 8. 8 5 \times 1 0 ^ {- 6} \mathrm{C} \cdot \mathrm{m} ^ {- 2}
$$

由式(6-3)，电介质中极化电荷的电荷面密度的值为

$$
\sigma^ {\prime} = P = 5. 8 9 \times 1 0 ^ {- 6} \mathrm{C} \cdot \mathrm{m} ^ {- 2}
$$

根据式(6-8)，电介质中的电位移为

$$
D = \varepsilon_ {0} \varepsilon_ {\mathrm{r}} E = \varepsilon_ {0} E _ {0} = \sigma_ {0} = 8. 8 5 \times 1 0 ^ {- 6} \mathrm{C} \cdot \mathrm{m} ^ {- 2}
$$

例2

![](images/page_243_image_19.webp)

图6-16所示由半径为 $R_{1}$ 的长直圆柱导体和同轴的半径为 $R_{2}$ 的薄导体圆筒组成，在长直导体与导体圆筒之间充以相对电容率为 $\varepsilon_{\mathrm{r}}$ 的电介质.设长直导体和圆筒沿轴线方向的电荷线密度分别为 $+\lambda$ 和 $-\lambda$.求:（1）电介质中的电场强度、电位移和电极化强度；（2）电介质内、外表面的极化电荷的电荷面密度

解（1）由于电荷分布是均匀对称的，所以电介质中的电场也是柱对称的，电场强度的方向沿柱面的径矢方向。作一与圆柱导体同轴的柱形高斯面，其半径为 $r(R_{1} < r < R_{2})$ 、长为 $l$ 。因为电介质中的电位移 $\pmb{D}$ 与柱形高斯面的两底面的法线垂直，所以通过这两底面的电位移通量为零。根据电介质中的高斯定理，有

$$
\oint_ {S} \boldsymbol {D} \cdot \mathrm{d} \boldsymbol {S} = \lambda l
$$

即

$$
D \cdot 2 \pi r l = \lambda l
$$

![](images/page_244_image_2.webp)

图6-16

得

$$
D = \frac {\lambda}{2 \pi r} \tag {1}
$$

由  $E=D/\varepsilon_{0}\varepsilon_{r}$  得, 电介质中的电场强度为

$$
E = \frac {\lambda}{2 \pi \varepsilon_ {0} \varepsilon_ {\mathrm{r}} r} \quad (R _ {1} <   r <   R _ {2}) \tag {2}
$$

电介质中的电极化强度为

$$
P = (\varepsilon_ {\mathrm{r}} - 1) \varepsilon_ {0} E = \frac {\varepsilon_ {\mathrm{r}} - 1}{2 \pi \varepsilon_ {\mathrm{r}} r} \lambda
$$

或将式(1)和式(2)代入 $P = D - \varepsilon_0E$ ，也可以得到相同的结果.

(2) 由式(2)可知,电介质两表面处的电场强度分别为

$$
E _ {1} = \frac {\lambda}{2 \pi \varepsilon_ {0} \varepsilon_ {\mathrm{r}} R _ {1}} \quad (r = R _ {1})
$$

和

$$
E _ {2} = \frac {\lambda}{2 \pi \varepsilon_ {0} \varepsilon_ {\mathrm{r}} R _ {2}} \quad (r = R _ {2})
$$

所以,电介质两表面的极化电荷的电荷面密度的值分别为

$$
- \sigma_ {1} ^ {\prime} = (\varepsilon_ {\mathrm{r}} - 1) \varepsilon_ {0} E _ {1} = (\varepsilon_ {\mathrm{r}} - 1) \frac {\lambda}{2 \pi \varepsilon_ {\mathrm{r}} R _ {1}}
$$

$$
\sigma_ {2} ^ {\prime} = (\varepsilon_ {\mathrm{r}} - 1) \varepsilon_ {0} E _ {2} = (\varepsilon_ {\mathrm{r}} - 1) \frac {\lambda}{2 \pi \varepsilon_ {\mathrm{r}} R _ {2}}
$$

## 6-4 电容 电容器

电容是电学中的一个重要物理量,它反映了导体贮存电荷和贮存电能的本领.这一节我们先讨论孤立导体①的电容,然后讨论电容器及其电容,最后讨论电容器的连接.

## 一、孤立导体的电容

在真空中,有一个带有电荷 Q 的孤立导体,其电势 V(相对于无限远处的零电势而言)正比于所带的电荷 Q,而且还与导体的形状和尺寸有关.例如,在真空中,有一半径为 R、电荷为 Q 的球形孤立导体,它的电势为

$$
V = \frac {1}{4 \pi \varepsilon_ {0}} \frac {Q}{R}
$$

从上式可以看出,当电势一定时,球的半径越大,它所带电荷也越多.然而,当此球形孤立导体的半径一定时,它所带的电荷若增加一倍,则其电势也相应地增加一倍,但Q/V却是一个常量.上述结果虽然是对球形孤立导体而言的,但对任意形状的孤立导体也是如此.于是,我们把孤立导体所带的电荷Q与其电势V的比值叫做孤立导体的电容,电容的符号为C,则有

$$
C = \frac {Q}{V} \tag {6-10}
$$

由于孤立导体的电势总是正比于电荷,所以它们的比值既不依赖于 V,也不依赖于 Q,仅与导体的形状和尺寸有关.对于在真空中的球形孤立导体来说,其电容为

$$
C = \frac {Q}{V} = \frac {Q}{\frac {1}{4 \pi \varepsilon_ {0}} \frac {Q}{R}} = 4 \pi \varepsilon_ {0} R
$$

由上式可以看出,真空中球形孤立导体的电容正比于球的半径.

应当明确,电容是表述导体电学性质的物理量,它与导体是否带电无关,就像导体的电阻与导体是否通有电流无关一样.

在国际单位制中,电容的单位名称为法拉(farad) $^{②}$ ,符号为F.在实际应用

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 如果处在真空中的导体远离其他导体,使它们之间不发生电的影响,则这种处于真空中的导体叫做孤立导体.孤立导体也是一种理想模型.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 电容的单位名称法拉是为纪念英国物理学家法拉第而取名的.</span></small>

中,法拉太大,常用微法( $\mu F$ )、皮法(pF)等作为电容的单位,它们之间的关系为

$$
1 \mathrm{F} = 1 0 ^ {6} \mu \mathrm{F} = 1 0 ^ {1 2} \mathrm{pF}
$$

## 二、电容器

我们把两个能够带有等值异号电荷的导体所组成的系统,叫做电容器.电容

器可以贮存电荷,以后将看到电容器充电时可以贮存能量.如图6-17所示,两个导体A、B放在真空中,它们所带的电荷分别为+Q和-Q,如果它们的电势分别为 $V_{1}$ 和 $V_{2}$ ,那么它们之间的电势差则为

$$
U = V _ {1} - V _ {2}
$$

电容器的电容定义为:两导体中任何一个导体所带的电荷(Q)与两导体间电势差U的比值,即

![](images/page_246_image_9.webp)

<details>
<summary>flowchart</summary>

```mermaid
graph LR
  A["A"] -->|+Q| B["B"]
  B -->|-Q| A
  A -->|+Q| B
  B -->|-Q| A
```
</details>

图6-17 两个带有等值异号电荷的导体

$$
C = \frac {Q}{U} \tag {6-11}
$$

导体 A 和 B 常称为电容器的两个电极或极板.

如果电容器的一个极板在无限远处,取无限远处电势为零,则式(6-11)对电容器电容的定义与式(6-10)对孤立导体电容的定义一致.也就是说,孤立导体也可看成电容器的一个极板,而另一极板在无限远处.

电容器是现代电工技术和电子技术中的重要元件,其大小、形状不一,种类繁多,有大到比人还高的巨型电容器,也有小到肉眼无法看见的微型电容器.在超大规模集成电路中, $1\ cm^{2}$ 中可以容纳数以万计的电容器,而随着纳米(nm)材料的发展,现在几十微米级的电容器已经出现,电子技术正日益向微型化发展.同时,电容器的大型化也日趋成熟,人们利用高功率电容器已获得高强度的脉冲激光束,为实现人工控制热核聚变的美好前景提供了条件.

根据不同需要,电容器的形状以及电容器内所填充的电介质也不同.表6-2给出了一些常见的电介质的相对电容率.除空气的相对电容率近似等于1外,其他电介质的相对电容率均大于1.像乙烯等材料,其柔软性好,可卷成体积不大的圆柱形,是制造高电容值电容器的好材料.钛酸锶钡的相对电容率可达 $10^{4}$ ,可用以制造电容特大、体积特小的电容器,从而有助于实现电子设备的小型化.

表 6-2 一些常见电介质的相对电容率和击穿场强(室温)

| 电介质 | 相对电容率 $\varepsilon_r$ | 击穿场强/$(10^3\text{V}\cdot\text{mm}^{-1})$ | 电介质 | 相对电容率 $\varepsilon_r$ | 击穿场强/$(10^3\text{V}\cdot\text{mm}^{-1})$ |
| --- | --- | --- | --- | --- | --- |
| 真空 | 1.000 000 | — | 聚四氟乙烯 | 2.1 | 60 |
| 空气(0°C) | 1.000 59 | 3 | 硼硅酸玻璃 | 5~10 | 10~50 |
| 水 | 80 | — | 石英 | 3.78 | 8 |
| 变压器油 | 2.2~2.5 | 12 | 钛酸锶 | 223 | 8 |
| 瓷器 | 6 | 12 | 钛酸锶钡 | 约$10^4$ | 5~30 |
| 酚醛塑料 | 4.9 | 24 | 纸 | 3.7 | 16 |
| 合成橡胶 | 6.60 | 12 | 涂以石蜡的纸 | 3.5 | 11 |
| 聚苯乙烯 | 3.56 | 24 | 硅铜油 | 2.5 | 15 |

显然,电容器的电容不仅依赖于电容器的形状,而且还和极板间电介质的相对电容率有关.当极板上加一定的电压时,极板间就有一定的电场强度,电压越大,电场强度也越大.当电场强度增大到某一最大值 $E_{b}$ 时,电介质中的分子发生电离,从而使电介质失去绝缘性,这时我们就说电介质被击穿了.电介质能承受的最大电场强度 $E_{b}$ 称为电介质的击穿场强(也称介电强度),此时两极板的电压称为击穿电压 $U_{b}$.对于平行平板电容器来说,击穿场强 $E_{b}$ 与击穿电压 $U_{b}$ 之间的关系为

$$
E _ {\mathrm{b}} = \frac {U _ {\mathrm{b}}}{d}
$$

式中 $d$ 为两极板之间的距离. 表6-2已给出一些电介质的击穿场强. 电介质被击穿的因素很多, 它与材料的物质结构、杂质缺陷、电极形状、电极间电压、环境条件以及电极表面状况有关.

## 例1

平行平板电容器.如图6-18所示,平行平板电容器由两个彼此靠得很近的平行极板A、B所组成,两极板的面积均为S,两极板间距为d,极板间充满相对电容率为 $\varepsilon_{r}$ 的电介质.求此电容器的电容.

解 设两极板分别带有+Q和-Q的电荷,于是每块极板上的电荷面密度为  $\sigma=Q/S$ ,两极板之间的电场为均匀电场,由电介质中的高斯定理可得,极板间的电位移和电场强度为

$$
D = \sigma , \quad E = \frac {\sigma}{\varepsilon_ {0} \varepsilon_ {\mathrm{r}}} = \frac {Q}{\varepsilon_ {0} \varepsilon_ {\mathrm{r}} S}
$$

应当指出,在上面的论述中,我们略去了极板的边缘效应,即把两极板边缘附近的电场仍近似视为均匀电场.这种近似处理的方法是可行的,因为实用的电容

![](images/page_248_image_5.webp)

<details>
<summary>text_image</summary>

A
d
E
B
-σ
</details>

图 6-18 平行平板电容器

器极板间的距离 $d$ 比起极板的线度要小得多, 边缘附近不均匀电场所导致的误差完全可以略去. 于是极板间的电势差为

$$
U = \int_ {A B} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = E d = \frac {Q d}{\varepsilon_ {0} \varepsilon_ {\mathrm{r}} S}
$$

由电容器电容的定义式(6-11)可得,平板电容器的电容为

$$
C = \frac {Q}{U} = \frac {\varepsilon_ {0} \varepsilon_ {r} S}{d}
$$

从上式可见,平行平板电容器的电容与极板的面积成正比,与极板间的距离成反比.电容 C 的大小与电容器是否带电无关,只与电容器本身的结构形状有关.

例如, 图 6-19 所示的示波管中, 偏转电极可视为平行平板空气电容器. 常见的偏转板尺寸为 $3.0 \mathrm{~cm} \times 3.0 \mathrm{~cm}$, 两板间距为 $5.0 \mathrm{~mm}$ 左右, 用上面的电容公式计算可得, 其电容为

$$
C = \frac {\varepsilon_ {0} S}{d} = \frac {8 . 8 5 \times 1 0 ^ {- 1 2} \times 3 . 0 \times 3 . 0 \times 1 0 ^ {- 4}}{5 . 0 \times 1 0 ^ {- 3}} \mathrm{F} = 1. 6 \times 1 0 ^ {- 1 2} \mathrm{F} = 1. 6 \mathrm{pF}
$$

![](images/page_248_image_14.webp)

<details>
<summary>text_image</summary>

电子枪
偏转电极
亮斑
荧光屏
Y
X
X'
Y'
X
Y
- +
</details>

图 6-19 示波管

## 例2

![](images/page_248_image_17.webp)

圆柱形电容器.如图6-16所示,圆柱形电容器是由半径分别为 $R_{1}$ 和 $R_{2}$ 的两同轴圆柱导体面所构成,且圆柱面的长度l比半径 $R_{2}$ 大得多.两圆柱面之间充满相对电容率为 $\varepsilon_{r}$ 的电介质.求此圆柱形电容器的电容.

解 因为 $l >> R_{2}$, 所以可把两圆柱面间的电场看成是无限长圆柱面的电场. 设内、外圆柱面各带有 $+Q$ 和 $-Q$ 的电荷, 则沿轴线方向的电荷线密度 $\lambda = Q / l$. 由本章第6-3节例2已知, 两圆柱面之间距圆柱的轴线为 $r$ 处的电场强度 $E$ 的大小为

$$
E = \frac {\lambda}{2 \pi \varepsilon_ {0} \varepsilon_ {\mathrm{r}} r} = \frac {Q}{2 \pi \varepsilon_ {0} \varepsilon_ {\mathrm{r}} l} \frac {1}{r}
$$

电场强度的方向垂直于圆柱轴线.于是,两圆柱面间的电势差为

$$
U = \int_ {l} E \cdot \mathrm{d} r = \int_ {R _ {1}} ^ {R _ {2}} \frac {Q}{2 \pi \varepsilon_ {0} \varepsilon_ {\mathrm{r}} l} \frac {\mathrm{d} r}{r} = \frac {Q}{2 \pi \varepsilon_ {0} \varepsilon_ {\mathrm{r}} l} \ln \frac {R _ {2}}{R _ {1}}
$$

根据式(6-11)可得,圆柱形电容器的电容为

$$
C = \frac {Q}{U} = \frac {2 \pi \varepsilon_ {0} \varepsilon_ {\mathrm{r}} l}{\ln \frac {R _ {2}}{R _ {1}}} \tag {1}
$$

可见,圆柱面越长,电容 C 越大;两圆柱面间的间隙越小,电容 C 也越大.如果以 d 表示两圆柱面间的间隙,有  $d+R_{1}=R_{2}$ .当  $d<<R_{1}$  时,有

$$
\ln \frac {R _ {2}}{R _ {1}} = \ln \frac {R _ {1} + d}{R _ {1}} \approx \frac {d}{R _ {1}}
$$

于是式(1)可写成

$$
C \approx \frac {2 \pi \varepsilon_ {0} \varepsilon_ {\mathrm{r}} l R _ {1}}{d}
$$

式中 $2\pi R_{1}l$ 为圆柱面的侧面积 $S$ ，则上式又可写成

$$
C \approx \frac {\varepsilon_ {0} \varepsilon_ {r} S}{d} \tag {2}
$$

此即本节例1的平行平板电容器的电容.可见,当两圆柱面之间的间隙远小于圆柱面半径,即 $d<<R_{1}$ 时,圆柱形电容器可当作平行平板电容器.

例如,一种传输视频信号的同轴电缆(图 6-20)中心铜线的半径为 0.3 mm,网状导电层的半径为 1.9 mm,它们之间有相对电容率为 2.3 的塑料绝缘体.运用上面的公式可求得,其单位长度的电容为

$$
\begin{array}{l} C _ {l} = \frac {2 \pi \varepsilon_ {0} \varepsilon_ {\mathrm{r}}}{\ln (R _ {2} / R _ {1})} \\ = \frac {2 \times 3 . 1 4 \times 8 . 8 5 \times 1 0 ^ {- 1 2} \times 2 . 3}{\ln (1 . 9 / 0 . 3)} \mathrm{F} \cdot \mathrm{m} ^ {- 1} \\ \approx 6.9 \times 10^{-11} \text{ F } \cdot \text{m}^{-1} \\ = 6 9 \mathrm{pF} \cdot \mathrm{m} ^ {- 1} \\ \end{array}
$$

![](images/page_249_image_17.webp)

<details>
<summary>natural_image</summary>

Close-up of a black and white electrical cable with a metallic connector (no visible text or symbols)
</details>

图 6-20 同轴电缆

## 例 3

![](images/page_250_image_3.webp)

球形电容器. 球形电容器是由半径分别为 $R_{1}$ 和 $R_{2}$ 的两个同心金属球壳所组成的 (图6-21). 设内球壳带正电 $(+Q)$, 外球壳带负电 $(-Q)$, 内、外球壳之间的电势差为 $U$. 由高斯定理可求得, 两球壳之间点 $P$ 的电场强度为

$$
E = \frac {Q}{4 \pi \varepsilon_ {0} r ^ {2}} e _ {r} \quad (R _ {1} <   r <   R _ {2})
$$

所以,两球壳之间的电势差为

$$
U = \int_ {l} E \cdot \mathrm{d} l = \frac {Q}{4 \pi \varepsilon_ {0}} \int_ {R _ {1}} ^ {R _ {2}} \frac {\mathrm{d} r}{r ^ {2}} = \frac {Q}{4 \pi \varepsilon_ {0}} \left(\frac {1}{R _ {1}} - \frac {1}{R _ {2}}\right)
$$

于是,由电容器电容的定义式(6-11)可求得,球形电容器的电容为

$$
C = \frac {Q}{U} = 4 \pi \varepsilon_ {0} \left(\frac {R _ {1} R _ {2}}{R _ {2} - R _ {1}}\right)
$$

![](images/page_250_image_10.webp)

<details>
<summary>text_image</summary>

+Q
R₁
r
R₂
p
-Q
</details>

图 6-21 球形电容器

顺便指出，当 $R_{2}, R_{1} >> R_{2} - R_{1}$ 时，$C \approx 4\pi \varepsilon_{0} R_{2}^{2} / (R_{2} - R_{1})$。另如 $R_{2} \to \infty$，则有

$$
C = 4 \pi \varepsilon_ {0} R _ {2}
$$

此即前述球形孤立导体的电容.

例如,辉光球(图 6-22)有时也可看成一个球形电容器,一般情况下其外半径为几十厘米,内半径为厘米量级.由球形电容器公式可算出,其电容为  $10^{-10}$  F 的量级.

![](images/page_250_image_16.webp)

<details>
<summary>natural_image</summary>

Circular abstract pattern with radial branching structure, resembling a stylized brain or neural network (no text or symbols)
</details>

图 6-22 辉光球

## 例4

![](images/page_250_image_19.webp)

设有两根半径都为 $R$ 的平行长直导线，它们的中心之间相距为 $d$ ，且 $d >> R$ .求长直导线单位长度的电容.

解 如图 6-23 所示, 设导线 A、B 间的电势差为 U, 它们的电荷线密度分别为 +λ 和 -λ. 由第 5-3 节的例 3 可知, 两导线中心 OO' 连线上, 距 O 为 x 处点 P 的电场强度 E 的大小为

![](images/page_251_image_3.webp)

<details>
<summary>text_image</summary>

+λ
O
A
2R
x
U
P
E
d-x
O
-λ
B
x
</details>

图6-23

$$
E = \frac {1}{2 \pi \varepsilon_ {0}} \left(\frac {\lambda}{x} + \frac {\lambda}{d - x}\right) \quad (R <   x <   d - R)
$$

E 的方向沿 x 轴正向, 而导线内部 E=0. 两导线之间的电势差为

$$
\begin{array}{l} U = \int_ {l} E \cdot \mathrm{d} l = \int_ {R} ^ {d - R} E \mathrm{d} x \\ = \frac {\lambda}{2 \pi \varepsilon_ {0}} \int_ {R} ^ {d - R} \left(\frac {1}{x} + \frac {1}{d - x}\right) \mathrm{d} x \\ \end{array}
$$

上式积分后为

$$
U = \frac {\lambda}{\pi \varepsilon_ {0}} \ln \frac {d - R}{R}
$$

考虑到 $d >> R$ ，上式近似写为

$$
U \approx \frac {\lambda}{\pi \varepsilon_ {0}} \ln \frac {d}{R}
$$

于是,两长直导线单位长度的电容为

$$
C _ {I} = \frac {\lambda}{U} \approx \frac {\pi \varepsilon_ {0}}{\ln \frac {d}{R}}
$$

## 三、电容器的并联和串联

在实际的电路设计和使用中,常需要把一些电容器组合起来才便于使用.电容器最基本的组合方式是并联和串联.下面讨论电容器并联或串联的等效电容的计算方法.

## 1. 电容器的并联

如图 6-24 所示, 将两个电容器  $C_{1}$ 、 $C_{2}$  的极板一一对应地连接起来, 这种连接叫做并联. 将它们接在电压为 U 的电路上, 则  $C_{1}$ 、 $C_{2}$  上的电荷分别为  $Q_{1}$ 、 $Q_{2}$ . 根据式(6-11)有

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
C = C _ {1} + C _ {2} \tag {6-12}
$$

这说明,当几个电容器并联时,其等效电容等于这几个电容器的电容之和.

可见,并联电容器组的等效电容比电容器组中任何一个电容器的电容都大,但每一电容器上的电压却是相等的.

## 2. 电容器的串联

如图 6-25 所示, 将两个电容器的极板首尾相连接, 这种连接叫做串联. 设加在串联电容器组上的电压为 U, 则两端的极板分别带有 +Q 和 -Q 的电荷. 由于静电感应,虚线框内的两块极板所带的电荷分别为-Q和+Q.这就是说,串联电容器组中每个电容器极板上所带的电荷是相等的.根据式(6-11)可得每个电容器的电压为

![](images/page_252_image_15.webp)

<details>
<summary>text_image</summary>

C₁
+Q₁ -Q₁
C₂
+Q₂ -Q₂
U
</details>

![](images/page_252_image_16.webp)

![](images/page_252_image_17.webp)

<details>
<summary>text_image</summary>

+Q
-C
-U
</details>

图 6-24  $C_{1}$  和  $C_{2}$  两个电容器并联, C 为它们的等效电容

![](images/page_252_image_19.webp)

<details>
<summary>text_image</summary>

C₁
+Q -Q +Q -Q
U₁ U₂
U
</details>

![](images/page_252_image_20.webp)

![](images/page_252_image_21.webp)

<details>
<summary>text_image</summary>

+Q
-C
-U
</details>

图 6-25 两个电容器  $C_{1}$  和  $C_{2}$ 
串联,C为它们的等效电容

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

把它与前式相比较可得

$$
\frac {1}{C} = \frac {1}{C _ {1}} + \frac {1}{C _ {2}} \tag {6-13}
$$

这说明,串联电容器组的等效电容的倒数等于电容器组中各电容的倒数之和.

如果把式(6-13)改写为

$$
C = \frac {C _ {1} C _ {2}}{C _ {1} + C _ {2}}
$$

容易看出,串联电容器组的等效电容比电容器组中任何一个电容器的电容都小,但每一电容器上的电压却小于总电压.

## \* 四、触摸屏的基本工作原理

现在,手机、平板电脑等大多采用电容式的触摸屏.图6-26是一部平板电脑,其屏幕后面有两层导电薄膜,薄膜上均匀分布着很多网络状的电极.每一对电极构成一个电容.当手指触摸屏上某处时,相当于在该处连接了一个电容.由此引起的变化可被电路检测到,并由芯片判

断出位置,进而完成手指的操作.冬天戴的手套是绝缘的,由于手套一般较厚,手指与平板电脑内导电薄膜之间形成的电容太小(电容两极板之间的距离太大了),其影响难以被电路检测到,因此这时触摸屏就不能正常工作了.而平板电脑上的贴膜虽然也是绝缘的,但是因为很薄,只相当于在手指与平板电脑内导电薄膜之间增加了一层薄膜介质,还在一定程度上增大了连接的电容,所以并不影响使用.这就是触摸屏的基本工作原理.

![](images/page_253_image_17.webp)

<details>
<summary>natural_image</summary>

Close-up of a hand holding a black electronic device with multiple circular components (no visible text or symbols)
</details>

图 6-26 平板电脑触摸屏

## 6-5 静电场的能量 能量密度

这一节讨论静电场的能量.我们将以平行平板电容器的带电过程为例,讨论通过外力做功把其他形式的能量转化为电能的机理.在带电过程中,平板电容器内建立起了电场,从而可导出电场能量的计算公式.

## 一、电容器的电能

如图 6-27 所示,有一电容为 C 的电容器正处于充电过程中,设在某时刻两极

板之间的电势差为 u，此时若继续把 +dq 电荷从带负电的极板移到带正电的极板，则外力因克服静电场力而需做的功为

$$
\mathrm{d} W = u \mathrm{d} q = \frac {1}{C} q \mathrm{d} q
$$

当电容器两极板的电势差为 U, 且极板上分别带有  $\pm Q$  的电荷时, 外力做的总功为

$$
W = \frac {1}{C} \int_ {0} ^ {Q} q \mathrm{d} q = \frac {Q ^ {2}}{2 C} = \frac {1}{2} Q U = \frac {1}{2} C U ^ {2} \tag {6-14a}
$$

根据广义的功能原理,这功将使电容器的能量增加,也就是电容器贮存了电能 $W_{e}^{①}$ .于是,有

$$
W _ {e} = \frac {1}{2} \frac {Q ^ {2}}{C} = \frac {1}{2} Q U = \frac {1}{2} C U ^ {2} \tag {6-14b}
$$

![](images/page_254_image_12.webp)

<details>
<summary>text_image</summary>

+dq
E
u
</details>

图 6-27 把+dq 电荷从带负电极板移到带正电极板，
外力做的功为  $dW = u \, dq$

从上述讨论可见,在电容器的带电过程中,外力通过克服静电场力做功,把非静电能转化为电容器的电能了.

## 二、静电场的能量 能量密度

电容器的能量贮存在哪里呢？我们以平行平板电容器为例进行讨论.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 前面电势能的符号为  $E_{p}$ . 今后为与电场强度的符号 E 区分起见, 电场能量的符号取  $W_{e}$ , 后面内容中磁场能量的符号取  $W_{m}$ .</span></small>

对于极板面积为 $S$ 、间距为 $d$ 的平板电容器，若不计边缘效应，则电场所占有的空间体积为 $Sd$ ，于是此电容器贮存的能量也可以写成

$$
W _ {\mathrm{e}} = \frac {1}{2} C U ^ {2} = \frac {1}{2} \frac {\varepsilon S}{d} (E d) ^ {2} = \frac {1}{2} \varepsilon E ^ {2} S d \tag {6-15}
$$

仔细看来,式(6-14)和式(6-15)的物理意义是不同的.式(6-14)表明,电容器之所以贮存有能量,是因为在外力作用下将电荷Q从一个极板移至另一极板,因此电容器能量的携带者是电荷.而式(6-15)却表明,在外力做功的情况下,原来没有电场的电容器两极板间建立了有确定电场强度的静电场,因此电容器能量的携带者应当是电场.我们知道,静电场总是伴随着静止电荷而产生,两者形影不离,所以在静电学范围内,上述两种观点是等效的,没有区别.但对于变化的电磁场来说,情况就不如此了.我们知道电磁波是变化的电场和磁场在空间的传播.电磁波不仅含有电场能量 $W_{e}$ 而且含有磁场能量 $W_{m}$ .理论和实验都已确认,在电磁波的传播过程中,并没有电荷伴随着传播,所以不能说电磁波能量的携带者是电荷,而只能说电磁波能量的携带者是电场和磁场.因此如果某一空间具有电场,那么该空间就具有电场能量.基于上述理由,我们说式(6-15)比式(6-14)更具有普遍的意义.

单位体积电场所具有的电场能量

$$
w _ {\mathrm{e}} = \frac {1}{2} \varepsilon E ^ {2} \tag {6-16}
$$

叫做电场的能量密度.式(6-16)表明,电场的能量密度与电场强度的二次方成正比.电场强度越大的区域,电场的能量密度也越大.式(6-16)虽然是从平板电容器这个特例中求得的,但可以证明,对于任意电场(包括电磁波的电场),这个结论也是正确的.

我们知道,物质与运动是不可分的,凡是物质都在运动,都具有能量.电场具有能量表明,电场确是一种物质.

例1

![](images/page_255_image_10.webp)

如图6-28所示，球形电容器的内、外半径分别为 $R_{1}$ 和 $R_{2}$，所带电荷为 $\pm Q$。若在两球壳间充以电容率为 $\varepsilon$ 的电介质，问此电容器贮存的电场能量为多少？

解 若球形电容器极板上的电荷是均匀分布的,则球壳间电场亦是对称分布的.由高斯定理可求得,球壳间的电场强度为

$$
E = \frac {1}{4 \pi \varepsilon} \frac {Q}{r ^ {2}} e _ {r} \quad (R _ {1} <   r <   R _ {2})
$$

故球壳间的电场能量密度为

$$
w _ {\mathrm{e}} = \frac {1}{2} \varepsilon E ^ {2} = \frac {Q ^ {2}}{3 2 \pi^ {2} \varepsilon r ^ {4}}
$$

取半径为 r、厚为 dr 的球壳，其体积元为  $dV = 4\pi r^{2} dr$ ，在此体积元内电场的能量为

$$
\mathrm{d} W _ {\mathrm{e}} = w _ {\mathrm{e}} \mathrm{d} V = \frac {Q ^ {2}}{8 \pi \varepsilon r ^ {2}} \mathrm{d} r
$$

故球壳间电场的总能量为

$$
\begin{array}{l} W _ {\mathrm{e}} = \int \mathrm{d} W _ {\mathrm{e}} = \frac {Q ^ {2}}{8 \pi \varepsilon} \int_ {R _ {1}} ^ {R _ {2}} \frac {\mathrm{d} r}{r ^ {2}} = \frac {Q ^ {2}}{8 \pi \varepsilon} \left(\frac {1}{R _ {1}} - \frac {1}{R _ {2}}\right) \\ = \frac {1}{2} \frac {Q ^ {2}}{4 \pi \varepsilon \frac {R _ {2} R _ {1}}{R _ {2} - R _ {1}}} \\ \end{array}
$$

![](images/page_256_image_7.webp)

<details>
<summary>text_image</summary>

R₂
R₁
r
dr
</details>

图6-28

此外，由第6-4节的例3已知，球形电容器的电容为 $C = 4\pi \varepsilon [R_1R_2 / (R_2 - R_1)]$ 所以由电容器贮存电能的式子(6-14b)

$$
W _ {\mathrm{e}} = \frac {1}{2} \frac {Q ^ {2}}{C}
$$

也能得到相同的答案.然而大家应明了,电容器的能量是贮存于电容器内的电场之中的.

如果  $R_{2}\rightarrow\infty$ ，此带电系统即为一半径为  $R_{1}$ 、电荷为 Q 的球形孤立导体。由上述答案可知，它激发的电场所贮存的能量为

$$
W _ {e} = \frac {Q ^ {2}}{8 \pi \varepsilon R _ {1}}
$$

例2

![](images/page_256_image_15.webp)

在图6-16所示的圆柱形电容器中，长直圆柱导体与导体圆筒之间充满空气，且已知空气的击穿场强是 $E_{\mathrm{b}} = 3\times 10^{6}\mathrm{V}\cdot \mathrm{m}^{-1}$ 设导体圆筒的半径为 $R_{2} = 10^{-2}\mathrm{m}$ .在空气不被击穿的情况下，长直圆柱导体的半径 $R_{1}$ 取多大值可使电容器贮存的能量最多？

解 由第6-3节例2的式(1)可知,两圆柱面间的电场强度为

$$
E = \frac {\lambda}{2 \pi \varepsilon_ {0} r} \quad (R _ {1} <   r <   R _ {2}) \tag {1}
$$

$\lambda$ 为长直圆柱导体单位长度上的电荷.从上式可以看出, $E \propto \frac{1}{r}$, 故在长直圆柱体表面附近, 即 $r = R_{1}$ 处电场最强.因此, 我们设想若此处的电场强度为击穿场强 $E_{\mathrm{b}}$ 时, 圆柱形电容器既可带电荷最多, 又不会使空气介质被击穿.于是有

$$
E _ {\mathrm{b}} = \frac {\lambda_ {\max}}{2 \pi \varepsilon_ {0} R _ {1}} \tag {2}
$$

由上式可得  $\lambda_{max}=2\pi\varepsilon_{0}R_{1}E_{b}$ ，显然， $\lambda_{max}$  是由  $E_{b}$  和  $R_{1}$  所决定的。

由电容器的能量式 $W_{\mathrm{e}} = QU / 2$ 可知，单位长度圆柱形电容器所贮存的能量为

$$
W _ {\mathrm{c}} ^ {\prime} = \frac {1}{2} \lambda U \tag {3}
$$

式中 $U$ 为两极间的电势差.由电势差的定义式有

$$
U = \int_ {R _ {1}} ^ {R _ {2}} E \cdot \mathrm{d} r
$$

把式(1)代入上式,得

$$
U = \frac {\lambda}{2 \pi \varepsilon_ {0}} \int_ {R _ {1}} ^ {R _ {2}} \frac {\mathrm{d} r}{r} = \frac {\lambda}{2 \pi \varepsilon_ {0}} \ln \frac {R _ {2}}{R _ {1}} \tag {4}
$$

把上式代入式(3)，有

$$
W _ {\mathrm{e}} ^ {\prime} = \frac {\lambda^ {2}}{4 \pi \varepsilon_ {0}} \ln \frac {R _ {2}}{R _ {1}}
$$

再以式(2)中的 $\lambda_{\mathrm{max}}$ 代入上式得，电容器电荷最多又使空气介质不致被击穿时的能量为

$$
W _ {\mathrm{e}} ^ {\prime} = \pi \varepsilon_ {0} E _ {\mathrm{b}} ^ {2} R _ {1} ^ {2} \ln \frac {R _ {2}}{R _ {1}} \tag {5}
$$

式(5)表明,在 $E_{b}$ 已知时, $W_{e}^{\prime}$ 仅随 $R_{1}$ 而异.显然,欲使圆柱形电容器贮能最多,且空气介质又不致被击穿, $R_{1}$ 的值需满足 $dW_{e}^{\prime}/dR_{1}=0$ 的条件.由式(5)得

$$
\frac {\mathrm{d} W _ {\mathrm{e}} ^ {\prime}}{\mathrm{d} R _ {1}} = \pi \varepsilon_ {0} E _ {\mathrm{b}} ^ {2} R _ {1} \left(2 \ln \frac {R _ {2}}{R _ {1}} - 1\right) = 0
$$

有 $2\ln \frac{R_2}{R_1} - 1 = 0$

即 $R_{1} = \frac{R_{2}}{\sqrt{\mathrm{e}}}$ (6)

时，圆柱形电容器所贮能量最大，且空气又不致被击穿.由已知数据 $R_{2} = 10^{-2}\mathrm{m}$ 可得，内半径为 $R_{1} = 10^{-2} / \sqrt{\mathrm{e}}\mathrm{m} = 6.07\times 10^{-3}\mathrm{m}$

我们还可以算出空气不被击穿时,圆柱形电容器两极间的最大电势差.将式(6)和式(2)代入式(4),得

$$
U _ {\mathrm{max}} = E _ {\mathrm{b}} R _ {1} \ln \frac {R _ {2}}{R _ {1}} = E _ {\mathrm{b}} \frac {R _ {2}}{\sqrt {\mathrm{e}}} \ln \frac {R _ {2}}{R _ {2} / \sqrt {\mathrm{e}}} = \frac {E _ {\mathrm{b}} R _ {2}}{2 \sqrt {\mathrm{e}}}
$$

将已知数据代入,得

$$
U _ {\max} = \frac {3 \times 1 0 ^ {6} \times 1 0 ^ {- 2}}{2 \sqrt {\mathrm{e}}} \mathrm{V} = 9. 1 0 \times 1 0 ^ {3} \mathrm{V}
$$

上述计算结果表明,对以空气为介质的圆柱形电容器,当外半径为  $10^{-2}$  m 时,其内半径须为  $6.07 \times 10^{-3}$  m,才能使所贮存的能量最多.此时,两极的最大电压为  $9.10 \times 10^{3}$  V.

## \*6-6 电容器的充放电

在一般的直流电路中,只含有电源和电阻.如果在电路中加入一个电容器,它在电路中将起充放电作用,并使电路中的电流发生变化.这也称为暂态过程.

## 一、电容器的充电

图6-29所示为由电容器 $C$ 、电阻 $R$ 和内电阻略去不计的电动势为 $\mathcal{E}$ 的电源组成的一闭

合电路.在开关S未闭合前,电容器没有被充电,极板上没有电荷.当开关S闭合后,电路被接通.在电路接通的瞬时,电容器上尚无电荷,即t=0时,q=0,电容器两极板间尚无电势差,此时导线内有电流 $I_{0}$ ,致使在电阻上的电压 $I_{0}R$ 等于电源电动势&.这是电容器刚开始充电的瞬时情形.过后,电荷逐渐在电容器的极板上积累起来,极板间电势差相应增加,电路中电流逐渐减小,在时刻t时,电流为I.如以顺时针方向为回路的绕行方向,并沿回路绕行一周,回路上各部分电势降之和应等于零,即

![](images/page_258_image_7.webp)

<details>
<summary>text_image</summary>

M
R
N
I
+
q
C
-q
ε
P
S
O
</details>

图 6-29 电容器的充电

$$
\oint_ {l} \mathrm{d} U = U _ {M N} + U _ {N O} + U _ {O P} + U _ {P M} = 0
$$

由欧姆定律知道,电阻 R 的电势降  $U_{MN}=IR$ , 而电容器 C 上的电势降  $U_{NO}=q/C$ , 开关 S 的电势降  $U_{OP}=0$ , 电源的电势降为  $U_{PM}=-\mathcal{E}$ , 把它们代入上式, 有

$$
I R + \frac {q}{C} - \mathcal {E} = 0
$$

式中 R、C 和  $\mathcal{E}$  均为常量，q 为电容器在电流为 I 时的电荷。如在时间 dt 内，流过电路的电荷量为 dq，那么电路中的电流为  $I = dq/dt$ ，所以上式可写为

$$
R \frac {\mathrm{d} q}{\mathrm{d} t} + \frac {q}{C} - \mathcal {E} = 0
$$

或 $\frac{\mathrm{d}q}{q - C\mathcal{E}} = -\frac{1}{RC}\mathrm{d}t$

考虑到 t=0 时 q=0，故上式积分后可得

$$
q = C \mathscr {E} (1 - \mathrm{e} ^ {- \frac {t}{R C}})
$$

从上式可以看到, 当  $t \to \infty$  时, q 趋于 C E. 这就是说, 当电容器长时间充电以后, 电容器所带的电荷趋于极大值 C E. 我们用  $q_{0}$  来代表它, 有  $q_{0} = C E$ . 这样, 上式可写为

$$
q = q _ {0} (1 - \mathrm{e} ^ {- \frac {t}{R C}}) \tag {6-17}
$$

于是电容器充电时电路中的电流为

$$
I = \frac {\mathrm{d} q}{\mathrm{d} t} = \frac {q _ {0}}{R C} \mathrm{e} ^ {- \frac {t}{R C}}
$$

考虑到 $q_0 = C\mathcal{E}$ ，上式写为

$$
I = \frac {\mathcal {G}}{R} \mathrm{e} ^ {- \frac {\iota}{R C}} = I _ {0} \mathrm{e} ^ {- \frac {\iota}{R C}} \tag {6-18}
$$

式中  $I_{0}$  为电流的最大值,也就是 t=0 时的电流值.

由式(6-17)和式(6-18)可作如图6-30所示的图线.从图6-30(a)中可以看出,随着充电时间的增长,电容器上的电荷亦增多,当时间趋于无限大时,电容器上的电荷达到极大值 $q_{0}=C\mathcal{E}$ .当t=RC时,电容器上的电荷q约为极大值 $q_{0}$ 的 $\left(1-\frac{1}{e}\right)$ 倍,即

$$
q = q _ {0} \bigg (1 - \frac {1}{\mathrm{e}} \bigg) \approx 0. 6 3 q _ {0}
$$

从图6-30(b)中还可以看出，在电容器的充电过程中，在 $t = 0$ 时电流具有最大值 $I_0$ ，然后随着时间的增长，电流按指数衰减，直至为零.

![](images/page_259_chart_9.webp)

<details>
<summary>line</summary>

| t | q |
| --- | --- |
| 0 | 0 |
| RC | \(q_{0}(1-\frac{1}{e})\) |
| >RC | \(q_{0}\) |
</details>

(a)

![](images/page_259_chart_11.webp)

<details>
<summary>line</summary>

| t | I |
| --- | --- |
| 0 | \(I_{0}\) |
| RC | \(I_{0}/e\) |
</details>

(b)

图 6-30 充电时,电容器上的电荷和电路中的电流随时间而变化

表6-3给出几个时刻所对应的 $\mathrm{e}^{-\frac{t}{RC}}$ 和 $(1 - \mathrm{e}^{-\frac{t}{RC}})$ 的数值.从理论上讲，电容器充电时，其电荷到最大值 $q_{0}$ 所需的时间要趋于无限长.若令 $RC = \tau$ ，则从表6-3中可以看到，当 $t = 3\tau$ 时，$q$ 已达到 $q_{0}$ 的 $95\%$ ；当 $t = 5\tau$ 时，$q$ 已达到 $q_{0}$ 的 $99.3\%$ .因此，实际上电容器充电时，可以认为充电的时间 $t = (3\sim 5)\tau$ 时，电容器的充电过程就已完成了.由此可见，乘积 $RC$ 可以反映出充电过程的特征，故 $\tau = RC$ 叫做 $RC$ 电路的时间常量.

表6-3

|  | $t = 0$ | $t = 0.69\tau$ | $t = \tau$ | $t = 3\tau$ | $t = 5\tau$ |
| --- | --- | --- | --- | --- | --- |
| $\frac{q}{q_0} = 1 - e^{-\frac{t}{RC}}$ | 0 | 0.50 | 0.63 | 0.95 | 0.993 |
| $\frac{I}{I_0} = e^{-\frac{t}{RC}}$ | 1 | 0.50 | 0.37 | 0.05 | 0.007 |

## 二、电容器的放电

如图 6-31 所示, 开关闭合前, 电容器的电荷为  $q_{0}$ , 两极板间的电势差为  $U_{0}=q_{0}/C$ . 当开关闭合后, 电容器放电, 有电流通过电阻 R. 在某一时刻, 如以顺时针方向为回路的绕行方向, 并沿回路绕行一周, 回路上各部分电势降之和应等于零, 有

$$
R - \frac {q}{C} = 0
$$

在电容器放电过程中,其电荷随时间增长而减少,故  $I = -dq/dt$ , 上式可写为

$$
R \frac {\mathrm{d} q}{\mathrm{d} t} = - \frac {q}{C}
$$

![](images/page_260_image_7.webp)

<details>
<summary>text_image</summary>

I
+
C
-
I
R
S
</details>

图 6-31 电容器的放电

式中 R 和 C 都是常量, 而且在 t=0 时电容器的电荷为  $q_{0}$ , 故上式的积分为

$$
q = q _ {0} \mathrm{e} ^ {- \frac {t}{R C}} \tag {6-19}
$$

式中 RC 为时间常量  $\tau$ . 由式 (6-19) 进而可知放电时电路中电流随时间变化的情况. 由  $I = -\frac{dq}{dt}$ , 有

$$
I = \frac {q _ {0}}{R C} \mathrm{e} ^ {- \frac {t}{R C}} = I _ {0} \mathrm{e} ^ {- \frac {t}{R C}} \tag {6-20}
$$

式中 $\frac{q_0}{RC} = \frac{U_0}{R} = I_0$ ，为 $t = 0$ 时刻（即开关刚闭合）电路中的电流.

由式(6-19)和式(6-20)可作如图6-32所示的图线.从图6-32(a)中可以看出,电容器在放电过程中,其电荷q随时间t的增长按指数规律在减少,而减少的快慢与时间常量RC有关.当t=RC时, $q=q_{0}/e$ ,因此,RC为电容上的电荷减少到起始电荷 $q_{0}$ 的1/e倍所需要的时间.所以RC越大,则电容器放电时电荷减少得越慢.从图6-32(b)中可以看出,随着放电时间的增长,电路中的电流亦按指数规律衰减.这就是我们在实验中所观察到的,当开关闭合时灯泡先亮一下,然后逐渐暗下去的原因.

![](images/page_260_chart_15.webp)

<details>
<summary>line</summary>

| t | q |
| --- | --- |
| 0 | \(q_{0}\) |
| RC | \(q_{0}/e\) |
</details>

(a)

![](images/page_260_chart_17.webp)

<details>
<summary>line</summary>

| t | I |
| --- | --- |
| 0 | \(I_{0}\) |
| RC | \(I_{0}/e\) |
</details>

(b)

图 6-32 放电时,电容器上的电荷和电路中的电流随时间而变化

从表6-3中我们已看到， $t = 3\tau$ 时， $\mathrm{e}^{-\frac{t}{RC}} = 0.05; t = 5\tau$ 时， $\mathrm{e}^{-\frac{t}{RC}} = 0.007.$ 因此，由式(6-20)可以看出，在 $t = 3\tau$ 时， $I = 0.05I_0$ ；在 $t = 5\tau$ 时， $I = 0.007I_0.$ 所以可以认为，电容器放电的时间$t = (3\sim 5)\tau$ 时，电路中的放电过程实际上已经结束了.

# \*6-7 静电的应用①

## 一、范德格拉夫静电起电机

静电加速器是加速质子、$\alpha$ 粒子、电子等带电粒子的一种装置，静电加速器的电压可高达数百万伏，它主要是靠静电起电机产生的。静电起电机中最常用的一种是1931年由范德格拉夫(R.J.Vande Graaff,1901—1967)研制出来的，故亦称范德格拉夫静电起电机。图6-33是静电起电机的工作原理图。图中金属球壳A是起电机的高压电极，它由绝缘支柱C支撑着。球壳内和绝缘支柱底部装有一对转轴D和 $\mathrm{D}^{\prime}$，转轴上装有传送电荷的输电带（绝缘带B），并由电动机驱使它们转动。在输电带附近装有一排针尖E（叫喷电针尖），而针尖与直流高压电源的正极相接，且相对地面的电压高达几万伏，故而在喷电针尖E附近电场很强，气体易发生电离，产生尖端放电现象。在强电场作用下，带正电的电荷从喷电针尖飞向输电带B，并附着在输电带上随输电带一起向上运动。当输电带B上的正电荷进入金属球壳A时，遇到一排与金属球壳相连的针尖F（叫刮电针尖），因静电感应使刮电针尖F带负电，同时使球壳A带正电并分布在球壳的外表面上。由于针尖F附近电场很强，产生尖端放电使刮电针尖上的负电荷与输电带上的正电荷中和，因而使输电带B恢复到不带电的状态而向下运动。就这样，随着输电带的不断运转，金属球壳外表面所积累的正电荷越来越多，其对地的电压也就越来越高，成为高压正电极。同样道理，如果喷电针尖E与直流高压电源的负极相接，则将使金属球壳成为高压负电极。不同极性的高压电极，可分别用来加速不同电性的带电粒子。

由于尖端放电、漏电、电晕等原因，金属球壳的对地电压不可能很高，即使把金属球壳放到有几个大气压的氮气中，其对地电压也只能达到数百万伏。

如果在金属球壳内放一离子源,离子将被加速而成为高能离子束.近代范德格拉夫静电加速器可将氮和氧的离子加速到具有100 MeV的动能.目前静电加速器除用于核物理的研究外,在医学、化学、生物学和材料的辐射处理等方面都有广泛的应用.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 静电的应用很广泛,本节仅介绍几例.读者如有兴趣可参阅马文蔚等主编《物理学原理在工程技术中的应用》(第四版)之“电容电感与动压测量”“静电透镜”“静电复印”等.</span></small>

![](images/page_261_image_9.webp)

![](images/page_262_image_3.webp)

<details>
<summary>text_image</summary>

A
+ 10⁶ V
D
F
C
B
E
D'
高压电源(10⁴ V)
+ -
-
</details>

图 6-33 范德格拉夫静电起电机原理图

![](images/page_262_image_5.webp)

<details>
<summary>natural_image</summary>

Black-and-white photo of a person with long hair and radiating hair, no visible text or symbols
</details>

双手抚摸范德格拉夫静电起电机的球壳,她的头发多美啊!

## 二、静电除尘

图 6-34 是一种静电除尘装置示意图. 它主要由一只金属圆筒 B 和一根悬挂在圆筒轴线上的多角形的金属细棒 A 所组成. 其工作原理如下: 圆筒 B 接地, 金属细棒 A 接高压负极 (一般有几万伏), 于是在圆筒 B 和金属棒 A 之间形成很强的径向对称的电场. 在细棒附近电场最强, 它能使气体电离, 产生自由电子和带正电的离子. 正离子被吸引到带负电的细棒 A 上并被中和, 而自由电子则被吸引向带正电的圆筒 B. 电子在向圆筒 B 运动的过程中与尘埃粒子相碰, 使尘埃带负电. 在电场力作用下, 带负电的尘埃被吸引到圆筒上, 并黏附在那里. 定期清理圆筒可将尘埃聚集起来并予以处理. 在烟道中采用这种装置能净化气流, 减少尘埃对大气的污染, 还可以从这些尘埃中回收许多重要的原料, 如从发电厂的煤尘中可提取半导体材料锗以及橡胶工业所需的炭黑等. 所以说, 静电除尘的效益是很高的, 可以一举数得.

![](images/page_262_image_9.webp)

<details>
<summary>text_image</summary>

清洁气体
A
B
尘埃气体
+
-
尘埃
带负电电极A
带正电圆筒B
</details>

图 6-34 静电除尘装置示意图

## 三、静电分离

图 6-35 是一种分离矿石的装置, 它可以将粉碎后的石英和磷酸盐的混合物分开来. 当混合物从料斗落入振动筛后, 混合物在振动筛中不断地来回振动, 石英与磷酸盐彼此不断地发

生摩擦,从而使石英颗粒带负电,磷酸盐颗粒带正电,然后它们从如图所示的电场中下落.由于它们所受的电场力方向相反,因此它们彼此能够分隔开来,从而达到分离的目的.我们可作一估算:如电场强度  $E=5\times10^{5}\ V\cdot m^{-1}$ , 石英颗粒和磷酸盐颗粒的荷质比  $(q/m)$  为  $10^{-5}\ C\cdot kg^{-1}$ , 若欲使它们分开的距离不小于 20 cm, 它们在电场中下落的竖直距离至少是多少?

设想石英和磷酸盐颗粒进入电场时的初速度很小,可略去不计.它们在进入电场范围后,将受到重力和电场力作用,且电场力与重力垂直.由以上条件,可得如下方程:

$$
y = \frac {1}{2} g t ^ {2}, \quad x = \frac {1}{2} a t ^ {2}
$$

式中 $a = qE / m$ 解以上两式得

$$
y = \frac {g x}{(q / m) E}
$$

![](images/page_263_image_9.webp)

<details>
<summary>text_image</summary>

磷酸盐与石英的混合物
振动筛
-
E
+
磷酸盐
石英
</details>

图 6-35 依赖静电力作用使矿石分离

代入所设数据,有

$$
y = \frac {9 . 8 \times 0 . 2}{1 0 ^ {- 5} \times 5 \times 1 0 ^ {5}} \mathrm{m} = 0. 3 9 2 \mathrm{m} \approx 0. 4 \mathrm{m}
$$

即矿石在静电场中至少要竖直下落 0.4 m.

## 问题

6-1 有人说:“某一高压输电线的电压有 $500\mathrm{kV}$，因此你不可与之接触。”这句话是对还是不对？维修工人在高压输电线上是如何工作的呢？
6-2 一个绝缘的金属筒上面开一小孔,通过小孔放入一个用丝线悬挂的带正电的小球.试讨论在下列各种情形下,金属筒外壁带何种电荷?

(1) 小球跟筒的内壁不接触；(2) 小球跟筒的内壁接触；(3) 小球不跟筒接触，但人用手接触一下筒的外壁，松开手后再把小球移出筒外.
6-3 将一个带电的小金属球与一个不带电的大金属球相接触,小球上的电荷会全部转移到大球上去吗?
6-4 为什么高压电器设备上金属部件的表面要尽可能不带棱角？

6-5 在高压电器设备周围,常围上一接地的金属栅网,以保证栅网外的人身安全.试说明其道理.

6-6 在导体处于静电平衡时,如果导体表面某处电荷面密度为  $\sigma$ ,那么在导体表面附近的电场强度为  $E=\sigma/\varepsilon_{0}$ ; 而在均匀无限大带电平面的两侧,其电场强度则是  $E=\sigma/2\varepsilon_{0}$ ,为何减小了一半呢?

6-7 在绝缘支柱上放置一个闭合的金属球壳,球壳内有一人.当球壳带电并且电荷越来越多时,他观察到的球壳表面的电荷面密度、球壳内的场强是怎样的?当一个带有跟球壳相异电荷的巨大带电体移近球壳时,此人又将观察到什么现象?此人处在球壳内是否安全?

6-8 有人说:“因此 $C = Q / U$，所以电容器的电容与其所带电荷成正比。”这话对吗？如电容器两极的电势差增加一倍，$Q / U$ 将如何变化呢？

6-9 在下列情况下,平行平板电容器的电势差、电荷、电场强度和所贮存的能量将如何变化.(1) 断开电源,并使极板间距加倍,此时极板间为真空;(2) 断开电源,并使极板间充满相对电容率  $\varepsilon_{r}=2.5$  的油;(3) 保持电源与电容器两极相连,使极板间距加倍,此时极板间为真空;(4) 保持电源与电容器两极相连,使极板间充满相对电容率  $\varepsilon_{r}=2.5$  的油.

6-10 一平行平板电容器被一电源充电后,将电源断开,然后将一厚度为两极板间距一半的金属板放在两极板之间.试问下述各量如何变化?（1）电容;(2)极板上的面电荷;(3)极板间的电势差;(4)极板间的电场强度;(5)电场的能量.

6-11 如果圆柱形电容器的内半径增大,使两柱面之间的距离减小为原来的一半,那么此电容器的电容是否增大为原来的两倍?

6-12 假使一个薄金属板放在平行平板电容器的两极板中间,金属板的厚度较之两极板之间的距离小很多,可略去不计.试问金属板放入电容器之后,电容有无变化?如金属板不放在电容器两极板中间,情况又如何?

6-13 电介质的极化现象和导体的静电感应现象有些什么区别？

6-14 怎样从物理概念上来说明自由电荷与极化电荷的差别？

6-15 从第6-2节已知，在电场强度为 $E$ 的电场中，电偶极矩为 $\pmb{p}$ 的电偶极子所受的力矩为 $M = p \times E$. 由上式可知，有极分子的电偶极矩 $\pmb{p}$ 的方向与 $E$ 的方向相反时，有极分子所受的力矩为零. 为什么有极分子 $\pmb{p}$ 的方向与电场强度 $E$ 的方向相反的状态，不能当作有极分子的稳定平衡状态呢？

6-16 电势的定义是单位电荷具有的电势能.为什么带电电容器的能量是 $\frac{1}{2} QU$, 而不是 $QU$ 呢?

6-17 (1) 一个带电的金属球壳里充满了均匀电介质, 外面是真空, 此球壳的电势是否等于 $\frac{1}{4\pi\varepsilon_0}\frac{Q}{\varepsilon_{\mathrm{r}}R}$? 为什么? (2) 若球壳内为真空, 球壳外是无限大均匀电介质, 此时球壳的电势为多少? $Q$ 为球壳上的自由电荷, $R$ 为球壳的半径, $\varepsilon_{\mathrm{r}}$ 为介质的相对电容率.

6-18 把两个电容分别为 $C_1, C_2$ 的电容器串联后进行充电，然后断开电源，把它们改成并联，问它们的电场能是增加还是减少？为什么？

## 习题

6-1 将一个带正电的带电体 A 从远处移到一个不带电的导体 B 附近, 导体 B 的电势将 ( ).

(A) 升高

(B) 降低

(C) 不会发生变化

(D) 无法确定

6-2 将一个带负电的物体 M 靠近一个不带电的导体 N, N 的左端感应出正电荷, 右端感应出负电荷, 如图所示. 若将导体 N 的左端接地, 则( ).

(A) N 上的负电荷入地

(B) N 上的正电荷入地

(C) N 上的所有电荷入地

(D) N 上所有的感应电荷入地

6-3 如图所示, 将一个电荷量为 q 的点电荷放在一个半径为 R 的不带电的导体球附近, 点电荷距导体球球心为 d. 设无限远处为零电势, 则在导体球球心 O 有 ( ).

(A) $E = 0, V = \frac{q}{4\pi\varepsilon_0d}$

(B) $E = \frac{q}{4\pi\varepsilon_0d^2}, V = \frac{q}{4\pi\varepsilon_0d}$

( C ) E = 0, V = 0

(D) $E = \frac{q}{4\pi\varepsilon_0d^2}, V = \frac{q}{4\pi\varepsilon_0R}$

![](images/page_265_image_18.webp)

![](images/page_265_image_19.webp)

<details>
<summary>natural_image</summary>

Grayscale image of an oval-shaped object with a grid pattern and labeled 'N' at the top (no other text or symbols)
</details>

习题6-2图

![](images/page_265_image_21.webp)

<details>
<summary>text_image</summary>

R
O
d
q
</details>

习题6-3图

6-4 根据电介质中的高斯定理,在电介质中电位移矢量沿任意一个闭合曲面的积分等于这个曲面所包围自由电荷的代数和.下列推论正确的是().

(A) 若电位移矢量沿任意一个闭合曲面的积分等于零, 曲面内一定没有自由电荷
(B) 若电位移矢量沿任意一个闭合曲面的积分等于零, 曲面内电荷的代数和一定等于零
(C) 若电位移矢量沿任意一个闭合曲面的积分不等于零, 曲面内一定有极化电荷
(D) 介质中的高斯定理表明电位移矢量仅仅与自由电荷的分布有关
(E) 介质中的电位移矢量与自由电荷和极化电荷的分布有关

6-5 下列概念正确的是().

（A）电介质充满整个电场并且自由电荷的分布不发生变化时，介质中的电场强度一定等于没有电介质时该点电场强度的  $1/\varepsilon_{r}$
(B) 电介质中的电场强度一定等于没有介质时该点电场强度的  $1/\varepsilon_{r}$
(C) 在电介质充满整个电场时, 电介质中的电场强度一定等于没有电介质时该点电场强度的  $1/\varepsilon_{r}$

(D) 电介质中的电场强度一定等于没有介质时该点电场强度的  $\varepsilon_{r}$  倍

6-6 不带电的导体球 A 含有两个球形空腔, 两空腔中心分别有一个点电荷 $q_{b}, q_{c}$, 导体球外距导体球较远的 $r$ 处还有一个点电荷 $q_{d}$ (如图所示). 试求点电荷 $q_{b}, q_{c}, q_{d}$ 各自受到的电场力.

6-7 一个真空二极管的主要构件是一个半径 $R_{1} = 5.0 \times 10^{-4} \mathrm{~m}$ 的圆柱形阴极和一个套在阴极外、半径为 $R_{2} = 4.5 \times 10^{-3} \mathrm{~m}$ 的同轴圆筒形阳极. 阳极电势比阴极电势

![](images/page_266_image_5.webp)

<details>
<summary>text_image</summary>

A
q_b
q_c
r
q_d
</details>

习题6-6图

高 300 V, 阴极与阳极的长均为  $L = 2.5 \times 10^{-2}$  m. 假设电子从阴极射出时的初速度为零, 求:
(1) 该电子到达阳极时所具有的动能和速率; (2) 电子刚从阴极射出时所受的电场力.

6-8 一个导体球半径为 $R_{1}$, 外罩一个半径为 $R_{2}$ 的同心薄导体球壳, 外球壳所带总电荷为 $Q$, 而内球的电势为 $V_{0}$. 求此系统的电势和电场分布.
\*6-9 如图所示,一个半径为 $a$、电荷为 $Q$ 的导体球,现将一个半径为 $b$、均匀带电荷为 $q$ 的圆环放在球旁,圆环的轴线通过球心,环心到球心的距离为 $r$,试求导体球心的电势.
6-10 如图所示,在一个半径为 $R_{1} = 6.0 \mathrm{~cm}$ 的金属球 A 外面套一个同心的金属球壳 B. 已知球壳 B 的内、外半径分别为 $R_{2} = 8.0 \mathrm{~cm}, R_{3} = 10.0 \mathrm{~cm}$. 设球 A 带有总电荷 $Q_{\mathrm{A}} = 3.0 \times 10^{-8} \mathrm{C}$, 球壳 B 带有总电荷 $Q_{\mathrm{B}} = 2.0 \times 10^{-8} \mathrm{C}$. (1) 求球壳 B 内、外表面上所带的电荷以及球 A 和球壳 B 的电势; \* (2) 将球壳 B 接地后断开,再把金属球 A 接地,求金属球 A 和球壳 B 内、外表面上所带的电荷以及球 A 和球壳 B 的电势.

![](images/page_266_image_12.webp)

<details>
<summary>text_image</summary>

q
b
r
Q
a
</details>

习题6-9图

![](images/page_266_image_14.webp)

<details>
<summary>text_image</summary>

B
A
R₁
R₃
R₂
</details>

习题6-10图

6-11 同轴传输线由长直圆柱形导线和同轴的导体圆筒构成, 导线的半径为  $R_{1}$ , 电势为  $V_{1}$ , 圆筒的半径为  $R_{2}$ , 电势为  $V_{2}$ , 如图所示. 试求它们之间距离轴线 r 处 ( $R_{1}<r<R_{2}$ ) 的电场强度.
6-12 一根半径为 $a$ 的长直导线外面套有内半径为 $b$ 的同轴导体圆筒, 导线与导体圆筒间相互绝缘. 已知导线的电势为 $V$, 圆筒接地电势为零. 试求导线与圆筒间的电场强度以及圆筒上的电荷线密度.
6-13 如图所示,两块分别带电荷为  $Q_{1}$ 、 $Q_{2}$  的导体平板平行相对放置,假设导体平板面积为 S,两块导体平板间距为 d,并且  $\sqrt{S} \gg d$ .试证明:(1) 相向的两面,电荷面密度大小相等符号相反;(2) 相背的两面,电荷面密度大小相等符号相同.

![](images/page_267_image_2.webp)

<details>
<summary>text_image</summary>

V₁
R₁
V₂
</details>

习题6-11图

![](images/page_267_image_4.webp)

<details>
<summary>text_image</summary>

Q₁
Q₂
S
d
</details>

习题6-13图

6-14 将带电荷为 $Q$ 的导体板 A 从远处移至不带电的导体板 B 附近(如图所示), 两导体板几何形状完全相同, 面积均为 $S$, 移近后两导体板距离为 $d(d << \sqrt{S})$. (1) 忽略边缘效应, 求两导体板间的电势差; (2) 若将 B 接地, 结果又将如何?
6-15 如图所示,球形金属腔带电荷为  $Q(Q>0)$ , 内半径为 a, 外半径为 b, 腔内距球心 O 为 r 处有一点电荷 q, 求球心的电势.
6-16 如图所示, 在真空中将半径为 R 的金属球接地, 在与球心 O 相距为  $r(r > R)$  处放置一点电荷 q, 不计接地导线上电荷的影响, 求金属球表面上的感应电荷.

![](images/page_267_image_10.webp)

<details>
<summary>text_image</summary>

Q
d
A
B
</details>

习题6-14图

![](images/page_267_image_12.webp)

<details>
<summary>text_image</summary>

q
r
O
a
b
Q
</details>

习题6-15图

![](images/page_267_image_14.webp)

<details>
<summary>text_image</summary>

R
O
r
q
</details>

习题6-16图

\*6-17 珀塞耳教授在他的《电磁学》中写道:“如果从地球上移去一滴水中所有的电子，则地球的电势将会升高几百万伏。”我们不妨将地球视为导体球，取无限远处为零电势，请证明他这句话。
6-18 地球和电离层可当作球形电容器,它们之间相距约  $100 \, km$ ,试估算地球-电离层系统的电容.假设地球与电离层之间为真空.
6-19 两根输电导线的半径为 $3.26 \mathrm{~mm}$, 两导线中心相距 $0.50 \mathrm{~m}$. 导线位于地面上空很高处, 因而大地的影响可以忽略, 求输电导线单位长度的电容.
6-20 电容式计算机键盘的每一个键下面连接一小块金属片,金属片与底板上的另一块金属片间保持一定的空气间隙,构成一小电容器(如图所示).当按键按下时电容发生变化,并通过与之相连的电子线路向计算机发出相应的信号.设金属片面积为 $50.0 \mathrm{~mm}^{2}$,两金属片之间的距离为 $0.600 \mathrm{~mm}$.如果电路能检测出的电容变化量是 $0.250 \mathrm{pF}$,那么按键需要按下多

大的距离才能给出必要的信号？

6-21 人体细胞膜的外表面和内表面分别带有正、负电荷.设一球形细胞膜的厚度为 $5.0\mathrm{nm}$, 细胞膜的相对电容率为5.4, 内、外表面的电荷面密度为 $\mp 5.0\times 10^{-4}\mathrm{C}\cdot \mathrm{m}^{-2}$, 细胞的半径为 $1.0\times 10^{-5}\mathrm{m}$, 求: (1) 细胞膜的内、外表面之间的电势差; (2) 该细胞膜的电容.
6-22 如图所示, 在点 A 和点 B 之间有 5 个电容器. (1) 求 A、B 两点之间的等效电容; (2) 若 A、B 之间的电势差为 12 V, 求  $U_{AC}$ 、 $U_{CD}$  和  $U_{DB}$ .

![](images/page_268_image_6.webp)

<details>
<summary>natural_image</summary>

3D diagram of a pyramid structure with labeled faces (X, Y, Z, D, E, V), no text or symbols present.
</details>

习题 6-20 图

![](images/page_268_image_8.webp)

<details>
<summary>text_image</summary>

4 µF
8 µF
6 µF
24 µF
A
C
D
B
</details>

习题6-22图

6-23 盖革-米勒管可用来测量电离辐射.该管的基本结构如图所示,半径为 $R_{1}$ 的长直导线作为一个电极,半径为 $R_{2}$ 的同轴圆柱筒作为另一个电极.它们之间充以相对电容率 $\varepsilon_{\mathrm{r}} \approx 1$ 的气体.当电离粒子通过气体时,能使其电离.当两极间有电势差时,极板间有电流,从而可测出电离粒子的数量.以 $E_{1}$ 表示半径为 $R_{1}$ 的长直导线附近的电场强度.(1)求极板间电势的关系式;(2)若 $E_{1} = 2.0 \times 10^{6} \mathrm{~V} \cdot \mathrm{m}^{-1}, R_{1} = 0.30 \mathrm{~mm}, R_{2} = 20.0 \mathrm{~mm}$,则两极板间的电势差为多少?
6-24 一片二氧化钛晶片的面积为 $1.0\mathrm{cm}^2$ ，厚度为 $0.10\mathrm{mm}$ ，把平行平板电容器的两极板紧贴在晶片两侧.(1)求电容器的电容；(2)当在电容器的两极板上加 $12\mathrm{V}$ 电压时，极板上的电荷为多少？此时自由电荷和极化电荷的面密度各为多少？(3)求电容器内的电场强度.
6-25 如图所示, 半径 $R = 0.10 \mathrm{~m}$ 的导体球带有电荷 $Q = 1.0 \times 10^{-8} \mathrm{C}$, 导体球外有两层均匀介质, 一层介质的 $\varepsilon_{\mathrm{r}} = 5.0$, 厚度 $d = 0.10 \mathrm{~m}$, 另一层介质为空气, 充满其余空间. 求: (1) 离球心为 $r = 5 \mathrm{~cm}, 15 \mathrm{~cm}, 25 \mathrm{~cm}$ 处的电位移 $\pmb{D}$ 和电场强度 $\pmb{E}$; (2) 离球心为 $r = 5 \mathrm{~cm}, 15 \mathrm{~cm}, 25 \mathrm{~cm}$ 处的电势; (3) 极化电荷面密度.

![](images/page_268_image_14.webp)

<details>
<summary>text_image</summary>

R₁
R₂
</details>

习题6-23图

![](images/page_268_image_16.webp)

<details>
<summary>text_image</summary>

d
O
R
εr
</details>

习题6-25图

6-26 某些细胞壁两侧带有等量的异号电荷.设某细胞壁厚为 $5.2 \times 10^{-9} \mathrm{~m}$, 两表面所带电荷的电荷面密度分别为 $\pm 5.2 \times 10^{-3} \mathrm{C} \cdot \mathrm{m}^{-2}$, 内表面为正电荷.如果细胞壁物质的相对电容率为6.0, 求: (1) 细胞壁内的电场强度; (2) 细胞壁两表面间的电势差.

6-27 一个平板电容器充电后,极板上的电荷面密度为  $\sigma_{0}=4.5\times10^{-3}C\cdot m^{-2}$ , 现将两极板与电源断开,然后再把相对电容率为  $\varepsilon_{r}=2.0$  的电介质插入两极板之间. 此时电介质中的电位移 D、电场强度 E 和极化强度 P 各为多少?

6-28 两块面积为 $S$ 的导体板构成一平板电容器, 导体极板间距离为 $d$. 将平板电容器两极板接到电压为 $U$ 的电源上, 接通电源后在导体极板间的一半插入电容率为 $\varepsilon$ 的电介质, 略去边缘效应. (1) 试比较 $A, B$ 两点的电场强度各为未插入电介质时的多少倍? (2) 假如电容器充满电后, 先断开电源, 再在导体极板间的一半插入电介质, 则结果又将如何?

6-29 如图所示,一个空气平板电容器的极板面积为 S,间距为 d.现将该电容器接到电压为 U 的电源上充电,当(1)充足电后,(2)然后平行插入一块面积相同、厚度为  $\delta(\delta<d)$ 、相对电容率为  $\varepsilon_{r}$  的电介质板,(3)将上述电介质换为同样大小的导体板时,分别求极板上的电荷 Q、极板间的电场强度 E 和电容器的电容 C.

![](images/page_269_image_6.webp)

<details>
<summary>text_image</summary>

U
S
A●
B●
d
</details>

习题6-28图

![](images/page_269_image_8.webp)

<details>
<summary>text_image</summary>

U
S
d
δ
</details>

习题6-29图

6-30 在一根半径为  $R_{1}$  的长直导线外套有氯丁橡胶绝缘护套，护套外半径为  $R_{2}$ ，相对电容率为  $\varepsilon_{r}$ 。设沿轴线导线的电荷线密度为  $\lambda$ ，试求介质层内的电位移 D、电场强度 E 和极化强度 P。

6-31 如图所示,球形电极浮在相对电容率为  $\varepsilon_{r}=3.0$  的油槽中.球的一半浸没在油中,另一半在空气中.已知电极所带净电荷  $Q_{0}=2.0\times10^{-6}C$ ,问球的上、下部分各有多少电荷?

6-32 为了实时检测纺织品、纸张等材料的厚度(待测材料可视作相对电容率为  $\varepsilon_{r}$  的电介质)，通常在生产流

![](images/page_269_image_13.webp)

<details>
<summary>natural_image</summary>

3D diagram of a sphere resting on a rectangular block with radius R labeled (no text or symbols beyond label)
</details>

习题6-31图

水线上设置如图所示的传感装置,其中 A、B 为平板电容器的导体极板, $d_{0}$  为两极板间的距离.试说明检测原理,并推出直接测量量电容 C 与间接测量量厚度 d 之间的函数关系.如果要检测钢板等金属材料的厚度,结果又将如何?

6-33 利用电容传感器测量油料液面高度,其原理如图所示.导体圆管 A 与储油罐 B 相连,圆管的内径为 D,管中心同轴插入一根外径为 d 的导体棒 C,d、D 均远小于管长 L 并且导体圆管与导体棒相互绝缘.试证明:当导体圆管与导体棒之间连接电压为 U 的电源时,圆管上的电荷与液面高度成线性关系(油料的相对电容率为  $\varepsilon_{r}$ ).

![](images/page_270_image_2.webp)

<details>
<summary>text_image</summary>

d
A
S
B
d₀
</details>

习题 6-32 图

![](images/page_270_image_4.webp)

<details>
<summary>text_image</summary>

A C
U
D
h
L
A
B
d
</details>

习题 6-33 图

6-34 共轴的两导体圆筒, 内筒的外半径为 $R_{1}$, 外筒的内半径为 $R_{2}(R_{2}<2R_{1})$, 其间有两层均匀电介质, 内层电介质的电容率为 $\varepsilon_{1}$, 外层电介质的电容率为 $\varepsilon_{2}=\varepsilon_{1}/2$, 两层介质的交界面是半径为 $R$ 的圆柱面. 已知两种电介质的击穿场强相等, 都为 $E_{\mathrm{m}}$. 试证明: 两导体圆筒间的最大电势差为 $U_{\mathrm{m}}=\frac{1}{2}RE_{\mathrm{m}}\ln(R_{2}^{2}/RR_{1})$.

6-35 一个电容为 $0.50 \mu \mathrm{F}$ 的平行平板电容器, 两极板间被厚度为 $0.01 \mathrm{~mm}$ 的聚四氟乙烯薄膜所隔开. 求: (1) 该电容器的额定电压; (2) 电容器贮存的最大能量.

6-36 一个空气平板电容器, 空气层厚为 $1.5 \mathrm{~cm}$, 两极间电压为 $40 \mathrm{kV}$, 该电容器会被击穿吗? 现将一厚度为 $0.30 \mathrm{~cm}$ 的玻璃板插入此电容器, 并与两极平行. 若该玻璃的相对电容率为 7.0, 击穿电场强度为 $10 \mathrm{MV} \cdot \mathrm{m}^{-1}$, 则此时电容器会被击穿吗?

6-37 某介质的相对电容率  $\varepsilon_{r}=2.8$ ，击穿电场强度为  $18\times10^{6}\ V\cdot m^{-1}$ 。如果用它来作平板电容器的电介质，要制作电容为  $0.047\ \mu F$ ，而耐压为  $4.0\ kV$  的电容器，它的极板面积至少要多大？

\*6-38 设想电子是球形的, 其静止能量 $m_0 c^2$ 来自于它的静电能量. 电子电荷不同的分布模型会得出不同的电子半径, 现分别假设 (1) 电子电荷均匀分布在球面上, (2) 电子电荷均匀分布在球体内, 试估算电子的半径.

\*6-39 在达到静电平衡时,导体上的电荷分布总是使得电场的能量为最小值,这称为汤姆孙定理.以一个有厚度的金属球壳为例,当金属球壳带电时,电荷为球对称均匀分布.试论证:只有电荷全都分布在金属球壳外表面时,其电场能量才能达到最小值.

\*6-40 一个空气平板电容器,极板面积为 $S$,极板间距为 $d$,充电至带电 $Q$ 后与电源断开,然后用外力缓缓地将两极板间距拉开到 $2d$.求:(1)电容器能量的改变;(2)此过程中外力所做的功,并讨论此过程中的功能转化关系.

\*6-41 一个用于脉冲激光器的电容需要贮存 $100\mathrm{kJ}$ 的能量, 若设计成空气平板电容器, 两极板之间的空间体积最小是多少? 已知空气的击穿场强为 $3.0 \times 10^{6}\mathrm{V} \cdot \mathrm{m}^{-1}$. 如果电容器的两极板之间充满相对电容率为5.0, 击穿场强为 $3.0 \times 10^{8}\mathrm{V} \cdot \mathrm{m}^{-1}$ 的介质, 介质电容器的最小体积是多少? 空气平板电容器的最小体积是它的多少倍?