# 第七章 恒定磁场和电磁感应

人们发现磁现象要比发现电现象早得多，早在公元前数百年，古籍中就有了磁石 $\left(\mathrm{Fe}_{3}\mathrm{O}_{4}\right)$ 能吸铁的记述。我国东汉时期的王充指出古代的“司南勺”是个指南器，并在11世纪的《武经总要》（成书于1044年）中叙述了制造指南鱼的方法。12世纪初，我国已将指南针用于航海船上，指南针传入欧洲则已是12世纪末（1190年）了。

奥斯特(Hans Christian Oersted,1777—1851),丹麦物理学家.他深信自然界不同现象之间是相互联系的.从这个思想出发,他发现了电流对磁针的作用,从而导致了19世纪中叶电磁理论的统一和发展.

但直到1820年以前，人们虽也曾在自然现象中观察到闪电能使钢针磁化或使磁针退磁等现象，但没能把电现象与磁现象联系起来。因此，长期以来，人们普遍认为电现象和磁现象是互不相关的。在电磁学发展史上，1820年是取得光辉成就的一年。丹麦物理学家奥斯特崇尚康德 $^{①}$ 的各种自然现象是相互关联的学说，他认为闪电过后钢针被磁化绝非偶然现象，他还认为电流流过导体既然能产生热效应、化学效应，为什么不能产生磁效应呢。为此，他从1807年到1820年间，用了近13年的时间，寻找电流对磁针的作用，但因方法不对而未获结果。直到1820年4月的一次实验，终于发现在通电直导线附近小磁针确有偏转。不久，他又发现磁铁也可使通电导线发生偏转。奥斯特的电流与磁体间相互作用的实验于同年7月21日以论文的形式发表后，在欧洲物理学界引起了极大的关注。特别是法国物理学家的工作，将奥斯特的发现推进到了新的更高阶段。同年9月4日安培得知奥斯特的实验后，于9月18日进而发现圆电流与磁针有相似的作用，9月25日又报告了两平行通电直导线间和两圆电流间也都存在相互作用，安培还发现了直电流附近小磁针取向的右手定则，而所有这些都是在一个星期里完成的。这一年的12月毕奥和萨伐尔①发表了长直载流导线所激发的磁场正比于电流 $I$ ，而反比于至导线的垂直距离 $r$ 的实验结果。虽然不久在这个实验的基础上，拉普拉斯②和安培又分别得出了电流元磁场的公式，但由于主要的实验工作是毕奥和萨伐尔完成的，所以通常就称该公式为毕奥-萨伐尔定律。法国物理学家关于电流磁效应的实验和理论研究成果传到了英国以后，英国同行备受鼓舞。法拉第认为既然“电能生磁”，那么“磁也应能生电”。从1821年开始，法拉第就从事“磁变电”的研究，直到1831年8月才发现了电磁感应现象。后经诺埃曼、麦克斯韦等人的工作，给出了电磁感应的数学表达式。电磁感应现象的发现进一步揭示了自然界电现象和磁现象之间的联系，促进了电磁理论的发展，为麦克斯韦电磁场理论的建立奠定了坚实的基础。电磁感应的发现还标志着新的技术革命和工业革命即将到来，使现代电力工业、电工和电子技术得以建立和发展。

![](images/page_212_image_4.webp)

<details>
<summary>natural_image</summary>

Portrait of a man in 19th-century attire, seated with arms crossed (no visible text or symbols)
</details>

![](images/page_212_image_5.webp)

![](images/page_212_image_6.webp)

文档:奥斯特

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 康德(Immanuel Kant,1724—1804)，德国哲学家.他提倡各种自然现象是相互联系的学说.这个学说对当时欧洲的一些科学工作者很有影响.</span></small>

本章着重讨论恒定电流（或相对参考系以恒定速度运动的电荷）激发磁场的规律和性质。主要内容有:恒定电流的电流密度，电源的电动势；描述磁场的物理量——磁感强度 $B$；电流激发磁场的规律——毕奥-萨伐尔定律；反映磁场性质的基本定理——磁场的高斯定理和安培环路定理；磁场对运动电荷的作用力——洛伦兹力和磁场对电流的作用力——安培力；电磁感应定律；动生电动势和感生电动势；自感和互感；磁场能量；麦克斯韦关于有旋电场和位移电流的假设；电磁场、电磁振荡和电磁波的基本概念。

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 毕奥(J. B. Biot, 1774—1862)和萨伐尔(F. Savart, 1791—1841)均为法国物理学家.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 拉普拉斯(Pierre Simon M. de Laplace, 1749—1827), 法国数学家和天文学家.</span></small>

## 章首问题

在日常生活中,为了控制水、煤气等流体的流量,我们经常用到机械阀门.在工业自动控制系统中,为了调整介质的方向、流量、速度和其他参量,经常用到电磁阀.问:

(1) 你了解电磁阀的基本工作原理吗?
(2) 和机械阀门相比,电磁阀有哪些优点?
(3) 你了解电磁阀的应用范围吗?

## 7-1 恒定电流 电流密度 电动势

## -

## 电流

当导体处于静电平衡时,其内部的电场强度 E=0,导体内没有电荷作定向运动,故而导体内不能形成电流.然而,如在导体两端加上电势差(即电压)后,就可使导体内出现电场,这样导体内的自由电子除作热运动外,还要在电场力作用下作宏观的定向运动,形成了电流.

概而言之,电流是由大量电荷作定向运动形成的.一般说,电荷的携带者可以是自由电子、质子、正负离子,这些带电粒子亦称为载流子.由带电粒子定向运动形成的电流叫做传导电流.而带电物体作机械运动时形成的电流叫做运流电流.

在金属导体内,载流子是自由电子,但在历史上,人们把正电荷移动的方向规定为电流的方向,因而电流的方向与负电荷的移动方向恰好相反.

如图 7-1 所示, 在截面积为 S 的一段导体中, 有正电荷从左向右运动. 若在时间间隔 dt 内, 通过截面 S 的电荷为 dq, 则在导体中的电流 I 为通过截面 S 的电荷随时间的变化率, 即

$$
I = \frac {\mathrm{d} q}{\mathrm{d} t} \tag {7-1}
$$

如果导体中的电流不随时间而变化,这种电流叫做恒定电流.

![](images/page_214_image_17.webp)

<details>
<summary>natural_image</summary>

Cross-sectional diagram of a mechanical assembly or valve (no text or symbols visible)
</details>

电磁阀

![](images/page_214_image_19.webp)

<details>
<summary>text_image</summary>

S
I
</details>

图7-1 导体中的电流

![](images/page_215_image_2.webp)

<details>
<summary>text_image</summary>

I
</details>

图 7-2 半球形电极附近导体(大地)电流的分布,各点电流的大小和流向均不相同

![](images/page_215_image_4.webp)

<details>
<summary>text_image</summary>

+Δq
ΔS
P
e_n
α
j
</details>

图 7-3 电流密度

电流是国际单位制中的基本量之一,其单位名称为安培 $^{①}$ ,其符号为 A,  $1\ A = 1\ C \cdot s^{-1}$ . 常用的电流单位还有 mA 和  $\mu A$ .

$$
1 \mu \mathrm{A} = 1 0 ^ {- 3} \mathrm{mA} = 1 0 ^ {- 6} \mathrm{A}
$$

应当指出,电流是标量,不是矢量.虽然人们在实际应用中常说“电流的方向”,但这只是指一群“正电荷的流向”而已.

## 二 电流密度

当电流在大块导体中流动时,导体内各处电流的大小和流向一般不相同,其分布将是不均匀的.图7-2为半球形接地电极,从图中可以看到,在半球形电极附近的导体中,电流的分布是不均匀的.

为了细致地描述导体内各点电流分布的情况,引入一个新的物理量——电流密度矢量j,电流密度的方向和大小规定如下:导体中任意一点电流密度j的方向为该点正电荷的运动方向;j的大小等于在单位时间内,通过该点附近垂直于正电荷运动方向的单位面积的电荷.

如图 7-3 所示, 设想在导体中点 P 处取一面积元  $\Delta S$ , 并使  $\Delta S$  的单位法线矢量  $e_{n}$  与正电荷的运动方向 (即电流密度 j 的方向) 间成  $\alpha$  角. 若在  $\Delta t$  时间内有正电荷  $\Delta q$  通过面积元  $\Delta S$ , 那么按上述规定可得点 P 处电流密度的大小为

$$
j = \frac {\Delta q}{\Delta t \Delta S _ {\perp}} = \frac {\Delta I}{\Delta S \cos \alpha} \tag {7-2}
$$

式中  $\Delta S \cos \alpha$  为面积元  $\Delta S$  在垂直于电流密度方向的投影. 上式可写成

$$
\Delta I = j \cdot \Delta S \tag {7-3a}
$$

通过导体任一有限截面的 $S$ 的电流为

$$
I = \int_ {S} \boldsymbol {j} \cdot \mathrm{d} \boldsymbol {S} \tag {7-3b}
$$

下面我们来简略讨论金属导体的电流和电流密度与自由电子的数密度和漂移速度之间的关系.

从导电的机制来看,金属中存在着大量的自由电子和正离子.正离子构成金属的晶格,而自由电子则在晶格间作无规的热运动，并不断地与晶格相碰撞。当在导体中加了电场以后，自由电子将在电场力的作用下沿与电场强度 $E$ 相反的方向作定向运动，这时自由电子将同时有无规则的热运动和定向运动，正是自由电子的定向运动在导体中形成了宏观电流。我们把自由电子定向运动的平均速度叫做漂移速度，用符号 $\pmb{v}_{\mathrm{d}}$ 表示，漂移速度 $\pmb{v}_{\mathrm{d}}$ 的大小叫漂移速率。如图7-4所示，设导体中自由电子数密度为 $n$，每个电子的漂移速度均为 $\pmb{v}_{\mathrm{d}}$。在导体内取一面积元 $\Delta S$，且 $\Delta S$ 与 $\pmb{v}_{\mathrm{d}}$ 垂直。于是在时间间隔 $\Delta t$ 内，在任一长为 $v_{\mathrm{d}}\Delta t$、截面积为 $\Delta S$ 的柱体里的自由电子都要通过截面积 $\Delta S$，即有 $nv_{\mathrm{d}}\Delta t\Delta S$ 个电子通过 $\Delta S$。考虑到每个电子电荷的绝对值为 $e$，故在 $\Delta t$ 时间内通过 $\Delta S$ 的电荷为 $\Delta q = env_{\mathrm{d}}\Delta t\Delta S$。由式(7-1)和式(7-2)可得导体中 $\Delta S$ 处的电流和电流密度为

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 为纪念法国物理学家安培（André-Marie Ampère, 1775—1836）对电磁学的贡献而命名.</span></small>

$$
\Delta I = e n v _ {\mathrm{d}} \Delta S \tag {7-4}
$$

和 $j = env_{\mathrm{d}}$ (7-5)

上述两式均表明,金属导体中的电流和电流密度均与自由电子数密度和自由电子的漂移速率成正比.

式(7-4)和式(7-5)对一般导体或半导体也可适用,只不过把电子的电荷换成载流子的电荷q,把自由电子的漂移速率换成载流子的平均定向运动速率v就可以了.

## 三 电源的电动势

前面曾指出,要在导体中形成恒定电流,必须在导体两端维持恒定的电势差.怎样才能维持恒定的电势差呢?

在如图 7-5(a) 所示的导电回路中, 如开始时极板 A 和 B 分别带有正、负电荷. A、B 之间有电势差, 这时导线中有电场. 在电场力作用下, 正电荷从极板 A 通过导线移到极板 B, 并与极板 B 上的负电荷中和, 直至两极板间的电势差消失.

但是,如果我们能把正电荷从负极板B沿着两极板间另一路径,移至正极板A上,并使两极板维持正、负电荷不变,这样两极板间就有恒定的电势差,导线中也就有恒定的电流通过.显然,要把正电荷从极板B移至极板A,必须有非静电力 $F'$ 克服静电力F对正电荷做功才能实现[图7-5(b)].这种能提供非静电力的装置称为电源.电源中非静电力 $F'$ 的做功过程,就是把其他形式的能量转化为电能的过程.

为了表述不同电源转化能量的能力,人们引入了电动势这一物理量.我们定义单位正电荷绕闭合回路一周时,非静电力所做的功为电源的电动势.如以 $E_{k}$ 表示非静电电场强度 $^{①}$ ,W为非静电力所做的功, $\varepsilon$ 表示电源电动势,那么由上述电动势的定义,有

![](images/page_216_image_12.webp)

<details>
<summary>text_image</summary>

ΔS
j
v_d
e⁻
I
v_dΔt
</details>

图 7-4 电流与电子漂移速度的关系

![](images/page_216_image_14.webp)

图 7-5 电源内的非静电力把正电荷从负极板移至正极板

$$
\mathcal {E} = \frac {W}{q} = \oint \boldsymbol {E} _ {\mathrm{k}} \cdot \mathrm{d} \boldsymbol {l} \tag {7-6}
$$

考虑到在如图7-5(a)的闭合回路中,外电路的导线中只存在静电场,没有非静电场;非静电电场强度 $E_{k}$ 只存在于电源内部,故在外电路上有

$$
\int_ {\mathrm{外}} E _ {\mathrm{k}} \cdot \mathrm{d} l = 0
$$

这样，式(7-6)可改写为

$$
\mathcal {E} = \oint_ {l} \boldsymbol {E} _ {\mathrm{k}} \cdot \mathrm{d} \boldsymbol {l} = \int_ {\mathrm{内}} \boldsymbol {E} _ {\mathrm{k}} \cdot \mathrm{d} \boldsymbol {l} \tag {7-7}
$$

式(7-7)表示电源电动势的大小等于把单位正电荷从负极经电源内部移至正极时非静电力所做的功.

电动势虽不是矢量,但为了便于判断在电流流通时非静电力是做正功还是做负功(也就是电源是放电,还是被充电),通常把电源内部电势升高的方向,即从负极经电源内部到正极的方向,规定为电动势的方向.电动势的单位和电势的单位相同.

## 本节练习

1 金属导线中有恒定电流通过时,导线内出现的电场是否单纯属于静电场?
2 在通常情况下,导体中电子漂移的速率很小.例如在半径为0.81 mm的铜导线中通过导线的电流大小为15 A,则电子的漂移速率只有 $5.36 \times 10^{-4} \, m \cdot s^{-1}$ .但为什么开关接通后,室内的灯会亮得那样快呢?
3 电源所起的作用与静电场有何不同？

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 非静电电场强度 $E_{\mathrm{k}}$ 是一种等效说法，它是指作用在单位正电荷上的非静电力.在电源内部， $E_{\mathrm{k}}$ 的方向与静电电场强度 $\pmb{E}$ 的方向相反.</span></small>

## 7-2 磁感强度 毕奥-萨伐尔定律 磁场的高斯定理

![](images/page_218_image_3.webp)

## 磁感强度

## 1 磁场

从静电场的研究中我们已经知道,在静止电荷周围的空间存在着电场,静止电荷间的相互作用是通过电场来传递的.电流间(包括运动电荷间)的相互作用也是通过场来传递的,这种场称为磁场.磁场是存在于运动电荷周围空间除电场以外的一种特殊物质,磁场对位于其中的运动电荷有力的作用.因此,运动电荷与运动电荷之间、电流与电流之间、电流(或运动电荷)与磁铁之间的相互作用,都可以看成是它们中任意一个所激发的磁场对另一个施加作用力的结果,恒定电流激发的磁场称为静磁场或恒定磁场.

## 2 磁感强度

在静电学中,为了描述空间某点电场的性质,我们可以在该点放一静止试验电荷 $q_{0}$ 并考察 $q_{0}$ 所受电场力 $\pmb{F}$ 的特性,由此引入电场强度 $\pmb {E} = \pmb {F} / q_{0}$ 来定量地描述该处的电场.与此类似,我们将从磁场对运动电荷的作用力,引出磁感强度 $\pmb{B}^{\text{①}}$ 来定量地描述磁场.但是,磁场作用在运动电荷上的力不仅与电荷的多少有关,而且还与电荷运动速度的大小及方向有关.所以,磁场作用在运动电荷上的力比电场作用在静止电荷上的力要复杂得多.因此,对 $\pmb{B}$ 的定义比对 $\pmb{E}$ 的定义也要复杂些.下面我们以运动电荷在磁场力的作用下发生偏转这一事实为对象,进行分析研究.

图 7-6(a) 为一阴极射线管, 当阴极和阳极之间有一定的电压时, 从阴极射出一束沿水平方向运动的电子束. 若电子束所经过的区域没有外磁场, 电子束将沿水平方向运动 [图 7-6(a)]. 若将一条形磁铁的 N 极靠近电子束时, 电子束的路径将发生弯曲 [图 7-6(b)], 这表明, 电子受到磁场力的作用.

实验表明,运动电荷在磁场中所受的磁场力,不仅与其电荷的正负和电荷量多少有关,而且还与其运动速度的大小和方向密

![](images/page_218_image_11.webp)

<details>
<summary>text_image</summary>

阴极
电子束
阳极
</details>

(a)

![](images/page_218_image_13.webp)

<details>
<summary>text_image</summary>

电子束偏转
</details>

(b)

图 7-6 运动电荷在磁场中受到作用

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 表述磁场的强度的物理量,似以用“磁场强度”为最好.但由于历史等方面的原因,现在一般都用“磁感[应]强度”这个物理量来表述.磁感强度 B 是与电场强度 E 对应的物理量.</span></small>

![](images/page_219_image_2.webp)

<details>
<summary>text_image</summary>

z
B
O
S
N
y
x
</details>

图 7-7 运动电荷速度与磁感强度平行时所受磁场力为零

切相关.实验中发现:

（1）电荷 q 经过磁场中某点，当其速度 v 与某一特定方向平行时，电荷不受磁场力的作用。将小磁针置于该处，会发现小磁针 N 极的指向与运动电荷的速度方向平行，我们将小磁针 N 极的指向规定为该处磁感强度 B 的方向（如图 7-7 所示）。
（2）当正电荷+q速度v的方向与其所在处B的方向之间的夹角为 $\alpha(\alpha\neq0,\pi)$ 时，磁场力的大小 $F_{m}$ 和 $qv\sin\alpha$ 成正比，且比值 $F_{m}/(qv\sin\alpha)$ 对于确定的场点有唯一的量值。可见，这一比值可以表明该场点处磁场的强弱，因此我们将其定义为该处磁感强度B的大小，即

$$
B = \frac {F _ {\mathrm{m}}}{q v \sin \alpha} \tag {7-8}
$$

由此可得,作用于运动电荷 q 上磁场力的大小为

$$
F _ {\mathrm{m}} = q v B \sin \alpha
$$

一般情况下,磁场中的各点磁感强度的大小和方向都不相同.

（3）正电荷+q速度v的方向与磁感强度B的方向不平行时，其所受磁场力 $F_{m}$ 的方向总是垂直于v和B所确定的平面，且 $F_{m}$ 、v与B相互构成右手螺旋关系。将这一结果与式(7-8)结合，我们就得到了磁场力 $F_{m}$ 的矢量表达式:

$$
F _ {\mathrm{m}} = q \boldsymbol {v} \times \boldsymbol {B} \tag {7-9}
$$

式中矢量 B 代表运动电荷所在处的磁感强度. 式(7-9)定义的这个表示磁场作用于运动电荷的力  $F_{m}$  又称为洛伦兹力. 由式(7-9)可知, 两个点电荷 +q 和 -q 分别以相同的速度运动到磁场中的同一点时, 它们所受的磁场力大小相等、方向相反.

在国际单位制中，B 的单位是  $N \cdot s \cdot C^{-1} \cdot m^{-1}$  或  $N \cdot A^{-1} \cdot m^{-1}$ ，其名称为特斯拉 $^{①}$ ，符号为 T，即

$$
1 \mathrm{T} = 1 \mathrm{N} \cdot \mathrm{A} ^ {- 1} \cdot \mathrm{m} ^ {- 1}
$$

表 7-1 列出了有关自然界的一些磁场的近似值.

<table><tr><td colspan="4">表7-1 有关自然界的一些磁场(近似值)</td></tr><tr><td>中子星(估算)</td><td> $10^{8}$ T</td><td>太阳表面的磁场</td><td> $10^{-2}$ T</td></tr><tr><td>超导电磁铁</td><td>5~40 T</td><td>地球两极附近</td><td> $6 \times 10^{-5}$ T</td></tr><tr><td>大型电磁铁</td><td>1~2 T</td><td>太阳在地球轨道上的磁场</td><td> $3 \times 10^{-9}$ T</td></tr><tr><td>地球赤道附近</td><td> $3 \times 10^{-5}$ T</td><td>人体磁场</td><td> $10^{-12}$ T</td></tr></table>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 特斯拉(Nikola Tesla,1856—1943)，美籍塞尔维亚电气工程师.他于1888年发明旋转磁场，并于1889—1890年制成交流发电机，此后还研制成多相发电机、电动机、变压器以及输变电系统.他对人类广泛而安全地进入电气化时代，作出了杰出贡献.为此，1956年国际电气学会以特斯拉作为磁感强度单位的名称.</span></small>

顺便指出,如果磁场中某一区域内各点的磁感强度 B 都相同,即该区域内各点 B 的方向一致、大小相等,那么,该区域内的磁场就叫做均匀磁场.不符合上述情况的磁场就是非均匀磁场.

## 二 毕奥-萨伐尔定律

下面我们将介绍恒定电流激发磁场的规律.在静磁场中,任意一点的磁感强度 B 仅是空间坐标的函数,而与时间无关.

## 1 毕奥-萨伐尔定律

与静电场中计算任意带电体在某点电场强度 E 的思路相仿, 对于载流导线, 把流过某一线元矢量 dl 的电流 I 与 dl 的乘积 Idl 称为电流元, 把电流的流向作为线元矢量的方向, 则一载流导线可以看成是由许多个电流元 Idl 连接而成. 这样, 载流导线在磁场中某点所激发的磁感强度 B, 就是由这导线的所有电流元在该点所激发的 dB 的叠加. 而电流元 Idl 在空间某点激发的磁感应强度 dB 由毕奥-萨伐尔定律给出. 毕奥-萨伐尔定律的表述如下:

