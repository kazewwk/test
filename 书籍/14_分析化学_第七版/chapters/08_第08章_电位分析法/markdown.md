# 第8章 电位分析法 Potentiometry

## § 8-1 概述

电分析化学法(electroanalytical methods)是分析化学的一个重要组成部分。它是应用电化学的基本原理和技术,研究在化学电池内发生的特定现象,利用物质的组成及含量与电池的电学量,如电导、电位、电流、电荷量等有一定的关系而建立起来的一类分析方法。

电分析化学法的特点是灵敏度、选择性和准确度都较高，被分析物质的最低量接近 $10^{-12}$ mol数量级。随着电子技术的发展，自动化技术、遥控技术等在电分析化学中的应用逐渐发展起来，微电极的成功研究，为在生物体内实时（real time）监控提供了可能。电分析化学在科学研究和生产控制中起着重要的作用。

根据测量的电学参数不同,电分析化学法主要分为电位分析法、电解和库仑分析法、伏安分析法、电导分析法等。本章讨论电位分析法。

电位分析法包括电位测定法和电位滴定法。电位测定法是通过测定含有待测溶液的化学电池的电动势，进而求得溶液中待测组分含量的方法。通常在待测电解质溶液中，插入两支性能不同的电极，用导线相连组成化学电池，利用电池电动势与试液中离子活度之间一定的数量关系，从而测得离子的活度，如用玻璃电极测定溶液中 $H^{+}$ 的活度 $a_{H^{+}}$ ，用离子选择性电极测定各种阴离子或阳离子的活度等。电位滴定法是通过测量滴定过程中电池电动势的变化来确定滴定终点的滴定分析法，可用于酸碱、氧化还原等各类滴定反应终点的确定。此外，电位滴定法还可用来测定电对的条件电极电位、酸碱的解离常数、配合物的稳定常数等。

电位分析法的关键是如何准确测定电极电位值。利用电极电位值与其相应的离子活度遵守能斯特(Nernst)方程式就可达到测定离子活度的目的。

如将一金属片浸入该金属离子的水溶液中,在金属和溶液两相界面间产生了扩散双电层,产生一个电位差,称之为电极电位,其大小可用能斯特方程式描述:

$$
\varphi_ {\mathrm{M} ^ {z +} / \mathrm{M}} = \varphi_ {\mathrm{M} ^ {z +} / \mathrm{M}} ^ {\ominus} + \frac {R T}{z F} \mathrm{ln} a _ {\mathrm{M} ^ {z +}} \tag {8-1}
$$

式中， $a_{\mathrm{M}^{z + }}$ 为 $\mathbf{M}^{z + }$ 的活度，溶液浓度很小时可用 $\mathbf{M}^{z + }$ 的浓度代替活度。由式(8-1)看来似乎只要测量出单支电极的电位 $\varphi_{\mathrm{M}^{z + } / \mathrm{M}}$ ，就可确定 $\mathbf{M}^{z + }$ 的活度了，实际上这是不可能的。在电位分析中需要用一支电极电位随待测离子活度不同而变化的电极（称为指示电极，indicator electrode）与一支电极电位与被测物无关、其数值恒定的电极（称为参比电极，reference electrode）和待测溶液组成工作电池。设电池为

$$
\mathrm{M} \mid \mathrm{M} ^ {z +} \parallel \text {参比电极}
$$

习惯上把正极写在右边,负极写在左边 $^{①}$ ,用 E 表示电池电动势(electromotive force),则

$$
E = \varphi_ {(+)} - \varphi_ {(-)} + \varphi_ {\mathrm{L}}
$$

式中， $\varphi_{(+)}$ 为电位较高的正极的电极电位； $\varphi_{(-)}$ 为电位较低的负极的电极电位； $\varphi_{L}$ 为液体接界电位，其值很小，可以忽略 $^{②}$ ，故

$$
E = \varphi_ {\mathrm{参比}} - \varphi_ {\mathrm{M} ^ {z +} / \mathrm{M}} = \varphi_ {\mathrm{参比}} - \varphi_ {\mathrm{M} ^ {z +} / \mathrm{M}} ^ {\ominus} - \frac {R T}{z F} \ln a _ {\mathrm{M} ^ {z +}} \tag {8-2}
$$

式中， $\varphi_{参比}$  表示参比电极的电极电位。

式(8-2)中  $\varphi_{参比}$  和  $\varphi_{M^{z+}/M}^{\ominus}$  在温度一定时,都是常数。只要测出电池电动势 E,就可求得  $a_{M^{z+}}$ ,这种方法即为电位测定法。

若  $M^{z+}$  是被滴定的离子，在滴定过程中，电极电位  $\varphi_{M^{z+}/M}$  将随  $a_{M^{z+}}$  变化而变化，E 也随之不断变化。在化学计量点附近， $a_{M^{z+}}$  将发生突变，相应的 E 也有较大的变化。通过测量 E 的变化就可以确定滴定终点，这种方法称为电位滴定法。

电位分析法中,常使用两电极(指示电极和参比电极)系统进行测量。参比电极和指示电极有很多种,下面将分别介绍。应当指出,某一电极是作为指示电极还是参比电极不是绝对的,在一定条件下可用作参比电极,在另一种情况下,又可用作指示电极。

## § 8-2 参比电极

参比电极是测量电池电动势、计算电极电位的基准。因此要求它的电极电位已知且恒定，在测量过程中，即使有微小电流（约  $10^{-8}$  A 或更小）通过，仍能保持不变,它与不同的测试溶液间的液体接界电位差异很小,数值很低(1\~2 mV),可以忽略不计,并且容易制作,使用寿命长。标准氢电极(standard hydrogen electrode,简写为SHE)是最精确的参比电极,是参比电极的一级标准,它的电位值规定在任何温度下都是0 V。用标准氢电极与另一电极组成电池,测得的电池两极的电位差值即是另一电极的电极电位。但是标准氢电极制作麻烦,氢气的净化、压力的控制等难以满足要求,而且铂黑容易中毒,因此直接用SHE作参比电极很不方便,实际工作中常用的参比电极有甘汞电极、银-氯化银电极、硫酸亚汞电极等。

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 参比电极可作正极，也可作负极，视两个电极电位的高低而定。</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 参考 §8-3。</span></small>

## 甘汞电极

甘汞电极(calomel electrode)是金属汞和  $Hg_{2}Cl_{2}$  及 KCl 溶液组成的电极,如图 8-1 所示。

![](images/page_219_image_5.webp)

<details>
<summary>text_image</summary>

导线
铂丝
汞
甘汞+汞
多孔物质
内部电极
1
2
3
4
5
6
3
</details>

图 8-1 甘汞电极

1—导线；2—绝缘套；3—橡胶帽；4—内部电极；5—饱和 KCl 溶液；6—多孔物质

其半电池组成为

$$
\mathrm{Hg,Hg_2Cl_2(固)} \mid \mathrm{KCl}
$$

电极反应为

$$
\mathrm{Hg} _ {2} \mathrm{Cl} _ {2} + 2 \mathrm{e} ^ {-} \rightleftharpoons 2 \mathrm{Hg} + 2 \mathrm{Cl} ^ {-}
$$

或电子转移反应为

$$
\mathrm{Hg} _ {2} ^ {2 +} + 2 \mathrm{e} ^ {-} \rightleftharpoons 2 \mathrm{Hg}
$$

甘汞电极的电极电位取决于电极表面  $Hg_{2}^{2+}$  的活度  $a_{Hg_{2}^{2+}}$ ，有微溶盐  $Hg_{2}Cl_{2}$  存在时， $a_{Hg_{2}^{2+}}$  取决于  $Cl^{-}$ 的活度  $a_{Cl^{-}}$ 。25℃时，甘汞电极的电极电位为

$$
\varphi = \varphi_ {\mathrm{Hg} _ {2} ^ {2 +} / \mathrm{Hg}} ^ {\ominus} + \frac {0 . 0 5 9 \mathrm{V}}{2} \mathrm{lg} a _ {\mathrm{Hg} _ {2} ^ {2 +}}
$$

而 $a_{\mathrm{Hg}_2^{2+}} = \frac{K_{\mathrm{ap(Hg_2Cl_2)}}}{a_{\mathrm{Cl^-}}^2}$ ，故

$$
\begin{array}{l} \varphi = \varphi_ {\mathrm{Hg} _ {2} ^ {2 +} / \mathrm{Hg}} ^ {\ominus} + \frac {0 . 0 5 9 \mathrm{V}}{2} \mathrm{lg} K _ {\mathrm{ap(Hg} _ {2} \mathrm{Cl} _ {2})} - 0. 0 5 9 \mathrm{V} \mathrm{lg} a _ {\mathrm{Cl} ^ {-}} \\ = \varphi_ {\mathrm{Hg} _ {2} \mathrm{Cl} _ {2} / \mathrm{Hg}} ^ {\ominus} - 0. 0 5 9 \mathrm{V} \lg a _ {\mathrm{Cl} ^ {-}} \tag {8-3} \\ \end{array}
$$

其中  $\varphi_{Hg_{2}Cl_{2}/Hg}^{\ominus}=\varphi_{Hg_{2}^{2+}/Hg}^{\ominus}+\frac{0.059\ V}{2}\lg K_{\mathrm{ap(Hg_{2}Cl_{2})}}$

由式(8-3)可以看出,当温度一定时,甘汞电极的电极电位主要取决于 $a_{Cl^-}$ ,当 $a_{Cl^-}$ 一定时,其电极电位是个定值。25℃时,不同浓度KCl溶液的甘汞电极的电极电位如表8-1所示。

表 8-1 ${25}^{ \circ  }\mathrm{C}$ 时甘汞电极的电极电位(对 SHE)

| 名称 | KCl溶液的浓度 | 电极电位$\varphi$/V |
| --- | --- | --- |
| 0.1 mol·L$^{-1}$甘汞电极 | 0.1 mol·L$^{-1}$ | +0.3365 |
| 标准甘汞电极(NCE) | 1.0 mol·L$^{-1}$ | +0.2828 |
| 饱和甘汞电极(SCE) | 饱和溶液 | +0.2438 |

NCE 为 normal calomel electrode 的简写；SCE 为 saturated calomel electrode 的简写。

如果温度不是  $25^{\circ}C$ ，其电极电位值应进行校正，饱和甘汞电极在温度 t 时的电极电位为

$$
\varphi = 0. 2 4 3 8 - 7. 6 \times 1 0 ^ {- 4} (t - 2 5 ° C) \quad (\mathrm{V})
$$

## Ag-AgCl 电极

银丝镀上一层 AgCl, 浸在一定浓度的 KCl 溶液中, 即构成 Ag-AgCl 电极 (silver-silver chloride electrode)。其半电池组成为

$$
\mathrm{Ag,AgCl} _ {(\mathrm{固})} \mid \mathrm{KCl}
$$

电极反应为

$$
\mathrm{AgCl} + \mathrm{e} ^ {-} \rightleftharpoons \mathrm{Ag} + \mathrm{Cl} ^ {-}
$$

或电子转移反应为

$$
\mathrm{Ag} ^ {+} + \mathrm{e} ^ {-} \rightleftharpoons \mathrm{Ag}
$$

Ag-AgCl 电极的电极电位取决于电极表面  $Ag^{+}$  的活度  $a_{Ag^{+}}$ ，有微溶盐 AgCl 存在时， $a_{Ag^{+}}$  取决于  $Cl^{-}$  的活度  $a_{Cl^{-}}$ 。25℃ 时，Ag-AgCl 电极的电极电位为

$$
\begin{array}{l} \varphi = \varphi_ {\mathrm{Ag} ^ {+} / \mathrm{Ag}} ^ {\ominus} + 0. 0 5 9 \mathrm{V} \lg a _ {\mathrm{Ag} ^ {+}} \\ = \varphi_ {\mathrm{Ag} ^ {+} / \mathrm{Ag}} ^ {\ominus} + 0. 0 5 9 \mathrm{V} \lg \frac {K _ {\mathrm{ap(AgCl)}}}{a _ {\mathrm{Cl} ^ {-}}} \\ = \varphi_ {\mathrm{AgCl/Ag}} ^ {\ominus} - 0. 0 5 9 \mathrm{V} \lg a _ {\mathrm{Cl} ^ {-}} \tag {8-4} \\ \end{array}
$$

上式中  $\varphi_{AgCl/Ag}^{\ominus}=\varphi_{Ag^{+}/Ag}^{\ominus}+0.059\ V\ lgK_{ap(AgCl)}$

25℃时,不同浓度KCl溶液的Ag-AgCl电极的电极电位如表8-2所示。

表 8-2 25 ℃时 Ag-AgCl 电极的电极电位(对 SHE)

| 名称 | KCl溶液的浓度 | 电极电位$\varphi$/V |
| --- | --- | --- |
| 0.1 mol·L$^{-1}$Ag-AgCl电极 | 0.1 mol·L$^{-1}$ | +0.2880 |
| 标准 Ag-AgCl 电极 | 1.0 mol·L$^{-1}$ | +0.2223 |
| 饱和 Ag-AgCl 电极 | 饱和溶液 | +0.2000 |

标准 Ag-AgCl 电极在温度 t 时的电极电位为

$$
\varphi = 0. 2 2 2 3 - 6 \times 1 0 ^ {- 4} (t - 2 5 ^ {\circ} \mathrm{C}) \quad (\mathrm{V})
$$

## 硫酸亚汞电极

其半电池组成为

$$
\mathrm{Hg,Hg_2SO_4(固)} \mid \mathrm{SO_4^{2-}}
$$

电极反应为

$$
\mathrm{Hg} _ {2} \mathrm{SO} _ {4} + 2 \mathrm{e} ^ {-} \rightleftharpoons 2 \mathrm{Hg} + \mathrm{SO} _ {4} ^ {2 -}
$$

在  $K_{2}SO_{4}$  溶液中， $Hg_{2}^{2+}$  的活度大小取决于  $SO_{4}^{2-}$  的活度  $a_{SO_{4}^{2-}}$ 。当  $K_{2}SO_{4}$  为饱和溶液时，硫酸亚汞电极的电极电位为 0.658 V (22℃)。

## § 8-3 指示电极

电位分析中,还需要另一类性能的电极,它能快速而灵敏地对溶液中参与半反应的离子的活度或不同氧化态的离子的活度比产生能斯特响应,这类电极称

为指示电极。

常用的指示电极主要是金属电极和膜电极两大类,就其结构上的差异可以分为金属-金属离子电极、金属-金属难溶盐电极、汞电极、惰性金属电极、玻璃膜及其它膜电极等。现分别介绍如下。

## 金属-金属离子电极

金属-金属离子电极是由某些金属插入含有该金属离子的溶液中而组成的，称为第一类电极。这类电极只包括一个界面，金属与该金属离子在此界面上发生可逆的电子转移。其电极电位的变化能准确地反映溶液中金属离子活度的变化。例如，将金属银浸在  $AgNO_{3}$  溶液中构成的电极，其电极反应为

$$
\mathrm{Ag} ^ {+} + \mathrm{e} ^ {-} \rightleftharpoons \mathrm{Ag}
$$

25 ℃时的电极电位为

$$
\varphi_ {\mathrm{Ag} ^ {+} / \mathrm{Ag}} = \varphi_ {\mathrm{Ag} ^ {+} / \mathrm{Ag}} ^ {\ominus} + 0. 0 5 9 \mathrm{V} \lg a _ {\mathrm{Ag} ^ {+}} \tag {8-5}
$$

电极电位仅与  $Ag^{+}$  活度有关, 故该电极不但可用来测定银离子活度, 还可用于滴定过程中因沉淀或配位等反应而引起银离子活度变化的电位滴定。

组成这类电极的金属有银、铜、汞等。某些较活泼的金属，如铁、镍、钴、钨和铬等，它们的 $\varphi_{\mathrm{M}^{z + /M}}^{\ominus}$ 都是负值，由于易受表面结构因素和表面氧化膜等影响，其电位重现性差，不能用作指示电极。

## 金属-金属难溶盐电极

金属-金属难溶盐电极由金属表面带有该金属难溶盐的涂层，浸在与其难溶盐有相同阴离子的溶液中组成，也称为第二类电极。它有两个界面，如前所述甘汞电极、Ag-AgCl电极等，其电极电位随溶液中难溶盐的阴离子活度变化而变化。

此类电极能用于测量并不直接参与电子转移的难溶盐的阴离子活度，如Ag-AgCl电极可用于测定 $a_{Cl^-}$ 。这类电极电位值稳定，重现性好，常用作参比电极。在电位分析中，作为指示电极使用已不多见，已逐渐为离子选择性电极所代替。

应当注意,能与金属的阳离子形成难溶盐的其它阴离子的存在,将产生干扰。

## 汞 电 极

汞电极是由金属汞（或汞齐丝）浸入含少量  $Hg^{2+}-EDTA$  配合物（约  $1\times10^{-6}\ mol\cdot L^{-1}$ ）及被测金属离子  $M^{2+}$  的溶液中所组成。它属于第三类电极。其半电池组成为

