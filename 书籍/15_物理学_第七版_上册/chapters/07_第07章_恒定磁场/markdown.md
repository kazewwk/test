## 第七章 恒定磁场

人们发现磁现象要比发现电现象早得多.早在公元前数百年,古籍中就有了磁石($\mathrm{Fe_{3}O_{4}}$)能吸铁的记述.我国东汉时期的王充指出古代的“司南勺”是个指南器,并在11世纪的《武经总要》(成书于1044年)中叙述了制造指南针的方法.12世纪初,我国已将指南针用于航海船上.指南针传入欧洲则是12世纪末(1190年)了.

![](images/page_271_image_2.webp)

<details>
<summary>natural_image</summary>

Portrait of a man in formal 19th-century attire (no visible text or symbols)
</details>

奥斯特(Hans Christian Oersted, 1777—1851),丹麦物理学家.他深信自然界不同现象之间是相互联系的.从这个思想出发,他发现了电流对磁针的作用,从而导致了19世纪中叶电磁理论的统一和发展.法拉第在评论奥斯特的实验时说:“它突然打开了科学领域中一扇黑暗的大门.”

![](images/page_271_image_4.webp)

文档:奥斯特

但直到1820年,人们虽曾在自然现象中观察到闪电能使钢针磁化或使磁针退磁等现象,但也没能把电现象与磁现象联系起来.因此,长期以来,人们普遍认为电现象和磁现象是互不相关的.在电磁学发展史上,1820年是取得光辉成就的一年.丹麦物理学家奥斯特崇尚康德①的各种自然现象是相互关联的学说,他认为闪电过后钢针被磁化绝非偶然现象,他还认为电流流过导体既然能产生热效应、化学效应,为什么不能产生磁效应呢.为此,他从1807年到1820年间,用了近13年的时间,寻找电流对磁针的作用,但因方法不对而未获结果.直到1820年4月的一次实验,他终于发现在通电直导线附近的小磁针确有偏转.不久,他又发现磁铁也可使通电导线发生偏转.奥斯特的电流与磁体间相互作用的实验于同年7月21日以论文形式发表后,在欧洲物理学界引起了极大的关注.特别是法国物理学家的工作,将奥斯特的发现推进到了新的更高阶段.同年9月4日安培得知奥斯特的实验后,于9月18日进而发现圆电流与磁针有相似的作用,9月25日又报告了两平行通电直导线间和两圆电流间也都存在相互作用,安培还发现了直电流附近小磁针取向的右手螺旋定则,而所有这些都是在一个星期里完成的.这一年的12月毕奥和萨伐尔发表了长直载流导线所激发的磁场正比于电流I,而反比于与导线的垂直距离r的实验结果.虽然不久在这个实验的基础上,拉普拉斯又从数学上找出了电流元磁场的公式,但由于主要的实验工作是毕奥和萨伐尔完成的,所以通常就称该公式为毕奥-萨伐尔定律.法国物理学家关于电流磁效应的实验和理论研究成果传到了英国以后,英国同行备受鼓舞.法拉第认为既然“电能生磁”,那么“磁也应能生电”.从1821年开始,法拉第就从事“磁变电”的研究,直到1831年8月才发现了电磁感应现象,从而为现代电磁理论和现代电工学的发展和应用奠定了基础.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 康德(Immanuel Kant,1724—1804),德国哲学家.他提倡各种自然现象是相互联系的学说.这个学说对当时欧洲的一些科学工作者很有影响.</span></small>

本章着重讨论恒定电流(或相对参考系以恒定速度运动的电荷)激发磁场的规律和性质.主要内容有:恒定电流的电流密度,欧姆定律的微分形式,电源的电动势,描述磁场的物理量——磁感强度B;电流激发磁场的规律——毕奥-萨伐尔定律;反映磁场性质的基本定理——磁场的高斯定理和安培环路定理;以及磁场对运动电荷的作用力——洛伦兹力和磁场对电流的作用力——安培力;磁场中的磁介质等.

## 7-1 恒定电流

## 一、电流 电流密度

虽然金属导体中的自由电子总是在不停地作无规则热运动,但它们沿任意方向运动的概率是相等的,所以,导体在静电平衡时,其内部的电场强度E=0,这时导体内没有电荷作定向运动,因而导体内不能形成电流.然而,如在导体两端加上电势差(即电压)后,就可使导体内出现电场,这样导体内的自由电子除作热运动外,还要在电场力作用下作宏观的定向运动,从而形成了电流.

概而言之,电流是由大量电荷作定向运动形成的.一般地说,电荷的携带者可以是自由电子、质子、正负离子,这些带电粒子亦称为载流子.由带电粒子定向运动形成的电流叫做传导电流.而带电物体作机械运动时形成的电流叫做运流电流.

在金属导体内,载流子是自由电子,它作定向移动的方向是由低电势到高电势.但在历史上,人们把正电荷从高电势向低电势移动的方向规定为电流的方

向,因此电流的方向与负电荷的移动方向恰好相反.

如图 7-1 所示, 在截面积为 S 的一段导体中, 有正电荷从左向右移动. 若在时间间隔 dt 内, 通过截面 S 的电荷为 dq, 则在导体中的电流 I 为通过截面 S 的电荷随时间的变化率, 即

![](images/page_273_image_6.webp)

<details>
<summary>text_image</summary>

Diagram illustrating electric field lines around a conductor in a magnetic field, showing current direction and field direction with symbols for positive and negative charges.
</details>

图7-1 导体中的电流

$$
I = \frac {\mathrm{d} q}{\mathrm{d} t} \tag {7-1}
$$

如果导体中的电流不随时间而变化,这种电流叫做恒定电流.

电流 I 的单位名称为安培①, 其符号为 A,  $1 \, A = 1 \, C \cdot s^{-1}$ . 常用的电流单位还有 mA 和  $\mu A$ ,

$$
1 \mu \mathrm{A} = 1 0 ^ {- 3} \mathrm{mA} = 1 0 ^ {- 6} \mathrm{A}
$$

应当指出,电流是标量,不是矢量.虽然人们在实际应用中常说“电流的方向”,但这只是指一群“正电荷的流向”而已.

当电流在大块导体中流动时,导体内各处的电流分布将是不均匀的.图

7-2 为半球形接地电极, 图中仿照画电场线的办法用带有箭头的线段标示电流的流向, 这称为电流线, 电流线的密度表示电流的大小. 从图中可以看到, 在半球形电极外侧的导体中, 电流的分布是不均匀的.

为了细致地描述导体内各点电流分布的情况,引入一个新的物理量——电流密度j.电流密度是矢量,电流密度的方向和大小规定如下:导体中任意一点电流密度j的方向为该点正电荷的运动方向;j的大小等于单位时间内通过该点附近垂直于正电荷运动方向的单位面积的电荷.

如图 7-3 所示, 设想在导体中点 P 处取一面积元 $\Delta S$ ，并使 $\Delta S$ 的单位法线矢量 $e_{n}$ 与正电荷的运动方向（即电流密度j的方向）间成 $\alpha$ 角。若在时间 $\Delta t$ 内有正电荷 $\Delta Q$ 通过面积元 $\Delta S$ ，那么按上述规定可得，点P处电流密度的大小为

![](images/page_273_image_17.webp)

<details>
<summary>text_image</summary>

I
</details>

图 7-2 半球形电极附近导体（大地）中电流的分布.靠近电极,电流线密度大;远离电极,电流线密度小.各点电流线方向也不尽相同.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 安培的定义参见附录二.</span></small>

$$
j = \frac {\Delta Q}{\Delta t \Delta S \cos \alpha} = \frac {\Delta I}{\Delta S \cos \alpha} \tag {7-2}
$$

式中 $\Delta S\cos \alpha$ 为面积元 $\Delta S$ 在垂直于电流密度方向上的投影.则上式可写成

$$
\Delta I = j \cdot \Delta S \tag {7-3a}
$$

通过导体任一有限截面 $S$ 的电流为

$$
I = \int_ {S} \boldsymbol {j} \cdot \mathrm{d} \boldsymbol {S} \tag {7-3b}
$$

下面我们来简略讨论金属导体中的电流和电流密度与自由电子的数密度和漂移速度之间的关系.

从导电机制来看,金属中大量的自由电子除了作热运动以外,还在电场力的作用下,沿着与电场强度 E 相反的方向作定向运动.我们把自由电子在电场力作用下作定向运动的平均速度叫做漂移速度,用符号  $v_{d}$  表示.正是由于漂移速度的存在,才在导体中形成了宏观电流.漂移速度  $v_{d}$  的大小也叫漂移速率.如图 7-4 所示,设导体中自由电子的数密度为 n,每个电子的漂移速度均为  $v_{d}$ .在导体内取一面积元  $\Delta S$ ,且  $\Delta S$  与  $v_{d}$  垂直,于是在时间间隔  $\Delta t$  内,在任一长为  $v_{d}\Delta t$ 、截面积为  $\Delta S$  的柱体里的自由电子都要通过截面  $\Delta S$ ,即有  $nv_{d}\Delta t\Delta S$  个电子通过  $\Delta S$ .考虑到每个电子电荷的绝对值为 e,故在时间  $\Delta t$  内通过  $\Delta S$  的电荷为  $\Delta q = env_{d}\Delta t\Delta S$ .由式(7-1)和式(7-2)可得,导体中  $\Delta S$  处的电流和电流密度为

$$
\Delta I = e n v _ {\mathrm{d}} \Delta S \tag {7-4}
$$

和 $j = env_{\mathrm{d}}$ (7-5)

上述两式均表明,金属导体中的电流和电流密度均与自由电子的数密度和自由电子的漂移速率成正比.

![](images/page_274_image_13.webp)

<details>
<summary>text_image</summary>

ΔQ
ΔS
e_n
P
α
j
</details>

图 7-3 电流密度

![](images/page_274_image_15.webp)

<details>
<summary>text_image</summary>

ΔS
j \u221a_d \u03b5 e^-
\u221a_d Δt
I
</details>

图 7-4 电流与电子漂移速度的关系

式(7-4)和式(7-5)对一般导体或半导体也适用,只不过把电子的电荷换成载流子的电荷q,把自由电子的漂移速率换成载流子的平均定向运动速率v就可以了.

## 例1

![](images/page_275_image_3.webp)

(1) 设每个铜原子贡献一个自由电子,问铜导线中自由电子的数密度为多少?
（2）在一般家用线路中，容许的电流最大值为15 A，铜导线的半径为0.81 mm。试问在这种情况下，自由电子的漂移速率是多少？
(3) 若铜导线中电流密度是均匀的, 则电流密度的值是多少?

解（1）设以 $\rho$ 表示铜的质量密度，$\rho = 8.95 \times 10^{3} \mathrm{~kg} \cdot \mathrm{m}^{-3}$，$M$ 表示铜的摩尔质量，$M = 63.5 \times 10^{-3} \mathrm{~kg} \cdot \mathrm{mol}^{-1}$，$N_{\mathrm{A}}$ 表示阿伏伽德罗常量，那么铜导线内自由电子的数密度为

$$
n = \frac {N _ {\mathrm{A}} \rho}{M} = \frac {6 . 0 2 \times 1 0 ^ {2 3} \times 8 . 9 5 \times 1 0 ^ {3}}{6 3 . 5 \times 1 0 ^ {- 3}} \mathrm{m} ^ {- 3} = 8. 4 8 \times 1 0 ^ {2 8} \mathrm{m} ^ {- 3}
$$

(2) 已知电子电荷的绝对值为 $e = 1.60 \times 10^{-19}$ C. 由式 (7-4) 可得, 自由电子的漂移速率为

$$
v _ {\mathrm{d}} = \frac {I}{e n S} = 5. 3 6 \times 1 0 ^ {- 4} \mathrm{m} \cdot \mathrm{s} ^ {- 1} \approx 2 \mathrm{m} \cdot \mathrm{h} ^ {- 1}
$$

显然,自由电子的漂移速率比蜗牛的爬行速率还要略小一点.

(3) 电流密度为

$$
j = \frac {I}{S} = \frac {1 5}{\pi \times (8 . 1 \times 1 0 ^ {- 4}) ^ {2}} \mathrm{A} \cdot \mathrm{m} ^ {- 2} = 7. 2 8 \times 1 0 ^ {6} \mathrm{A} \cdot \mathrm{m} ^ {- 2}
$$

## \* 二、电流的连续性方程 恒定电流条件

考虑如图 7-5(a) 所示的闭合曲面, 并规定曲面上任意点的法线方向总是向外. 这样, 在单位时间内从闭合曲面内向外流出的电荷, 即通过闭合曲面向外的总传导电流为

$$
\frac {\mathrm{d} Q}{\mathrm{d} t} = I = \oint_ {S} j \cdot \mathrm{d} S
$$

![](images/page_275_image_18.webp)

<details>
<summary>text_image</summary>

e_n
j
α
dS
j̅
j
</details>

(a)

![](images/page_275_image_20.webp)

<details>
<summary>text_image</summary>

j
j̅
S
j̅
</details>

(b)

图 7-5 电流连续性方程和恒定电流条件

然而,根据电荷守恒定律,在单位时间内通过闭合曲面向外流出的电荷,应等于此闭合曲面内单位时间所减少的电荷.如以 $\frac{dQ_{i}}{dt}$ 表示闭合曲面内单位时间减少的电荷,则有

$$
\frac {\mathrm{d} Q}{\mathrm{d} t} = - \frac {\mathrm{d} Q _ {\mathrm{i}}}{\mathrm{d} t}
$$

把它与上式相比较,可得

$$
\oint_ {S} \boldsymbol {j} \cdot \mathrm{d} \boldsymbol {S} = - \frac {\mathrm{d} Q _ {\mathrm{i}}}{\mathrm{d} t} \tag {7-6a}
$$

它表明,单位时间内通过闭合曲面向外流出的电荷,等于此时间内闭合曲面里电荷的减少量.这就是通常所说的电流的连续性.上式叫做电流的连续性方程.

下面我们从电流连续性方程出发,讨论恒定电流存在的条件.如图7-5(b)所示,我们在导体中取一个任意闭合曲面S,如果此闭合曲面内的电荷不随时间变化,既不增加也不减少,即

$$
\frac {\mathrm{d} Q _ {\mathrm{i}}}{\mathrm{d} t} = 0
$$

则可得 $\oint_{S}j\cdot \mathrm{d}S = 0$ 或 $\oint_{S}\mathrm{d}I = 0$ (7-6b)

上式表明,在闭合曲面内,若电荷不随时间变化,则电流密度矢量j对闭合曲面的面积分为零.这就是说,从闭合曲面S上某一部分流入的电流,等于从闭合曲面S其他部分流出的电流.总之,当导体中任意闭合曲面满足式(7-6b)时,闭合曲面内没有电荷被积累起来,此时通过闭合曲面的电流也是恒定的.故式(7-6b)为恒定电流条件.

## \* 三、欧姆定律的微分形式

按金属导电的机理,导体中各点的电流密度应与导体中的电场分布有关.现在就来定量讨论这个问题.如图7-6所示,在导体中取一长为dl、截面积为dS的柱体元,dS上的电流密度j与dS相垂直.设柱体元两端面之间的电压为dU,由欧姆定律可知,通过柱体元端面dS的电流为

$$
\mathrm{d} I = \frac {\mathrm{d} U}{R}
$$

式中 R 为柱体元的电阻.导体的电阻率为  $\rho$ , 则有  $R = \rho dl / dS$ . 于是上式可写为

$$
\mathrm{d} I = \frac {1}{\rho} \frac {\mathrm{d} U}{\mathrm{d} l} \mathrm{d} S
$$

有 $\frac{\mathrm{d}I}{\mathrm{d}S} = \frac{1}{\rho}\frac{\mathrm{d}U}{\mathrm{d}l}$

因为  $j=\mathrm{d}I/\mathrm{d}S,\mathrm{d}U=E\mathrm{d}l$ ，所以由上式可得

$$
j = \frac {1}{\rho} E = \gamma E
$$

式中  $\gamma$  叫做电导率, E 是导体内的电场强度. 考虑到上式中电流密度和电场强度均为矢量, 且方向相同, 故有

![](images/page_276_image_20.webp)

<details>
<summary>text_image</summary>

dU
dS
j
dl
</details>

图 7-6 j 与 E 之间的关系

$$
j = \frac {1}{\rho} E = \gamma E \tag {7-7}
$$

这就是欧姆定律的微分形式.它表明,通过导体中任一点的电流密度j与电场强度E成正比,电场强度大的地方,电流密度也大;两者方向相同,大小成正比关系.可见,电流密度和导体材料的性质有关,而与导体的形状和大小无关.一般来说,在导体内的电场强度 $E<10^{2}V\cdot m^{-1}$ 的情况下,金属导体的电阻率 $\rho$ (或电导率 $\gamma$ )可以视为常量,此时,式(7-7)中j与E之间的关系为线性关系.当金属导体内的 $E>10^{3}\sim10^{4}V\cdot m^{-1}$ 时,电导率 $\gamma$ 也要受E的影响,即 $\gamma=\gamma(E)$ ,这时j与E之间就是非线性关系了.

根据式(7-6a)和式(7-7)，在恒定电流的情况下，在导体内部任取一闭合曲面 $S$ ，有

$$
\oint_ {S} \boldsymbol {j} \cdot \mathrm{d} \boldsymbol {S} = \oint_ {S} \gamma \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} = 0
$$

如果导体的电导率  $\gamma$  是均匀的, 则对导体内任一闭合曲面 S, 有

$$
\oint_ {S} \boldsymbol {E} \cdot \mathrm{d} \boldsymbol {S} = 0
$$

根据高斯定理[式(5-16)]①,结合上式可知,在恒定电流的情况下,电导率均匀的导体内部没有净电荷,电荷只能分布在导体的表面处(或分界面上).

## 例2

如图7-7所示，一内半径为 $R_{1}$ 、外半径为 $R_{2}$ 的金属圆柱筒，长度为 $l$ ，电阻率为 $\rho$ .若圆

柱筒内缘的电势高于外缘的电势,则它们的电势差为 U 时,圆柱体中沿径向的电流为多少?

解 以半径 $r$ 和 $r + \mathrm{d}r$ 作两个圆柱面，则圆柱面的面积为 $S = 2\pi rl$。由电阻的定义可得，两圆柱面间的电阻为

$$
\mathrm{d} R = \rho \frac {\mathrm{d} r}{S} = \rho \frac {\mathrm{d} r}{2 \pi r l}
$$

于是,圆柱筒的径向总电阻为

$$
R = \int_ {R _ {1}} ^ {R _ {2}} \rho \frac {\mathrm{d} r}{2 \pi r l} = \frac {\rho}{2 \pi l} \int_ {R _ {1}} ^ {R _ {2}} \frac {\mathrm{d} r}{r}
$$

![](images/page_277_image_16.webp)

<details>
<summary>text_image</summary>

r
R₁
dr
R₂
l
</details>

图7-7

即 $R = \frac{\rho}{2\pi l}\ln \frac{R_2}{R_1}$

由于圆柱筒内外缘之间的电势差为 $U$ ，因此由欧姆定律可求得，圆柱筒的径向电流为

$$
I = \frac {U}{R} = \frac {U}{\frac {\rho}{2 \pi l} \ln \frac {R _ {2}}{R _ {1}}}
$$

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 恒定电流场 E 也满足静电场的高斯定理和环路定理.</span></small>

## 7-2 电源 电动势

不难设想,若在导体两端维持恒定的电势差,那么导体中就会有恒定的电流流过.怎样才能维持恒定的电势差呢?

在图 7-8(a) 所示的导电回路中, 如开始时极板 A 和 B 分别带有正、负电荷, 则 A、B 之间有电势差, 这时在导线中有电场. 在电场力作用下, 正电荷从极板 A 通过导线移到极板 B, 并与极板 B 上的负电荷中和, 直至两极板间的电势差消失.

![](images/page_278_image_5.webp)

<details>
<summary>text_image</summary>

+q
导线
+q
电源
A--B-
</details>

(a)

![](images/page_278_image_7.webp)

<details>
<summary>chemical</summary>

Diagram showing energy transfer between two states A and B, with labeled arrows for E', Ek, and E
</details>

(b)

图 7-8 电源内的非静电力把正电荷从负极板移至正极板

但是,如果我们能把正电荷从负极板 B 沿着两极板间另一路径,移至正极板 A 上,并使两极板维持正、负电荷量不变,这样两极板间就有恒定的电势差,导线中也就有恒定的电流通过.显然,要把正电荷从极板 B 移至极板 A 必须有非静电力  $F'$  作用才行.这种能提供非静电力的装置称为电源.在电源内部,依靠非静电力  $F'$  克服静电力 F 对正电荷做功,才能使正电荷从极板 B 经电源内部输送到极板 A 上去[图 7-8(b)].可见,电源中非静电力  $F'$  的做功过程,就是把其他形式的能量转化为电能的过程.

为了表述不同电源转化能量的能力,人们引入了电动势这一物理量.我们定义单位正电荷绕闭合回路一周时,非静电力所做的功为电源的电动势.如以 $E_{k}$ 表示非静电电场强度①,W为非静电力所做的功, $\varepsilon$ 表示电源电动势,那么由上述电动势的定义,有

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 非静电电场强度  $E_{k}$  是一种等效说法, 它是指作用在单位正电荷上的非静电力. 在电源内部,  $E_{k}$  的方向与静电电场强度 E 的方向相反.</span></small>

$$
\mathcal {E} = \frac {W}{q} = \oint E _ {\mathrm{k}} \cdot \mathrm{d} l \tag {7-8}
$$

考虑到在如图 7-8(a) 所示的闭合回路中, 外电路的导线中没有非静电场, 非静电电场强度  $E_{k}$  只存在于电源内部, 故在外电路上有

$$
\int_ {\mathrm{外}} E _ {\mathrm{k}} \cdot \mathrm{d} l = 0
$$

这样,式(7-8)可改写为

$$
\mathcal {E} = \oint_ {l} E _ {\mathrm{k}} \cdot \mathrm{d} l = \int_ {\text {内}} E _ {\mathrm{k}} \cdot \mathrm{d} l \tag {7-9}
$$

式(7-9)表示电源电动势的大小等于把单位正电荷从负极经电源内部移至正极时非静电力所做的功.

电动势虽不是矢量,但为了便于判断在电流通过时非静电力是做正功还是做负功,通常把电源内部电势升高的方向,即从负极经电源内部到正极的方向,规定为电动势的方向.电动势的单位和电势的单位相同.

电源电动势的大小只取决于电源本身的性质.一定的电源具有一定的电动势,与外电路无关.

## 7-3 磁场 磁感强度

从静电场的研究中我们已经知道,在静止电荷周围的空间存在着电场,静止电荷间的相互作用是通过电场来传递的.可是,运动电荷间除了仍具有电场力作用之外,还具有一种场的作用,这种场称为磁场.磁场是存在于运动电荷(包括电流)周围空间的一种特殊物质.磁场对位于其中的运动电荷(或电流)有力的作用.因此,运动电荷与运动电荷之间、电流与电流之间、电流(或运动电荷)与磁铁之间的相互作用,都可以看成是它们中任意一个所激发的磁场对另一个施加作用力的结果.