如图 7-8 所示, 电流元 Idl 在真空中某点 P 处的磁感强度 dB 的大小, 与电流元的大小 Idl 成正比, 与电流元 Idl 和由电流元 Idl 到点 P 的矢量 r 间夹角  $\theta$  的正弦成正比, 与电流元到点 P 的距离 r 的二次方成反比. dB 的方向沿矢积 dl×r 的方向. 毕奥-萨伐尔定律的数学表达式为

$$
\mathrm{d} B = \frac {\mu_ {0}}{4 \pi} \frac {I \mathrm{d} l \times r}{r ^ {3}} = \frac {\mu_ {0}}{4 \pi} \frac {I \mathrm{d} l \times e _ {r}}{r ^ {2}} \tag {7-10}
$$

$\mu_{0}$  叫做真空磁导率, 其值为  $\mu_{0}=4\pi\times10^{-7}\ N\cdot A^{-2}, e_{r}$  为沿矢量 r 的单位矢量. dB 的大小为

$$
\mathrm{d} B = \frac {\mu_ {0}}{4 \pi} \frac {I \mathrm{d} l \sin \theta}{r ^ {2}}
$$

任意载流导线在点 P 处的磁感强度 B 可以由式 (7-10) 求得:

$$
\boldsymbol {B} = \int \mathrm{d} \boldsymbol {B} = \int \frac {\mu_ {0} I}{4 \pi} \frac {\mathrm{d} \boldsymbol {l} \times \boldsymbol {e} _ {r}}{r ^ {2}} \tag {7-11}
$$

应当指出,导体中的电流是导体中大量自由电子作定向运动形成的,因此,可以认为电流激发的磁场,其实是由运动电荷所激发的.因而运动电荷所激发的磁场的磁感强度可由毕奥-萨伐尔定律求得 $^{①}$ .下面应用毕奥-萨伐尔定律来讨论几种载流导体所激发的磁场.

![](images/page_220_image_14.webp)

<details>
<summary>text_image</summary>

dB
Idl
Idl
θ
e_r
r
dB
P
</details>

图7-8 电流元的磁感强度的方向

![](images/page_220_image_16.webp)

![](images/page_220_image_17.webp)

文档:毕奥

![](images/page_220_image_19.webp)

![](images/page_220_image_20.webp)

文档:萨伐尔

![](images/page_220_image_22.webp)

![](images/page_220_image_23.webp)

视频: 毕奥-萨伐尔定律的来龙去脉

## 2 毕奥-萨伐尔定律应用举例

例1

如图 7-9 所示, 在真空中有一通有电流 I 的长直导线 CD, 试求此长直导线附近任意一点 P 处的磁感强度 B. 已知点 P 与长直导线间的垂直距离为  $r_{0}$ .

![](images/page_221_image_6.webp)

<details>
<summary>text_image</summary>

z
θ₂
D
θ
dz
eᵣ
r
z
I
O
r₀
P
dB
y
x
C
θ₁
仅供个人科研教学使用！
</details>

图7-9

[分析] 选如图7-9所示的坐标系,其中Oy轴过点P,Oz轴沿长直导线CD.取电流元Idz,r为点P相对于Idz的位矢, $\theta$ 为Idz与r之间的夹角,由毕奥-萨伐尔定律,电流元Idz在点P激发的磁感强度dB的大小为

$$
\mathrm{d} B = \frac {\mu_ {0}}{4 \pi} \frac {I \mathrm{d} z \sin \theta}{r ^ {2}}
$$

dB 的方向垂直于 Oyz 平面且沿 x 轴负向. 从图 7-9 可以看出, 长直导线上所有电流元在点 P 激发的 dB 方向均相同, 因此点 P 总磁感强度的大小就等于各个电流元的磁感强度大小之和.

[解答] $B = \int \mathrm{d}B = \frac{\mu_0}{4\pi}\int_{CD}\frac{Idz\sin\theta}{r^2}$

从图 7-9 可以看出 z、r 和  $\theta$  之间有如下关系:

$$
z = - r _ {0} \cot \theta , \quad r = r _ {0} / \sin \theta
$$

于是， $dz=r_{0}d\theta/\sin^{2}\theta$ ，因而上式可写成

$$
B = \frac {\mu_ {0} I}{4 \pi r _ {0}} \int_ {\theta_ {1}} ^ {\theta_ {2}} \sin \theta \mathrm{d} \theta
$$

$\theta_{1}$  和  $\theta_{2}$  分别是直电流的始点 C 和终点 D 处电流流向与该处到点 P 的矢量 r 间的夹角（图 7-9）。由上式的积分得

$$
B = \frac {\mu_ {0} I}{4 \pi r _ {0}} (\cos \theta_ {1} - \cos \theta_ {2}) (\mathrm{方向沿} x \mathrm{轴负向}) (1)
$$

如果载流直导线可视为一“无限长”直导线，那么，可近似取  $\theta_{1}=0,\theta_{2}=\pi$  。这样由式(1)可得

$$
B = \frac {\mu_ {0} I}{2 \pi r _ {0}} \tag {2}
$$

这就是一可视为“无限长”载流直导线附近的磁感强度,它表明,其磁感强度与电流 I 成正比,与场点到导线的垂直距离成反比.可以指出,上述结论与毕奥-萨伐尔早期的实验结果是一致的.

[注意] 对于“无限长”直导线, 其周围的磁感强度大小为  $B=\mu_{0}I/2\pi r_{0}$ , 其方向与电流之间遵从右手螺旋定则 [见图 7-12(c)].

[拓展] 试分析“半无限长”直导线，即  $\theta_{1}=\frac{\pi}{2}$ ， $\theta_{2}=\pi\left(\text{或 } \theta_{1}=0, \theta_{2}=\frac{\pi}{2}\right)$  时，导线周围的磁场分布.

例 2

如图 7-10 所示, 设在真空中, 有一半径为 R 的载流导线, 通过的电流为 I, 通常称作圆电流. 试求通过圆心并垂直于圆形导线平面的轴线上任意点 P 处的磁感强度.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 可参阅马文蔚等改编《物理学》(第六版)上册第7-4节之“运动电荷的磁场”，高等教育出版社，2014年.</span></small>

![](images/page_222_image_2.webp)

<details>
<summary>text_image</summary>

y
dl
e_r
θ=90°
α
O
r
R
z
x
φ
P
dB⊥
dB
φ
α
dB_x
x
</details>

图 7-10

[分析] 选取如图7-10所示的坐标系，在圆电流上任取一电流元Idl, Idl到点P的矢量为r.Idl在点P激起的磁感强度为dB(图7-10).可将dB分解成沿Ox轴的分量 $dB_{x}=dB\cos\alpha$ ，和垂直于Ox轴的分量 $dB_{\perp}=dB\sin\alpha$ 。考虑到圆上任一直径两端的电流元对Ox轴的对称性，所有电流元在点P处的 $dB_{\perp}$ 的总和应为零，所以只需计算点P处 $dB_{x}$ 的总和即可得到磁感强度的大小。

[解答] 由毕奥-萨伐尔定律可得

$$
\mathrm{d} B = \frac {\mu_ {0}}{4 \pi} \frac {I \mathrm{d} l \times e _ {r}}{r ^ {2}}
$$

由于 dl 与  $e_{r}$  垂直, 所以 dB 的值为

$$
\mathrm{d} B = \frac {\mu_ {0}}{4 \pi} \frac {I \mathrm{d} l}{r ^ {2}}
$$

由对称性分析可以得到

$$
B = \int_ {l} \mathrm{d} B _ {x} = \int_ {l} \mathrm{d} B \cos \alpha = \int_ {l} \frac {\mu_ {0}}{4 \pi} \frac {I \mathrm{d} l}{r ^ {2}} \cos \alpha
$$

由于  $\cos\alpha=R/r$ ，且对给定点 P 来说，r、I 和 R 都是常量，故有

$$
B = \frac {\mu_ {0}}{4 \pi} \frac {I R}{r ^ {3}} \int_ {0} ^ {2 \pi R} \mathrm{d} l = \frac {\mu_ {0}}{2} \frac {R ^ {2} I}{r ^ {3}} = \frac {\mu_ {0}}{2} \frac {R ^ {2} I}{\left(R ^ {2} + x ^ {2}\right) ^ {3 / 2}} \tag {1}
$$

B 的方向垂直于圆形导线平面沿 Ox 轴正向.

[注意] 由式(1)可以看出, 当 x=0 时, 则圆心点

O 处的磁感强度 B 的数值为

$$
B = \frac {\mu_ {0} I}{2 R} \tag {2}
$$

B 的方向垂直于圆形导线平面, 沿 Ox 轴正向.

若  $x \gg R$ ，即场点 P 在远离原点 O 的 Ox 轴上，则  $(R^{2} + x^{2})^{3/2} \approx x^{3}$ 。由式(1)可得

$$
B = \frac {\mu_ {0} I R ^ {2}}{2 x ^ {3}}
$$

圆电流的面积为  $S=\pi R^{2}$ ，上式可写成

$$
B = \frac {\mu_ {0} I S}{2 \pi x ^ {3}} \tag {3}
$$

[拓展] 我们引入磁矩 m 来描述载流线圈的性质. 如图 7-11 所示, 有一平面圆电流, 其面积为 S, 电流为 I,  $e_{n}$  为圆电流平面的单位正法线矢量, 它与电流 I 的流向遵守右手螺旋定则, 即右手四指顺着电流流动方向回转时, 大拇指的指向为圆电流单位正法线矢量  $e_{n}$  的方向. 我们定义圆电流的磁矩 m 为

![](images/page_222_image_23.webp)

<details>
<summary>text_image</summary>

S
I
eₙ
m
</details>

图 7-11 磁矩

$$
m = I S e _ {n} \tag {4}
$$

m 的方向与圆电流的单位正法矢  $e_{n}$  的方向相同, m 的量值为 IS. 应当指出, 上式对任意形状的载流线圈都是适用的.

考虑到圆电流磁矩的矢量关系  $m = ISe_{n}$ ，于是，本节例2中圆电流的磁感强度式(3)可写成如下矢量形式:

$$
B = \frac {\mu_ {0}}{2 \pi} \frac {m}{x ^ {3}} = \frac {\mu_ {0}}{2 \pi} \frac {m}{x ^ {3}} e _ {n}
$$

![](images/page_223_image_2.webp)

<details>
<summary>text_image</summary>

I
N
S
S
N
</details>

(a)

![](images/page_223_image_4.webp)

<details>
<summary>text_image</summary>

I
仅供
</details>

(b)

![](images/page_223_image_6.webp)

<details>
<summary>text_image</summary>

I
B线
</details>

(c)

图 7-12 载流长直导线的磁感线

## 三 磁场的高斯定理

## 1 磁感线

为了形象地反映磁场的分布情况,就像在静电场中用电场线来表示静电场分布那样,我们将用一些设想的曲线来表示磁场的分布.由于给定磁场中某一点磁感强度 B 的大小和方向都是确定的,因此我们规定曲线上每一点的切线方向就是该点的磁感强度 B 的方向,而曲线的疏密程度则表示该点磁感强度 B 的大小.这样的曲线叫做磁感线或 B 线.磁感线是人为地画出来的,并非磁场中真的有这种线存在.

磁场中的磁感线可借助小磁针或铁屑显示出来.如果在垂直于长直载流导线的玻璃板上撒上一些铁屑,这些铁屑将被磁场磁化,可以当作一些细小的磁针,它们在磁场中会形成如图7-12(a)和(b)所示的分布图样.由载流长直导线的磁感线图形可以看出,磁感线的回转方向和电流之间的关系遵从右手螺旋定则,即用右手握住导线,使大拇指伸直并指向电流方向,这时其他四指弯曲的方向,就是磁感线的回转方向[图7-12(c)].

图 7-13 是圆形电流和载流长直螺线管的磁感线图形. 它们的磁感线方向, 也可由右手螺旋定则来确定. 不过这时要用右手握住螺线管(或圆电流), 使四指弯曲的方向沿着电流方向, 而伸直大拇指的指向就是螺线管内(或圆电流中心处)磁感线的方向.

由上述几种典型的载流导线磁感线的图形可以看出,磁感线具有如下特性:

（1）由于磁场中某点的磁场方向是确定的，所以磁场中的磁感线不会相交。磁感线的这一特性和电场线是一样的。
（2）载流导线周围的磁感线都是围绕电流的闭合曲线，没有起点，也没有终点。磁感线的这个特性和静电场中的电场线不同，静电场中的电场线起始于正电荷，终止于负电荷。

## 2 磁通量 磁场的高斯定理

为了用磁感线描述磁场的强弱,对磁感线的密度规定如下:磁场中某点处垂直于B矢量的单位面积上通过的磁感线数目(磁感线密度)等于该点B的数值.因此,B大的地方,磁感线就密集;B小的地方,磁感线就稀疏.对均匀磁场来说,磁场中的磁感线相互平行,各处磁感线密度相等;对非均匀磁场来说,磁感线相互不平行,各处磁感线密度不相等.

通过磁场中某一曲面的磁感线数叫做通过此曲面的磁通量，

用符号  $\Phi$  表示.

如图 7-14(a) 所示, 在磁感强度为 B 的均匀磁场中, 取一面积矢量 S, 其大小为 S, 其方向用它的单位法线矢量  $e_{n}$  来表示, 有  $S = Se_{n}$ , 在图中  $e_{n}$  与 B 之间的夹角为  $\theta$ . 按照磁通量的定义, 通过面 S 的磁通量为

$$
\Phi = B S \cos \theta \tag {7-12a}
$$

用矢量来表示,上式为

$$
\Phi = \boldsymbol {B} \cdot \boldsymbol {S} = \boldsymbol {B} \cdot S \boldsymbol {e} _ {\mathrm{n}} \tag {7-12b}
$$

在非均匀磁场中,通过任意曲面的磁通量怎样计算呢?

在如图 7-14(b) 所示的曲面上取一面积元矢量 dS，它所在处的磁感强度 B 与单位法线矢量  $e_{n}$  之间的夹角为  $\theta$ ，则通过面积元 dS 的磁通量为

$$
\mathrm{d} \Phi = B \mathrm{d} S \cos \theta = B \cdot \mathrm{d} S
$$

而通过某一有限曲面的磁通量  $\Phi$  就等于通过这些面积元 dS 上的磁通量  $d\Phi$  的总和, 即

$$
\Phi = \int_ {S} \mathrm{d} \Phi = \int_ {S} B \cos \theta \mathrm{d} S = \int_ {S} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {S} \tag {7-13}
$$

对于闭合曲面来说,人们规定其单位正法线矢量 $e_{n}$ 的方向垂直于曲面向外.依照这个规定,当磁感线从曲面内穿出时 $(\theta<\pi/2,\cos\theta>0)$ ,磁通量是正的;而当磁感线从曲面外穿入时 $(\theta>\pi/2,\cos\theta<0)$ ,磁通量是负的.由于磁感线是闭合的,因此对任一闭合曲面来说,有多少条磁感线进入闭合曲面,就一定有多少条磁感线穿出闭合曲面.也就是说,通过任意闭合曲面的磁通量必等于零,即

$$
\oint_ {S} B \cos \theta \mathrm{d} S = 0
$$

或

$$
\oint_ {S} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {S} = 0 \tag {7-14}
$$

上述结论也叫做磁场的高斯定理,它是表明磁场性质的重要定理之一.虽然式(7-14)和静电场的高斯定理 $\left(\oint_{S}E\cdot\mathrm{d}S=\sum q/\varepsilon_{0}\right)$ 在形式上相似,但两者有着本质上的区别.通过任意闭合曲面的电场强度通量可以不为零,而通过任意闭合曲面的磁通量必为零.

在国际单位制中，B 的单位是特斯拉，S 的单位是平方米， $\Phi$  的单位名称为韦伯 $^{①}$ ，其符号为 Wb，有

![](images/page_224_image_18.webp)

<details>
<summary>text_image</summary>

I
S
N
- - - - - - +
</details>

(a)

![](images/page_224_image_20.webp)

<details>
<summary>text_image</summary>

S
I
N
I
I
</details>

(b)

图 7-13 圆电流和载流长直螺线管的磁感线

![](images/page_224_image_23.webp)

<details>
<summary>text_image</summary>

e_n
θ
S_⊥
θ
S
B
</details>

(a)

![](images/page_224_image_25.webp)

<details>
<summary>text_image</summary>

e_n
θ
dS
B
B
</details>

(b)

图7-14 磁通量

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 韦伯(W.E.Weber,1804—1891),德国物理学家.他与C.F.高斯合作于1833年制成第一台有线电报机,1834年又一起组织了磁学联合会,并创建了地磁观测网.</span></small>

![](images/page_225_image_2.webp)

图 7-15 洛伦兹力

$$
1 \mathrm{Wb} = 1 \mathrm{T} \times 1 \mathrm{m} ^ {2}
$$

## 本节练习

1 对于磁感强度 B, 其方向我们是这样规定的: 当正电荷 +q 以速度 v 经过磁场中某点时, 若它不受磁场力的作用 (即 F = 0), 且在该点放上小磁针, 磁针 N 极指向与速度方向一致时, 则规定此时正电荷速度的方向为该点 B 的方向. 为什么不把运动电荷受磁力的方向定义为磁感强度 B 的方向呢?
2 如果一个电子在通过空间某一区域时,电子运动的路径不发生偏转,我们能否说这个区域没有磁场?
3 比较点电荷的场强公式 $\mathrm{d}E = \frac{1}{4\pi\varepsilon_0}\frac{\mathrm{d}q}{r^2} e_r$ 与毕奥-萨伐尔定律 $\mathrm{dB} = \frac{\mu_0}{4\pi}\frac{I\mathrm{d}l\times r}{r^3}$ 之间的异同.
4 均匀磁场与非均匀磁场的磁感线分布有何不同？

## 7-3 洛伦兹力 安培力

这一节将首先讨论带电粒子在磁场中运动时所受的力——洛伦兹力，以及带电粒子在电场和磁场中运动的一些例子。然后讨论电流元 Idl 在磁场中所受的力——安培力，以及载流线圈在均匀磁场中所受的力矩，通过这些讨论，我们可以了解电磁学的一些基本原理在科学技术上的应用。

## 一 洛伦兹力

在静电场中,若点 P 的电场强度为 E,则处于该点的电荷为 +q 的带电粒子所受的电场力为

$$
F _ {\mathrm{e}} = q E
$$

若点 P 处的磁感强度为 B，且电荷为 +q 的带电粒子以速度 v 通过点 P，如图 7-15 所示，那么由式 (7-9) 可知，作用在带电粒子上的磁场力为

$$
F _ {\mathrm{m}} = q \boldsymbol {v} \times \boldsymbol {B} \tag {7-15}
$$

$F_{m}$  叫做洛伦兹力 $^{①}$ .  $F_{m}$  的方向垂直于运动电荷的速度 v 和磁感强度 B 所组成的平面, 且符合右手螺旋定则: 即以右手四指由 v 经小于  $180^{\circ}$  的角转向 B, 此时, 拇指的指向就是正电荷所受洛伦兹力的方向. 由式 (7-15) 还可以看出, 当电荷为 +q 时,  $F_{m}$  的方向与  $v \times B$  的方向相同; 当电荷为 -q 时,  $F_{m}$  的方向则为  $-v \times B$  的方向.

在普遍的情况下,带电粒子若既在电场又在磁场中运动,那么作用在带电粒子上的力应为电场力 qE 和洛伦兹力  $qv \times B$  之和,即

$$
\boldsymbol {F} = q \boldsymbol {E} + q \boldsymbol {v} \times \boldsymbol {B}
$$

![](images/page_226_image_5.webp)

## 带电粒子在磁场中的运动及其应用举例

## 1 回旋半径和回旋频率

设在磁感强度为 B 的均匀磁场中,有电荷为 +q, 质量为 m 的带电粒子以与 B 垂直的初速度  $v_{0}$  进入磁场中, 如图 7-16 所示 $^{②}$ . 如略去重力作用, 则作用在带电粒子上的力仅为洛伦兹力  $F_{m}$ , 其大小为  $F_{m}=qv_{0}B$ , 其方向垂直于  $v_{0}$  与 B 所构成的平面. 所以, 带电粒子进入磁场后将以速率  $v_{0}$  作匀速圆周运动. 根据牛顿第二定律有

$$
q v _ {0} B = m \frac {v _ {0} ^ {2}}{R}
$$

其中 R 为带电粒子作匀速圆周运动的轨道半径,也称回旋半径.
由上式得

$$
R = \frac {m v _ {0}}{q B} \tag {7-16}
$$

上式表明,半径 R 与电荷速度  $v_{0}$  的值成正比,与磁感强度 B 的值成反比.

我们把粒子运行一周所需要的时间叫做回旋周期,用符号 T 表示,有

$$
T = \frac {2 \pi R}{v _ {0}} = \frac {2 \pi m}{q B} \tag {7-17a}
$$

![](images/page_226_image_15.webp)

<details>
<summary>text_image</summary>

+q
v₀
F
R
B
F
F
+F
v₀
+q
v₀
</details>

图 7-16 带电粒子的  $v_{0}$  与 B 垂直时的运动

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 一般也称 $F = qE + q\pmb{v}\times \pmb{B}$ 为洛伦兹力，而将最早由洛伦兹提出的 $F_{\mathrm{m}} = q\pmb{v}\times \pmb{B}$ 称为磁场力.本书仍称 $q\pmb{v}\times \pmb{B}$ 为洛伦兹力.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 为在图上表示 B 的方向, 符号“×”表示 B 的方向垂直纸面向里; 符号“·”表示 B 的方向垂直纸面向外. 其他矢量也可这样表示其方向.</span></small>

![](images/page_227_image_2.webp)

<details>
<summary>text_image</summary>

速度选择器
P₁
+
-
B
S₁
S₂
B′
R
照相底片
S₃
</details>

图 7-17 质谱仪的示意图

单位时间内粒子所运行的圈数叫做回旋频率,用f表示,有

$$
f = \frac {1}{T} = \frac {q B}{2 \pi m} \tag {7-17b}
$$

