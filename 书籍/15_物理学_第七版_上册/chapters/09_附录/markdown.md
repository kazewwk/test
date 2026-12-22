## 附录一 矢量

矢量代数在物理学中是常用的数学工具,它可用较为简洁的数学语言表达某些物理量及其变化规律,这对加深理解物理量及物理定律的含义是很有帮助的.这里主要介绍矢量的概念,矢量的合成和分解,矢量的标积和矢积以及矢量的导数和积分.希望读者经常查阅本附录有关内容,以逐步掌握矢量的基本概念和计算方法.

## 一、标量和矢量

在基础物理学领域内,我们经常遇到两类物理量,一类是标量物理量(简称标量),如质量、时间、体积等,它们遵循通常的代数运算法则;另一类是矢量物理量(简称矢量),如位移、速度、力等,它们有方向,它们遵循矢量代数运算法则.

矢量通常用黑体字母 A 或带有箭号的字母  $\vec{A}$  来表示, 在作图时, 常用有向线段表示(图 1). 线段的长短按一定比例表示矢量的大小, 箭头的指向表示矢量的方向.

矢量的大小叫做矢量的模, 矢量 A 的模常用符号  $\left|A\right|$  表示. 如果有一个矢量, 其模与矢量 A 的模相等, 方向相反, 这时就可用 -A 来表示这个矢量.

如图 2 所示, 若把矢量 A 在空间平移, 则矢量 A 的大小和方向都不会因平移而改变. 矢量的这个性质称为矢量平移的不变性, 它是矢量的一个重要性质.

![](images/page_383_image_7.webp)

<details>
<summary>text_image</summary>

A
-A
</details>

图 1 矢量的图像表示

![](images/page_383_image_9.webp)

<details>
<summary>natural_image</summary>

Geometric diagram showing two parallelograms with dashed lines and labeled point A (no text or symbols beyond labels)
</details>

图 2 矢量平移

## 二、矢量合成的几何法

下面以质点在平面上的位移为例来说明矢量相加的法则.如图3所示,设一质点由点a移到点b,所经的位移为A,然后再从点b到点c的位移为B;而质点从点a直接到点c的位移为C.因此

$$
\boldsymbol {A} + \boldsymbol {B} = \boldsymbol {C} \tag {1}
$$

这就是矢量相加,也常叫做矢量相加的三角形法则:自矢量 A 的末端画出矢量 B,则自矢量 A 的始端到矢量 B 的末端画出矢量 C,C 就是 A 和 B 的合矢量.

利用矢量平移不变性, 可把图 3 中矢量 B 的始端平移到点 a, 这样, 点 a 就为 A、B 的交点(图 4). 从图 4 中可以看出, 矢量 A 和 B 相加的合矢量是以这两矢量为邻边的平行四边形对角线矢量 C. 这个方法叫做矢量相加的平行四边形法则. 要注意, 在画此平行四边形时, 矢量 A、B 和 C 的始端应共处于一点.

![](images/page_384_image_7.webp)

<details>
<summary>text_image</summary>

a
A
b
B
C
c
</details>

图 3 两矢量合成的三角形法则

![](images/page_384_image_9.webp)

<details>
<summary>text_image</summary>

d
A
c
B
C
α
φ
a
A
b
B
</details>

图 4 两矢量合成的平行四边形法则

合矢量的大小和方向,除了上述几何作图法外,还可由计算求得.在图4中,设 $\alpha$ 为矢量A和B之间小于 $\pi$ 的夹角,合矢量C与矢量A的夹角为 $\varphi$ .由图5可知

$$
C = \sqrt {A ^ {2} + B ^ {2} + 2 A B \cos \alpha} \tag {2a}
$$

$$
\varphi = \arctan \frac {B \sin \alpha}{A + B \cos \alpha} \tag {2b}
$$

合矢量 C 的大小和方向由式(2a)和式(2b)确定.

对于在同一平面上多矢量的相加,原则上可以逐次采用三角形法则进行,先求出其中两个矢量的合矢量,然后将该合矢量再与第三个矢量相加,求得三个矢量的合矢量……依此类推,即得到多个矢量合成时的多边形法则.如图6所示,或者从 A 矢量出发,首尾相接地依次画出 B、C、D 各矢量,然后由第一矢量 A 的始端到最后一个矢量 D 的末端连一有向线段 R,这个矢量 R 就是 A、B、C、D 四个矢量的合矢量.

![](images/page_384_image_16.webp)

<details>
<summary>text_image</summary>