在静电学中,为了考察空间某处是否有电场存在,可以在该处放一静止试验电荷 $q_{0}$, 若 $q_{0}$ 受到力 $\pmb{F}$ 的作用, 我们就可以说该处存在电场, 并以电场强度 $\pmb{E} = \pmb{F} / q_{0}$ 来定量地描述该处的电场. 与此类似, 我们将从磁场对运动电荷的作用力, 引出磁感强度 $\pmb{B}$ 来定量地描述磁场. 但是, 磁场作用在运动电荷上的力不仅与电荷的多少有关, 而且还与电荷运动的速度大小及方向有关. 所以, 磁场作用在运动电荷上的力比电场作用在静止电荷上的力要复杂得多. 因此, 对 $\pmb{B}$ 的定义比对 $\pmb{E}$ 的定义也要复杂些. 下面我们以运动电荷在磁场力的作用下发生偏转这一事实为对象,进行分析研究.

在图 7-9(a) 所示的实验装置示意图中, 1 与 2 为两组匝数较多的平行线圈. 当两线圈内通以流向相同的电流时, 在两线圈轴线中心附近的区域可获得比较均匀的磁场①. 其间放置一个充有少量氩气的圆形玻璃泡, 泡内的电子枪 M 可发射不同速率的电子束, 而在电子束所经过的路径上, 由于氩气被电离而发出辉光, 从而可显示出电子束的偏转情况. 图 7-9(b) 为实物装置图. 此外, 玻璃泡也能绕水平轴 $OO'$ 旋转, 使电子的运动方向随之改变, 这样, 通过分析电子束的偏转情况就可知道电子所受磁场力的大小和方向了.

![](images/page_280_image_4.webp)

<details>
<summary>text_image</summary>

1
2
O
v
M
B
O'
+ -
-
</details>

(a)

![](images/page_280_image_6.webp)

<details>
<summary>natural_image</summary>

Close-up of a circular mechanical component with concentric rings and central structure (no visible text or symbols)
</details>

(b)

图 7-9 运动电荷在磁场中的运动情况

上面讲的是电子束在磁场中运动的情况.对于带正电的运动电荷,它们所受磁场力的方向与负电荷所受磁场力的方向相反.

进一步的实验发现,电荷在磁场中运动时,它所受的磁场力不仅与电荷的正、负有关,而且还与电荷运动速度的大小和方向有密切关系.依此,定义磁感强度②B的方向和大小如下:

（1）正电荷+q 以速度 v 经过磁场中某点，若它不受磁场力作用（即 F=0），则规定此时正电荷的速度方向为磁感强度 B 的方向 [图 7-10(a)]。这个方向与将小磁针置于此处时小磁针 N 极的指向是一致的。
（2）当正电荷经过磁场中某点的速度 $\pmb{v}$ 的方向与磁感强度 $B$ 的方向垂直时[图7-10(b)]，它所受的磁场力最大，为 $F_{\perp}$，且 $F_{\perp}$ 与乘积 $qv$ 成正比.显然，若电荷经过此处的速率不同,则  $F_{\perp}$  值也不同;然而,对磁场中某一定点来说,比值  $F_{\perp}/qv$  却必是一定的.这种比值在磁场中不同位置处有不同的量值,它如实地反映了磁场的空间分布.我们把这个比值规定为磁场中某点的磁感强度 B 的大小,即

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 这种在局部区域产生均匀磁场的平行通电线圈叫做亥姆霍兹线圈.本章习题7-14将计算它的磁感强度.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 描述磁场的强度的物理量,似以用“磁场强度”为最好,但由于历史等方面的原因,现在一般都用“磁感[应]强度”这个物理量来描述.</span></small>

$$
B = \frac {F _ {\perp}}{q v} \tag {7-10}
$$

这就如同用 $E = F / q_0$ 来描述电场的强弱一样，现在我们用 $B = F_{\perp} / qv$ 来描述磁场的强弱.从图7-10(b)中还可以看出，对以速度 $\pmb{v}$ 运动的负电荷来说，其所受磁场力的方向，则与正电荷所受磁场力的方向相反，大小却是相同的.

![](images/page_281_image_5.webp)

图7-10 运动电荷在磁场中所受的磁场力与电荷的符号及运动方向有关

由上述讨论可以知道,磁场力 F 既与运动电荷的速度 v 垂直,又与磁感强度 B 垂直,且相互构成右手螺旋关系,故它们间的矢量关系式可写成

$$
\boldsymbol {F} = q \boldsymbol {v} \times \boldsymbol {B} \tag {7-11}
$$

如 $v$ 与 $\pmb{B}$ 之间夹角为 $\theta$ ，那么 $F$ 的大小为 $F = qvB\sin \theta .$ 显然，当 $\theta = 0$ 或 $\pi$ ，即 $v / / B$ 时，$F = 0$ ；当 $\theta = \pi /2$ ，即 $v\bot B$ 时，$F = F_{\perp}$ ，这与实验结果都是一致的.最后还需指出，对正电荷 $(q > 0)$ 来说，$F$ 的方向与 $v\times B$ 的方向相同；而负电荷 $(q < 0)$ 的 $F$ 方向则与 $v\times B$ 的方向相反.

在国际单位制中，B 的单位是  $N \cdot s \cdot C^{-1} \cdot m^{-1}$  或  $N \cdot A^{-1} \cdot m^{-1}$ ，其名称为特斯拉①，符号为 T，即

$$
1 \mathrm{T} = 1 \mathrm{N} \cdot \mathrm{A} ^ {- 1} \cdot \mathrm{m} ^ {- 1}
$$

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 1956年国际电气技术学会用特斯拉作为磁感强度的单位名称.至于为何用特斯拉作为磁感强度的单位名称,将于本书第八章第8-1节末予以介绍.</span></small>

表 7-1 中列出了自然界中的一些磁场的近似值.

表 7-1 自然界中的一些磁场(近似值)

| 中子星的磁场 | $10^{8}$ T(估算) | 地球两极附近的磁场 | $6 \times 10^{-5}$ T |
| --- | --- | --- | --- |
| 超导电磁铁的磁场 | 5~40 T | 太阳在地球轨道上的磁场 | $3 \times 10^{-9}$ T |
| 大型电磁铁的磁场 | 1~2 T | 人体的磁场 | $10^{-12}$ T |
| 地球赤道附近的磁场 | $3 \times 10^{-5}$ T |  |  |

顺便指出,如果磁场中某一区域内各点的磁感强度 B 都相同,即该区域内各点 B 的方向一致、大小相等,那么,该区域内的磁场就叫做均匀磁场.不符合上述情况的磁场就是非均匀磁场.下面将讨论的长直密绕螺线管内中部的磁场,就是常见的均匀磁场.

## 7-4 毕奥-萨伐尔定律

这一节我们将介绍恒定电流激发磁场的规律.恒定电流的磁场亦称为静磁场或恒定磁场.在静磁场中,任意一点的磁感强度 B 仅是空间坐标的函数,而与时间无关.

## 一、毕奥-萨伐尔定律

在静电场中计算任意带电体在某点的电场强度 $E$ 时, 我们曾把带电体先分成无限多个电荷元 $\mathrm{d}q$, 求出每个电荷元在该点的电场强度 $\mathrm{d}E$, 而所有电荷元在该点的 $\mathrm{d}E$ 的叠加, 即为此带电体在该点的电场强度 $E$. 现在对于载流导线来说, 可以仿此思路, 把流过某一线元矢量 $\mathrm{d}l$ 的电流 $I$ 与 $\mathrm{d}l$ 的乘积称为电流元, 而且把电流元中电流的流向就作为线元矢量的方向. 那么, 我们就可以把一载流导线看成是由许多个电流元 $Idl$ 连接而成的. 这样, 载流导线在磁场中某点所激发的磁感强度 $B$, 就是这导线的所有电流元在该点 $\mathrm{dB}$ 的叠加. 那么, 电流元 $Idl$ 与它所激发的磁感强度 $\mathrm{dB}$ 之间的关系如何呢?

如图 7-11 所示, 载流导线上有一电流元 Idl, 在真空中某点 P 处的磁感强度 dB 的大小, 与电流元的大小 Idl 成正比, 与电流元 Idl 和电流元到点 P 的矢量 r 间的夹角  $\theta$  的正弦成正比, 并与电流元到点 P 的距离 r 的二次方成反比, 即

![](images/page_282_image_11.webp)

文档: 毕奥

$$
\mathrm{d} B = \frac {\mu_ {0}}{4 \pi} \frac {I \mathrm{d} l \sin \theta}{r ^ {2}} \tag {7-12a}
$$

式中 $\mu_0$ 叫做真空磁导率.在国际单位制中，其值为 $\mu_0 = 4\pi \times 10^{-7}\mathrm{N}\cdot \mathrm{A}^{-2}$ .而 $\mathrm{d}B$ 的方向垂直于 $\mathrm{d}l$ 和 $r$ 所组成的平面，并沿矢积 $\mathrm{d}l\times r$ 的方向，即由Idl经小于 $180^{\circ}$ 的角转向 $r$ 时的右螺旋前进方向(图7-11).

![](images/page_283_image_3.webp)

图 7-11 电流元的磁感强度的方向

若用矢量式表示,则有

$$
\mathrm{d} B = \frac {\mu_ {0}}{4 \pi} \frac {I \mathrm{d} l \times e _ {r}}{r ^ {2}} \tag {7-12b}
$$

式中 $e_r$ 为沿矢量 $r$ 的单位矢量.式(7-12)就是毕奥-萨伐尔定律.由于 $e_r = r / r$,故毕奥-萨伐尔定律也可以写成

$$
\mathrm{d} B = \frac {\mu_ {0}}{4 \pi} \frac {I \mathrm{d} l \times r}{r ^ {3}} \tag {7-12c}
$$

这样,任意载流导线在点 P 处的磁感强度 B 可以由式(7-12)求得:

$$
\boldsymbol {B} = \int \mathrm{d} \boldsymbol {B} = \int \frac {\mu_ {0} I}{4 \pi} \frac {\mathrm{d} l \times e _ {r}}{r ^ {2}} \tag {7-13}
$$

本章开始时曾指出,毕奥-萨伐尔定律虽是以毕奥和萨伐尔的实验为基础,又由拉普拉斯①经过科学抽象得到的,但它不能由实验直接证明,然而由这个定律出发得出的结果都很好地和实验相符合.下面应用毕奥-萨伐尔定律来讨论几种载流导体所激起的磁场.

## 二、毕奥-萨伐尔定律应用举例

## 例1

![](images/page_283_image_14.webp)

载流长直导线的磁场.在真空中有一通有电流 I 的长直导线 CD,试求此长直导线附近任意一点 P 处的磁感强度 B.已知点 P 与长直导线间的垂直距离为  $r_{0}$ .

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 拉普拉斯(Pierre Simon M. de Laplace, 1749—1827), 法国数学家和天文学家.</span></small>

解 选取如图7-12所示的坐标系, 其中 $Oy$ 轴通过点 $P, Oz$ 轴沿载流长直导线 $CD$. 在载流长直导线上取一电流元 $Idz$, 根据毕奥-萨伐尔定律, 此电流元在点 $P$ 所激起的磁感强度 $\mathrm{dB}$ 的大小为

$$
\mathrm{d} B = \frac {\mu_ {0}}{4 \pi} \frac {I \mathrm{d} z \sin \theta}{r ^ {2}}
$$

式中 $\theta$ 为电流元 $Idz$ 与矢量 $r$ 之间的夹角. $\mathrm{d}B$ 的方向垂直于 $Idz$ 与 $r$ 所组成的平面（即 $yOz$ 平面），沿 $Ox$ 轴负方向.从图中可以看出，长直导线上各个电流元的 $\mathrm{dB}$ 的方向都相同.因此点 $P$ 的磁感强度的大小就等于各个电流元的磁感强度之和，用积分表示，有

$$
B = \int \mathrm{d} B = \frac {\mu_ {0}}{4 \pi} \int_ {C D} \frac {I \mathrm{d} z \sin \theta}{r ^ {2}}
$$

![](images/page_284_image_6.webp)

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
y
dB
x
C
θ₁
</details>

图 7-12

从图中可以看出 $z, r$ 和 $\theta$ 之间有如下关系:

$$
z = - r _ {0} \cot \theta , \quad r = r _ {0} / \sin \theta
$$

于是， $dz=r_{0}d\theta/\sin^{2}\theta$ ，因而上式可写成

$$
B = \frac {\mu_ {0} I}{4 \pi r _ {0}} \int_ {\theta_ {1}} ^ {\theta_ {2}} \sin \theta \mathrm{d} \theta
$$

$\theta_{1}$ 和 $\theta_{2}$ 分别是直电流的始点 $C$ 和终点 $D$ 处电流流向与该处到点 $P$ 的矢量 $\pmb{r}$ 间的夹角（图7-12).由上式的积分得

$$
B = \frac {\mu_ {0} I}{4 \pi r _ {0}} (\cos \theta_ {1} - \cos \theta_ {2}) \tag {1}
$$

若载流长直导线可视为“无限长”直导线，则可近似取 $\theta_{1} = 0, \theta_{2} = \pi$。这样由上式可得

$$
B = \frac {\mu_ {0} I}{2 \pi r _ {0}} \tag {2}
$$

这就是“无限长”载流直导线附近的磁感强度,它表明,其磁感强度与电流I成正比,与场点到导线的垂直距离成反比.可以指出,上述结论与毕奥-萨伐尔早期的实验结果是一致的.

电流钳(也叫电流枪)是一种测量导线内电流的仪器.使用时无须将其接入电路,只要将钳形口夹在导线四周,通过测量导线内电流产生的磁场的强弱就可以知道电流的大小.这实际上利用了毕奥-萨伐尔定律B正比于I的结果,而B的测量则利用电流钳中的霍耳元件进行①.

## 例2

![](images/page_285_image_5.webp)

圆形载流导线轴线上的磁场.设在真空中,有一半径为 R 的载流导线,通过的电流为 I,这通常称为圆电流.试求通过圆心并垂直于圆形导线平面的轴线上任意点 P 处的磁感强度.

解 选取如图7-13所示的坐标系, 其中 $Ox$ 轴通过圆心 $O$, 并垂直于圆形导线的平面.

![](images/page_285_image_8.webp)

<details>
<summary>text_image</summary>

y
dl
e_r
θ=90°
α
r
O
R
z
x
P
dB⊥
dB
φ
α
dB_x
x
</details>

图7-13

在圆形导线上任取一电流元 $Idl$，该电流元到点 $P$ 的矢量为 $r$，它在点 $P$ 处所激起的磁感强度为

$$
\mathrm{d} B = \frac {\mu_ {0}}{4 \pi} \frac {I \mathrm{d} l \times e _ {r}}{r ^ {2}}
$$

由于 $\mathrm{d}l$ 与 $r$ 的单位矢量 $e_r$ 垂直，因此 $\theta = 90^{\circ}$，则 $\mathrm{d}B$ 的值为

$$
\mathrm{d} B = \frac {\mu_ {0}}{4 \pi} \frac {I \mathrm{d} l}{r ^ {2}}
$$

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 参见本章第 7-7 节中的霍耳效应.</span></small>

而 $\mathrm{d}B$ 的方向垂直于电流元 $Idl$ 与矢量 $\pmb{r}$ 所组成的平面，即 $\mathrm{dB}$ 与 $Ox$ 轴的夹角为 $\alpha$. 因此，我们可以把 $\mathrm{dB}$ 分解成两个分量:一是沿 $Ox$ 轴的分量 $\mathrm{dB}_x = \mathrm{dB}\cos \alpha$；另一是垂直于 $Ox$ 轴的分量 $\mathrm{dB}_{\perp} = \mathrm{dB}\sin \alpha$. 考虑到圆上任一直径两端的电流元对 $Ox$ 轴的对称性，故所有电流元在点 $P$ 处的磁感强度的分量 $\mathrm{dB}_{\perp}$ 的总和应等于零. 所以，点 $P$ 处磁感强度的值为

$$
B = \int_ {l} \mathrm{d} B _ {x} = \int_ {l} \mathrm{d} B \cos \alpha = \int_ {l} \frac {\mu_ {0}}{4 \pi} \frac {I \mathrm{d} l}{r ^ {2}} \cos \alpha
$$

由于  $\cos\alpha=R/r$ ，且对给定点 P 来说，r、I 和 R 都是常量，故有

$$
B = \frac {\mu_ {0}}{4 \pi} \frac {I R}{r ^ {3}} \int_ {0} ^ {2 \pi R} \mathrm{d} l = \frac {\mu_ {0}}{2} \frac {R ^ {2} I}{r ^ {3}} = \frac {\mu_ {0}}{2} \frac {R ^ {2} I}{\left(R ^ {2} + x ^ {2}\right) ^ {3 / 2}} \tag {1}
$$

B 的方向垂直于圆形导线平面且沿 Ox 轴正向.

由式(1)可以看出, 当 x=0 时, 圆心点 O 处的磁感强度 B 的值为

$$
B = \frac {\mu_ {0}}{2} \frac {I}{R} \tag {2}
$$

B 的方向垂直于圆形导线平面且沿 Ox 轴正向.

若 $x \gg R$，即场点 $P$ 在远离原点 $O$ 的 $Ox$ 轴上，则 $(R^2 + x^2)^{3/2} \approx x^3$. 由式(1)可得

$$
B = \frac {\mu_ {0} I R ^ {2}}{2 x ^ {3}}
$$

圆电流的面积为  $S=\pi R^{2}$ ，上式可写成

$$
B = \frac {\mu_ {0}}{2 \pi} \frac {I S}{x ^ {3}} \tag {3}
$$

## 三、磁矩

在静电场中,我们曾讨论过电偶极子的电场,并引入电矩 p 这一物理量.与此相似,我们将引入磁矩 m 来描述载流线圈的性质.如图 7-14 所示,一平面圆电流的面积为 S,电流为  $I, e_{n}$  为圆电流平面的正法线单位矢量,它与电流 I 的流

向遵守右手螺旋定则,即右手四指顺着电流流动方向回转时,大拇指的指向为圆电流正法线单位矢量 $e_{n}$ 的方向.我们定义圆电流的磁矩为

$$
\boldsymbol {m} = I S \boldsymbol {e} _ {\mathrm{n}} \tag {7-14}
$$

m 的方向与圆电流的正法线单位矢量  $e_{n}$  的方向相同, m 的量值为 IS. 应当指出, 上式对任意形状的平面载流线圈都是适用的.

依此,例 2 中圆电流的磁感强度式(3)可写成如下矢量形式:

![](images/page_286_image_20.webp)

<details>
<summary>text_image</summary>

I
S
eₙ
m
</details>

图 7-14 磁矩

$$
B = \frac {\mu_ {0}}{2 \pi} \frac {m}{x ^ {3}} = \frac {\mu_ {0}}{2 \pi} \frac {m}{x ^ {3}} e _ {\mathrm{n}}
$$

## 例3

载流直螺线管内部的磁场.如图7-15所示,有一长为l、半径为R的载流密绕直螺线管,螺线管的总匝数为N,通有电流I.设把螺线管放在真空中,求管内轴线上一点处的磁感强度.

![](images/page_287_image_5.webp)

<details>
<summary>text_image</summary>

R
O
x
dx
P
x
</details>

![](images/page_287_image_6.webp)

<details>
<summary>text_image</summary>

l
</details>

(a)

![](images/page_287_image_8.webp)

<details>
<summary>text_image</summary>

β₁
β
x₁ O P β₂ x₂ x
x
</details>

(b)

图7-15

解 因为直螺线管上线圈是密绕的, 所以每匝线圈上的电流可近似当作闭合的圆形电流. 于是, 轴线上任意点 $P$ 处的磁感强度 $\pmb{B}$, 可以认为是 $N$ 个圆电流在该点各自激发的磁感强度的叠加. 现取图 7-15(a) 中轴线上的点 $P$ 为坐标原点 $O$, 并以轴线为 $Ox$ 轴. 在螺线管上取长为 $\mathrm{d}x$ 的一小段, 匝数为 $\frac{N}{l} \mathrm{d}x$, 其中 $\frac{N}{l} = n$ 为单位长度上的匝数. 这一小段载流线圈相当于通有电流 $Indx$ 的圆形线圈. 利用例 2 中的式 (1) 可得, 它们在 $Ox$ 轴上点 $P$ 处的磁感强度 $\mathrm{dB}$ 的值为

$$
\mathrm{d} B = \frac {\mu_ {0}}{2} \frac {R ^ {2} I n \mathrm{d} x}{(R ^ {2} + x ^ {2}) ^ {3 / 2}} \tag {1}
$$

dB 的方向沿 Ox 轴正向.考虑到螺线管上各小段载流线圈在 Ox 轴上点 P 所激发的磁感强度的方向相同,均沿 Ox 轴正向,所以整个载流螺线管在点 P 处的磁感强度为

$$
B = \int \mathrm{d} B = \frac {\mu_ {0} n I}{2} \int_ {x _ {1}} ^ {x _ {2}} \frac {R ^ {2} \mathrm{d} x}{\left(R ^ {2} + x ^ {2}\right) ^ {3 / 2}} \tag {2}
$$

为便于积分,用角变量  $\beta$  替换 x,  $\beta$  为点 P 到各小段线圈的连线与 Ox 轴之间的夹角.从图 7-15(b) 中可以看出

$$
x = R \cot \beta , \quad (R ^ {2} + x ^ {2}) = R ^ {2} (1 + \cot^ {2} \beta) = R ^ {2} \csc^ {2} \beta
$$

及 $\mathrm{dx} = -R\csc^2\beta \mathrm{d}\beta$

把它们代入式(2)，得

$$
B = - \frac {\mu_ {0} n I}{2} \int_ {\beta_ {1}} ^ {\beta_ {2}} \frac {R ^ {3} \csc^ {2} \beta \mathrm{d} \beta}{R ^ {3} \csc^ {3} \beta} = - \frac {\mu_ {0} n I}{2} \int_ {\beta_ {1}} ^ {\beta_ {2}} \sin \beta \mathrm{d} \beta
$$

积分有 $B = \frac{\mu_0nI}{2} (\cos \beta_2 - \cos \beta_1)$ (3)

$\beta_{1}$  和  $\beta_{2}$  的几何意义见图 7-15(b).

下面讨论几种特殊情况.

(1) 如点 $P$ 处于管内轴线上的中点, 在这种情况下, $\beta_{1} = \pi - \beta_{2}, \cos \beta_{1} = -\cos \beta_{2}$, 而 $\cos \beta_{2} = \frac{l / 2}{\sqrt{(l / 2)^{2} + R^{2}}}$. 由式 (3) 可得

$$
B = \mu_ {0} n I \cos \beta_ {2} = \frac {\mu_ {0} n I}{2} \frac {l}{\left(l ^ {2} / 4 + R ^ {2}\right) ^ {1 / 2}}
$$

若 $l \gg R$，即很细而很长的螺线管可看作是无限长的，则由上式可得，管内轴线上中点处的磁感强度的值为

$$
B = \mu_ {0} n I
$$

上述结果还可以由式(3)直接得到.对“无限长”的螺线管来说,可以取 $\beta_{1}=\pi$ 及 $\beta_{2}=0$ ,代入式(3),亦得

$$
B = \mu_ {0} n I \tag {4}
$$

$\pmb{B}$ 的方向沿 $Ox$ 轴正向.

(2) 如点 P 处于半“无限长”载流螺线管的一端，则  $\beta_{1}=\frac{\pi}{2},\beta_{2}=0$ ，或  $\beta_{1}=\pi,\beta_{2}=\pi/2$ ，由式(3)可得螺线管两端的磁感强度的值均为