由上面可以看出,带电粒子将在垂直于 B 的平面内作匀速圆周运动,其回旋频率 f 与粒子的速率无关,但回旋半径 R 与速率有关,速率越大的粒子,其回旋半径也越大. $^{①}$

## 2 质谱仪

图 7-17 是一种质谱仪 $^{②}$ 的示意图. 我们分两步进行讨论, 第一步: 从离子源(图中未画出)产生带电为 +q 的正离子, 以速度 v 经过狭缝  $S_{1}$  和  $S_{2}$  之后, 进入速度选择器. 设速度选择器中  $P_{1}$ 、 $P_{2}$  两平行板之间的均匀电场的电场强度为 E, 而垂直纸面向外的均匀磁场的磁感强度为 B. 正离子在  $P_{1}$  和  $P_{2}$  之间同时受到电场力  $F_{e}=qE$  和磁场力  $F_{m}=qv\times B$  的作用, 当  $F_{e}=F_{m}$ , 即  $qE=qv\times B$  时, 可得

$$
v = \frac {E}{B}
$$

显然,对于给定的 E 和 B, 只有正离子的速度满足 v = E / B 时, 它们所受合力为零, 才能不偏转而是径直穿过  $P_{1}$ 、 $P_{2}$  从狭缝  $S_{3}$  射出.

第二步:正离子由  $S_{3}$  射出后,进入另一个磁感强度为  $B'$  的匀强磁场区域,磁场的方向也是垂直纸面向外的,但在此区域中没有电场.这时正离子只受磁场力  $F_{m}' = qv \times B'$  的作用,在其作用下,正离子将以半径 R 作匀速圆周运动.若离子的质量为 m,则有

$$
q v B ^ {\prime} = m \frac {v ^ {2}}{R}
$$

所以

$$
m = \frac {q B ^ {\prime} R}{v}
$$

由于  $B'$  和离子的速度 v 是已知的, 且假定每个离子的电荷都是相等的, 从上式可以看出, 离子的质量和它的轨道半径成正比.

如果这些离子中有不同质量的同位素,它们的轨道半径就不一样,将分别射到照相底片上不同的位置,形成若干线状谱的细条纹,每一条纹相当于一定质量的离子.从条纹的位置可以推算出轨道半径 R，从而算出它们的相应质量，所以，这种仪器叫做质谱仪。图 7-18 表示锗的质谱，条纹表示质量数为 70, 72, … 的锗的同位素  ${}^{70}Ge, {}^{72}Ge, \cdots$

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 式(7-17a)和式(7-17b)只适用于带电粒子速度远小于光速的非相对论情形.关于带电粒子的速度接近光速时的讨论,参阅马文蔚等改编《物理学》(第六版)上册第7-7节,高等教育出版社,2014年.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 质谱仪是用物理方法分析同位素的仪器，是由英国实验化学家和物理学家阿斯顿(F.W.Aston,1877—1945)在1919年创制的，当年用它发现了氯和汞的同位素.以后几年内又发现了许多种同位素，特别是一些非放射性的同位素.为此，阿斯顿于1922年获诺贝尔化学奖.阿斯顿仅拥有学士学位，他的成才主要得力于在长期的实验室平凡工作中力求进取的精神和毅力.</span></small>

采用某种收集装置代替照相底片,就能进而得知各种同位素的相对成分 $^{①}$ .利用质谱仪既可发现新同位素及其所占百分比,也能从分离同位素中提供某一特需的同位素产品,其最大优点,在于整个过程简捷可靠.

## 3 磁聚焦