$$
\mathrm{Hg} \mid \mathrm{HgY} ^ {2 -}, \mathrm{MY} ^ {(z - 4)}, \mathrm{M} ^ {z +}
$$

电极反应为

$$
\mathrm{HgY} ^ {2 -} + 2 \mathrm{e} ^ {-} \rightleftharpoons \mathrm{Hg} + \mathrm{Y} ^ {4 -}
$$

或电子转移反应为

$$
\mathrm{Hg} ^ {2 +} + 2 \mathrm{e} ^ {-} \rightleftharpoons \mathrm{Hg}
$$

25℃时的电极电位为

$$
\varphi_ {\mathrm{Hg} ^ {2 +} / \mathrm{Hg}} = \varphi_ {\mathrm{Hg} ^ {2 +} / \mathrm{Hg}} ^ {\ominus} + \frac {0 . 0 5 9 \mathrm{V}}{2} \lg a _ {\mathrm{Hg} ^ {2 +}}
$$

溶液中存在的下述平衡且 $K_{\mathrm{HgY^{2 - }}} \gg K_{\mathrm{MY}}$ 时

$$
\begin{array}{l} \mathrm{Hg} ^ {2 +} + \mathrm{H} _ {2} \mathrm{Y} ^ {2 -} \xlongequal {K _ {\mathrm{HgY} ^ {2 -}}} \mathrm{HgY} ^ {2 -} + 2 \mathrm{H} ^ {+} \quad [ \mathrm{Hg} ^ {2 +} ] = \frac {[ \mathrm{HgY} ^ {2 -} ] [ \mathrm{H} ^ {+} ] ^ {2}}{K _ {\mathrm{HgY} ^ {2 -}} [ \mathrm{H} _ {2} \mathrm{Y} ^ {2 -} ]} \\ \mathrm{M} ^ {z +} + \mathrm{H} _ {2} \mathrm{Y} ^ {2 -} \xlongequal {K _ {\mathrm{MY} ^ {z - 4}}} \mathrm{MY} ^ {(z - 4)} + 2 \mathrm{H} ^ {+} \quad [ \mathrm{H} _ {2} \mathrm{Y} ^ {2 -} ] = \frac {[ \mathrm{MY} ^ {(z - 4)} ] [ \mathrm{H} ^ {+} ] ^ {2}}{K _ {\mathrm{MY} ^ {(z - 4)}} [ \mathrm{M} ^ {z +} ]} \\ \end{array}
$$

则

$$
\varphi_ {\mathrm{Hg} ^ {2 +} / \mathrm{Hg}} = \varphi_ {\mathrm{Hg} ^ {2 +} / \mathrm{Hg}} ^ {\ominus} + \frac {0 . 0 5 9 \mathrm{V}}{2} \lg \frac {K _ {\mathrm{MY} (z - 4)} [ \mathrm{HgY} ^ {2 -} ] [ \mathrm{M} ^ {z +} ]}{K _ {\mathrm{HgY} ^ {2 -}} [ \mathrm{MY} ^ {(z - 4)} ]} \tag {8-6}
$$

式中， $K_{\mathrm{MY}(z - 4)} / K_{\mathrm{HgY^{2 - }}}$ 是常数； $[\mathrm{HgY}^{2 - }]$ 在用EDTA滴定 $\mathbf{M}^{z + }$ 的过程中几乎不变，因此 $\varphi_{\mathrm{Hg^{2 + } / Hg}}$ 与比值 $\frac{[\mathrm{M}^{z + }]}{[\mathrm{MY}^{(z - 4)}]}$ 有关，滴定至化学计量点时， $[\mathrm{MY}^{(z - 4)}]$ 是个常数，这样式(8-6)可简化为

$$
\varphi_ {\mathrm{Hg} ^ {2 +} / \mathrm{Hg}} = \varphi_ {\mathrm{Hg} ^ {2 +} / \mathrm{Hg}} ^ {\ominus^ {\prime}} + \frac {0 . 0 5 9 \mathrm{V}}{2} \lg [ \mathrm{M} ^ {z +} ] \tag {8-7}
$$

由式(8-7)可以看出,在一定条件下,汞电极电位仅与 $\left[M^{2+}\right]$ 有关,因此可用于以EDTA滴定 $M^{2+}$ 的指示电极。目前已发现汞电极能用于约30种金属离子的电位滴定。

汞电极适用的 pH 范围是 2\~11, 若溶液 pH>11, 将产生 HgO 沉淀, 若 pH<2,  $HgY^{2-}$  不稳定。

属于第三类电极的还有金属与两种具有相同阴离子的难溶盐,再与第二种难溶盐的阳离子组成的电极,如

$$
\mathrm{Ag,Ag_2C_2O_{4(固)},CaC_2O_{4(固)}} \mid \mathrm{Ca}^{2+}
$$

根据活度积原理

$$
a _ {\mathrm{Ag} ^ {+}} = \left[ \frac {K _ {\mathrm{ap(Ag} _ {2} \mathrm{C} _ {2} \mathrm{O} _ {4})}}{a _ {\mathrm{C} _ {2} \mathrm{O} _ {4} ^ {2 -}}} \right] ^ {\frac {1}{2}}
$$

而 $a_{\mathrm{C_2O_4^{2 - }}} = \frac{K_{\mathrm{ap(CaC_2O_4)}}}{a_{\mathrm{Ca^{2 + }}}}$ ，故

$$
a _ {\mathrm{Ag} ^ {+}} = \left[ \frac {K _ {\mathrm{ap(Ag} _ {2} \mathrm{C} _ {2} \mathrm{O} _ {4})} \cdot a _ {\mathrm{Ca} ^ {2 +}}}{K _ {\mathrm{ap(CaC} _ {2} \mathrm{O} _ {4})}} \right] ^ {\frac {1}{2}}
$$

25℃时的电极电位为

$$
\begin{array}{l} \varphi = \varphi_ {\mathrm{Ag} ^ {+} / \mathrm{Ag}} ^ {\ominus} + 0. 0 5 9 \mathrm{V} \lg a _ {\mathrm{Ag} ^ {+}} \\ = \varphi_ {\mathrm{Ag} ^ {+} / \mathrm{Ag}} ^ {\ominus} + \frac {0 . 0 5 9 \mathrm{V}}{2} \lg \frac {K _ {\mathrm{ap(Ag} _ {2} \mathrm{C} _ {2} \mathrm{O} _ {4})}}{K _ {\mathrm{ap(CaC} _ {2} \mathrm{O} _ {4})}} + \frac {0 . 0 5 9 \mathrm{V}}{2} \lg a _ {\mathrm{Ca} ^ {2 +}} \\ \end{array}
$$