$$
B = \frac {1}{2} \mu_ {0} n I \tag {5}
$$

比较上述结果可以看出,半“无限长”螺线管轴线上端点的磁感强度只有管内轴线中点磁感强度的一半.

图 7-16 给出了长直螺线管内轴线上磁感强度的分布. 从图 7-16 中可以看出, 密绕载流长直螺线管内轴线中部附近的磁场可以视为均匀磁场.对于无限长密绕载流螺线管,管内非轴线上的磁场与轴线上相等,而管外磁场为零.①

![](images/page_288_chart_22.webp)

<details>
<summary>contour</summary>

| x | B |
| --- | --- |
| -l/2 | 1/2 |
| 0 | 1/2 |
| l/2 | 1/2 |
</details>

图 7-16

欧洲核子研究组织(CERN)有一个世界上最大的超导螺线管.螺线管直

径 6 m, 长 13 m, 总质量超过 10 000 吨. 螺线管上缠绕的超导导线总长达 1 947 km, 可通以 56 kA 的电流, 产生的磁场可达 4 T, 用于  $\mu$  子探测.

## 四、运动电荷的磁场

我们知道导体中的电流是由导体中大量自由电子作定向运动形成的,因此,可以认为电流所激起的磁场,其实是由运动电荷所激发的.运动电荷能激发磁场已为许多实验所直接证实.

![](images/page_289_image_7.webp)

<details>
<summary>natural_image</summary>

Interior view of a large industrial facility with circular machinery and structural elements (no visible text or symbols)
</details>

世界上最大的超导螺线管

至于运动电荷所激发的磁感强度,很容易由毕奥-萨伐尔定律求得.

设一电流元 $Idl$ 的截面积为 $S$, 此电流元中作定向运动的电荷数密度为 $n$, 为简便计, 这里以正电荷为研究对象, 每个电荷均为 $q$, 且定向运动速度均为 $v$. 由式(7-5)知, 此电流元中的电流密度 $j = nqv$. 因此, 有

$$
I \mathrm{d} l = j S \mathrm{d} l = n q v S \mathrm{d} l
$$

于是,毕奥-萨伐尔定律的表达式(7-12c)可写成

$$
\mathrm{d} B = \frac {\mu_ {0}}{4 \pi} \frac {n S \mathrm{d} l q v \times r}{r ^ {3}}
$$

式中 $S\mathrm{d}l = \mathrm{d}V$ 为电流元的体积，$ndV = \mathrm{d}N$ 为电流元中作定向运动的电荷数.那么，一个以速度 $\pmb{v}$ 运动的电荷，在距它 $r$ 处所激发的磁感强度为

$$
B = \frac {\mathrm{d} B}{\mathrm{d} N} = \frac {\mu_ {0}}{4 \pi} \frac {q v \times r}{r ^ {3}} \tag {7-15a}
$$

由于  $e_{r}$  是矢量 r 的单位矢量, 故上式亦可写成

$$
B = \frac {\mu_ {0}}{4 \pi} \frac {q v \times e _ {r}}{r ^ {2}} \tag {7-15b}
$$

显然，$\pmb{B}$ 的方向垂直于 $\pmb{v}$ 和 $r$ 组成的平面。当 $q$ 为正电荷时，$\pmb{B}$ 的方向为矢积 $\pmb{v} \times r$的方向[图7-17(a)]; 当 q 为负电荷时, B 的方向与矢积  $v \times r$  的方向相反 [图7-17(b)].

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 运用本章第7-6节的安培环路定理可以证明.</span></small>

应当指出,运动电荷的磁场表达式(7-15)是有一定适用范围的,它只适用于运动电荷的速率 v 远小于光速 c(即

![](images/page_290_image_4.webp)

<details>
<summary>text_image</summary>

q⊕
eᵣ
r
⊗B
v
</details>

(a)

![](images/page_290_image_6.webp)

<details>
<summary>text_image</summary>

q
e_r
r
B
v
</details>

(b)

图 7-17 运动电荷的磁场方向

$v/c \ll 1)$ 的情况. 对于 $v$ 接近于 $c$ 的情形, 式 (7-15) 就不适用了, 这时, 运动电荷的磁场应当考虑到相对论性效应①.

## 例4

设半径为 R 的带电薄圆盘的电荷面密度为  $\sigma$ ，并以角速度  $\omega$  绕通过盘心且垂直盘面的轴转动，求圆盘中心处的磁感强度.

解1 设圆盘带正电荷, 且绕轴 $O$ 逆时针旋转. 在如图7-18所示的圆盘上取一半径分别为 $r$ 和 $r + \mathrm{d}r$ 的细环带, 此环带的电荷为 $\mathrm{d}q = \sigma \cdot 2\pi r\mathrm{d}r$. 考虑到圆盘以角速度 $\omega$ 绕轴 $O$ 旋转, 即转速为 $n = \omega / 2\pi$, 于是与此转动细环带相当的圆电流为

$$
\mathrm{d} I = n \mathrm{d} q = \frac {\omega}{2 \pi} \sigma \cdot 2 \pi r \mathrm{d} r = \sigma \omega r \mathrm{d} r
$$

由本节例2知,圆电流在圆心处的磁感强度的值为 $B=\mu_{0}I/2R$ ,其中I为圆电流,R为圆电流半径.因此,圆盘上细环带在盘心O处的磁感强度的值为

$$
\mathrm{d} B = \frac {\mu_ {0}}{2 r} \mathrm{d} I = \frac {\mu_ {0} \sigma \omega}{2} \mathrm{d} r \tag {1}
$$

于是整个圆盘转动时,在盘心 O 处的磁感强度的值为

$$
B = \int \mathrm{d} B = \frac {\mu_ {0} \sigma \omega}{2} \int_ {0} ^ {R} \mathrm{d} r = \frac {\mu_ {0} \omega \sigma R}{2} \tag {2}
$$

已设圆盘带正电, 故 B 的方向垂直纸面向外.

解2 利用式(7-15b)有

$$
\mathrm{d} B = \frac {\mu_ {0}}{4 \pi} \frac {\mathrm{d} q v}{r ^ {2}}
$$

其中  $dq=\sigma\cdot2\pi r dr, v=r\omega$ ，故上式为

$$
\mathrm{d} B = \frac {\mu_ {0} \sigma \omega}{2} \mathrm{d} r
$$

此即式(1)，所以亦能得到同式(2)一样的结果.

![](images/page_290_image_24.webp)

<details>
<summary>text_image</summary>

R
r
ω
</details>

图 7-18

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 读者如有兴趣可参阅陆果《基础物理学教程》(第二版)上卷第255页(高等教育出版社,2006年).</span></small>

## \*例5

求直线运动的电荷的磁场.

解 如图 7-19 所示, 点电荷 +q 以速度 v 匀速运动. 当 +q 位于原点时, 根据式 (7-15b) 可得, 空间任一点 P 的磁感强度大小为

$$
B = \frac {\mu_ {0}}{4 \pi} \frac {q v \sin \theta}{r ^ {2}}
$$

式中  $\theta$  为 v 与 r 之间的夹角.

当  $\theta=0$  或  $\theta=\pi$  时, B=0, 即在运动电荷的正前方和正后方, 该电荷产生的磁场为零. 对一定的  $r, \theta=\pi/2$  时, B 最大. 磁感线的方向都在垂直于 v 的平面内 ( $v \times r$  的方向), 磁感线为一个个同心圆, 圆心在运动直线上, 圆面与速度方向垂直.

![](images/page_291_image_8.webp)

<details>
<summary>text_image</summary>

+q
θ
r
P
O
v
x
</details>

图 7-19 运动电荷的磁场

## 7-5 磁通量 磁场的高斯定理

## 一、磁感线

为了形象地反映磁场的分布情况,就像在静电场中用电场线来反映静电场分布那样,我们将用一些设想的曲线来表示磁场的分布.我们知道,给定磁场中某一点磁感强度B的大小和方向都是确定的,因此,我们规定曲线上每一点的切线方向就是该点的磁感强度B的方向,而曲线的疏密程度则表示该点磁感强度B的大小.这样的曲线叫做磁感线或B线.和电场线一样,磁感线也是人为地画出来的,并非磁场中真的有这种线存在.

磁场中的磁感线可借助小磁针或铁屑显示出来.如果在垂直于载流长直导线的玻璃板上撒上一些铁屑,这些铁屑将被磁场磁化,可以当作一些细小的磁针,它们在磁场中会形成如图7-20(a)和(b)所示的分布图样.由载流长直导线的磁感线图形可以看出,磁感线的回转方向和电流之间的关系遵从右手螺旋定则,即用右手握住导线,使大拇指伸直并指向电流方向,这时其他四指弯曲的方向就是磁感线的回转方向[图7-20(c)].

图 7-21 是圆电流和载流长直螺线管的磁感线图形. 它们的磁感线方向, 也可由右手螺旋定则来确定. 不过这时要用右手握住螺线管(或圆电流), 使四指弯曲的方向沿着电流方向, 而大拇指伸直的方向就是螺线管内(或圆电流中心处)磁感线的方向.

![](images/page_292_image_2.webp)

<details>
<summary>text_image</summary>

I
N
S
N
S
</details>

(a)

![](images/page_292_image_4.webp)

<details>
<summary>text_image</summary>

I
</details>

(b)

![](images/page_292_image_6.webp)

<details>
<summary>text_image</summary>

I
B 线
</details>

(c)

图 7-20 载流长直导线的磁感线

![](images/page_292_image_9.webp)

<details>
<summary>text_image</summary>

I
S
N
- - - - - - - +
</details>

(a)

![](images/page_292_image_11.webp)

<details>
<summary>text_image</summary>

S
I
N
I
I
</details>

(b)

图 7-21 圆电流和载流长直螺线管的磁感线

由上述几种典型的载流导线磁感线的图形可以看出,磁感线具有如下特性:

（1）由于磁场中某点的磁场方向是确定的，因此磁场中的磁感线不会相交。磁感线的这一特性和电场线是一样的。
（2）载流导线周围的磁感线都是围绕电流的闭合曲线，没有起点，也没有终点。磁感线的这个特性和静电场中的电场线不同，静电场中的电场线起始于正电荷，终止于负电荷。

## 二、磁通量 磁场的高斯定理

为了使磁感线不但能表示磁场方向,而且能描述磁场的强弱,像静电场中规定电场线的密度那样,对磁感线的密度规定如下:磁场中某点处垂直于B矢量的单位面积上通过的磁感线数目(磁感线密度)等于该点B的值.因此,B大的地方,磁感线就密集;B小的地方,磁感线就稀疏.对均匀磁场来说,磁场中的磁感线相互平行,各处磁感线密度相等;对非均匀磁场来说,磁感线相互不平行,各处

磁感线密度不相等.

通过磁场中某一曲面的磁感线数叫做通过此曲面的磁通量,用符号 $\Phi$ 表示.

如图 7-22(a) 所示, 在磁感强度为 B 的均匀磁场中, 取一面积矢量 S, 其大小为 S, 其方向用它的单位法线矢量  $e_{n}$  来表示, 有  $S = Se_{n}$ , 在图中  $e_{n}$  与 B 之间的夹角为  $\theta$ . 按照磁通量的定义, 通过面 S 的磁通量为

$$
\Phi = B S \cos \theta \tag {7-16a}
$$

![](images/page_293_image_6.webp)

图 7-22 磁通量

用矢量来表示,上式可写为

$$
\Phi = B \cdot S = B \cdot e _ {\mathrm{n}} S \tag {7-16b}
$$

在不均匀磁场中,通过任意曲面的磁通量怎样计算呢?

在如图 7-22(b) 所示的曲面上, 取一面积元矢量 dS, 它所在处的磁感强度 B 与单位法线矢量  $e_{n}$  之间的夹角为  $\theta$ , 则通过面积元 dS 的磁通量为

$$
\mathrm{d} \varPhi = B \mathrm{d} S \cos \theta = B \cdot \mathrm{d} S
$$

而通过某一有限曲面的磁通量  $\Phi$  就等于通过这些面积元 dS 的磁通量  $d\Phi$  的总和, 即

$$
\varPhi = \int_ {S} \mathrm{d} \varPhi = \int_ {S} B \cos \theta \mathrm{d} S = \int_ {S} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {S} \tag {7-17}
$$

对于闭合曲面来说,人们规定其正法线单位矢量 $e_{n}$ 的方向垂直于曲面向外.依照这个规定,当磁感线从曲面内穿出时 $\left(\theta<\frac{\pi}{2},\cos\theta>0\right)$ ,磁通量是正的;而当磁感线从曲面外穿入时 $\left(\theta>\frac{\pi}{2},\cos\theta<0\right)$ ,磁通量是负的.由于磁感线是闭合的,因此对任一闭合曲面来说,有多少条磁感线进入闭合曲面,就一定有多少条磁感线穿出闭合曲面.也就是说,通过任意闭合曲面的磁通量必等于零,即

$$
\oint_ {S} B \cos \theta \mathrm{d} S = 0
$$

或 $\oint_{S} \boldsymbol{B} \cdot \mathrm{d}\boldsymbol{S} = 0$ (7-18)

上述结论也叫做磁场的高斯定理,它是表述磁场性质的重要定理之一.虽然式(7-18)和静电场的高斯定理 $\left(\oint_{S}E\cdot dS=\sum q/\varepsilon_{0}\right)$ 在形式上相似,但两者有着本质上的区别.通过任意闭合曲面的电场强度通量可以不为零,而通过任意闭合曲面的磁通量必为零.

在国际单位制中, $\Phi$ 的单位名称为韦伯 $^{①}$ ,符号为Wb,有

$$
1 \mathrm{Wb} = 1 \mathrm{T} \times 1 \mathrm{m} ^ {2}
$$

## 简介磁单极子问题

在前面的讨论中,我们知道任意一根磁棒无论多么短都有 N 极和 S 极,单独磁极(或者说单独磁荷)是不存在的.然而 1931 年狄拉克在分析量子理论后预言,既然宇宙中存在基本电荷,那么宇宙中也应有基本“磁荷”,也就是说宇宙中存在磁单极子.狄拉克还认为有了磁单极子,电磁理论将更对称和谐;有助于对宇宙起源的认识;能促进科学技术的新发展等.

![](images/page_294_image_10.webp)

<details>
<summary>natural_image</summary>

Portrait of a man in formal attire (no visible text or symbols)
</details>

狄拉克(P.A.M.Dirac,1902—1984)英国理论物理学家,由于对量子力学的贡献,于1933年获诺贝尔物理学奖.他正确地预言了正电子的存在和正负电子对的湮没和产生.他提出的存在磁单极子的预言,虽仍未被实验所证实,但已是当代物理学引人关注的问题之一.

此后,许多科学家从很多方面去寻找磁单极子.从地球上的铁矿石到太空中的铁陨石,甚至分析阿波罗飞船从月球取回的岩石等,都未能找到磁单极子.虽然直到现在人们仍未真正找到磁单极子,但是科学家们还在改进仪器和实验方法,继续为寻找磁单极子而默默地努力着.也有一些科学家认为磁单极子是不存在的.我们企盼着终将有一个合乎事实的结论.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 韦伯(W.E.Weber,1804—1891),德国物理学家.他与高斯合作于1833年制成第一台有线电报机,1834年又一起组织了磁学联合会,并创建了地磁观测网.</span></small>

## 7-6 安培环路定理

## 一、安培环路定理

在第五章中,我们在静电场的环路定理中曾指出:电场线是有头有尾的,电场

强度 E 沿任意闭合路径的积分等于零, 即  $\oint_{l} E \cdot dl = 0$ , 这是静电场的一个重要特征. 那么, 磁场中的磁感强度 B 沿任意闭合路径的积分  $\oint_{l} B \cdot dl$  等于什么呢?

下面先研究真空中一无限长载流直导线的磁场.如图7-23所示,取一平面与载流直导线垂直,并以这平面与导线的交点O为圆心,在平面上作一半径为R的圆.由第7-4节例1的式(2)可知,在这圆周上任意一点的磁感强度B的大小均为 $B=\mu_{0}I/2\pi R$ .

![](images/page_295_image_7.webp)

<details>
<summary>text_image</summary>

I
B
dl
R
O
</details>

图7-23 无限长载流直导线 $\pmb{B}$ 的环流

若选定圆周的绕向为逆时针方向,则圆周上每一点 B 的方向与线元 dl 的方向相同,即 B 与 dl 之间的夹角  $\theta=0^{\circ}$ . 这样, B 沿着上述圆周的积分为

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = \oint_ {l} B \cos \theta \mathrm{d} l = \oint_ {l} \frac {\mu_ {0} I}{2 \pi R} \mathrm{d} l = \frac {\mu_ {0} I}{2 \pi R} \oint_ {l} \mathrm{d} l
$$

上式右端的积分值为圆周的周长 $2\pi R$ ，所以

$$
\oint_ {l} B \cdot \mathrm{d} l = \mu_ {0} I \tag {7-19a}
$$

上式表明,在恒定磁场中,磁感强度 B 沿闭合路径的线积分,等于此闭合路径所包围的电流与真空磁导率的乘积.B 沿闭合路径的线积分又叫做 B 的环流.

应当指出,在式(7-19a)中,积分回路 l 的绕行方向与电流的流向呈右手螺旋关系.若绕行方向不变,电流反向,则

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = - \mu_ {0} I = \mu_ {0} (- I)
$$

这时可以认为,对逆时针绕行的回路 l 来讲,电流是负的.

式(7-19a)是从特例得出的.如果 $\pmb{B}$ 的环流沿任意闭合路径,而且其中不止一个电流,那么可以证明(见后面的小字证明):在真空的恒定磁场中,磁感强度$\pmb{B}$ 沿任一闭合路径的积分(即 $\pmb{B}$ 的环流)的值,等于 $\mu_0$ 乘以该闭合路径所包围的各电流的代数和,即

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = \mu_ {0} \sum_ {i = 1} ^ {n} I _ {i} \tag {7-19b}
$$

这就是真空中磁场的环路定理,也称为安培环路定理.它是电流与磁场之间的基本规律之一.在式(7-19b)中,若电流流向与积分回路呈右手螺旋关系,电流取正值,反之则取负值.

由式(7-19b)可以看出,不管闭合路径外面电流如何分布,只要闭合路径内没有包围电流,或者所包围电流的代数和等于零,总有 $\oint_{l}B\cdot dl=0$ .但是,应当注意,B的环流为零一般并不意味着闭合路径上各点的磁感强度都为零.

由安培环路定理还可以看出,因为磁场中 B 的环流一般不等于零,所以,恒定磁场的基本性质与静电场是不同的,静电场是保守场,磁场是涡旋场.

用静电场中的高斯定理可以求得电荷对称分布时的电场强度.同样,我们可以应用恒定磁场中的安培环路定理来求某些具有对称性分布电流的磁感强度.把真空中磁场的安培环路定理和真空中静电场的高斯定理对照列出,就不难明白这一点了.

磁场的安培环路定理 $\oint_{l} \boldsymbol{B} \cdot \mathrm{d}\boldsymbol{l} = \mu_{0} \sum_{i=1}^{n} I_{i}$

静电场的高斯定理 $\oint_{S} \boldsymbol{E} \cdot \mathrm{d}\boldsymbol{S} = \sum_{i=1}^{n} \frac{q_i}{\varepsilon_0}$

![](images/page_296_image_9.webp)

<details>
<summary>natural_image</summary>

Portrait of a man in 19th-century attire (no visible text or symbols)
</details>

安培(André Marie Ampère,1775—1855),法国物理学家,对数学和化学也有贡献.他在电磁理论的建立和发展方面建树颇丰.1820年9月提出了物质磁性起源的分子电流假设,并在1821—1825年精巧实验的基础上导出两电流元间相互作用力的公式,这个公式为毕奥-萨伐尔定律和安培力公式之结合.

![](images/page_296_image_11.webp)

文档: 安培

安培环路定理的一种证明.①

如图 7-24(a) 所示, 一通有电流 I 的长直载流导线垂直于纸平面, 且电流流向垂直纸平面向内.在纸平面上取两个闭合路径 $C_1$ 和 $C_2$ ，其中闭合路径 $C_1$ 内包围的电流为 $I$ ，而在闭合路径 $C_2$ 内没有电流.从图7-24(b)可以看出，因为磁感强度 $\pmb{B}$ 的方向总是沿着环绕直导线的圆形回路的切线方向，所以对闭合路径 $C_1$ 或 $C_2$ 上任意一线元 $\mathrm{d}l$ ，磁感强度 $\pmb{B}$ 与 $\mathrm{d}l$ 的点积为

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 为简单起见,这里证明的是载流长直导线的情形,任意载流导线情况下的证明可参阅赵凯华、陈熙谋《新概念物理教程 电磁学》(第二版)第121页(高等教育出版社,2006年).</span></small>

$$
\boldsymbol {B} \cdot \mathrm{d} l = B \mathrm{d} l \cos \alpha = B r \mathrm{d} \varphi
$$

式中 $r$ 为载流导线至线元 $\mathrm{d}l$ 的距离.根据第7-4节例1的式(2)，上式可写成

$$
B \cdot \mathrm{d} l = \frac {\mu_ {0} I}{2 \pi r} r \mathrm{d} \varphi = \frac {\mu_ {0} I}{2 \pi} \mathrm{d} \varphi \tag {1}
$$

![](images/page_297_image_6.webp)

<details>
<summary>text_image</summary>

C₂
B
⊗I
C₁
</details>

(a)

![](images/page_297_image_8.webp)

<details>
<summary>text_image</summary>

O
r
dφ
dl
α
B
C
</details>

(b)

图7-24 $B$ 沿任意闭合路径的环流

对于图7-24(a)中的闭合路径 $C_1$ ，角 $\varphi$ 将由0增至 $2\pi$ .于是，磁感强度 $\pmb{B}$ 沿闭合路径 $C_1$ 的环流为

$$
\oint_ {c _ {1}} \boldsymbol {B} \cdot \mathrm{d} l = \frac {\mu_ {0} I}{2 \pi} \oint \mathrm{d} \varphi = \frac {\mu_ {0} I}{2 \pi} 2 \pi = \mu_ {0} I \tag {2}
$$

可见,真空中磁感强度 B 沿闭合路径的环流等于闭合路径所包围的电流乘以  $\mu_{0}$ , 而与闭合路径的形状无关.

然而,对于图 7-24(a) 中的闭合路径 $C_2$, 将得到不同的结果. 我们从闭合路径 $C_2$ 上某一点出发绕行一周后, 角 $\varphi$ 的净增量为零, 即

$$
\oint \mathrm{d} \varphi = 0
$$

于是,由式(1)可得

$$
\oint_ {c _ {2}} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = 0 \tag {3}
$$

比较式(2)和式(3)可以看出,它们是有差别的.这是由于闭合路径  $C_{1}$  包围了电流,而闭合路径  $C_{2}$  却未包围电流.于是我们可以得到普遍的安培环路定理:沿任意闭合路径的磁感强度 B 的环流为

$$
\oint \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = \mu_ {0} \sum I _ {i}
$$

式中  $\Sigma I_{i}$  是该闭合路径所包围电流的代数和.

## 二、安培环路定理的应用举例

## 例1