C
B
Bsin α
φ
A
α
Bcos α
x
</details>

图 5 合矢量 C 的计算

![](images/page_384_image_18.webp)

<details>
<summary>text_image</summary>

Vector diagram showing two 3D vectors A, B, C and their resultant vector D, with labeled points and directional arrows.
</details>

图 6 同平面多矢量相加

## 三、矢量合成的解析法

## 1. 矢量在直角坐标轴上的分矢量和分量

若一个矢量 $A$ 在如图7所示的三维直角坐标系中，则它在 $x$ 轴、$y$ 轴和 $z$ 轴上的分矢量分别为 $A_{x}, A_{y}$ 和 $A_{z}$，于是有

$$
A = A _ {x} + A _ {y} + A _ {z}
$$

另外, 矢量 A 在 x、y 和 z 轴上的分量(即投影)分别为  $A_{x}$ 、 $A_{y}$  和  $A_{z}$ . 若以 i、j 和 k 分别表示 x、y 和 z 轴上的单位矢量, 则有

$$
A = A _ {x} i + A _ {y} j + A _ {z} k \tag {3}
$$

矢量 $A$ 的大小为

$$
A = \sqrt {A _ {x} ^ {2} + A _ {y} ^ {2} + A _ {z} ^ {2}}
$$

矢量 A 的方向由该矢量与 x、y 和 z 轴的夹角  $\alpha$ 、 $\beta$  和  $\gamma$  来确定，有

$$
\cos \alpha = \frac {A _ {x}}{A}, \quad \cos \beta = \frac {A _ {y}}{A}, \quad \cos \gamma = \frac {A _ {z}}{A}
$$

## 2. 矢量合成的解析法

运用矢量在直角坐标轴上的分量表示法, 可以使矢量加减运算简化. 设平面直角坐标系内有矢量 A 和 B, 它们与 x 轴的夹角分别为  $\alpha$  和  $\beta$  (图 8). 由图 8 可得, 矢量 A 和 B 在两坐标轴上的分量可分别表示为

$$
\left. \begin{array}{l} A _ {x} = A \cos \alpha \\ A _ {y} = A \sin \alpha \end{array} \right\} \quad \text {及} \quad \left. \begin{array}{l} B _ {x} = B \cos \beta \\ B _ {y} = B \sin \beta \end{array} \right\}
$$

![](images/page_385_image_16.webp)

<details>
<summary>text_image</summary>

z
A_z
k
γ
O
i
β
j
α
A_x
y
A_y
</details>

图 7 矢量在三维直角坐标轴上的分矢量

![](images/page_385_image_18.webp)

<details>
<summary>text_image</summary>

y
C
B
β
A
φ
α
O
Ay
Bx
Ax
x
By
</details>

图 8 两矢量合成的解析法

由图 8 可以看出, 合矢量 C 在两坐标轴上的分量  $C_{x}$  和  $C_{y}$  与矢量 A、B 的分量之间的关系为

$$
\left. \begin{array}{l} C _ {x} = A _ {x} + B _ {x} \\ C _ {y} = A _ {y} + B _ {y} \end{array} \right\} \tag {4}
$$

矢量 C 的大小和方向由下列两式确定:

$$
\left. \begin{array}{l} C = \sqrt {C _ {x} ^ {2} + C _ {y} ^ {2}} \\ \varphi = \arctan \frac {C _ {y}}{C _ {x}} \end{array} \right\} \tag {5}
$$

## 四、矢量的标积和矢积

在物理学中,经常遇到不同矢量的乘积.矢量乘积常见的有两种,一种是标积(或称点积、点乘),一种是矢积(或称叉积、叉乘).

## 1. 矢量的标积

设两矢量 A 和 B 之间小于  $180^{\circ}$  的夹角为  $\alpha$ ，矢量 A 和 B 的标积用符号  $A \cdot B$  表示，并定义

$$
\boldsymbol {A} \cdot \boldsymbol {B} = A B \cos \alpha \tag {6}
$$

即矢量 A 和 B 的标积是矢量 A 和 B 的大小及它们夹角  $\alpha$  余弦的乘积, 为一个标量. 由图 9 可见,  $A \cdot B$  也相当于 A 的大小与 B 沿 A 方向分量的乘积 (或相当于 B 的大小与 A 沿 B 方向分量的乘积). 当 A 与 B 同向时  $(\alpha = 0^{\circ})$ ,  $A \cdot B = AB$ ; 当 A 与 B 反向时  $(\alpha = 180^{\circ})$ ,  $A \cdot B = -AB$ ; 当 A 与 B 互相垂直时  $(\alpha = 90^{\circ})$ ,  $A \cdot B = 0$ .