当带电粒子的初速 $v_{0}$ 与磁感强度B垂直时，带电粒子在磁场中作圆周运动，若 $v_{0}$ 与B之间有任意夹角时，带电粒子将遵从怎样的运动规律呢？如图7-19所示，设在均匀磁场中的磁感强度B的方向沿z轴正向，带电粒子的初速 $v_{0}$ 与B之间夹角为 $\theta$ 。于是，可将初速 $v_{0}$ 分解为:平行于B的纵向分矢量 $v_{//}$ 和垂直于B的横向分矢量 $v_{\perp}$ 。它们的值分别为 $v_{//}=v_{0}\cos\theta$ 和 $v_{\perp}=v_{0}\sin\theta$ 。带电粒子所受的洛伦兹力为

$$
F _ {\mathrm{m}} = q \boldsymbol {v} \times \boldsymbol {B} = q \boldsymbol {v} _ {\perp} \times \boldsymbol {B} + q \boldsymbol {v} _ {\parallel} \times \boldsymbol {B} = q \boldsymbol {v} _ {\perp} \times \boldsymbol {B}
$$

由前面的结论我们知道,在垂直于 B 的平面内,带电粒子将以  $v_{\perp}$  作匀速圆周运动;而在平行于 B 的 z 方向,由于不受磁场的影响,带电粒子仍将以  $v_{//}$  作匀速直线运动.由于带电粒子同时参与上述两种运动,所以其运动轨迹为向前的螺旋线.显然,螺旋线的半径为

$$
R = \frac {m v _ {\perp}}{q B} \tag {7-18}
$$

回旋周期为

$$
T = \frac {2 \pi R}{v _ {\perp}} = \frac {2 \pi m}{q B}
$$

如把粒子回转一周所前进的距离叫做螺距,则其值为

$$
d = v _ {/ /} T = \frac {2 \pi m v _ {/ /}}{q B}
$$

上式表明，螺距 d 与  $v_{\perp}$  无关，只与  $v_{//}$  成正比.

利用上述结果可实现磁聚焦.如图7-20所示,在均匀磁场中某点A发射一束初速度相差不大的带电粒子,它们的 $v_{0}$ 与B之间的夹角 $\theta$ 不尽相同,但都很小,于是这些粒子的横向速度 $v_{\perp}$ 略有差异,而纵向速度 $v_{//}$ 却近似相等.这样这些带电粒子沿半径不同的螺旋线运动,但它们的螺距却是近似相等的,即经距离d后都相交于屏上同一点 P. 这个现象与光束通过光学透镜聚焦的现象很相似, 故称之为磁聚焦现象 $^{①}$ . 磁聚焦在电子光学中有着广泛的应用.

![](images/page_228_image_15.webp)

<details>
<summary>text_image</summary>

70
72
73
74
76
</details>

图7-18 锗的质谱

![](images/page_228_image_17.webp)

![](images/page_228_image_18.webp)

<details>
<summary>text_image</summary>

v⊥
θ
v₀
O
v∥
B
R
z
d
d
</details>

图 7-19 带电粒子在均匀磁场中的螺旋运动

![](images/page_228_image_20.webp)

动画: 带电粒子射入磁场后的运动

![](images/page_228_image_22.webp)

<details>
<summary>text_image</summary>

A
0
P
d
</details>

图 7-20 磁聚焦的原理

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 阿斯顿等人因此曾先后发现天然存在的镁（Mg）元素中，同位素 $^{24}$ Mg占78.7%。 $^{25}$ Mg占11.1%， $^{26}$ Mg占11.2%。</span></small>

![](images/page_229_image_2.webp)

![](images/page_229_image_3.webp)

文档:磁透镜

![](images/page_229_image_5.webp)

动画:霍耳效应

![](images/page_229_image_7.webp)

<details>
<summary>text_image</summary>

B
A
d
b
v_d
F_m
F_e
q
I
U_H
A'
</details>

图 7-21 霍耳效应示意图

![](images/page_229_image_9.webp)

![](images/page_229_image_10.webp)

文档:磁流体发电

## 4 霍耳效应

如图 7-21 所示, 把一块宽为 b, 厚为 d 的导电板放在磁感强度为 B 的磁场中, 并在导电板中通以纵向电流 I, 此时在板的横向两侧面 A、A' 之间就呈现出一定的电势差  $U_{H}$ . 这一现象称为霍耳效应 $^{②}$ , 所产生的电势差  $U_{H}$  称霍耳电压. 实验表明, 霍耳电压的值为

$$
U _ {\mathrm{H}} = R _ {\mathrm{H}} \frac {I B}{d} \tag {7-19}
$$

如果撤去磁场,或者撤去电流,霍耳电压也就随之消失.

式(7-19)中的 $R_{H}$ 称为霍耳系数,为

$$
R _ {\mathrm{H}} = \frac {1}{n q} ③ \tag {7-20}
$$

上式中 n 为载流子 $^{④}$ 数密度, q 为载流子电荷.

利用霍耳效应制成的霍耳元件,作为一种特殊的半导体器件,在生产和科研中得到了广泛的应用.如判别材料的导电类型、确定载流子数密度与温度的关系、测量温度、测量磁场、测量电流等.磁流体发电的原理也是依赖于霍耳效应的⑤.

## 三 安培力

如图 7-22 所示, 在平行纸面向下的均匀磁场中有一电流元 Idl, 它与磁感强度 B 之间的夹角为  $\varphi$ . 设电流元中自由电子的平均漂移速度均为  $v_{d}$ , 且  $v_{d}$  与 B 之间的夹角为  $\theta$ , 故  $\theta = \pi - \varphi$ .

根据洛伦兹力公式(7-15)，电流元中的一个自由电子所受的洛伦兹力的大小为 $F=ev_{d}B\sin\theta$ ，由于电子带负电，所以此力的方向垂直纸面向里。如果电流元的截面积为S，单位体积中有n个自由电子,那么,电流元中的自由电子数为 nSdl. 这样,电流元所受的力等于电流元中 nSdl 个电子所受的洛伦兹力的总和. 因为作用在每个电子上的力的大小,方向都相同,所以磁场作用在电流元上的力为

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 对磁聚焦的较深入讨论,可参阅马文蔚等主编《物理学原理在工程技术中的应用》(第四版)之《磁透镜》,高等教育出版社,2015年.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 霍耳效应是霍耳(E.H.Hall,1855—1938)于1879年发现的.他当时是美国约翰·霍普金斯大学著名的罗兰(H.A.Rowland,1848—1901)教授的研究生.在此前，罗兰曾做了带电旋转盘的磁效应实验，第一次揭示了运动电荷也能激发磁场.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">③ 关于霍耳系数的详细讨论可参阅马文蔚等改编《物理学》(第六版)上册第7-7节,高等教育出版社,2014年.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">④ 在半导体中，载流子是带正电的空穴和带负电的电子，有关半导体可参阅马文蔚等编《物理学教程》（第三版）下册第16-10节，高等教育出版社，2016年.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">⑤ 可参阅马文蔚等主编《物理学原理在工程技术中的应用》(第四版)之《磁流体发电》，高等教育出版社，2015年.</span></small>

$$
\mathrm{d} F = n S \mathrm{d} l e v _ {\mathrm{d}} B \sin \theta
$$

即  $\mathrm{d}F=nev_{\mathrm{d}}S\mathrm{d}lB\sin\theta$

从式(7-4)已知,通过导线的电流为  $I=nev_{d}S$ , 所以上式可写成

$$
\mathrm{d} F = I \mathrm{d} l B \sin \theta
$$

由于  $\sin\theta=\sin\varphi$ ，故上式亦可写成

$$
\mathrm{d} F = I \mathrm{d} l B \sin \varphi \tag {7-21}
$$

式(7-21)表明:磁场对电流元 Idl 作用的力,在数值上等于电流元的大小、电流元所在处的磁感强度大小以及电流元 Idl 和磁感强度 B 之间的夹角  $\varphi$  的正弦之乘积,这个规律叫做安培定律.磁场对电流元作用的力,通常叫安培力,安培力的方向可以这样判定:即右手四指由 Idl 经小于  $180^{\circ}$  的角转向 B,这时大拇指的指向就是安培力的方向(图 7-23).

若用矢量式表示安培定律,则有

$$
\mathrm{d} \boldsymbol {F} = I \mathrm{d} \boldsymbol {l} \times \boldsymbol {B} \tag {7-22}
$$

显然,安培力 dF 垂直于 ldl 和 B 所组成的平面,且 dF 的方向与矢积  $ldl \times B$  的方向一致.

有限长载流导线所受的安培力,等于各电流元所受安培力的矢量叠加,即

$$
\boldsymbol {F} = \int_ {l} \mathrm{d} \boldsymbol {F} = \int_ {l} I \mathrm{d} \boldsymbol {l} \times \boldsymbol {B} \tag {7-23}
$$

上式说明,安培力是作用在整个载流导线上,而不是集中作用于一点上的.

如果有一长为 l，通以电流为 I 的直导线，放在磁感强度为 B 的均匀磁场中，由上式可以求得此载流导线所受力的大小为

$$
F = I l B \sin \varphi \tag {7-24}
$$

力 F 的方向垂直于直导线和磁感强度所组成的平面,  $\varphi$  为电流的流向与 B 之间的夹角. 由上式可以看出, 当  $\varphi = 0^{\circ}$ , 即通过导线的电流流向和 B 的方向相同时, 载流导线所受的力为零; 当  $\varphi = 90^{\circ}$ , 即电流流向和 B 的方向相垂直时, 载流导线所受的力最大, 为 F = IlB.

![](images/page_230_image_19.webp)

<details>
<summary>text_image</summary>

I
v_d
θ
φ
Idl
B
dl
S
</details>

图 7-22 磁场对电流元的作用力

![](images/page_230_image_21.webp)

<details>
<summary>text_image</summary>

IdI
φ
B
dF
IdI
B
dF
</details>

图7-23 安培力的方向

例 1

如图 7-24 所示, 设在真空中, 有两根相距为 d 的无限长平行直导线, 分别通以电流  $I_{1}$  和  $I_{2}$ , 且电流的流向相同. 试求单位长度的导线所受的安培力为多少?

[分析] 在载流导线 2 上取电流元  $I_{2}dl_{2}$ . 由第 7-2 节中例 1 的式(2)可知, 无限长直线电流  $I_{1}$  在电流元  $I_{2}dl_{2}$  所在处的磁感强度  $B_{12}$  的大小为

$$
B _ {1 2} = \frac {\mu_ {0} I _ {1}}{2 \pi d}
$$

而  $B_{12}$  的方向与导线 1 和导线 2 所在的平面垂直，如图中所示.

[解答] 设电流元  $I_{2}dl_{2}$  所受的安培力为  $dF_{12}$ ，则有

$$
\mathrm{d} \boldsymbol {F} _ {1 2} = l _ {2} \mathrm{d} l _ {2} \times \boldsymbol {B} _ {1 2}
$$

由于  $I_{2}dl_{2}$  与  $B_{12}$  垂直，即  $\varphi=\frac{\pi}{2}$ ，所以  $dF_{12}$  的大小为

$$
\mathrm{d} F _ {1 2} = B _ {1 2} I _ {2} \mathrm{d} l _ {2} \sin \phi = B _ {1 2} I _ {2} \mathrm{d} l _ {2} = \frac {\mu_ {0}}{2 \pi} \frac {I _ {1} I _ {2}}{d} \mathrm{d} l _ {2}
$$

而  $dF_{12}$  的方向在两平行导线的平面内，且垂直地指向导线 1. 这样，导线 2 上每单位长度所受的安培力则为

$$
\frac {\mathrm{d} F _ {1 2}}{\mathrm{d} l _ {2}} = \frac {\mu_ {0}}{2 \pi} \frac {I _ {1} I _ {2}}{d} \tag {1}
$$

![](images/page_231_image_13.webp)

<details>
<summary>text_image</summary>

B21
1
2
I1dl1
dF21
dF12
I2dl2
B12
a
I1
I2
</details>

图 7-24

同理可求得导线1上每单位长度所受的安培力为 $dF_{21}/dl_{1}$ ，其大小与式(1)相同，方向与 $dF_{21}$ 方向相反.

[注意] 从上面的讨论可以看出:对于两无限长平行直导线,若电流流向相同,安培力使它们彼此相吸引;若电流流向相反,安培力使其相互排斥(请读者自己计算).

[拓展] 在国际单位制中,电流是基本量,其单位是安培.安培是这样定义的:在真空中,截面积可忽略的两根相距1m的无限长平行圆直导线内通以等量恒定电流时,若导线间相互作用力在每米长度上为 $2\times10^{-7}$ N,则每根导线中的电流为1A.由安培的定义和式(1)可算得 $\mu_{0}=4\pi\times10^{-7}\mathrm{~N}\cdot\mathrm{A}^{-2}$ .

例 2

如图 7-25 所示,一通有电流的闭合回路放在磁感强度为 B 的均匀磁场中,回路的平面与磁感强度 B 垂直.此回路由直导线 AB 和半径为 r 的圆弧导线 BCA 组成.若回路的电流为 I,其流向为顺时针.问磁场作用于整个回路的力为多少?

[分析] 整个回路所受的力为导线 $\overline{AB}$ 和 $\widehat{BCA}$ 所受力之矢量和. 设作用在 $\overline{AB}$ 上的力为 $F_{1}$, 作用在 $\widehat{BCA}$ 上的力为 $F_{2}$, 若在 $\widehat{BCA}$ 上取一线元 $\mathrm{d}l$, 则 $\mathrm{d}l$ 所受的安培力为 $\mathrm{d}F_{2} = I\mathrm{d}l \times B$, $\mathrm{d}F_{2}$ 的大小为 $\mathrm{d}F_{2} = IB\mathrm{d}l$, $\mathrm{d}F_{2}$ 的方向为矢积 $\mathrm{d}l \times B$ 的方向 (如图所示). 将 $\mathrm{d}F_{2}$ 分解成 $\mathrm{d}F_{2x}$ 和 $\mathrm{d}F_{2y}$ 两个分量, 由对称性可知, $\widehat{BCA}$ 上所有线元沿

![](images/page_231_image_21.webp)

<details>
<summary>text_image</summary>

dF₂
dl
C
I
B
dθ
A
θ₀
θ
O
x
y
</details>

图 7-25

$Ox$ 轴方向受力的总和为零，即 $F_{2x} = \int \mathrm{d}F_{2x} = 0.$ [解答] 对导线 $\overline{AB}$ 由式(7-24)可知作用在其上的、力 $F_{1}$ 的大小为

$$
F _ {1} = B I \mid A B \mid
$$

$F_{1}$  的方向与 Oy 轴的正向相反, 竖直向下.

对导线 $\widehat{BCA}$ ，取 $\mathrm{d}l = r\mathrm{d}\theta$ .则 $I\mathrm{d}l = Ir\mathrm{d}\theta$ ，所以

$$
\mathrm{d} F _ {2 y} = \mathrm{d} F _ {2} \sin \theta = I B \sin \theta \mathrm{d} l = I B r \sin \theta \mathrm{d} \theta
$$

于是 $\widehat{BCA}$ 上所有线元的合力 $F_{2}$ 的大小为

$$
\begin{array}{l} F _ {2} = F _ {2 y} = \int \mathrm{d} F _ {2 y} \\ = I B r \int_ {\theta_ {0}} ^ {\pi - \theta_ {0}} \sin \theta \mathrm{d} \theta \\ = B I r \left[ \cos \theta_ {0} - \cos (\pi - \theta_ {0}) \right] \\ = B I (2 r \cos \theta_ {0}) = B I | A B | \\ \end{array}
$$

$F_{2}$  的方向沿 Oy 轴正向, 竖直向上.

整个线圈所受的合力为

$$
F = F _ {1} + F _ {2} = 0
$$

即图 7-25 所示的闭合回路所受的磁场力为零.

[注意] 从上述计算结果可以看出, $F_{2}$ 与 $F_{1}$ 大小相等,方向相反.如果弧形导线BCA上的电流反向,则 $F_{2}$ 与 $F_{1}$ 大小相等,方向相同.

[拓展] 由此可以将此题的结论推广:

（1）处于均匀磁场中的一条任意形状的载流导线，其上所受的安培力等于此载流导线两端所连接的直导线上通有大小、流向相同的电流时所受的安培力.
（2）处于均匀磁场中的其他形状的闭合回路，若闭合回路的平面与磁感强度垂直，则此闭合回路不受磁场力的作用。读者可以试给予证明。

## 四 磁场对载流线圈作用的力矩

在磁电式电流计和直流电动机内,一般都有放在磁场中的线圈,当线圈中有电流通过时,它们将在磁场的作用下发生转动.下面我们用安培定律来研究磁场对载流线圈的作用.

如图 7-26 所示, 在磁感强度为 B 的均匀磁场中, 有一刚性矩形载流线圈 MNOP, 它的边长分别为  $l_{1}$  和  $l_{2}$ , 电流为 I, 流向为  $M \rightarrow N \rightarrow O \rightarrow P \rightarrow M$ . 设线圈平面的单位正法向矢量  $e_{n}$  的方向与磁感强度 B 方向之间的夹角为  $\theta$ , 即线圈平面与 B 之间夹角为  $\varphi (\varphi + \theta = \pi / 2)$ , 并且 MN 边及 OP 边均与 B 垂直.

根据式(7-24)可以求得磁场对导线 NO 段和 PM 段作用力的大小分别为

$$
\begin{array}{l} F _ {4} = B I l _ {1} \sin \varphi \\ F _ {3} = B I l _ {1} \sin (\pi - \varphi) = B I l _ {1} \sin \varphi \\ \end{array}
$$

$F_{3}$  和  $F_{4}$  这两个力大小相等、方向相反，并且在同一直线上，所以对整个线圈来讲，它们的合力及合力矩都为零.

而导线 MN 段和 OP 段所受磁场作用力的大小则分别为

$$
\begin{array}{l} F _ {1} = B I l _ {2} \\ F _ {2} = B I l _ {2} \\ \end{array}
$$

这两个力大小相等,方向亦相反,但不在同一直线上,它们的合力虽为零,但对线圈要产生磁力矩  $M=F_{1}l_{1}\cos\varphi$ . 由于  $\varphi=\pi/2-\theta$ , 所以  $\cos\varphi=\sin\theta$ , 则有

![](images/page_232_image_27.webp)

图 7-26 矩形载流线圈在均匀磁场中所受的磁力矩

$$
M = F _ {1} l _ {1} \sin \theta = B I l _ {2} l _ {1} \sin \theta
$$

或  $M = BIS \sin \theta$  (7-25a)

式中 $S = l_{1}l_{2}$ 为矩形线圈的面积.大家记得，IS为线圈的磁矩 $m$ 其矢量式为 $\pmb {m} = ISe_{\mathrm{n}}$ ，此处 $\pmb{e}_{\mathrm{n}}$ 为线圈平面的单位正法向矢量.因为角 $\theta$ 是 $\pmb{e}_{\mathrm{n}}$ 与磁感强度 $\pmb{B}$ 之间的夹角，所以上式用矢量表示则为

$$
M = I S e _ {\mathrm{n}} \times B = m \times B \tag {7-25b}
$$

如果线圈不只一匝，而是 $N$ 匝，那么线圈所受的磁力矩应为

$$
\boldsymbol {M} = N I S \boldsymbol {e} _ {\mathrm{n}} \times \boldsymbol {B} \tag {7-25c}
$$

应当指出,式(7-25)虽然是从矩形线圈推导出来的,但可以证明它对任意形状的平面线圈都是适用的.

从式(7-25)可以看出,当载流线圈的 $e_{n}$ 方向与磁感强度B的方向相垂直( $\theta=90^{\circ}$ )时,M=N BIS,线圈所受磁力矩最大.当 $e_{n}$ 与B的方向相同( $\theta=0^{\circ}$ )时,M=0,磁力矩为零,此时线圈处于稳定平衡态.当 $e_{n}$ 与B方向相反( $\theta=180^{\circ}$ )时,M=0,磁力矩也为零,但线圈此时处于非稳平衡态,只要有一微小的扰动使线圈稍稍偏过一极小角度,线圈就会在磁力矩的作用下离开这个位置而转动到稳定平衡位置( $\theta=0^{\circ}$ )上来.总之,磁场对载流线圈作用的磁力矩,总是要使线圈转到它的 $e_{n}$ 方向与磁场方向相一致的稳定平衡位置上来.

## 本节练习

1 如果一束质子在运动过程中发生侧向偏转,其原因可能是:(1)电场的作用?(2)磁场的作用?(3)电场和磁场的共同作用?
2 安培力  $dF=Idl\times B$  中的三个矢量哪两个矢量始终是正交的？哪两个矢量之间可以有任意角度？
3 在均匀磁场中放置两个面积相等且通过相同电流的线圈.一个是三角形,另一个是矩形,问两者受到的最大磁力矩是否相同?磁力的合力是否相等?

## 7-4 安培环路定理 磁介质的磁导率

## 一 安培环路定理

我们在静电场的环路定理中曾指出:电场线是有头有尾的,电场强度E沿任意闭合路径的积分等于零,即 $\oint_{l}E\cdot dl=0$ ,这是静电场的一个重要特征.那么,磁场中的磁感强度B沿任意闭合路径的积分 $\oint_{l}B\cdot dl$ 等于什么呢?

下面先研究真空中一无限长载流直导线的磁场.如图7-27所示,取一平面S与载流直导线垂直,以这平面与导线的交点O为圆心,在平面上作一半径为R的圆周,并选定圆周回路l的绕行方向与电流的流向呈右手螺旋关系(即迎着电流流向看为逆时针方向).由第7-2节中例1的式(2)可知,在这圆周上任意一点的磁感强度B的大小均为 $B=\mu_{0}I/2\pi R$ .B的方向与线元dl的方向相同,即B与dl之间的夹角 $\theta=0^{\circ}$ .这样,B沿着上述圆周的积分为

$$
\begin{array}{l} \oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = \oint_ {l} B \cos \theta \mathrm{d} l = \oint_ {l} \frac {\mu_ {0} I}{2 \pi R} \mathrm{d} l = \frac {\mu_ {0} I}{2 \pi R} \oint_ {l} \mathrm{d} l \\ = \frac {\mu_ {0} I}{2 \pi R} 2 \pi R = \mu_ {0} I \\ \end{array}
$$

所以

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = \mu_ {0} I \tag {7-26a}
$$

上式表明，在恒定磁场中，磁感强度 B 沿闭合路径的线积分，等于此闭合路径所包围的电流与真空磁导率的乘积。B 沿闭合路径的线积分又叫做 B 的环流。

在式(7-26a)中,若回路l绕行方向不变,而电流反向,则

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = - \mu_ {0} I = \mu_ {0} (- I)
$$

这时可以认为,对回路 l 来讲,电流是负的.

式(7-26a)是从特例得出的.如果B的环流是沿任意闭合路径,而且其中不止一个电流,那么也可以证明:对真空中的恒定磁场,磁感强度B沿任一闭合路径的积分(即B的环流)的值,等于$\mu_{0}$  乘以该闭合路径所包围的各电流的代数和, 即

![](images/page_234_image_14.webp)

<details>
<summary>text_image</summary>

I
B
O
R
dl
l
S
</details>

图 7-27 无限长载流直导线 B 的环流

![](images/page_235_image_2.webp)

<details>
<summary>text_image</summary>

C₂
C₁
⊗I₁
⊗I₃
I₂ ⊙
dI
B
θ
I₄ ⊙
⊙I₅
dI θ B
</details>

图 7-28 安培环路定理

![](images/page_235_image_4.webp)

<details>
<summary>natural_image</summary>

Portrait of a man with curly hair and formal 19th-century attire, oval-framed (no text or symbols visible)
</details>

![](images/page_235_image_5.webp)

![](images/page_235_image_6.webp)

文档: 安培

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = \mu_ {0} \sum_ {i = 1} ^ {n} I _ {i} \tag {7-26b}
$$

这就是真空中磁场的环路定理，也称为安培环路定理。它是电流与磁场之间的基本规律之一。在式（7-26b）中，若电流流向与积分回路呈右螺旋关系，电流取正值；反之则取负值。如图7-28所示①，在纸平面内有两个闭合回路 $C_{1}$ 和 $C_{2}$，垂直于纸平面内的电流分别为 $I_{1}$、$I_{2}$、$I_{3}$、$I_{4}$ 和 $I_{5}$。于是对闭合回路 $C_{1}, B$ 的环流为

$$
\oint \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = \mu_ {0} (I _ {2} - I _ {1})
$$

而对闭合回路 $C_2, B$ 的环流则为

$$
\oint \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = \mu_ {0} (I _ {2} + I _ {4} - I _ {1} - I _ {3})
$$

安培(André-Marie Ampère, 1775—1836), 法国物理学家, 对数学和化学也有贡献. 他在电磁理论的建立和发展方面建树颇丰. 1820 年 9 月提出了物质磁性起源的分子电流假设, 并在 1821—1825 年精巧实验的基础上导出两电流元间相互作用力的公式, 这个公式为毕奥-萨伐尔定律和安培力公式之结合.

由式(7-26b)可以看出,不管闭合回路外面的电流如何分布,只要闭合回路内没有包围电流,或者所包围电流的代数和等于零,总有 $\oint_{l}B\cdot dl=0$ .但是,应当注意,B的环流为零一般并不意味着闭合路径上各点的磁感强度都为零.

由安培环路定理还可以看出,恒定磁场的基本性质与静电场是不同的.恒定磁场中 B 的环流一般不等于零,所以磁场是涡旋场;而静电场中 E 的环流等于零,故静电场是保守场.

用静电场中高斯定理可以求得电荷对称分布时的电场强度.同样,我们可以应用恒定磁场中安培环路定理来求某些具有对称性分布电流的磁感应强度.把真空中磁场的安培环路定理和真空中静电场的高斯定理对照列出,就不难明白这一点了.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 为在图上表示电流的流向，符号⊗表示电流流向垂直纸面向里；符号⊙表示电流流向垂直纸面向外.</span></small>

## 二 安培环路定理应用举例

例 1

无限长载流圆柱体的磁场.

[分析] 在第7-2节例1中计算无限长载流直导线的磁场时,认为通过导线的电流是线电流,而实际上导线都有一定的半径,电流是分布在导线截面内的.设圆柱形导体半径为R,电流I均匀地分布在导体的横截面上,其密度为 $j=1/\pi R^{2}$ .如果圆柱体的长度远大于其半径,则在导体的中部,由于电流对中心轴线的对称分布,磁场对圆柱中心轴线也是对称分布的,磁感线是一组分布于垂直于轴线的平面上,并以轴线和平面的交点为中心的同心圆,同心圆上各点的磁感强度B大小相等,方向沿圆的切线并与电流构成右手螺旋关系.因此可用安培环路定理来求磁感强度.①

[解答] 在圆柱体外 $(r>R)$ ，过点P沿磁感线方向作半径为r，与圆柱体轴线垂直的圆形环路，如图7-29所示.根据安培环路定理有

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = \oint_ {l} B \mathrm{d} l = B \oint_ {l} \mathrm{d} l = B \cdot 2 \pi r = \mu_ {0} I
$$

![](images/page_236_image_8.webp)

<details>
<summary>text_image</summary>

I
R
r
P
B
I
</details>

图7-29

得  $B=\frac{\mu_{0}I}{2\pi r}\quad(r>R)$

从上式可以看出,无限长载流圆柱体外的磁感强度与无限长载流直导线的磁感强度是相同的.

在圆柱体内 $(r<R)$ ，同理过点P作半径为r、与圆柱体轴线垂直的圆形环路，如图7-30所示。根据安培环路定理有

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = B \cdot 2 \pi r = \mu_ {0} \sum I _ {i}
$$

式中  $\sum I_{i}$  是以 r 为半径的圆所包围的电流，所以  $\sum I_{i}=j\pi r^{2}=Ir^{2}/R^{2}$ . 于是上式为

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = B 2 \pi r = \mu_ {0} \frac {I r ^ {2}}{R ^ {2}}
$$

得  $B=\frac{\mu_{0}Ir}{2\pi R^{2}}\quad(r<R)$

![](images/page_236_image_17.webp)

<details>
<summary>text_image</summary>

B
P
r
R
</details>

图 7-30

由上述结果可得图7-31所示的图线，它给出 $B$ 的值随 $r$ 变化的情形.

![](images/page_236_chart_20.webp)

<details>
<summary>line</summary>

| r | B |
| --- | --- |
| 0 | 0 |
| R | \(\mu_{0}I/(2\pi R)\) |
</details>

图 7-31

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 铝、铜这类金属导体的磁化率是很小的（参见马文蔚等编《物理学教程》（第三版）下册第11-9节中表11-2，高等教育出版社，2016年），所以，在一般情形下，它们因磁化而产生的附加磁场比电流的磁场弱得多。因此，这类导体的磁化效应就略去不计了。</span></small>

[注意] 对于任何电流回路以及任意选取的闭合积分回路, 安培环路定理  $\oint_{l} B \cdot dl = \mu_{0} l$  都成立, 但只有电流分布具有适当对称性时, 可以单从安培环路定理求得磁场.

[拓展] 若导体为无限长直圆柱面, 电流 I 均匀地分布在圆柱面上, 则有

$$
B = \left\{ \begin{array}{l l} 0 & (r <   R) \\ \mu_ {0} I / 2 \pi r & (r > R) \end{array} \right.
$$

例 2

图 7-32 为一螺绕环, 环内为真空, 环上均匀地密绕有 N 匝线圈, 线圈中的电流为 I. 求螺绕环内的磁场.

[分析] 由于环上的线圈绕得很密集,环外的磁场很微弱,可以略去不计,磁场几乎全部集中在螺绕环内.此时,呈对称分布的电流使磁场也具对称性,导致环内的磁感线形成同心圆,且同一圆周上各点的磁感强度 B 的大小相等,方向处处沿圆周的切向.

[解答] 由对称性分析,取通过环内点 P,半径为 R 的圆形闭合回路[图 7-32(b)].显然闭合回路上各点的磁感强度方向都和闭合回路相切,各点 B 的值都相等,并且闭合回路内包围的电流的流向与回路的绕向构成右手螺旋关系.这样,根据安培环路定理有

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = B \cdot 2 \pi R = \mu_ {0} N I
$$

可得

$$
B = \frac {\mu_ {0} N I}{2 \pi R}
$$

[注意] 从以上结果可以看出,螺绕环内的横截面上各点的磁感强度是不同的.如果 L 表示螺绕环中心线所在的圆形闭合路径的长度,那么,圆环中心线上一点处的磁感强度为

$$
B = \mu_ {0} \frac {N I}{L}
$$

当螺绕环中心线的直径比线圈的直径大得多，即 $2R\gg d$ 时，管内的磁场可近似看成是均匀的，管内任意点的磁感强度均可用上式表示.

[拓展] 长直密绕螺线管内中部的磁场是常见的均匀磁场,其磁感强度的大小为

![](images/page_237_image_16.webp)

<details>
<summary>natural_image</summary>

Illustration of a coiled wire or filament (no text or symbols)
</details>

(a) 螺绕环

![](images/page_237_image_18.webp)

<details>
<summary>text_image</summary>

d
R
P
</details>

(b) 螺绕环内的磁场

图 7-32

$$
B = \mu_ {0} n I
$$

上式中  $n=\frac{N}{L}$  为单位长度上的线圈匝数, N 为螺线管总匝数, L 为螺线管长度.

## 三 磁介质的磁导率

## 1 磁介质

前面讨论了电流在真空中所激发磁场的性质和规律.而在实际情形中,电流的周围会有各种各样的物质,这些物质与磁场会产生相互影响.处于磁场中的物质会被磁化,一切能够磁化的物质称为磁介质.而磁化了的磁介质要激发附加磁场,从而对原磁场产生影响.关于磁介质的磁化机制和对原磁场的影响我们在这里不进行详细的讨论①.

磁介质对磁场的影响远比电介质对电场的影响要复杂得多，在此我们只作简单的论述.不同的磁介质在磁场中的表现很不相同，根据磁介质在磁场中的表现一般可以将其分为弱磁性物质和强磁性物质.下面分别进行讨论.

设在真空中某点的磁感强度为  $B_{0}$ ，放入磁介质后因磁介质被磁化而产生的附加磁感强度为  $B'$ ，则该点的磁感强度 B 应为  $B_{0}$  和  $B'$  的矢量和，即

$$
\boldsymbol {B} = \boldsymbol {B} _ {0} + \boldsymbol {B} ^ {\prime}
$$

实验表明,不同性质的磁介质,附加磁感强度  $B'$  的大小和方向不同.

有一些磁介质， $B^{\prime}$ 的方向与 $B_{0}$ 的方向相同，使 $B>B_{0}$ ，这种磁介质叫做顺磁质，如铝、氧、锰等；另一些磁介质， $B^{\prime}$ 的方向与 $B_{0}$ 的方向相反，使 $B<B_{0}$ ，这种磁介质叫做抗磁质，如铜、铋、氢等。但无论是顺磁质还是抗磁质，附加磁感强度 $B^{\prime}$ 的值都比原磁感强度 $B_{0}$ 的值小得多（约几万分之一或几十万分之一），因此它们对原磁场的影响极为微弱。我们将顺磁质和抗磁质统称为弱磁性物质。

还有一类磁介质,它的附加磁感强度  $B'$  的方向与  $B_{0}$  的方向相同(与顺磁质一样),但  $B'$  的值要比  $B_{0}$  的值大很多(一般可达  $10^{2}\sim10^{4}$  倍),使得  $B\gg B_{0}$ ,并且不是常量.这类磁介质叫做铁磁质,如铁、镍、钴及其合金等.铁磁质能显著地增强磁场,是强磁性物质.

## 2 磁介质的磁导率

由实验和理论分析可知,在各向同性均匀磁介质中的磁感应强度 B 与真空中原磁感强度  $B_{0}$  的关系为 $^{②}$

$$
\boldsymbol {B} = \frac {\mu}{\mu_ {0}} \boldsymbol {B} _ {0} = \mu_ {\mathrm{r}} \boldsymbol {B} _ {0} \tag {7-27}
$$

$\mu_{r}$  叫做磁介质的相对磁导率, $\mu$  叫做磁介质的磁导率. 显然  $\mu = \mu_{0}\mu_{r}$ , 对于顺磁质, $\mu_{r} > 1$ , 对于抗磁质  $\mu_{r} < 1$ , 对于铁磁质  $\mu_{r} \gg 1$ , 且为非常量. 表 7-2 给出了一些顺磁质和抗磁质的相对磁导率.

![](images/page_238_image_13.webp)

动画:抗磁性

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 磁介质磁化机制和与原磁场的相互影响的讨论,参阅马文蔚等编《物理学教程》(第三版)下册第11-9节,高等教育出版社,2016年.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 式(7-27)的讨论参阅马文蔚等改编《物理学》(第六版)上册第7-9节,高等教育出版社,2014年.</span></small>

![](images/page_239_image_2.webp)

<details>
<summary>natural_image</summary>

High-speed train traveling on tracks with a modern building in the background (no visible text or symbols)
</details>

上海超导磁悬浮列车

![](images/page_239_image_4.webp)

<details>
<summary>natural_image</summary>

Close-up of a circular mechanical component mounted on a metal frame (no visible text or symbols)
</details>

阿尔法磁谱仪的环形永磁体

![](images/page_239_image_6.webp)

<details>
<summary>natural_image</summary>

Portrait of a man in formal attire (no visible text or symbols)
</details>

![](images/page_239_image_7.webp)

![](images/page_239_image_8.webp)

文档:丁肇中

表 7-2 几种顺磁质和抗磁质的相对磁导率( $27^{\circ}C,1.013\times10^{5}\ Pa$ )

| 顺磁质 | $\mu_{r}-1$ | 抗磁质 | $\mu_{r}-1$ |
| --- | --- | --- | --- |
| 氧 | $2.09\times10^{-6}$ | 氮 | $-5.0\times10^{-9}$ |
| 铝 | $2.3\times10^{-5}$ | 铜 | $-9.8\times10^{-6}$ |
| 钨 | $6.8\times10^{-5}$ | 铅 | $-1.7\times10^{-5}$ |
| 钛 | $7.06\times10^{-5}$ | 汞 | $-2.9\times10^{-5}$ |

对某些材料(金属、合金以及化合物), 当温度降低到某一特定温度时, 其电阻会突然降至零, 这种现象叫超导电现象. 超导材料除具有零电阻的基本特性外, 还具有重要的磁学性质——完全抗磁性①, 利用超导体的零电阻和完全抗磁性等特性, 超导技术将在科学技术和生产应用中发挥巨大的作用, 例如超导线圈可以产生强磁场, 超导电缆可以实现低损耗电能传输等, 特别是利用超导体的抗磁性制造的磁悬浮列车已在日本、德国试运行. 我国上海于 2003 年 10 月建成并投入商业运行的磁悬浮列车, 行程为 $31 \mathrm{~km}$, 时速可达 $430 \mathrm{~km} \cdot \mathrm{h}^{-1}$, 它是中国和德国合作建成的.

表 7-3 给出了几种铁磁质的相对磁导率, 当在通电螺线管中插入铁磁材料制成的铁芯后, 其空间各点的磁场就会大大加强. 铁磁质又分软磁材料和硬磁材料 $^{②}$ , 软磁材料的特性使其很适宜于制造电磁铁以及变压器、交流电动机、交流发电机等电器中的铁芯. 硬磁材料的特性使其适宜于制造永磁体. 1998 年 6 月 3 日, 美国“发现者”号航天飞机携带的、由丁肇中教授组织领导探测宇宙中反物质和暗物质所用的阿尔法磁谱仪上的环状永磁体, 是由中国科学院电工研究所等单位用稀土材料钕铁硼 (Nd-Fe-B) 研制的, 环中心的磁感强度达到 0.137 T (是地球磁场的 2800 倍). 该永磁体的直径为 1.2 m, 高 0.8 m. 这是人类第一次将大型永磁铁送入宇宙空间, 对宇宙中的带电粒子进行直接观测, 虽然未获预期的结果, 但它给人类开拓了一个全新的科学领域.

丁肇中(1936—)美籍华裔物理学家.1974年他与美国斯坦福大学里希特几乎同时发现新的基本粒子J/ψ.为此,他们于1976年共获诺贝尔物理学奖.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 超导材料的完全抗磁性参阅马文蔚等编《物理学教程》(第三版)下册第16-11节,高等教育出版社,2016年.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 软磁材料和硬磁材料性能的讨论参阅马文蔚等改编《物理学》（第六版）上册第7-9节，高等教育出版社，2014年.</span></small>

表 7-3 几种铁磁质的相对磁导率

| 铁磁质 | μr | 工程纯铁(含0.2%杂质) | 9×103(最大值) |
| --- | --- | --- | --- |
| 铸铁 | 200~400 | 78%坡莫合金 | 100×103(最大值) |
| 铸钢 | 500~2 200 | 磁铁(热轧) | 7×103(最大值) |

## 本节练习

1 如图所示,两导线中的电流相等,即  $I_{1}=I_{2}$ . 对图中所示的闭合曲线 a、b、c, 分别写出安培环路定理的表达式.
2 在上题中，a、b、c三条闭合曲线上各点的磁感强度 B 的大小是否相同？闭合曲线 C 上各点的磁感强度是否为零？
3 安培环路定理  $\oint_{l} B \cdot dl = \mu_{0} I$  中的磁感强度 B，是否只由穿过闭合环路内的电流所激发？它与环路外面的电流有无关系？
4 应用安培环路定理进行计算时考虑了环路外面的电流对 B 的影响没有？若考虑了这种影响，在计算中体现在什么地方？

## 7-5 电磁感应定律

## 一 电磁感应现象

1831年8月29日法拉第首次发现，处在随时间而变化的电流附近的闭合回路中有感应电流产生。在兴奋之余，他又做了一系列实验，用不同的方式证实电磁感应现象的存在及其规律。下面择取几个表明电磁感应现象的实验，并说明产生这一现象的条件。

（1）如图7-33所示，线圈A和B绕在一环形铁芯上，B与开关S和电源相接，A接有电流计.在开关S闭合和打开的瞬时，与线圈A连接的电流计的指针将发生偏转，线圈中都有电流，但电流的流向相反.
（2）取一如图7-34所示的线圈A，把它的两端和一电流计G连成一闭合回路.若将一磁铁插入线圈或从线圈中拔出，或者磁铁不动，线圈向着(或背离)磁铁运动，即两者发生相对运动时，电流计的指针都将发生偏转.但电流的流向与线圈和磁铁的相对运动情况有关.

![](images/page_240_image_16.webp)

<details>
<summary>text_image</summary>

a
b
c
I₂
I₁
</details>

练习1图

![](images/page_240_image_18.webp)

<details>
<summary>text_image</summary>

B
A
G
S
</details>

图 7-33 开关 S 闭合和断开的瞬间线圈 A 中电流计指针发生偏转

![](images/page_240_image_20.webp)

<details>
<summary>text_image</summary>

A
N C S
G
</details>

图 7-34 磁铁与线圈有相对运动时,电流计的指针发生偏转

![](images/page_241_image_2.webp)

<details>
<summary>natural_image</summary>

Portrait of a man in formal 19th-century attire (no visible text or symbols)
</details>

![](images/page_241_image_3.webp)

![](images/page_241_image_4.webp)

文档:法拉第

![](images/page_241_image_6.webp)

![](images/page_241_image_7.webp)

文档:爱迪生直流电机

此外,法拉第还做了一些诸如闭合线圈在磁场中转动,闭合回路中某一段导线在磁场内运动等一系列的实验,也都发现回路中有电流.这里就不一一赘述了.

法拉第(Michael Faraday,1791—1867),伟大的英国物理学家和化学家.他创造性地提出场的思想,磁场这一名称是法拉第最早引入的.他是电磁理论的创始人之一,他于1831年发现电磁感应现象,后又相继发现电解定律、物质的抗磁性和顺磁性,以及光的偏振面在磁场中的旋转.

从上述实验可以看出,无论是使闭合回路(或称探测线圈)保持不动,而使闭合回路(或线圈)中的磁场发生变化;或者是磁场保持不变,而使闭合回路(或线圈)在磁场中运动,都可以在闭合回路(或线圈)中引起电流.这就是说,尽管在闭合回路(或线圈)中引起电流的方式有所不同,但都可归结出一个共同点,即通过闭合回路(或线圈)的磁通量都发生了变化.这里要特别强调的是,不是磁通量本身,而是磁通量的变化,才是产生电磁感应现象的必要条件.于是,可以得出如下结论:当穿过一个闭合导体回路所围面积的磁通量发生变化时,不管这种变化是由于什么原因所引起的,回路中就有电流.这种现象叫做电磁感应现象.回路中所出现的电流叫做感应电流.在回路中出现电流,表明回路中有电动势存在.这种在回路中由于磁通量的变化而引起的电动势,叫做感应电动势.

## 二 电磁感应定律

电磁感应定律 $^{①}$ 可表述为:当穿过闭合回路所围面积的磁通量发生变化时,不论这种变化是什么原因引起的,回路中都会建立起感应电动势,且此感应电动势正比于磁通量对时间变化率的负值,即

$$
\mathcal {E} _ {\mathrm{i}} = - \frac {\mathrm{d} \varPhi}{\mathrm{d} t} \tag {7-28a}
$$

在国际单位制中， $E_{i}$  的单位为伏特， $\Phi$  的单位为韦伯，t 的单位为秒。至于式中负号的物理意义，将在下面楞次 $^{②}$ 定律中再作讨论。

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 电磁感应定律常称为法拉第电磁感应定律.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 楞次（Э.Х.Ленц，1804—1865），出生在德国的俄国物理学家和地球物理学家。他于1833年11月发表了含有后来被称为楞次定律的论文，文中提出了一个能确定感应电流、感应电动势方向的规则（即楞次定律）。</span></small>

式(7-28a)中的  $\Phi$  是穿过回路所围面积的磁通量. 如果回路是由 N 匝密绕线圈组成的, 而穿过每匝线圈的磁通量都等于  $\Phi$ , 那么通过 N 匝密绕线圈的磁通匝数则为  $\Psi = N\Phi, \Psi$  也叫做磁链. 对此, 电磁感应定律就可写成

$$
\mathcal {E} _ {\mathrm{i}} = - \frac {\mathrm{d} \Psi}{\mathrm{d} t} \tag {7-28b}
$$

如果闭合回路的电阻为 R，则由闭合回路欧姆定律 E=IR，可得回路中的感应电流为

$$
I _ {\mathrm{i}} = - \frac {1}{R} \frac {\mathrm{d} \varPhi}{\mathrm{d} t} \tag {7-29}
$$

利用上式以及 $I = \mathrm{d}q / \mathrm{d}t$ ，可计算出在时间间隔 $\Delta t = t_2 - t_1$ 内，由于电磁感应的缘故，流过回路的电荷.设在时刻 $t_1$ 穿过回路所围面积的磁通量为 $\Phi_{1}$ ，在时刻 $t_2$ 穿过回路所围面积的磁通量为 $\Phi_{2}$ ，于是在 $\Delta t$ 时间内，通过回路的感应电荷则为

$$
q = \int_ {t _ {1}} ^ {t _ {2}} I \mathrm{d} t = - \frac {1}{R} \int_ {\Phi_ {1}} ^ {\Phi_ {2}} \mathrm{d} \Phi = \frac {1}{R} (\Phi_ {1} - \Phi_ {2}) \tag {7-30}
$$

比较式(7-29)和式(7-30)可以看出,感应电流与回路中磁通量随时间的变化率有关,变化率越大,感应电流越强;但感应电荷则只与回路中磁通量的变化量有关,而与磁通量随时间的变化率(即变化的快慢)无关.在计算感应电荷时,式(7-30)取绝对值.从式(7-30)还可以看出,对于给定电阻R的闭合回路来说,如从实验中测出流过此回路的电荷q,那么就可以知道此回路内磁通量的变化.这就是磁强计的设计原理.在地质勘探和地震监测等部门中,常用磁强计来探测地磁场的变化.

## 三 楞次定律

现在来说明式(7-28a)中负号的物理意义.为分析方便起见,作如下规定:设回路的绕行方向与回路的正法线 $e_{n}$ 的方向之间的关系遵守右手螺旋定则(图7-35);若回路中的感应电动势取负值(即 $E_{i}<0$ )时,感应电动势的方向与回路绕行方向相反;若感应电动势取正值(即 $E_{i}>0$ )时,感应电动势的方向与回路的绕行方向相同.下面我们用上述规定来具体确定感应电动势的正负值.

首先,讨论图7-34中磁铁插入线圈的情况.在图7-36(a)中,取回路的绕行方向如图所示,线圈中各匝回路的正法线 $e_{n}$ 的方向与磁感强度 B 的方向相同, 所以穿过线圈所包围面积的磁通量为正值, 即  $\Phi > 0$ . 当磁铁插入线圈时, 穿过线圈的磁通量增加, 故磁通量随时间的变化率  $d\Phi / dt > 0$ . 由式 (7-28a) 可知,  $E_{i} < 0$ , 即线圈中各回路的感应电动势的方向与回路的绕行方向相反. 此时, 线圈中感应电流所激发的磁场与 B 的方向相反, 它阻碍磁铁向线圈运动.

![](images/page_242_image_12.webp)

<details>
<summary>text_image</summary>

回路绕行方向
eₙ
</details>

图 7-35 回路正法线  $e_{n}$  方向的确定

![](images/page_243_image_2.webp)

图 7-36 感应电动势方向的确定

当磁铁从线圈中抽出时,如图7-36(b)所示,穿过线圈的磁通量虽仍为正值,即 $\Phi>0$ .但因磁铁是从线圈中抽出,所以穿过线圈的磁通量将有所减少,故有 $d\Phi/dt<0$ .由式(7-28a)可知,感应电动势 $E_{i}>0$ ,为正值.这就是说, $E_{i}$ 的方向与回路的绕行方向相同.此时,感应电流所激发的磁场与B相同,它阻碍磁铁远离线圈运动.

从上面的讨论中可以得出如下规律:闭合回路中感应电流的方向,总是使它自己激发的磁场所产生的穿过回路面积的磁通量,去抵偿引起感应电流的磁通量的改变.或者用另一种方式来表述:闭合的导线回路中所出现的感应电流,总是使它自己所激发的磁场反抗任何引发电磁感应的原因(反抗相对运动、磁场变化或线圈变形等).这个规律叫做楞次定律.楞次定律给出了另一种直接判断感应电流方向的方法.

实质上,楞次定律是能量守恒定律的一种表现.如在图7-36(a)中,当磁铁的N极插入线圈中时,线圈中因为有感应电流,也相当于一块磁铁.由楞次定律可以判断,感应电流使线圈的N极出现在右端而与磁铁的N极相对,使得插入磁铁时必须有外力克服两个N极的斥力做机械功,正是这部分机械功转化成了线圈上感应电流所产生的焦耳热.假如感应电流的方向不遵守楞次定律,那么在图7-36(a)的情形中,线圈就会既对外做功,又释放焦耳热,这显然违反了能量守恒定律,所以感应电流的方向必须是楞次定律所规定的方向.

例 1

图 7-37 是电子计算机内作为存储元件的环形磁芯, 磁芯是用铁磁质铁氧体材料制成的. 环形磁芯上绕有两个截面积均为  $S = 4.5 \times 10^{-2} \, mm^{2}$  的线圈 a 和 b. 当线圈 a 中有脉冲电流 i 通过时, 在  $\Delta t = 0.45 \times 10^{-6} \, s$  的时间内, 磁芯内的磁感强度由 +B 翻转为 -B. 设 B = 0.17 T, 线圈 b 的匝数 N = 2. 求磁芯内的磁感强度翻转过程中, 线圈 b 中产生的感应电动势为多少?

![](images/page_243_image_10.webp)

<details>
<summary>text_image</summary>

i
a
b
εᵢ
</details>

图7-37

[解答] 铁氧体是磁导率很大的铁磁质, 铁芯内的磁感强度可认为是均匀的, 而且磁芯内的磁感线是如图中所示的环形的. 这样, 在  $\Delta t$  时间内, 通过线圈 b 的磁链的增量为  $\Delta\Psi = NBS - (-NBS) = 2NBS$ . 由电磁感应定律可得,线圈 b 中的感应电动势的值为

$$
\mathcal {E} _ {i} = \left| \frac {\Delta \Psi}{\Delta t} \right| = \frac {2 N B S}{\Delta t}
$$

将已知数据代入上式可得  $\varepsilon_{i}=6.8\times10^{-2}\ V=68\ mV$ .

例 2

交流发电机及其输变电系统是由 N. 特斯拉和 G. 威斯汀豪斯于 1893 年研制完成的. 当时, 美国巨大的尼亚加拉水电站就采用了他们的交流发电机和输变电系统. 从此, 世界各国的电力工业得到迅猛发展, 为第二次工业革命提供了强大的动力源.

![](images/page_244_image_8.webp)

<details>
<summary>natural_image</summary>

Aerial view of a large hydroelectric dam releasing water, surrounded by mountains (no visible text or symbols)
</details>

长江三峡水电站的大坝坝顶总长 3035 m，坝顶高程 185 m，正常蓄水位 175 m，总库容  $393 \times 10^{8} \, m^{3}$ ，共装 26 台单机容量为 70 万 kW 的发电机组

在如图7-38所示的均匀磁场中，置有面积为 $S$ 的可绕 $OO'$ 轴转动的 $N$ 匝线圈.若线圈以角速度 $\omega$ 作匀速转动，求线圈中的感应电动势.

![](images/page_244_image_11.webp)

<details>
<summary>text_image</summary>

O'
N
e_n
θ
B
ω
O
i
R
</details>

图7-38

[分析] 线圈在磁场中转动时,通过线圈回路的磁通量在不断变化,由电磁感应定律知在线圈回路中会出现感应电动势和感应电流.

[解答] 设在 t=0 时, 线圈平面的正法线  $e_{n}$  的方向与磁感强度 B 的方向相同, 则在时刻 t,  $e_{n}$  与 B 之间的夹角为  $\theta=\omega t$ . 此时, 穿过 N 匝线圈的磁链为

$$
\Psi = N \Phi = N B S \cos \theta = N B S \cos \omega t
$$

由式(7-28b)可得线圈中的感应电动势为

$$
\mathcal {E} = - \frac {\mathrm{d} \Psi}{\mathrm{d} t} = N B S \omega \sin \omega t
$$

式中 $N, S, B$ 和 $\omega$ 均是常量. 令 $\mathcal{E}_{\mathrm{m}} = NBS\omega$ ，上式为

$$
\mathcal {E} = \mathcal {E} _ {\mathrm{m}} \sin \omega t
$$

线圈每秒转动的周数(即转动频率)用f表示,所以有 $\omega=2\pi f$ .上式亦可写成

$$
\mathcal {E} = \mathcal {E} _ {\mathrm{m}} \sin 2 \pi f t
$$

由上述计算可知，在均匀磁场中，匀速转动的线圈内所建立的感应电动势是时间的正弦函数， $E_{m}$  为感应电动势的最大值[图7-39(a)]，叫做电动势的振幅幅值，它与磁场的磁感强度、线圈的面积、匝数和转动的角速度成正比.

![](images/page_245_image_3.webp)

(b)

图 7-39

当外电路的电阻 R 比线圈的电阻  $R_{i}$  大很多, 即

$R \gg R_{i}$ 时，根据欧姆定律，闭合回路中的感应电流为

$$
i = \frac {\mathcal {E} _ {\mathrm{m}}}{R} \sin \omega t = I _ {\mathrm{m}} \sin \omega t
$$

式中  $I_{m}=\frac{E_{m}}{R}$  为感应电流的幅值 [图 7-39(b)]. 可见, 在均匀磁场中匀速转动的线圈内的感应电流也是时间的正弦函数. 这种电流叫做正弦交变电流, 简称交流电.

[注意] 水力发电系统就是利用水位的落差推动发电机的转子,从而将机械能转化成电能的.

[拓展] 应当指出,这里分析的是交流发电机的基本工作原理.实际上大功率的交流发电机输出交流电的线圈是固定不动的,转动的部分则是提供磁场的电磁铁线圈(即转子),它以角速度  $\omega$  绕  $OO'$  轴转动,而形成所谓旋转磁场.这种结构的发电机是由特斯拉发明的.

![](images/page_245_image_12.webp)

<details>
<summary>text_image</summary>

O
a
b
N
S
O'
</details>

练习2图

## 本节练习

1 在电磁感应定律中,感应电动势是否一定依赖闭合回路导体而存在?
2 一个闭合导体圆环 a 和有缺口的导体圆环 b 用细杆连接, 可绕  $OO'$  轴在水平面内自由转动, 如图所示, 用磁场足够强的条形磁铁的任一极插入环 a 时, 可观察到环 a 向后退; 插入环 b 时, 环 b 不动。(1) 解释观察到的现象; (2) 当磁铁插入环 b 时, 问环 b 中有没有感应电动势? (3) 当用 N 极插入环 a 时, 环中感应电流的方向如何?

## 7-6 动生电动势和感生电动势

由电磁感应定律知道,当穿过回路的磁通量发生变化时,回路中就会有感应电动势.从磁通量的表达式  $\Phi=\int_{S}B\cdot dS=\int_{S}BdS\cos\theta$  可以看出,穿过回路所围面积的磁通量是由磁感强度 B、回路面积的大小 S 以及面积在磁场中的取向  $\theta$  三个因素决定的,因此,只要这三个因素中任一因素发生变化,都可使磁通量变化,从而引起感应电动势.为便于区分,通常把由于回路所围面积的变化或面积取向变化而引起的感应电动势,称为动生电动势;而把由于磁感强度变化而引起的感应电动势,称为感生电动势.下面分别讨论这两种电动势.

![](images/page_246_image_3.webp)

## 动生电动势

如图 7-40 所示, 在磁感强度为 B 的均匀磁场中, 有一长为 l 的导线 OP 以速度 v 向右运动, 且 v 与 B 垂直. 导线内每个自由电子受到的洛伦兹力  $F_{m}$  为

$$
\boldsymbol {F} _ {\mathrm{m}} = (- e) \boldsymbol {v} \times \boldsymbol {B}
$$

式中 $(-e)$ 为电子的电荷, $F_{m}$ 的方向与 $v\times B$ 的方向相反,由P指向O.这个力是非静电力,它驱使电子沿导线由P向O移动,致使O端积累了负电,P端则积累了正电,从而在导线内建立起静电场.当作用在电子上的静电场力 $F_{e}$ 与洛伦兹力 $F_{m}$ 相平衡(即 $F_{e}+F_{m}=0$ )时,O、P两端间便有稳定的电势差.由于洛伦兹力是非静电力,所以,如以 $E_{k}$ 表示非静电的电场强度,则有

$$
E _ {\mathrm{k}} = \frac {F _ {\mathrm{m}}}{- e} = \boldsymbol {v} \times \boldsymbol {B}
$$

$E_{k}$ 的方向与 $v \times B$ 的方向相同. 由电动势的定义可得, 在磁场中运动导线 OP 所产生的动生电动势为

$$
\mathcal {E} _ {\mathrm{i}} = \int_ {O P} \boldsymbol {E} _ {\mathrm{k}} \cdot \mathrm{d} \boldsymbol {l} = \int_ {O P} (\boldsymbol {v} \times \boldsymbol {B}) \cdot \mathrm{d} \boldsymbol {l} \tag {7-31}
$$

式(7-31)虽然是从图7-40的特例导出的,但可以证明它就是一般情况下动生电动势的数学表达式.

在图 7-40 的情况中, 考虑到 v 与 B 垂直, 且矢积  $v \times B$  的方向与 dl 的方向相同, 以及 v 与 B 均为常矢量, 故上式成为

$$
\mathcal {E} _ {\mathrm{i}} = \int_ {0} ^ {l} v B \mathrm{d} l = v B l
$$

导线 OP 上动生电动势的方向是由 O 指向 P（图 7-40）。应当注意，上式只能用来计算在均匀磁场中导线以恒定速度垂直于磁场运动时所产生的动生电动势。对任意形状的导线在非均匀磁场中运动所产生的动生电动势，则由式(7-31)来进行计算。

![](images/page_246_image_15.webp)

<details>
<summary>text_image</summary>

× × × ×
× × × ×
× -e → v ×
× × × ×
× × O × ×
× × ×
P
B
Fe
Fm
P
E_i
O
</details>

图 7-40 动生电动势

## 例 1

一根长度为 L 的铜棒，在磁感强度为 B 的均匀磁场中，以角速度  $\omega$  在与磁场方向垂直的平面上绕棒的一端 O 作匀速转动（图 7-41），试求在铜棒两端的感应电动势.

[分析] 虽然本题中为均匀磁场,但铜棒在转动中各点的线速度并不相同,因此可以在铜棒上任取一离 O 点距离为 l、从 O 指向 P 的线段元 dl,用式(7-31)计算动生电动势.

[解答] 设 dl 的速度为 v，从图 7-41 可以看出，v、B、dl 相互垂直，有

$$
\mathrm{d} \mathcal {E} _ {\mathrm{i}} = (\boldsymbol {v} \times \boldsymbol {B}) \cdot \mathrm{d} l = B v \mathrm{d} l
$$

若把铜棒分成许多线段元,虽然每一线段元速度 v 的大小  $v = l\omega$  随 l 而变化,但其方向却均与 B 垂直,因此所有线段元产生的动生电动势的方向是一致的,故有

$$
\mathcal {E} _ {\mathrm{i}} = \int_ {O P} \mathrm{d} \mathcal {E} _ {\mathrm{i}} = \int_ {0} ^ {L} B v \mathrm{d} l = \int_ {0} ^ {L} B \omega l \mathrm{d} l = \frac {1}{2} B \omega L ^ {2}
$$

动生电动势的方向由 O 指向 P.

[注意] 铜棒中的自由电子在洛伦兹力的作用下向 O 端移动，而使 OP 两端间形成稳定的电势

![](images/page_247_image_11.webp)

<details>
<summary>text_image</summary>

ω
P
d
L
l
v
O
</details>

图7-41

差,因此 O 端带负电,P 端带正电.

[拓展] 在本题中怎样应用楞次定律判断动生电动势的方向？

## 二 感生电动势

在图7-34所示的电磁感应实验中，我们已看到，当磁铁与导体回路有相对运动时，导体回路处于变化的磁场中，穿过闭合回路的磁通量发生变化，从而在回路中要激发感应电流。大家知道，要形成电流，不仅要有可以移动的电荷，而且还要有迫使电荷作定向运动的电场。但是由穿过闭合导体回路的磁通量变化而引起的电场不可能是静电场，于是麦克斯韦在分析了一些电磁感应现象以后，提出了如下假设:变化的磁场在其周围空间要激发一种电场，这个电场叫做感生电场，用符号 $E_{\mathrm{k}}$ 表示。感生电场与静电场一样都对电荷有力的作用。它们之间的不同之处是:静电场存在于静止电荷周围的空间内，感生电场则是由变化磁场所激发，不是由电荷所激发；静电场的电场线是始于正电荷、终于负电荷的，而感生电场的电场线则是闭合的。正是由于感生电场的存在，才在闭合回路中形成感生电动势。由电动势的定义式(7-6)，感生电动势等于感生电场 $E_{\mathrm{k}}$ 沿任意闭合回路的线积分，即

$$
\mathcal {E} _ {\mathrm{i}} = \oint_ {l} \boldsymbol {E} _ {\mathrm{k}} \cdot \mathrm{d} \boldsymbol {l} = - \frac {\mathrm{d} \varPhi}{\mathrm{d} t} \tag {7-32}
$$

应当明确,这个由麦克斯韦感生电场的假设而得到的感生电动势表达式,不只对由导体所构成的闭合回路,甚至对真空,全都是适用的.这就是说,只要穿过空间内某一闭合回路所围面积的磁通量发生变化,那么此闭合回路上的感生电动势总是等于感生电场 $E_{k}$ 沿该闭合回路的环流.

由此,可以进一步说明感生电场的性质.我们知道,静电场是一种保守场,沿任意闭合回路静电场的电场强度环流恒为零,即 $\oint_{l}E\cdot dl=0$ .而感生电场与静电场不同,它沿任意闭合回路的环流一般不等于零,即 $\oint_{l}E_{k}\cdot dl=-d\Phi/dt$ .这就是说,感生电场不是保守场.由于静电场的电场线是有头有尾的,而感生电场的电场线是闭合的,故感生电场也称为有旋电场.

最后,由于磁通量为

$$
\Phi = \int_ {S} B \cdot \mathrm{d} S
$$

所以,式(7-32)也可写成

$$
\mathcal {E} _ {i} = \oint_ {l} \boldsymbol {E} _ {\mathrm{k}} \cdot \mathrm{d} \boldsymbol {l} = - \frac {\mathrm{d}}{\mathrm{d} t} \int_ {S} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {S}
$$

若闭合回路是静止的,它所围的面积 S 也不随时间变化,则上式亦可写成

$$
\mathcal {E} _ {\mathrm{i}} = \oint_ {l} \boldsymbol {E} _ {\mathrm{k}} \cdot \mathrm{d} \boldsymbol {l} = - \int_ {S} \frac {\mathrm{d} \boldsymbol {B}}{\mathrm{d} t} \cdot \mathrm{d} S \tag {7-33}
$$

式中  $dB/dt$  是闭合回路所围面积内某点的磁感强度随时间的变化率. 式(7-33)表明, 只要存在着变化的磁场, 就一定会有感生电场, 而且  $-dB/dt$  与  $E_{k}$  在方向上应遵从右手螺旋关系.

例2

如图 7-42 所示, 有一半径为 r、电阻为 R 的细圆环, 放在与圆环所围的平面相垂直的均匀磁场中. 设磁场的磁感强度随时间变化, 且 dB/dt = 常量. 求圆环上感应电流的值.

[分析] 虽然通过细圆环所包围平面内的磁场是均匀磁场,但磁感应强度是随时间变化的,因此在圆环上就会有感生电动势.

[解答] 根据式(7-33)可得感生电动势的量值为

$$
\mathcal {E} _ {\mathrm{i}} = \oint_ {l} \boldsymbol {E} _ {\mathrm{k}} \cdot \mathrm{d} \boldsymbol {l} = \int \frac {\mathrm{d} \boldsymbol {B}}{\mathrm{d} t} \cdot \mathrm{d} \boldsymbol {S}
$$

考虑到 dB 垂直圆环平面, 且 dB/dt = 常量, 而  $S = \pi r^{2}$ , 故上式为

$$
\mathcal {E} _ {\mathrm{i}} = \frac {\mathrm{d} B}{\mathrm{d} t} \int_ {S} \mathrm{d} S = \frac {\mathrm{d} B}{\mathrm{d} t} \pi r ^ {2}
$$

于是，由闭合电路欧姆定律可求得细圆环中的电流为

$$
I = \frac {\mathcal {E} _ {i}}{R} = \frac {\pi r ^ {2}}{R} \frac {\mathrm{d} B}{\mathrm{d} t}
$$

![](images/page_248_image_20.webp)

<details>
<summary>text_image</summary>

B(t)
r
</details>

图7-42

[注意] 因为只计算

感生电动势的量值,所以应用式(7-33)时没有考虑等式右边的负号.

[拓展] 在本题中怎样判断感应电流的方向？

![](images/page_249_image_2.webp)

<details>
<summary>text_image</summary>

B
铜杯
</details>

(a)

![](images/page_249_image_4.webp)

<details>
<summary>text_image</summary>

B
</details>

(b)

图 7-43 涡电流的热效应

![](images/page_249_image_7.webp)

<details>
<summary>text_image</summary>

金属块
</details>

图 7-44 工频感应炉示意图

![](images/page_249_image_9.webp)

![](images/page_249_image_10.webp)

文档:感应加热的原理与应用

![](images/page_249_image_12.webp)

![](images/page_249_image_13.webp)

文档:感应加热在铁路工务部门的应用

## 三 涡电流

感应电流不仅能够在导电回路内出现,而且能在大块导体中出现,无论是大块导体与磁场有相对运动,还是大块导体处在变化的磁场中,在这块导体中都会激发感应电流.这种在大块导体内流动的感应电流,叫做涡电流,简称涡流.涡电流在工程技术上有广泛的应用,下面对涡电流的产生和应用作一粗略介绍①.

如图 7-43(a) 所示, 在一个绕有线圈的铁芯上端放置一个盛有冷水的铜杯. 把线圈的两端接到交流电源上, 过几分钟, 杯内的冷水就变热, 甚至沸腾起来.

为了说明上述事实,我们把铜杯看成是由一层一层的金属圆筒套在一起构成的[图7-43(b)].每一层圆筒都相当于一个回路.当绕在铁芯上的线圈中通有交流电时,穿过铜杯中每个回路包围面积的磁通量都在不断地变化,因此,在这些回路中便产生感应电动势,并形成环形感应电流.由于铜杯的电阻很小,涡电流就很大,所以能够产生大量热量,使杯中的冷水变热,以至沸腾起来.如果考虑到水也具有微弱的导电性,则水中的涡电流也使水的温度升高,只是这不是使水变热乃至沸腾的主要因素.然而,工厂中冶炼合金时常用的工频感应炉(图7-44),就是利用待冶炼的金属块中涡流的热量使金属块熔化的.如果熔化不导电的物料,那就需用金属炉体才行.

用涡电流加热的方法有很多独特的优点.这种方法是在物料内部各处同时加热,而不是把热量从外面逐层地传导进去.用这种方法加热还可以把被熔金属和坩埚放在真空室中,使被熔金属不致在高温下氧化.在冶金工业中,熔化活泼的或难熔的金属(如钛、钽、铌、钼等)和冶炼特殊合金,都常用这种方法加热.又如制作电子管、显像管或激光管时,在做好后要抽气封口,但管内金属电极吸附的气体不易放出,必须加热到高温才能很快放出而被抽走.那么怎样加热金属电极呢?这时就利用涡电流加热的方法,一边加热,一边抽气,然后封口(图7-45).

除了上面所讲的热效应以外,涡电流还可以起电磁阻尼 $^{②}$ 和电磁驱动 $^{③}$ 作用,在一些电磁仪表中,常利用电磁阻尼使摆动的指针迅速地停止在平衡位置上.电度表中的制动铝盘,也利用

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 关于涡电流的应用,还可参阅马文蔚等主编《物理学原理在工程技术中的应用》(第四版)之《感应加热的原理与应用》及《感应加热在铁路工务部门的应用》,高等教育出版社,2015年.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 关于电磁阻尼的原理,可参阅马文蔚等编《物理学教程》(第三版)下册第12-2节,高等教育出版社,2016年.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">③ 关于电磁驱动现象，可参阅赵凯华、陈熙谋《电磁学》（第三版）5.1.4，高等教育出版社，2011年.</span></small>

了电磁阻尼效应.而感应式异步电动机则应用了电磁驱动的原理①.

上面讲了涡电流有用的一面.但是,事物总是一分为二的,在有些情况下,涡电流发热是很有害的.例如,变压器和电机中的铁芯由于处在交变电流的磁场中,因而在铁芯内部要出现涡电流,使铁芯发热.这样,不仅浪费了电能,而且由于不断发热,铁芯的温度就要升高,引起导线间绝缘材料性能的下降.当温度过高时,绝缘材料就会被烧坏,使变压器或电机损坏,造成事故.因此,对变压器、电机这类设备,应当尽量减少涡流.为此,电机和变压器中的铁芯都是用一片片彼此绝缘的硅钢片叠合而成.这样,虽然穿过整个铁芯的磁通量不变,但对每一片硅钢片来说,穿过它的磁通量变化率就相应地减少,因而小片里的感应电动势就减小,而涡电流也就减小了,减少涡电流的另一措施是选择电阻率较高的材料做铁芯.电机、变压器的铁芯用硅钢片而不用铁片的原因之一,就是因为前者的电阻率比后者要大得多.对于高频器件,如收音机中的磁性天线、中频变压器等,由于线圈中电流变化的频率很高,为了减少涡流损耗,采用电阻率很高的半导体磁性材料(铁氧体)做磁芯.这样,不仅可以使涡流损耗大大降低,而且由于铁氧体具有高磁导率,还可以把这些器件做得很小.

## 本节练习

1 导线在均匀磁场中作如图所示的几种运动.问在哪几种运动中导线会产生感应电动势？其方向怎样？

![](images/page_250_image_6.webp)

练习1图

![](images/page_250_image_8.webp)

<details>
<summary>text_image</summary>

抽真空
金属电极
接高频
发生器
</details>

图 7-45 用涡电流加热金属电极

![](images/page_250_image_10.webp)

![](images/page_250_image_11.webp)

视频:磁阻尼

(王玉凤老师提供)

![](images/page_250_image_14.webp)

![](images/page_250_image_15.webp)

视频: 涡流管

(王玉凤老师提供)

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 关于感应电动机原理，可参阅赵凯华、陈熙谋《电磁学》（第三版）7.9.5，高等教育出版社，2011年.</span></small>

![](images/page_251_image_2.webp)

<details>
<summary>text_image</summary>

1
I₁
2
I₂
</details>

图7-46 两邻近的载流闭合回路

2 一块金属在均匀磁场中平移,金属中是否会有涡电流?一块金属在均匀磁场中旋转,金属中是否一定会有涡电流?
3 试从以下三个方面来比较静电场与有旋电场:（1）产生的原因；（2）电场线的分布；（3）对导体中电荷的作用.

## 7-7 自感和互感 磁场能量

我们已经明确,不论以什么方式,只要能使穿过闭合回路的磁通量发生变化,此闭合回路内就一定会有感应电动势出现.但是,引起磁通量变化的原因是多种多样的,必须依据情况作具体分析.

如图7-46所示，在通有电流 $I_{1}$ 的闭合回路1的附近，有另一个通有电流 $I_{2}$ 的闭合回路2.设 $I_{1}$ 所激发的磁场通过自身回路1的磁通量为 $\Phi_{11}$，通过回路2的磁通量为 $\Phi_{21}$.设 $I_{2}$ 所激发的磁场通过自身回路2的磁通量为 $\Phi_{22}$，通过回路1的磁通量为 $\Phi_{12}$.根据磁场叠加原理，通过回路1的总磁通量 $\Phi_{1} = \Phi_{11} + \Phi_{12}$.通过回路2的总磁通量 $\Phi_{2} = \Phi_{22} + \Phi_{21}$.对于闭合回路1（回路2的情形与此相似），当两个回路相对方位确定，周围磁介质一定且回路的形状、大小亦不改变时，无论是回路1中电流的变化，还是回路2中电流的变化，甚至两回路中的电流同时变化，都会使回路1的总磁通量 $\Phi_{1}$ 发生变化.我们将由回路1中电流 $I_{1}$ 的变化而在回路1中引起的感应电动势称为自感电动势，用符号 $\mathcal{E}_L$ 表示；而把由回路2中电流 $I_{2}$ 的变化而在回路1中引起的感应电动势称为互感电动势，用符号 $\mathcal{E}_{12}$ 表示.下面分别讨论这两种感应电动势.

## 一 自感电动势 自感

若只有一个闭合回路,设其中的电流为 I. 根据毕奥-萨伐尔定律,此电流在空间任意一点的磁感强度都与 I 成正比,因此,穿过回路本身所围面积的磁通量也与 I 成正比,即

$$
\Phi = L I \tag {7-34a}
$$

式中 L 为比例系数, 叫做自感. 实验表明, 自感 L 与回路的形状、大小以及周围介质的磁导率有关. 由式(7-34a)可以看出, 如果 I 为单位电流, 则  $L = \Phi$ . 可见, 某回路的自感, 在数值上等于回路中的电流为一个单位时, 穿过此回路所围面积的磁通量.

当回路是由 N 匝线圈构成时, 式(7-34a)应改写成

$$
\Psi = N \Phi = L I \tag {7-34b}
$$

这时，N匝线圈的自感，在数值上等于线圈中的电流为一个单位时，穿过此线圈中的磁通匝数.

根据电磁感应定律,由式(7-34a)可求得自感电动势:

$$
\mathcal {E} _ {L} = - \frac {\mathrm{d} \varPhi}{\mathrm{d} t} = - \left(L \frac {\mathrm{d} I}{\mathrm{d} t} + I \frac {\mathrm{d} L}{\mathrm{d} t}\right)
$$

如果回路的形状、大小和周围介质的磁导率都不随时间变化,则L为一常量,故 $dL/dt=0$ ,因而

$$
\mathcal {E} _ {L} = - L \frac {\mathrm{d} I}{\mathrm{d} t} \tag {7-35}
$$

由上式可以看出,自感的意义也可以这样来理解:某回路的自感,在数值上等于回路中的电流随时间的变化率为一个单位时,在回路中所引起的自感电动势的绝对值.

式(7-35)中的负号是楞次定律的数学表示.它指出,自感电动势将反抗回路中电流的改变.必须强调指出,自感电动势所反抗的是电流的变化,而不是电流本身.

自感的单位是亨利 $^{①}$ ，其符号是H.亨利的单位可由式(7-34)确定。当一个线圈中的电流为1 A时，穿过这个线圈的磁通量为1 Wb，此线圈的自感就为1 H.常用的自感单位有 $1\ mH=10^{-3}\ H,1\ \mu H=10^{-6}\ H$ 。

在工程技术和日常生活中,自感现象的应用是很广泛的,如无线电技术和电工中常用的扼流圈,日光灯上用的镇流器等就是实例.但是在有些情况下,自感现象会带来危害,必须采取措施予以防止.例如,无轨电车行驶时,若路面不平,车顶上的受电弓由于车身颠簸,有时会短时间脱离电网而使电路突然断开.这时由于自感而产生的自感电动势,在电网与受电弓之间形成一较高的电压,常常大到使空气隙“击穿”而导电,以致在空气隙处产生电弧,对电网有损坏作用.又如,电机和强力电磁铁,在电路中都相当于自感很大的线圈.因此,在断开电路的瞬时,会在电路中出现暂态的过大电流,造成事故.为了减小这种危险,一般都是先增加电阻使电流减小,然后再断开电路.所以,大电流电力系统中的开关,都附加有“灭弧”的装置.

通常自感由实验测定,只是某些简单的情形才可由其定义计算出来.

![](images/page_252_image_14.webp)

文档:亨利

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 美国物理学家亨利(J.Henry,1797—1878)在1830年就已观察到自感现象，直到1832年7月才将题为《长螺线管中的电自感》的论文发表。亨利与法拉第是各自独立地发现电磁感应现象的，但发表稍晚些。强力实用的电磁铁继电器是亨利发明的，他还指导莫尔斯发明了第一架实用电报机。为纪念亨利的贡献，自感的单位以亨利命名。</span></small>

![](images/page_253_image_2.webp)

<details>
<summary>text_image</summary>

1
I₁
2
I₂
</details>

图7-47 互感

## 二 互感电动势 互感

假定有两个邻近的线圈1和2(图7-47)，分别通有电流 $I_{1}$ 和 $I_{2}$ .当其他条件不变，只是其中一个线圈的电流发生变化时，在另一个线圈中就会引起互感电动势.这两个回路，通常叫做互感耦合回路.

若线圈1中电流 $I_{1}$ 所激发的磁场穿过线圈2的磁通量是 $\Phi_{21}$ .而根据毕奥-萨伐尔定律，在空间的任意一点， $I_{1}$ 所建立的磁感强度都与 $I_{1}$ 成正比，因此， $I_{1}$ 的磁场穿过线圈2的磁通量也必然与 $I_{1}$ 成正比，所以有

$$
\Phi_ {2 1} = M _ {2 1} I _ {1}
$$

式中  $M_{21}$  是比例系数.

同理, 线圈 2 中电流  $I_{2}$  所激发的磁场穿过线圈 1 的磁通量  $\Phi_{12}$ , 应与  $I_{2}$  成正比, 所以有

$$
\Phi_ {1 2} = M _ {1 2} I _ {2}
$$

式中  $M_{12}$  是比例系数.

比例系数 $M_{21}$ 和 $M_{12}$ 应与两个线圈的形状、大小、匝数、相对位置以及周围磁介质的磁导率有关，所以把它叫做两线圈的互感.理论和实验都证明，在两线圈的形状、大小、匝数、相对位置以及周围的磁介质的磁导率都保持不变时，$M_{21}$ 和 $M_{12}$ 是相等的.如果令 $M_{21} = M_{12} = M^{①}$，则上述两式可简化为

$$
\Phi_ {2 1} = M I _ {1}, \quad \Phi_ {1 2} = M I _ {2} \tag {7-36}
$$

从上面两式可以看出,两个线圈的互感 M 在数值上等于其中一个线圈中的电流为一单位时,穿过另一个线圈所围面积的磁通量.

由此可得当线圈1中的电流 $I_{1}$ 发生变化时,根据电磁感应定律,在线圈2中引起的互感电动势为

$$
\mathcal {E} _ {2 1} = - \frac {\mathrm{d} \varPhi_ {2 1}}{\mathrm{d} t} = - M \frac {\mathrm{d} I _ {1}}{\mathrm{d} t} \tag {7-37a}
$$

同理,当线圈2中的电流 $I_{2}$ 发生变化时,在线圈1中引起的互感电动势为

$$
\mathcal {E} _ {1 2} = - \frac {\mathrm{d} \varPhi_ {1 2}}{\mathrm{d} t} = - M \frac {\mathrm{d} I _ {2}}{\mathrm{d} t} \tag {7-37b}
$$

由上面两式可以看出,互感 M 的意义也可以这样来理解:两个线圈的互感 $M$ ，在数值上等于一个线圈中的电流随时间的变化率为一个单位时，在另一个线圈中所引起的互感电动势的绝对值.另外还可以看出，当一个线圈中的电流随时间的变化率一定时，互感越大，则在另一个线圈中引起的互感电动势就越大；反之，互感越小，在另一个线圈中引起的互感电动势就越小.所以，互感是表明相互感应强弱的一个物理量，或说是两个电路耦合程度的量度.互感的单位名称亦为亨利(H).

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 关于互感 $M_{21} = M_{12}$ 的证明，可参阅赵凯华、陈熙谋编《电磁学》（第三版）第352页和第605页，高等教育出版社，2011年.</span></small>

式(7-37)中的负号表示,在一个线圈中所引起的互感电动势,要反抗另一个线圈中电流的变化.

利用互感现象可以把交变的电信号或电能由一个电路转移到另一个电路,而无需把这两个电路连接起来.这种转移能量的方法在电工、无线电技术中得到广泛的应用.当然,互感现象有时也需予以避免,使之不产生有害的干扰.为此,常采用磁屏蔽 $^{①}$ 的方法将某些器件保护起来.

互感通常用实验方法测定,只是对于一些比较简单的情况,才能用计算的方法求得.

## 三 磁场能量 能量密度

我们曾在第6-5节中看到,对电容充电过程所做的功等于储存在电容中的能量,其值为

$$
W _ {e} = \frac {1}{2} Q U = \frac {1}{2} C U ^ {2}
$$

而且也可以说,储存在电容中的能量是储存在两极板之间的电场中的.在一般情况下,如电场内某点处的电场强度为E,那么,该点附近的电场能量密度为

$$
w _ {\mathrm{e}} = \frac {1}{2} \varepsilon E ^ {2}
$$

在电流激发磁场的过程中,也是要供给能量的,所以磁场也应具有能量.为此,我们可以仿照研究静电场能量的方法来讨论磁场的能量.

如图 7-48 所示, 电路中含有一个自感为 L 的线圈, 电阻为 R, 电源的电动势为 E. 在开关 S 未闭合时, 电路中没有电流, 线圈内也没有磁场. 而开关闭合后, 在线圈中的电流由零逐渐增大, 最后到稳定的过程中, 线圈中有自感电动势. 自感电动势将反抗线圈中电流的增加,其方向如图7-48所示.在此过程中,电源供给的能量分成两个部分:一部分转化为电阻R上的焦耳热,另一部分则转化成线圈内的磁场能量.

![](images/page_254_image_13.webp)

<details>
<summary>text_image</summary>

S
R
E
L
+
E_L=-L \frac{dI}{dt}
-
I
</details>

图 7-48 含有自感电路的能量转化

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 关于磁屏蔽参阅马文蔚等编《物理学教程》(第三版)下册第11-9节,高等教育出版社,2016年.</span></small>

由闭合电路欧姆定律

$$
\mathcal {E} + \mathcal {E} _ {L} = R I
$$

得  $\mathcal{E}-L\frac{dI}{dt}=RI$

的两边同乘以 $Idt$ ，有

$$
\mathcal {E} I \mathrm{d} t - L I \mathrm{d} I = R I ^ {2} \mathrm{d} t
$$

若在 $t = 0$ 时，$I = 0$；在 $t = t$ 时，电流增长到 $I$，则上式的积分为

$$
\int_ {0} ^ {t} \mathcal {E} I \mathrm{d} t = \frac {1}{2} L I ^ {2} + \int_ {0} ^ {t} R I ^ {2} \mathrm{d} t \tag {7-38}
$$

式中 $\int_0^t\mathcal{E}I\mathrm{d}t$ 为电源在由0到 $t$ 这段时间内所做的功，也就是电源所供给的能量； $\int_0^t RI^2\mathrm{d}t$ 为在这段时间内回路中的电阻所放出的焦耳热；而 $\frac{1}{2} LI^2$ 则为电源反抗自感电动势所做的功.由于当电路中的电流从零增长到 $I$ 时，电路附近的空间只是逐渐建立起一定强度的磁场，而没有其他的变化.所以电源因反抗自感电动势而做功所消耗的能量，显然在建立磁场的过程中转化成了磁场的能量.所以，对自感为 $L$ 的线圈来说，当其电流为 $I$ 时，磁场的能量应为

$$
W _ {\mathrm{m}} = \frac {1}{2} L I ^ {2} \tag {7-39}
$$

我们知道,磁场的性质是用磁感强度来描述的.既然如此,那么磁场能量也可以用磁感强度来表示.我们可以计算得到长直螺线管内的磁场能量为 $^{①}$

$$
W _ {\mathrm{m}} = \frac {1}{2} L I ^ {2} = \frac {1}{2} \frac {B ^ {2}}{\mu} V
$$

上式表明,磁场能量与磁感强度、磁导率和磁场所占的体积有关.由此又可得出单位体积磁场的能量——磁场能量密度 $w_{m}$ 为

$$
w _ {\mathrm{m}} = \frac {W _ {\mathrm{m}}}{V} = \frac {1}{2} \frac {B ^ {2}}{\mu} \tag {7-40}
$$

$w_{m}$  的单位为  $J \cdot m^{-3}$ . 上式表明, 磁场能量密度与磁感强度的二次方成正比.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 关于长直螺线管内磁场能量与磁感强度关系的计算, 可参阅马文蔚等编《物理学教程》(第三版) 下册第 12-4 节, 高等教育出版社, 2016 年.</span></small>

必须指出,式(7-40)虽然是从长直螺线管这一特例导出的,但是可以证明,在任意的磁场中某处的磁场能量密度都可以用上式表示.式(7-40)说明:任何磁场都具有能量,磁场的能量存在于磁场的整个体积之中.

## 本节练习

1 自感系数的表达式为  $L=\Phi/I$ ，能否说通过线圈中的电流愈小，自感系数 L 就愈大？
2 要设计一个自感很大的线圈,应从哪些方面去考虑?
3 如何绕制才能使两个线圈之间的互感系数最大？

## 7-8 \* 位移电流 \* 电磁场基本方程的积分形式 电磁振荡和电磁波

自从1820年奥斯特发现电现象与磁现象之间的联系以后，由于安培、法拉第、亨利等人的工作，电磁学的理论有了很大发展。到了19世纪50年代，电磁技术也有了明显的进步，各种各样的电流计、电压计制造出来了，发电机、电动机和弧光灯已从实验室步入生活和生产领域，有线电报也从实验室的研究走向社会。这时，在电磁学范围已建立了许多定律、定理和公式，然而，人们迫切地企盼能像经典力学归纳出牛顿运动定律和万有引力定律那样，也能对众多的电磁学定律进行归纳总结，找出电磁学的基本方程。正是在这种情况下，麦克斯韦总结了从库仑到安培、法拉第以来电磁学的全部成就，并发展了法拉第的场的思想，针对变化磁场能激发电场以及变化电场能激发磁场的现象，提出了有旋电场和位移电流的概念，从而于1864年年底归纳出电磁场的基本方程，即麦克斯韦电磁场的基本方程。在此基础上，麦克斯韦还预言了电磁波的存在，并指出电磁波在真空中的传播速度为

$$
c = \frac {1}{(\mu_ {0} \varepsilon_ {0}) ^ {1 / 2}}
$$

其中  $\varepsilon_{0}$  和  $\mu_{0}$  分别是真空电容率和真空磁导率. 将  $\varepsilon_{0}$  和  $\mu_{0}$  的值代入上式, 可得电磁波在真空中的传播速度为  $3 \times 10^{8} \, m \cdot s^{-1}$ , 这个值与真空中的光速是相同的. 之后, 赫兹从实验中证实了麦克斯韦关于电磁波的预言, 赫兹的实验给予麦克斯韦电磁理论以决定性支持. 麦克斯韦理论奠定了经典电动力学的基础, 也为无线电技术和现代通信和信息技术的进一步发展开辟了广阔的前景. 至今, 麦克斯韦电磁理论对宏观、高速和低速的情况都仍能适用.

![](images/page_257_image_2.webp)

<details>
<summary>natural_image</summary>

Portrait of a bearded man in formal 19th-century attire (no text or symbols visible)
</details>

![](images/page_257_image_3.webp)

![](images/page_257_image_4.webp)

文档:麦克斯韦

![](images/page_257_image_6.webp)

<details>
<summary>text_image</summary>

-q
+
B
+
A
+
Ic
</details>

(a)

![](images/page_257_image_8.webp)

<details>
<summary>text_image</summary>

S₂
+
+
+
+
+
A
L
S₁
Iₑ
</details>

(b)

图 7-49 含有电容的电路,传导电流不连续

## 位移电流 全电流安培环路 定理

在第 7-4 节的式(7-26)中,我们曾讨论了在真空中恒定电流磁场的安培环路定理

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = \mu_ {0} I
$$

麦克斯韦(James Clerk Maxwell,1831—1879),英国物理学家,经典电磁理论的奠基人,气体动理论创始人之一.他提出了有旋电场和位移电流概念,建立了经典电磁理论,这个理论包括电磁现象的所有基本定律,并预言了以光速传播的电磁波的存在.1873年,他的《电磁学通论》问世了,这本书凝聚着杜费、富兰克林、库仑、奥斯特、安培、法拉第……的心血,这是一本划时代巨著,它与牛顿的《自然哲学的数学原理》并驾齐驱,它是人类探索电磁规律的一个里程碑.在气体动理论方面,他还提出了气体分子按速率分布的统计规律.

这个定理表明,真空中磁感强度沿任一闭合回路的环流等于此闭合回路所围传导电流的代数和.在非恒定电流的情况下,这个定律是否仍可适用呢?讨论这个问题可以先从电流连续性的问题谈起.

在一个不含有电容器的闭合电路中,传导电流是连续的.这就是说,在任一时刻,流过导体上某一截面的电流与流过任何其他截面的电流是相等的.但在含有电容器的电路中情况就不同了.无论电容器被充电还是放电,传导电流都不能在电容器的两极板之间流过,这时传导电流就不连续了.

设在如图7-49(a)所示的电容器的两极板之间为真空，在放电过程中，电路导线中的传导电流 $I_{\mathrm{c}}$ 是非恒定电流，它随时间而变化。如图7-49(b)所示，在极板A附近取一个闭合回路 $L$，并以此回路为边界作两个曲面 $S_{1}$ 和 $S_{2}$，其中 $S_{1}$ 与导线相交，$S_{2}$ 不与导线相交。因为有传导电流穿过曲面 $S_{1}$，所以对 $S_{1}$ 来说，回路 $L$ 所围的电流为 $I_{\mathrm{c}}$，故由真空中安培环路定理，有

$$
\oint_ {L} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = \mu_ {0} I _ {\mathrm{e}}
$$

而因为没有传导电流穿过 $S_{2}$ ，故若以 $S_{2}$ 为依据，则回路 $L$ 所围的电流为零，于是安培环路定理便有

$$
\oint_ {L} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = 0
$$

这就突出表明,在真空的非恒定电流的磁场中,磁感强度沿回路 L 的环流与如何选取以闭合回路 L 为边界的曲面有关.选取不同曲面,B 的环流有不同的值.怎样来解决这一问题呢?

在科学史上,解决这类问题一般有两条途径:一是在大量实验事实的基础上,提出新概念,建立与实验事实相符合的新理论;另一是在原有理论的基础上,提出合理的假设,对原有的理论作必要的修正,使矛盾得到解决,并用实验检验假设的合理性.而在科学发展的一定阶段上,往往循第二条途径.麦克斯韦的位移电流假设,就是为修正安培环路定理,使之也适合非恒定电流的情形而提出的.

在图7-50的真空电容器放电电路中，设某一时刻电容器A、B两极板上的电荷分别为 $+q$ 和 $-q$ ，电荷面密度分别为 $+\sigma$ 和 $-\sigma$ .当电容器放电时，设正电荷由板A沿导线向板B流动，则在dt时间内通过电路中任一截面的电荷为dq，而这个dq也就是电容器极板上失去(或获得)的电荷.所以，极板上电荷对时间的变化率 $\mathrm{d}q / \mathrm{d}t$ 也即是电路中的传导电流.若板的面积为 $S$ ，则极板内的传导电流为

$$
I _ {c} = \frac {\mathrm{d} q}{\mathrm{d} t} = \frac {\mathrm{d} (S \sigma)}{\mathrm{d} t} = S \frac {\mathrm{d} \sigma}{\mathrm{d} t}
$$

传导电流密度为

$$
j _ {\mathrm{c}} = \frac {\mathrm{d} \sigma}{\mathrm{d} t}
$$

至于在电容器两板之间的真空中,由于没有自由电荷的移动,传导电流为零,即对整个电路来说,传导电流是不连续的.

但是，在上述放电过程中，极板上的电荷面密度  $\sigma$  是随时间变化的。当两极板上电荷分别为  $+\sigma$  和  $-\sigma$  时，由第 6-2 节例 2 的讨论已知，两极板间电场强度 E 的大小为  $E=\sigma/\varepsilon_{0}$ ，电场强度通量的大小为  $\Phi_{e}=ES$ ，二者均随时间而变化。其随时间的变化率分别为

$$
\frac {\mathrm{d} E}{\mathrm{d} t} = \frac {1}{\varepsilon_ {0}} \frac {\mathrm{d} \sigma}{\mathrm{d} t}, \quad \frac {\mathrm{d} \varPhi_ {e}}{\mathrm{d} t} = \frac {\mathrm{d} (E S)}{\mathrm{d} t} = \frac {S \mathrm{d} E}{\mathrm{d} t} = \frac {1}{\varepsilon_ {0}} \frac {S \mathrm{d} \sigma}{\mathrm{d} t} = \frac {1}{\varepsilon_ {0}} \frac {\mathrm{d} q}{\mathrm{d} t}
$$

上式中 $S$ 为极板的面积.从上述结果可以看出:两极板间电场强度矢量随时间的变化率 $\mathrm{d}E / \mathrm{d}t$ ，在数值上等于极板内传导电流密度 $j_{\mathrm{c}}$ 除以真空电容率$\varepsilon_0$ ；电场强度通量随时间变化率 $\mathrm{d}\Phi_{\mathrm{e}} / \mathrm{d}t$ ，在数值上等于传导电流 $I_{\mathrm{c}}$ 除以真空电容率.当电容器放电时，极板上电荷密度减小，所以， $\mathrm{d}E / \mathrm{d}t$ 的方向与 $E$ 的方向相反.然而，从图7-50中可以看出， $\mathrm{d}E / \mathrm{d}t$ 的方向恰与极板内电流密度的方向相同.因此，可以设想，如果以 $\varepsilon_0\frac{\mathrm{d}E}{\mathrm{d}t}$ 表示某种电流密度，那么，它就可以替代在两极板间中断了的传导电流密度，从而保持了电流的连续性.

于是，麦克斯韦引进位移电流，并定义:真空电场中某一点的位移电流密度 $j_{d}$ 等于该点电场强度矢量对时间的变化率与 $\varepsilon_{0}$ 的乘积；通过电场中某一截面的位移电流 $I_{d}$ 等于通过该截面电场强度通量 $\Phi_{e}$ 对时间的变化率与 $\varepsilon_{0}$ 的乘积，即

$$
j _ {\mathrm{d}} = \varepsilon_ {0} \frac {\mathrm{d} E}{\mathrm{d} t}, \quad I _ {\mathrm{d}} = \varepsilon_ {0} \frac {\mathrm{d} \Phi_ {\mathrm{e}}}{\mathrm{d} t} \tag {7-41}
$$

麦克斯韦并假设位移电流和传导电流一样，也会在其周围空间激起磁场。这样，按照麦克斯韦位移电流的假设，在有电容器的电路中，在电容器极板表面中断了的传导电流 $I_{\mathrm{c}}$，可以由位移电流 $I_{\mathrm{d}}$ 继续下去，两者一起构成电流的连续性。

就一般情形来说,麦克斯韦认为电路中可同时存在传导电流 $I_{c}$ 和位移电流 $I_{d}$ ,那么,它们之和为

![](images/page_258_image_15.webp)

<details>
<summary>text_image</summary>

-σ
→
→
→
j_c
B
dE/dt
← E
A
+σ
→
→
→
j_c
I_c
I_c
</details>

图7-50 位移电流

$$
I _ {\mathrm{s}} = I _ {\mathrm{c}} + I _ {\mathrm{d}}
$$

$I_{s}$ 叫做全电流.这样就推广了的电流概念,无论对图7-49(b)中取 $S_{1}$ 或取 $S_{2}$ 的情形,结果都是一样的.理论和实验都已证明,导体内的变化电场所体现的位移电流几乎为零,完全可以忽略不计.于是,真空中的安培环路定理可修正为

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = \mu_ {0} I _ {\mathrm{s}} = \mu_ {0} (I _ {\mathrm{c}} + I _ {\mathrm{d}}) = \mu_ {0} I _ {\mathrm{c}} + \mu_ {0} \varepsilon_ {0} \frac {\mathrm{d} \Phi_ {\mathrm{e}}}{\mathrm{d} t}
$$

或

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = \int_ {S} \left(\mu_ {0} \boldsymbol {j} + \mu_ {0} \varepsilon_ {0} \frac {\mathrm{d} \boldsymbol {E}}{\mathrm{d} t}\right) \cdot \mathrm{d} S \tag {7-42}
$$

这就表明，磁感强度 $B$ 沿任意闭合回路的环流等于穿过此闭合回路所围曲面的全电流乘以真空磁导率 $\mu_0$ ，这就是全电流安培环路定理.上式中的 $B$ 从原则上说是由空间存在的所有电流，而不单是闭合回路所包围的全电流所激发.尽管如此，式(7-42)仍然肯定地表述了传导电流和位移电流（即变化的电场）所激发的磁场都是有旋磁场.所以，麦克斯韦关于位移电流假设的实质就是认为变化的电场要激发有旋磁场.应当强调指出，在麦克斯韦的位移电流假设基础上所导出的结果，都与实验符合得很好.

## 二

## 电磁场 麦克斯韦电磁场方程的积分形式

前面我们分别介绍了麦克斯韦有旋电场和位移电流的两个假设.前者指出变化磁场要激发有旋电场,后者则指出变化电场要激发有旋磁场.总之,这两个假设揭示了电场和磁场之间的内在联系.存在变化电场的空间必存在变化磁场,同样,存在变化磁场的空间也必存在变化电场.这就是说,变化电场和变化磁场是密切地联系在一起的,它们构成一个统一的电磁场整体.这就是麦克斯韦关于电磁场的基本概念.

在研究电现象和磁现象的过程中,我们曾分别得出真空中静止电荷激发的静电场和恒定电流激发的恒定磁场的一些基本方程,即

静电场的高斯定理

$$
\oint_ {S} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} = \frac {q}{\varepsilon_ {0}}
$$

静电场的环路定理

$$
\oint_ {l} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = 0
$$

磁场的高斯定理

$$
\oint_ {S} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {S} = 0
$$

磁场的安培环路定理

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = \mu_ {0} \int_ {S} \boldsymbol {j} \cdot \mathrm{d} S = \mu_ {0} I _ {\mathrm{c}}
$$

麦克斯韦在引入有旋电场和位移电流两个重要概念后,将真空中静电场的环路定理修改为

$$
\oint_ {l} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = - \frac {\mathrm{d} \varPhi}{\mathrm{d} t} = - \int_ {S} \frac {\partial \boldsymbol {B}}{\partial t} \cdot \mathrm{d} \boldsymbol {S}
$$

将真空中磁场的安培环路定理修改为

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = \mu_ {0} (I _ {\mathrm{c}} + I _ {\mathrm{d}}) = \int_ {S} \left(\mu_ {0} \boldsymbol {j} + \mu_ {0} \varepsilon_ {0} \frac {\mathrm{d} \boldsymbol {E}}{\mathrm{d} t}\right) \cdot \mathrm{d} S
$$

使它们能适用于一般的电磁场.麦克斯韦还认为静电场的高斯定理和磁场的高斯定理不仅适用于静电场和恒定电流的磁场,也适用于一般电磁场.于是,得到真空中的电磁场的四个基本方程:

$$
\oint_ {S} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} = \frac {q}{\varepsilon_ {0}} \tag {7-43a}
$$

$$
\oint_ {l} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {l} = - \int_ {S} \frac {\partial \boldsymbol {B}}{\partial t} \cdot \mathrm{d} \boldsymbol {S} \tag {7-43b}
$$

$$
\oint_ {S} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {S} = 0 \tag {7-43c}
$$

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = \int_ {S} \left(\mu_ {0} \boldsymbol {j} + \mu_ {0} \varepsilon_ {0} \frac {\mathrm{d} \boldsymbol {E}}{\mathrm{d} t}\right) \cdot \mathrm{d} S \tag {7-43d}
$$

这四个方程就是麦克斯韦方程组的积分形式.

麦克斯韦方程组的形式既简洁又优美,全面地反映了电场和磁场的基本性质,并把电磁场作为一个整体,用统一的观点阐明了电场和磁场之间的联系.因此,麦克斯韦方程组是对电磁场基本规律所作的总结性、统一性的简明而完美的描述.麦克斯韦电磁理论的建立是19世纪物理学发展史上又一个重要的里程碑.正如爱因斯坦所说:“这是自牛顿以来物理学所经历的最深刻和最有成果的一项真正观念上的变革.”所以人们常称麦克斯韦是电磁学上的牛顿.

## 三 振荡电路 无阻尼自由电磁振荡

在一般的电路中，常会有电阻 $R$ 、电容 $C$ 和电感 $L$. 如果电路中不含有电阻，只有电容 $C$ 和电感 $L$ ，则此电路称为 $LC$ 振荡电路，简称振荡电路. 这个电路有什么特点和作用呢？如图7-51所示，将 $LC$ 电路通过开关S连接在电动势为 $\mathcal{E}$ 的电源上，当S与电源相连接时，电源对电容器充电，使两极板间的电势差 $U_{0}$ 等于电源的电动势 $\mathcal{E}$，这时电容器两极板A、B上分别带有等量异号的电荷 $+Q_{0}$ 和 $-Q_{0}$，然后用转换开关S，使电容器和自感线圈相连接. 在电容器放电之前瞬间，电路中没有电流，电场的能量全部集中在电容器的两极板间[图7-52(a)].

当电容器放电时,电流就在自感线圈中激发磁场,由电磁感应定律可知,在自感线圈中将激发感应电动势,以反抗电流的增大.因此在放电过程中,电路中的电流将逐渐增大到最大值,两极板上的电荷也相应地逐渐减少到零.在放电终了时,电容器两极板间的电场能量全部转化成了线圈中的磁场能量[图7-52(b)].

![](images/page_260_image_16.webp)

<details>
<summary>text_image</summary>

L
C A
B
S
E
</details>

图7-51 LC电磁振荡电路

![](images/page_261_image_2.webp)

图 7-52 无阻尼自由电磁振荡

![](images/page_261_image_4.webp)

<details>
<summary>chemical</summary>

Electrical circuit diagram showing inductor, capacitor, and transformer with polarity indicators
</details>

图 7-53 开放电磁场的方法

在电容器放电完毕时,电路的电流达到最大值.这时,由于线圈的自感作用,就要对电容器作反方向的充电.结果,使B板带正电,A板带负电.随着电流逐渐减弱到零,电容器两极板上的电荷也相应地逐渐增大到最大值.当时,磁场能量又全部转化成电场能量了[图7-52(c)].

然后,电容器又通过线圈放电,电路中的电流逐渐增大,不过这时电流的方向与图7-52(b)中的相反,电场能量又转化成了磁场能量[图7-52(d)].

此后,电容器又被充电,恢复到原状态,完成了一个完全的振荡过程.所以,LC电路又称振荡电路.

由上所述可知,在 LC 电路中,电荷和电流都随时间作周期性的变化,相应电场能量和磁场能量也都随时间作周期性变化,而且不断地相互转化着,电荷(电场能量)最大时,电流(磁场能量)就最小;电荷(电场能量)最小时,电流(磁场能量)就最大.这种电流和电荷、电场磁场随时间作周期性变化的现象,叫做电磁振荡.如果电路中没有任何能量耗散(转化为焦耳热、电磁辐射等),那么这种变化过程将在电路中一直持续下去,这种电磁振荡叫做无阻尼自由电磁振荡,亦称 LC 电磁振荡.

## 四 电磁波的产生与传播

在图7-52所示的振荡电路中，变化的电场和磁场局限在电容器 $C$ 和线圈 $L$ 内.怎样才能将变化了的电场和磁场由近及远地辐射出去呢？我们可以把电容器极板面积缩小，并把两极板间的距离拉大，同时减少线圈的匝数并逐渐地拉直，最后简化成一根直导线，如图7-53所示。这样敞开的 $LC$ 振荡电路可以使电场和磁场分散到周围的空间。同时，由于 $L$ 和 $C$ 的减小，也提高了电路的振荡频率①。所以只要在直线形的电路上引起电磁振荡，直线形电路的两端就会出现交替的等量异号电荷，这种改造后的$LC$ 振荡电路叫做振荡电偶极子.振荡电偶极子可以作为发射电磁波的天线.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① LC 电路的振荡频率, 可参阅马文蔚等改编《物理学》(第六版) 下册第 9-7 节, 高等教育出版社, 2014 年.</span></small>

赫兹(H.R.Hertz,1857—1894)德国物理学家.1886年他利用感应圈放电产生高频电振荡,然后用两根两端带有金属小球的细铜棒弯成两矩形开路,当其中一个矩形开路与工作着的感应圈的次级相连时,两球间的空气隙产生火花.这时,在附近的另一个矩形开路的两球间也有微弱的火花,这说明第二个矩形开路接收到了第一个矩形开路发射的电磁波.从而用实验初步证实了电磁波的存在,此后直至1888年,赫兹又进一步系统地从实验证实,电磁波与光波一样,具有相同的波速,也遵守反射和折射定律,也具有干涉、衍射和偏振等特性.他还在1886—1887年间最早发现了光电效应.

如果把天线作为电磁波源,其上有交变的电流时,则在天线周围会激发交变的涡旋磁场,交变的涡旋磁场又在自己周围激发交变的涡旋电场,交变的涡旋磁场和涡旋电场相互激发,闭合的磁感线和闭合的电场线相互套合,像链条一样在空间传播而形成电磁波.电磁波传播机制的示意图见图7-54 $^{①}$ .

理论和实验都证明电磁波有如下基本特性:

（1）电磁波是横波.电场强度E和磁场强度H都垂直于波的传播方向u，所以电磁波是横波.E和H又互相垂直，E、H、u三者构成右手螺旋关系(图7-55).E和H与波的传播方向构成的平面，分别称为E的振动面和H的振动面.E和H分别在各自的振动面内振动，这个特性称为偏振性.只有横波才具有偏振性.
(2) E 和 H 同相位. 即在任何时刻、任何地点 E 和 H 都是同步变化的.
(3) E 和 H 的数值成比例.
(4) 真空中电磁波的传播速度等于真空中的光速:

$$
u = 1 / \sqrt {\varepsilon_ {0} \mu_ {0}} \tag {7-44}
$$

将  $\varepsilon_{0}=8.854\times10^{-12}\ F\cdot m^{-1},\mu_{0}=4\pi\times10^{-7}\ H\cdot m^{-1}$  代入上式，得电磁波在真空中的速度

$$
\begin{array}{l} u = \sqrt {\frac {1}{(8 . 8 5 4 \times 1 0 ^ {- 1 2} \mathrm{F} \cdot \mathrm{m} ^ {- 1}) (4 \pi \times 1 0 ^ {- 7} \mathrm{H} \cdot \mathrm{m} ^ {- 1})}} \\ = 2. 9 9 8 \times 1 0 ^ {8} \mathrm{m} \cdot \mathrm{s} ^ {- 1} \\ \end{array}
$$

这个数值与光在真空中的速度相等 $^{②}$ .

![](images/page_262_image_14.webp)

<details>
<summary>natural_image</summary>

Portrait of a bearded man in formal attire, oval-framed (no text or symbols visible)
</details>

![](images/page_262_image_15.webp)

![](images/page_262_image_16.webp)

文档:赫兹

![](images/page_262_image_18.webp)

<details>
<summary>text_image</summary>

天线
</details>

图 7-54 电磁波产生和传播机制的示意图

实线:涡旋磁场，虚线:涡旋电场

![](images/page_262_image_21.webp)

<details>
<summary>text_image</summary>

E u
H
E
H u
x
</details>

图 7-55 平面电磁波

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 电磁波的产生和传播由振荡电偶极子发出的电磁场线说明会更清晰和详细.其讨论可参阅马文蔚等编《物理学教程》(第三版)下册第12-6节,高等教育出版社,2016.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 这是麦克斯韦推断光亦是一种电磁波的重要依据，从而把光和电磁波统一起来了.</span></small>

## 五 电磁波谱

实验表明,电磁波的范围很广,波长没有上下限的限制,从无线电波、红外线、可见光、紫外线到X射线和 $\gamma$ 射线等都是电磁波.它们的本质完全相同,只是波长(或频率)有很大的差异.由于波长不同,它们就有不同的特性,而且产生的方式也各不相同.为了便于比较,人们按照它们的波长(或频率)大小依次排列成表,叫做电磁波谱.表7-4列出了各种电磁波的波长范围、应用及其主要产生方式.

表 7-4 各种电磁波的波长范围、应用及其主要产生方式

<table><tr><td colspan="3">电磁波谱</td><td>应用</td><td>电磁辐射的产生方式</td></tr><tr><td>频率/Hz</td><td>辐射</td><td>波长/m</td><td rowspan="4">癌症治疗</td><td rowspan="4">由原子核衰变时发出或高能粒子与原子核碰撞所产生</td></tr><tr><td> $10^{25}$ </td><td></td><td> $10^{-17}$ </td></tr><tr><td> $10^{23}$ </td><td></td><td> $10^{-15}$ </td></tr><tr><td> $10^{21}$ </td><td></td><td> $10^{-13}$ </td></tr><tr><td> $10^{19}$ </td><td>X射线</td><td> $10^{-11}$ </td><td>材料探伤X射线诊断</td><td>用高速电子流轰击原子中的内层电子所产生</td></tr><tr><td> $10^{17}$ </td><td>紫外线</td><td> $10^{-9}$ </td><td rowspan="2">原子结构识别</td><td rowspan="3">由炽热物体、气体放电或其他光源激发分子或原子等微观客体所产生</td></tr><tr><td> $10^{15}$ </td><td>可见光</td><td> $10^{-7}$ </td></tr><tr><td> $10^{13}$ </td><td>红外线</td><td> $10^{-5}$ </td><td>人类的视觉红外照片、热灯</td></tr><tr><td> $10^{11}$ </td><td rowspan="2">微波</td><td> $10^{-3}$ </td><td rowspan="2">微波炉等</td><td rowspan="6">由电子线路中电磁振荡所激发</td></tr><tr><td> $10^{9}$ </td><td> $10^{-1}$ </td></tr><tr><td> $10^{7}$ </td><td rowspan="4">无线电波</td><td> $10^{1}$ </td><td rowspan="4">雷达电视调频、调幅收音机长波段收音机导航</td></tr><tr><td> $10^{5}$ </td><td> $10^{3}$ </td></tr><tr><td> $10^{3}$ </td><td> $10^{5}$ </td></tr><tr><td> $10^{1}$ </td><td> $10^{7}$ </td></tr></table>

## 本节练习

1 试按下述几方面比较传导电流与位移电流:(1) 由什么变化引起?
(2) 可以在哪些物质中通过? (3) 两者是否都能引起热效应?

2 试指出电荷作下述两种运动时能否辐射电磁波？

(1) 电荷在空间作谐振动；
(2) 电荷在空间作椭圆的轨道运动.

3 静电场的高斯定理

$$
\oint_ {S} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} = \frac {q}{\varepsilon_ {0}}
$$

和真空中电磁场的高斯定理[(7-43a)式]

$$
\oint_ {S} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} = \frac {q}{\varepsilon_ {0}}
$$

在形式上是相同的,问两式有何区别?

## 章首问题答案

（1）电磁阀从原理上可以分为直动式、分布直动式、先导式三大种类型，现以直动式电磁阀为例来说明其基本的工作原理。如图所示为电磁阀原理图，电磁阀由线圈、静铁芯、动铁芯、弹簧、密封圈以及开孔1、2和3组成。当线圈通电时，静铁芯被磁化，使动铁芯受到电磁力的作用而向上移动，把密封圈抬起，从而使开孔1、2接通，开孔2、3断开，阀处于进气状态；当线圈断电时，动铁芯在弹簧弹性力的作用下恢复原状，使开孔1、2断开，开孔2、3接通，阀处于排气状态。所以电磁阀基本的工作原理是通电时利用电磁线圈产生的磁场力来拉动动铁芯，断电时动铁芯依靠弹簧的弹性力退回原处，从而通过电磁阀的通断，以达到控制流体流量和流速等目的。

(2) 电磁阀的优点.与齿轮不同,电磁阀不依靠摩擦传递运动,而是通过控制电磁铁的电流达到控制机械运动的目的.和机械阀门相比较,由于电控信号传输快,使用电磁阀可以提高系统的反应速度;由于没有摩擦,使用电磁阀可以减小系统的能量损失;由于不需要复杂的传动系统,电磁阀具有结构简单、寿命长、使用方便经济的特点,并可以在真空、有腐蚀性、充满爆炸性气体等具有挑战性的环境中正常工作.因此电磁阀作为工业自动化控制系统使用的执行器,可以方便地对系统进行自动调节或远程控制.

（3）电磁阀有很多种类，不同的电磁阀能在控制系统的不同位置发挥作用。电磁阀最常见的应用是控制液体或气体的流动，因此可以广泛地应用在汽车的发动机、石油化工、船舶工业、给水排水、消防设备、清洗设备、灌装计量等方面；电磁阀比精密的机械系统可靠性高、寿命长、功耗低的特点也可以使其应用在机器人控制、航空航天等领域。

![](images/page_264_image_9.webp)

<details>
<summary>text_image</summary>

静铁芯
线圈
弹簧
接线盒
动铁芯
密封圈
1
2
3
</details>

电磁阀原理图

## 总结

## 一 电流与电动势

1 电流

![](images/page_265_image_5.webp)

<details>
<summary>flowchart</summary>

```mermaid
graph LR
  A["电流 I = dq/dt"] --> B["I = ∫s j · dS"]
  C["电流密度 j = ΔI/ΔS"] --> B
  D["方向为该点正电荷运动方向"] --> B
```
</details>

2 电动势

$$
\mathcal {E} = \frac {W}{q} = \oint E _ {\mathrm{k}} \cdot \mathrm{d} l = \int_ {\mathrm{内}} E _ {\mathrm{k}} \cdot \mathrm{d} l
$$

## 二 恒定磁场

![](images/page_265_image_9.webp)

<details>
<summary>flowchart</summary>

```mermaid
graph LR
  A["恒定电流激发恒定磁场"] --> B["场的描述"]
  A --> C["元场源的场"]
  A --> D["场的性质"]
  A --> E["场的图示"]
  A --> F["场的作用力"]
  
  B --> G["用磁感强度 B 描述，定义式 F = qv × B"]
  G --> H["大小: B = F₁/qv\n方向: 正电荷 q 以速度 v 通过磁场中某点时不受磁场力的方向"]
  
  C --> I["毕奥-萨伐尔定律\ndB = μ₀/4π * Idl × eᵣ/r²"]
  
  D --> J["磁场高斯定理 ∂sB · dS = 0"]
  D --> K["安培环路定理 ∂lB · dl = μ₀ * Σi = n * Iᵢ"]
  
  E --> L["用 B 线描述，B 线是没有起止点的闭合曲线"]
  
  F --> M["已知电流分布，由毕奥-萨伐尔定律积分求磁场分布"]
  
  F --> N["对于电流高度对称分布的问题\n由安培环路定理求磁场分布"]
  
  F --> O["由 B 的定义式 F = qv × B 求磁场分布"]
  
  G -.-> P["无源有旋场"]
  J -.-> P
  K -.-> P
```
</details>

## 三 电磁感应

![](images/page_266_image_3.webp)

<details>
<summary>flowchart</summary>

```mermaid
graph LR
  Root["电磁感应定律\nE = -dΦ/dt"] --> Branch1
  Root --> Branch2
  Root --> Branch3
  
  Branch1["动生电动势\nE_OP = ∫_OP (v × B) · dl"] --> Output1["E = ∫_OP (v × B) · dl - ∫_S ∂B / ∂t · dS"]
  
  Branch1 --> Branch2["感生电动势\nE_i = ⋂_l E_k · dl = - ∫_S ∂B / ∂t · dS"]
  Branch1 --> Branch2
  Branch1 --> Branch3
  
  Branch2 --> Branch4["自感电动势 E_L = -L dI/dt"]
  Branch2 --> Branch4
  Branch3["互感电动势 {E_12 = M dI_1/dt\nE_21 = M dI_2/dt}"] --> Branch5["互感系数 {M_12 = Φ_12/I_2\nM_21 = Φ_21/I_1} M_12 = M_21 = M"]
  
  Branch3 --> Branch6["感应电流 I_i = -1/R dΦ/dt"]
  Branch3 --> Branch7["涡电流及其应用"]
```
</details>

## 四 电磁场与电磁波

![](images/page_266_image_5.webp)

<details>
<summary>flowchart</summary>

```mermaid
graph LR
  A["实验基础"] --> B["库仑定律"]
  A --> C["毕奥-萨伐尔定律"]
  A --> D["电磁感应定律"]
  
  B --> E["电磁场方程"]
  C --> E
  D --> E
  
  subgraph sg["\"基本假设\""]
    F["感生电场假设：变化的磁场在其周围要激发一种电场 Ek，Ek称为感生电场"]
    G["位移电流假设\n位移电流密度 jd = ε0 dE/dt"]
    H["位移电流 Id = ε0 dΦe/dt"]
  end
  
  E --> I["电磁波"]
  F --> I
  G --> I
  H --> I
```
</details>

## 问题

7-1 两根横截面积不相同而材料相同的金属导体如图所示串接在一起,两端加一定电压 U.问通过这两根导体的电流密度是否相同?两导体内的电场强度是否相同?如果两导体的长度相等,两导体上的电压是否相同?

![](images/page_267_image_4.webp)

<details>
<summary>text_image</summary>

U
</details>

问题7-1图

7-2 你能说出一些有关电流元 $Idl$ 激发磁场 $\mathrm{dB}$ 与电荷元 $\mathrm{dq}$ 激发电场 $\mathrm{dE}$ 有何异同吗？

7-3 在球面上竖直和水平的两个圆中通以相等的电流,电流流向如图所示.问球心 O 处磁感强度的方向是怎样的?

![](images/page_267_image_8.webp)

<details>
<summary>text_image</summary>

I
O
I
</details>

问题7-3图

7-4 如图所示,在一个圆形电流的平面内取一个同心的圆形闭合回路,并使这两个圆同轴,且互相平行.由于此闭合回路内不包含电流,所以把安培环路定理用于上述闭合回路,可得

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = 0
$$

由此结果能否说在闭合回路上各点的磁感强度为零？

![](images/page_267_image_13.webp)

<details>
<summary>text_image</summary>

O
I
</details>

问题7-4图

7-5 气泡室是借助于小气泡显示在室内通过的带电粒子径迹的装置.如图所示是气泡室中所摄照片的描绘图,磁感强度 B 的方向垂直纸平面向外.在照片的点 P 处有两条曲线,试判断哪一条径迹是电子形成的？哪一条是正电子形成的？

![](images/page_267_image_17.webp)

<details>
<summary>text_image</summary>

B
P
</details>

问题7-5图

7-6 在磁场中,若穿过某一闭合曲面的磁通量为零,那么,穿过另一非闭合曲面的磁通量是否也为零呢?

7-7 如图所示, 把一载流线圈放入一永久磁铁的磁场中, 在磁场的作用下线圈将发生转动. (1) 图 (a) 中的线圈怎样转动? (2) 图 (b) 中的线圈由上往下看是顺时针在转动, 问磁铁哪一边是 N 极? 哪一边是 S 极? (3) 图 (c) 中的线圈由上往下看是反时针在转动, 问线圈中电流的流向怎样?

![](images/page_267_image_21.webp)

<details>
<summary>text_image</summary>

N
I
S
</details>

(a)

![](images/page_267_image_23.webp)

<details>
<summary>text_image</summary>

I
</details>

(b)

![](images/page_267_image_25.webp)

<details>
<summary>text_image</summary>

S
N
</details>

(c)

问题7-7图

7-8 如图所示,有两个圆电流 A 和 B 平行放置.
这两个圆电流间是吸引还是排斥？

![](images/page_267_image_29.webp)

<details>
<summary>text_image</summary>

I₁
</details>

A

![](images/page_267_image_31.webp)

<details>
<summary>text_image</summary>

I₂
</details>

B

问题7-8图

7-9 为什么装指南针的盒子不用铁而是用胶木等材料制成的？

7-10 如图所示,在一长直导线 L 中通有电流 I, ABCD 为一矩形线圈,试确定在下列情况下,ABCD 上的感应电动势的方向:(1) 矩形线圈在纸面内向右移动;(2) 矩形线圈绕 AD 轴旋转;(3) 矩形线圈以直导线为轴旋转.

![](images/page_268_image_4.webp)

<details>
<summary>text_image</summary>

I
A D
B C
L
</details>

问题 7-10 图

7-11 当我们把条形磁铁沿铜质圆环的轴线插入铜环中时,铜环中有感应电流和感应电场吗?如用塑料圆环替代铜质圆环,环中仍有感应电流和感应电场吗?

7-12 如图所示,有两个平行静止放置的线圈 A 和 B.若有一条形磁铁向右运动,两线圈中感应电动势和感应电流的方向各如何?

![](images/page_268_image_8.webp)

<details>
<summary>text_image</summary>

A
S
N
B
</details>

问题7-12图

7-13 一根很长的铜管竖直放置,有一根磁棒由管中竖直下落.试述磁棒的运动情况.

7-14 有的电阻元件是用电阻丝绕成的,为了使它只有电阻而没有自感,常用双绕法(如图所示).试说明为什么要这样绕.

![](images/page_268_image_12.webp)

<details>
<summary>natural_image</summary>

Diagram of a coiled spring with arrows indicating direction (no text or symbols)
</details>

问题7-14图

7-15 有两个线圈,长度相同,半径接近相等,试指出在下列三种情况下,哪一种情况的互感最大?哪一种情况的互感最小?(1)两个线圈靠得很近,轴线在同一直线上;(2)两个线圈相互垂直,也是靠得很近;(3)一个线圈套在另一个线圈的外面.

7-16 变化电场所产生的磁场,是否也一定随时间发生变化?变化磁场所产生的电场,是否也一定随时间发生变化?

## 习题

7-1 两根长度相同的细导线分别密绕在半径为 $R$ 和 $r$ 的两个长直圆筒上形成两个螺线管，两个螺线管的长度相同，$R = 2r$，螺线管通过的电流相同为 $I$，螺线管中的磁感强度大小 $B_{R}, B_{r}$ 满足（）

(A) $B_{R} = 2B,$

(B) $B_{R} = B_{r}$

(C)  $2B_{R}=B,$

(D) $B_{R} = 4B_{r}$

7-2 一个半径为 r 的半球面如图所示放在均匀磁场中,通过半球面的磁通量为()

(A) $2\pi r^2 B$

(B) $\pi r^2 B$

(C) $2\pi r^2 B\cos \alpha$

(D) $\pi r^2 B\cos \alpha$

![](images/page_268_image_27.webp)

<details>
<summary>text_image</summary>

r
α
eₙ
B
</details>

习题7-2图

7-3 下列说法正确的是()

（A）闭合回路上各点磁感强度都为零时，回路内一定没有电流穿过
（B）闭合回路上各点磁感强度都为零时，回路内穿过电流的代数和必定为零
（C）磁感强度沿闭合回路的积分为零时，回路上各点的磁感强度必定为零
(D) 磁感强度沿闭合回路的积分不为零时, 回路上任意一点的磁感强度都不可能为零

7-4 一根无限长平行直导线载有电流 I，一矩形线圈位于导线平面内沿垂直于载流导线方向以恒定速率运动（如图所示），则（）

(A) 线圈中无感应电流
(B) 线圈中感应电流为顺时针方向
(C) 线圈中感应电流为逆时针方向
(D) 线圈中感应电流方向无法确定

![](images/page_269_image_13.webp)

<details>
<summary>text_image</summary>

I
v
仅供个人科
</details>

习题7-4图

7-5 将形状完全相同的铜环和木环静止放置在交变磁场中，并假设通过两环面的磁通量随时间的变化率相等，不计自感则（）

(A) 铜环中有感应电流, 木环中无感应电流
(B) 铜环中有感应电流,木环中有感应电流
(C) 铜环中感应电场大,木环中感应电场小
(D) 铜环中感应电场小,木环中感应电场大

7-6 对位移电流,下述说法正确的是()

(A) 位移电流的实质是变化的电场
(B) 位移电流和传导电流一样是定向运动的电荷
(C) 位移电流服从传导电流遵循的所有定律
(D) 位移电流的磁效应不服从安培环路定理

7-7 已知地球北极地磁场磁感强度 B 的大小为  $6.0 \times 10^{-5}$  T. 如图所示, 如设想此地磁场是由地球赤道上一圆电流所激发, 此电流有多大? 流向如何?

![](images/page_269_image_28.webp)

<details>
<summary>text_image</summary>

地球北极
R
I
B
</details>

习题7-7图

7-8 如图所示,有两根导线沿半径方向接到铁环的 a、b 两点,并与很远处的电源相接.求环心 O 的磁感强度.

![](images/page_269_image_31.webp)

<details>
<summary>text_image</summary>

O
a
b
ε
</details>

习题7-8图

7-9 如图所示, 几种载流导线在平面内分布, 电流均为 I, 它们在 O 点的磁感强度各为多少?

![](images/page_269_image_34.webp)

(b)

![](images/page_270_image_2.webp)

<details>
<summary>text_image</summary>

I
R
O
</details>

(c)

习题7-9图

7-10 已知横截面积 $10\mathrm{mm}^2$ 的裸铜线允许通过$50\mathrm{A}$ 电流而不致导线过热，电流在导线横截面上均匀分布.求导线内、外磁感强度的分布.

7-11 有一同轴电缆, 其尺寸如图所示. 两导体中的电流均为 I, 但电流的流向相反, 导体的磁性可不考虑. 试计算以下各处的磁感强度: (1)  $r < R_{1}$ ; (2)  $R_{1} < r < R_{2}$ ; (3)  $R_{2} < r < R_{3}$ ; (4)  $r > R_{3}$ . 画出 B-r 图线.

![](images/page_270_image_7.webp)

<details>
<summary>text_image</summary>

R₁
R₂
R₃
</details>

习题7-11图

7-12 一铁芯上绕有线圈 100 匝, 已知铁芯中磁通量与时间的关系为 $\Phi = 8.0 \times 10^{-5} \sin 100 \pi t$, 式中 $\Phi$ 的单位为 Wb, $t$ 的单位为 s. 求在 $t = 1.0 \times 10^{-2} \mathrm{s}$ 时, 线圈中的感应电动势.

7-13 载流长直导线中的电流以 $\frac{\mathrm{d}I}{\mathrm{d}t}$ 的变化率增长. 若有一边长为 $d$ 的正方形线圈与导线处于同一平面内, 如图所示, 求线圈中的感应电动势.

![](images/page_270_image_11.webp)

<details>
<summary>text_image</summary>

I
d
d
d
</details>

习题7-13图

7-14 如图所示, 把一半径为 R 的半圆形导线 OP 置于磁感强度为 B 的均匀磁场中, 当导线 OP 以匀速率 v 向右移动时, 求导线中感应电动势 E 大小. 哪一端电势较高?

![](images/page_270_image_14.webp)

<details>
<summary>text_image</summary>

P
B
v
R
O
</details>

习题7-14图

7-15 长度为 $L$ 的铜棒，以距端点 $r$ 处为支点，并以角速率 $\omega$ 绕通过支点且垂直于铜棒的轴转动.设磁感强度为 $B$ 的均匀磁场与轴平行，求棒两端的电势差.

7-16 如图所示, 在一“无限长”直载流导线的近旁放置一个矩形导体线框. 该线框在垂直于导线方向上以匀速率 v 向右移动. 求在图示位置处线框中的感应电动势的大小和方向.

![](images/page_271_image_2.webp)

<details>
<summary>text_image</summary>

l
l₂
d
l₁
v
</details>

习题7-16图

7-17 在半径为 $R$ 的圆柱形空间中存在着均匀磁场, $B$ 的方向与柱的轴线平行. 如图所示, 有一长为 $l$ 的金属棒放在磁场中, 设 $B$ 随时间的变化率 $\frac{\mathrm{d}B}{\mathrm{d}t}$ 为常量.试证:棒上感应电动势的大小为

$$
\mathcal {E} = \frac {\mathrm{d} B}{\mathrm{d} t} \frac {l}{2} \sqrt {R ^ {2} - \left(\frac {l}{2}\right) ^ {2}}
$$

![](images/page_271_image_7.webp)

<details>
<summary>text_image</summary>

B
R
l
</details>

习题7-17图