一定条件下，式中  $\varphi_{Ag^{+}/Ag}^{\ominus}+\frac{0.059\ V}{2}\lg\frac{K_{\mathrm{ap}(Ag_{2}C_{2}O_{4})}}{K_{\mathrm{ap}(CaC_{2}O_{4})}}$  为常数，记作  $\varphi_{Ag^{+}/Ag}^{\ominus'}$ ，故

$$
\varphi = \varphi_ {\mathrm{Ag} ^ {+} / \mathrm{Ag}} ^ {\ominus^ {\prime}} + \frac {0 . 0 5 9 \mathrm{V}}{2} \lg a _ {\mathrm{Ca} ^ {2 +}} \tag {8-8}
$$

因此,可用此电极测定  $Ca^{2+}$  的浓度。

## 惰性金属电极

惰性金属电极一般由惰性材料如铂、金或石墨做成片状或棒状，浸入含有均相、可逆的同一元素两种不同氧化态的离子溶液中组成，亦称为零类电极或氧化还原电极。

这类电极的电极电位与两种氧化态离子活度之比有关,电极起传递电子的作用,本身不参与氧化还原反应。如将铂片插入  $Fe^{3+}$  和  $Fe^{2+}$  的溶液中,其电极反应为

$$
\mathrm{Fe} ^ {3 +} + \mathrm{e} ^ {-} \rightleftharpoons \mathrm{Fe} ^ {2 +}
$$

25℃时的电极电位为

$$
\varphi_ {\mathrm{Fe} ^ {3 +} / \mathrm{Fe} ^ {2 +}} = \varphi_ {\mathrm{Fe} ^ {3 +} / \mathrm{Fe} ^ {2 +}} ^ {\ominus} + 0. 0 5 9 \mathrm{V} \lg \frac {a _ {\mathrm{Fe} ^ {3 +}}}{a _ {\mathrm{Fe} ^ {2 +}}}
$$

对于含强还原剂如 Cr(Ⅱ)、Ti(Ⅲ) 和 V(Ⅲ) 的溶液, 不能使用铂电极, 因为铂表面能催化这些还原剂对 H$^{+}$的还原作用, 致使界面电极电位不反映溶液的组成变化, 这种情况下可用其它电极代替铂电极。

上述零类、第一类、第二类及第三类指示电极属于金属基电极，它们的电极电位主要来源于电极表面的氧化还原反应。由于这些电极受溶液中氧化剂、还原剂等许多因素的影响，选择性不如离子选择性电极高，使用时应当注意。

目前指示电极中用得更多的是离子选择性电极,这类电极基本上属于膜电极。

## 离子选择性电极

离子选择性电极(ion selective electrode, ISE)是通过电极上的敏感膜对某些离子有选择性的电位响应而作为指示电极的, 是一种化学传感器。它与上述金属基电极的区别在于电极薄膜并不给出或得到电子, 而是选择性地让一些离子渗透, 同时也包含离子交换过程。敏感膜的电位(膜电位)包括液接电位(junction potential, 又称扩散电位)和膜与电解质溶液形成的内外界面的道南电位(Donnan potential)。

## 1. 液接电位

在两种组成不同或浓度不同的溶液接触界面上,由于溶液中正负离子扩散通过界面的迁移率不相等,将产生接界电位差。

假设是浓度相同的 HCl 与 KCl 溶液相接触, 如图 8-2 所示, 由于  $H^{+}$  的迁移速率比  $K^{+}$  快, 界面的右侧将积聚过量的正离子, 形成双电层, 在界面上产生电位差, 达到平衡时, 与此相应的电位差称为液体接界电位, 简称液接电位。

## 2. 道南电位

一种选择性渗透膜,当它与溶液接触时,能选择性地让某一种或某几种离子渗透、扩散,造成膜内外界面电荷分布不均匀,产生双电层结构,形成了电位差,这种电位称为道南电位。

![](images/page_225_image_12.webp)

<details>
<summary>chemical</summary>

Chemical reaction diagram showing potassium ion (K⁺) binding to hydrogen ions (H⁺) under 0.1 mol·L⁻¹ conditions
</details>

图 8-2 液接电位产生示意图

离子选择性电极种类繁多,根据国际纯粹与应用化学联合会(IUPAC)建议,可作如下分类:

I. 原电极  $\left\{\begin{array}{l} 晶体(膜)电极  \\  非晶体(膜)电极:如各种玻璃电极、活动载体电极 \end{array}\right.$

Ⅱ.敏化电极 $\left\{\begin{aligned}& 气敏电极:如 NH_{3} 电极、SO_{2} 电极 \\& 酶(底物)电极:如尿素酶电极 \\& 其它电极:如细菌电极、生物电极、免疫电极\end{aligned}\right.$

本章着重介绍具有代表性的 pH 玻璃电极和氟离子电极。对液膜电极及敏化电极作简要介绍。

玻璃电极(glass electrode) 最早使用的离子选择性电极——pH 玻璃电极

属于非晶体膜电极,其结构如图8-3所示。它的主要部分是一个玻璃泡,泡是由  $\mathrm{SiO}_{2}(72.2\%, \text{摩尔分数})$  基体中加入  $\mathrm{Na}_{2}\mathrm{O}(21.4\%)$  和少量  $\mathrm{CaO}(6.4\%)$  经烧结而成的玻璃薄膜,膜厚  $30 \sim 100 \mu m$ ,泡内装有 pH 一定的  $0.1 \, mol \cdot L^{-1}$  的 HCl 作缓冲溶液(内参比溶液),其中插入一支 Ag-AgCl 电极(或甘汞电极)作为内参比电极,这样就构成了玻璃电极。

玻璃电极中内参比电极的电位是恒定的,与待测溶液的 pH 无关。玻璃电极之所以能测定溶液 pH, 是由于玻璃膜产生的膜电位与待测溶液 pH 有关。

玻璃电极在使用前必须在水中浸泡一定时间。浸泡时，由于硅酸盐结构中的  $SiO_{3}^{2-}$  离子与  $H^{+}$ 的键合力远大于与  $Na^{+}$ 的键合力（约为  $10^{14}$  倍），玻璃表面形成一层水合硅胶层。玻璃膜外表面的  $Na^{+}$ 与水中质子发生如下的交换反应:

![](images/page_226_image_8.webp)

<details>
<summary>text_image</summary>

1
2
3
4
</details>

图 8-3 玻璃电极

1—绝缘套；2—Ag-AgCl电极；3—内部缓冲溶液；4—玻璃膜

$$
\mathrm{H} _ {\text {液}} ^ {+} + \mathrm{Na} ^ {+} \mathrm{Gl} _ {\text {固}} ^ {-} \rightleftharpoons \mathrm{Na} _ {\text {液}} ^ {+} + \mathrm{H} ^ {+} \mathrm{Gl} _ {\text {固}} ^ {-}
$$

式中，GI 表示玻璃膜的硅氧结构。其它二价、高价离子不能进入晶格与  $Na^{+}$  发生交换。

交换达平衡后,玻璃表面几乎全由硅酸 $\left(\mathrm{H}^{+}\mathrm{Gl}^{-}\right)$ 组成。从表面到硅胶层内部, $H^{+}$ 的数目逐渐减少, $Na^{+}$ 的数目逐渐增多。玻璃膜内表面也已发生上述过程而形成同样的水合硅胶层。图8-4所示为浸泡后的玻璃膜示意图。

当浸泡好的玻璃电极浸入待测溶液时,水合层与溶液接触,由于硅胶层表面和溶液的  $H^{+}$  活度不同,形成活度差, $H^{+}$  便从活度大的一方向活度小的一方迁移,并建立如下平衡:

$$
\mathrm{H} _ {\mathrm{硅胶层}} ^ {+} \rightleftharpoons \mathrm{H} _ {\mathrm{溶液}} ^ {+}
$$

![](images/page_227_image_2.webp)

<details>
<summary>flowchart</summary>

```mermaid
graph LR
  subgraph InternalBuffer["内部缓冲液\na2\n表面点位\n被H+占据"]
    direction TB
    Layer1["内水合硅胶层\n0.05~1 μm\n一价阳离子点位\n被H+和Na+占据"]
  end

  subgraph Layer2["干玻璃层\n30~100 μm\n一价阳离子点位\n全被Na+占据"]
    direction TB
    Layer2["外水合硅胶层\n0.05~1 μm\n一价阳离子点位\n被H+和Na+占据"]
  end

  subgraph ExternalTest["外部试液\na1\n表面点位\n被H+占据"]
    direction TB
  end

  subgraph Membrane["φ膜"]
    direction TB
  end

  subgraph ExternalBuffer["φ外"]
    direction TB
  end

  Layer1 --> Layer2
  Layer2 --> Layer3["外水合硅胶层\n0.05~1 μm\n一价阳离子点位\n被H+和Na+占据"]
  Layer3 --> ExternalBuffer["φ内"]
  ExternalBuffer --> ExternalBuffer
```
</details>

图 8-4 浸泡后的玻璃膜示意图

从而改变了胶-液两相界面的电荷分布,产生一定的相界电位(boundary potential)。同理,在玻璃膜内侧水合硅胶层-内部溶液界面间也存在相界电位。

由此可见,玻璃膜两侧相界电位的产生不是由于电子得失,而是由于离子 $\left(\mathrm{H}^{+}\right)$ 在溶液和硅胶层界面间进行迁移的结果。

由热力学可以证明,膜外侧水合硅胶层-试液的相界电位  $\varphi_{外}$  和膜内侧水合硅胶层-内部溶液的相界电位  $\varphi_{内}$  可用下式表示(25℃时):

$$
\varphi_ {\mathrm{外}} = k _ {1} + 0. 0 5 9 \mathrm{V} \lg \frac {a _ {1}}{a _ {1} ^ {\prime}}
$$

$$
\varphi_ {\mathrm{内}} = k _ {2} + 0. 0 5 9 \mathrm{V} \lg \frac {a _ {2}}{a _ {2} ^ {\prime}}
$$

式中， $a_{1}$ 、 $a_{2}$  分别表示外部溶液和内参比溶液的  $H^{+}$ 活度； $a_{1}^{\prime}$ 、 $a_{2}^{\prime}$  分别表示玻璃膜外、内侧水合硅胶层表面的  $H^{+}$ 活度； $k_{1}$ 、 $k_{2}$  分别为由玻璃外、内膜表面性质决定的常数。

因为玻璃内外膜表面性质基本相同,所以  $k_{1}=k_{2}$ , 又因内外水合硅胶层表面的  $Na^{+}$ 都被  $H^{+}$ 所代替, 故  $a_{1}^{\prime}=a_{2}^{\prime}$ , 因此玻璃膜内外侧之间的电位差为

$$
\varphi_ {\mathrm{膜}} = \varphi_ {\mathrm{外}} - \varphi_ {\mathrm{内}} = 0. 0 5 9 \mathrm{V} \lg \frac {a _ {1}}{a _ {2}} \tag {8-9}
$$

由于内参比溶液  $H^{+}$  活度  $a_{2}^{-}$  是一定值, 故

$$
\varphi_ {\mathrm{膜}} = K + 0. 0 5 9 \mathrm{V} \lg a _ {1} = K - 0. 0 5 9 \mathrm{V} \mathrm{pH} _ {\mathrm{试}} \tag {8-10}
$$

式(8-10)说明在一定温度下玻璃电极的膜电位  $\varphi_{膜}$  与试液的 pH 呈直线关系，式中的 K 值由每支玻璃电极本身的性质所决定。从式(8-9)可见，当  $a_{1}=a_{2}$  时， $\varphi_{膜}$  应为零，但是实际并不如此，玻璃膜两侧仍存在一定的电位差，这种电位差称为不对称电位  $\varphi_{不对称}$  (asymmetry potential)。它是由于薄膜内外两个表面的状况不同，如含钠量、张力以及外表面的机械和化学损伤等不同而产生的。玻璃电极经长时间浸泡,表面形成水合硅胶层,不对称电位可以达到最小而有一稳定值(约为1\~30 mV),因此可以合并到式(8-10)K值之中。

玻璃电极具有内参比电极,如 Ag-AgCl 电极,因此整个玻璃电极的电位,应是内参比电极电位与膜电位之和,即

$$
\varphi_ {\mathrm{玻璃}} = \varphi_ {\mathrm{AgCl/Ag}} + \varphi_ {\mathrm{膜}}
$$

用玻璃电极测定 $\mathrm{pH}$ 的优点是不受溶液中氧化剂或还原剂的影响, 玻璃电极不易因杂质的作用而中毒, 能在胶体溶液和有色溶液中应用。其缺点是本身具有很高的电阻, 可达数百兆欧, 必须辅以电子放大装置才能测定, 其电阻又随温度变化, 一般只能在 $5 \sim 60^{\circ} \mathrm{C}$ 使用。在测定酸度过高 $(\mathrm{pH} < 1)$ 和碱度过高 $(\mathrm{pH} > 9)$ 的溶液时, 其电位响应偏离理想线性, 产生 $\mathrm{pH}$ 测定误差。在酸度过高的溶液中, 测得 $\mathrm{pH}$ 偏高, 这种误差称为“酸差”(acid error), 产生的原因尚不十分清楚, 可能是由于在酸度很大的溶液中水的活度降低所引起的。在碱度过高的溶液中, 由于 $[\mathrm{H}^{+}]$ 太小, 其它阳离子在溶液和界面间可能进行交换而使测得 $\mathrm{pH}$ 偏低, 尤其是 $\mathrm{Na}^{+}$的干扰较显著, 这种误差称为“碱差”(alkaline error)或“钠差”。对于造成“酸差”“碱差”的原因, 还有另外的解释①。现在已有一种锂玻璃电极, 仅在 $\mathrm{pH} > 13$ 时才发生碱差。此外, 使用玻璃电极测定 $\mathrm{pH}$ 时, 要求溶液的离子强度不能太大, 一般不超过 $3 \mathrm{~mol} \cdot \mathrm{L}^{-1}$, 否则测定误差较大。

玻璃电极不仅可用于溶液 pH 的测定,在适当改变玻璃膜的组成后,也可用于  $Na^{+}$ 、 $Ag^{+}$ 、 $Li^{+}$ 、 $K^{+}$ 、 $Rb^{+}$ 、 $Cs^{+}$ 、 $Tl^{+}$ 等离子的活度的测定,见表 8-3。

表 8-3 阳离子玻璃电极的玻璃膜组成及特性

<table><tr><td rowspan="2">主要响应离子</td><td colspan="3">玻璃膜组成(摩尔分数)/%</td><td rowspan="2">电位选择性系数</td></tr><tr><td> $Na_{2}O$ </td><td> $Al_{2}O_{3}$ </td><td> $SiO_{2}$ </td></tr><tr><td> $Na^{+}$ </td><td>11</td><td>18</td><td>71</td><td> $K^{+}0.0033(pH=7)$  $0.00036(pH=11)$  $Ag^{+}500$ </td></tr><tr><td> $K^{+}$ </td><td>27</td><td>5</td><td>68</td><td> $Na^{+}0.05$ </td></tr><tr><td> $Ag^{+}$ </td><td>1128.8</td><td>1819.1</td><td>7152.1</td><td> $Na^{+}0.001$  $H^{+}1\times10^{-5}$ </td></tr><tr><td> $Li^{+}$ </td><td> $Li_{2}O$  15</td><td>25</td><td>60</td><td> $Na^{+}0.3,K^{+}0.001$ </td></tr></table>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 可参阅:程广禄.玻璃电极响应机理的研究——双电层双电容理论.化学传感器，1990(02):1-10.</span></small>

晶体膜电极 晶体膜电极与玻璃电极类似,不同之处在于它是离子导电,用固态膜(如难溶盐的单晶膜、多晶膜或多种难溶盐制成的薄膜)代替玻璃膜。只有在室温下有良好导电性能的盐的晶体(固体电解质),才能用来制作电极。

按膜的制法不同,晶体膜电极可分为单晶膜电极和多晶膜电极。

## 1. 单晶膜电极

电极薄膜是由难溶盐的单晶薄片制成。如测氟用的氟离子选择性电极，电

极膜由掺有  $EuF_{2}$ （有利于导电）的  $LaF_{3}$  单晶切片而成。将膜封在硬塑料管的一端，管内一般装  $0.1\ mol\cdot L^{-1}\ NaCl$  和  $0.01\sim0.10\ mol\cdot L^{-1}\ NaF$  混合溶液作内参比溶液，以 Ag-AgCl 作内参比电极（ $F^{-}$ 用以控制膜内表面的电位， $Cl^{-}$ 用以固定内参比电极的电位）。氟离子选择性电极的结构如图 8-5 所示。

由于  $LaF_{3}$  的晶格有空穴，在晶格上的  $F^{-}$ 可以移入晶格邻近的空穴而导电。当氟离子选择性电极插入含氟溶液中时，如溶液中  $F^{-}$ 活度较高，则溶液中  $F^{-}$ 可以扩散进入单晶的空穴。反之，单晶表面的  $F^{-}$ 也可进入溶液。由此产生的膜电位与溶液中  $F^{-}$ 活度的关系，当  $a_{F^{-}}$ 大于  $10^{-5} \, mol \cdot L^{-1}$  时，遵守能斯特方程式。25℃时

![](images/page_229_image_8.webp)

<details>
<summary>text_image</summary>

1
2
3
</details>

图 8-5 氟离子选择性电极

1—Ag-AgCl 内参比电极；

2—内参比溶液(0.01\~

0.10 mol·L $^{-1}$ NaF+

0.1 mol·L $^{-1}$ NaCl);

3—氟化镧单晶膜

$$
\varphi_ {\text {膜}} = K - 0. 0 5 9 \mathrm{V} \lg a _ {\mathrm{F} ^ {-}} = K + 0. 0 5 9 \mathrm{VpF} \tag {8-11}
$$

氟离子选择性电极的选择性较高,为  $F^{-}$ 量1000倍的  $Cl^{-}$ 、 $Br^{-}$ 、 $I^{-}$ 、 $SO_{4}^{2-}$ 、 $NO_{3}^{-}$ 等的存在无明显干扰,但测试溶液的 pH 需控制在 5\~7。因为 pH 过低, $F^{-}$ 部分形成 HF 或  $HF_{2}^{-}$ ,降低了  $F^{-}$ 的活度;pH 过高, $LaF_{3}$  薄膜中的  $F^{-}$ 与溶液中的  $OH^{-}$ 发生交换,晶体表面形成  $\mathrm{La(OH)}_{3}$  而释放出  $F^{-}$ ,干扰测定。

此外，溶液中能与  $F^{-}$  生成稳定配合物或难溶化合物的离子（如  $Al^{3+}$ 、 $Fe^{3+}$ 、 $Ca^{2+}$ 、 $Mg^{2+}$  等）也有干扰，通常可以通过加掩蔽剂来消除干扰。

## 2. 多晶膜电极

这类电极的薄膜是由难溶盐的沉淀粉末如 AgCl、AgBr、AgI、 $Ag_{2}S$ 等在高压下压制而成，其中 $Ag^{+}$ 起传递电荷的作用。膜电位由与 $Ag^{+}$ 有关的难溶盐的溶度积所控制，如卤化银电极电位遵守能斯特方程式(25℃时):

$$
\varphi_ {\mathrm{膜}} = K + 0. 0 5 9 \mathrm{V} \lg \frac {K _ {\mathrm{sp(AgX)}}}{a _ {\mathrm{X} ^ {-}}} = K ^ {\prime} - 0. 0 5 9 \mathrm{V} \lg a _ {\mathrm{X} ^ {-}} \tag {8-12}
$$

为了增加卤化银电极的导电性和机械强度,减少对光的敏感性,常在卤化银中掺入硫化银,用此法可制得对  $Cl^{-}$ 、 $Br^{-}$ 、 $I^{-}$ 及  $S^{2-}$  有响应的膜电极。也可用硫化银作为基体,掺入适当的金属硫化物(如 CuS、PbS 等),制得阳离子选择性电极。

多晶膜电极测定浓度范围一般在  $10^{-1} \sim 10^{-6} \, mol \cdot L^{-1}$ 。

与  $Ag^{+}$ 能生成稳定配合物的阴离子（如  $CN^{-}$ 、 $S_{2}O_{3}^{2-}$ ），与卤素离子及  $S^{2-}$  能形成沉淀或配合物的阳离子（如  $Ag^{+}$ 、 $Hg^{2+}$ ）都将干扰测定。

此外,还可用细粒的难溶盐沉淀物均匀分布在硅橡胶或其它聚合物材料上而制成电极,如 I 选择性电极是由 AgI 分布在硅橡胶中而制成。表 8-4 列出了部分晶体膜电极的测定活度范围及使用限制。

表 8-4 部分晶体膜电极的测定活度范围及使用限制

<table><tr><td>电极组成</td><td colspan="2">测定活度范围pM或pA*</td><td>使用限制</td></tr><tr><td> $AgBr-Ag_2S$ </td><td> $Br^-$ </td><td>0~5.3</td><td>不能用于强还原性溶液 $S^{2-}$ 不能存在, $CN^-$ 、 $I^-$ 可痕量存在</td></tr><tr><td> $AgCl-Ag_2S$ </td><td> $Cl^-$ </td><td>0~4.3</td><td> $S^{2-}$ 不能存在, $CN^-$ 可痕量存在</td></tr><tr><td> $AgI-Ag_2S$ </td><td> $I^-$ </td><td>0~7.3</td><td>不能用于强还原性溶液 $S^{2-}$ 不能存在</td></tr><tr><td> $AgI-Ag_2S$ </td><td> $CN^-$ </td><td>2~6</td><td> $S^{2-}$ 不能存在, $c_{1^-}<10c_{CN^-}$ </td></tr><tr><td> $Ag_2S$ </td><td> $S^{2-}$ </td><td>0~7</td><td> $Hg^{2+}$ 干扰</td></tr><tr><td> $AgSCN-Ag_2S$ </td><td> $SCN^-$ </td><td>0~5</td><td>不能用于强还原性溶液, $I^-$ 只能痕量存在 $c_{Cl^-}</td></tr><tr><td>\( LaF_3$ </td><td> $F^-$ </td><td>0~6</td><td> $OH^-$ 干扰( $c_{OH^-}<0.1c_{F^-}$ )</td></tr><tr><td>卤化银或 $Ag_2S$ </td><td> $Ag^+$ </td><td>0~7</td><td> $Hg^{2+}$ 干扰, $S^{2-}$ 不能存在</td></tr><tr><td> $CdS-Ag_2S$ </td><td> $Cd^{2+}$ </td><td>1~7</td><td> $Pb^{2+}$ 、 $Fe^{3+}$ 量不大于 $Cd^{2+}$ 量, $Ag^+$ 、 $Hg^{2+}$ 、 $Cu^{2+}$ 干扰</td></tr><tr><td> $CuS-Ag_2S$ </td><td> $Cu^{2+}$ </td><td>0~8</td><td> $Ag^+$ 、 $Hg^{2+}$ 干扰, $c_{Fe^{3+}}<0.1c_{Cu^{2+}}$ , $Cl^-$ 、 $Br^-$ 含量高时有干扰</td></tr><tr><td> $PbS-Ag_2S$ </td><td> $Pb^{2+}$ </td><td>1~7</td><td> $Ag^+$ 、 $Hg^{2+}$ 、 $Cu^{2+}$ 不能存在\( c_{Cd^{2+}}</td></tr></table>

\* pM、pA 表示金属离子、阴离子浓度的负对数。

流动载体电极(液膜电极)(electrode with a mobile carrier) 此类电极是用

浸有某种液体离子交换剂的惰性多孔膜作电极膜制成。 $Ca^{2+}$  电极是这类电极的一个重要例子，它的构造如图8-6所示。电极内装有两种溶液，一种是内参比溶液（0.1 mol·L $^{-1}$   $CaCl_{2}$  水溶液），其中插入内参比电极 Ag-AgCl 电极；另一种是液体离子交换剂，它是一种水不溶的非水溶液，即 0.1 mol·L $^{-1}$  二癸基磷酸钙的苯基磷酸二辛酯溶液，底部用多孔性膜材料如纤维素渗析管与试液隔开，这种多孔性膜是疏水性的，仅支持离子交换剂液体形成一层薄膜。它是电极的敏感膜。在薄膜两面的界面发生如下离子交换反应:

![](images/page_231_image_4.webp)

<details>
<summary>text_image</summary>

Diagram of a laboratory apparatus with labeled components 1 to 5, showing liquid and tube connections.
</details>

图 8-6 液膜离子敏感电极

1—内参比电极；2—内参比溶液；3—液体离子交换剂；4—试液；5—多孔固态膜（载有离子交换剂）

$$
\mathrm{RCa} \rightleftharpoons \mathrm{Ca} ^ {2 +} + \mathrm{R} ^ {2 -}
$$

有机相 水相 有机相

由于水相中  $Ca^{2+}$  能出入于有机离子交换剂, 而  $Ca^{2+}$  在水相(内参比溶液及试液)中的活度与有机相中的活度存在差异, 因此在两相间产生相界电位, 这与玻璃膜产生的电位相似。25℃时,  $Ca^{2+}$  电极的电极电位为

$$
\varphi_ {\mathrm{膜}} = K + \frac {0 . 0 5 9 \mathrm{V}}{2} \mathrm{lg} a _ {\mathrm{Ca} ^ {2 +}} \tag {8-13}
$$

$Ca^{2+}$ 电极适用的 pH 范围是 5\~11, 测定  $Ca^{2+}$  的最低浓度是  $5 \times 10^{-7} \, mol \cdot L^{-1}$ 。

$\mathrm{Ca^{2+}}$ 电极属于带负电荷的流动载体电极，流动载体为磷酸二酯衍生物$\left[(\mathrm{RO})_{2}\mathrm{PO}_{2}^{-}\right]$ 。也有带正电荷的流动载体电极，如 $\mathrm{NO}_3^-$ 电极，流动载体是溶于邻硝基苯十二烷醚的季铵盐。

液膜电极中还有一种中性载体膜电极,如  $K^{+}$  电极,活动载体是大环聚醚化合物。由于  $K^{+}$  能与 4,4'-二叔丁基二苯肼-30-冠-10 等醚类大环化合物形成配合物,用冠醚作中性载体,与  $K^{+}$  形成沉淀,再溶于邻苯二甲酸二辛酯中,并使之分散于 PVC(聚氯乙烯)微孔薄膜中。内部溶液为  $10^{-7} \, mol \cdot L^{-1} \, KCl$ ,用 Ag-AgCl 电极作内参比电极,此  $K^{+}$  电极在 pH = 4.0 \~ 11.5 范围内,测量  $K^{+}$  的线性范围为  $1 \sim 1 \times 10^{-5} \, mol \cdot L^{-1}$ ,检测下限为  $10^{-6} \, mol \cdot L^{-1}$ 。

液膜电极的选择性在很大程度上取决于液体离子交换剂对阳离子或阴离子的离子交换选择性,一般不如固态膜电极的选择性高。部分液膜电极的特性见表8-5。

表 8-5 部分液膜电极的特性

| 分析离子 | 浓度范围/(mol·$L^{-1}$) | 主要干扰物 |
| --- | --- | --- |
| $Ca^{2+}$ | $1 \sim 5 \times 10^{-7}$ | $Pb^{2+}$、$Fe^{2+}$、$Ni^{2+}$、$Hg^{2+}$、$Sr^{2+}$ |
| $Cl^-$ | $1 \sim 5 \times 10^{-6}$ | $I^-$、$OH^-$、$SO_4^{2-}$ |
| $NO_3^-$ | $1 \sim 7 \times 10^{-6}$ | $ClO_4^-$、$I^-$、$ClO_3^-$、$CN^-$、$Br^-$ |
| $ClO_4^-$ | $1 \sim 7 \times 10^{-6}$ | $I^-$、$ClO_3^-$、$CN^-$、$Br^-$ |
| $K^+$ | $1 \sim 1 \times 10^{-6}$ | $CS^+$、$NH_4^+$、$Tl^+$ |
| 硬水($Ca^{2+} + Mg^{2+}$) | $1 \sim 6 \times 10^{-6}$ | $Cu^{2+}$、$Zn^{2+}$、$Ni^{2+}$、$Sr^{2+}$、$Fe^{2+}$、$Ba^{2+}$ |

敏化电极 敏化电极根据 IUPAC 推荐的定义为: 在主体电极上覆盖一层膜或一层物质, 使电极性能提高或改变其选择性, 包括气敏电极、酶电极、细菌电极和生物电极等。

气敏电极是对某些气体敏感的电极，在主体电极敏感膜上覆盖一层透气膜，属

于覆膜电极,例如,氨电极是由pH平头玻璃膜电极的敏感膜外加一透气膜组成的,如图8-7所示。透气膜具有疏水性。在玻璃膜与透气膜之间充有一层中介液(0.1 mol·L $^{-1}$ NH $_{4}$ Cl溶液)膜。当氨电极浸入强碱性试液中时,试液中的NH $_{4}^{+}$ 生成气体氨分子(NH $_{4}^{+}$ +OH $^{-}$ ⇌ NH $_{3}$ +H $_{2}$ O)穿过透气膜,进入中介液,发生反应(NH $_{3}$ +H $_{2}$ O ⇌ NH $_{4}^{+}$ +OH $^{-}$ )而使中介液的pH发生变化,此变化值由pH玻璃电极测出。由式(8-11)可知25℃时

$$
\varphi_ {\mathrm{膜}} = K + 0. 0 5 9 \mathrm{V} \lg a _ {\mathrm{H} ^ {+}}
$$

$$
a _ {\mathrm{H} ^ {+}} = K _ {\mathrm{a}} \frac {a _ {\mathrm{NH} _ {4} ^ {+}}}{a _ {\mathrm{NH} _ {3}}}
$$

![](images/page_232_image_9.webp)

<details>
<summary>text_image</summary>

1
2
3
4
5
6
7
8
9
</details>

图 8-7 隔膜式气敏氨电极

1—内参比电极；2—内参比溶液；

3—电极管；4—电极头；5—中介液；

6—透气膜；7—离子电极的敏感膜；

8—参比电极；9—pH 玻璃电极

由于中介液中有大量 $\mathrm{NH}_4^+$ 存在，$a_{\mathrm{NH_4^+}}$ 可视为不变，故

$$
\varphi_ {\mathrm{膜}} = K ^ {\prime} - 0. 0 5 9 \mathrm{V} \mathrm{lg} a _ {\mathrm{NH} _ {3}}
$$

用此关系式可测定试液中微量铵，测定范围为  $1 \sim 10^{-6} \, mol \cdot L^{-1}$ 。

此外还有  $CO_{2}$ 、 $SO_{2}$ 、 $NO_{2}$ 、 $H_{2}S$ 、HCN 等气敏电极，其性能见表 8-6。

酶电极是在主体电极上覆盖一层酶,利用酶的界面催化作用,将被测物转变为适宜于电极测定的物质。如把脲酶固定在氨电极上制成的脲酶电极可以检测血浆和血清中0.05\~5 mmol·L $^{-1}$ 的尿素,反应为

$$
\mathrm{CO(NH_2)_2 + H_2O\xlongequal{\text {脲酶}} 2NH_3 + CO_2}
$$

产生的  $NH_{3}$  由氨电极测定其浓度。

表 8-6 气敏电极及其性能

<table><tr><td>电极</td><td>指示电极</td><td>透气膜</td><td>内充液</td><td>平衡式</td><td> $\frac{\text{检测下限}}{\mathrm{{mol}} \cdot {\mathrm{L}}^{-1}}$ </td></tr><tr><td> $NH_3$ </td><td>pH玻璃电极</td><td>0.1mm微孔聚四氟乙烯</td><td>0.01 mol· $L^{-1}$  $NH_4Cl$ </td><td> $NH_3 + H_2O \rightleftharpoons NH_4^+ + OH^-$ </td><td>~ $10^{-6}$ </td></tr><tr><td rowspan="2"> $CO_2$ </td><td>同上</td><td>微孔聚四氟乙烯</td><td>0.01 mol· $L^{-1}$ NaHCO3</td><td> $CO_2 + H_2O \rightleftharpoons H^+ + HCO_3^-$ </td><td>~ $10^{-5}$ </td></tr><tr><td>同上</td><td>硅橡胶</td><td>0.01 mol· $L^{-1}$ NaCl</td><td> $CO_2 + H_2O \rightleftharpoons H^+ + HCO_3^-$ </td><td>~ $10^{-5}$ </td></tr><tr><td> $SO_2$ </td><td>同上</td><td>0.025 mm硅橡胶</td><td>0.01 mol· $L^{-1}$ NaHSO3</td><td> $SO_2 + H_2O \rightleftharpoons HSO_3^- + H^+$ </td><td>~ $10^{-6}$ </td></tr><tr><td> $NO_2$ </td><td>同上</td><td>0.025 mm微孔聚丙烯</td><td>0.02 mol· $L^{-1}$ NaNO2</td><td> $2NO_2 + H_2O \rightleftharpoons 2H^+ + NO_2^- + NO_3^-$ </td><td>~ $10^{-7}$ </td></tr><tr><td> $H_2S$ </td><td>硫离子电极 $Ag_2S$ </td><td>微孔聚四氟乙烯</td><td>柠檬酸缓冲液(pH=5)</td><td> $S^{2-} + H_2O \rightleftharpoons HS^- + OH^-$ </td><td>~ $10^{-3}$ </td></tr><tr><td>HCN</td><td>同上</td><td>同上</td><td>0.01 mol· $L^{-1}$ KAg(CN)2</td><td> $HCN \rightleftharpoons H^+ + CN^-$  $Ag^+ + 2CN^- \rightleftharpoons Ag(CN)_2^-$ </td><td>~ $10^{-7}$ </td></tr></table>

有文献①报道,利用乙酰胆碱酯酶对有机磷农药的高度敏感性和特异性响应,设计出一种可监测马拉磷硫的酶传感器。该法利用乙酰胆碱酯酶促进乙酰胆碱及其衍生物的水解产生乙酸,引起体系pH(电位值)变化,而有机磷农药可抑制乙酰胆碱酯酶的活性而影响体系电位,在一定范围内,有机磷农药的浓度与电位变化值有关。用pH电极或离子敏感场效应晶体管可测定体系中微小的电位变化,从而计算出试样中有机磷农药的浓度,检出限达0.05μg·L$^{-1}$。

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 孟范平, 何东海, 朱小山, 等. 利用流动注射型乙酰胆碱酯酶传感器监测海水中马拉硫磷. 分析化学, 2005, 33(7): 922-926.</span></small>

利用葡萄糖氧化酶,能从多种糖混合液中选择性地氧化葡萄糖并消耗一定的氧,而酶膜附近氧的减少量与葡萄糖浓度有关,据此原理,制成了葡萄糖酶电极。

主体电极除选用 $\mathrm{pH}$ 电极外，还有基底材料选用石墨、玻碳、贵金属等利用化学或物理方法（如键合、聚合、吸附等）将某些性能优良的分子、离子、聚合物固定在电极表面，从而改善电极性质，在电极上进行某些选择性反应。人们把这类电极称之为化学修饰电极（chemical modified electrode）。如玻碳电极修饰8-羟基喹啉后，可用于 $\mathrm{Tl^{+}}$ 的测定，将L-氨基酸氧化酶共价键合在玻碳电极表面形成化学修饰酶电极，对L-苯基丙氨酸、L-蛋氨酸在 $10^{-2} \sim 10^{-5} \mathrm{~mol} \cdot \mathrm{L}^{-1}$ 范围内，电位响应呈线性关系。

酶的反应具有专一性,但酶易失活,且酶的纯化及酶电极的制作目前有一定困难,因此酶电极的应用受到一定的限制,有待进一步研究开发和提高。

细菌电极也称微生物电极,是把某种细菌的悬浮体放在主体电极和透气膜之间制成。例如,粪链球菌具有高的L-精氨酸脱氨酶活性,将此菌层固定于带有渗析膜的氨电极顶端,制成精氨酸细菌电极。测定时精氨酸在粪链球菌作用下释放出 $NH_{3}$ ,通过测定 $NH_{3}$ 的浓度,可对 $5\times10^{-5}\sim5\times10^{-3}\ mol\cdot L^{-1}$ 范围内的L-精氨酸定量,电极寿命40天。另外细菌电极在工业上已用于生物需氧量(BOD)、乙酸、甲醇、谷氨酸等的测定。

生物电极是把动物或植物组织覆盖于主体电极上构成的。如用猪肾切片贴在氨电极表面制成的生物电极可测谷氨酰胺含量。用刀豆浆涂在氨电极表面制成的生物电极可测尿素含量。这种利用动植物组织细胞中含有的大量酶作为生物膜催化材料所构成的组织电极，制作简便经济。其中生物膜的固定技术是电极制作的关键，它决定了电极的使用寿命，对电极性能也有很大影响。

离子敏感场效应晶体管(ISFET)是一种微电子化学敏感元件,它是离子选择性电极制造工艺与半导体微电子制造技术相结合的产物。许多离子选择性电极敏感膜如晶体膜、PVC膜和酶膜等都可用来制作ISFET膜。ISFET是全固态器件,体积小,易于微型化,已在生物医学、环境、食品工业方面得到应用①。

离子选择性电极的膜电位及其选择性的估量 虽然离子选择性电极种类繁多,但它们用于电位分析主要都是利用其膜电位与待测离子活度之间有定量的关系。一般来说,对阳离子有响应的电极,其膜电位应为

$$
\varphi_ {\mathrm{膜}} = K + \frac {2 . 3 0 3 R T}{z F} \mathrm{lg} a _ {\mathrm{阳离子}} \tag {8-14}
$$

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 邓建斌, 李永利, 高鸿. 离子敏感场效应晶体管及其应用. 分析化学, 1995, 23(7): 842-849.</span></small>

对阴离子有响应的电极,其膜电位应为

$$
\varphi_ {\mathrm{膜}} = K - \frac {2 . 3 0 3 R T}{z F} \mathrm{lg} a _ {\mathrm{阴离子}} \tag {8-15}
$$

不同电极的 K 值不相同, 它与薄膜及内部溶液有关。式(8-14)和式(8-15)说明离子选择性电极在其工作范围内, 膜电位应符合能斯特方程式, 与待测离子活度的对数值呈线性关系, 这是应用离子选择性电极测定离子活度的基础。

应当指出,离子选择性电极不仅对待测离子有响应,有时对共存的其它离子也能产生膜电位。如测 pH 用的玻璃电极,除对  $H^{+}$ 响应外,对  $Na^{+}$ 也能产生响应,只是程度不同而已。考虑了  $Na^{+}$ 影响的 pH 玻璃电极的膜电位方程式为

$$
\varphi_ {\mathrm{膜}} = K + 0. 0 5 9 \mathrm{V} \lg (a _ {\mathrm{H} ^ {+}} + a _ {\mathrm{Na} ^ {+}} K _ {\mathrm{H} ^ {+}, \mathrm{Na} ^ {+}}) \tag {8-16}
$$

对一般离子选择性电极,若第i种待测离子电荷为 $z_{i}$ ,第j种离子干扰,电荷为 $z_{j}$ ,则考虑了干扰离子的影响后,膜电位的一般式为

$$
\varphi_ {\mathrm{膜}} = K \pm \frac {0 . 0 5 9 \mathrm{V}}{z} \lg \left[ a _ {i} + K _ {i j} (a _ {j}) ^ {z _ {i} / z _ {j}} \right] \tag {8-17}
$$

对阳离子响应的电极，$K$ 后一项取正值，对阴离子响应的电极，$K$ 后一项取负值。式中，$K_{ij}$ 称为电位选择性系数（selectivity coefficient）。通常 $K_{ij} < 1$，其意义为在实验条件相同时，产生相同电位的待测离子活度 $a_i$ 与干扰离子活度 $a_j$ 的比值 $a_i / a_j$，例如 $K_{ij} = 0.01$，就意味着 $a_j$ 等于 $a_i$ 的 100 倍时，$j$ 离子所提供的膜电位才与 $i$ 离子所提供的膜电位相等，即电极对 $i$ 离子的响应值等于对相同浓度的 $j$ 离子的响应值的 100 倍。显然，对任何离子选择性电极要求 $K_{ij}$ 愈小愈好。$K_{ij}$ 愈小，表示电极选择性愈高。例如，能测高 pH 的玻璃电极，$K_{\mathrm{H^{+},Na^{+}}}$ 可达 $10^{-15}$。

对选择性的估量也有用选择比表示的,即在同样实验条件下,能产生相同电位的干扰离子活度  $a_{j}$  与被测离子活度  $a_{i}$  的比值  $a_{j}/a_{i}$ ,其值为  $K_{ij}$  的倒数。

应当指出的是, $K_{ij}$ 值除了取决于i离子和j离子的性质外,还和实验条件及测定方法有关,因此不能直接利用 $K_{ij}$ 文献值作干扰校正,但用它可以判断杂质离子对欲测离子的干扰程度,对拟定分析方法时有重要参考价值。

利用  $K_{ij}$  可以估算某种干扰离子在测定中所造成的误差, 判断某种干扰离子存在下测定方法是否可行。

例 有一  $NO_{3}^{-}$ 离子选择性电极，对  $SO_{4}^{2-}$  的电位选择性系数  $K_{NO_{3}^{-},SO_{4}^{2-}}=4.1\times10^{-5}$ 。用此电极在  $1.0\ mol\cdot L^{-1}\ H_{2}SO_{4}$  介质中测定  $NO_{3}^{-}$ ，测得  $a_{NO_{3}^{-}}$  为  $8.2\times10^{-4}\ mol\cdot L^{-1}$ 。 $SO_{4}^{2-}$  引起的测量误差约是多少？

解: 测量误差= $\frac{K_{ij}\times(a_{j})^{z_{i}/z_{j}}}{a_{i}}\times100\%$

$$
= \frac {4 . 1 \times 10^{-5} \times (1.0)^{\frac{1}{2}}}{8.2 \times 10^{-4}}\times 100\% = 5.0\%
$$

即  $SO_{4}^{2-}$  引起的测量误差约为 5.0%。

离子选择性电极的测定线性范围及检出限 使用离子选择性电极检测离子活度(或浓度)时,常作标准曲线,如图8-9,直线部分AB段对应的活度(或浓度)范围称为离子选择性电极的线性范围。

根据 IUPAC 的建议, 检出限指对某一特定的分析方法, 在一定的置信水平下, 其测量信号等于空白信号(或噪声)的标准偏差的 2\~3 倍时其对应的浓度, 表示为

$$
q _ {1} = \frac {(2 \sim 3) s}{b}
$$

式中， $q_{1}$ 为检出限，单位可为 $\mu \mathrm{g} \cdot \mathrm{mL}^{-1}, \mu \mathrm{g} \cdot \mathrm{g}^{-1}$ 等；$s$ 为标准偏差；$b$ 为方法的灵敏度。一般取10次以上的空白信号或噪声计算 $s$ 值。

电极的检测下限受一些因素如实验条件、溶液的组成、电极的预处理情况等的影响会发生变化,实验时应特别注意。

此外,对离子选择性电极的响应时间(即参比电极与离子电极接触试液起直到电极电位值达到稳定值的95%或电位值波动在1 mV以内所需的时间)、电极的内阻、不对称电位以及温度系数和等电位点等特性,在选择或使用离子电极时都应注意。

## § 8-4 电位测定法

电位测定法也称直接电位测定法(direct potentiometric measurements),应用最多的是pH的电位测定及用离子选择性电极测定离子活度。

## pH 的电位测定

## 1. pH 的定义及测定基本原理

最初，$\mathrm{pH}$ 的定义为 $\mathrm{pH} = -\lg[\mathrm{H}^{+}]$ 。随着电化学理论的发展，发现影响化学反应的是离子的活度，用电位法测得的实际上是 $\mathrm{H}^{+}$ 的活度而不是浓度，因此 $\mathrm{pH}$ 被重新定义为 $\mathrm{pH} = -\lg a_{\mathrm{H}^{+}}$ 。

测定溶液的 pH 常用玻璃电极作指示电极, 甘汞电极作参比电极, 与待测溶液组成工作电池, 如图 8-8(a) 所示。现在的商品 pH 计更多的是使用复合 pH 玻璃电极 [图 8-8(b)] 来测定溶液的 pH。它是将 pH 玻璃电极和外参比电极集为一体, 外参比电极通过多孔陶瓷塞与未知 pH 的待测液相接触, 构成一个化学电池而实现 pH 的测定, 使用起来方便、快捷。

![](images/page_237_image_3.webp)

<details>
<summary>text_image</summary>

pH计或
电位计
玻璃电极
甘汞电极
</details>

(a) 用玻璃电极测定pH的工作电池示意图

![](images/page_237_image_5.webp)

<details>
<summary>text_image</summary>

pH计或电位计
内参比电极(银丝)
外参比电极
AgCl饱和的KCl水溶液
氯化银层
多孔陶瓷塞
AgCl饱和缓冲溶液(pH=7)
敏感玻璃膜
</details>

(b) 复合pH玻璃电极

图8-8

使用 pH 玻璃电极-甘汞电极构成电池时,电池可用下式表示:

Ag, AgCl | HCl | 玻璃 | 试液 || KCl(饱和) |  $Hg_{2}Cl_{2}$ , Hg

![](images/page_237_image_10.webp)

<details>
<summary>chemical</summary>

Chemical reaction equations showing glass electrode and gaseous electrode with associated chemical formulas
</details>

$\varphi_{L}$ 是液体接界电位 $^{①}$，上述电池的电动势为

$$
\begin{array}{l} E = \varphi_ {\mathrm{Hg} _ {2} \mathrm{Cl} _ {2} / \mathrm{Hg}} - \varphi_ {\mathrm{玻璃}} + \varphi_ {\mathrm{L}} \\ = \varphi_ {\mathrm{Hg} _ {2} \mathrm{Cl} _ {2} / \mathrm{Hg}} - \varphi_ {\mathrm{AgCl/Ag}} - \varphi_ {\mathrm{膜}} + \varphi_ {\mathrm{L}} \tag {8-18} \\ \end{array}
$$

由式(8-10)知

$$
\varphi_ {\mathrm{膜}} = K - 0. 0 5 9 \mathrm{VpH} _ {\mathrm{试}}
$$

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 在实际测试中，由于使用了盐桥，使液体接界电位减到很小，一般为 $1\sim 2\mathrm{mV}$ ，在电动势计算中可以忽略。</span></small>

代入式(8-18)得

$$
E = \varphi_ {\mathrm{Hg} _ {2} \mathrm{Cl} _ {2} / \mathrm{Hg}} - \varphi_ {\mathrm{AgCl/Ag}} - K + 0. 0 5 9 \mathrm{VpH} _ {\mathrm{试}} + \varphi_ {\mathrm{L}} \tag {8-19}
$$

式(8-19)中， $\varphi_{Hg_{2}Cl_{2}/Hg}$ 、 $\varphi_{AgCl/Ag}$ 、 $\varphi_{L}$  和 K 在一定条件下都是常数，将其合并为常数  $K'$ ，于是上式可表示为

$$
E = K ^ {\prime} + 0. 0 5 9 \mathrm{V} \mathrm{pH} _ {\text {试}} \tag {8-20}
$$

由式(8-20)可知,待测电池的电动势与试液的pH呈直线关系。若能求出E和 $K'$ 的值,就可求出试液的pH。E值可以通过测量得到, $K'$ 值除包括内、外参比电极的电极电位等常数外,还包括难以测量和计算的 $\varphi_{不对称}$ 和 $\varphi_{L}$ 。因此在实际工作中,不可能用式(8-20)直接计算pH,而是用一pH已经确定的标准缓冲溶液作为基准,比较包含待测溶液和包含标准缓冲溶液的两个工作电池的电动势来确定待测溶液的pH。

(1) pH 的实用定义 设有两种溶液 x 和 s, 其中 x 代表试液, s 代表 pH 已经确定的标准缓冲溶液。测量两种溶液 pH 的工作电池的电动势 E 分别为

对 $\mathrm{H}^{+}$ 可逆的电极 | 标准缓冲溶液 s 或试液 $x$ || 参比电极

$$
E _ {x} = K _ {x} ^ {\prime} + \frac {2 . 3 0 3 R T}{F} \mathrm{pH} _ {x} \tag {8-21}
$$

$$
E _ {\mathrm{s}} = K _ {\mathrm{s}} ^ {\prime} + \frac {2 . 3 0 3 R T}{F} \mathrm{pH} _ {\mathrm{s}} \tag {8-22}
$$

式中，$\mathrm{pH}_x$ 为试液的 $\mathrm{pH};\mathrm{pH}_{\mathrm{s}}$ 为标准缓冲溶液的 $\mathrm{pH}$ 。若测量 $E_{x}$ 和 $E_{s}$ 时的条件不变，假定 $K_x' = K_s'$，于是上列两式相减可得

$$
\mathrm{pH} _ {x} = \mathrm{pH} _ {\mathrm{s}} + \frac {E _ {x} - E _ {\mathrm{s}}}{2 . 3 0 3 R T / F} ① \tag {8-23}
$$

上式中  $pH_{s}$  为已确定的数值, 通过测量  $E_{x}$  和  $E_{s}$  的值就可得出  $pH_{x}$  。也就是说, 以标准缓冲溶液的  $pH_{s}$  为基准, 通过比较  $E_{x}$  和  $E_{s}$  的值而求出  $pH_{x}$ , 这就是按实际操作方式对水溶液的 pH 所给的实用定义 (或工作定义) (operational definition of pH)。

由式(8-23)还可以看出， $E_{x}$  和  $E_{s}$  的差值和  $pH_{x}$  与  $pH_{s}$  的差值呈直线关系，直线的斜率 2.303RT/F 是温度的函数。要了解 pH 计的工作原理必须注意这一关系。

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① IUPAC 已建议将此式作为 pH 的实用定义,通常也称为 pH 标度。</span></small>

式(8-23)是在假定 $K_{x}^{\prime}=K_{s}^{\prime}$ 的条件下得出的。在实验过程中某些因素的改变会使 $K^{\prime}$ 值发生变化而带来误差。例如，液体接界电位 $\varphi_{L}$ 可能随试液pH或成分的改变而改变，不对称电位可能随时间而变化，温度的变化也可能使各个电位值发生变化等。为了尽量减小误差，应该选用pH与待测溶液pH相近的标准缓冲溶液，在实验过程中应尽可能使溶液的温度保持恒定。

(2) pH 测定用的标准缓冲溶液 因为标准缓冲溶液是 pH 测定的基准, 所以标准缓冲溶液的配制及其 pH 的确定是非常重要的。一些国家的标准计量部门通过长期的工作, 采用尽可能完善的方法确定了若干种标准缓冲溶液的 pH。美国国家标准局采用下列电池对标准缓冲溶液精细测定, 得到相应的 pH:

$$
\mathrm{Pt} \mid \mathrm{H} _ {2} (1 0 0 \mathrm{kPa}) \mid \mathrm{H} ^ {+} \text {待测液,Cl} ^ {-} \mid \mathrm{AgCl,Ag}
$$

$$
E _ {\mathrm{电池}} = \varphi_ {\mathrm{AgCl/Ag}} ^ {\ominus} - \frac {R ^ {\prime} T}{F} \mathrm{lg} a _ {\mathrm{H} ^ {+}} - \frac {R ^ {\prime} T}{F} \mathrm{lg} [ \mathrm{Cl} ^ {-} ] \gamma_ {\mathrm{Cl} ^ {-}}
$$

式中  $R' = 2.303R$ 。在待测液中，加入不同浓度的  $Cl^{-}$ ，分别进行测试，然后把数据外推至  $Cl^{-}$ 浓度为 0，并对  $Cl^{-}$ 的活度系数  $\gamma_{Cl^{-}}$  用 Debye-Hückel 公式计算，对结果进行校正。

我国有关部门发布了六种 pH 标准缓冲溶液及其在 0\~95 ℃ 的 pH$_{s}$，表 8-7 列出该六种缓冲溶液于 0\~60 ℃ 的 pH$_{s}$。

表 8-7 pH 标准缓冲溶液的 pH$_{s}$

| 温度t/°C | 0.05 mol·kg-1四草酸氢钾 | 25°C饱和酒石酸氢钾 | 0.05 mol·kg-1邻苯二甲酸氢钾 | 0.025 mol·kg-1磷酸二氢钾0.025 mol·kg-1磷酸氢二钠 | 0.01 mol·kg-1硼砂 | 25°C饱和Ca(OH)2 |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 1.668 |  | 4.006 | 6.981 | 9.458 | 13.416 |
| 5 | 1.669 |  | 3.999 | 6.949 | 9.391 | 13.210 |
| 10 | 1.671 |  | 3.996 | 6.921 | 9.330 | 13.011 |
| 15 | 1.673 |  | 3.996 | 6.898 | 9.276 | 12.820 |
| 20 | 1.676 |  | 3.998 | 6.879 | 9.226 | 12.637 |
| 25 | 1.680 | 3.559 | 4.003 | 6.864 | 9.182 | 12.460 |
| 30 | 1.684 | 3.551 | 4.010 | 6.852 | 9.142 | 12.292 |
| 35 | 1.688 | 3.547 | 4.019 | 6.844 | 9.105 | 12.130 |
| 40 | 1.694 | 3.547 | 4.029 | 6.838 | 9.072 | 11.975 |
| 50 | 1.706 | 3.555 | 4.055 | 6.833 | 9.015 | 11.697 |
| 60 | 1.721 | 3.573 | 4.087 | 6.837 | 8.968 | 11.426 |

## 2. 测定 pH 的仪器——酸度计

酸度计(或称 pH 计)是根据 pH 的实用定义而设计的测定 pH 的仪器,它由电极和电位计两部分组成。电极与试液组成工作电池,电池的电动势用电位计测量。按照测量电池电动势的方式不同,酸度计可分为直读式和补偿式两种类型。近年来投产的一些仪器,如智能型酸度计,pH 测量范围为 -2.000\~19.999,mV 测量范围为 -1999\~+1999,解析度为 0.001 pH,pH 准确度为 ±0.005。测量配记录仪或与计算机联用,还可配各种离子选择性电极进行离子浓度的测定。仪器使用方法可参阅相关说明书。

## 离子活(浓)度的测定

## 1. 测定离子活(浓)度的基本原理

与用 pH 指示电极测定溶液 pH 类似, 用离子选择性电极测定离子活度时是把离子选择性电极与参比电极浸入待测溶液组成电池, 并测量其电动势。例如, 使用氟离子选择性电极测定  $F^{-}$  活(浓)度时组成如下的电池:

$$
\mathrm{Hg,Hg_2Cl_2} \mid \mathrm{KCl(饱和)} \parallel \text {试液} \mid \mathrm{LaF_3} \mid \mathrm{NaF,NaCl} \mid \mathrm{AgCl,Ag}
$$

$$
\leftarrow \text {甘汞电极} \longrightarrow \mid \varphi \text {膜} \leftarrow \text {氟离子电极} \longrightarrow
$$

若忽略液接电位,则电池电动势

$$
E = (\varphi_ {\mathrm{AgCl/Ag}} + \varphi_ {\mathrm{膜}}) - \varphi_ {\mathrm {Hg_ {2} Cl_ {2} /Hg}} \tag {8-24}
$$

氟离子电极

由式(8-11)可知

$$
\varphi_ {\mathrm{膜}} = K - 0. 0 5 9 \mathrm{V} \lg a _ {\mathrm{F-}}
$$

代入式(8-24)得

$$
\begin{array}{l} E = \underbrace {\varphi_ {\mathrm{AgCl/Ag}} + K - \varphi_ {\mathrm {Hg_ {2} Cl_ {2} /Hg}}} _ {K ^ {\prime}} - 0. 0 5 9 \mathrm{V} \lg a _ {\mathrm{F} ^ {-}} \\ = K ^ {\prime} - 0. 0 5 9 \mathrm{V} \lg a _ {\mathrm{F} ^ {-}} \tag {8-25} \\ \end{array}
$$

式中， $K'$ 为一常数。

对于各种离子选择性电极,可以得出如下一般公式:

$$
E = K ^ {\prime} \pm \frac {2 . 3 0 3 R T}{z F} \mathrm{lg} a \tag {8-26}
$$

当离子选择性电极作正极时,对阳离子响应的电极, $K'$ 后面一项取正值,对阴离子响应的电极, $K'$ 后面一项取负值;当离子选择性电极作负极时, $K'$ 后面一项数值正好相反。 $K'$ 的数值取决于薄膜、内参比溶液及内外参比电极的电极电位等。

式(8-26)说明工作电池的电动势在一定条件下与待测离子的活度的对数值呈直线关系,通过测量电动势可以测定待测离子的活(浓)度。

利用式(8-26)，与测定溶液 $\mathrm{pH}$ 的办法一样，可利用已知离子活度的标准溶液为基准，比较包含待测试液和包含标准溶液的两个工作电池的电动势来确定待测试液的离子活度。但是目前除了IUPAC建议用于校正 $\mathrm{Cl^-}$ 、$\mathrm{Na^+}$ 、$\mathrm{Ca^{2+}}$ 、$\mathrm{F^-}$ 离子电极用的标准参比溶液 $\mathrm{NaCl}$ 、$\mathrm{KF}$ 、$\mathrm{CaCl_2}$ 外，其它的离子选择性电极校正用标准溶液尚未见报道。因此，逐步建立与使用离子活度标准无疑是今后工作的一个方向。目前常用已知离子浓度的标准溶液进行待测试液离子浓度的测定。

## 2. 测定离子活度的方法

(1) 标准曲线法 将指示电极和参比电极插入一系列含有不同浓度的待测

离子的标准溶液中，并在其中加入一定的惰性电解质（称为总离子强度调节缓冲液，TISAB $^{①}$ ），测定所组成的各个电池的电动势，并绘制 $E_{电池}-\lg c_{i}$ 或 $E_{电池}-pM$ 关系曲线，如图8-9所示。在一定浓度范围内，关系曲线是一条直线。然后在待测试液中也加入同样的TISAB溶液，并用同一对电极测定其电动势 $E_{x}$ ，再从标准曲线上查出相应的 $c_{x}$ 。

应当注意,离子选择性电极的膜电位依赖于离子活度(而不是浓度):

![](images/page_241_chart_9.webp)

<details>
<summary>line</summary>

| -lgci | E/mV |
| --- | --- |
| 2 | ~0 |
| 3 | ~15 |
| 5 | ~145 |
</details>

图8-9 标准曲线

$$
\varphi_ {\mathrm{膜}} = K + \frac {2 . 3 0 3 R T}{z F} \mathrm{lg} a _ {i} (\mathrm{阳离子})
$$

只有当离子活度系数固定不变时,膜电位才与浓度的对数值呈直线关系:

$$
\begin{array}{l} \varphi_ {\mathrm{膜}} = K + \frac {2 . 3 0 3 R T}{z F} \mathrm{lg} (\gamma_ {i} c _ {i}) \\ = K ^ {\prime} + \frac {2 . 3 0 3 R T}{z F} \lg c _ {i} \tag {8-27} \\ \end{array}
$$

式中， $K'$ 为在一定的离子强度下新的常数； $\gamma$ 为离子的活度系数。

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① TISAB 是 total ionic strength adjustment buffer 的英文缩写。通常由惰性电解质，金属配位剂（作掩蔽剂）及 pH 缓冲剂组成。</span></small>

所以,必须把离子强度较大的溶液加到标准溶液和试液中,使溶液的离子强度固定,从而使离子活度系数不变。而且对试液和标准溶液的测定应尽可能在相同的条件下进行,$K'$值保持基本一致,才可以用标准曲线法来测定离子的浓度。测定$F^{-}$时,常用的TISAB组成为NaCl($1\ \mathrm{mol}\cdot\mathrm{L}^{-1}$)、HOAc($0.25\ \mathrm{mol}\cdot\mathrm{L}^{-1}$)、NaOAc($0.75\ \mathrm{mol}\cdot\mathrm{L}^{-1}$)及柠檬酸钠($0.00\mathrm{~l}\ \mathrm{mol}\cdot\mathrm{L}^{-1}$),它可以维持溶液有较大而稳定的离子强度($1.75\ \mathrm{mol}\cdot\mathrm{L}^{-1}$)和适宜的pH(约为5.0),其中的柠檬酸钠用以掩蔽$Fe^{3+}$、$Al^{3+}$,避免它们对测定$F^{-}$的干扰。

本法所得标准曲线不如分光光度法的标准曲线稳定,这与K值易受温度、搅拌速度及液接电位等影响有关,这些影响常表现为标准曲线发生平移,实际工作时,每次可检查标准曲线上的1\~2点,再通过1\~2点作标准曲线的平行线,供分析试液使用。

（2）标准加入法 不难理解，上述方法只能用来测定游离离子的活（浓）度。若试样为金属离子溶液，离子强度比较大，且溶液中存在配位剂，要测定金属离子总浓度（包括游离的和配位的），则可采用标准加入法。

设某一试液待测离子浓度为 $c_{x}$ ，体积为 $V_{0}$ ，测得工作电池电动势为 $E_{1}, E_{1}$ 与 $c_{x}$ 符合如下关系:

$$
E _ {1} = K ^ {\prime} + \frac {2 . 3 0 3 R T}{z F} \lg (x _ {1} \gamma_ {1} c _ {x}) \tag {8-28}
$$

式中， $\gamma_{1}$  为活度系数； $x_{1}$  为游离（即未配位的）离子的分数。

然后，在试液中准确加入一小体积 $V_{\mathrm{s}}$ （约为试液体积的1/100）的待测离子的标准溶液（浓度为 $c_{\mathrm{s}}$ ，此处 $c_{\mathrm{s}}$ 约为 $c_{x}$ 的100倍）①，测得工作电池电动势为 $E_{2}$，于是

$$
E _ {2} = K ^ {\prime} + \frac {2 . 3 0 3 R T}{z F} \mathrm{lg} (x _ {2} \gamma_ {2} c _ {x} + x _ {2} \gamma_ {2} \Delta c) \tag {8-29}
$$

这里  $\Delta c$  是加入标准溶液后试样浓度的增加量:

$$
\Delta c = \frac {V _ {\mathrm{s}} c _ {\mathrm{s}}}{V _ {0}}
$$

式(8-29)中， $\gamma_{2}$  和  $x_{2}$  分别为加入标准溶液后的活度系数和游离离子的分数。由于  $V_{s} \ll V_{0}$ ，试液的活度系数可认为实际上保持恒定，即  $\gamma_{1} \approx \gamma_{2}$ ，假定  $x_{1} \approx x_{2}$ ，则

$$
E _ {2} - E _ {1} = \Delta E = \frac {2 . 3 0 3 R T}{z F} \mathrm{lg} \left(1 + \frac {\Delta c}{c _ {x}}\right)
$$

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 加入小体积  $V_{s}$  的标准溶液后，应使溶液中增加的浓度尽量与待测试液原来的浓度接近，以提高方法的准确度。</span></small>

令 $S = \frac{2.303RT}{zF}$ ，则

$$
\Delta E = S \lg \left(1 + \frac {\Delta c}{c _ {x}}\right)
$$

即

$$
c _ {x} = \Delta c (1 0 ^ {\Delta E / S} - 1) ^ {- 1} \tag {8-30}
$$

此法的优点是仅需一种标准溶液,操作简单快速,适用于组成比较复杂,份数较少的试样。为获得正确结果,必须保证加入标准溶液后,试液离子强度无显著变化。

在使用标准加入法时,如果用作图求算待测离子浓度,则此法称为格氏作图法,具体内容可参考有关资料 $^{①}$ 。

## 3. 影响测定准确度的因素

从电极性能、待测离子的性质等方面考虑,影响测定准确度的主要因素有如下几种。

（1）温度 由式(8-26)可知, 温度 T 不但影响直线的斜率, 也影响直线的截距,  $K'$  包括参比电极电位、膜的内表面膜电位、液接电位等。这些电位数值都与温度有关, 所以在整个测定过程中保持温度恒定, 可以提高测定的准确度。
（2）电动势的测量 电动势测量的准确度直接影响测定的准确度。由式(8-26)知可 E 随  $\lg a$  改变而变化，则

$$
\mathrm{d} E = \frac {R T}{z F} \frac {\mathrm{d} a}{a}
$$

25 ℃ 时

$$
\frac {R T}{z F} = \frac {0 . 0 2 5 6 8}{z}
$$

故

$$
\frac {\mathrm{d} a}{a} = \frac {z \mathrm{d} E}{0 . 0 2 5 6 8}
$$

如果仪器读数 E 发生 1 mV 测量误差, 即  $dE \approx \Delta E = \pm 1$  mV, 则活度(或浓度)相对偏差  $\frac{|\Delta a|}{a} \approx 3.9z\%$ , 对一价离子 (z=1) 相对偏差为 3.9%, 对二价离子 (z=2) 相对偏差为 7.8%。因此, 测量电位所用的仪器必须具有很高的灵敏度和相当的准确性。事实上, 测量误差是很难消除的。

另外,在测定过程中,为了使  $K'$  值基本上保持不变,必须严格控制实验条

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 徐培方, 王正猛. 仪器分析(一): 电化学分析. 北京: 地质出版社, 1985.</span></small>

件。但 $K^{\prime}$ 值的漂移总是难免的，所以应在使用前进行校正。

(3) 干扰离子 干扰的发生,有的是由于它能直接与电极发生作用,有的是由于它能与待测离子反应生成一种在电极上不发生响应的物质。干扰离子的存在,不仅给测定带来误差,而且使电极响应时间增长。
为了消除干扰离子的影响,可以加入掩蔽剂,只有在必要时才预先分离干扰离子。
(4) 溶液的 $\mathrm{pH} \quad \mathrm{H}^{+}$ 或 $\mathrm{OH}^{-}$ 能影响某些测定, 所以必须控制溶液的 $\mathrm{pH}$, 必要时, 应使用缓冲剂。如用氟离子选择性电极测定 $\mathrm{F}^{-}$ 时 $\mathrm{pH}$ 控制在 $5 \sim 7$ 。又如用以测定一价阳离子的玻璃电极 (如钠电极), 一般对 $\mathrm{H}^{+}$ 敏感, 所以试液的 $\mathrm{pH}$ 不能太小。
(5) 待测离子浓度 电极可以测定的浓度范围大体是 $10^{-1} \sim 10^{-6} \mathrm{~mol} \cdot \mathrm{L}^{-1}$, 检测下限主要由构成膜的活性体系本身的性质所决定。例如, 沉淀膜电极所能测定的离子活度不能低于沉淀本身溶解而产生的离子活度。测定的浓度范围还与电极的种类、电极的质量、共存离子的干扰和溶液的 $\mathrm{pH}$ 等有关, 干扰离子浓度越高, 可能测定的离子浓度下限就越高。
(6) 电位平衡时间 所谓电位平衡时间是指电极浸入试液后获得稳定的电位所需的时间。平衡时间越短越好, 它与以下几个因素有关:
① 待测离子到达电极表面的速率 搅拌溶液可提高待测离子到达电极表面的速率。
② 待测溶液浓度 通常情况下,电极在浓溶液中比在稀溶液中响应快,溶液越稀,电极响应时间越长。
③ 膜厚度 在保证有良好的机械性能条件下,薄膜越薄,响应越快。
④介质离子强度 通常情况下,在含有大量非干扰离子的场合,响应比较快。
⑤ 薄膜表面光洁度 薄膜表面光洁的比不光洁的响应快。

## 离子选择性电极的应用

用离子选择性电极进行测定的优点主要是快速、简便。由于电极对待测离子有选择性响应，因此常常可以避免分离干扰离子的麻烦手续。对于不透明溶液和某些黏稠液，也可直接测量。电极响应很快，在多数情况下响应是瞬时的，测定所需的试样很少，若使用特制的电极，所需试液可以少至几微升。与其它仪器分析方法比较，本法所需的仪器设备较为简单。由于具有上述优点，离子选择性电极技术发展很快，现有的商品离子选择性电极，国内外已达30余种，可用以直接或间接测定50多种离子，应用于各个领域。我国对离子选择性电极技术进行了广泛的研究，已制成 $Na^{+}$ 、 $K^{+}$ 、 $Ag^{+}$ 、 $F^{-}$ 、 $Cl^{-}$ 、 $Br^{-}$ 、 $I^{-}$ 、 $S^{2-}$ 、 $CN^{-}$ 、 $NO_{3}^{-}$ 、 $NH_{3}$ 和 $SO_{2}$ 等离子选择性电极。生物电极也逐步得到应用，如血液中葡萄糖的检测。离子选择性电极在生产过程控制和环境监测方面也得到应用。

离子选择性电极不仅用于直接法测定,它作为指示电极也广泛应用于电位滴定法中,从而扩展了电位滴定应用的范围。

总之,离子选择性电极的应用是很有发展前途的,但用于痕量物质的测定还有待进一步研究。

目前,关于膜电极的有关理论、电极制造、消除干扰以提高电极的选择性能方面,都需要进一步研究和完善。

## § 8-5 电位滴定法

当滴定反应平衡常数较小,滴定突跃不明显,或试液有色、浑浊,用指示剂指示终点有困难时,可以采用电位滴定法,即根据滴定过程中化学计量点附近的电位突跃来确定终点。

电位滴定法以测量电位变化为基础,它比直接电位法具有较高的准确度和精密度。

## 电位滴定法的基本仪器装置

电位滴定法所用的基本仪器装置如图8-10所示，包括滴定管、滴定池、指示电极、参比电极、搅拌器和测量电动势的仪器。测量电动势可以用电位计，也可以用直流毫伏计。因为在电位滴定的过程中需多次测量电动势，所以使用能直接读数的毫伏计较为方便。

在滴定过程中,每加一次滴定剂,测量一次电动势,直到超过化学计量点为止。这样就得到一系列的滴定剂用量(V)和相应的电动势(E)数值。表8-8是用 $0.1\ mol\cdot L^{-1}$   $AgNO_{3}$ 溶液滴定NaCl溶液时所得到的数据。指示电极是银电极,参比电极是饱和甘汞电极 $^{①}$ 。

![](images/page_245_image_12.webp)

<details>
<summary>text_image</summary>

1
2
3
4
5
6
7
</details>

图 8-10 电位滴定用的基本仪器装置

1—滴定管；2—指示电极；3—滴定池；

4—电磁搅拌器；5—搅拌棒；

6—电位计；7—参比电极

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 如果单盐桥电极的填充溶液中，含有待测离子或会干扰电极对待测离子响应的某种离子（如Cl⁻对AgNO₃滴定卤素离子发生干扰），则应使用双盐桥参比电极，它包括内填充溶液室和外填充溶液室，由一个陶瓷塞相连，外填充液常用KNO₃、K₂SO₄溶液等。</span></small>

表 8-8 用 ${0.1}\mathrm{\;{mol}} \cdot  {\mathrm{L}}^{-1}{\mathrm{{AgNO}}}_{3}$ 溶液滴定 $\mathrm{{NaCl}}$ 溶液

<table><tr><td> $V_{\text{AgNO}_3}$ /mL</td><td> $\frac{E}{V}$ </td><td> $\frac{\Delta E/\Delta V}{V}$ </td><td> $\frac{\Delta^2E}{\Delta V^2}$ </td><td> $V_{\text{AgNO}_3}$ /mL</td><td> $\frac{E}{V}$ </td><td> $\frac{\Delta E/\Delta V}{V}$ </td><td> $\frac{\Delta^2E}{\Delta V^2}$ </td></tr><tr><td>5.0</td><td>0.062</td><td rowspan="2">0.002</td><td rowspan="2"></td><td>24.20</td><td>0.194</td><td>0.39</td><td>2.8</td></tr><tr><td>15.0</td><td>0.085</td><td>24.30</td><td>0.233</td><td>0.83</td><td>4.4</td></tr><tr><td>20.0</td><td>0.107</td><td>0.004</td><td></td><td>24.40</td><td>0.316</td><td>0.24</td><td>-5.9</td></tr><tr><td>22.0</td><td>0.123</td><td>0.008</td><td></td><td>24.50</td><td>0.340</td><td>0.11</td><td>-1.3</td></tr><tr><td>23.0</td><td>0.138</td><td>0.015</td><td></td><td>24.60</td><td>0.351</td><td>0.07</td><td>-0.4</td></tr><tr><td>23.50</td><td>0.146</td><td>0.016</td><td></td><td>24.70</td><td>0.358</td><td>0.050</td><td></td></tr><tr><td>23.80</td><td>0.161</td><td>0.050</td><td></td><td>25.00</td><td>0.373</td><td>0.024</td><td></td></tr><tr><td>24.00</td><td>0.174</td><td>0.065</td><td></td><td>25.50</td><td>0.385</td><td></td><td></td></tr><tr><td>24.10</td><td>0.183</td><td>0.09</td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td>0.11</td><td></td><td></td><td></td><td></td><td></td></tr></table>

## 电位滴定终点的确定

利用表 8-8 数据, 可用下列方法确定终点。

## 1. $E - V$ 曲线法

用表 8-8 数据绘制 E-V 曲线, 如图 8-11 所示, E(纵轴) 代表电池电动势 (V 或 mV), V(横轴) 代表所加滴定剂的体积, 在 S 形滴定曲线上, 作两条与滴定曲线相切的平行直线, 两平行线的等分线与曲线的交点为曲线的拐点, 对应的体积即滴定至终点时所需的体积。

## 2.  $\Delta E/\Delta V-V$  曲线法

$\Delta E/\Delta V$  代表 E 的变化值与相对应的加入滴定剂体积的增量( $\Delta V$ )的比,它是

$\frac{dE}{dV}$ 的估计值。例如，在24.10 mL和24.20 mL之间，相应的

$$
\frac {\Delta E}{\Delta V} = \frac {0 . 1 9 4 - 0 . 1 8 3}{2 4 . 2 0 - 2 4 . 1 0} = 0. 1 1
$$

用表 8-8 中  $\Delta E/\Delta V$  值绘成  $\Delta E/\Delta V-V$  曲线, 如图 8-12 所示。曲线的最高点对应于滴定终点。曲线的一部分是用外延法绘出的。

## 3. $\Delta^2 E / \Delta V^2 - V$ （二级微商）法

这种方法基于  $\Delta E/\Delta V-V$  曲线的最高点正是二级微商  $\Delta^{2}E/\Delta V^{2}$  等于零处。可以通过绘制二级微商曲线  $(\Delta^{2}E/\Delta V^{2}-V)$  图（如图 8-13 所示）或通过计算求得终点。例如，对应于 24.30 mL，有

![](images/page_246_chart_15.webp)

<details>
<summary>line</summary>

| V_AgNO3/mL | E/V |
| --- | --- |
| ~22.0 | ~0.115 |
| ~22.8 | ~0.13 |
| ~23.2 | ~0.145 |
| ~23.6 | ~0.16 |
| ~23.8 | ~0.175 |
| ~24.1 | 0.20 |
| ~24.3 | 0.305 |
| ~24.4 | 0.33 |
| ~24.5 | 0.35 |
| ~24.8 | 0.37 |
| ~25.6 | 0.395 |
</details>

图8-11 $E - V$ 曲线

$$
\frac {\Delta^ {2} E}{\Delta V ^ {2}} = \frac {\left(\frac {\Delta E}{\Delta V}\right) _ {2} - \left(\frac {\Delta E}{\Delta V}\right) _ {1} ^ {(1)}}{\Delta V} = \frac {0 . 8 3 - 0 . 3 9}{2 4 . 3 5 - 2 4 . 2 5} = 4. 4
$$

![](images/page_247_chart_4.webp)

<details>
<summary>line</summary>

| V_AgNO3/mL | \(\Delta E/\Delta V\) |
| --- | --- |
| ~22.5 | ~0.03 |
| ~23.1 | ~0.04 |
| ~23.6 | ~0.07 |
| ~23.9 | ~0.11 |
| ~24.3 | ~0.38 |
| ~24.5 | ~0.82 |
| ~24.7 | ~0.24 |
| ~24.9 | ~0.16 |
| ~25.2 | ~0.08 |
| ~25.5 | ~0.04 |
| ~25.8 | ~0.03 |
</details>

图8-12 $\frac{\Delta E}{\Delta V} -V$ 曲线

![](images/page_247_chart_6.webp)

<details>
<summary>line</summary>

| V_AgNO3/mL | \(\Delta^{2}E/\Delta V^{2}\) |
| --- | --- |
| ~24.5 | ~5.0 |
| ~24.1 | ~3.1 |
| ~24.7 | ~-1.4 |
| ~24.6 | ~-5.1 |
</details>

图8-13 $\frac{\Delta^2E}{\Delta V^2} -V$ 曲线

对应于 24.40 mL, 有

$$
\frac {\Delta^ {2} E}{\Delta V ^ {2}} = \frac {0 . 2 4 - 0 . 8 3}{2 4 . 4 5 - 2 4 . 3 5} = - 5. 9
$$

用内插法算出对应于  $\Delta^{2}E/\Delta V^{2}$  等于零时的体积:

$$
V = 2 4. 3 0 \mathrm{mL} + 0. 1 0 \times \frac {4 . 4}{4 . 4 + 5 . 9} \mathrm{mL} = 2 4. 3 4 \mathrm{mL}
$$

这就是滴定终点时  $AgNO_{3}$  溶液的消耗量。

此外,还可以用直线法确定终点,具体请参阅《线性滴定法》(汪葆浚,樊行雪,吴婉华编,高等教育出版社1985年出版)。

## 电位滴定法的应用

电位滴定法在滴定分析中应用非常广泛,除能应用于各类滴定分析外,还能用以测定一些化学常数,如酸(碱)的解离常数、电对的条件电极电位等。下面简单介绍其在各类滴定分析中的应用。

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 为简便计，$\Delta^2 E / \Delta V^2$ 之值可用表8-8中第三栏内 $\Delta E / \Delta V$ 的后一数值减去前一数值而得到。</span></small>

## 1. 酸碱滴定

一般酸碱滴定都可使用电位滴定法,尤其是对弱酸弱碱的滴定,使用电位滴定法更有实际意义。滴定中常用玻璃电极、锑电极等作指示电极,用甘汞电极作参比电极。

太弱的酸和碱或不易溶于水而溶于有机溶剂的酸(碱),不能在水溶液中滴定,可以改在非水溶液中进行。很多非水滴定都可以用电位法指示终点。例如在乙酸介质中可以用  $HClO_{4}$  溶液滴定吡啶,在乙醇介质中可以用 HCl 溶液滴定三乙醇胺,在异丙醇和乙二醇的混合介质中可滴定苯胺和生物碱,在二甲基甲酰胺或乙二胺介质中可以滴定苯酚及其它弱酸,在丙酮介质中可以滴定高氯酸、盐酸、水杨酸的混合物等。

又如测定润滑剂、防腐剂、有机工业原料等有机物质中游离酸或化合酸时，因这些有机物质不溶于水，所以必须将它们溶于有机溶剂后再用氢氧化钾的乙醇溶液来进行电位滴定。

## 2. 沉淀滴定

在沉淀滴定中使用最广泛的指示电极是银电极,参比电极用甘汞电极或玻璃电极,如 NaCl 滴定  $\mathrm{AgNO_{3}(SCE-Ag)}$  。滴定  $Ag^{+}$ 或卤素离子时应用双盐桥甘汞电极,选用  $NH_{4}NO_{3}$  或  $KNO_{3}$  作外盐桥溶液。以银电极为指示电极,可用  $AgNO_{3}$  溶液滴定  $Cl^{-}$ 、 $Br^{-}$ 、 $I^{-}$ 、 $CNS^{-}$ 、 $S^{2-}$ 、 $CN^{-}$ 等离子及一些有机酸的阴离子。

此外以汞电极作指示电极,可用  $HgNO_{3}$  溶液滴定  $Cl^{-}$ 、 $I^{-}$ 、 $Br^{-}$ 、 $S^{2-}$ 、 $SCN^{-}$ 、 $C_{2}O_{4}^{2-}$  等离子;用铂电极作指示电极,可用  $\mathrm{K}_{4}\left[\mathrm{Fe}\left(\mathrm{CN}\right)_{6}\right]$  溶液滴定  $Pb^{2+}$ 、 $Cd^{2+}$ 、 $Zn^{2+}$ 、 $Ba^{2+}$  等离子,还可间接测定  $SO_{4}^{2-}$ 。也可以用卤化银薄膜电极或硫化银薄膜电极等离子选择性电极作指示电极,用  $AgNO_{3}$  溶液滴定  $Cl^{-}$ 、 $Br^{-}$ 、 $I^{-}$ 、 $S^{2-}$  等离子,如  $AgNO_{3}$  滴定 KCl[SCE-Ag(或 ISE)]。这些离子选择性电极与传统的银电极相比,具有较能抗表面中毒等优点。

当滴定剂与数种待测离子生成的不同沉淀的溶度积差别相当大时,可以进行连续滴定而不需预先进行分离。例如,对  $Cl^{-}$ 、 $Br^{-}$ 和  $I^{-}$ 的混合物,可以进行连续滴定。图 8-14 为采用银电极作指示电极,用  $AgNO_{3}$  溶液连续滴定氯化物、溴化物和碘化物混合溶液的滴定曲线。由于 AgI 的溶度积最小,碘离子的滴定突跃最先出现,然后是溴离子,最后是氯离子。

## 3. 氧化还原滴定

在氧化还原滴定中，一般以铂（或金）电极为指示电极，以甘汞电极或钨电极为参比电极。若将铂电极浸入含有氧化还原体系的溶液中时，电极电位

$$
\varphi = \varphi^ {\ominus} + \frac {0 . 0 5 9 \mathrm{V}}{z} \lg \frac {a _ {\mathrm{Ox}}}{a _ {\mathrm{Red}}}
$$

在氧化还原滴定中,化学计量点附近  $a_{Ox}/a_{Red}$  发生急剧变化,使铂电极电位发生突跃。

以铂电极为指示电极,可以用 $KMnO_{4}$ 溶液滴定 $I^{-}$、$NO_{2}^{-}$、$Fe^{2+}$、$V^{4+}$、$Sn^{2+}$、$C_{2}O_{4}^{2-}$ 等离子,用 $K_{2}Cr_{2}O_{7}$ 溶液滴定 $Fe^{2+}$、$Sn^{2+}$、$I^{-}$、$Sb^{3+}$ 等离子,用 $K_{3}[Fe(CN)_{6}]$ 溶液滴定 $Co^{2+}$ 等离子。

![](images/page_249_chart_6.webp)

<details>
<summary>line</summary>

| Ion | Potential (V) |
| --- | --- |
| \(I^{-}\) | ~0.05 |
| \(Br^{-}\) | ~0.15 |
| \(C1^{-}\) | ~0.30 |
</details>

图 8-14 用  $0.1 \, mol \cdot L^{-1}$  的

$AgNO_{3}$  溶液连续滴定  $Cl^{-}$ 、 $Br^{-}$ 、 $I^{-}$

(各  $0.1 \, mol \cdot L^{-1}$ ) 混合液的理论滴定曲线，

虚线表示单独滴定  $I^{-}$  和  $Br^{-}$  的曲线

## 4. 配位滴定

在配位滴定中以使用 EDTA 的配位滴定法应用最为广泛。使用 EDTA 的电位滴定法有两种。最早的方法是利用待测离子的变价的氧化还原体系进行电位滴定，即利用某些氧化还原体系（如  $Fe^{3+}/Fe^{2+}$ 、 $Cu^{2+}/Cu^{+}$ 等）在滴定过程中的电位变化来确定终点。指示电极用铂电极，参比电极用甘汞电极。后来，使用汞电极的电位滴定受到人们的重视。使用汞电极为指示电极，可用 EDTA 滴定  $Cu^{2+}$ 、 $Zn^{2+}$ 、 $Ca^{2+}$ 、 $Mg^{2+}$  和  $Al^{3+}$  等多种金属离子。

配位滴定的终点也可以用离子选择性电极指示。例如，以氟离子选择性电极为指示电极，可以用镧滴定氟化物，可以用氟化物滴定铝。以  $Ca^{2+}$  电极作指示电极，可以用 EDTA 滴定钙等。电位滴定法把离子选择性电极的使用范围更加扩大了，可以测定某些对电极没有选择性的离子（如  $Al^{3+}$ ）。

各类滴定法中经常使用的电极归纳于表 8-9 中。

表 8-9 用于各类滴定法的电极

| 滴定方法 | 参比电极 | 指示电极 |
| --- | --- | --- |
| 酸碱滴定 | 甘汞电极 | 玻璃电极,锑电极 |
| 沉淀滴定 | 甘汞电极,玻璃电极 | 银电极,硫化银薄膜电极,等离子选择性电极 |
| 氧化还原滴定 | 甘汞电极,钨电极,玻璃电极 | 铂电极 |
| 配位滴定 | 甘汞电极 | 铂电极,汞电极,银电极,氟电极,钙电极等离子选择性电极 |

随着电极技术的发展,各种电极的开发和生产,电位滴定技术与电子和计算机科技等紧密结合,用计算机自动控制滴定过程,判断滴定终点采集滴定数据,计算滴定结果,再连接自动试样处理器等辅助设备,组成了全自动连续滴定分析系统。目前,国内外厂家生产了各种新型自动电位滴定仪,正广泛用于石油、化工、生化、制药、环保、食品以及常规应用等各方面。

## § 8-6 电位分析法计算示例

例 1 计算下列电池的电动势(25℃):

$\mathrm{Hg,Hg_2Cl_2}\mid \mathrm{KCl(0.10mol\cdot L^{-1})}\parallel$ 邻苯二甲酸氢钾（ $0.050\mathrm{mol}\cdot \mathrm{L}^{-1}$ ） $\mid \mathrm{H}_2(100\mathrm{kPa})\mid \mathrm{Pt}$

解:以 KHP 表示邻苯二甲酸氢钾，由表 8-1 知  $0.1 \, mol \cdot L^{-1}$  甘汞电极  $25^{\circ}C$  时， $\varphi = 0.336 \, V$ ，由附录二， $H_{2}P$  的  $pK_{a_{1}} = 2.89, pK_{a_{2}} = 5.54$ ，根据  $E = \varphi_{(+)} - \varphi_{(-)} = \varphi_{2H^{+}/H_{2}} - 0.336 \, V$ ，

而 $\varphi_{\mathrm{2H^{+} / H_2}} = \varphi_{\mathrm{2H^{+} / H_2}}^{\ominus} + \frac{0.059\mathrm{V}}{2}\mathrm{lg[H^{+}]^{2}} = 0.059\mathrm{V}\mathrm{lg[H^{+} ]}$

$$
\approx 0. 0 5 9 \mathrm{V} \lg \sqrt {K _ {\mathrm{a} _ {1}} K _ {\mathrm{a} _ {2}}} \approx 0. 0 5 9 \mathrm{V} \times (- 4. 2 2) = - 0. 2 4 9 \mathrm{V}
$$

故

$$
E = - 0. 2 4 9 \mathrm{V} - 0. 3 3 6 \mathrm{V} = - 0. 5 8 5 \mathrm{V}
$$

例 2 下列电池:

$$
\mathrm{S} ^ {2 -} \text {选择电极} \mid c _ {\mathrm{S} ^ {2 -}} (1. 0 0 \times 1 0 ^ {- 3} \mathrm{mol} \cdot \mathrm{L} ^ {- 1}) \mid \mathrm{SCE}
$$

测定其电动势,25℃时为-0.315 V,用含 $S^{2-}$ 试液代替已知 $S^{2-}$ 浓度的溶液,测得其电动势为-0.248 V。计算试液中 $S^{2-}$ 的浓度。

解:本题中离子选择性电极作负极,则式(8-26)改为

$$
E = K ^ {\prime} + \frac {0 . 0 5 9 \mathrm{V}}{2} \mathrm{lg} a _ {\mathrm{s} ^ {2 -}}
$$

即

$$
- 0. 3 1 5 \mathrm{V} = K ^ {\prime} + \frac {0 . 0 5 9 \mathrm{V}}{2} \lg 1. 0 0 \times 1 0 ^ {- 3} \tag {1}
$$

$$
- 0. 2 4 8 \mathrm{V} = K ^ {\prime} + \frac {0 . 0 5 9 \mathrm{V}}{2} \lg c _ {\mathrm{s} ^ {2 -}} \tag {2}
$$

(1)-(2)整理得 $\frac{(-0.315+0.248)\mathrm{V}\times2}{0.059\mathrm{~V}}=-3-\lg c_{\mathrm{S}^{2-}}$

即 $\lg c_{S^{2-}} = -0.73$ $c_{S^{2-}} = 10^{-0.73}\mathrm{mol}\cdot \mathrm{L}^{-1} = 0.186\mathrm{mol}\cdot \mathrm{L}^{-1}$

试液中  $S^{2-}$  的浓度 0.186 mol·L $^{-1}$ 。

例 3 下述电池的电动势为 0.981 V(25℃):

$$
\mathrm{Zn} \mid \mathrm{Zn} ^ {2 +} (5. 0 \times 1 0 ^ {- 3} \mathrm{mol} \cdot \mathrm{L} ^ {- 1}), \mathrm{NH} _ {3} (0. 1 2 0 \mathrm{mol} \cdot \mathrm{L} ^ {- 1}) \| \text {SHE}
$$

试计算下述反应的平衡常数:

$$
\mathrm{Zn} ^ {2 +} + 4 \mathrm{NH} _ {3} \rightleftharpoons \mathrm{Zn(NH} _ {3}) _ {4} ^ {2 +}
$$

解: $E = \varphi_{\mathrm{SHE}} - \varphi_{\mathrm{Zn^{2 + } / Zn}} = -\varphi_{\mathrm{Zn^{2 + } / Zn}}^{\ominus} - \frac{0.059\mathrm{V}}{2}\mathrm{lg[Zn^{2 + }]}$

而

$$
\left[ \mathrm{Zn} ^ {2 +} \right] = \frac {\left[ \mathrm{Zn(NH} _ {3}\right) _ {4} ^ {2 +} ]}{K _ {\mathrm{Zn(NH} _ {3}) _ {4} ^ {2 +}} \cdot \left[ \mathrm{NH} _ {3} \right] ^ {4}}
$$

令

$$
\mathrm {\left[Zn(NH_ {3}) _ {4} ^ {2 + }\right]\approx5.0\times1 0 ^ {- 3} mol\cdot L^ {-1}} \quad \mathrm {\left[NH_ {3}\right]\approx0.120 - 4\times5.0\times1 0 ^ {- 3} = 0.10mol\cdot L^ {-1}}
$$

故

$$
0. 9 8 1 \mathrm{V} = 0. 7 6 3 \mathrm{V} - \frac {0 . 0 5 9 \mathrm{V}}{2} \lg \frac {5 . 0 \times 1 0 ^ {- 3}}{K \times [ 0 . 1 0 ] ^ {4}}
$$

即

$$
\frac {(0 . 9 8 1 - 0 . 7 6 3) \mathrm{V} \times 2}{0 . 0 5 9 \mathrm{V}} = \lg \frac {K \times 1 0 ^ {- 4}}{5 . 0 \times 1 0 ^ {- 3}} = \lg K _ {\mathrm{Zn(NH} _ {3}) _ {4} ^ {2 +}} \times 1 0 ^ {- 1. 7 0}
$$

解得  $\lg K_{\mathrm{Zn(NH_{3})_{4}^{2+}}} = 10^{9.09}, K_{\mathrm{Zn(NH_{3})_{4}^{2+}}} = 1.2 \times 10^{9}$

例 4 下述电池的电动势为 0.584 V:

SHE  $\parallel C_{2}O_{4}^{2-}(1.00\times10^{-3}\ mol\cdot L^{-1})$ ,  $Ag_{2}C_{2}O_{4}$  (饱和)  $\mid Ag$

试计算  $Ag_{2}C_{2}O_{4}$  的  $K_{\mathrm{sp}}(25^{\circ}\mathrm{C})$ 。

解: $E = \varphi_{(+)} - \varphi_{(-)} = \varphi_{\mathrm{Ag^{+} / Ag}} - \varphi_{\mathrm{SHE}} = \varphi_{\mathrm{Ag^{+} / Ag}}^{\ominus} + 0.059\mathrm{V}\lg [\mathrm{Ag}^{+}]$

而

$$
\left[ \mathrm{Ag} ^ {+} \right] = \left(\frac {K _ {\mathrm{sp}}}{\left[ \mathrm{C} _ {2} \mathrm{O} _ {4} ^ {2 -} \right]}\right) ^ {\frac {1}{2}}
$$

故

$$
E = \varphi_ {\mathrm{Ag} ^ {+} / \mathrm{Ag}} ^ {\ominus} + \frac {0 . 0 5 9 \mathrm{V}}{2} \lg K _ {\mathrm{sp}} - \frac {0 . 0 5 9 \mathrm{V}}{2} \lg [ \mathrm{C} _ {2} \mathrm{O} _ {4} ^ {2 -} ]
$$

即

$$
0. 5 8 4 \mathrm{V} = 0. 7 9 9 \mathrm{V} - \frac {0 . 0 5 9 \mathrm{V}}{2} \times (- 3) + \frac {0 . 0 5 9 \mathrm{V}}{2} \lg K _ {\mathrm{sp}}
$$

解得  $\lg K_{sp} = -10.29, K_{sp} = 5.1 \times 10^{-11}$ 。

例 5 称取 2.00 g 一元弱酸 HA（摩尔质量为  $120 \, g \cdot mol^{-1}$ ）溶于 50 mL 水中，用  $0.200 \, mol \cdot L^{-1} \, NaOH$  溶液滴定，用标准甘汞电极（NCE）作正极，氢电极作负极，当酸中和一半时，在  $30^{\circ}C$  下测得 E = 0.58 V，完全中和时，E = 0.82 V。计算试样中 HA 的质量分数。

(30℃时 $\frac{RT}{F}=0.060\ V$ )

解:由题意知电池组成为

$$
\begin{array}{l} \mathrm{Pt} \mid \mathrm{H} _ {2} (1 0 0 \mathrm{kPa}) \mid \mathrm{HA} \parallel \mathrm{NCE} \\ E = \varphi_ {\mathrm{NCE}} - \varphi_ {2 \mathrm{H} ^ {+} / \mathrm{H} _ {2}} \\ \end{array}
$$

而  $\varphi_{2H^{+}/H_{2}}=0.060\ V\ lg[H^{+}]=-0.060\ V\ pH$ ，故

$$
\begin{array}{l} E - \varphi_ {\mathrm{NCE}} = 0. 0 6 0 \mathrm{VpH} \\ \mathrm{pH} = \frac {E - \varphi_ {\mathrm{NCE}}}{0 . 0 6 0 \mathrm{V}} \\ \end{array}
$$

当酸中和一半时

$$
\mathrm{pH} = \frac {0 . 5 8 \mathrm{V} - 0 . 2 8 \mathrm{V}}{0 . 0 6 0 \mathrm{V}} = 5. 0 0 = \mathrm{pK} _ {\mathrm{a}}
$$

当酸完全中和时

$$
\mathrm{pH} _ {\mathrm{ap}} = \frac {0 . 8 2 \mathrm{V} - 0 . 2 8 \mathrm{V}}{0 . 0 6 0 \mathrm{V}} = 9. 0 0
$$

而化学计量点时，生成产物为 $\mathrm{A}^{-}$，其 $[\mathrm{OH}^{-}] = \sqrt{K_{\mathrm{b}}c_{\mathrm{A}^{-}}}$，即

$$
c _ {\mathrm{A} ^ {-}} = \frac {[ \mathrm{OH} ^ {-} ] ^ {2}}{K _ {\mathrm{b}}} = \frac {[ 1 . 0 \times 1 0 ^ {- 5} ] ^ {2}}{K _ {\mathrm{w}} / K _ {\mathrm{a}}} = \frac {1 . 0 \times 1 0 ^ {- 1 0}}{1 . 0 \times 1 0 ^ {- 9}} \mathrm{mol} \cdot \mathrm{L} ^ {- 1} = 0. 1 0 \mathrm{mol} \cdot \mathrm{L} ^ {- 1}
$$

根据反应

$$
\begin{array}{l} \mathrm{HA} + \mathrm{OH} ^ {-} \rightleftharpoons \mathrm{H} _ {2} \mathrm{O} + \mathrm{A} ^ {-} \\ n _ {\mathrm{NaOH}} = n _ {\mathrm{HA}} = n _ {\mathrm{A} ^ {-}} \\ c _ {\mathrm{NaOH}} \cdot V _ {\mathrm{NaOH}} = c _ {\mathrm{A} ^ {-}} \cdot V _ {\mathrm{A} ^ {-}} \\ \end{array}
$$

$$
0. 2 0 0 \times V _ {\mathrm{NaOH}} = 0. 1 0 \times (5 0 + V _ {\mathrm{NaOH}})
$$

解得  $V_{NaOH}=50\ mL$ ，即化学计量点时滴入 NaOH 溶液 50 mL，故

$$
\begin{array}{l} c _ {\mathrm{HA}} = \frac {c _ {\mathrm{NaOH}} \cdot V _ {\mathrm{NaOH}}}{V _ {\mathrm{HA}}} = \frac {0 . 2 0 0 \mathrm{mol} \cdot \mathrm{L} ^ {- 1} \times 5 0 \mathrm{mL}}{5 0 \mathrm{mL}} = 0. 2 0 \mathrm{mol} \cdot \mathrm{L} ^ {- 1} \\ w _ {\mathrm{HA}} = \frac {0 . 2 0 \mathrm{mol} \cdot \mathrm{L} ^ {- 1} \times 5 0 \times 1 0 ^ {- 3} \mathrm{L} \times 1 2 0 \mathrm{g} \cdot \mathrm{mol} ^ {- 1}}{2 . 0 0 \mathrm{g}} \times 1 0 0 \% = 6 0 \\ \end{array}
$$

## 思考题

1. 参比电极和指示电极有哪些类型？它们的主要作用是什么？
2. 直接电位法的依据是什么？为什么用此法测定溶液 pH 时，必须使用 pH 标准缓冲溶液？

3. 简述 pH 玻璃电极的作用原理。
4. pH 实用定义(或 pH 标度)的含义是什么?
5. 试讨论膜电位、电极电位和电池电动势三者之间的关系。
6. 用电位法如何测定酸(碱)溶液的解离常数、配合物的稳定常数及难溶电解质的 $K_{sp}$?
7. 如何从氧化还原电位滴定实验数据计算氧化还原电对的条件电极电位？
8. 如何估量离子选择性电极的选择性？
9. 直接电位法测定离子活度的方法有哪些？哪些因素影响测定的准确度？
10. 测定  $F^{-}$ 浓度时, 在溶液中加入 TISAB 的作用是什么?
11. 电位滴定法的基本原理是什么？有哪些确定终点的方法？
12. 试比较电位测定法和电位滴定法的特点。为什么一般说后者较准确？
13. 用  $AgNO_{3}$  电位滴定含相同浓度的  $I^{-}$ 和  $Cl^{-}$ 的溶液, 当 AgCl 开始沉淀时, AgI 是否已沉淀完全?
14. 在下列各电位滴定中，应选择何种指示电极和参比电极？NaOH滴定HA（ $K_{a}c=10^{-8}$ ）； $K_{2}Cr_{2}O_{7}$ 滴定 $Fe^{2+}$ ；EDTA滴定 $Ca^{2+}$ ； $AgNO_{3}$ 滴定NaCl。

## 习题

1. 测得下列电池的电动势为  $0.972 \, \text{V} (25 \, ^{\circ}\text{C})$ :

$$
\mathrm{Cd,CdX} _ {2} \mid \mathrm{X} ^ {-} (0. 0 2 0 0 \mathrm{mol} \cdot \mathrm{L} ^ {- 1}) \parallel \mathrm{SCE}
$$

已知  $\varphi_{Cd^{2+}/Cd}^{\ominus} = -0.403 V$ ，忽略液接电位，计算  $CdX_{2}$  的  $K_{sp}$ 。

提示:  $CdX_{2}$  为镉的难溶盐。

2. 当下列电池中的溶液是 pH = 4.00 的缓冲溶液时，在  $25^{\circ}$ C 测得电池的电动势为 0.209 V:

$$
\mathrm{玻璃电极} \mid \mathrm{H} ^ {+} (a = x) \parallel \mathrm{SCE}
$$

当缓冲溶液由未知溶液代替时,测得电池电动势如下:(1)0.312 V;(2)0.088 V;(3)-0.017 V。试计算每种未知溶液的 pH。

3. 用标准甘汞电极作正极，氢电极作负极与待测的 HCl 溶液组成电池。在  $25^{\circ}$ C 时，测得 E=0.342 V。当待测液为 NaOH 溶液时，测得 E=1.050 V。取此 NaOH 溶液 20.0 mL，用上述 HCl 溶液中和完全，需用 HCl 溶液多少毫升？

4. 25℃时,下列电池的电动势为0.518 V(忽略液接电位):

$$
\mathrm{Pt} \mid \mathrm{H} _ {2} (1 0 0 \mathrm{kPa}), \mathrm{HA} (0. 0 1 0 0 \mathrm{mol} \cdot \mathrm{L} ^ {- 1}), \mathrm{A} ^ {-} (0. 0 1 0 0 \mathrm{mol} \cdot \mathrm{L} ^ {- 1}) \| \text {SCE}
$$

计算弱酸 HA 的  $K_{a}$ 。

5. 测得下列电池的电动势为  $0.672 \, \text{V} (25 \, ^{\circ}\text{C})$ :

$$
\mathrm{Pt} \mid \mathrm{H} _ {2} (1 0 0 \mathrm{kPa}), \mathrm{HA} (0. 2 0 0 \mathrm{mol} \cdot \mathrm{L} ^ {- 1}), \mathrm{NaA} (0. 3 0 0 \mathrm{mol} \cdot \mathrm{L} ^ {- 1}) \| \text {SCE}
$$

计算 HA 的解离常数(忽略液接电位)。

6. 测得下列电池的电动势为  $0.873 \, \text{V}(25 \, ^{\circ}\text{C})$ :

$$
\mathrm{Cd} \mid \mathrm{Cd(CN)} _ {4} ^ {2 -} (8. 0 \times 1 0 ^ {- 2} \mathrm{mol} \cdot \mathrm{L} ^ {- 1}), \mathrm{CN} ^ {-} (0. 1 0 0 \mathrm{mol} \cdot \mathrm{L} ^ {- 1}) \| \text {SHE}
$$

试计算  $\mathrm{Cd(CN)}_{4}^{2-}$  的稳定常数。

7. 为了测定  $CuY^{2-}$  的稳定常数, 组成下列电池:

$$
\mathrm{Cu} \mid \mathrm{CuY} ^ {2 -} (1. 0 0 \times 1 0 ^ {- 4} \mathrm{mol} \cdot \mathrm{L} ^ {- 1}), \mathrm{Y} ^ {4 -} (1. 0 0 \times 1 0 ^ {- 2} \mathrm{mol} \cdot \mathrm{L} ^ {- 1}) \| \text {SHE}
$$

25℃时，测得电池电动势为0.277 V，计算 $K_{CuY^{2-}}$ 。

8. 测得下列电池的电动势为  $0.07 \, \text{V}(30 \, ^{\circ}\text{C})$ :

$$
\mathrm{Pt} \mid \mathrm{Sn} ^ {4 +}, \mathrm{Sn} ^ {2 +} \text {溶液} \parallel \text {标准甘汞电极}
$$

计算溶液中 $\left[Sn^{4+}\right]/\left[Sn^{2+}\right]$ 比值(忽略液接电位)。

9. 在 60 mL 溶解有 2 mmol Sn$^{2+}$ 的溶液中插入铂电极 (+) 和 SCE (−), 用 0.10 mol·L$^{-1}$ 的 Ce$^{4+}$ 溶液进行滴定, 当加入 20.0 mL 滴定剂时, 电池电动势的理论值应是多少?

10. 在  $0.10 \, mol \cdot L^{-1} \, FeSO_{4}$  溶液中，插入铂电极 (+) 和 SCE (−)，25 ℃ 时测得 E = 0.395 V，有多少  $Fe^{2+}$  被氧化为  $Fe^{3+}$ ?

11. 20.00 mL 0.100 0 mol·L $^{-1}$ Fe $^{2+}$ 溶液在1 mol·L $^{-1}$ H $_{2}$ SO $_{4}$ 溶液中，用0.100 0 mol·L $^{-1}$ Ce $^{4+}$ 溶液滴定，用铂电极(+)和SCE(-)组成电池，测得电池电动势为0.50 V。此时已加入多少毫升滴定剂？

12. 测得下列电池的电动势为-0.285 V(25℃):

$$
\mathrm{Ag}, \mathrm{Ag} _ {2} \mathrm{CrO} _ {4} \mid \mathrm{CrO} _ {4} ^ {2 -} (x \mathrm{mol} \cdot \mathrm{L} ^ {- 1}) \parallel \mathrm{SCE}
$$

计算  $CrO_{4}^{2-}$  的浓度（忽略液接电位）。已知  $K_{\mathrm{sp(Ag_{2}CrO_{4})}} = 1.12 \times 10^{-12}$ 。

13. 设溶液中 $\mathrm{pBr} = 3, \mathrm{pCl} = 1$，如用溴电极测定 $\mathrm{Br}^{-}$活度，将产生多大误差？已知电极的 $K_{\mathrm{Br}^{-}, \mathrm{Cl}^{-}} = 6 \times 10^{-3}$。

14. 某种钠敏感电极的选择性系数  $K_{Na^{+},H^{+}}$  约为 30（说明  $H^{+}$  存在将严重干扰  $Na^{+}$  的测定）。如用这种电极测定 pNa=3 的  $Na^{+}$  溶液，并要求测定误差小于 3%，则试液的 pH 必须大于多少？

15. 以 SCE 作正极, 氟离子选择性电极作负极, 放入 $1.00 \times 10^{-3} \mathrm{~mol} \cdot \mathrm{L}^{-1}$ 的氟离子溶液中, 测得 $E = -0.159 \mathrm{~V}$ 。换用含氟离子试液, 测得 $E = -0.212 \mathrm{~V}$ 。计算试液中氟离子浓度。

16. 有一氟离子选择性电极， $K_{\mathrm{F}^{-}, \mathrm{OH}^{-}} = 0.10$，当 $[\mathrm{F}^{-}] = 1.0 \times 10^{-2} \, \mathrm{mol} \cdot \mathrm{L}^{-1}$ 时，能允许的 $[\mathrm{OH}^{-}]$ 为多大（设允许测定误差为 $5\%$）？

17. 在  $25^{\circ}C$  时用标准加入法测定  $Cu^{2+}$  浓度，于 100 mL 铜盐溶液中添加  $0.1 \, mol \cdot L^{-1} \, Cu(NO_{3})_{2}$  溶液 1 mL，电动势增加 4 mV。求原溶液的总铜离子浓度。

18. 用钙离子选择性电极和 SCE 置于  $100 \, mL \, Ca^{2+}$  试液中，测得电位为  $0.415 \, V$ 。加入  $2 \, mL$  浓度为  $0.218 \, mol \cdot L^{-1}$  的  $Ca^{2+}$  标准溶液后，测得电位为  $0.430 \, V$ 。计算原试液中  $Ca^{2+}$  的浓度。

19. 计算下列体系电位滴定至化学计量点时的电池电动势(用 SCE 作负极):

(1) 在  $1 \, mol \cdot L^{-1} \, HCl$  介质中，用  $Ce^{4+}$  滴定  $Sn^{2+}$ ;

(2) 在  $1 \, mol \cdot L^{-1} \, H_{2}SO_{4}$  介质中，用  $Fe^{3+}$  滴定 U(IV);
(3) 在  $1 \, mol \cdot L^{-1} \, H_{2}SO_{4}$  介质中，用  $Ce^{4+}$  滴定  $VO^{2+}$ 。

20. 下列是用 $0.1000 \mathrm{~mol} \cdot \mathrm{L}^{-1} \mathrm{NaOH}$ 溶液电位滴定某弱酸试液 $[10 \mathrm{~mL}$ 弱酸 $+ 10 \mathrm{~mL}$ $(1 \mathrm{~mol} \cdot \mathrm{L}^{-1}) \mathrm{NaNO}_{3} + 80 \mathrm{~mL}$ 水]的数据:

| NaOH滴入量V/mL | pH | NaOH滴入量V/mL | pH | NaOH滴入量V/mL | pH |
| --- | --- | --- | --- | --- | --- |
| 0.00 | 2.90 | 6.00 | 4.03 | 9.00 | 6.80 |
| 1.00 | 3.01 | 7.00 | 4.34 | 9.20 | 9.10 |
| 2.00 | 3.15 | 8.00 | 4.81 | 9.40 | 9.80 |
| 3.00 | 3.34 | 8.40 | 5.25 | 9.60 | 10.15 |
| 4.00 | 3.57 | 8.60 | 5.61 | 9.80 | 10.41 |
| 5.00 | 3.80 | 8.80 | 6.20 | 10.00 | 10.71 |

(1) 绘制 pH-V 滴定曲线及  $\Delta pH/\Delta V-V$  曲线，并求  $V_{ep}$ ;
(2) 用二阶微商法计算  $V_{ep}$ ，并与(1)的结果比较；
(3) 计算弱酸的浓度；
(4) 化学计量点的 pH 应是多少?

21. 用氟离子选择性电极作负极, SCE 作正极, 取不同体积的含 $\mathrm{F}^{-}$ 标准溶液 ($c_{\mathrm{F}^{-}} = 2.0 \times 10^{-4} \mathrm{~mol} \cdot \mathrm{L}^{-1}$), 加入一定量的 TISAB, 稀释至 $100 \mathrm{~mL}$, 进行电位法测定, 测得数据如下:

| F-标准溶液的体积V/mL | 0.00 | 0.50 | 1.00 | 2.00 | 3.00 | 4.00 | 5.00 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 测得电池电动势E/mV | -400 | -391 | -382 | -365 | -347 | -330 | -314 |

取试液 20 mL, 在相同条件下测定,  $E = -359 \, mV$ 。

(1) 绘制  $E-\lg c_{F^{-}}$  工作曲线；
(2) 计算试液中  $F^{-}$ 的浓度。

![](images/page_255_image_18.webp)

<details>
<summary>text_image</summary>

QR code with a blue logo in the center, likely linking to a digital service or website.
</details>

习题参考答案