从标积的定义可以得到标积的如下性质:

(1) 标积遵守交换律, 即

$$
\boldsymbol {A} \cdot \boldsymbol {B} = A B \cos \alpha = B A \cos \alpha = \boldsymbol {B} \cdot \boldsymbol {A}, \tag {7}
$$

(2) 标积遵守分配律, 即

$$
(A + B) \cdot C = A \cdot C + B \cdot C \tag {8}
$$

在平面直角坐标系中, 若有两个矢量 A 和 B, 它们分别为

$$
A = A _ {x} i + A _ {y} j + A _ {z} k, \quad B = B _ {x} i + B _ {y} j + B _ {z} k
$$

![](images/page_386_image_19.webp)

<details>
<summary>text_image</summary>

B
α
Bcos α
A·B=ABcos α
α=0°
A·B=AB
α=180°
A·B=-AB
α=90°
A·B=0
α
</details>

图 9 两矢量的夹角与它们标积的关系

利用上述标积的性质,可得  $i \cdot i = j \cdot j = k \cdot k = 1$ ,  $i \cdot j = j \cdot i = i \cdot k = k \cdot i = k \cdot j = j \cdot k = 0$ , 则 A、B 的标积为

$$
A \cdot B = A _ {x} B _ {x} + A _ {y} B _ {y} + A _ {z} B _ {z} \tag {9}
$$

## 2. 矢量的矢积

设两矢量 A 和 B 之间小于  $180^{\circ}$  的夹角为  $\alpha$ ，矢量 A 和 B 的矢积用符号  $A \times B$  表示，并定义它为另一矢量 C，即

$$
C = A \times B \tag {10}
$$

矢量 C 的大小为

$$
C = A B \sin \alpha \tag {11}
$$

矢量 C 的方向垂直于 A 和 B 所在的平面, 其指向可用右手螺旋定则确定. 如图 10 所示, 当右手四指从 A 经小于  $180^{\circ}$  的角转向 B 时, 右手拇指的指向 (即右螺旋前进的方向) 就是 C 的方向. 如果以 A 和 B 构成平行四边形的邻边, 则 C 是这样一个矢量, 它垂直于四边形所在的平面, 且其指向代表着此平面的正法线方向, 而它的大小则等于平行四边形的面积.

![](images/page_387_image_10.webp)

图 10 矢量 A 和 B 的矢积

从矢积的定义可以得到矢积的如下性质:

（1）由于 $A \times B$ 的大小 $AB\sin \alpha$ 与 $B \times A$ 的大小 $BA\sin \alpha$ 相同，但 $A \times B$ 和 $B \times A$ 的方向相反，因此

$$
A \times B = - B \times A \tag {12}
$$

即矢量的矢积不遵守交换律.

(2) 如果矢量 A 和 B 是平行或反平行, 即它们之间的夹角  $\alpha$  为  $0^{\circ}$  或  $180^{\circ}$  时, 由于  $\sin \alpha = 0$ , 所以  $A \times B = 0$ .

(3) 矢积遵守分配律, 即

$$
C \times (A + B) = C \times A + C \times B \tag {13}
$$

利用 $i \times i = 0, i \times j = k, i \times k = -j$，以及相应的项，可得

$$
\begin{array}{l} A \times B = (A _ {x} i + A _ {y} j + A _ {z} k) \times (B _ {x} i + B _ {y} j + B _ {z} k) \\ = (A _ {y} B _ {z} - A _ {z} B _ {y}) i + (A _ {z} B _ {x} - A _ {x} B _ {z}) j + (A _ {x} B _ {y} - A _ {y} B _ {x}) k \tag {14a} \\ \end{array}
$$

上式还可写成行列式:

$$
\boldsymbol {A} \times \boldsymbol {B} = \left| \begin{array}{c c c} \boldsymbol {i} & \boldsymbol {j} & \boldsymbol {k} \\ A _ {x} & A _ {y} & A _ {z} \\ B _ {x} & B _ {y} & B _ {z} \end{array} \right| \tag {14b}
$$

## 五、矢量的导数和积分

## 1. 矢量的导数

在直角坐标系中有一个矢量 A，它仅是时间的函数。随着时间的流逝，矢量 A 的大小和方向都在改变。设在时刻 t，该矢量为  $A_{1}(t)$ ，在时刻  $t+\Delta t$ ，该矢量为  $A_{2}(t+\Delta t)$ 。那么在  $\Delta t$  时间间隔内，其增量为