载流螺绕环内的磁场. 图 7-25(a) 为一螺绕环, 环内为真空. 环上均匀地密绕有 $N$ 匝线圈, 线圈中的电流为 $I$. 由于环上的线圈绕得很密集, 环外的磁场很微弱, 可以略去不计, 磁场几乎全部集中在螺绕环内. 此时, 呈对称分布的电流使磁场也具有对称性, 导致环内的磁感线形成同心圆, 且同一圆周上各点的磁感强度 $\pmb{B}$ 的大小相等, 方向沿圆周的切向.

![](images/page_298_image_7.webp)

<details>
<summary>natural_image</summary>

Diagram of a torus with concentric ridges and a small protruding wire (no text or symbols)
</details>

(a) 螺绕环

![](images/page_298_image_9.webp)

<details>
<summary>text_image</summary>

d
r
P1
</details>

(b) 螺绕环内的磁场

图 7-25

现通过环内点 $P$ ，以半径 $r$ 作一圆形闭合路径[图7-25(b)]。显然闭合路径上各点的磁感强度方向都和闭合路径相切，各点 $\pmb{B}$ 的值都相等。根据安培环路定理有

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = B \cdot 2 \pi r = \mu_ {0} N I
$$

可得 $B = \frac{\mu_0NI}{2\pi r}$

从上式可以看出,螺绕环内的横截面上各点的磁感强度是不同的.如果L表示螺绕环中心线所在的圆形闭合路径的长度,那么,螺绕环中心线上一点处的磁感强度为

$$
B = \mu_ {0} \frac {N I}{L} = \mu_ {0} n I
$$

式中 $n$ 为环上单位长度线圈的匝数. 当螺绕环中心线的直径比线圈的直径大得多, 即 $2r >> d$ 时, 管内的磁场可近似看成是均匀的, 管内任意点的磁感强度均可用上式表示. 长直螺线管也可以看成 $r$ 趋于无穷大的螺绕环, 其外部 $B = 0$.

用于核聚变实验的托卡马克装置①就是一个巨大复杂的螺绕环.中国的“环流器2号”（即EAST, Experimental and Advanced Superconducting Tokamak)的一个核心部件就是超导螺绕环.

![](images/page_299_image_3.webp)

<details>
<summary>natural_image</summary>

Aerial view of a large industrial facility with circular structures and surrounding buildings (no visible text or symbols)
</details>

中国的环流器2号

例2

![](images/page_299_image_6.webp)

无限长载流圆柱体的磁场.在第7-4节中,我们用毕奥-萨伐尔定律计算了无限长载流直导线的磁场,当时认为通过导线的电流是线电流,而实际上,导线都有一定的半径,流过导线的电流是分布在整个截面内的.

设在半径为 $R$ 的圆柱形导体中, 电流沿轴向流动, 且电流在截面上的分布是均匀的. 如果圆柱形导体很长, 那么在导体的中部, 磁场的分布可视为是对称的. 下面先用安培环路定理来求圆柱体外的磁感强度.

如图7-26所示，设点 $P$ 离圆柱体轴线的垂直距离为 $r$ 且 $r > R$. 通过点 $P$ 作半径为 $r$ 的圆，圆面与圆柱体的轴线垂直. 由于对称性，在以 $r$ 为半径的圆周上，$B$ 的值相等，方向都沿圆的切线，故 $B \cdot \mathrm{d}l = B \mathrm{d}l$. 于是根据安培环路定理有

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = \oint_ {l} B \mathrm{d} l = B \oint_ {l} \mathrm{d} l = B \cdot 2 \pi r = \mu_ {0} I
$$

得 $B = \frac{\mu_0I}{2\pi r}\quad (r > R)$

把上式与无限长载流直导线的磁场相比较可以看出,无限长载流圆柱体外的磁感强度与无限长载流直导线的磁感强度是相同的.

现在来计算圆柱体内距轴线垂直距离为 $r$ 处 $(r < R)$ 的磁感强度. 如图7-27(a)所示, 通过点 $P$ 作半径为 $r$ 的圆, 圆面与圆柱体的轴线垂直. 由于磁场的对称性, 圆周上各点 $\pmb{B}$ 的值相等, 方向均与圆周相切. 故根据安培环路定理②有

$$
\oint B \cdot \mathrm{d} l = B \cdot 2 \pi r = \mu_ {0} \sum I _ {i}
$$

![](images/page_299_image_15.webp)

<details>
<summary>text_image</summary>

I
R
r
P
B
I
</details>

图 7-26

式中 $\sum I_{i}$ 是以 $r$ 为半径的圆所包围的电流.如果在圆柱体内电流密度是均匀的，即 $j = I / \pi R^2$ 那么，通过截面积 $\pi r^2$ 的电流 $\sum I_{i} = j\pi r^{2} = Ir^{2} / R^{2}$.于是上式可写为

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 参见本书下册第十四章第14-7节.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 在表 7-2 中,我们将看到铜(抗磁质)、铝(顺磁质)这类金属导体,它们的磁化率是很小的.在一般情况下,顺磁质和抗磁质因磁化所产生的附加磁场,与电流的磁场相比较是很弱的,因此非铁磁导体的磁化效应常可略去不计.参见本章第 7-9 节关于表 7-2 的说明.</span></small>

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = B \cdot 2 \pi r = \mu_ {0} \frac {I r ^ {2}}{R ^ {2}}
$$

得

$$
B = \frac {\mu_ {0} I r}{2 \pi R ^ {2}} \quad (r <   R)
$$

由上述结果可得图 7-27(b) 所示的图线, 它给出了 B 的值随 r 变化的情形.

![](images/page_300_image_6.webp)

<details>
<summary>text_image</summary>

B
P
r
O
R
</details>

(a)

![](images/page_300_chart_8.webp)

<details>
<summary>line</summary>

| r | B |
| --- | --- |
| 0 | 0 |
| R | \(\mu_{0}I/(2\pi R)\) |
</details>

(b)

图7-27

## 7-7 带电粒子在电场和磁场中的运动

前面介绍了电流激发磁场的毕奥-萨伐尔定律,以及磁场的两个基本定理:磁场的高斯定理和安培环路定理.这一节将在介绍运动电荷在电场和磁场中受力作用的基础上,分别讨论带电粒子在磁场中运动以及带电粒子在电场和磁场中运动的一些例子.通过这些例子,我们可以了解电磁学的一些基本原理在科学技术中的应用.

## 一、带电粒子在电场和磁场中所受的力

从电场的讨论中,我们知道若电场中点 P 的电场强度为 E,则处于该点的电荷为 +q 的带电粒子所受的电场力为

$$
F _ {\mathrm{e}} = q E
$$

此外,从式(7-11)知道,若点 P 处的磁感强度为 B,且电荷为+q 的带电粒子以速度 v 通过点 P,如图 7-28 所示,则作用在带电粒子上的磁场力为

$$
\boldsymbol {F} _ {\mathrm{m}} = q \boldsymbol {v} \times \boldsymbol {B} \tag {7-20}
$$

式中 $F_{\mathrm{m}}$ 叫做洛伦兹力. 洛伦兹力 $F_{\mathrm{m}}$ 的方向垂直于运动电荷的速度 $\pmb{v}$ 和磁感强度 $\pmb{B}$ 所组成的平面, 且符合右手螺旋定则: 即以右手四指由 $\pmb{v}$ 经小于 $180^{\circ}$ 的角弯向 $\pmb{B}$, 此时, 拇指的指向就是正电荷所受洛伦兹力的方向. 由式(7-20)还可以看出, 当电荷为 $+q$ 时, $F_{\mathrm{m}}$ 的方向与 $\pmb{v} \times \pmb{B}$ 的方向相同; 当电荷为 $-q$ 时, $F_{\mathrm{m}}$ 的方向则与 $\pmb{v} \times \pmb{B}$ 的方向相反.

![](images/page_301_image_2.webp)

图 7-28 洛伦兹力

在普遍的情况下,带电粒子若既在电场又在磁场中运动时,则作用在带电粒子上的力应为电场力 qE 和洛伦兹力①  $qv \times B$  之和,即

$$
\boldsymbol {F} = q \boldsymbol {E} + q \boldsymbol {v} \times \boldsymbol {B} \tag {7-21}
$$

## 二、带电粒子在磁场中运动举例

## 1. 回旋半径和回旋频率

设电荷为 $+q$ 、质量为 $m$ 的带电粒子，以初速度 $\pmb{v}_0$ 进入磁感强度为 $\pmb{B}$ 的均匀

磁场中, 且 $v_{0}$ 与 $\pmb{B}$ 垂直, 如图7-29所示②. 若略去重力作用, 则作用在带电粒子上的力仅为洛伦兹力 $\pmb{F}$, 其值为 $F = qv_{0}B$, 而 $\pmb{F}$ 的方向垂直于 $v_{0}$ 与 $\pmb{B}$ 所构成的平面. 所以, 带电粒子进入磁场后将以速率 $v_{0}$ 作匀速圆周运动. 根据牛顿第二定律容易求得

$$
R = \frac {m v _ {0}}{q B} \tag {7-22}
$$

式中 R 称为回旋半径, 它与带电粒子速度  $v_{0}$  的值成正比, 与磁感强度 B 的值成反比.

粒子运行一周所需要的时间叫做回旋周期，

![](images/page_301_image_14.webp)

<details>
<summary>text_image</summary>

+q
v₀
F
R
F
F
+q
v₀
B
</details>

图7-29 带电粒子的 $v_{0}$ 与 $B$ 垂直时的运动

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 一般也称 $F = qE + qv \times B$ 为洛伦兹力，而将最早由洛伦兹提出的 $F_{\mathrm{m}} = qv \times B$ 称为磁场力。本书仍称 $qv \times B$ 为洛伦兹力。</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 为在图上表示 B 的方向, 符号“×”表示 B 的方向垂直纸面向里; 符号“·”表示 B 的方向垂直纸面向外. 其他矢量也可这样表示.</span></small>

用符号 T 表示, 即

$$
T = \frac {2 \pi R}{v _ {0}} = \frac {2 \pi m}{q B} \tag {7-23a}
$$

单位时间内粒子所运行的圈数叫做回旋频率,用符号f表示,即

$$
f = \frac {1}{T} = \frac {q B}{2 \pi m} \tag {7-23b}
$$

应当指出,以上种种结论只适用于带电粒子速度远小于光速的非相对论情形.如带电粒子的速度接近于光速,上述公式虽然仍可沿用,但粒子的质量 m 不再为常量,而是随速度趋于光速而增加的,因而回旋周期将变长,回旋频率将减小.考虑到这种情况,人们便研制了同步回旋加速器等.

## 2. 磁聚焦

前面讨论了带电粒子的初速度  $v_{0}$  与磁感强度 B 垂直时带电粒子作圆周运动的情形, 下面讨论  $v_{0}$  与 B 之间有任意夹角时带电粒子的运动规律. 如图7-30