$$
\Delta A = A _ {2} (t + \Delta t) - A _ {1} (t)
$$

当  $\Delta t \rightarrow 0$  时,  $\Delta A / \Delta t$  的极限值为

$$
\lim _ {\Delta t \to 0} \frac {\Delta A}{\Delta t} = \frac {\mathrm{d} A}{\mathrm{d} t} \tag {15}
$$

式中 $\frac{\mathrm{d}A}{\mathrm{d}t}$ 为矢量 $A$ 对时间 $t$ 的导数. 在一般情况下, 矢量 $A$ 不仅是时间 $t$ 的函数, 还可以是坐标 $x, y, z$ 等的函数, 即是一个多元函数. 关于多元函数的求导, 请参阅相关数学书籍.

矢量函数的导数常用其分量函数的导数来表示.在直角坐标系上,矢量A的导数可表示为

$$
\frac {\mathrm{d} \boldsymbol {A}}{\mathrm{d} t} = \frac {\mathrm{d} A _ {x}}{\mathrm{d} t} \boldsymbol {i} + \frac {\mathrm{d} A _ {y}}{\mathrm{d} t} \boldsymbol {j} + \frac {\mathrm{d} A _ {z}}{\mathrm{d} t} \boldsymbol {k} \tag {16}
$$

利用矢量导数的公式可以证明下列公式:

(1) $\frac{\mathrm{d}}{\mathrm{d}t} (\mathbf{A} + \mathbf{B}) = \frac{\mathrm{d}\mathbf{A}}{\mathrm{d}t} +\frac{\mathrm{d}\mathbf{B}}{\mathrm{d}t}$
(2) $\frac{\mathrm{d}(CA)}{\mathrm{d}t} = C\frac{\mathrm{d}A}{\mathrm{d}t}$ ( $C$ 为常数)
(3) $\frac{\mathrm{d}}{\mathrm{d}t} (\boldsymbol {A} \cdot \boldsymbol {B}) = \boldsymbol {A} \cdot \frac{\mathrm{d}\boldsymbol{B}}{\mathrm{d}t} +\boldsymbol{B} \cdot \frac{\mathrm{d}\boldsymbol{A}}{\mathrm{d}t}$
(4) $\frac{\mathrm{d}}{\mathrm{d}t} (\boldsymbol {A}\times \boldsymbol {B}) = \boldsymbol {A}\times \frac{\mathrm{d}\boldsymbol{B}}{\mathrm{d}t} +\frac{\mathrm{d}\boldsymbol{A}}{\mathrm{d}t}\times \boldsymbol {B}$

## 2. 矢量的积分

矢量函数的积分是很复杂的.下面举两个简单的例子.

设 A 和 B 均在同一平面直角坐标系中，且  $\frac{dB}{dt}=A$ 。于是，有

$$
\mathrm{d} B = A \mathrm{d} t
$$

对上式积分并略去积分常数,得

$$
\mathcal {B} = \int A \mathrm{d} t = \int (A _ {x} i + A _ {y} j) \mathrm{d} t
$$

即 $B = \left(\int A_{x}\mathrm{d}t\right)i + \left(\int A_{y}\mathrm{d}t\right)j$ (17)

式中 $B_{x} = \int A_{x}\mathrm{d}t,\quad B_{y} = \int A_{y}\mathrm{d}t$

如果矢量 A 沿如图 11 所示的曲线变化，那么

$$
\int A \cdot \mathrm{d} s
$$

为该矢量沿此曲线的线积分.因为

$$
A = A _ {x} i + A _ {y} j + A _ {z} k
$$

$$
\mathrm{d} s = \mathrm{d} x i + \mathrm{d} y j + \mathrm{d} z k
$$

![](images/page_389_image_12.webp)

<details>
<summary>text_image</summary>

ds
A
A
</details>

图 11 矢量的线积分

所以

$$
\int A \cdot \mathrm{d} s = \int \left(A _ {x} i + A _ {y} j + A _ {z} k\right) \cdot (\mathrm{d} x i + \mathrm{d} y j + \mathrm{d} z k)
$$

由于 $i \cdot i = j \cdot j = k \cdot k = 1, i \cdot j = j \cdot k = k \cdot i = 0$，因此可得

$$
\int A \cdot \mathrm{d} s = \int A _ {x} \mathrm{d} x + \int A _ {y} \mathrm{d} y + \int A _ {z} \mathrm{d} z \tag {18}
$$