所示,设均匀磁场中的磁感强度 B 的方向沿 z 轴正向,带电粒子的初速度  $v_{0}$  与 B 之间的夹角为  $\theta$ .于是,可将初速度  $v_{0}$  分解为:平行于 B 的纵向分矢量  $v_{//}$  和垂直于 B 的横向分矢量  $v_{\perp}$ .它们的值分别为  $v_{//}=v_{0}\cos\theta$  和  $v_{\perp}=v_{0}\sin\theta$ .我们已经清楚,速度的横向分矢量  $v_{\perp}$  在磁场作用下将使粒子在垂直于 B 的平面内作匀速圆周运

![](images/page_302_image_10.webp)

<details>
<summary>text_image</summary>

v⊥
v0
θ
O
v∥
B
R
z
d
d
</details>

图 7-30 带电粒子在均匀磁场中的螺旋运动

动;而速度的纵向分矢量 $v_{//}$ 则不受磁场的影响,使粒子沿z轴作匀速直线运动.带电粒子同时参与这两个运动的结果是,它将沿螺旋线向前运动.显然,螺旋线的半径为

$$
R = \frac {m v _ {\perp}}{q B}
$$

回旋周期为

$$
T = \frac {2 \pi R}{v _ {\perp}} = \frac {2 \pi m}{q B}
$$

而且,若把带电粒子回旋一周所前进的距离叫做螺距,则其值为

$$
d = v _ {/ /} T = \frac {2 \pi m v _ {/ /}}{q B}
$$

上式表明,螺距 d 与  $v_{\perp}$  无关,只与  $v_{\parallel}$  成正比.

利用上述结果可实现磁聚焦.如图7-31所示,在均匀磁场中某点A发射一

束初速度相差不大的带电粒子, 它们的  $v_{0}$  与 B 之间的夹角  $\theta$  不尽相同, 但都很小, 于是这些粒子的横向速度  $v_{\perp}$  略有差异, 而纵向速度  $v_{//}$  却近似相等. 这样这些带电粒子沿半径不同的螺旋线运动, 但它们的螺距却是近似相等的, 即经距离 d 后都相交于屏上同一点 P. 这个现象

![](images/page_303_image_4.webp)

<details>
<summary>text_image</summary>

A
0
P
d
</details>

图 7-31 磁聚焦的原理

与光束通过光学透镜聚焦的现象很相似,故称为磁聚焦现象.磁聚焦在电子光学中有着广泛的应用.

## 3. 磁镜简介与范艾仑辐射带

两个相距一段距离的同轴线圈①通电后,可产生如图7-32所示两端强、中间弱的非均匀磁场.从图中可以看出,带电粒子在点 $P_{1}$ 和点 $P_{2}$ 所受的磁场力总有指向磁场较弱方向的分力,因此,粒子在磁场的作用下绕磁感线旋转并往复运动,就好像光被镜面反射一样.这就是磁镜简介.②

![](images/page_303_image_9.webp)

<details>
<summary>text_image</summary>

P₁
+q
v
B
F
v
B
F
P₂
v
B
</details>

图 7-32 磁镜简介示意图

如图 7-33 所示, 地磁场捕获的能量高达几兆电子伏( $10^{6}$ eV)的电子和几百兆电子伏( $11^{8}$ eV)的质子绕磁感线在南北两极之间来回运动. 这些电子通常在地磁场的外侧区域运动, 而质子则被限制在内侧区域运动. 这些高能粒子存在的区域叫做范艾仑(J. A. Van Allen)辐射带. 如果这些粒子在两极附近进入地球的大气层, 就会使空气分子电离发光, 这就是美丽神秘的极光.

范艾仑辐射带对航天器的影响很大.例如,哈勃太空望远镜飞经辐射带时,往往要关闭望远镜的窗口,以避免因辐射可能导致的仪器损坏.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 也叫亥姆霍兹线圈,参见本章习题7-14.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 参见本书下册第十四章第14-7节.</span></small>

![](images/page_304_image_2.webp)

<details>
<summary>text_image</summary>

B
质子
地球
电子
</details>

图 7-33 范艾仑辐射带

## 4. 电子的反粒子 电子偶

在高能粒子物理中,常用带电粒子在云室中的径迹来观察和区分粒子的

性质. 图 7-34 是几个带电粒子在云室中的径迹, 云室处于强磁场中, 磁感强度 B 的方向垂直于纸平面向里. 从图中可以看出, 其中一个是电荷  $+q_{1}$  的径迹, 另一个是电荷  $-q_{2}$  的径迹. 从图中我们还可以看出, 它们的轨道半径是逐渐减小的, 这是带电粒子在运动过程中与云室内的气体分子不断发生碰撞, 致使其速率逐渐减小的缘故.

![](images/page_304_image_7.webp)

<details>
<summary>text_image</summary>

-q₂
+q₁
B
</details>

图 7-34 带电粒子在云室中的径迹

电子是 J.J. 汤姆孙于 1897 年发现的, 其荷质比 $(-e/m)$ 也是 J.J. 汤姆孙测出的. 但电子是否有反粒子呢? 即是否存在质量和电荷量均与电子相同, 只是所带电荷符号与电子相反的粒子 $(+e)$ 呢? 1930 年前, 人们还从来没有提出过这种近乎异想天开的疑问. 狄拉克于 1928 年首先从理论上预言了自然界存在电子的反粒子①——正电子. 接着, 1932 年美国物理学家安德森 (C.D. Anderson, 1905—1991) 在分析宇宙射线穿过云室中的铅板后所产生的带电粒子径迹的照片时, 发现了正电子, 并因此于 1936 年获得诺贝尔物理学奖. 这样, 狄拉克关于正电子的预言就被实验所证实了. 从此, 由狄拉克开创的反粒子、反物质的研究蓬勃发展, 其意义十分深远. 图 7-35 是显示正电子存在的云室照片及其摹描图. 云室处于垂直纸平面的强磁场中, 图下部的水平细带为铅板,宇宙线中的  $\gamma$  射线(即  $\gamma$  光子)从铅板下部射入.从图中可以看到在铅板上方有三对人字形的径迹;仔细分析这些径迹可以看到,每对径迹都是对称的,分别偏向相反方向,而且每对径迹是由质量相等、电荷相等但电荷符号相反的两个带电粒子形成的,其中一个为电子,另一个为正电子.理论和实验都表明,正电子总是伴随着电子一起出现,犹如成双成对的配偶,故称为电子-正电子偶,简称电子偶(或电子对).

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 目前除发现电子具有反粒子外，还发现了反质子、反中子、反介子、反超子等，并且已能从加速器中得到由反粒子组成的反氘核、反氦核、反氢原子等.</span></small>

![](images/page_305_image_3.webp)

<details>
<summary>natural_image</summary>

Microscopic view of a textured surface with horizontal striations and scattered bright spots (no text or symbols)
</details>

(a)

![](images/page_305_image_5.webp)

<details>
<summary>text_image</summary>

正电子
电子
⊗B
云室
铅板
</details>

(b)

图 7-35 电子偶

还应当指出,电子偶不仅可以由  $\gamma$  光

子与核或能量很高的带电粒子相撞,以及其他正反粒子湮没等多种方式来产生,而且电子与正电子相撞还会产生一对光子或其他正反粒子,此时电子偶就不存在了,这叫做电子偶的湮没.而对所有上述各种过程的观测,都需要利用带电粒子在磁场中的运动规律.

## 三、带电粒子在电场和磁场中运动举例

## 1. 质谱仪

质谱仪是用物理方法分析同位素的仪器,是由英国实验化学家和物理学家阿斯顿(F.W.Aston,1877—1945)在1919年创制的.当年用它发现了氯和汞的同位素,以后几年内又发现了许多种同位素,特别是一些非放射性的同位素.为此,阿斯顿于1922年获诺贝尔化学奖.阿斯顿仅拥有学士学位,他的成才主要得力于在长期的实验室平凡工作中力求进取的精神和毅力.

图 7-36 是一种质谱仪的示意图.从离子源(图中未画出)产生的正离子,以速度 v 经过狭缝  $S_{1}$  和  $S_{2}$  之后,进入速度选择器.设速度选择器中  $P_{1}$ 、 $P_{2}$  之间的均匀电场的电场强度为 E,而垂直纸面向外的均匀磁场的磁感强度为 B.正离子同时受到电场力和磁场力的作用,当电荷为 +q 的正离子的速度满足 v=E/B 时,它们就能径直穿过  $P_{1}$ 、 $P_{2}$  而从狭缝  $S_{3}$  射出.

正离子由  $S_{3}$  射出后, 进入另一个磁感强度为  $B'$  的匀强磁场区域, 磁场的方向也是垂直纸面向外的, 但在此区域中没有电场. 这时正离子在磁场力作用下, 将以半径 R 作匀速圆周运动. 若离子的质量为 m, 则有

$$
q v B ^ {\prime} = m \frac {v ^ {2}}{R}
$$

所以

$$
m = \frac {q B ^ {\prime} R}{v}
$$

由于  $B'$  和离子的速度 v 是已知的, 且假定每个离子的电荷都是相等的, 因此从上式可以看出, 离子的质量和它的轨道半径成正比.

如果这些离子中有不同质量的同位素,它们的轨道半径就不一样,将分别射到照相底片上不同的位置,形成若干线状谱的细条纹,每一条纹相当于一定质量的离子.从条纹的位置可以推算出轨道半径 R,从而算出它们相应的质量,所以这种仪器叫做质谱仪.图 7-37 表示锗的质谱,条纹表示质量数为 70,72,…的锗的同位素 $^{70}$ Ge, $^{72}$ Ge,….

![](images/page_306_image_6.webp)

<details>
<summary>text_image</summary>

速度选择器
P₁
+
-
S₁
S₂
P₂
B
S₃
照相底片
R
B'
</details>

图 7-36 质谱仪的示意图

![](images/page_306_image_8.webp)

<details>
<summary>text_image</summary>

70
72
73
74
76
</details>

图 7-37 锗的质谱

采用某种收集装置代替照相底片,就能进而得知各种同位素的相对成分.阿斯顿等人因此曾先后发现天然存在的镁(Mg)元素中,同位素 $^{24}$ Mg占78.99%, $^{25}$ Mg占10.00%, $^{26}$ Mg占11.01%.利用质谱仪既可发现新同位素及其所占百分比,又能从同位素分离中提供某一特需的同位素产品,其最大优点在于,整个过程不需其他物质参与,简捷可靠.

## 2. 回旋加速器

在研究原子核的结构时,需要有几百万、几千万甚至几十亿电子伏能量的带电粒子来轰击它们,使它们产生核反应.要使带电粒子获得这样高的能量,一种可能的途径是在电场和磁场的共同作用下,使粒子经过多次加速来达到目的.第一台回旋加速器是美国物理学家劳伦斯(E.O.Lawrence,1901—1958)于1932年研制成功的,可将质子和氘核①加速到 $1\ \mathrm{MeV}(10^{6}\ \mathrm{eV})$ 的能量.为此,劳伦斯于1939年获得诺贝尔物理学奖.下面简述回旋加速器的工作原理.

图 7-38 是回旋加速器原理图, 它的主要部分是作为电极的两个金属半圆形真空盒 $\mathrm{D}_1$ 和 $\mathrm{D}_2$ ，它们放在高真空的容器内.然后将它们放在电磁铁所产生的强大均匀磁场 $B$ 中，磁场方向与半圆形盒 $\mathrm{D}_1$ 和 $\mathrm{D}_2$ 的平面垂直.当两电极间加有高频交变电压时，两电极缝隙之间就存在高频交变电场 $E$ ，致使极缝间电场的方向在相等的时间间隔 $t$ 内迅速地交替改变.如果有一带正电荷 $q$ 的粒子，从极缝间的粒子源

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 氘核(deuteron)是重氢的原子核( $^{2}_{1}$ H)，它含有结合紧密的质子和中子各一个.</span></small>

![](images/page_307_image_3.webp)

<details>
<summary>natural_image</summary>

Black-and-white photo of a submarine with visible hull and support structures (no text or symbols)
</details>

1932 年劳伦斯研制的第一台回旋加速器的 D 形室

![](images/page_307_image_5.webp)

<details>
<summary>text_image</summary>

N
D₂
O
D₁
F
B
S
</details>

图 7-38 回旋加速器原理图

O 中释放出来,那么,这个粒子在电场力的作用下,被加速而进入半圆形盒  $D_{1}$ .设这时粒子的速率已达  $v_{1}$ ,由于盒内无电场,且磁场的方向垂直于粒子的运动方向,因此粒子在  $D_{1}$  内作匀速圆周运动.经时间 t 后,粒子恰好到达缝隙,这时交变电压也将改变符号,即极缝间的电场正好也改变了方向,所以粒子又会在电场力的作用下加速进入半圆形盒  $D_{2}$ ,粒子的速率由  $v_{1}$  增加至  $v_{2}$ ,在  $D_{2}$  内的轨道半径也相应地增大.由式(7-23b)已知粒子的回旋频率为

$$
f = \frac {q B}{2 \pi m}
$$

式中 $m$ 为粒子的质量. 上式表明, 粒子回旋频率与圆轨道半径无关, 与粒子速率无关. 这样, 带正电的粒子在交变电场和均匀磁场的作用下, 多次累积式地被加速而沿着螺旋形的平面轨道运动, 直到粒子能量足够高时到达半圆形电极的边缘, 通过铝箔覆盖着的小窗 F 被引出加速器. 高能粒子在科学技术中有广泛的应用领域, 如核工业、农业、医学、考古学等.

当粒子到达半圆形盒的边缘时,粒子的轨道半径即为盒的半径  $R_{0}$ , 此时粒子的速率为(式 7-22)

$$
v = \frac{qBR_0}{m}
$$

粒子的动能为

$$
E _ {\mathrm{k}} = \frac {1}{2} m v ^ {2} = \frac {q ^ {2} B ^ {2} R _ {0} ^ {2}}{2 m}
$$

从上式可以看出,某一带电粒子在回旋加速器中所获得的动能,与电极半径的二次方成正比,与磁感强度 B 的二次方成正比.可见,要使粒子的能量更高,就得建造巨型的强大的电磁铁,而这显然会受到技术上、经济上的制约.

在本节讲述回旋频率时曾指出,当粒子的速率增加到与光速相近时,其质量要随速率的增加而增大.由狭义相对论可知,粒子的质量 m 与速率之间的关系为  $m = m_{0} / \sqrt{1 - (v/c)^{2}}$ , 其中  $m_{0}$  为粒子的静质量.因此,在回旋加速器中粒子的回旋频率应为

$$
f = \frac {q B}{2 \pi m _ {0}} \sqrt {1 - \left(\frac {v}{c}\right) ^ {2}}
$$

![](images/page_308_image_5.webp)

<details>
<summary>natural_image</summary>

Industrial machinery setup with large cylindrical components and control panels (no visible text or symbols)
</details>

我国于 1994 年建成的第一台强流质子加速器, 可产生数十种中短寿命的放射性同位素

由上式可见,随着粒子速率的增加,其回旋频率要减小,粒子在半圆形盒中的运动周期 T 就要变长,不能与交变电压的周期相一致.也就是说,这时加速器已不能继续使粒子加速了.因此,欲使粒子达到被加速的目的,必须适时地改变交变电压的频率(或周期)使之与粒子速率的变化始终保持相适应的同步状态,以得到稳定加速.这种加

速器就称为同步回旋加速器.最早,同步回旋加速器是于1944—1945年由美国核物理学家麦克米伦①(E.M.Macmillan,1907—1991)提出的.欧洲核子研究组织(CERN)已投入运行的质子同步回旋加速器可将质子加速到600 MeV.现在CERN的粒子对撞机可将粒子加速到100 GeV以上.2012年,CERN的大型强子对撞机通过实验发现了希格斯玻色子,

![](images/page_308_image_9.webp)

<details>
<summary>natural_image</summary>

Historical black-and-white photo of a person standing beside large mechanical components (no visible text or symbols)
</details>

CERN 的 600 MeV 同步回旋加速器

希格斯玻色子亦称上帝粒子,其能量为 125\~126 GeV.预言该粒子存在的两位物理学家弗朗索瓦·恩格勃和彼得·希格斯因此获得了 2013 年的诺贝尔物理学奖.加速器的用途十分广泛,有的可产生高能激光源;有的可模拟宇宙的起源;大量的低能量的电子加速器在人们的日常生活中的应用更是非常广泛,如农业中的育种、工业中的探伤,以及医学中的检测和治疗等.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 麦克米伦于 1940 年发现第一个超铀元素——镎,他与之后对超铀元素发现有重大贡献的西博格 (G.T.Seaborg,1912—1999) 共获 1951 年的诺贝尔化学奖.</span></small>

![](images/page_309_image_2.webp)

<details>
<summary>natural_image</summary>

Aerial black-and-white photo of a large industrial facility or terminal area surrounded by dense urban buildings (no visible text or symbols)
</details>

大型强子对撞机位于法瑞边境上地下深100米的环形隧道中，隧道总长17英里

![](images/page_309_image_4.webp)

<details>
<summary>natural_image</summary>

Interior view of a large industrial facility with symmetrical structural elements and no visible text or symbols
</details>

大型强子对撞机内部

## 3. 霍耳效应

前面我们讨论了带电粒子在空间电场和磁场中运动时受力的情况.那么,在具有载流子的导体或半导体中,若同时存在电场和磁场,情况将会怎样呢?

如图 7-39 所示, 把一块宽为 b、厚为 d 的导电板放在磁感强度为 B 的磁场中, 并在导电板中通以纵向电流 I, 此时在板的横向两侧面 A、A' 之间就呈现出一定的电势差  $U_{H}$ . 这一现象称为霍耳效应①, 所产生的电势差  $U_{H}$  称为霍耳电压. 实验表明, 霍耳电压的值为

$$
U _ {\mathrm{H}} = K \frac {I B}{d} \tag {7-24}
$$

式中 K 称为霍耳系数. 如果撤去磁场, 或者撤去电流, 霍耳电压也就随之消失.

![](images/page_309_image_11.webp)

<details>
<summary>text_image</summary>

B
+
+
+
+
+
+
d
b
I
v_d
F_m
q
F_e
I
U_H
A'
A
</details>

图 7-39 霍耳效应示意图

现在可用洛伦兹力来解释霍耳效应.在图7-39中,设导体板中的载流子为正电荷q,其漂移速度为 $v_{d}$ .于是载流子在磁场中要受洛伦兹力 $F_{m}$ 的作用,其值为 $F_{m}=qv_{d}B$ .在洛伦兹力的作用下,导体板内的载流子将向板的A端移动,从而使 $A、A'$ 两侧面上分别有正、负电荷的积累.这样,便在 $A、A'$ 之间建立起电场强度为 $\pmb{E}$ 的电场, 于是, 载流子就要受到一个与洛伦兹力方向相反的电场力 $F_{\mathrm{e}}$. 随着 $A, A'$ 上电荷的积累, $F_{\mathrm{e}}$ 也不断增大. 当电场力增大到正好等于洛伦兹力时, 就达到了动平衡. 这时导体板两侧面 $A, A'$ 之间的横向电场称为霍耳电场 $E_{\mathrm{H}}$, 它与霍耳电压 $U_{\mathrm{H}}$ 之间的关系为

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 霍耳效应是霍耳(E.H.Hall,1855—1938)于1879年发现的.值得注意的是,当时电子尚未被发现.他当时是美国约翰·霍普金斯大学著名教授罗兰(H.A.Rowland,1848—1901)的研究生.在此前,罗兰曾做了带电旋转盘的磁效应实验,第一次揭示了运动电荷也能激发磁场.</span></small>

$$
E _ {\mathrm{H}} = \frac {U _ {\mathrm{H}}}{b}
$$

由于动平衡时电场力与洛伦兹力相等,有

$$
q E _ {\mathrm{H}} = q v _ {\mathrm{d}} B
$$

于是 $\frac{U_{\mathrm{H}}}{b} = v_{\mathrm{d}}B$ (7-25a)

上式给出了霍耳电压  $U_{H}$  、磁感强度 B 以及载流子漂移速度  $v_{d}$  之间的关系. 考虑到  $v_{d}$  与电流 I 的关系即式(7-4)，有

$$
I = q n v _ {\mathrm{d}} S = q n v _ {\mathrm{d}} b d
$$

于是可将式(7-25a)改写,霍耳电压为

$$
U _ {\mathrm{H}} = \frac {I B}{n q d} \tag {7-25b}
$$

对于一定的材料,载流子数密度 n 和电荷 q 都是一定的.上式与式(7-24)相比较可得,霍耳系数为

$$
K = \frac {1}{n q} \tag {7-26}
$$

可见 K 与载流子数密度 n 成反比.

以上我们讨论了载流子带正电的情况,所得霍耳电压和霍耳系数亦是正的.如果载流子带负电,则产生的霍耳电压和霍耳系数便是负的.所以从霍耳电压的正负,可以判断载流子带的是正电还是负电.

在金属导体中,由于自由电子的数密度很大,因此金属导体的霍耳系数很小,相应的霍耳电压也就很弱.在半导体 $^{①}$ 中,载流子数密度要低得多,因而半导体的霍耳系数比金属导体大得多,所以半导体能产生很强的霍耳效应.

利用霍耳效应制成的霍耳元件,作为一种特殊的半导体器件,在生产和科研中得到了广泛的应用,如判别材料的导电类型、确定载流子数密度与温度的关系、测量温度、测量磁场、测量电流等.磁流体发电的原理也是依赖于霍耳效应的②.

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 在半导体中,载流子是带正电的空穴和带负电的电子.有关半导体的载流子可参见本书下册第十五章.</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 参阅马文蔚等主编《物理学原理在工程技术中的应用》(第四版)之“磁流体发电”.</span></small>

运动自行车车轮的转速测量原理.运动自行车的车轮辐条上常装有一磁铁,随车轮一同转动,车轮每转动一圈,磁铁就会在经过固定在车轮侧面的霍耳元件附近时引起一个霍耳电压脉冲.通过记录脉冲频率就可知道自行车轮的转速,进而转换成车速和已运动的距离,显示在车龙头上的电子显示器中.其他许多转动机械的转速也可利用与此相似的方法进行测量.

![](images/page_311_image_3.webp)

<details>
<summary>natural_image</summary>

Close-up of a handheld device with a digital display and circular inset showing a mechanical component (no visible text or symbols)
</details>

运动自行车的转速测量

量子霍耳效应

由式(7-25b)，令 $R_{H}=\frac{U_{H}}{I}$ ，则有

$$
R _ {\mathrm{H}} = \frac {U _ {\mathrm{H}}}{I} = \frac {B}{n q d}
$$

显然， $R_{H}$  具有电阻的量纲，故亦称为霍耳电阻。从上式可见，在给定电流 I 和导体厚度 d 的情况下，霍耳电阻随磁感强度 B 的增加而线性地增加。然而，1980 年德国物理学家克利青（Klaus von Klitzing, 1943—），在研究 1.5 K 低温和强磁场下半导体的霍耳效应时，发现霍耳电压  $U_{H}$  与 B 的关系如图 7-40 所示。从图中可以看出， $U_{H}$  与 B 之间的关系不再是线性的，而是量子化的。按照霍耳效应的量子理论，霍耳电阻  $R_{H}$  应为

![](images/page_311_image_9.webp)

<details>
<summary>natural_image</summary>

Two men in formal attire exchanging a trophy (no visible text or symbols)
</details>

克利青和薛其坤

![](images/page_311_chart_11.webp)

<details>
<summary>line</summary>

| B/T | U_H/mV (n=2) | U_H/mV (n=3) | U_H/mV (n=4) |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0 |
| ~1.5 | — | — | ~60 |
| ~3.5 | — | — | ~110 |
| ~5.5 | — | ~180 | — |
| ~7.5 | — | ~230 | — |
| ~9.5 | ~340 | — | — |
| ~13.5 | ~360 | — | — |
</details>

图 7-40 在 1.39 K 的低温和强磁场下，
霍耳电压是量子化的

$$
R _ {\mathrm{H}} = \frac {h}{n e ^ {2}} \quad (  n = 1  , 2  , 3  , \dots  )
$$

式中 h 为普朗克常量, e 为元电荷, 它们的值可以从物理常量表中查得. 所以霍耳电阻为

$$
R _ {\mathrm{H}} = \frac {2 5 8 1 2 . 8 0 6}{n} \Omega
$$

当 $n = 1$ 时，霍耳电阻为25812.806 $\Omega$ .由于量子霍耳电阻可以精确地测定，因此1990年人们把由量子霍耳效应所确定的电阻 25 812.806 Ω 作为标准电阻. 克利青因发现量子霍耳效应，于 1985 年获得诺贝尔物理学奖.

## 分数量子霍耳效应

1982年,美籍华人物理学家崔琦(1939—)和德国物理学家施特默(H.L.Störmer 1949—)在研究超低温和强磁场环境下的量子霍耳效应时,在温度低到0.16 K、磁感强度相当于地球磁感强度的100万倍的超低温和超强磁场的极限情况下,发现了分数量子霍耳效应(n为分数).美国物理学家劳克林(R.B.Laughlin 1950—)于1983年对崔琦和施特默的实验作了理论分析,并提出分数量子霍耳效应的理论.他们三位由于对量子物理学的贡献,共同获得1998年的诺贝尔物理学奖.

![](images/page_312_image_5.webp)

<details>
<summary>natural_image</summary>

Portrait of a man wearing glasses and a suit, hand near chin (no visible text or symbols)
</details>

崔琦

## 量子反常霍耳效应的实验发现

霍耳效应通常都是通过加外磁场实现的.2010年前后,有物理学家从理论上预言了一种内部绝缘、表面导电的材料,如果在其中掺入磁性原子,可以无须外加强磁场,就能产生量子霍耳效应,此即量子反常霍耳效应.中科院院士薛其坤带领的团队经过多年努力,成功地在生长的磁性薄膜中测量到了量子反常霍耳效应.由于这一发现具有很高的理论意义和潜在的应用价值,他们的团队获得了2018年度国家自然科学一等奖.

![](images/page_312_image_9.webp)

文档:崔琦

## 7-8 载流导线在磁场中所受的力

## 一、安培力

如图 7-41(a) 所示, 在平行纸面向下的均匀磁场中有一电流元 Idl, 它与磁感强度 B 之间的夹角为  $\varphi$ . 设电流元中自由电子的漂移速度均为  $v_{d}$ , 且  $v_{d}$  与 B 之间的夹角为  $\theta$ , 而  $\theta = \pi - \varphi$ .

根据洛伦兹力公式(7-20)，电流元中的一个自由电子所受的洛伦兹力的大小为 $F = ev_{\mathrm{d}}B\sin \theta$，因为电子带负电，所以此力的方向垂直纸面向里。如果电流元的截面积为 $S$，自由电子的数密度为 $n$，那么，电流元中的自由电子数为 $nS\mathrm{d}l$。这样，电流元所受的力等于电流元中 $nS\mathrm{d}l$ 个电子所受的洛伦兹力的总和。因为作用在每个电子上的力的大小、方向都相同，所以磁场作用在电流元上的力为

$$
\mathrm{d} F = n S \mathrm{d} l e v _ {\mathrm{d}} B \sin \theta
$$

即 $\mathrm{d}F = nev_{\mathrm{d}}S\mathrm{d}lB\sin \theta$

![](images/page_313_image_2.webp)

<details>
<summary>text_image</summary>

I
v_d
θ
φ
Idl
S
B
dl
</details>

(a)

![](images/page_313_image_4.webp)

<details>
<summary>text_image</summary>

Idl
φ
B
dF
</details>

![](images/page_313_image_5.webp)

<details>
<summary>text_image</summary>

dF
Idl
B
</details>

(b)

图 7-41 磁场对电场元的作用力

从式(7-4)已知,通过导线的电流为  $I=nev_{d}S$ , 所以上式可写成

$$
\mathrm{d} F = I \mathrm{d} l B \sin \theta
$$

由于  $\sin\theta=\sin\varphi$  , 故上式亦可写成

$$
\mathrm{d} F = I \mathrm{d} l B \sin \varphi \tag {7-27a}
$$

上式表明:磁场对电流元 Idl 作用的力,在数值上等于电流元的大小、电流元所在处的磁感强度大小以及电流元 Idl 和磁感强度 B 之间的夹角  $\varphi$  的正弦之乘积,这个规律叫做安培定律.磁场对电流元作用的力,通常叫安培力.安培力的方向可以这样判定:即右手四指由 Idl 经小于  $180^{\circ}$  的角弯向 B,这时大拇指的指向就是安培力的方向[图 7-41(b)].

若用矢量式表示安培定律,则有

$$
\mathrm{d} F = I \mathrm{d} l \times B \tag {7-27b}
$$

显然,安培力 dF 垂直于 Idl 和 B 所组成的平面,且 dF 的方向与矢积  $Idl \times B$  的方向一致.

有限长载流导线所受的安培力,等于各电流元所受安培力的矢量叠加,即

$$
F = \int_ {l} \mathrm{d} F = \int_ {l} I \mathrm{d} l \times B \tag {7-28}
$$

上式说明,安培力是作用在整个载流导线上,而不是集中作用于一点上的.

## 例1

如图 7-42 所示,一个通有电流的闭合回路放在磁感强度为 B 的均匀磁场中,回路的平面与磁感强度 B 垂直.此回路由直导线 AB 和半径为 r 的圆弧导线 BCA 组成.若回路的电流为 I,其流向为顺时针方向,问磁场作用于整个回路的力为多少?

解 整个回路所受的力为导线 $AB$ 和 $BCA$ 所受力之矢量和.由式(7-28)可知,作用在直导线 $AB$ 上的力 $F_{1}$ 的大小为

$$
F _ {1} = B I \mid A B \mid
$$

$F_{1}$  的方向与 Oy 轴的正向相反, 竖直向下.

在圆弧导线 BCA 上取一线元 dl. 由式(7-27b) 可知作用在此线元上的力为  $dF_{2}$ ，即

$$
\mathrm{d} F _ {2} = I \mathrm{d} l \times B
$$

$dF_{2}$  的方向为矢积  $dl \times B$  的方向（如图所示）， $dF_{2}$  的大小为

$$
\mathrm{d} F _ {2} = B I \mathrm{d} l
$$

![](images/page_314_image_8.webp)

<details>
<summary>text_image</summary>

dF₂
dI
C
I
B
dθ
I
A
θ₀
θ
O
θ₀
x
y
</details>

图7-42

考虑到圆弧导线 BCA 上各线元所受的力均在 xy 平面内, 故可将 BCA 上各线元所受的力分解成水平和竖直两个分量  $dF_{2x}$  和  $dF_{2y}$ .

从对称性可知,圆弧上所有线元沿 Ox 轴方向受力的总和为零,即  $F_{2x} = \int dF_{2x} = 0$ ,而沿 Oy 轴方向的所有分力均竖直向上.于是圆弧上所有线元的合力  $F_{2}$  的大小为

$$
F _ {2} = F _ {2 y} = \int \mathrm{d} F _ {2 y} = \int \mathrm{d} F _ {2} \sin \theta = \int B I \mathrm{d} l \sin \theta
$$

式中 $\theta$ 为 $\mathrm{d}F_{2}$ 与 $Ox$ 轴间的夹角.从图中可以看出 $\mathrm{d}l = r\mathrm{d}\theta$ ，此处 $r$ 为圆弧的半径.于是上式可写成

$$
F _ {2} = B I r \int \sin \theta \mathrm{d} \theta
$$

从图中还可以看出，$\theta$ 的上、下限是:在弧的一端点 $B$ 处 $\theta = \theta_0$，在弧的另一端点 $A$ 处 $\theta = \pi - \theta_0$。上式的积分为

$$
\begin{array}{l} F _ {2} = B I r \int_ {\theta_ {0}} ^ {\pi - \theta_ {0}} \sin \theta \mathrm{d} \theta \\ = B I r \left[ \cos \theta_ {0} - \cos \left(\pi - \theta_ {0}\right) \right] \\ = B I (2 r \cos \theta_ {0}) \\ \end{array}
$$

式中 $2r\cos \theta_0 = |AB|$，于是上式为

$$
F _ {2} = B I \mid A B \mid
$$

$F_{2}$  的方向沿 Oy 轴正向.

从上述计算结果可以看出,载流直导线 $AB$ 与载流圆弧导线 $BCA$ 在磁场中所受的力 $\pmb{F}_{1}$ 和 $\pmb{F}_{2}$ 大小相等,方向相反,即 $\pmb{F}_{2} = -\pmb{F}_{1}$. 这样,图7-42所示的闭合回路所受的磁场力,即 $\pmb{F}_{1}$ 与 $\pmb{F}_{2}$ 之和为零.这表明,在均匀磁场中,当载流导线闭合回路的平面与磁感强度垂直时,此闭合回路的整体所受磁场力为零(注意此时回路上每一部分都受磁场力作用,而使回路被绷紧了).上述结论不仅对图7-42所示的闭合回路是正确的,而且对其他形状的闭合回路也是正确的.读者可以选用一些简单几何形状的闭合回路,给出自己的验证.

![](images/page_314_image_21.webp)

文档:不规则形状的载流导线受力实例

对于任意形状的载流闭合线圈, 只要其处于均匀磁场  $B_{0}$  中, 根据安培力公式, 其所受的外磁场的作用力为

$$
F = \oint_ {l} I \mathrm{d} l \times B = I \Big (\oint_ {l} \mathrm{d} l \Big) \times B _ {0} = 0
$$

这一结果可以直接应用.

## 例2

载流导线间的磁场力①.如图7-43所示,一无限长载流直导线与一半径为R的圆电流处于同一平面内,它们的电流分别为 $I_{1}$ 和 $I_{2}$ ,直导线与圆心相距为d,且R<d.求作用在圆电流上的磁场力.

![](images/page_315_image_7.webp)

<details>
<summary>text_image</summary>

d
y
I₁
O
R
I₂
dF_y
dF_x
dF
I₂dl
dθ
θ
θ
</details>

图7-43

解 在圆电流上取如图所示的电流元  $I_{2}dl$ . 无限长载流直导线的磁场为非均匀磁场，圆电流所在处的磁感强度的方向垂直纸面向外. 由第 7-4 节例 1 的式(2)可得, 电流元  $I_{2}dl$  所在处的磁感强度的大小为

$$
B = \frac {\mu_ {0}}{2 \pi} \frac {I _ {1}}{d + R \cos \theta}
$$

所以,此电流元所受的磁场力 dF 的大小为

$$
\mathrm{d} F = B I _ {2} \mathrm{d} l = \frac {\mu_ {0} I _ {1} I _ {2}}{2 \pi} \frac {\mathrm{d} l}{d + R \cos \theta}
$$

由图中可知  $dl = R \, d\theta$ ，上式可写为

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 应当强调指出,一般所述的载流导线都认为是粗细略去不计的线电流(即导线半径 $r<<d$ ).然而在许多情况下,不仅需考虑导线的截面积,而且还需考虑截面的形状.由于截面形状而影响平行直导线间作用力的一个很有意义的实际例子,可参阅马文蔚等主编《物理学原理在工程技术中的应用》(第四版)之“电力系统中母线截面形状与安培力的关系”.</span></small>

![](images/page_315_image_15.webp)

$$
\mathrm{d} F = \frac {\mu_ {0} I _ {1} I _ {2}}{2 \pi} \frac {R \mathrm{d} \theta}{d + R \cos \theta}
$$

则 $\mathrm{d}F$ 沿 $Ox$ 轴和 $Oy$ 轴的分量大小分别为

$$
\mathrm{d} F _ {x} = \mathrm{d} F \cos \theta = \frac {\mu_ {0} I _ {1} I _ {2} R}{2 \pi} \frac {\cos \theta \mathrm{d} \theta}{d + R \cos \theta}
$$

和

$$
\mathrm{d} F _ {y} = \mathrm{d} F \sin \theta = \frac {\mu_ {0} I _ {1} I _ {2} R}{2 \pi} \frac {\sin \theta \mathrm{d} \theta}{d + R \cos \theta}
$$

这样,圆电流所受磁场力沿 Ox 轴和 Oy 轴的分量大小分别为

$$
F _ {x} = \frac {\mu_ {0} I _ {1} I _ {2} R}{2 \pi} \int_ {0} ^ {2 \pi} \frac {\cos \theta}{d + R \cos \theta} \mathrm{d} \theta = \mu_ {0} I _ {1} I _ {2} \left(1 - \frac {d}{\sqrt {d ^ {2} - R ^ {2}}}\right)
$$

$$
F _ {r} = \frac {\mu_ {0} I _ {1} I _ {2} R}{2 \pi} \int_ {0} ^ {2 \pi} \frac {\sin \theta}{d + R \cos \theta} \mathrm{d} \theta = 0
$$

于是,圆电流所受的磁场力为

$$
F = F _ {x} = \mu_ {0} I _ {1} I _ {2} \left(1 - \frac {d}{\sqrt {d ^ {2} - R ^ {2}}}\right) i
$$

由图可知, 因为 $d > R$, 所以 $\left(1 - d / \sqrt{d^2 - R^2}\right) < 0$. 于是由上式可知, $F_x$ 的方向与 $Ox$ 轴的正向相反, 即圆电流所受的磁场力指向无限长载流直导线.

例3

![](images/page_316_image_14.webp)

电磁弹射原理①.如图7-44所示,两条平行的圆柱形导体轨道长为L,半径为R,轨道间距为 $d(L>>d)$ ,两轨道之间的棒状金属弹射体质量为m,轨道和弹射体与外电源组成回路,通以大电流I.(1)求弹射体受到的安培力;(2)如果弹射体从轨道的中部开始运动,加速的距离为L/2,那么离开轨道时的出射速度是多少?

解 轨道电流产生的磁场相当于两根半无限长载流直导线产生的磁场, 即

$$
B = \frac {\mu_ {0} I}{4 \pi} \left(\frac {1}{R + x} + \frac {1}{R + d - x}\right)
$$

弹射体受到的安培力为

$$
F = \int_ {0} ^ {d} I B \mathrm{d} x = \frac {\mu_ {0} I ^ {2}}{2 \pi} \ln \frac {R + d}{R}
$$

![](images/page_316_image_20.webp)

<details>
<summary>text_image</summary>

2R↓
I
d
I↑
v
x
O
I
</details>

图 7-44 电磁弹射原理

如果电流 I 保持不变, 弹射体从轨道的中部开始加速, 出射时的速度为 v, 则有

$$
\frac {1}{2} m v ^ {2} = F \frac {L}{2}
$$

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 参阅马文蔚等主编《物理学原理在工程技术中的应用》(第四版)之“电磁炮的基本原理”.</span></small>

弹射体离开轨道时的出射速度为

$$
v = \left(\frac {\mu_ {0} I ^ {2} L}{2 \pi m} \ln \frac {R + d}{R}\right) ^ {\frac {1}{2}}
$$

航空母舰上使用的电磁弹射系统以及电磁轨道炮都是以上述原理为基础的.当然,要使质量以吨计算的航母舰载机获得起飞所需的速度,所需的电流极大,且要由高功率的电源及其贮能装置提供,技术比较复杂,耗资也很大.但它与蒸汽弹射相比,具有装置体积较小,效率较高,可调性较强等优点,目前我国正在研制中.

![](images/page_317_image_5.webp)

<details>
<summary>natural_image</summary>

Black-and-white aerial photo of a fighter jet flying over a rocky terrain with visible deck structures (no text or symbols)
</details>

航母舰载机的电磁弹射

## 二、磁场作用于载流线圈的磁力矩

如图7-45所示，在磁感强度为 $\pmb{B}$ 的均匀磁场中，有一刚性矩形载流线圈MNOP，它的边长分别为 $l_{1}$ 和 $l_{2}$，电流为 $I$，流向为 $M \to N \to O \to P \to M$。设线圈平面的正法向单位矢量 $\pmb{e}_{\mathrm{n}}$ 的方向与磁感强度 $\pmb{B}$ 方向之间的夹角为 $\theta$，即线圈平面与 $\pmb{B}$ 之间夹角为 $\phi (\phi + \theta = \pi / 2)$，并且 $MN$ 边及 $OP$ 边均与 $\pmb{B}$ 垂直。

根据式(7-28)可以求得,磁场对导线 NO 段和 PM 段作用力的大小分别为

![](images/page_317_image_10.webp)

图 7-45 矩形载流线圈在均匀磁场中所受的磁力矩

$$
F _ {4} = B I l _ {1} \sin \phi
$$

$$
F _ {3} = B I l _ {1} \sin (\pi - \phi) = B I l _ {1} \sin \phi
$$

$F_{3}$  和  $F_{4}$  这两个力大小相等、方向相反，并且在同一直线上，所以对整个线圈来讲，它们的合力及合力矩都为零.

而导线 MN 段和 OP 段所受磁场作用力的大小则分别为

$$
F _ {1} = B I l _ {2}, \quad F _ {2} = B I l _ {2}
$$

这两个力大小相等,方向亦相反,但不在同一直线上,它们的合力虽为零,但对线圈要产生磁力矩① $M=F_{1}l_{1}\cos\phi$ .由于 $\phi=\pi/2-\theta$ ,所以 $\cos\phi=\sin\theta$ ,则有

$$
M = F _ {1} l _ {1} \sin \theta = B I l _ {2} l _ {1} \sin \theta
$$

或 $M = BIS\sin \theta$ (7-29a)

式中 $S = l_{1}l_{2}$ 为矩形线圈的面积. 大家记得, 线圈的磁矩为 $\pmb{m} = ISe_{\mathrm{n}}$. 因为角 $\theta$ 是 $\pmb{e}_{\mathrm{n}}$ 与磁感强度 $\pmb{B}$ 之间的夹角, 所以上式用矢量表示为

$$
\boldsymbol {M} = I S \boldsymbol {e} _ {\mathrm{n}} \times \boldsymbol {B} = \boldsymbol {m} \times \boldsymbol {B} \tag {7-29b}
$$

如果线圈不只一匝,而是 N 匝,那么线圈所受的磁力矩应为

$$
\boldsymbol {M} = N I S \boldsymbol {e} _ {\mathrm{n}} \times \boldsymbol {B} \tag {7-29c}
$$

下面讨论几种情况.

（1）当载流线圈的 $e_n$ 方向与磁感强度 $\pmb{B}$ 的方向相同（即 $\theta = 0^{\circ}$），亦即磁通量为正向极大时，$M = 0$，磁力矩为零。此时线圈处于平衡状态[图7-46(a)]。
(2) 当载流线圈的  $e_{n}$  方向与磁感强度 B 的方向垂直（即  $\theta=90^{\circ}$ ），亦即磁通量为零时，M=NISB，磁力矩最大 [图 7-46(b)]。

![](images/page_318_image_18.webp)

<details>
<summary>text_image</summary>

F₃
I
F₂
F₁
I
F₄
B
</details>

(a) $\theta = 0^{\circ}$

![](images/page_318_image_20.webp)

<details>
<summary>text_image</summary>

I
F₂
⊗
F₁
I
B
</details>

(b)  $\theta=90^{\circ}$

![](images/page_318_image_22.webp)

<details>
<summary>text_image</summary>

I
F₃
F₂ F₁
F₄
I
B
</details>

(c)  $\theta=180^{\circ}$

图 7-46 载流线圈的  $e_{n}$  方向与磁场方向成不同角度时的磁力矩

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 大小相等,方向相反,但作用线不在同一直线上的两个力称为力偶.力偶对任意两个互相平行的转轴的力矩都相等.</span></small>

(3) 当载流线圈的 $e_{\mathrm{n}}$ 方向与磁感强度 $\pmb{B}$ 的方向相反（即 $\theta = 180^{\circ}$）时，$M = 0$，这时也没有磁力矩作用在线圈上[图7-46(c)]。不过，在这种情况下，只要线圈稍稍偏过一个微小角度，它就会在磁力矩作用下离开这个位置，而稳定在 $\theta = 0^{\circ}$ 时的平衡状态。所以常把 $\theta = 180^{\circ}$ 时线圈的状态叫做不稳定平衡状态，而把 $\theta = 0^{\circ}$ 时线圈的状态叫做稳定平衡状态。总之，磁场对载流线圈作用的磁力矩，总是要使线圈转到它的 $e_{\mathrm{n}}$ 方向与磁场方向相一致的稳定平衡位置。

应当指出,式(7-29)虽然是从矩形线圈推导出来的,但可以证明它对任意形状的平面线圈都是适用的.

例4

![](images/page_319_image_5.webp)

如图 7-47(a) 所示, 半径为 0.20 m, 电流为 20 A, 可绕 Oy 轴旋转的圆形载流线圈放在均匀磁场中, 磁感强度 B 的大小为 0.08 T, 方向沿 Ox 轴正向. 问线圈受力情况怎样? 线圈所受的磁力矩又为多少?

![](images/page_319_image_7.webp)

图 7-47

解 把圆线圈分为 PKJ 和 JQP 两部分.由例 2 可知, 半圆 PKJ 所受的力  $F_{1}$  为

$$
F _ {1} = - B I (2 R) k = - 0. 6 4 k \mathrm{N}
$$

即 $F_{1}$ 的方向与 $Oz$ 轴的正向相反，垂直纸面向里.作用在半圆 $JQP$ 上的力 $F_{2}$ 为

$$
F _ {2} = B I (2 R) k = 0. 6 4 k \mathrm{N}
$$

即  $F_{2}$  的方向与 Oz 轴的正向相同, 垂直纸面向外: 因此, 作用在圆形载流线圈上的合力为零.

虽然作用在线圈上的合力为零,但力矩并不为零.如图7-47(b)所示,按照力矩的定义,对Oy轴而言,作用在电流元Idl上的磁力矩dM的大小为

$$
\mathrm{d} M = x \mathrm{d} F = I \mathrm{d} l B x \sin \theta
$$

由图可以看出, $x=R\sin\theta,\mathrm{d}l=R\mathrm{d}\theta$ ,上式可写为

$$
\mathrm{d} M = I B R ^ {2} \sin^ {2} \theta \mathrm{d} \theta
$$

于是,作用在整个线圈上的磁力矩 M 的大小为

$$
M = I B R ^ {2} \int_ {0} ^ {2 \pi} \sin^ {2} \theta \mathrm{d} \theta = I B \pi R ^ {2}
$$

磁力矩 M 的方向沿  $Oy$  轴正向. 代入已知数据可得  $M = 0.2 \, N \cdot m$

上述结果如用式(7-29b)是很容易得到的.从图7-47(b)中可以看出,此线圈的磁矩m为

$$
m = I S k = I \pi R ^ {2} k
$$

而磁感强度 B 为

$$
\boldsymbol {B} = \boldsymbol {B} \boldsymbol {i}
$$

所以,根据式(7-29b)得

$$
M = m \times B = I \pi R ^ {2} B k \times i
$$

由矢量的矢积知  $k \times i = j$ ，故上式可写成

$$
M = I B \pi R ^ {2} j
$$

这与上面的结果是一致的.

## 7-9 磁场中的磁介质

## 一、磁介质 磁化强度

## 1. 磁介质

前面讨论了运动电荷或电流在真空中所激发磁场的性质和规律.而在实际情形中,运动电荷或电流的周围一般都存在着各种各样的物质,这些物质与磁场是会互有影响的.处于磁场中的物质要被磁场磁化.一切能够被磁化的物质称为磁介质.而磁化了的磁介质也要激起附加磁场,对原磁场产生影响.

应当指出的是,磁介质对磁场的影响远比电介质对电场的影响要复杂得多.不同的磁介质在磁场中的表现是很不相同的.假设在真空中某点的磁感强度为 $B_{0}$ ,放入磁介质后,因磁介质被磁化而建立的附加磁感强度为 $B'$ ,那么该点的磁感强度B应为这两个磁感强度的矢量和,即

$$
\boldsymbol {B} = \boldsymbol {B} _ {0} + \boldsymbol {B} ^ {\prime}
$$

实验表明,附加磁感强度 $B'$ 的方向和大小随磁介质而异.有一类磁介质, $B'$ 的方向与 $B_{0}$ 的方向相同,使得 $B>B_{0}$,这种磁介质叫做顺磁质,如铝、氧、锰等;还有一类磁介质, $B'$ 的方向与 $B_{0}$ 的方向相反,使得 $B<B_{0}$ ,这种磁介质叫做抗磁质,如铜、铋、氢等.但无论是顺磁质还是抗磁质,附加磁感强度的值 $B'$ 都比 $B_{0}$ 小得多(约几万分之一或几十万分之一),它对原来磁场的影响极为微弱.所以,顺磁质和抗磁质统称为弱磁性物质.实验还指出,另外有一类磁介质,它的附加磁感强度 $B'$ 的方向虽与顺磁质一样,是和 $B_{0}$ 的方向相

![](images/page_321_image_3.webp)

<details>
<summary>natural_image</summary>

Exterior view of a modern high-speed train (no signage or text visible)
</details>

青岛的磁悬浮试验列车时速可达 600 km/h

同的,但  $B'$  的值却要比  $B_{0}$  的值大很多(可达  $10^{2}\sim10^{4}$  倍),即  $B\gg B_{0}$ ,并且不是常量.这类磁介质能显著地增强磁场,是强磁性物质.我们把这类磁介质叫做铁磁质,如铁、镍、钴及其合金等.利用强磁性材料产生的磁力,可使列车悬浮运行.

## 2. 顺磁质和抗磁质的磁化

下面用安培的分子电流学说简单说明顺磁性和抗磁性的起源.

在物质的分子中,每个电子都绕原子核作轨道运动,从而具有轨道磁矩;此

外,电子本身还在自旋,因而也会具有自旋磁矩.一个分子内所有电子全部磁矩的矢量和,称为分子的固有磁矩,简称分子磁矩,用符号 m 表示.分子磁矩可用一个等效的圆电流 I 来表示,这就是安培当年为解释磁性起源而设想的分子电流的现代解释,如图 7-48 所示.这里需要明确的是,分子电流与导体中导电的传导电流是有区别的,构成分子电流的电子只作绕核运动,它们不是自由电子.

![](images/page_321_image_10.webp)

<details>
<summary>text_image</summary>

I
m
</details>

图7-48 分子圆电流与分子磁矩

在顺磁质中,每个分子都具有磁矩 m,当没有外磁场时,各分子磁矩 m 的取向是无规的,因而在顺磁质中任一宏观小体积内,所有分子磁矩的矢量和为零,致使顺磁质对外不显现磁性,处于未被磁化的状态[图 7-49(a)].

当顺磁质处在外磁场中时,各分子磁矩都要受到磁力矩的作用.从式(7-29)可知,在磁力矩作用下,各分子磁矩的取向都具有转到与外磁场方向相同的趋势[图7-49(b)],这样,顺磁质就被磁化了.显然,在顺磁质中因磁化而出现的附加磁感强度 $B'$ 与外磁场的磁感强度 $B_{0}$ 的方向相同.于是,在外磁场中,顺磁质内的磁感强度B的大小为

$$
B = B _ {0} + B ^ {\prime}
$$

对抗磁质来说,当没有外磁场作用时,虽然分子中每个电子的轨道磁矩与自旋磁矩都不等于零,但分子中全部电子的轨道磁矩与自旋磁矩的矢量和却等于零,即分子固有磁矩为零 $(m=0)$ .所以,在没有外磁场时,抗磁质并不显现出磁性.但在外磁场作用下,分子中每个电子的轨道运动和自旋运动都将发生变化,从而引起附加磁矩  $\Delta m$ ,而且附加磁矩  $\Delta m$  的方向必与外磁场  $B_{0}$  的方向相反.

![](images/page_322_image_2.webp)

<details>
<summary>text_image</summary>

Diagram illustrating particle interaction in a cylindrical medium with labeled particles and directional arrows indicating movement or flow.
</details>

(a) 无外磁场时

![](images/page_322_image_4.webp)

<details>
<summary>text_image</summary>

B₀
→
B′
I
</details>

(b) 有外磁场时

图 7-49 顺磁质中分子磁矩的取向

如图 7-50(a) 所示, 设一电子以半径 r、角速度  $\omega$  绕核作逆时针轨道运动, 电子的磁矩  $m'$  的方向与外磁场的磁感强度  $B_{0}$  的方向相反. 可以证明, 电子在洛伦兹力 F 的作用下, 其附加磁矩  $\Delta m'$  与  $B_{0}$  的方向相反 $^{①}$ . 如果上述电子以角速度 $\omega$ 绕核作顺时针转动, 同样可以证明, 其 $\Delta m'$ 亦与 $B_0$ 的方向相反 [图 7-50 (b)]. 由于分子中每个电子的附加磁矩 $\Delta m'$ 都与外磁场的磁感强度 $B_0$ 的方向相反, 所有分子的附加磁矩 $\Delta m$ 的方向亦与 $B_0$ 的方向相反, 因此在抗磁质中, 就要出现与外磁场 $B_0$ 方向相反的附加磁场 $B'$. 于是, 在外磁场中, 抗磁质内的磁感强度 $B$ 的值, 要比 $B_0$ 略小一点, 即

![](images/page_322_image_9.webp)

<details>
<summary>text_image</summary>

ω
B₀
q +
F
v
Δm′
m′
</details>

(a) $\omega, B_0$ 同向

![](images/page_322_image_11.webp)

<details>
<summary>text_image</summary>

B₀
m'
q
Δm'
v
ω
F
</details>

(b) $\omega, B_0$ 反向

图 7-50 抗磁质中附加磁矩与外磁场方向相反

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 可以证得: $\Delta m' = -\frac{e^2 r^2}{4m_e} B_0$，其中 $e$ 为元电荷，$m_e$ 为电子的质量。如有兴趣可参阅赵凯华、陈熙谋《新概念物理教程 电磁学》(第二版)第257页(高等教育出版社,2006年)。</span></small>

$$
B = B _ {0} - B ^ {\prime}
$$

## 3. 磁化强度

从上面的讨论可以看到,磁介质的磁化,就其实质来说,或是由于在外磁场作用下分子磁矩的取向发生了变化,或是在外磁场作用下产生附加磁矩,而且前者也可归结为产生附加磁矩.因此,我们可以用磁介质中单位体积内分子的合磁矩来表示介质的磁化情况,这叫做磁化强度,用符号M表示.在均匀磁介质中取小体积 $\Delta V$ ,在此体积内分子磁矩的矢量和为 $\sum m_{i}$ ,那么磁化强度为

$$
M = \frac {\sum m _ {i}}{\Delta V} \tag {7-30}
$$

在国际单位制中,磁化强度的单位名称为安培每米,符号为  $A \cdot m^{-1}$ .

## 二、磁介质中的安培环路定理 磁场强度

如图7-51(a)所示，设单位长度有 $n$ 匝线圈的无限长直螺线管内充满着各向同性均匀磁介质，线圈内的电流为 $I$ ，电流 $I$ 在螺线管内激发的磁感强度为 $\pmb{B}_0$ $(B_0 = \mu_0 nI)$. 而磁介质在磁场 $\pmb{B}_0$ 中被磁化，从而使磁介质内的分子磁矩在磁场 $\pmb{B}_0$ 的作用下作有规则排列[图7-51(b)]. 从图中可以看出，在磁介质内部各处的分子电流总是方向相反，相互抵消，只在边缘上形成近似环形电流，这个电流称为磁化电流.

![](images/page_323_image_10.webp)

<details>
<summary>text_image</summary>

I
B₀
</details>

(a)

![](images/page_323_image_12.webp)

<details>
<summary>natural_image</summary>

Circular diagram with evenly spaced circular arrows inside, no text or symbols present
</details>

(b)

![](images/page_323_image_14.webp)

<details>
<summary>text_image</summary>

Diagram of a cylindrical conductor with labeled points A, B, C, D and an external force M, showing magnetic field lines.
</details>

(c)

图 7-51 导出磁介质中的安培环路定理用图

我们把圆柱形磁介质表面上沿柱体母线方向单位长度的磁化电流,称为磁化电流面密度 $i_{s}$ .那么,在长为L、截面积为S的磁介质内,由于被磁化而具有的磁矩值为  $\sum m_{i} = i_{s} LS$ . 于是由磁化强度定义式(7-30)可得, 磁化电流面密度和磁化强度之间的关系为

$$
i _ {\mathrm{s}} = M
$$

若在如图 7-51(c) 所示的圆柱形磁介质内外横跨边缘处选取 ABCDA 矩形环路, 并设  $\left|AB\right|=l$ , 则磁化强度 M 沿此环路的积分为

$$
\oint_ {l} \boldsymbol {M} \cdot \mathrm{d} \boldsymbol {l} = M | A B | = i _ {\mathrm{s}} l = I _ {\mathrm{s}} \tag {7-31}
$$

此外,对 ABCDA 环路来说,由安培环路定理可有

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = \mu_ {0} \sum I _ {i}
$$

式中  $\Sigma I_{i}$  为环路所包围线圈流过的传导电流 I 与磁化电流  $I_{s}$  之和, 故上式可写成

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = \mu_ {0} I + \mu_ {0} I _ {\mathrm{s}}
$$

将式(7-31)代入上式,可得

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = \mu_ {0} I + \mu_ {0} \oint_ {l} \boldsymbol {M} \cdot \mathrm{d} \boldsymbol {l}
$$

或写成

$$
\oint_ {l} \left(\frac {\boldsymbol {B}}{\mu_ {0}} - \boldsymbol {M}\right) \cdot \mathrm{d} \boldsymbol {l} = I
$$

引进辅助量 H, 且令

$$
\boldsymbol {H} = \frac {\boldsymbol {B}}{\mu_ {0}} - \boldsymbol {M} \tag {7-32}
$$

式中 H 称为磁场强度,于是得

$$
\oint_ {l} \boldsymbol {H} \cdot \mathrm{d} \boldsymbol {l} = I \tag {7-33}
$$

这就是磁介质中的安培环路定理.它说明:磁场强度沿任意闭合回路的线积分,等于该回路所包围的传导电流的代数和.

在国际单位制中,磁场强度 H 的单位名称是安培每米,符号是  $A \cdot m^{-1}$ .

在磁介质中,满足  $M \propto H$  的磁介质称为线性磁介质.于是有

$$
M = \chi_ {\mathrm{m}} H
$$

式中 $\chi_{m}$ 是个量纲为1的量,叫做磁介质的磁化率,它是随磁介质的种类而异的,且与温度有关. $^{①}$

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 根据居里定律,对于顺磁质,温度越高, $\chi_{m}$  越小.这是因为温度越高,分子的热运动越剧烈,顺磁质的分子磁矩就越不容易整齐排列.可参见本章习题7-44.</span></small>

将上式代入 H 的定义式(7-32)，有

$$
H = \frac {B}{\mu_ {0}} - M = \frac {B}{\mu_ {0}} - \chi_ {\mathrm{m}} H
$$

即 $B = \mu_0(1 + \chi_{\mathrm{m}})H$

可令式中 $1 + \chi_{\mathrm{m}} = \mu_{\mathrm{r}}$ ，且称 $\mu_{\mathrm{r}}$ 为磁介质的相对磁导率，则上式可写为

$$
B = \mu_ {0} \mu_ {\mathrm{r}} H \tag {7-34a}
$$

令  $\mu_{0}\mu_{r}=\mu$ ，并称  $\mu$  为磁导率，上式即可写为

$$
B = \mu H \tag {7-34b}
$$

在真空中，$M = 0$，故 $\chi_{\mathrm{m}} = 0, \mu_{\mathrm{r}} = 1, B = \mu_{0}H.$ 如磁介质为顺磁质，由实验知道，其 $\chi_{\mathrm{m}} > 0$，故 $\mu_{\mathrm{r}} > 1.$ 对抗磁质来说，其 $\chi_{\mathrm{m}} < 0$，故 $\mu_{\mathrm{r}} < 1.$ 表7-2给出几种顺磁质和抗磁质磁化率的实验值.

显然,顺磁质和抗磁质确是两种弱磁性物质,它们的磁化率 $\chi_{m}$ 都很小,它们的相对磁导率 $\mu_{r}(=1+\chi_{m})$ 与真空的相对磁导率 $(\mu_{r}=1)$ 十分接近.因此,一般在讨论电流磁场的问题时,常可略去顺磁质、抗磁质磁化的影响.

表 7-2 几种顺磁质和抗磁质磁化率  $\chi_{m}$  的实验值

(27 ℃, 1.013×10⁵Pa)

| 顺磁质 | $\chi_{\mathrm{m}}(=\mu_{\mathrm{r}}-1)$ | 抗磁质 | $\chi_{\mathrm{m}}(=\mu_{\mathrm{r}}-1)$ |
| --- | --- | --- | --- |
| 氧 | $2.09\times10^{-6}$ | 氮 | $-5.0\times10^{-9}$ |
| 铝 | $2.3\times10^{-5}$ | 铜 | $-9.8\times10^{-6}$ |
| 钨 | $6.8\times10^{-5}$ | 铅 | $-1.7\times10^{-5}$ |
| 钛 | $7.06\times10^{-5}$ | 汞 | $-2.9\times10^{-5}$ |

最后,我们说明一下引进辅助量 H 的好处.由式(7-33)知道,在磁介质中,磁场强度的环流为

$$
\oint_ {l} \boldsymbol {H} \cdot \mathrm{d} \boldsymbol {l} = I
$$

而磁感强度的环流则为

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} \boldsymbol {l} = \mu_ {0} \mu_ {\mathrm{r}} I
$$

可见,磁场中磁感强度的环流与磁介质有关,而磁场强度的环流则只与传导电流有关.所以,这就像引入电位移D后,能够使我们比较方便地处理电介质中的电场问题一样,引入磁场强度H这个物理量后,能够使我们比较方便地处理磁介质中的磁场问题.下面举一个例题.

## 例

如图 7-52 所示, 两个半径分别为 r 和 R 的“无限长”同轴圆筒形导体之间充以相对磁导率为  $\mu_{r}$  的磁介质. 当两圆筒通有相反方向的电流 I 时, 试求: (1) 磁介质中任意点 P 的磁感强度的大小; (2) 圆筒外面一点 Q 的磁感强度的大小.

解（1）这两个“无限长”的同轴圆筒有电流通过时，它们的磁场是轴对称分布的。设磁介质中点 $P$ 到轴线 $OO'$ 的垂直距离为 $d_{1}$，并以 $d_{1}$ 为半径作一圆，根据式(7-33)，有

$$
\oint_ {l} \boldsymbol {H} \cdot \mathrm{d} \boldsymbol {l} = H \int_ {0} ^ {2 \pi d _ {1}} \mathrm{d} l = H \cdot 2 \pi d _ {1} = I
$$

所以 $H = \frac{I}{2\pi d_1}$

由式(7-34)可得,点 P 的磁感强度的大小为

$$
B = \mu_ {0} \mu_ {\mathrm{r}} H = \frac {\mu_ {0} \mu_ {\mathrm{r}} I}{2 \pi d _ {1}}
$$

![](images/page_326_image_9.webp)

<details>
<summary>text_image</summary>

O'
r
I
R
I
d₁
P
d₂
Q
O'
</details>

图7-52

(2) 设从点 $Q$ 到轴线 $O'O$ 的垂直距离为 $d_{2}$, 并以 $d_{2}$ 为半径作一圆, 显然此闭合路径所包围的传导电流的代数和为零, 即 $\sum I = 0$. 根据式 (7-33), 有

$$
\oint_ {l} \boldsymbol {H} \cdot \mathrm{d} \boldsymbol {l} = H \int_ {0} ^ {2 \pi d _ {2}} \mathrm{d} l = 0
$$

所以 $H = 0$

由式(7-34)可得, 点 Q 的磁感强度 B=0.

连接电脑等设备所用的电缆线通常就是同轴圆筒形导体,工作时通有相反方向的电流,它们在线外不产生磁场.

## 三、铁磁质

铁磁质是另一类磁介质,在实际中经常使用它.在电磁铁、电动机、变压器和电表的线圈中都要放置铁磁性物质,借以增强磁性及增强磁场.为什么铁磁质能大大地增强磁场呢?下面我们用磁畴概念加以说明.

## 1. 磁畴

从物质的原子结构观点来看,铁磁质内电子间因自旋引起的相互作用是非常强烈的,在这种作用下,铁磁质内部形成了一些微小的自发磁化区域,叫做磁畴.每一个磁畴中,各个电子的自旋磁矩排列得很整齐,因此它具有很强的磁性.磁畴的体积为 $10^{-12} \sim 10^{-9} \mathrm{~m}^{3}$, 内含 $10^{17} \sim 10^{20}$ 个原子. 当没有外磁场时, 铁磁质内各个磁畴的排列方向是无序的, 所以铁磁质对外不显磁性 [图 7-53(a)]. 当铁磁质处于外磁场中时, 各个磁畴的磁矩在外磁场的作用下都趋向于沿外磁场方向排列 [图 7-53(b)], 从而整个磁畴趋向外磁场方向. 所以铁磁质在外磁场中的磁化程度非常大, 它所建立的附加磁感强度 $B'$ 比外磁场的磁感强度 $B_{0}$ 在数值上一般要大几十倍到数千倍, 甚至达数百万倍.

![](images/page_327_image_3.webp)

<details>
<summary>natural_image</summary>

Abstract geometric pattern with interlocking diamond shapes and directional arrows (no text or symbols)
</details>

(a) 无外磁场

![](images/page_327_image_5.webp)

<details>
<summary>text_image</summary>

Diagram showing directional arrows within a rectangular boundary, labeled with 'B' at the bottom.
</details>

(b) 有外磁场

图 7-53 磁畴

从实验中还知道,铁磁质的磁化和温度有关.随着温度的升高,它的磁化能力逐渐减小,当温度升高到某一温度时,铁磁性就会完全消失,铁磁质退化成顺磁质.这个温度叫做居里温度或居里点.这是因为铁磁质中自发磁化区域因剧烈的分子热运动而遭破坏,磁畴也就瓦解了,铁磁质的铁磁性消失,从而过渡到顺磁质.从实验中知道,铁的居里温度是1043 K,78%坡莫合金的居里温度是873 K,45%坡莫合金的居里温度是673 K,而钕铁硼的居里温度只有585 K,这在一定程度上限制了它在高温环境下的应用.

## 2. 磁化曲线 磁滞回线

顺磁质的磁导率 $\mu$ 很小, 但是一个常量, 不随外磁场的改变而变化, 故顺磁质的 $B$ 与 $H$ 的关系是线性关系(图7-54). 但铁磁质却不是这样, 不仅它的磁导率比顺磁质的磁导率大得多, 而且当外磁场改变时, 它的磁导率 $\mu$ 还随磁场强度 $H$ 的改变而变化. 图7-55中的ONP线段是从实验得出的某一铁磁质开始磁化时的 $B-H$ 曲线, 也叫初始磁化曲线. 从曲线中可以看出 $B$ 与 $H$ 之间是非线性关系. 当 $H$ 从零(即点 $O$) 逐渐增大时, $B$ 急剧地增加, 这是磁畴在磁场作用下迅速沿外磁场方向排列的缘故; 到达点 $N$ 以后, 再增大外磁场强度 $H$ 时, $B$ 增加得就比较慢了; 当达到点 $P$ 以后, 再增大外磁场强度 $H$ 时, $B$ 的增加就十分缓慢, 呈现出磁化已达饱和的程度. 点 $P$ 所对应的 $B$ 值一般叫做饱和磁感强度 $B_{\mathrm{m}}$, 这时在铁磁质中, 几乎所有磁畴都已沿着外磁场方向排列了. 这时的磁场强度用 $+H_{\mathrm{m}}$ 表示.

![](images/page_328_chart_2.webp)

<details>
<summary>line</summary>

| \(H/(A \cdot m^{-1})\) | \(B/(10^{-4} T)\) |
| --- | --- |
| 0 | 0 |
| ~200 | ~2 |
| 1000 | ~11.5 |
</details>

图7-54 顺磁质的 $B - H$ 曲线

![](images/page_328_image_4.webp)

<details>
<summary>text_image</summary>

-Hm
B
Bm
Br
Q
N
O
Hc
+Hm
H
P'
Q'
</details>

图7-55 磁滞回线

当磁场强度达到 $+H_{m}$ 后就开始减小,那么,在H减小的过程中,B-H曲线是否仍按原来的初始磁化曲线退回来呢?实验表明,当外磁场强度由 $+H_{m}$ 逐渐减小时,磁感强度B并不沿初始曲线ONP减小,而是沿图7-55中另一条曲线PQ比较缓慢地减小.这种B的变化落后于H的变化的现象,叫做磁滞现象,简称磁滞.

由于磁滞, 当磁场强度减小到零(即 $H=0$) 时, 磁感强度 $B$ 并不等于零, 而是仍有一定的数值 $B_{r}$, 故 $B_{r}$ 叫做剩余磁感强度, 简称剩磁. 这是铁磁质所特有的性质. 如果一铁磁质有剩磁存在, 这就表明它已被磁化过. 由图可以看出, 随着反向磁场的增加, $B$ 逐渐减小, 当达到 $H=-H_{c}$ 时, $B$ 等于零, 这时铁磁质的剩磁就消失了, 铁磁质也就不显现磁性. 通常把 $H_{c}$ 叫做矫顽力, 它表示铁磁质抵抗去磁的能力. 当反向磁场继续不断增强到 $-H_{m}$ 时, 材料的反向磁化同样能达到饱和点 $P'$. 此后, 反向磁场逐渐减弱到零, $B-H$ 曲线便沿 $P'Q'$ 变化. 以后, 正向磁场增强到 $+H_{m}$ 时, $B-H$ 曲线就沿 $Q'P$ 变化, 从而完成一个循环. 由于磁滞, $B-H$ 曲线就形成了一个闭合曲线, 这个闭合曲线叫做磁滞回线. 研究磁滞现象不仅可以了解铁磁质的特性, 而且也有实用价值, 因为铁磁材料往往是应用于交变磁场中的. 需要指出, 铁磁质在交变磁场中被反复磁化时, 磁滞效应是要损耗能量的, 而所损耗的能量与磁滞回线所包围的面积有关, 面积越大, 能量的损耗也越多.

## 3. 铁磁性材料

前面已经指出铁磁性物质属强磁性材料,它在电工设备和科学研究中的应用非常广泛,按它们的化学成分和性能的不同,可以分为金属磁性材料和非金属磁性材料(铁氧体)两大族.

## (1) 金属磁性材料

金属磁性材料是指由金属合金或化合物制成的磁性材料,绝大部分是以铁、镍或钴为基础,再加入其他元素经过高温熔炼、机械加工和热处理而制成.这种磁性材料在高温、低频、大功率等条件下有广泛的应用.但在高频范围内,它的应用则受到限制.金属磁性材料还可分为硬磁、软磁和压磁材料等.实验表明,不同铁磁性物质的磁滞回线形状有很大差异.图7-56给出软磁和硬磁两种不同铁磁性材料的磁滞回线.软磁材料的特点是相对磁导率 $\mu_{r}$ 和饱和磁感强度 $B_{m}$ 一般都比较大,但矫顽力 $H_{c}$ 比硬磁材料小得多.磁滞回线所包围的面积很小,磁滞特性不显著[图7-56(a)].软磁材料在磁场中很容易被磁化,而因为它的矫顽力很小,所以也容易去磁.因此,软磁材料是很适宜于制造电磁铁、变压器、交流电动机、交流发电机等电器中的铁芯的.表7-3列出几种软磁材料的性能.

![](images/page_329_image_3.webp)

<details>
<summary>text_image</summary>

B
O
H
</details>

(a) 软磁材料

![](images/page_329_image_5.webp)

<details>
<summary>text_image</summary>

B
O
H
</details>

(b) 硬磁材料

图 7-56 金属铁磁性材料的磁滞回线

表 7-3 几种软磁材料的性能

| 软磁材料 | $\mu_{r}$(最大值) | $B_{m}/T$ | $H_{c}/(A·m^{-1})$ | 居里点/K |
| --- | --- | --- | --- | --- |
| 工程纯铁(含0.2%杂质) | $9×10^{3}$ | 2.16 | 48~103 | 1043 |
| 78%坡莫合金 | $100×10^{3}$ | 1.08 | 3.9 | 873 |
| 硅钢(热轧) | $7×10^{3}$ | 1.95 | 19.8 | 1003 |

硬磁材料又称永磁材料,它的特点是剩磁 $B_{r}$ 和矫顽力 $H_{c}$ 都比较大,磁滞回线所包围的面积也就大,磁滞特性非常显著[图7-56(b)].把硬磁材料放在外磁场中充磁后,仍能保留较强的磁性,并且这种剩余磁性不易被消除,因此硬磁材料适宜于制造永磁体.在各种电表及其他一些电器设备中,常用永磁体来获得稳定的磁场.表7-4列出几种硬磁材料的性能.其中,钕铁硼合金是一种磁性极强的硬磁材料,应用广泛.我国拥有丰富的稀土资源钕,这给制造此类铁磁性材料提供了很大的方便.

表 7-4 几种硬磁材料的性能

| 硬磁材料 | $B_{r}/T$ | $H_{c}/(A·m^{-1})$ |
| --- | --- | --- |
| 钡铁氧体 | 0.38 | $1.34×10^{5}$ |
| 碳钢(含1%碳) | 0.9 | $0.41×10^{4}$ |
| 钕铁硼合金 | 1.07 | $8.8×10^{5}$ |

1998年6月3日,由美国“发现者号”航天飞机携带的、美籍华裔物理学家丁肇中(1936—,1976年诺贝尔物理学奖获得者)组织领导探测宇宙中反物质和暗物质所用的阿尔法磁谱仪1上的环形永磁体,是由中国科学院电工研究所等单位用稀土材料钕

![](images/page_330_image_3.webp)

文档:丁肇中

铁硼 Nd-Fe-B 研制的,环中心的磁感强度达到 0.137 T(地球磁场的2800倍).该永磁体的直径为 1.2 m,重 2.6 吨.这是人类第一次将大型永磁体送入宇宙空间,对宇宙中的带电粒子进行直接观测.虽然未获预期的结果,但它给人类开拓了一个全新的科学领域.李政道对这项研究曾说:“暗物质①是笼罩 20 世纪末和 21 世纪初现代物理学的最大乌云,它预示着物理学的又一次革命.”在丁肇中的主持下,永磁体又于 2011 年 5 月 16 日随同阿尔法磁谱仪 2 搭乘美国“奋进号”航天飞机进入国际空间站,预计将工作 20 年之久,继续寻找反物质、暗物质和精确测定宇宙中同位素的比例.人们企盼能获得预期成果.山东大学、中山大学、东南大学为磁谱仪 2 的散热系统、热控系统、地面模拟系统等进行了设计研制,东南大学并对采集的大量数据进行了计算机分析,台湾中山科学院设计了电子控制系统.

![](images/page_330_image_6.webp)

<details>
<summary>natural_image</summary>

Black-and-white photo of two men seated in a formal meeting with ornate screens and framed artwork (no visible text or symbols)
</details>

丁肇中访问东南大学商讨 AMS
(阿尔法磁谱仪)合作事宜

![](images/page_330_image_8.webp)

<details>
<summary>natural_image</summary>

Technical diagram of a mechanical assembly with circular components and internal structures (no visible text or symbols)
</details>

阿尔法磁谱仪2的环形永磁体

压磁材料具有较强的磁致伸缩性能.所谓磁致伸缩是指铁磁性物体的形状和体积在磁场变化时也会发生变化,特别是物体在磁场方向上的长度会改变.当交变磁场作用在这种铁磁性物体上时,它随着磁场的增强,可以伸长或者缩短,如钴钢伸长,而镍则缩短.不过长度的变化是十分微小的,约为其原长的

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 简单地说,暗物质是指不可见但能产生引力相互作用的物质,至今尚未被实验发现,是否真正存在还是一个谜.</span></small>

1/100 000.磁致伸缩在技术上有重要的应用,如作为机电换能器用于钻孔、清洗,也可作为声电换能器用于探测海洋深度、鱼群等.

## (2) 非金属磁性材料——铁氧体

铁氧体,又叫铁淦氧,是一族化合物的总称,它由三氧化二铁 $\left(\mathrm{Fe}_{2}\mathrm{O}_{3}\right)$ 和其

他二价的金属氧化物（如 NiO、ZnO、MnO 等）的粉末混合烧结而成。由于它的制造工艺过程类似陶瓷，因此常叫做磁性瓷。

铁氧体的特点是不仅具有高磁导率,而且有很高的电阻率.它的电阻率在 $10^{4}\sim10^{11}\Omega\cdot m$ 之间,有的则高达 $10^{14}\Omega\cdot m$ ,比金属磁性材料的电阻率(约为 $10^{-7}\Omega\cdot m$ )要大得多.所以铁氧体的涡流损失小,常用于高频技术中.图7-57是矩磁铁氧体的磁滞回线,从图中可以看出回线近似矩形.电子计算机就是利用矩形回线的特点将矩磁铁氧体作为记忆元件的.正向

![](images/page_331_image_7.webp)

<details>
<summary>text_image</summary>

B
O
H
</details>

图 7-57 矩磁铁氧体的磁滞回线

和反向两个稳定状态可代表“0”与“1”，故可作为二进制记忆元件 $^{①}$ .此外，在电子技术中人们也广泛利用铁氧体作为天线和电感器中的磁芯.

## 4. 磁屏蔽

把磁导率不同的两种磁介质放到磁场中,在它们的交界面上磁场要发生突

变,这时磁感强度 B 的大小和方向都要发生变化,也就是说,磁导率不同引起了磁感线折射.例如,当磁感线从空气进入铁磁质时,磁感线对法线的偏离很大,强烈地收缩.图 7-58 是磁屏蔽示意图.图中 A 为一磁导率很大的软磁材料(如坡莫合金或铁铝合金)做成的罩,放在外磁场中.由于罩的磁导率  $\mu$  比  $\mu_{0}$  大得多,因此绝大部分磁感线从罩壳的壁内通过,而罩壳内的空腔中,磁感线是很少的.这就达到了磁屏蔽的目的.为了防止外界磁场的干扰,人们常在示波管、显像管中电子束聚焦部分的外部加上磁屏蔽罩,从而起到磁屏蔽的作用.

![](images/page_331_image_13.webp)

<details>
<summary>text_image</summary>

B
A
</details>

图 7-58 磁屏蔽示意图

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 利用铁氧体可制成二进制记忆元件的磁盘，以实现信息的磁记录，有关这方面的内容可参阅马文蔚等主编《物理学原理在工程技术中的应用》(第四版)之“磁盘与磁记录”.</span></small>

## 问题

7-1 两根截面积不相同而材料相同的金属导体如图所示串接在一起,两端加一定电压.问通过这两根导体的电流密度是否相同?两导体内的电场强度是否相同?如果两导体长度相等,两导体上的电压是否相同?两导体的分界面上是否可能有电荷积累?

7-2 一根铜线表面涂以银层,若在导线两端加上给定的电压,此时铜线和银层中的电场强度、电流密度以及电流是否都相同?

7-3 电池组所给的电动势的方向是否取决于通过电池组的电流的流向？

7-4 你能说出一些有关电流元 $Idl$ 激发磁场 $\mathrm{dB}$ 与电荷元 $\mathrm{dq}$ 激发电场 $\mathrm{dE}$ 的异同吗？

7-5 有一电流元 $Idl$ 位于直角坐标系的原点 $O$, 电流的流向沿 $Oz$ 轴正向. 场点 $P$ 的磁感强度 $\mathrm{dB}$ 在 $Ox$ 轴上的分量是下面三个答案中的哪一个?

(1) 0; (2)  $-k \frac{Iy \, dl}{\left(x^{2} + y^{2} + z^{2}\right)^{3/2}}$ ; (3)  $k \frac{Ix \, dl}{\left(x^{2} + y^{2} + z^{2}\right)^{3/2}}$ .

7-6 在球面上竖直和水平的两个圆中通以相等的电流,电流流向如图所示.问球心 O 处磁感强度的方向是怎样的?

![](images/page_332_image_10.webp)

<details>
<summary>text_image</summary>

U
</details>

问题7-1图

![](images/page_332_image_12.webp)

<details>
<summary>text_image</summary>

I
O
I
</details>

问题7-6图

7-7 如果在 $A, B$ 两点之间有一根直导线通以电流 $I$, 或者在两点之间有一根圆弧形导线也通以电流 $I$. 试问它们在场点 $P$ 所激发的磁感强度有何差别?

7-8 如果用一个闭合曲面将一条形磁铁的极包起来.通过此闭合曲面的磁通量是多少？若磁单极被找到，并用同样的闭合曲面把它包围起来，情况又将如何呢？

7-9 两根无限长的平行载流直导线中电流的流向相同.如果取一平面垂直于这两根导线,那么此平面上的磁感线分布大致是怎样的?

7-10 电流分布如图所示,图中有三个环路 1、2 和 3.磁感强度沿其中每一个环路的线积分各为多少?

7-11 在下面三种情况下,能否用安培环路定理来求磁感强度?为什么?(1)有限长载流直导线产生的磁场；(2) 圆电流产生的磁场；(3) 两个无限长同轴载流圆柱面之间的磁场.

![](images/page_332_image_19.webp)

<details>
<summary>text_image</summary>

1
2
3
I₁
I₂
</details>

问题7-10图

7-12 如图所示,在一个圆形电流的平面内取一个同心的圆形闭合回路,并使这两个圆同轴,且互相平行.因为此闭合回路内不包含电流,所以把安培环路定理用于上述闭合回路,可得

$$
\oint_ {l} \boldsymbol {B} \cdot \mathrm{d} l = 0
$$

![](images/page_333_image_5.webp)

<details>
<summary>text_image</summary>

O
I
</details>

问题 7-12 图

由此结果能否说,在闭合回路上各点的磁感强度为零?

7-13 如图所示,设在水平面内有许多根长直载流导线彼此紧挨着排成一行,每根导线中的电流相同.你能求出邻近平面中部 A、B 两点的磁感强度吗? A、B 两点附近的磁场可看作均匀磁场吗?

![](images/page_333_image_9.webp)

<details>
<summary>text_image</summary>

A
B
</details>

问题7-13图

7-14 如果一个电子在通过空间某一区域时,电子运动的路径不发生偏转,那么我们能否说这个区域没有磁场?
7-15 公式  $F = qv \times B$  中的三个矢量, 哪些矢量始终是正交的? 哪些矢量之间可以有任意角度?
7-16 一质子束发生了侧向偏转,造成这个偏转的原因可否是电场? 可否是磁场? 你怎样判断是哪一种场对它的作用?
7-17 均匀磁场的磁感强度 B 的方向垂直纸面向里, 如果两个电子以大小相等、方向相反的速度沿水平方向射出, 试问这两个电子作何运动? 如果一个是电子, 一个是正电子, 它们的运动又将如何?
7-18 在均匀磁场中有一电子枪, 它可发射出速率分别为 $v$ 和 $2v$ 的两个电子. 这两个电子的速度方向相同, 且均与 $\pmb{B}$ 垂直. 试问这两个电子各绕行一周所需的时间是否有差别?
7-19 如图所示,在立方体的角上有一些速度大小为 v 的正电荷 q,速度的方向如图中

箭头所示.在立方体的区域内,有一个磁感强度为 B 的均匀磁场,它的方向沿 y 轴的正方向.试问作用在每个电荷上的力的大小和方向如何?

7-20 在无限长的载流直导线附近取两点 A 和 B, A、B 到导线的垂直距离均相等. 若将一电流元 Idl 先后放置在这两点上, 试问此电流元所受到的磁力是否一定相同?

7-21 安培定律  $dF=Idl\times B$  中的三个矢量, 哪两个矢量始终是正交的? 哪两个矢量之间可以有任意角度?

![](images/page_333_image_21.webp)

<details>
<summary>text_image</summary>

z
J
H
K
N
B
O
Q
y
M
P
x
</details>

问题 7-19 图

7-22 一根有限长的载流直导线在均匀磁场中沿着磁感线移动,磁力对它是否总是做功?什么情况下磁力做功?什么情况下磁力不做功?

7-23 如图所示,在空间有三根同样的导线,它们相互间的距离相等,通过它们的电流大小相等、流向相同.设除了相互作用的磁力以外,其他的影响可以忽略,它们将如何运动?

7-24 在均匀磁场中,有两个面积相等、通过电流相同的线圈,一个是三角形,另一个是矩形.这两个线圈所受的最大磁力矩是否相等?磁力的合力是否相等?

![](images/page_334_image_5.webp)

<details>
<summary>text_image</summary>

I
d
d
d
I
I
</details>

问题7-23图

7-25 如均匀磁场的方向竖直向下,一个矩形导线回路的平面与水平面一致.试问这个回路上的电流沿哪个方向流动时,它才处于稳定平衡状态?
7-26 如图所示,两个圆电流 A 和 B 平行放置.试问这两个圆电流间是吸引还是排斥?
7-27 若在上题两圆电流 A 和 B 之间放置一个平行的圆电流 C(如图所示), 则这个圆电流如何运动?

![](images/page_334_image_11.webp)

A

![](images/page_334_image_13.webp)

B

问题 7-26 图

![](images/page_334_image_16.webp)

A

![](images/page_334_image_18.webp)

C

![](images/page_334_image_20.webp)

B

问题 7-27 图

7-28 在均匀磁场中,载流线圈的取向与其所受磁力矩有何关系?在什么情况下,磁力矩最大?在什么情况下,磁力矩最小?载流线圈处于稳定平衡时,其取向又如何?

7-29 如何使一根磁针的磁性反转过来？
7-30 为什么装指南针的盒子不是用铁,而是用胶木等材料做成的?
7-31 在工厂里搬运烧到赤红的钢锭时,为什么不能用装有电磁铁的起重机?
7-32 变压器的铁芯总是用片状硅钢叠加起来,而且片间还要涂上绝缘材料,并被压紧.如果铁芯用整块硅钢,那么工艺就简单多了,成本也将大大降低.为什么我们不采用后面这种方法呢?
\*7-33 为什么常温下顺磁质的磁化率总是很小?

## 习题

7-1 两根长度相同的细导线分别密绕在半径为 R 和 r 的两个长直圆筒上, 形成两个螺线管. 两个螺线管的长度相同, 且 R=2r, 螺线管中通过的电流均为 I, 螺线管中的磁感强度大

小 $B_{R}$ 、 $B_{r}$ 满足（）.

(A) $B_{R} = 2B_{r}$

(B) $B_{R} = B_{r}$

( C )  $2B_{R}=B_{r}$

(D) $B_{R} = 4B_{r}$

7-2 一个半径为 $r$ 的半球面如图所示放在均匀磁场中, 通过半球面的磁通量为 ( ).

(A) $2\pi r^2 B$
(B) $\pi r^2 B$
(C) $2\pi r^2 B\cos \alpha$
(D)  $\pi r^{2}B\cos\alpha$

7-3 下列说法正确的是().

(A) 闭合回路上各点磁感强度都为零时, 回路内一定没有电流穿过
(B) 闭合回路上各点磁感强度都为零时, 回路内穿过电流的代数和必定为零
(C) 磁感强度沿闭合回路的积分为零时, 回路上各点的磁感强度必定为零
(D) 磁感强度沿闭合回路的积分不为零时, 回路上任意一点的磁感强度都不可能为零

7-4 在图(a)和(b)中各有一半径相同的圆形回路 $L_{1}, L_{2}$, 圆周内有电流 $I_{1}, I_{2}$, 其分布相同, 且均在真空中, 但在图(b)中 $L_{2}$ 回路外有电流 $I_{3}, P_{1}, P_{2}$ 为两圆形回路上的对应点, 则 ( ).

(A) $\oint_{L_1} \boldsymbol{B} \cdot \mathrm{d}\boldsymbol{l} = \oint_{L_2} \boldsymbol{B} \cdot \mathrm{d}\boldsymbol{l}, B_{P_1} = B_{P_2}$
(B) $\oint_{L_1} \boldsymbol{B} \cdot \mathrm{d}\boldsymbol{l} \neq \oint_{L_2} \boldsymbol{B} \cdot \mathrm{d}\boldsymbol{l}, B_{P_1} = B_{P_2}$
(C) $\oint_{L_1} \boldsymbol{B} \cdot \mathrm{d}\boldsymbol{l} = \oint_{L_2} \boldsymbol{B} \cdot \mathrm{d}\boldsymbol{l}, B_{P_1} \neq B_{P_2}$
(D) $\oint_{L_1} \boldsymbol{B} \cdot \mathrm{d}\boldsymbol{l} \neq \oint_{L_2} \boldsymbol{B} \cdot \mathrm{d}\boldsymbol{l}, B_{P_1} \neq B_{P_2}$

7-5 半径为 $R$ 的圆柱形无限长载流直导线置于均匀无限大磁介质之中. 若导线中流过的恒定电流为 $I$, 磁介质的相对磁导率为 $\mu_{\mathrm{r}}(\mu_{\mathrm{r}} < 1)$, 则与导线接触的磁介质表面上的磁化电流面密度为 ( ).

(A)  $-(\mu_{r}-1)I/2\pi R$

(B) $(\mu_{\mathrm{r}} - 1)I / 2\pi R$

(C) $\mu_{\mathrm{r}}I / 2\pi R$

(D) $I / 2\pi \mu_{\mathrm{r}}R$

7-6 图示为北京正负电子对撞机,其贮存环是周长为 240 m 的近似圆形轨道,当环中电子移动产生的电流为 8 mA 时,则在整个环中有多少电子在运行?已知电子的速率接近光速.
7-7 已知铜的摩尔质量 $M = 63.75 \mathrm{~g} \cdot \mathrm{mol}^{-1}$, 密度 $\rho = 8.9 \mathrm{~g} \cdot \mathrm{cm}^{-3}$, 在铜导线里, 假设每个铜原子贡献出 1 个自由电子. (1) 为了技术上的安全, 铜导线内的最大电流密度 $j_{\mathrm{m}} = 6.0 \mathrm{~A} \cdot \mathrm{mm}^{-2}$, 求此时导线内电子的漂移速率; (2) 在室温下, 电子热运动的平均速率是电子漂移速率的多少倍？

![](images/page_335_image_33.webp)

<details>
<summary>text_image</summary>

S
r
α
B
eₙ
S'
</details>

习题7-2图

![](images/page_335_image_35.webp)

习题7-4图

![](images/page_335_image_37.webp)

<details>
<summary>natural_image</summary>

Interior view of a factory or industrial facility with large machinery and piping (no visible text or symbols)
</details>

习题7-6图

7-8 两个同轴圆柱面导体的长度均为 $20\mathrm{m}$, 内圆柱面的半径为 $3.0\mathrm{mm}$, 外圆柱面的半径为 $9.0\mathrm{mm}$. 若两圆柱面之间有 $10\mu \mathrm{A}$ 的电流沿径向流过, 求通过半径为 $6.0\mathrm{mm}$ 的圆柱面的电流密度.
7-9 已知地球北极地磁场磁感强度 B 的大小为  $6.0 \times 10^{-5}$  T, 如图所示. 假设此地磁场是由地球赤道上一个圆电流所激发的, 则此电流有多大? 流向如何?
7-10 如图所示,两根导线沿半径方向接到铁环的 a、b 两点,并与很远处的电源相连接.求环心点 O 的磁感强度.

![](images/page_336_image_7.webp)

<details>
<summary>text_image</summary>

N
R
</details>

习题7-9图

![](images/page_336_image_9.webp)

<details>
<summary>text_image</summary>

R
O
b
a
E
</details>

习题7-10图

7-11 如图所示, 几种载流导线在平面内分布, 电流均为 I, 它们在点 O 的磁感强度各为多少?

![](images/page_336_image_12.webp)

<details>
<summary>text_image</summary>

I
R
O
</details>

(a)

![](images/page_336_image_14.webp)

<details>
<summary>text_image</summary>

I
R
O
</details>

(b)

![](images/page_336_image_16.webp)

<details>
<summary>text_image</summary>

I
R
O
</details>

(c)

习题7-11图

7-12 载流导线形状如图所示(图中直线部分导线延伸到无限远), 求点 O 的磁感强度 B.
7-13 如图所示,一个半径为 R 的无限长半圆柱面导体,沿长度方向的电流 I 在柱面上均匀分布,求半圆柱面轴线  $OO'$  上的磁感强度.
7-14 实验中常用的所谓亥姆霍兹线圈可在局部区域内产生一近似均匀磁场, 其装置简图如图所示. 一对完全相同、彼此平行的线圈, 它们的半径均为 $R$, 通过的电流均为 $I$, 且两线圈中电流的流向相同. 试证明: 当两线圈中心之间的距离 $d$ 等于线圈的半径 $R$ 时, 在两线圈中心连线的中点附近区域, 磁场可看成是均匀磁场.

![](images/page_337_image_2.webp)

<details>
<summary>text_image</summary>

z
R
O
y
I
x
I
</details>

(a)

![](images/page_337_image_4.webp)

<details>
<summary>text_image</summary>

z
R
O
y
I
x
I
y
</details>

(b)

![](images/page_337_image_6.webp)

<details>
<summary>text_image</summary>

z
R
O
y
I
x
I
</details>

(c)

习题7-12图

7-15 如图所示,载流长直导线的电流为 I,试求通过矩形面积的磁通量.

![](images/page_337_image_10.webp)

<details>
<summary>text_image</summary>

R
O
I
O'
</details>

习题7-13图

![](images/page_337_image_12.webp)

<details>
<summary>text_image</summary>

I
R
O
I
R
d
</details>

习题 7-14 图

![](images/page_337_image_14.webp)

<details>
<summary>text_image</summary>

I
l
d₁
d₂
</details>

习题7-15图

7-16 已知 $10\mathrm{mm}^2$ 裸铜线允许通过 $50\mathrm{A}$ 电流而不致导线过热，假设电流在导线横截面上均匀分布.求:（1）导线内、外磁感强度的分布；（2）导线表面的磁感强度.
7-17 有一同轴电缆,其尺寸如图所示.两导体中的电流均为 I,但电流的流向相反,导体的磁性可不考虑.试计算以下各处的磁感强度:(1)  $r<R_{1}$ ; (2)  $R_{1}<r<R_{2}$ ; (3)  $R_{2}<r<R_{3}$ ; (4)  $r>R_{3}$ .画出 B-r 图线.
7-18 如图所示, N 匝线圈均匀密绕在截面为长方形的中空环形骨架上, 求通入电流 I 后, 环内、外磁感强度的分布.

![](images/page_337_image_20.webp)

<details>
<summary>text_image</summary>

R₁
R₂
R₃
</details>

习题7-17图

![](images/page_337_image_22.webp)

<details>
<summary>text_image</summary>

R₁
R₂
</details>

习题7-18图

7-19 半径为 $R$ 的长直导体圆筒表面有一层均匀分布的面电流, 面电流绕轴线沿螺旋线流动, 其方向始终与轴线方向成 $\alpha$ 角. 设电流面密度为 $j$, 求长直导体圆筒轴线上的磁感强度.

7-20 电流 $I$ 均匀地流过半径为 $R$ 的圆形长直导线, 试计算单位长度导线中通过图中所示剖面的磁通量.

7-21 设电流均匀流过无限大导电平面, 其电流面密度为 j, 求导电平面两侧的磁感强度.

![](images/page_338_image_5.webp)

<details>
<summary>text_image</summary>

I
R
</details>

习题7-20图

7-22 设有两无限大平行载流平面, 它们的电流面密度均为 j, 电流流向相反, 求:
(1) 两载流平面之间的磁感强度; (2) 两载流平面之外空间的磁感强度.

7-23 氢原子可以看成电子在平面内绕核作匀速圆周运动的带电系统.已知电子电荷为-e,质量为 $m_{e}$ ,电子作圆周运动的角动量为L,求电子沿圆周轨道运动的轨道磁矩.

7-24 将一根带电导线弯成半径为 $R$ 的圆环, 电荷线密度为 $\lambda (\lambda >0)$, 圆环绕过圆心且与圆环面垂直的轴以角速度 $\omega$ 转动, 求轴线上任一点的磁感强度.

7-25 如图所示,两个点电荷  $q=+8.00\mu C, q'=-5.00\mu C$ . 某一时刻它们分别位于 M、N 点,速度分别为  $v=9.00\times10^{4}i\ m\cdot s^{-1}$  和  $v'=6.50\times10^{4}j\ m\cdot s^{-1}$ . 求此时点 O 的磁感强度.

\*7-26 如图所示, 半径为 $R$ 的圆片均匀带电, 电荷面密度为 $\sigma$, 令该圆片以角速度 $\omega$ 绕通过其中心且垂直于圆片的轴旋转. 求轴线上距圆片中心为 $x$ 处的点 $P$ 的磁感强度和旋转圆片的磁矩.

![](images/page_338_image_12.webp)

<details>
<summary>text_image</summary>

y
q
M
0.300 m
O
0.400 m
x
v'
N
q'
</details>

习题 7-25 图

![](images/page_338_image_14.webp)

<details>
<summary>text_image</summary>

ω
R
x
P
</details>

习题7-26图

7-27 在氢原子中, 设电子以轨道角动量  $L = h/2\pi$  绕质子作圆周运动, 其半径为  $a_{0} = 5.29 \times 10^{-11} \, m$ . 求质子所在处的磁感强度.

7-28 质子和电子以相同的速度垂直飞入磁感强度为 B 的匀强磁场中, 试求质子轨道半径与电子轨道半径之比.

7-29 如图所示, 在  $B=0.01\ T$  的均匀磁场中, 电子以  $v=10^{4}\ m\cdot s^{-1}$  的速度在磁场中通过点 A 运动, 电子运动速度和磁场 B 的夹角为  $30^{\circ}$ . 求电子的轨道半径和旋转频率.

![](images/page_338_image_19.webp)

<details>
<summary>text_image</summary>

B
v
A
130°
</details>

习题 7-29 图

7-30 已知地面上空某处地磁场的磁感强度 $B = 0.4 \times 10^{-4} \mathrm{T}$, 方向向北. 若宇宙射线中有一速度 $v = 5.0 \times 10^{7} \mathrm{~m} \cdot \mathrm{s}^{-1}$ 的质子垂直地面通过该处, 求: (1) 洛伦兹力的方向; (2) 洛伦兹力的大小, 并与该质子受到的万有引力相比较.

\*7-31 一个电荷 $q$ 以速度 $\pmb{v}$ 沿 $x$ 轴匀速运动 $(v \ll c)$, 某一时刻位于原点, 试验证它在空间产生的磁感强度 $\pmb{B}$ 与电场强度 $\pmb{E}$ 间的关系为 $B = \mu_0 \varepsilon_0 \pmb{v} \times \pmb{E}$. (注: 这一关系在 $v \to c$ 时也适用, 且由于 $\frac{1}{\sqrt{\mu_0 \varepsilon_0}} = c$, 有 $B = \frac{1}{c^2} \pmb{v} \times \pmb{E}$.)

7-32 试证明霍耳电场强度与恒定电场强度之比

$$
E _ {\mathrm{H}} / E _ {\mathrm{c}} = B / n e \rho
$$

式中  $\rho$  为材料的电阻率, n 为载流子的数密度.

7-33 霍耳效应可用来测量血流的速度,其原理如图所示.在动脉血管两侧分别安装电极并加以磁场.设血管直径为2.0 mm,磁感强度为0.080 T,毫伏表测出血管上下两端的电压为0.10 mV,则血流的速度为多大?

\*7-34 磁力可以用来输送导电液体,如液态金属、血液等,而不需要机械活动组件.如图所示是输送液态钠的管道,在长 $l = 2.00\mathrm{cm}$ 的部分加一横向磁场 $\pmb{B}$,其磁感强度为 $1.50\mathrm{T}$,同时在垂直于磁场和管道的方向加一电流,其电流密度为 $j$. (1) 证明在管内液体 $l$ 段两端由磁力产生的压强差为 $\Delta p = j l B$,此压强差将驱动液体沿管道流动;(2) 要在 $l$ 段两端产生 $1.00\mathrm{atm}(1\mathrm{atm} = 101325\mathrm{Pa})$ 的压强差,电流密度应为多大?

![](images/page_339_image_9.webp)

<details>
<summary>text_image</summary>

N
S
v
mV
</details>

习题7-33图

![](images/page_339_image_11.webp)

<details>
<summary>text_image</summary>

导电液体
l
j
B
</details>

习题7-34图

7-35 带电粒子在过饱和液体中运动会留下一串气泡, 显示出粒子运动的径迹. 设在气泡室中, 有一个质子垂直于磁场飞过, 留下一个半径为 $3.5 \mathrm{~cm}$ 的圆弧径迹, 测得磁感强度为 $0.20 \mathrm{T}$, 求此质子的动量和能量.

7-36 从太阳射来的速度为 $0.80 \times 10^{7} \mathrm{~m} \cdot \mathrm{s}^{-1}$ 的电子进入地球赤道上空高层范艾仑辐射带中，该处磁场为 $4.0 \times 10^{-7} \mathrm{T}$，此电子回转轨道半径为多少？若电子沿地球磁场的磁感线旋进到地磁北极附近，地磁北极附近磁场为 $2.0 \times 10^{-5} \mathrm{T}$，其轨道半径又为多少？

7-37 如图所示,一根长直导线载有电流  $I_{1}=30\ A$ , 矩形回路载有电流  $I_{2}=20\ A$ . 试计算作用在回路上的合力. 已知  $d=1.0\ cm, b=8.0\ cm, l=0.12\ m$ .

7-38 如图所示,在粗糙斜面上放有一长为 l 的木制圆柱,其上固定一平面绕组,共 N 匝.圆柱体的轴线位于绕组平面内,整个装置的质量为 m,处于磁感强度大小为 B、方向竖直向上的均匀磁场中.如果绕组的平面与斜面平行,那么当圆柱体静止在斜面上不动时通过回路的电流等于多少?

7-39 将一电流均匀分布的无限大载流平面放入磁感强度为  $B_{0}$  的均匀磁场中, 电流方向与磁场垂直, 放入后, 平面两侧磁场的磁感强度分别为  $B_{1}$  和  $B_{2}$ , 如图所示. 求该载流平面上单位面积所受的磁场力的大小和方向.

![](images/page_340_image_4.webp)

<details>
<summary>text_image</summary>

I₁
I₂
l
d
b
</details>

习题7-37图

![](images/page_340_image_6.webp)

<details>
<summary>text_image</summary>

B
m
l
B
N匝导线回路
</details>

习题 7-38 图

![](images/page_340_image_8.webp)

<details>
<summary>text_image</summary>

B₁
j
B₂
</details>

习题7-39图

7-40 在直径为 $1.0 \mathrm{~cm}$ 的铜棒上, 切割下一个圆盘. 设想这个圆盘的厚度只有一个原子线度那么大, 这样在圆盘上约有 $6.2 \times 10^{14}$ 个铜原子, 每个铜原子有 27 个电子, 每个电子的自旋磁矩为 $\mu_{\mathrm{e}} = 9.3 \times 10^{-24} \mathrm{~A} \cdot \mathrm{m}^{2}$. 我们假设所有电子的自旋磁矩方向都相同, 且平行于铜棒的轴线. 求: (1) 圆盘的磁矩; (2) 如果这磁矩是由圆盘上的电流产生的, 那么圆盘边缘上需要有多大的电流?

\*7-41 如图所示,一根长直同轴电缆内、外导体之间充满磁介质,磁介质的相对磁导率

为  $\mu_{\mathrm{r}}(\mu_{\mathrm{r}}>1)$ ，导体的磁化可以略去不计。电缆沿轴向有恒定电流 I 通过，内外导体上电流的方向相反。求:（1）空间各区域内的磁感强度和磁化强度； $^{*}$ （2）磁介质表面的磁化电流。

7-42 设长为 $L = 5.0 \mathrm{~cm}$, 截面积为 $S = 1.0 \mathrm{~cm}^2$ 的铁棒中所有铁原子的磁矩都沿轴向整齐排列, 且每个铁原子的磁矩 $m_0 = 1.8 \times 10^{-23} \mathrm{~A} \cdot \mathrm{m}^2$. 求: (1) 铁棒的磁矩; (2) 如果要使铁棒与磁感强度 $B_0 = 1.5 \mathrm{T}$ 的外磁场

![](images/page_340_image_14.webp)

<details>
<summary>text_image</summary>

R₁
R₂
R₃
</details>

习题7-41图

正交,需用多大的力矩?已知铁的密度  $\rho=7.8\ g\cdot cm^{-3}$ , 铁的摩尔质量  $M_{Fe}=55.85\ g\cdot mol^{-1}$ .

7-43 在实验室中,为了测试某种磁性材料的相对磁导率  $\mu_{r}$ , 常将这种材料做成截面为矩形的圆环形样品, 然后用漆包线绕成一螺绕环. 设圆环的平均周长为 0.10 m, 横截面积为  $0.50 \times 10^{-4} \, m^{2}$ , 线圈共绕了 200 匝. 当线圈通过 0.10 A 的电流时, 测得穿过圆环横截面的磁通量为  $6.0 \times 10^{-5} \, Wb$ , 求此时该材料的相对磁导率  $\mu_{r}$ .

\*7-44 一氧化氮(NO)是一种顺磁性介质,其分子磁矩的大小具有 $10^{-23}\mathrm{J / T}$ 的量级.设该种分子在温度为 $300\mathrm{K}$ 的环境,处于 $1.0\mathrm{T}$ 的外磁场中,试计算将一个NO分子的磁矩从与外磁场相反的方向转动到与外磁场相同的方向上,磁场所做的功的量级,并与分子的热运动动能的量级加以比较(根据热学知识,常温下NO分子的平均动能具有 $10^{-21}\mathrm{J}$ 的量级).