若上式中的 A 为力, ds 为元位移, 则式(18)就是变力做功的计算式, 读者将在第三章中见到.

## 附录二 我国法定计量单位和国际单位制(SI)

1985年9月6日,我国第六届全国人民代表大会常务委员会第十二次会议通过了《中华人民共和国计量法》,这一法律明确宣布我国实行法定计量单位制度.国际单位制计量单位和国家选定的其他计量单位,为我国法定计量单位.2018年第二十六届国际计量大会通过的“关于修订国际单位制的1号决议”将国际单位制的七个基本单位全部改为由常数定义.此决议自2019年5月20日(世界计量日)起生效.本书选用我国法定计量单位,为此对国际单位制择要予以介绍.

## 一、国际单位制的基本单位

| 量的名称 | 单位名称 | 单位符号 | 定义 |
| --- | --- | --- | --- |
| 时间 | 秒 | s | 当铯频率$\Delta\nu_{Cs}$,也就是铯-133原子不受干扰的基态超精细跃迁频率,以单位Hz即$s^{-1}$表示时,将其固定数值取为9192631770米定义秒. |
| 长度 | 米 | m | 当真空中光速c以单位$m·s^{-1}$表示时,将其固定数值取为299792458来定义米,其中秒用$\Delta\nu_{Cs}$定义. |
| 质量 | 千克(公斤) | kg | 当普朗克常量h以单位J·s即$kg·m^{2}·s^{-1}$表示时,将其固定数值取为6.626070$15×10^{-34}$来定义千克,其中米和秒用c和$\Delta\nu_{Cs}$定义. |
| 电流 | 安[培] | A | 当元电荷e以单位C即A·s表示时,将其固定数值取为1.602176$634×10^{-19}$来定义安培,其中秒用$\Delta\nu_{Cs}$定义. |
| 热力学温度 | 开[尔文] | K | 当玻耳兹曼常量$k$以单位$J \cdot K^{-1}$即$kg \cdot m^{2} \cdot s^{-2} \cdot K^{-1}$表示时,将其固定数值取为$1.380649 \times 10^{-23}$来定义开尔文,其中千克、米和秒用$h$、$c$和$\Delta\nu_{Cs}$定义. |
| 物质的量 | 摩[尔] | mol | 1 mol精确包含$6.02214076 \times 10^{23}$个基本单位.该数称为阿伏伽德罗数,为以单位$mol^{-1}$表示的阿伏伽德罗常量$N_{A}$的固定数值.一个系统的物质的量,符号$n$,是该系统包含的特定基本单元数的量度.基本单元可以是原子、分子、离子、电子及其他任意粒子或粒子的特定组合. |
| 发光强度 | 坎[德拉] | cd | 当频率为$540 \times 10^{12}$Hz的单色辐射的光视效能$K_{cd}$以单位$lm \cdot W^{-1}$即$cd \cdot sr \cdot W^{-1}$或$cd \cdot sr \cdot kg^{-1} \cdot m^{-2} \cdot s^{3}$表示时,将其固定数值取为683来定义坎德拉,其中千克、米、秒分别用$h$、$c$和$\Delta\nu_{Cs}$定义. |

注:① 去掉方括号时为单位名称的全称,去掉方括号中的字时即为单位名称的简称;无方括号的单位名称,简称与全称同.

② 圆括号中的名称与它前面的名称是同义词.

## 二、国际单位制中包括辅助单位在内的具有专门名称的导出单位

| 量的名称 | 单位名称 | 单位符号 | 用其他SI单位表示 | 用SI基本单位表示 |
| --- | --- | --- | --- | --- |
| [平面]角 | 弧度 | rad |  |  |
| 立体角 | 球面度 | sr |  |  |
| 频率 | 赫[兹] | Hz |  | $s^{-1}$ |
| 力 | 牛[顿] | N |  | $m \cdot kg \cdot s^{-2}$ |
| 压强,应力 | 帕[斯卡] | Pa | $N \cdot m^{-2}$ | $m^{-1} \cdot kg \cdot s^{-2}$ |
| 能[量],功,热量 | 焦[耳] | J | $N \cdot m$ | $m^{2} \cdot kg \cdot s^{-2}$ |
| 功率,辐[射能]通量 | 瓦[特] | W | $J \cdot s^{-1}$ | $m^{2} \cdot kg \cdot s^{-3}$ |
| 电荷[量] | 库[仑] | C |  | A·s |
| 电势,电压,电动势 | 伏[特] | V | $W \cdot A^{-1}$ | $m^{2} \cdot kg \cdot s^{-3} \cdot A^{-1}$ |
| 电容 | 法[拉] | F | $C \cdot V^{-1}$ | $m^{-2} \cdot kg^{-1} \cdot s^{4} \cdot A^{2}$ |
| 电阻 | 欧[姆] | Ω | $V \cdot A^{-1}$ | $m^{2} \cdot kg \cdot s^{-3} \cdot A^{-2}$ |
| 电导 | 西[门子] | S | $A \cdot V^{-1}$ | $m^{-2} \cdot kg^{-1} \cdot s^{3} \cdot A^{2}$ |
| 磁通[量] | 韦[伯] | Wb | $V \cdot s$ | $m^{2} \cdot kg \cdot s^{-2} \cdot A^{-1}$ |
| 磁感应强度,磁通[量]密度 | 特[斯拉] | T | $Wb \cdot m^{-2}$ | $kg \cdot s^{-2} \cdot A^{-1}$ |
| 电感 | 亨[利] | H | $Wb \cdot A^{-1}$ | $m^{2} \cdot kg \cdot s^{-2} \cdot A^{-2}$ |
| 摄氏温度 | 摄氏度 | °C |  | K |
| 光通量 | 流[明] | lm |  | cd·sr |
| [光]照度 | 勒[克斯] | lx | $lm \cdot m^{-2}$ | $m^{-2} \cdot cd \cdot sr$ |
| [放射性]活度 | 贝可[勒尔] | Bq |  | $s^{-1}$ |
| 吸收剂量 | 戈[瑞] | Gy | $J \cdot kg^{-1}$ | $m^{2} \cdot s^{-2}$ |
| 剂量当量 | 希[沃特] | Sv | $J \cdot kg^{-1}$ | $m^{2} \cdot s^{-2}$ |

## 三、可与国际单位制单位并用的我国法定计量单位

<table><tr><td>量的名称</td><td>单位名称</td><td>单位符号</td><td>与SI单位的关系</td></tr><tr><td rowspan="3">时间</td><td>分</td><td>min</td><td>1 min=60 s</td></tr><tr><td>[小]时</td><td>h</td><td>1 h=60 min=3 600 s</td></tr><tr><td>日(天)</td><td>d</td><td>1 d=24 h=86 400 s</td></tr><tr><td rowspan="3">[平面]角</td><td>度</td><td>°</td><td> $1^{\circ}=(\pi/180)rad$ </td></tr><tr><td>[角]分</td><td>'</td><td> $1'=(1/60)^{\circ}=(\pi/10\ 800)rad$ </td></tr><tr><td>[角]秒</td><td>"</td><td> $1''=(1/60)'=(\pi/648\ 000)rad$ </td></tr><tr><td>体积</td><td>升</td><td>L,l</td><td> $1 L=1 dm^{3}=10^{-3}m^{3}$ </td></tr><tr><td rowspan="2">质量</td><td>吨</td><td>t</td><td> $1\mathrm{t} = {10}^{3}\mathrm{\;{kg}}$ </td></tr><tr><td>原子质量单位</td><td>u</td><td> $1\mathrm{u} \approx {1.66053906660} \times {10}^{-{27}}\mathrm{\;{kg}}$ </td></tr><tr><td>旋转速度</td><td>转每分</td><td>r/min</td><td> $1\mathrm{r}/\mathrm{{min}} = (1/{60}){\mathrm{\;s}}^{-1}$ </td></tr><tr><td>长度</td><td>海里</td><td>n mile</td><td> $1\mathrm{n mile} = 1852\mathrm{\;m}$ (只用于航行)</td></tr><tr><td>速度</td><td>节</td><td>kn</td><td> $1\mathrm{{kn}} = 1\mathrm{n mile}/\mathrm{h} = (1852/3600)\mathrm{\;m}/\mathrm{s}$ (只用于航行)</td></tr><tr><td>能[量]</td><td>电子伏</td><td>eV</td><td> $1\mathrm{{eV}} \approx {1.602176634} \times {10}^{-{19}}\mathrm{\;J}$ </td></tr><tr><td>级差</td><td>分贝</td><td>dB</td><td></td></tr><tr><td>线密度</td><td>特[克斯]</td><td>tex</td><td> $1\mathrm{{tex}} = {10}^{-6}\mathrm{\;{kg}}/\mathrm{m}$ </td></tr><tr><td>面积</td><td>公顷</td><td> ${\mathrm{{hm}}}^{2}$ </td><td> $1\mathrm{\;{hm}}^{2} = {10}^{4}{\mathrm{\;m}}^{2}$ </td></tr></table>

四、国际单位制倍数单位的词头

| 因数 | 词头名称 | 词头符号 | 因数 | 词头名称 | 词头符号 |
| --- | --- | --- | --- | --- | --- |
| $10^{24}$ | 尧[它] | Y | $10^{-1}$ | 分 | d |
| $10^{21}$ | 泽[它] | Z | $10^{-2}$ | 厘 | c |
| $10^{18}$ | 艾[可萨] | E | $10^{-3}$ | 毫 | m |
| $10^{15}$ | 拍[它] | P | $10^{-6}$ | 微 | μ |
| $10^{12}$ | 太[拉] | T | $10^{-9}$ | 纳[诺] | n |
| $10^9$ | 吉[咖] | G | $10^{-12}$ | 皮[可] | p |
| $10^6$ | 兆 | M | $10^{-15}$ | 飞[母托] | f |
| $10^3$ | 千 | k | $10^{-18}$ | 阿[托] | a |
| $10^2$ | 百 | h | $10^{-21}$ | 仄[普托] | z |
| $10^1$ | 十 | da | $10^{-24}$ | 幺[科托] | y |

# 附录三 空气、水、地球、月球、太阳系的一些常用数据

空气和水的一些常用数据(在  $20\;^{\circ}C$ 、 $1.013\times10^{5}\;Pa$  时)

|  | 空气 | 水 |
| --- | --- | --- |
| 密度 | $1.20 \text{ kg} \cdot \text{m}^{-3}$ | $1.00 \times 10^{3} \text{ kg} \cdot \text{m}^{-3}$ |
| 比热容 | $1.00 \times 10^{3} \text{ J} \cdot \text{kg}^{-1} \cdot \text{K}^{-1}$ | $4.18 \times 10^{3} \text{ J} \cdot \text{kg}^{-1} \cdot \text{K}^{-1}$ |
| 声速 | $343 \text{ m} \cdot \text{s}^{-1}$ | $1.48 \times 10^{3} \text{ m} \cdot \text{s}^{-1}$ |

有关地球和月球的一些常用数据

|  | 地球 | 月球 |
| --- | --- | --- |
| 平均轨道半径 | $1\mathrm{{AU}} = {1.50} \times {10}^{11}\mathrm{\;m}$ | ${3.84} \times {10}^{8}\mathrm{\;m}$ |
| 轨道周期 | $1\mathrm{a} = {365.26}\mathrm{\;d}$ | ${27.32}\mathrm{\;d}$ |
| 赤道半径 | ${R}_{\mathrm{E}} = {6.38} \times {10}^{6}\mathrm{\;m}$ | ${1.74} \times {10}^{6}\mathrm{\;m}$ |
| 质量 | ${m}_{\mathrm{E}} = {5.97} \times {10}^{24}\mathrm{\;{kg}}$ | ${7.35} \times {10}^{22}\mathrm{\;{kg}}$ |
| 密度 | ${\rho }_{\mathrm{E}} = {5.52} \times {10}^{3}\mathrm{\;{kg}} \cdot {\mathrm{m}}^{-3}$ | ${3.35} \times {10}^{3}\mathrm{\;{kg}} \cdot {\mathrm{m}}^{-3}$ |

有关太阳系的一些常用数据

| 天体 | 平均轨道半径/AU | 轨道周期/a | 赤道半径/$R_{E}$ | 质量/$m_{E}$ |
| --- | --- | --- | --- | --- |
| 太阳 |  |  | 109.2 | $3.33 \times 10^{5}$ |
| 水星 | 0.39 | 0.24 | 0.38 | 0.06 |
| 金星 | 0.72 | 0.62 | 0.95 | 0.81 |
| 地球 | 1.00 | 1.00 | 1.00 | 1.00 |
| 火星 | 1.52 | 1.88 | 0.53 | 0.11 |
| 木星 | 5.20 | 11.86 | 11.19 | 317.89 |
| 土星 | 9.54 | 29.46 | 9.46 | 95.18 |
| 天王星 | 19.19 | 84.01 | 3.98 | 14.54 |
| 海王星 | 30.06 | 164.80 | 3.81 | 17.13 |

## 附录四 希腊字母

| 小写 | 大写 | 英文名称 | 小写 | 大写 | 英文名称 |
| --- | --- | --- | --- | --- | --- |
| $\alpha$ | A | alpha | $\nu$ | N | nu |
| $\beta$ | B | beta | $\xi$ | $\Xi$ | xi |
| $\gamma$ | $\Gamma$ | gamma | o | O | omicron |
| $\delta$ | $\Delta$ | delta | $\pi$ | $\Pi$ | pi |
| $\varepsilon$ | E | epsilon | $\rho$ | P | rho |
| $\zeta$ | Z | zeta | $\sigma$ | $\Sigma$ | sigma |
| $\eta$ | H | eta | $\tau$ | T | tau |
| $\theta$ | $\Theta$ | theta | $\upsilon$ | $\Upsilon$ | upsilon |
| $\iota$ | I | iota | $\varphi(\phi)$ | $\Phi$ | phi |
| $\kappa$ | K | kappa | $\chi$ | X | chi |
| $\lambda$ | $\Lambda$ | lambda | $\psi$ | $\Psi$ | psi |
| $\mu$ | M | mu | $\omega$ | $\Omega$ | omega |

## 附录五 常用物理学常量

| 物理量 | 符号 | 数值 | 单位 | 相对标准不确定度 |
| --- | --- | --- | --- | --- |
| 真空中的光速 | c | 299 792 458 | m·s-1 | 精确 |
| 普朗克常量 | h | 6.626 070 15×10-34 | J·s | 精确 |
| 约化普朗克常量 | h/2π | 1.054 571 817···×10-34 | J·s | 精确 |
| 元电荷 | e | 1.602 176 634×10-19 | C | 精确 |
| 阿伏伽德罗常量 | NA | 6.022 140 76×1023 | mol-1 | 精确 |
| 摩尔气体常量 | R | 8.314 462 618··· | J·mol-1·K-1 | 精确 |
| 玻耳兹曼常量 | k | 1.380 649×10-23 | J·K-1 | 精确 |
| 理想气体的摩尔体积(标准状态下) | Vm | 22.413 969 54···×10-3 | m3·mol-1 | 精确 |
| 斯特藩-玻耳兹曼常量 | σ | 5.670 374 419···10-8 | W·m-2·K-4 | 精确 |
| 维恩位移定律常量 | b | 2.897 771 955×10-3 | m·K | 精确 |
| 引力常量 | G | 6.674 30(15)×10-11 | m3·kg-1·s-2 | 2.2×10-5 |
| 真实磁导率 | μ0 | 1.256 637 062 12(19)×10-6 | N·A-2 | 1.5×10-10 |
| 真空电容率 | ε0 | 8.854 187 812 8(13)×10-12 | F·m-1 | 1.5×10-10 |
| 电子质量 | me | 9.109 383 701 5(28)×10-31 | kg | 3.0×10-10 |
| 电子荷质比 | -e/me | -1.758 820 010 76(53)×1011 | C·kg-1 | 3.0×10-10 |
| 质子质量 | mp | 1.672 621 923 69(51)×10-27 | kg | 3.1×10-10 |
| 中子质量 | mn | 1.674 927 498 04(95)×10-27 | kg | 5.7×10-10 |
| 里德伯常量 | R∞ | 1.097 373 156 816 0(21)×107 | m-1 | 1.9×10-12 |
| 精细结构常数 | $\alpha$ | 7.297 352 569 3(11)$\times 10^{-3}$ |  | $1.5\times 10^{-10}$ |
| 精细结构常数的倒数 | $\alpha^{-1}$ | 137.035 999 084(21) |  | $1.5\times 10^{-10}$ |
| 玻尔磁子 | $\mu_{\text{B}}$ | $9.274\ 010\ 078\ 3(28)\times 10^{-24}$ | $\text{J} \cdot \text{T}^{-1}$ | $3.0\times 10^{-10}$ |
| 核磁子 | $\mu_{\text{N}}$ | $5.050\ 783\ 746\ 1(15)\times 10^{-27}$ | $\text{J} \cdot \text{T}^{-1}$ | $3.1\times 10^{-10}$ |
| 玻尔半径 | $\alpha_{0}$ | $5.291\ 772\ 109\ 03(80)\times 10^{-11}$ | m | $1.5\times 10^{-10}$ |
| 康普顿波长 | $\lambda_{\text{C}}$ | $2.426\ 310\ 238\ 67(73)\times 10^{-12}$ | m | $3.0\times 10^{-10}$ |
| 原子质量常量 | $m_{\text{u}}$ | $1.660\ 539\ 066\ 60(50)\times 10^{-27}$ | kg | $3.0\times 10^{-10}$ |

注:表中数据为国际科学联合会理事会科学技术数据委员会(CODATA)2018年的国际推荐值.