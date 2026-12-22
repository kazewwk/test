## 第 6 章 氧化还原滴定法 Oxidation-Reduction Titration

氧化还原滴定法是以氧化还原反应为基础的滴定分析法。氧化还原反应是基于电子转移的反应，反应机理比较复杂；有的反应除了主反应外，还伴随有副反应，因而没有确定的计量关系；有一些反应从化学平衡的观点判断可以进行，但反应速率较慢；有的氧化还原反应中常有诱导反应发生，它对滴定分析往往是不利的，应设法避免之，但是如果严格控制实验条件，也可以利用诱导反应对混合物进行选择性滴定或分别滴定。因此，在氧化还原滴定中，除了从化学平衡的观点判断反应的可行性外，还应考虑反应机理、反应速率、反应条件及滴定条件的控制等问题。

氧化剂和还原剂均可以作为滴定剂,一般根据滴定剂的名称来命名氧化还原滴定法,常用的有高锰酸钾法、重铬酸钾法、碘量法、溴酸钾法及硫酸铈法等。

氧化还原滴定法的应用很广泛,能够运用直接滴定法或间接滴定法测定许多无机物和有机物。

## § 6-1 氧化还原反应平衡

## 条件电极电位

氧化还原半反应(redox half-reaction)为

$$
\mathrm{Ox} + \mathrm{ze} ^ {-} \rightleftharpoons \text {Red}
$$

氧化态

还原态

对于可逆的氧化还原电对如  $Fe^{3+}/Fe^{2+}$ 、 $I_{2}/2I^{-}$ ，在氧化还原反应的任一瞬间，都能迅速建立起氧化还原反应平衡，其电位可用能斯特方程式(Nernst equation)表示:

$$
\varphi_ {\mathrm{Ox/Red}} = \varphi_ {\mathrm{Ox/Red}} ^ {\ominus} + \frac {0 . 0 5 9 \mathrm{V}}{z} \lg \frac {a _ {\mathrm{Ox}}}{a _ {\mathrm{Red}}} (2 5 ^ {\circ} \mathrm{C}) \tag {6-1}
$$

式中， $a_{\mathrm{Ox}}$ 和 $a_{\mathrm{Red}}$ 分别为氧化态和还原态的活度； $\varphi^{\ominus}$ 是电对的标准电极电位（standard electrode potential），是指在一定温度下（通常为 $25^{\circ}C$ ），当 $a_{\mathrm{Ox}} = a_{\mathrm{Red}} = 1\mathrm{mol}\cdot \mathrm{L}^{-1}$ 时（若反应物有气体参加，则其分压等于 $100\mathrm{kPa}$ )的电极电位。常见电对的标准电极电位值列于附录八。

事实上,通常知道的是离子的浓度,而不是活度,若用浓度代替活度,则需引入活度系数  $\gamma$ , 若溶液中氧化态或还原态离子发生副反应, 存在形式也不止一种时, 还需引入副反应系数  $\alpha$ 。

由 $a_{0\mathrm{x}} = \gamma_{0\mathrm{x}}[\mathrm{Ox}],\alpha_{0\mathrm{x}} = \frac{c_{0\mathrm{x}}}{[\mathrm{Ox}]}$ 故

$$
a _ {\mathrm{Ox}} = \gamma_ {\mathrm{Ox}} \frac {c _ {\mathrm{Ox}}}{\alpha_ {\mathrm{Ox}}}
$$

同理可得

$$
a _ {\mathrm{Red}} = \gamma_ {\mathrm{Red}} \frac {c _ {\mathrm{Red}}}{\alpha_ {\mathrm{Red}}}
$$

则式(6-1)可以写成

$$
\varphi_ {\mathrm{Ox/Red}} = \varphi_ {\mathrm{Ox/Red}} ^ {\ominus} + \frac {0 . 0 5 9 \mathrm{V}}{z} \lg \frac {\gamma_ {\mathrm{Ox}} \alpha_ {\mathrm{Red}}}{\gamma_ {\mathrm{Red}} \alpha_ {\mathrm{Ox}}} + \frac {0 . 0 5 9 \mathrm{V}}{z} \lg \frac {c _ {\mathrm{Ox}}}{c _ {\mathrm{Red}}} \tag {6-2}
$$

当 $c_{\mathrm{Ox}} = c_{\mathrm{Red}} = 1 \mathrm{~mol} \cdot \mathrm{L}^{-1}$ 时，式(6-2)为

$$
\varphi_ {\mathrm{Ox/Red}} = \varphi_ {\mathrm{Ox/Red}} ^ {\ominus} + \frac {0 . 0 5 9 \mathrm{V}}{z} \lg \frac {\gamma_ {\mathrm{Ox}} \alpha_ {\mathrm{Red}}}{\gamma_ {\mathrm{Red}} \alpha_ {\mathrm{Ox}}} \tag {6-3}
$$

式(6-3)中离子的活度系数  $\gamma$  及副反应系数  $\alpha$  在一定条件下是一固定值, 因而式(6-3)数值应为一常数, 以  $\varphi^{\ominus'}$  表示:

$$
\varphi^ {\ominus^ {\prime}} = \varphi_ {\mathrm{Ox/Red}} ^ {\ominus} + \frac {0 . 0 5 9 \mathrm{V}}{z} \lg \frac {\gamma_ {\mathrm{Ox}} \alpha_ {\mathrm{Red}}}{\gamma_ {\mathrm{Red}} \alpha_ {\mathrm{Ox}}} \tag {6-4}
$$

$\varphi^{\ominus}$ 称为条件电极电位(conditional electrode potential)[亦称为克式量电位(formal potential)]。它是在特定条件下氧化态和还原态的总浓度均为 $1\ mol\cdot L^{-1}$ 时的实际电极电位,它在条件不变时为一常数,此时式(6-2)可写为一般通式

$$
\varphi_ {\mathrm{Ox/Red}} = \varphi_ {\mathrm{Ox/Red}} ^ {\ominus^ {\prime}} + \frac {0 . 0 5 9 \mathrm{V}}{z} \lg \frac {c _ {\mathrm{Ox}}}{c _ {\mathrm{Red}}} \tag {6-5}
$$

标准电极电位与条件电极电位的关系,与在配位反应中的稳定常数 K 和条件稳定常数  $K'$  的关系相似。显然,在引入条件电极电位后,计算结果就比较符合实际情况。

条件电极电位的大小,反映了在外界因素影响下,氧化还原电对的实际氧化还原能力。应用条件电极电位比用标准电极电位能更正确地判断氧化还原反应的方向、次序和反应完成的程度。附录九列出了部分氧化还原半反应的条件电极电位。但由于条件电极电位的数据目前还较少,在缺乏数据的情况下,亦可采用相近条件下的条件电极电位或采用标准电极电位并通过能斯特方程式来考虑外界因素的影响。

## 外界条件对电极电位的影响

## 1. 离子强度的影响

离子强度较大时,活度系数远小于1,活度与浓度差别较大,若用浓度代替活度,用能斯特方程式计算的结果与实际情况有差异。但由于各种副反应对电位的影响远比离子强度的影响大,离子强度的影响又难以校正,因此,一般都忽略离子强度的影响。

## 2. 副反应的影响

在氧化还原反应中,常利用沉淀反应和配位反应使电对的氧化态或还原态的浓度发生变化,从而改变电对的电极电位,控制反应进行的方向和程度。

当加入一种可与电对的氧化态或还原态生成沉淀的沉淀剂时,电对的电极电位就会发生改变。氧化态生成沉淀时使电对的电极电位降低,而还原态生成沉淀时则使电对的电极电位增高。例如,碘化物还原  $Cu^{2+}$  的反应式及半反应的标准电极电位为

$$
2 \mathrm{Cu} ^ {2 +} + 2 \mathrm{I} ^ {-} = 2 \mathrm{Cu} ^ {+} + \mathrm{I} _ {2}
$$

$$
\varphi_ {\mathrm{Cu} ^ {2 +} / \mathrm{Cu} ^ {+}} ^ {\ominus} = 0. 1 6 \mathrm{V} \quad \varphi_ {\mathrm{I} _ {2} / 2 \mathrm{I} ^ {-}} ^ {\ominus} = 0. 5 4 \mathrm{V}
$$

从标准电极电位看,应当是  $I_{2}$  氧化  $Cu^{+}$ ,事实上是  $Cu^{2+}$  氧化  $I^{-}$ 的反应进行得很完全,原因在于  $I^{-}$ 与  $Cu^{+}$ 生成了难溶解的 CuI 沉淀。

例 1 计算 KI 浓度为  $1 \, mol \cdot L^{-1}$  时， $Cu^{2+}/Cu^{+}$  电对的条件电极电位（忽略离子强度的影响）。

解:已知  $\varphi_{Cu^{2+}/Cu^{+}}^{\ominus}=0.16\ V, K_{sp(CuI)}=1.27\times10^{-12}$  。根据式(6-1)得

$$
\begin{array}{l} \varphi_ {\mathrm{Cu} ^ {2 +} / \mathrm{Cu} ^ {+}} = \varphi_ {\mathrm{Cu} ^ {2 +} / \mathrm{Cu} ^ {+}} ^ {\ominus} + 0. 0 5 9 \mathrm{V} \lg \frac {[ \mathrm{Cu} ^ {2 +} ]}{[ \mathrm{Cu} ^ {+} ]} \\ = \varphi_ {\mathrm{Cu} ^ {2 +} / \mathrm{Cu} ^ {+}} ^ {\ominus} + 0. 0 5 9 \mathrm{V} \lg \frac {[ \mathrm{Cu} ^ {2 +} ] [ \mathrm{I} ^ {-} ]}{K _ {\mathrm{sp(CuI)}}} \\ = \varphi_ {\mathrm{Cu} ^ {2 +} / \mathrm{Cu} ^ {+}} ^ {\ominus} + 0. 0 5 9 \mathrm{V} \lg \frac {[ \mathrm{I} ^ {-} ]}{K _ {\mathrm{sp(CuI)}}} + 0. 0 5 9 \mathrm{V} \lg [ \mathrm{Cu} ^ {2 +} ] \\ \end{array}
$$

若  $Cu^{2+}$  未发生副反应，则  $\left[Cu^{2+}\right]=c_{Cu^{2+}}$ ，令  $\left[Cu^{2+}\right]=\left[I^{-}\right]=1\ mol\cdot L^{-1}$ ，故

$$
\begin{array}{l} \varphi_ {\mathrm{Cu} ^ {2 +} / \mathrm{Cu} ^ {+}} ^ {\ominus^ {\prime}} = \varphi_ {\mathrm{Cu} ^ {2 +} / \mathrm{Cu} ^ {+}} ^ {\ominus} + 0. 0 5 9 \mathrm{V} \lg \frac {[ \mathrm{I} ^ {-} ]}{K _ {\mathrm{sp(CuI)}}} \\ = 0. 1 6 \mathrm{V} - 0. 0 5 9 \mathrm{V} \lg (1. 2 7 \times 1 0 ^ {- 1 2}) = 0. 8 6 \mathrm{V} \\ \end{array}
$$

此时  $\varphi_{Cu^{2+}/Cu^{+}}^{\ominus} > \varphi_{I_{2}/2I^{-}}^{\ominus}$ ，因此  $Cu^{2+}$  能够氧化  $I^{-}$ 。

溶液中总有各种阴离子存在,它们常与金属离子的氧化态及还原态生成稳定性不同的配合物,从而改变电对的电极电位。若氧化态生成的配合物更稳定,其结果是电对的电极电位降低,若还原态生成的配合物更稳定,则使电对的电极电位增高。例如,用碘量法测定  $Cu^{2+}$  时, $Fe^{3+}$  也能氧化  $I^{-}$ ,从而干扰  $Cu^{2+}$  的测定。若加入 NaF,则  $Fe^{3+}$  与  $F^{-}$ 形成稳定的配合物, $Fe^{3+}/Fe^{2+}$  电对的电极电位显著降低, $Fe^{3+}$  就不再氧化  $I^{-}$ 了。

例 2 计算 pH=3.0、NaF 浓度为  $0.2\ mol\cdot L^{-1}$  时  $Fe^{3+}/Fe^{2+}$  电对的条件电极电位。在此条件下，用碘量法测定  $Cu^{2+}$  时， $Fe^{3+}$  会不会干扰测定？若 pH 改为 1.0，结果又如何？已知  $Fe^{3+}$  氟配合物的  $\lg\beta_{1}\sim\lg\beta_{3}$  分别是 5.2,9.2,11.9； $Fe^{2+}$  基本不与  $F^{-}$ 配位， $\lg K_{HF}^{H}=3.1;\varphi_{Fe^{3+}/Fe^{2+}}^{\ominus}=0.77\ V$ ， $\varphi_{I_{2}/2I^{-}}=0.54\ V$ 。

$$
\begin{array}{l} = \varphi_ {\mathrm{Fe} ^ {3 +} / \mathrm{Fe} ^ {2 +}} ^ {\ominus} - 0. 0 5 9 \mathrm{V} \lg \alpha_ {\mathrm{Fe} ^ {3 +}} + 0. 0 5 9 \mathrm{V} \lg \frac {c _ {\mathrm{Fe} ^ {3 +}}}{c _ {\mathrm{Fe} ^ {2 +}}} \\ \varphi_ {\mathrm{Fe} ^ {3 +} / \mathrm{Fe} ^ {2 +}} ^ {\ominus^ {\prime}} = \varphi_ {\mathrm{Fe} ^ {3 +} / \mathrm{Fe} ^ {2 +}} ^ {\ominus} - 0. 0 5 9 \mathrm{V} \lg \alpha_ {\mathrm{Fe} ^ {3 +}} \\ \end{array}
$$

解:$\varphi_{\mathrm{Fe^{3+}/Fe^{2+}}}=\varphi_{\mathrm{Fe^{3+}/Fe^{2+}}}^{\ominus}+0.059\ \mathrm{V}\ \lg\frac{[\mathrm{Fe^{3+}}]}{[\mathrm{Fe^{2+}}]}$

pH = 3.0 时

$$
\begin{array}{l} \alpha_ {\mathrm{F(H)}} = 1 + K _ {\mathrm{HF}} ^ {\mathrm{H}} \left[ \mathrm{H} ^ {+} \right] = 1 + 1 0 ^ {- 3. 0 + 3. 1} = 1 0 ^ {0. 4} \\ \left[ \mathrm{F} ^ {-} \right] = \frac {0 . 2 \mathrm{mol} \cdot \mathrm{L} ^ {- 1}}{1 0 ^ {0 . 4}} = 1 0 ^ {- 1. 1} \mathrm{mol} \cdot \mathrm{L} ^ {- 1} \\ \alpha_ {\mathrm{Fe} ^ {3 +} (\mathrm{F})} = 1 + \beta_ {1} [ \mathrm{F} ^ {-} ] + \beta_ {2} [ \mathrm{F} ^ {-} ] ^ {2} + \beta_ {3} [ \mathrm{F} ^ {-} ] ^ {3} \\ = 1 + 1 0 ^ {- 1. 1 + 5. 2} + 1 0 ^ {- 2. 2 + 9. 2} + 1 0 ^ {- 3. 3 + 1 1. 9} \\ = 1 0 ^ {8. 6} \gg 1 0 ^ {0. 4} = \alpha_ {F (H)} \\ \end{array}
$$

$$
\begin{array}{l} \alpha_ {\mathrm{Fe} ^ {3 +} (\mathrm{F})} = 1 + \beta_ {1} [ \mathrm{F} ^ {-} ] + \beta_ {2} [ \mathrm{F} ^ {-} ] ^ {2} + \beta_ {3} [ \mathrm{F} ^ {-} ] ^ {3} \\ = 1 + 1 0 ^ {- 1. 1 + 5. 2} + 1 0 ^ {- 2. 2 + 9. 2} + 1 0 ^ {- 3. 3 + 1 1. 9} \\ = 1 0 ^ {8. 6} \gg 1 0 ^ {0. 4} = \alpha_ {F (H)} \\ \end{array}
$$

所以  $\alpha_{Fe^{3+}}\approx\alpha_{Fe^{3+}(F)}=10^{8.6}$

$$
\varphi_ {\mathrm{Fe} ^ {3 +} / \mathrm{Fe} ^ {2 +}} ^ {\ominus^ {\prime}} = 0. 7 7 \mathrm{V} - 0. 0 5 9 \mathrm{V} \lg 1 0 ^ {8. 6} = 0. 2 6 \mathrm{V}
$$

此时  $\varphi_{1_{2}/2I^{-}}^{\ominus} > \varphi_{Fe^{3+}/Fe^{2+}}^{\ominus'}$ ,  $Fe^{3+}$  不氧化  $I^{-}$ ，不干扰碘量法测  $Cu^{2+}$ 。

$\mathrm{pH} = 1.0$ 时，同理可得 $\alpha_{\mathrm{Fe^{3 + }(F)}} = 10^{3.8}\approx \alpha_{\mathrm{Fe^{3 + }}},\varphi_{\mathrm{Fe^{3 + } / Fe^{2 + }}}^{\ominus '} = 0.55\mathrm{V}_{\circ}$ 这时 $\varphi_{\mathrm{Fe^{3 + } / Fe^{2 + }}}^{\ominus '} > \varphi_{1_2 / 21^-}^{\ominus}$ $\mathrm{Fe^{3 + }}$ 将氧化I，不能消除 $\mathrm{Fe^{3 + }}$ 的干扰。

## 3. 酸度的影响

若有  $H^{+}$  或  $OH^{-}$  参加氧化还原半反应，则酸度变化直接影响电对的电极电位。

例3 碘量法中的一个重要反应是

$$
\mathrm{H} _ {3} \mathrm{AsO} _ {4} + 2 \mathrm{I} ^ {-} + 2 \mathrm{H} ^ {+} = \mathrm{HAsO} _ {2} + \mathrm{I} _ {2} + 2 \mathrm{H} _ {2} \mathrm{O}
$$

已知 $\varphi_{\mathrm{H}_3\mathrm{AsO}_4 / \mathrm{HAsO}_2}^{\ominus} = 0.56\mathrm{V},\varphi_{\mathrm{I}_2 / 2\mathrm{I}^-}^{\ominus} = 0.54\mathrm{V};\mathrm{H}_3\mathrm{AsO}_4$ 的 $\mathrm{pK}_{\mathrm{a}_1},\mathrm{pK}_{\mathrm{a}_2}$ 和 $\mathrm{pK}_{\mathrm{a}_3}$ 分别是2.26、6.77和11.29，$\mathrm{HAsO}_2$ 的 $\mathrm{pK_a = 9.2}$ 。计算 $\mathrm{pH} = 8$ 时的 $\mathrm{NaHCO_3}$ 溶液中 $\mathrm{H}_3\mathrm{AsO}_4 / \mathrm{HAsO}_2$ 电对的条件电极电位，并判断反应进行的方向（忽略离子强度的影响）。

解: $I_{2}/2I^{-}$ 电对的电极电位在 $pH\leqslant8$ 时几乎与pH无关，而 $H_{3}AsO_{4}/HAsO_{2}$ 电对的电极电位则受酸度的影响较大。

从标准电极电位看，$\varphi_{\mathrm{H_3AsO_4 / HAsO_2}}^{\ominus} > \varphi_{\mathrm{I_2 / 2I^-}}^{\ominus}$，在酸性溶液中，上述反应向右进行，$\mathrm{H_3AsO_4}$ 氧化 $\Gamma$ 为 $\mathrm{I}_2$。如果加入 $\mathrm{NaHCO_3}$ 使溶液的 $\mathrm{pH} = 8$，则 $\mathrm{H_3AsO_4 / HAsO_2}$ 电对的条件电极电位将发生变化。

在酸性条件下， $H_{3}AsO_{4}/HAsO_{2}$ 电对的半反应为

$$
\mathrm{H} _ {3} \mathrm{AsO} _ {4} + 2 \mathrm{H} ^ {+} + 2 \mathrm{e} ^ {-} \rightleftharpoons \mathrm{HAsO} _ {2} + 2 \mathrm{H} _ {2} \mathrm{O}
$$

根据能斯特方程式

$$
\varphi_ {\mathrm{H} _ {3} \mathrm{AsO} _ {4} / \mathrm{HAsO} _ {2}} = \varphi_ {\mathrm{H} _ {3} \mathrm{AsO} _ {4} / \mathrm{HAsO} _ {2}} ^ {\ominus} + \frac {0 . 0 5 9 \mathrm{V}}{2} \lg \frac {[ \mathrm{H} _ {3} \mathrm{AsO} _ {4} ] [ \mathrm{H} ^ {+} ] ^ {2}}{[ \mathrm{HAsO} _ {2} ]}
$$

若考虑副反应,由于不同 pH 时  $H_{3}AsO_{4}-HAsO_{2}$  体系中各形式的分布是不同的,它们的平衡浓度在总浓度一定时,由其分布系数所决定:

$$
\mathrm {[H_ {3} AsO_ {4} ] = c_{H_ {3} AsO_ {4}} \cdot \delta_ {H_ {3} AsO_ {4}}}
$$

$$
\left[ \mathrm{HAsO} _ {2} \right] = c _ {\mathrm{HAsO} _ {2}} \cdot \delta_ {\mathrm{HAsO} _ {2}}
$$

$$
\varphi_ {\mathrm{H} _ {3} \mathrm{AsO} _ {4} / \mathrm{HAsO} _ {2}} = \varphi_ {\mathrm{H} _ {3} \mathrm{AsO} _ {4} / \mathrm{HAsO} _ {2}} ^ {\ominus} + \frac {0 . 0 5 9 \mathrm{V}}{2} \lg \frac {\delta_ {\mathrm{H} _ {3} \mathrm{AsO} _ {4}} \cdot [ \mathrm{H} ^ {+} ] ^ {2}}{\delta_ {\mathrm{HAsO} _ {2}}} + \frac {0 . 0 5 9 \mathrm{V}}{2} \lg \frac {c _ {\mathrm{H} _ {3} \mathrm{AsO} _ {4}}}{c _ {\mathrm{HAsO} _ {2}}}
$$

条件电极电位 $\varphi_{\mathrm{H_3AsO_4 / HAsO_2}}^{\ominus} = \varphi_{\mathrm{H_3AsO_4 / HAsO_2}}^{\ominus} + \frac{0.059\mathrm{V}}{2}\lg \frac{\delta_{\mathrm{H_3AsO_4}}\cdot[\mathrm{H}^+]^2}{\delta_{\mathrm{HAsO_2}}}$

由于  $HAsO_{2}$  是很弱的酸，当 pH=8 时，主要以  $HAsO_{2}$  形式存在， $\delta_{HAsO_{2}}\approx1$ 。

$$
\begin{array}{l} \delta_ {\mathrm{H} _ {3} \mathrm{AsO} _ {4}} = \frac {\left[ \mathrm{H} ^ {+} \right] ^ {3}}{\left[ \mathrm{H} ^ {+} \right] ^ {3} + \left[ \mathrm{H} ^ {+} \right] ^ {2} K _ {\mathrm{a} _ {1}} + \left[ \mathrm{H} ^ {+} \right] K _ {\mathrm{a} _ {1}} K _ {\mathrm{a} _ {2}} + K _ {\mathrm{a} _ {1}} K _ {\mathrm{a} _ {2}} K _ {\mathrm{a} _ {3}}} \\ = \frac {1 0 ^ {- 2 4}}{1 0 ^ {- 2 4} + 1 0 ^ {(- 1 6 - 2 . 2 6)} + 1 0 ^ {(- 8 - 2 . 2 6 - 6 . 7 7)} + 1 0 ^ {(- 2 . 2 6 - 6 . 7 7 - 1 1 . 2 9)}} \\ = 1 0 ^ {- 7. 0} \\ \end{array}
$$

将此值代入上式, 得

$$
\varphi_ {\mathrm{H} _ {3} \mathrm{AsO} _ {4} / \mathrm{HAsO} _ {2}} ^ {\ominus^ {\prime}} = 0. 5 6 \mathrm{V} + \frac {0 . 0 5 9 \mathrm{V}}{2} \lg 1 0 ^ {(- 7. 0 - 1 6)} = - 0. 1 1 8 \mathrm{V}
$$

以上计算说明，酸度减小，$\mathrm{H}_3\mathrm{AsO}_4 / \mathrm{HAsO}_2$ 电对的条件电极电位变小，致使 $\varphi_{\mathrm{I}_2 / 2\mathrm{I}^-}^\ominus > \varphi_{\mathrm{H}_3\mathrm{AsO}_4 / \mathrm{HAsO}_2}^\ominus$ ，因此 $\mathrm{I}_2$ 可氧化 $\mathrm{HAsO}_2$ 为 $\mathrm{H}_3\mathrm{AsO}_4$ ，此时上述氧化还原反应的方向发生了改变。但应注意，这种反应方向的改变，仅限于标准电极电位相差很小的两电对间才能发生。

## § 6-2 氧化还原反应进行的程度

## 条件平衡常数

氧化还原反应进行的程度可用平衡常数的大小来衡量,氧化还原反应的平衡常数可根据能斯特方程式从有关电对的标准电极电位或条件电极电位求得。若考虑了溶液中各种副反应的影响,引用的是条件电极电位,则求得的是条件平衡常数(conditional equilibrium constant) $K'$ 。

氧化还原反应的通式为

$$
z _ {2} \mathrm{Ox} _ {1} + z _ {1} \mathrm{Red} _ {2} = z _ {2} \mathrm{Red} _ {1} + z _ {1} \mathrm{Ox} _ {2}
$$

氧化剂和还原剂两个电对的电极电位分别为

$$
\begin{array}{l} \varphi_ {1} = \varphi_ {1} ^ {\ominus^ {\prime}} + \frac {0 . 0 5 9 \mathrm{V}}{z _ {1}} \lg \frac {c _ {\mathrm{Ox} _ {1}}}{c _ {\mathrm{Red} _ {1}}} \\ \varphi_ {2} = \varphi_ {2} ^ {\ominus^ {\prime}} + \frac {0 . 0 5 9 \mathrm{V}}{z _ {2}} \lg \frac {c _ {0 x _ {2}}}{c _ {\mathrm{Red} _ {2}}} \\ \end{array}
$$

反应到达平衡时， $\varphi_{1}=\varphi_{2}$ ，即

$$
\varphi_ {1} ^ {\ominus^ {\prime}} + \frac {0 . 0 5 9 \mathrm{V}}{z _ {1}} \lg \frac {c _ {\mathrm{Ox} _ {1}}}{c _ {\mathrm{Red} _ {1}}} = \varphi_ {2} ^ {\ominus^ {\prime}} + \frac {0 . 0 5 9 \mathrm{V}}{z _ {2}} \lg \frac {c _ {\mathrm{Ox} _ {2}}}{c _ {\mathrm{Red} _ {2}}}
$$

整理后得到

$$
\lg K ^ {\prime} = \lg \left[ \left(\frac {c _ {\mathrm{Red} _ {1}}}{c _ {\mathrm{Ox} _ {1}}}\right) ^ {z _ {2}} \left(\frac {c _ {\mathrm{Ox} _ {2}}}{c _ {\mathrm{Red} _ {2}}}\right) ^ {z _ {1}} \right] = \frac {(\varphi_ {1} ^ {\ominus^ {\prime}} - \varphi_ {2} ^ {\ominus^ {\prime}}) z}{0 . 0 5 9 \mathrm{V}} \tag {6-6}
$$

式中， $z$ 为 $z_{1},z_{2}$ 的最小公倍数。由上式可见，条件平衡常数 $K^{\prime}$ 的大小是由氧化剂和还原剂两个电对的条件电极电位之差 $\Delta \varphi^{\ominus}$ 和转移的电子数决定的。$\varphi_1^{\ominus}$ 和$\varphi_{2}^{\ominus'}$  相差越大, $K'$  越大,反应进行得越完全。实际上,大多数氧化还原反应的 $\Delta\varphi^{\ominus'}$  都是较大的,条件平衡常数也是较大的。

例 （1）计算  $1 \, mol \cdot L^{-1} H_{2} SO_{4}$  溶液中下述反应的条件平衡常数:

$$
\mathrm{Ce} ^ {4 +} + \mathrm{Fe} ^ {2 +} = \mathrm{Ce} ^ {3 +} + \mathrm{Fe} ^ {3 +}
$$

(2) 计算  $0.5 \, mol \cdot L^{-1} H_{2} SO_{4}$  溶液中下述反应的条件平衡常数:

$$
2 \mathrm{Fe} ^ {3 +} + 3 \mathrm{I} ^ {-} = 2 \mathrm{Fe} ^ {2 +} + \mathrm{I} _ {3} ^ {-}
$$

解:（1）已知 $\varphi_{\mathrm{Fe}^{3+}/\mathrm{Fe}^{2+}}^{\ominus'} = 0.68\mathrm{V},\varphi_{\mathrm{Ce}^{4+}/\mathrm{Ce}^{3+}}^{\ominus'} = 1.44\mathrm{V}$ ，根据式(6-6)得

$$
\begin{array}{l} \mathrm{lg} K ^ {\prime} = \frac {(\varphi_ {\mathrm{Ce} ^ {4 +} / \mathrm{Ce} ^ {3 +}} ^ {\ominus^ {\prime}} - \varphi_ {\mathrm{Fe} ^ {3 +} / \mathrm{Fe} ^ {2 +}} ^ {\ominus^ {\prime}}) z _ {1} \cdot z _ {2}}{0 . 0 5 9 \mathrm{V}} = \frac {(1 . 4 4 \mathrm{V} - 0 . 6 8 \mathrm{V}) \times 1 \times 1}{0 . 0 5 9 \mathrm{V}} = 1 2. 9 \\ K ^ {\prime} = 7. 9 \times 1 0 ^ {1 2} \\ \end{array}
$$

计算结果说明条件平衡常数  $K'$  值很大, 此反应进行得很完全。

(2) 已知  $\varphi_{Fe^{3+}/Fe^{2+}}^{\ominus'} = 0.68\ V, \varphi_{1\frac{3}{3}/31}^{\ominus'} = 0.55\ V$ 。同样，根据式(6-6)得

$$
\begin{array}{l} \mathrm{lg} K ^ {\prime} = \frac {(\varphi_ {\mathrm{Fe} ^ {3 +} / \mathrm{Fe} ^ {2 +}} ^ {\ominus^ {\prime}} - \varphi_ {\mathrm{I} _ {3} ^ {-} / 3 \mathrm{I} ^ {-}} ^ {\ominus^ {\prime}}) z}{0 . 0 5 9 \mathrm{V}} = \frac {(0 . 6 8 \mathrm{V} - 0 . 5 5 \mathrm{V}) \times 2}{0 . 0 5 9 \mathrm{V}} = 4. 4 \\ K ^ {\prime} = 2. 5 \times 1 0 ^ {4} \\ \end{array}
$$

计算结果说明此条件下的条件平衡常数不够大,反应不能定量完成。

## 化学计量点时反应进行的程度

$\varphi_{1}^{\ominus'}$  和  $\varphi_{2}^{\ominus'}$  相差多大时反应才能定量完成, 满足定量分析的要求呢? 要使反应完全程度达 99.9% 以上, 化学计量点 (stoichiometry point) 时

$$
\left(\frac {c _ {\mathrm{Red} _ {1}}}{c _ {\mathrm{Ox} _ {1}}}\right) ^ {z _ {2}} \geqslant 1 0 ^ {3 z _ {2}}, \left(\frac {c _ {\mathrm{Ox} _ {2}}}{c _ {\mathrm{Red} _ {2}}}\right) ^ {z _ {1}} \geqslant 1 0 ^ {3 z _ {1}}
$$

如 $z_{1} = z_{2} = 1$ ，则代入式(6-6)得

$$
\lg K ^ {\prime} = \lg \left(\frac {c _ {\mathrm{Red} _ {1}}}{c _ {\mathrm{Ox} _ {1}}}\right) \left(\frac {c _ {\mathrm{Ox} _ {2}}}{c _ {\mathrm{Red} _ {2}}}\right) \geqslant \lg (1 0 ^ {3} \times 1 0 ^ {3}) = 6 \tag {6-7}
$$

再将式(6-7)代入式(6-6)得

$$
\varphi_ {1} ^ {\ominus^ {\prime}} - \varphi_ {2} ^ {\ominus^ {\prime}} = \frac {0 . 0 5 9 \mathrm{V}}{z _ {1} z _ {2}} \mathrm{lg} K ^ {\prime} \geqslant \frac {0 . 0 5 9 \mathrm{V}}{1} \times 6 \approx 0. 3 5 \mathrm{V} \tag {6-8}
$$

即两个电对的条件电极电位之差必须大于  $0.4 \, V^{①}$ ，这样的反应才能用于滴定分析。

在某些氧化还原反应中,虽然两个电对的条件电极电位相差足够大,符合上述要求,但由于其它副反应的发生,氧化还原反应不能定量地进行,即氧化剂与还原剂之间没有一定的化学计量关系,这样的反应仍不能用于滴定分析。例如$\mathrm{K}_{2}\mathrm{Cr}_{2}\mathrm{O}_{7}$ 与 $\mathrm{Na}_{2}\mathrm{S}_{2}\mathrm{O}_{3}$ 的反应,从它们的电极电位来看,反应是能够进行完全的。此时 $\mathrm{K}_{2}\mathrm{Cr}_{2}\mathrm{O}_{7}$ 可将 $\mathrm{Na}_{2}\mathrm{S}_{2}\mathrm{O}_{3}$ 氧化为 $\mathrm{SO}_{4}^{2-}$,但除了这一反应外,还可能有部分被氧化至单质S而使它们的化学计量关系不能确定,因此在碘量法中以 $\mathrm{K}_{2}\mathrm{Cr}_{2}\mathrm{O}_{7}$ 作基准物质来标定 $\mathrm{Na}_{2}\mathrm{S}_{2}\mathrm{O}_{3}$ 溶液时,并不能应用它们之间的直接反应(参见§6-8)。另一方面还应考虑反应的速率问题,这将在下节讨论。

## § 6-3 氧化还原反应的速率与影响因素

前节讨论了根据氧化还原电对的标准电极电位或条件电极电位,可以判断氧化还原反应进行的方向和反应进行的程度,但这只能指出反应进行的可能性,并未指出反应的速率。实际上不同的氧化还原反应,其反应速率会有很大的差别。有的反应虽然从理论上看是可以进行的,但由于反应速率太慢而可以认为氧化剂与还原剂之间并没有发生反应。所以对于氧化还原反应,一般不能单从化学平衡观点来考虑反应的可能性,还应从它们的反应速率来考虑反应的现实性。

例如,水溶液中的溶解氧:

$$
\mathrm{O} _ {2} + 4 \mathrm{H} ^ {+} + 4 \mathrm{e} ^ {-} \rightleftharpoons 2 \mathrm{H} _ {2} \mathrm{O} \quad \varphi_ {\mathrm{O} _ {2} / \mathrm{H} _ {2} \mathrm{O}} ^ {\ominus} = 1. 2 3 \mathrm{V}
$$

其标准电极电位较高,应该很容易氧化一些较强的还原剂(如  $Sn^{2+}$ 、 $Ti^{3+}$  等),但实践证明,这些强还原剂在水溶液中却有一定的稳定性,说明它们与水中的溶解氧或空气中的氧之间的氧化还原反应是缓慢的。

又如,在分析化学中常用的下列反应:

① 若 $z_{1} \neq z_{2}, \lg K' = \lg \left(\frac{c_{\mathrm{Red}_{1}}}{c_{\mathrm{Ox}_{1}}}\right)^{z_{2}} \left(\frac{c_{\mathrm{Ox}_{2}}}{c_{\mathrm{Red}_{2}}}\right)^{z_{1}} \geqslant \lg (10^{3z_{2}} \times 10^{3z_{1}})$，即

$$
\lg K ^ {\prime} \geqslant 3 (z _ {1} + z _ {2})
$$

两个电对的条件电极电位的差值为 $\varphi_{1}^{\Theta^{\prime}} - \varphi_{2}^{\Theta^{\prime}}\geqslant 3(z_{1} + z_{2})\frac{0.059\mathrm{V}}{z_{1}z_{2}}$

$$
2 \mathrm{MnO} _ {4} ^ {-} + 5 \mathrm{C} _ {2} \mathrm{O} _ {4} ^ {2 -} + 1 6 \mathrm{H} ^ {+} = 2 \mathrm{Mn} ^ {2 +} + 1 0 \mathrm{CO} _ {2} \uparrow + 8 \mathrm{H} _ {2} \mathrm{O} \tag {1}
$$

$$
\mathrm{Cr} _ {2} \mathrm{O} _ {7} ^ {2 -} + 6 \mathrm{I} ^ {-} + 1 4 \mathrm{H} ^ {+} = 2 \mathrm{Cr} ^ {3 +} + 3 \mathrm{I} _ {2} + 7 \mathrm{H} _ {2} \mathrm{O} \tag {2}
$$

反应进行较慢,需要一定时间才能完成。

反应速率缓慢的原因是由于在许多氧化还原反应中电子的转移往往会遇到很多阻力，如溶液中的溶剂分子和各种配体的阻碍、物质之间的静电排斥力等。此外，由于价态的改变而引起的电子层结构、化学键性质和物质组成的变化也会阻碍电子的转移。例如，$\mathrm{Cr_2O_7^{2-}}$ 被还原为 $\mathrm{Cr}^{3+}$ 及 $\mathrm{MnO}_4^-$ 被还原为 $\mathrm{Mn}^{2+}$，由带负电荷的含氧酸根转变为带正电荷的水合离子，结构发生了很大的改变，导致反应速率缓慢。

另一方面,上面反应式(1)或(2)只表示了反应的最初状态和最终状态,不能说明反应进行的真实情况。实际上氧化还原反应大多经历了一系列中间步骤,即反应是分步进行的。总的反应式表示的是一系列反应的总的结果,在这一系列反应中,只要有一步反应是慢的,就会影响总的反应速率。

影响氧化还原反应速率的因素,除了氧化还原电对本身的性质外,还有反应时外界的条件,如反应物浓度、酸度、温度、催化剂等,下面分别进行讨论。

## 1. 反应物浓度

根据质量作用定律,反应速率与反应物浓度的乘积成正比。由于氧化还原反应的机理较为复杂,不能从总的反应式来判断反应物浓度对反应速率的影响程度。但一般说来,增加反应物浓度可以加速反应的进行。

对于有  $H^{+}$  参与的反应, 反应速率也与溶液的酸度有关。例如, 对于反应式 (2), 提高  $I^{-}$  及  $H^{+}$  的浓度, 有利于反应的加速进行, 其中酸度的影响更大。为使此反应迅速完成, 需要将溶液中的  $[H^{+}]$  保持在  $0.8 \sim 1 \, mol \cdot L^{-1}$  左右。但酸度又不可太高, 否则空气中的氧将  $I^{-}$  氧化的速率也要加快, 给测定带来误差。

## 2. 温度

对大多数反应来说,升高溶液的温度可加快反应速率。通常溶液温度每升高10℃,反应速率增大2\~3倍。例如,在酸性溶液中 $MnO_{4}^{-}$ 与 $C_{2}O_{4}^{2-}$ 的反应[反应式(1)],在室温下,反应速率缓慢。如果将溶液加热,反应速率便大为加快。所以用 $KMnO_{4}$ 滴定 $H_{2}C_{2}O_{4}$ 时,通常将溶液加热至75\~85℃。但升高温度时还应考虑到其它一些可能引起的不利因素。对于反应式(1),温度过高,会引起部分 $H_{2}C_{2}O_{4}$ 分解。有些物质(如 $I_{2}$ )较易挥发,如将溶液加热,则会引起挥发损失,所以对于反应式(2),不能用加热的办法来提高其反应速率。又如有些物质(如 $Sn^{2+}$ 、 $Fe^{2+}$ 等)很容易被空气中的氧所氧化,如将溶液加热,就会促使它们氧化,使测定结果出现大的误差。只有采用别的办法提高反应速率。

## 3. 催化剂

氧化还原反应中经常利用催化剂来改变反应速率。催化剂可分为正催化剂和负催化剂。正催化剂加快反应速率，负催化剂减慢反应速率。

催化反应的机理非常复杂。例如，上述  $MnO_{4}^{-}$  与  $C_{2}O_{4}^{2-}$  之间的反应， $Mn^{2+}$  的存在能促使反应迅速进行。其反应机理可能是在  $C_{2}O_{4}^{2-}$  存在下  $Mn^{2+}$  被  $MnO_{4}^{-}$  氧化而生成 Mn(Ⅲ):

$$
\mathrm{MnO} _ {4} ^ {-} + 4 \mathrm{Mn} ^ {2 +} + 5 n \mathrm{C} _ {2} \mathrm{O} _ {4} ^ {2 -} + 8 \mathrm{H} ^ {+} \longrightarrow 5 \mathrm{Mn(C} _ {2} \mathrm{O} _ {4}) _ {n} ^ {(3 - 2 n)} + 4 \mathrm{H} _ {2} \mathrm{O}
$$

上述反应是分步进行的,反应过程可简单表示如下:

$$
\begin{array}{l} \mathrm{Mn(VII)} \xrightarrow {\mathrm{Mn(II)}} \mathrm{Mn(VI)} + \mathrm{Mn(III)}   \xrightarrow {\mathrm{Mn(II)}} \mathrm{Mn(IV)} + \mathrm{Mn(III)}   \xrightarrow {\mathrm{Mn(II)}} \mathrm{Mn(III)} \\ \mathrm{Mn(III)} \xrightarrow {n \mathrm{C} _ {2} \mathrm{O} _ {4} ^ {2 -}} \mathrm{Mn(C} _ {2} \mathrm{O} _ {4}) _ {n} ^ {(3 - 2 n)} \longrightarrow \mathrm{Mn(II)} + \mathrm{CO} _ {2} \uparrow \\ \end{array}
$$

在此， $Mn^{2+}$  参加反应的中间步骤，加速了反应，但在最后又重新产生出来，它起了催化剂的作用。同时，在反应式(1)中  $Mn^{2+}$  是反应的生成物之一，因此假如在溶液中并不另外加入  $Mn^{2+}$，则在反应开始时由于一般  $KMnO_{4}$  溶液中  $Mn^{2+}$  含量极少，所以虽加热到  $75\sim85^{\circ}C$，反应进行得仍较为缓慢， $MnO_{4}^{-}$ 褪色很慢。但反应一经开始，溶液中产生了少量的  $Mn^{2+}$  后，由于  $Mn^{2+}$  的催化作用，就使以后的反应大为加速。这里加速反应的催化剂  $Mn^{2+}$  是由反应本身生成的，因此这种反应称为自动催化作用。

氧化还原反应中借加入催化剂以促进反应速率的还有很多例子,如用过硫酸铵作氧化剂用银盐作催化剂以氧化锰或钒,用空气氧化  $TiCl_{3}$  时用  $Cu^{2+}$  作催化剂等。

在分析化学中,还经常应用负催化剂。例如,加入多元醇可以减慢  $SnCl_{2}$  与空气中的氧的作用,加入  $AsO_{3}^{3-}$  可以防止  $SO_{3}^{2-}$  与空气中的氧起作用等。

## 4. 诱导作用

有的氧化还原反应在通常情况下不发生或反应速率极慢,但在另一反应进行时会促进这一反应的发生。例如,在酸性溶液中  $KMnO_{4}$  氧化  $Cl^{-}$ 的反应速率极慢,当溶液中同时存在  $Fe^{2+}$  时, $KMnO_{4}$  与  $Fe^{2+}$  的反应加速了  $KMnO_{4}$  氧化  $Cl^{-}$ 的反应。由于一种氧化还原反应的发生而促进另一种氧化还原反应进行的现象,称为诱导作用。

$$
\mathrm{MnO} _ {4} ^ {-} + 5 \mathrm{Fe} ^ {2 +} + 8 \mathrm{H} ^ {+} = \mathrm{Mn} ^ {2 +} + 5 \mathrm{Fe} ^ {3 +} + 4 \mathrm{H} _ {2} \mathrm{O} (\text {诱导反应})
$$

$$
2 \mathrm{MnO} _ {4} ^ {-} + 1 0 \mathrm{Cl} ^ {-} + 1 6 \mathrm{H} ^ {+} = 2 \mathrm{Mn} ^ {2 +} + 5 \mathrm{Cl} _ {2} + 8 \mathrm{H} _ {2} \mathrm{O} (\text {受诱反应})
$$

其中， $MnO_{4}^{-}$ 称为作用体， $Fe^{2+}$ 称为诱导体， $Cl^{-}$ 称为受诱体。

诱导反应的产生与氧化还原反应的中间步骤中所产生的不稳定中间价态离子等因素有关。上例中，就是由于  $MnO_{4}^{-}$  被  $Fe^{2+}$  还原时，经过一系列转移 1 个电子的氧化还原反应，产生 Mn(VI)、Mn(V)、Mn(IV)、Mn(III) 等不稳定的中间价态离子，它们能与  $Cl^{-}$  起反应，因而出现诱导反应。

如果在溶液中加入过量的  $Mn^{2+}$ ，则  $Mn^{2+}$  能使 Mn(Ⅶ) 迅速转变为 Mn(Ⅲ)，而此时又因溶液中有大量  $Mn^{2+}$ ，故可降低 Mn(Ⅲ)/Mn(Ⅱ) 电对的电位，从而使 Mn(Ⅲ) 只与  $Fe^{2+}$  起反应而不与  $Cl^{-}$ 起反应，这样就可防止  $Cl^{-}$ 对  $MnO_{4}^{-}$ 的还原作用。因此只要在溶液中加入  $MnSO_{4}-H_{3}PO_{4}-H_{2}SO_{4}$  混合液，就能使高锰酸钾法测定铁的反应可以在稀盐酸溶液中进行，关于这一点在实际应用上是很重要的。

由前面的讨论可知,为了使氧化还原反应能按所需方向定量地、迅速地进行,选择和控制适当的反应条件和滴定条件(包括温度、酸度、浓度和滴定速度等)是十分重要的。

## § 6-4 氧化还原滴定曲线及终点的确定

## 氧化还原滴定曲线

氧化还原滴定法和其它滴定方法类似,随着滴定剂的不断加入,被滴定物质的氧化态和还原态的浓度逐渐改变,有关电对的电极电位也随之不断变化,反映这种变化的滴定曲线一般用实验方法测得。对于可逆的氧化还原体系,根据能斯特方程式计算得出的滴定曲线与实验测得的曲线比较吻合。

现以在  $1 \, mol \cdot L^{-1} \, H_{2}SO_{4}$  中用  $0.100 \, 0 \, mol \cdot L^{-1} \, Ce(SO_{4})_{2}$  溶液滴定  $0.100 \, 0 \, mol \cdot L^{-1} \, FeSO_{4}$  溶液为例说明可逆的、对称的①氧化还原电对的滴定曲线。

滴定反应为

$$
\mathrm{Ce} ^ {4 +} + \mathrm{Fe} ^ {2 +} = \mathrm{Ce} ^ {3 +} + \mathrm{Fe} ^ {3 +}
$$

$$
\varphi_ {\mathrm{Ce} ^ {4 +} / \mathrm{Ce} ^ {3 +}} ^ {\ominus^ {\prime}} = 1. 4 4 \mathrm{V} \quad \varphi_ {\mathrm{Fe} ^ {3 +} / \mathrm{Fe} ^ {2 +}} ^ {\ominus^ {\prime}} = 0. 6 8 \mathrm{V}
$$

滴定开始后,溶液中同时存在两个电对。在滴定过程中,每加入一定量滴定剂,

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 对称的电对是指氧化还原半反应中氧化态与还原态的化学计量数相同，如  $Fe^{3+} + e^{-} = Fe^{2+}$  。而不对称的电对则是氧化态与还原态的化学计量数不同，如  $I_{2} + 2e^{-} = 2I^{-}$  。</span></small>

反应达到一个新的平衡,此时两个电对的电极电位相等,即

$$
\varphi_ {\mathrm{Fe} ^ {3 +} / \mathrm{Fe} ^ {2 +}} ^ {\ominus^ {\prime}} + 0. 0 5 9 \mathrm{V} \lg \frac {c _ {\mathrm{Fe(III)}}}{c _ {\mathrm{Fe(II)}}} = \varphi_ {\mathrm{Ce} ^ {4 +} / \mathrm{Ce} ^ {3 +}} ^ {\ominus^ {\prime}} + 0. 0 5 9 \mathrm{V} \lg \frac {c _ {\mathrm{Ce(IV)}}}{c _ {\mathrm{Ce(III)}}}
$$

因此,在滴定的不同阶段可选用便于计算的电对,按能斯特方程式计算体系的电极电位值。各滴定阶段电极电位的计算如下:

## 1. 化学计量点前

滴定加入的  $Ce^{4+}$  几乎全部被  $Fe^{2+}$  还原成  $Ce^{3+}$ ， $Ce^{4+}$  的浓度极小，不易直接求得。但知道了滴定分数， $c_{\mathrm{Fe(III)}}/c_{\mathrm{Fe(II)}}$  值就确定了，这时可以利用  $Fe^{3+}/Fe^{2+}$  电对来计算电极电位值。

## 2. 化学计量点时

此时， $Ce^{4+}$  和  $Fe^{2+}$  都定量地转变成  $Ce^{3+}$  和  $Fe^{3+}$ 。未反应的  $Ce^{4+}$  和  $Fe^{2+}$  的浓度都很小，不易直接单独按某一电对来计算电极电位，而要由两个电对的能斯特方程式联立求得。

令化学计量点时的电极电位为  $\varphi_{sp}$ ，则

$$
\begin{array}{l} \varphi_ {\mathrm{sp}} = \varphi_ {\mathrm{Ce} ^ {4 +} / \mathrm{Ce} ^ {3 +}} ^ {\ominus^ {\prime}} + 0. 0 5 9 \mathrm{V} \lg \frac {c _ {\mathrm{Ce(IV)}}}{c _ {\mathrm{Ce(III)}}} \\ = \varphi_ {\mathrm{Fe} ^ {3 +} / \mathrm{Fe} ^ {2 +}} ^ {\ominus^ {\prime}} + 0. 0 5 9 \mathrm{V} \lg \frac {c _ {\mathrm{Fe(III)}}}{c _ {\mathrm{Fe(II)}}} \tag {6-9} \\ \end{array}
$$

又令

$$
\varphi_ {1} ^ {\Theta^ {\prime}} = \varphi_ {\mathrm{Ce} ^ {4 +} / \mathrm{Ce} ^ {3 +}} ^ {\Theta^ {\prime}} \quad \varphi_ {2} ^ {\Theta^ {\prime}} = \varphi_ {\mathrm{Fe} ^ {3 +} / \mathrm{Fe} ^ {2 +}} ^ {\Theta^ {\prime}}
$$

则由式(6-9)可得

$$
\begin{array}{l} \varphi_ {\mathrm{sp}} = \varphi_ {1} ^ {\ominus^ {\prime}} + 0. 0 5 9 \mathrm{V} \lg \frac {c _ {\mathrm{Ce(IV)}}}{c _ {\mathrm{Ce(III)}}} \\ \varphi_ {\mathrm{sp}} = \varphi_ {2} ^ {\ominus^ {\prime}} + 0. 0 5 9 \mathrm{V} \lg \frac {c _ {\mathrm{Fe(III)}}}{c _ {\mathrm{Fe(II)}}} \\ \end{array}
$$

将上两式相加得

$$
2 \varphi_ {\mathrm{sp}} = \varphi_ {1} ^ {\ominus^ {\prime}} + \varphi_ {2} ^ {\ominus^ {\prime}} + 0. 0 5 9 \mathrm{V} \lg \frac {c _ {\mathrm{Ce(IV)}} c _ {\mathrm{Fe(III)}}}{c _ {\mathrm{Ce(III)}} c _ {\mathrm{Fe(II)}}}
$$

根据前述滴定反应式, 当加入  $\mathrm{Ce}(\mathrm{SO}_{4})_{2}$  的物质的量与  $Fe^{2+}$  的物质的量相等时,
 $c_{\mathrm{Ce(IV)}}=c_{\mathrm{Fe(II)}},c_{\mathrm{Ce(III)}}=c_{\mathrm{Fe(III)}}$ , 此时

$$
\mathrm{lg} \frac {c _ {\mathrm{Ce(IV)}} c _ {\mathrm{Fe(III)}}}{c _ {\mathrm{Ce(III)}} c _ {\mathrm{Fe(II)}}} = 0
$$

故

$$
\varphi_ {\mathrm{sp}} = \frac {\varphi_ {1} ^ {\ominus^ {\prime}} + \varphi_ {2} ^ {\ominus^ {\prime}}}{2}
$$

即

$$
\varphi_ {\mathrm{sp}} = \frac {1 . 4 4 \mathrm{V} + 0 . 6 8 \mathrm{V}}{2} = 1. 0 6 \mathrm{V}
$$

对于一般的可逆对称氧化还原反应:

$$
z _ {2} \mathrm{Ox} _ {1} + z _ {1} \mathrm{Red} _ {2} = z _ {2} \mathrm{Red} _ {1} + z _ {1} \mathrm{Ox} _ {2}
$$

可用类似的方法,求得化学计量点时的电位  $\varphi_{sp}$  与  $\varphi_{1}^{\Theta'}$ 、 $\varphi_{2}^{\Theta'}$  的关系:

$$
\varphi_ {\mathrm{sp}} = \frac {z _ {1} \varphi_ {1} ^ {\ominus^ {\prime}} + z _ {2} \varphi_ {2} ^ {\ominus^ {\prime}}}{z _ {1} + z _ {2}} \tag {6-10}
$$

## 3. 化学计量点后

此时可利用  $Ce^{4+}/Ce^{3+}$  电对来计算电位值。

按上述方法将不同滴定点所计算的电极电位值列于表6-1中，并绘制滴定曲线如图6-1所示。化学计量点前后电位突跃的位置由 $Fe^{2+}$ 剩余0.1%和 $Ce^{4+}$ 过量0.1%时两点的电极电位所决定，即电位突跃范围为0.86\~1.26 V。在该体系中化学计量点的电位(1.06 V)正好处于滴定突跃的中间，化学计量点前后的曲线基本对称。

表 6-1 ${1}\mathrm{\;{mol}} \cdot  {\mathrm{L}}^{-1}{\mathrm{H}}_{2}{\mathrm{{SO}}}_{4}$ 中用 ${0.1000}\mathrm{\;{mol}} \cdot  {\mathrm{L}}^{-1}{\mathrm{{Ce}}}^{4 + }$ 溶液滴定

0.1000 mol·L $^{-1}$ Fe $^{2+}$ 溶液时电极电位的变化(25℃)

<table><tr><td>滴定分数/%</td><td> $\frac{c_{Ox}}{c_{Red}}$ </td><td>电极电位  $\varphi/V$ </td></tr><tr><td></td><td> $\frac{c_{Fe(III)}}{c_{Fe(II)}}$ </td><td></td></tr><tr><td>9</td><td> $10^{-1}$ </td><td>0.62</td></tr><tr><td>50</td><td> $10^0$ </td><td>0.68</td></tr><tr><td>91</td><td> $10^1$ </td><td>0.74</td></tr><tr><td>99</td><td> $10^2$ </td><td>0.80</td></tr><tr><td>99.9</td><td rowspan="2"> $10^{3}$ </td><td rowspan="3"> $\left.\begin{array}{l}0.86\\1.06\end{array}\right\}$ 突跃范围</td></tr><tr><td>100</td></tr><tr><td></td><td> $\frac{c_{Ce(IV)}}{c_{Ce(III)}}$ </td></tr><tr><td>100.1</td><td> $10^{-3}$ </td><td> $1.26$ </td></tr><tr><td>101</td><td> $10^{-2}$ </td><td>1.32</td></tr><tr><td>110</td><td> $10^{-1}$ </td><td>1.38</td></tr><tr><td>200</td><td> $10^{0}$ </td><td>1.44</td></tr></table>

从表 6-1 及图 6-1 可见, 对于可逆的、对称的氧化还原电对, 滴定分数为 50% 时溶液的电极电位就是被测物电对的条件电极电位; 滴定分数为 200% 时, 溶液的电极电位就是滴定剂电对的条件电极电位。

![](images/page_164_chart_5.webp)

<details>
<summary>line</summary>

| 滴定分数/% | \(\phi/V\) |
| --- | --- |
| ~10 | ~0.64 |
| ~98 | ~0.76 |
| ~99 | ~0.86 |
| ~99.5 | ~1.08 |
| ~100 | ~1.36 |
| ~200 | ~1.44 |
</details>

图 6-1 用  $0.1000 \, mol \cdot L^{-1} Ce^{4+}$  溶液滴定

0.1000 mol·L $^{-1}$ Fe $^{2+}$ 溶液的滴定曲线

化学计量点附近电位突跃的长短与两个电对的条件电极电位差值的大小有关。电极电位差值越大，突跃越长；反之，则较短。例如，用  $KMnO_{4}$  溶液滴定  $Fe^{2+}$  时电位突跃为 0.86\~1.46 V，比用  $\mathrm{Ce(SO_{4})_{2}}$  溶液滴定  $Fe^{2+}$  时电位的突跃 (0.86\~1.26 V) 长些。

氧化还原滴定曲线常因滴定时介质的不同而改变其位置和突跃的长短。例

如, 图 6-2 是用  $KMnO_{4}$  溶液在不同介质中滴定  $Fe^{2+}$  的滴定曲线。图中曲线说明以下两点:

（1）化学计量点前，曲线的位置取决于 $\varphi_{\mathrm{Fe}^{3+}/\mathrm{Fe}^{2+}}^{\ominus'}$ ，而 $\varphi_{\mathrm{Fe}^{3+}/\mathrm{Fe}^{2+}}^{\ominus'}$ 的大小与$\mathrm{Fe}^{3 + }$ 和介质阴离子的配位作用有关。由于 $\mathrm{PO}_4^{3 - }$ 易与 $\mathrm{Fe}^{3 + }$ 形成稳定的无色$\mathrm{Fe}(\mathrm{PO}_4)_2^{3 - }$ 配离子而使 $\mathrm{Fe}^{3 + } / \mathrm{Fe}^{2 + }$ 电对的条件电极电位降低（0.51V）， $\mathrm{ClO}_4^-$ 则不与 $\mathrm{Fe}^{3 + }$ 形成配合物，故 $\varphi_{\mathrm{Fe}^{3 + } / \mathrm{Fe}^{2 + }}^{\ominus '}$ 较高(0.73V)(参阅附录九）。所以在有$\mathrm{H_3PO_4}$ 存在时的HCl溶液中，用

![](images/page_165_chart_5.webp)

<details>
<summary>line</summary>

| 滴定分数/% | 理论值 \((\phi/V)\) | \(HC1O4 (\phi/V)\) | \(H2SO4 (\phi/V)\) | \(HC1+H3PO4 (\phi/V)\) |
| --- | --- | --- | --- | --- |
| 0 | — | ~0.7 | ~0.65 | ~0.5 |
| 100 | ~1.4 | ~1.35 | ~1.3 | ~1.25 |
| 150 | ~1.5 | ~1.45 | ~1.4 | ~1.25 |
</details>

图 6-2 用  $KMnO_{4}$  溶液在不同介质中滴定  $Fe^{2+}$  的滴定曲线

$\mathrm{KMnO_4}$ 溶液滴定 $\mathrm{Fe}^{2+}$ 的曲线位置最低，滴定突跃最长。因此，无论用 $\mathrm{Ce(SO_4)_2}$ 、$\mathrm{KMnO_4}$ 或 $\mathrm{K_2Cr_2O_7}$ 标准溶液滴定 $\mathrm{Fe}^{2+}$，在 $\mathrm{H_3PO_4}$ 和 HCl 溶液中，终点时颜色变化都较敏锐。

(2) 化学计量点后, 溶液中存在过量的 $\mathrm{KMnO}_{4}$, 但实际上决定电极电位的是 $\mathrm{Mn(III)/Mn(II)}$ 电对 (参阅 §6-3), 因而曲线的位置取决于 $\varphi_{\mathrm{Mn(III)/Mn(II)}}^{\ominus'}$。由于 $\mathrm{Mn(III)}$ 易与 $\mathrm{PO}_{4}^{3-}, \mathrm{SO}_{4}^{2-}$ 等阴离子配位而降低其条件电极电位, 与 $\mathrm{ClO}_{4}^{-}$ 则不配位, 所以在 $\mathrm{HClO}_{4}$ 介质中用 $\mathrm{KMnO}_{4}$ 滴定 $\mathrm{Fe}^{2+}$, 在化学计量点后曲线位置最高。

根据上述讨论可知,用电位法测得滴定曲线后,即可由滴定曲线中的突跃确定滴定终点。如果是用指示剂确定滴定终点,则终点时的电极电位取决于指示剂变色时的电极电位,这也可能与化学计量点电位不一致。这些问题在实际工作中应该予以考虑。

## 氧化还原滴定指示剂

在氧化还原滴定中,除了用电位滴定(见§8-4)确定终点外,还经常用指示剂来指示终点。氧化还原滴定中常用的指示剂有以下几类。

## 1. 氧化还原指示剂

氧化还原指示剂是其本身具有氧化还原性质的有机化合物,它的氧化态和还原态具有不同颜色,它能因氧化还原作用而发生颜色变化。例如,常用的氧化还原指示剂二苯胺磺酸钠,它的氧化态呈紫红色,还原态是无色的。其氧化还原反应如下:

![](images/page_166_image_2.webp)

<details>
<summary>chemical</summary>

Chemical reaction equation showing sulfonation of benzene to form sulfonyl anion and sulfonate anion
</details>

紫红色

若用  $K_{2}Cr_{2}O_{7}$  溶液滴定  $Fe^{2+}$ ，以二苯胺磺酸钠为指示剂，则滴定到化学计量点时，稍微过量的  $K_{2}Cr_{2}O_{7}$  就使二苯胺磺酸钠由无色的还原态氧化为紫红色的氧化态，以指示终点的到达。

如果用  $In_{Ox}$  和  $In_{Red}$  分别表示指示剂的氧化态和还原态，则

$$
\begin{array}{l} \mathrm{In} _ {\mathrm{Ox}} + z \mathrm{e} ^ {-} \rightleftharpoons \mathrm{In} _ {\mathrm{Red}} \\ \varphi = \varphi_ {\mathrm{In}} ^ {\ominus} + \frac {0 . 0 5 9 \mathrm{V}}{z} \lg \frac {[ \mathrm{In} _ {\mathrm{Ox}} ]}{[ \mathrm{In} _ {\mathrm{Red}} ]} \\ \end{array}
$$

式中， $\varphi_{ln}^{\ominus}$ 为指示剂的标准电极电位。当溶液中氧化还原电对的电极电位改变时，指示剂的氧化态和还原态的浓度比也会发生改变，因而溶液的颜色将发生变化。

与酸碱指示剂的变色情况相似, 当  $\left[\mathrm{In}_{\mathrm{Ox}}\right]/\left[\mathrm{In}_{\mathrm{Red}}\right] \geqslant 10$  时, 溶液呈现氧化态的颜色, 此时

$$
\varphi \geqslant \varphi_ {\mathrm{In}} ^ {\ominus} + \frac {0 . 0 5 9 \mathrm{V}}{z} \lg 1 0 = \varphi_ {\mathrm{In}} ^ {\ominus} + \frac {0 . 0 5 9}{z} \mathrm{V}
$$

当 $\left[\mathrm{In}_{\mathrm{Ox}}\right]/\left[\mathrm{In}_{\mathrm{Red}}\right]\leqslant\frac{1}{10}$ 时，溶液呈现还原态的颜色，此时

$$
\varphi \leqslant \varphi_ {\mathrm{In}} ^ {\ominus} + \frac {0 . 0 5 9 \mathrm{V}}{z} \lg \frac {1}{1 0} = \varphi_ {\mathrm{In}} ^ {\ominus} - \frac {0 . 0 5 9}{z} \mathrm{V}
$$

故指示剂变色的电位范围为  $\varphi_{ln}^{\ominus}\pm\frac{0.059}{z}$  V。在实际工作中，采用条件电极电位比较合适，得到指示剂变色的电位范围为  $\varphi_{ln}^{\ominus'}\pm\frac{0.059}{z}$  V。由于此范围甚小，一般就可用指示剂的条件电极电位  $\varphi_{ln}^{\ominus'}$  来估量指示剂变色的电位范围。

表 6-2 列出了一些氧化还原指示剂的条件电极电位。在选择指示剂时，应使指示剂的条件电极电位尽量与反应的化学计量点时的电位一致，以减少终点误差。

表 6-2 一些氧化还原指示剂的条件电极电位

<table><tr><td rowspan="2">指示剂</td><td> $\varphi_{\text{In}}^{\ominus}/V$ </td><td colspan="2">颜色变化</td></tr><tr><td> $[H^{+}]=1mol·L^{-1}$ </td><td>氧化态</td><td>还原态</td></tr><tr><td>亚甲基蓝</td><td>0.53</td><td>蓝</td><td>无色</td></tr><tr><td>二苯胺</td><td>0.76</td><td>紫</td><td>无色</td></tr><tr><td>二苯胺磺酸钠</td><td>0.84</td><td>紫红</td><td>无色</td></tr><tr><td>邻苯氨基苯甲酸</td><td>0.89</td><td>紫红</td><td>无色</td></tr><tr><td>邻二氮菲-亚铁</td><td>1.06</td><td>浅蓝</td><td>红</td></tr><tr><td>硝基邻二氮菲-亚铁</td><td>1.25</td><td>浅蓝</td><td>紫红</td></tr></table>

## 2. 自身指示剂

有些标准溶液或被滴定物本身具有颜色,如果反应产物无色或颜色很浅,则滴定时无需另加指示剂,它们本身的颜色变化起着指示剂的作用,这种物质叫自身指示剂。例如,用  $KMnO_{4}$  作滴定剂滴定无色或浅色的还原剂溶液时,由于  $MnO_{4}^{-}$  本身呈紫红色,反应后它被还原为  $Mn^{2+}, Mn^{2+}$  几乎无色,因而滴定到化学计量点后,稍过量的  $MnO_{4}^{-}$  就可使溶液呈粉红色(此时  $MnO_{4}^{-}$  的浓度约为  $2 \times 10^{-6} mol \cdot L^{-1}$ ),指示终点的到达。

## 3. 专属指示剂

可溶性淀粉与游离碘生成深蓝色配合物的反应是专属反应。当 $\mathrm{I}_2$ 被还原为 $\mathrm{I}^{-}$时，蓝色消失；当 $\mathrm{I}^{-}$被氧化为 $\mathrm{I}_2$ 时，蓝色出现。当 $\mathrm{I}_2$ 溶液的浓度为 $5\times 10^{-6}\mathrm{mol}\cdot \mathrm{L}^{-1}$ 时即能看到蓝色，反应极灵敏，因而淀粉是碘量法的专属指示剂。

## § 6-5 氧化还原滴定中的预处理

## 预氧化和预还原

在氧化还原滴定中,通常将欲测组分氧化为高价状态后,用还原剂滴定;或者将欲测组分还原为低价状态后,用氧化剂滴定。这种滴定前使欲测组分转变为一定价态的步骤称为预氧化(preoxidation)或预还原(prereduction)。

预处理时所用的氧化剂或还原剂必须符合以下条件:

(1) 反应速率快。
(2) 必须将欲测组分定量地氧化或还原。
（3）反应应具有一定的选择性。例如，用金属锌为预还原剂，由于  $\varphi_{Zn^{2+}/Zn}^{\ominus}$  值较低 (-0.76 V)，电位比它高的金属离子都可被还原，所以金属锌的选择性较差。而用  $\mathrm{SnCl}_{2}\left(\varphi_{\mathrm{Sn}^{4+}/\mathrm{Sn}^{2+}}^{\ominus}=+0.154\mathrm{~V}\right)$  为预还原剂，则选择性较高。
（4）过量的氧化剂或还原剂要易于除去。除去的方法有如下几种:

① 加热分解。如 $\left(\mathrm{NH}_{4}\right)_{2}\mathrm{S}_{2}\mathrm{O}_{8}$ 、 $H_{2}O_{2}$ 可借加热煮沸，分解而除去。
② 过滤。如  $NaBiO_{3}$  不溶于水，可借过滤除去。
③ 利用化学反应。如用  $HgCl_{2}$  可除去过量  $SnCl_{2}$ ，其反应为

$$
\mathrm{SnCl} _ {2} + 2 \mathrm{HgCl} _ {2} = \mathrm{SnCl} _ {4} + \mathrm{Hg} _ {2} \mathrm{Cl} _ {2} \downarrow
$$

生成的  $Hg_{2}Cl_{2}$  沉淀不被一般滴定剂氧化,不必过滤除去。

预处理时常用的氧化剂和还原剂列于表 6-3 和表 6-4 中。

表 6-3 预处理时常用的氧化剂

| 氧化剂 | 反应条件 | 主要应用 | 除去方法 |
| --- | --- | --- | --- |
| $NaBiO_{3}$$NaBiO_{3}(固)+6H^{+}+2e^{-}=Bi^{3+}+Na^{+}+3H_{2}O$$\varphi^{\ominus}=1.80 V$ | 室温,$HNO_{3}$介质$H_{2}SO_{4}$介质 | Mn(II)→Mn(VII)Ce(III)→Ce(IV) | 过滤 |
| $PbO_{2}$ | pH=2~6焦磷酸盐缓冲液 | Mn(II)→Mn(III)Ce(III)→Ce(IV)Cr(III)→Cr(VI) | 过滤 |
| $(NH_{4})_{2}S_{2}O_{8}$$S_{2}O_{8}^{2-}+2e^{-}=2SO_{4}^{2-}$$\varphi^{\ominus}=2.00 V$ | 酸性$Ag^{+}$作催化剂 | Ce(III)→Ce(IV)Mn(II)→Mn(VII)Cr(III)→Cr(VI)V(IV)→V(V) | 煮沸分解 |
| $H_{2}O_{2}$$H_{2}O_{2}+2e^{-}=2OH^{-}$$\varphi^{\ominus}=0.88 V$ | NaOH介质$HCO_{3}^{-}$介质碱性介质 | Cr(III)→Cr(VI)Co(II)→Co(III)Mn(II)→Mn(IV) | 煮沸分解,加少量$Ni^{2+}$或$I^{-}$作催化剂,加速$H_{2}O_{2}$分解 |
| 高锰酸盐 | 焦磷酸盐和氟化物,Cr(III)存在时 | Ce(III)→Ce(IV)V(IV)→V(V) | 亚硝酸钠和尿素 |
| 高氯酸 | 浓、热的$HClO_{4}$ | V(IV)→V(V)Cr(III)→Cr(VI) | 迅速冷却至室温,用水稀释 |

表 6-4 预处理时常用的还原剂

| 还原剂 | 反应条件 | 主要应用 | 除去方法 |
| --- | --- | --- | --- |
| $SO_{2}$$SO_{4}^{2-} + 4H^{+} + 2e^{-}$—— $SO_{2}(水) + 2H_{2}O$$\varphi^{\ominus} = 0.20 V$ | 室温,$HNO_{3}$介质$H_{2}SO_{4}$介质 | $Fe(III) \longrightarrow Fe(II)$$As(V) \longrightarrow As(III)$$Sb(V) \longrightarrow Sb(III)$$Cu(II) \longrightarrow Cu(I)$ | 煮沸,通$CO_{2}$ |
| $SnCl_{2}$$Sn^{4+} + 2e^{-} \rightleftharpoons Sn^{2+}$$\varphi^{\ominus} = 0.15 V$ | 酸性,加热 | $Fe(III) \longrightarrow Fe(II)$$Mo(VI) \longrightarrow Mo(V)$$As(V) \longrightarrow As(III)$ | 快速加入过量的$HgCl_{2}$$Sn^{2+} + 2HgCl_{2}$——$Sn^{4+} + Hg_{2}Cl_{2} + 2Cl^{-}$ |
| 锌-汞齐还原柱 | $H_{2}SO_{4}$介质 | $Cr(III) \longrightarrow Cr(II)$$Fe(III) \longrightarrow Fe(II)$$Ti(IV) \longrightarrow Ti(III)$$V(V) \longrightarrow V(II)$ |  |
| 盐酸肼、硫酸肼或肼 | 酸性 | $As(V) \longrightarrow As(III)$ | 浓$H_{2}SO_{4}$,加热 |
| 汞阴极 | 恒定电位下 | $Fe(III) \longrightarrow Fe(II)$$Cr(III) \longrightarrow Cr(II)$ |  |

## 有机物的除去

试样中存在的有机物对测定往往发生干扰。具有氧化还原性质或配位化合性质的有机物使溶液的电极电位发生变化。为此，必须除去试样中的有机物。常用的方法有干法灰化和湿法灰化等。干法灰化是在高温下使有机物被空气中的氧或纯氧（氧瓶燃烧法）氧化而破坏。湿法灰化是使用氧化性酸如  $HNO_{3}$ 、 $H_{2}SO_{4}$  或  $HClO_{4}^{①}$ ，在它们的沸点时使有机物分解除去。

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 浓、热的  $HClO_{4}$  易爆炸！操作应十分小心。</span></small>

## § 6-6 高锰酸钾法

## 概述

高锰酸钾是一种强氧化剂。在强酸性溶液中， $KMnO_{4}$  与还原剂作用时得到5个电子，还原为  $Mn^{2+}$ :

$$
\mathrm{MnO} _ {4} ^ {-} + 8 \mathrm{H} ^ {+} + 5 \mathrm{e} ^ {-} \rightleftharpoons \mathrm{Mn} ^ {2 +} + 4 \mathrm{H} _ {2} \mathrm{O} \quad \varphi^ {\ominus} = 1. 5 1 \mathrm{V}
$$

在中性或碱性溶液中,得到3个电子,还原为 $MnO_{2}$ :

$$
\mathrm{MnO} _ {4} ^ {-} + 2 \mathrm{H} _ {2} \mathrm{O} + 3 \mathrm{e} ^ {-} \rightleftharpoons \mathrm{MnO} _ {2} + 4 \mathrm{OH} ^ {-} \quad \varphi^ {\ominus} = 0. 5 8 \mathrm{V}
$$

由此可见,高锰酸钾法(potassium permanganate method)既可在酸性条件下使用,也可在中性或碱性条件下使用。由于 $KMnO_{4}$ 在强酸性溶液中具有更强的氧化能力,因此一般都在强酸条件下使用。但 $KMnO_{4}$ 在碱性条件下氧化有机物的反应速率比在酸性条件下更快。在NaOH浓度大于 $2\ mol\cdot L^{-1}$ 的碱溶液中,很多有机物与 $KMnO_{4}$ 反应,此时 $MnO_{4}^{-}$ 被还原为 $MnO_{4}^{2-}$:

$$
\mathrm{MnO} _ {4} ^ {-} + \mathrm{e} ^ {-} \rightleftharpoons \mathrm{MnO} _ {4} ^ {2 -} \quad \varphi^ {\ominus} = 0. 5 6 \mathrm{V}
$$

用  $KMnO_{4}$  作氧化剂，可直接滴定许多还原性物质，如 Fe(Ⅱ)、 $H_{2}O_{2}^{①}$ 、草酸盐、As(Ⅲ)、Sb(Ⅲ)、W(V) 及 U(Ⅳ) 等。

有些氧化性物质,不能用  $KMnO_{4}$  溶液直接滴定,可用间接法测定。例如,测定  $MnO_{2}$  的含量时,可在试样的  $H_{2}SO_{4}$  溶液中加入一定量且过量的  $Na_{2}C_{2}O_{4}$ ,待  $MnO_{2}$  与  $C_{2}O_{4}^{2-}$  作用完毕后,用  $KMnO_{4}$  标准溶液滴定过量的  $C_{2}O_{4}^{2-}$ 。利用类似的方法,还可测定  $PbO_{2}$ 、 $Pb_{3}O_{4}$ 、 $K_{2}Cr_{2}O_{7}$ 、 $KClO_{3}$ 、 $H_{3}VO_{4}$  等氧化剂的含量。

某些物质虽不具氧化还原性,但能与另一还原剂或氧化剂定量反应,也可以用间接法测定,例如,测定  $Ca^{2+}$  时,先将  $Ca^{2+}$  沉淀为  $CaC_{2}O_{4}$ ,再用稀  $H_{2}SO_{4}$  将所得沉淀溶解,然后用  $KMnO_{4}$  标准溶液滴定溶液中的  $C_{2}O_{4}^{2-}$ ,从而间接求得  $Ca^{2+}$  的含量。显然，凡是能与  $C_{2}O_{4}^{2-}$  定量地沉淀为草酸盐的金属离子（如  $Sr^{2+}$ 、 $Ba^{2+}$ 、 $Ni^{2+}$ 、 $Cd^{2+}$ 、 $Zn^{2+}$ 、 $Cu^{2+}$ 、 $Pb^{2+}$ 、 $Hg^{2+}$ 、 $Ag^{+}$ 、 $Bi^{3+}$ 、 $Ce^{3+}$ 、 $La^{3+}$  等）都能用同样的方法测定。

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">①  $H_{2}O_{2}$  通常用作氧化剂, 其半反应为</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">$\mathrm{H_2O_2 + 2H^+ + 2e^- \rightleftharpoons 2H_2O}\quad \varphi^\ominus = 1.776\mathrm{V}$</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">但与强氧化剂  $KMnO_{4}$  作用时，则成为还原剂，此时失去 2 个电子而被氧化为氧:</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">$\mathrm{H_2O_2 - 2e^- \rightleftharpoons O_2 + 2H^+}$ $\varphi^{\ominus} = 0.682\mathrm{V}$</span></small>

高锰酸钾法的优点是  $KMnO_{4}$  氧化能力强, 应用广泛。但由于其氧化能力强, 它可以和很多还原性物质发生作用, 所以干扰也比较严重。此外,  $KMnO_{4}$  试剂常含少量杂质, 其标准溶液不够稳定。

## 高锰酸钾标准溶液

市售的高锰酸钾常含有少量杂质,如硫酸盐、氯化物及硝酸盐等,因此不能用直接法配制准确浓度的标准溶液。 $KMnO_{4}$  氧化能力强,易和水中的有机物、空气中的尘埃、氨等还原性物质作用。 $KMnO_{4}$  还能自行分解,如下式所示:

$$
4 \mathrm{KMnO} _ {4} + 2 \mathrm{H} _ {2} \mathrm{O} = 4 \mathrm{MnO} _ {2} \downarrow + 4 \mathrm{KOH} + 3 \mathrm{O} _ {2} \uparrow
$$

分解的速率随溶液的 $\mathrm{pH}$ 而改变，在中性溶液中，分解很慢，但 $\mathrm{Mn}^{2+}$ 和 $\mathrm{MnO}_2$ 的存在能加速其分解，见光时分解得更快。因此，$\mathrm{KMnO}_4$ 溶液的浓度容易改变。

为了配制较稳定的  $KMnO_{4}$  溶液, 可称取稍多于理论量的  $KMnO_{4}$  固体, 溶于一定体积的蒸馏水中, 加热煮沸, 冷却后贮于棕色瓶中, 于暗处放置数天, 使溶液中可能存在的还原性物质完全氧化。然后过滤除去析出的  $MnO_{2}$  沉淀, 再进行标定。使用经久放置后的  $KMnO_{4}$  溶液时应重新标定其浓度。

$\mathrm{KMnO_4}$ 溶液可用还原剂作基准物质来标定。 $\mathrm{H}_2\mathrm{C}_2\mathrm{O}_4\cdot 2\mathrm{H}_2\mathrm{O},\mathrm{Na}_2\mathrm{C}_2\mathrm{O}_4$ 、$\mathrm{FeSO_4}\cdot (\mathrm{NH_4})_2\mathrm{SO_4}\cdot 6\mathrm{H_2O}$ 、纯铁丝及 $\mathrm{As_2O_3}$ $①$ 等都可用作基准物质。其中草酸钠不含结晶水，容易提纯，是最常用的基准物质。

在 $\mathrm{H}_2\mathrm{SO}_4$ 溶液中 $\mathrm{MnO}_4^-$ 与 $\mathrm{C_2O_4^{2 - }}$ 的反应为

$$
2 \mathrm{MnO} _ {4} ^ {-} + 5 \mathrm{C} _ {2} \mathrm{O} _ {4} ^ {2 -} + 1 6 \mathrm{H} ^ {+} = 2 \mathrm{Mn} ^ {2 +} + 1 0 \mathrm{CO} _ {2} \uparrow + 8 \mathrm{H} _ {2} \mathrm{O}
$$

为使此反应能定量、迅速地进行,应注意下述滴定条件:

（1）温度 在室温下此反应的速率缓慢，因此应将溶液加热至 $75\sim 85^{\circ}C$ 。但温度不宜过高，否则在酸性溶液中会使部分 $\mathrm{H}_2\mathrm{C}_2\mathrm{O}_4$ 发生分解:

$$
\mathrm{H} _ {2} \mathrm{C} _ {2} \mathrm{O} _ {4} = \mathrm{CO} _ {2} \uparrow + \mathrm{CO} + \mathrm{H} _ {2} \mathrm{O}
$$

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">①  $KMnO_{4}$  与  $As_{2}O_{3}$  的反应为</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">$5\mathrm{AsO}_3^{3-} + 2\mathrm{MnO}_4^- + 6\mathrm{H}^+ = 5\mathrm{AsO}_4^{3-} + 2\mathrm{Mn}^{2+} + 3\mathrm{H}_2\mathrm{O}$</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">滴定时加1滴 $0.0025\mathrm{mol}\cdot \mathrm{L}^{-1}\mathrm{KIO}_3$ 溶液作催化剂，以邻二氮菲-亚铁作指示剂。</span></small>

(2) 酸度 溶液保持足够的酸度,一般在开始滴定时,溶液中的 $\left[H^{+}\right]$ 为 $0.5\sim1\ mol\cdot L^{-1}$ 。酸度不够时,往往容易生成 $MnO_{2}$ 沉淀,酸度过高又会促使 $H_{2}C_{2}O_{4}$ 分解。

(3) 滴定速度 由于 $\mathrm{MnO}_{4}^{2-}$ 与 $\mathrm{C}_{2} \mathrm{O}_{4}^{2-}$ 的反应是自动催化反应(参阅 §6-3), 滴定开始时, 加入的第一滴 $\mathrm{KMnO}_{4}$ 红色溶液褪色很慢, 所以开始滴定时滴定速度要慢些, 在 $\mathrm{KMnO}_{4}$ 红色没有褪去以前, 不要加入第二滴。等几滴 $\mathrm{KMnO}_{4}$ 溶液已起作用后, 滴定速度就可以稍快些, 但不能让 $\mathrm{KMnO}_{4}$ 溶液像流水似的流下去, 否则加入的 $\mathrm{KMnO}_{4}$ 溶液来不及与 $\mathrm{C}_{2} \mathrm{O}_{4}^{2-}$ 反应, 即在热的酸性溶液中发生分解:

$$
4 \mathrm{MnO} _ {4} ^ {-} + 1 2 \mathrm{H} ^ {+} = 4 \mathrm{Mn} ^ {2 +} + 5 \mathrm{O} _ {2} + 6 \mathrm{H} _ {2} \mathrm{O}
$$

高锰酸钾法滴定终点是不太稳定的,这是由于空气中的还原性气体及尘埃等杂质落入溶液中能使  $KMnO_{4}$  缓慢分解,而使粉红色消失,所以经过 30 s 不褪色即可认为终点已到。

## 应用示例

## 1. 过氧化氢的测定

商品双氧水中过氧化氢的含量可用  $KMnO_{4}$  标准溶液直接滴定, 其反应为

$$
5 \mathrm{H} _ {2} \mathrm{O} _ {2} + 2 \mathrm{MnO} _ {4} ^ {-} + 6 \mathrm{H} ^ {+} = 2 \mathrm{Mn} ^ {2 +} + 5 \mathrm{O} _ {2} + 8 \mathrm{H} _ {2} \mathrm{O}
$$

此滴定在室温时可在硫酸或盐酸介质中顺利进行,但开始时反应进行较慢,反应产生的  $Mn^{2+}$  可起催化作用,使以后的反应加速。

$H_{2}O_{2}$  不稳定，在其工业品中一般加入某些有机物如乙酰苯胺等作稳定剂，这些有机物大多能与  $MnO_{4}^{-}$  作用而干扰  $H_{2}O_{2}$  的测定。此时过氧化氢宜采用碘量法或硫酸铈法测定。

## 2. 钙的测定

某些金属离子能与  $C_{2}O_{4}^{2-}$  生成难溶草酸盐沉淀, 如果将生成的草酸盐沉淀溶于酸中, 然后用  $KMnO_{4}$  标准溶液来滴定  $C_{2}O_{4}^{2-}$ , 就可间接测定这些金属离子。钙离子的测定就可采用此法。

在沉淀  $Ca^{2+}$  时,为了获得颗粒较大的晶形沉淀,并保证  $Ca^{2+}$  与  $C_{2}O_{4}^{2-}$  有 1:1 的关系,必须选择适当的沉淀条件。通常是在含  $Ca^{2+}$  的试液中先加盐酸酸化,再加入  $(\mathrm{NH}_{4})_{2}\mathrm{C}_{2}\mathrm{O}_{4}$ 。由于  $C_{2}O_{4}^{2-}$  在酸性溶液中大部分以  $HC_{2}O_{4}^{-}$ 存在,  $C_{2}O_{4}^{2-}$  的浓度很小,此时即使  $Ca^{2+}$  浓度相当大,也不会生成  $CaC_{2}O_{4}$  沉淀。向加入  $(\mathrm{NH}_{4})_{2}\mathrm{C}_{2}\mathrm{O}_{4}$  后的溶液中滴加稀氨水,由于酸逐渐被中和,  $C_{2}O_{4}^{2-}$  浓度缓缓增加,就可以生成粗颗粒结晶的  $CaC_{2}O_{4}$  沉淀。最后应控制溶液的 pH=3.5\~4.5（甲基橙显黄色）并继续保温约 30 min 使沉淀陈化 $^{①}$ 。这样不仅可避免  $\mathrm{Ca(OH)}_{2}$  或  $(\mathrm{CaOH})_{2}\mathrm{C}_{2}\mathrm{O}_{4}$  沉淀的生成，而且所得  $CaC_{2}O_{4}$  沉淀又便于过滤和洗涤。放置冷却后，过滤、洗涤，将  $CaC_{2}O_{4}$  溶于稀硫酸中，即可用  $KMnO_{4}$  标准溶液滴定热溶液中与  $Ca^{2+}$  定量结合的  $C_{2}O_{4}^{2-}$ 。

## 3. 铁的测定

用  $KMnO_{4}$  溶液滴定  $Fe^{2+}$ ，以测定矿石（如褐铁矿等）、合金、金属盐类及硅酸盐等试样的含铁量，有很大的实用价值。

试样溶解后(通常使用盐酸作溶剂),生成的  $Fe^{3+}$  (实际上是  $FeCl_{4}^{-}$ 、 $FeCl_{6}^{3-}$  等配离子)应先用还原剂还原为  $Fe^{2+}$ ,然后用  $KMnO_{4}$  标准溶液滴定。常用的还原剂是  $SnCl_{2}$  (亦有用 Zn、Al、 $H_{2}S$ 、 $SO_{2}$  及汞齐等作还原剂的),多余的  $SnCl_{2}$  可以借加入  $HgCl_{2}$  而除去:

$$
\mathrm{SnCl} _ {2} + 2 \mathrm{HgCl} _ {2} = \mathrm{SnCl} _ {4} + \mathrm{Hg} _ {2} \mathrm{Cl} _ {2} \downarrow
$$

但是  $HgCl_{2}$  有剧毒！为了避免对环境的污染，近年来采用了各种不用汞盐的测定铁的方法。

在用  $KMnO_{4}$  溶液滴定前还应加入硫酸锰、硫酸及磷酸的混合液, 其作用是:

(1) 避免 Cl⁻ 存在下所发生的诱导反应(参阅 §6-3)。
（2）由于滴定过程中生成黄色的  $Fe^{3+}$ ，达到终点时，微过量的  $KMnO_{4}$  所呈现的粉红色将不易分辨，以致影响终点的正确判断。在溶液中加入磷酸后， $PO_{4}^{3-}$  与  $Fe^{3+}$  生成无色的  $\mathrm{Fe}(\mathrm{PO}_{4})_{2}^{3-}$  配离子，就可使终点易于观察。

## 4. 有机物的测定

在强碱性溶液中,过量  $KMnO_{4}$  能定量地氧化某些有机物。例如, $KMnO_{4}$  与甲酸的反应为

$$
\mathrm{HCOO} ^ {-} + 2 \mathrm{MnO} _ {4} ^ {-} + 3 \mathrm{OH} ^ {-} \longrightarrow \mathrm{CO} _ {3} ^ {2 -} + 2 \mathrm{MnO} _ {4} ^ {2 -} + 2 \mathrm{H} _ {2} \mathrm{O}
$$

待反应完成后,将溶液酸化,用还原剂标准溶液(亚铁离子标准溶液)滴定溶液中所有的高价态的锰,使之还原为 Mn(Ⅱ),计算出消耗的还原剂的物质的量。用同样方法,测出反应前一定量碱性  $KMnO_{4}$  溶液相当于还原剂的物质的量,根据二者之差即可计算出甲酸的含量。用此法还可测定葡萄糖、酒石酸、柠檬酸、甲醛等的含量。

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 若将溶液连同沉淀放置过夜以进行陈化,则不必保温,但对 Mg 含量高的试样,陈化不宜过久,以免发生 Mg 后沉淀。</span></small>

## 5. 水样中化学需氧量(COD)的测定

$\mathrm{COD}^{\text{①}}$ 是量度水体受还原性物质②污染程度的综合性指标。它是指水体中还原性物质所消耗的氧化剂的量，换算成氧的质量浓度（以 $\mathrm{mg}\cdot \mathrm{L}^{-1}$ 计）。测定时在水样中加入 $\mathrm{H}_2\mathrm{SO}_4$ 及一定量且过量的 $\mathrm{KMnO_4}$ 溶液，置沸水浴中加热，使其中的还原性物质氧化。用一定量且过量的 $\mathrm{Na_2C_2O_4}$ 溶液还原剩余的 $\mathrm{KMnO_4}$，再以 $\mathrm{KMnO_4}$ 标准溶液返滴定剩余的 $\mathrm{Na_2C_2O_4}$ 。本法适用于地表水、地下水、饮用水和生活污水中 COD 的测定。$\mathrm{Cl^-}$ 对此法有干扰，可用 $\mathrm{Ag_2SO_4}$ 予以除去，含 $\mathrm{Cl^-}$ 高的工业废水中 COD 的测定，要采用 $\mathrm{K_2Cr_2O_7}$ 法（见下节）。

以 C 代表水中还原性物质, 反应式为

$$
\begin{array}{l} 4 \mathrm{MnO} _ {4} ^ {-} + 5 \mathrm{C} + 1 2 \mathrm{H} ^ {+} \longrightarrow 4 \mathrm{Mn} ^ {2 +} + 5 \mathrm{CO} _ {2} \uparrow + 6 \mathrm{H} _ {2} \mathrm{O} \\ 2 \mathrm{MnO} _ {4} ^ {-} + 5 \mathrm{C} _ {2} \mathrm{O} _ {4} ^ {2 -} + 1 6 \mathrm{H} ^ {+} \longrightarrow 4 \mathrm{Mn} ^ {2 +} + 1 0 \mathrm{CO} _ {2} \uparrow + 8 \mathrm{H} _ {2} \mathrm{O} \\ \end{array}
$$

此法必须严格控制加热和溶液沸腾的时间,这是因为  $KMnO_{4}$  在酸性水溶液中沸腾时不够稳定。

## § 6-7 重铬酸钾法

## 概述

$K_{2}Cr_{2}O_{7}$  在酸性条件下与还原剂作用, $Cr_{2}O_{7}^{2-}$  得到 6 个电子而被还原成  $Cr^{3+}$ :

$$
\mathrm{Cr} _ {2} \mathrm{O} _ {7} ^ {2 -} + 1 4 \mathrm{H} ^ {+} + 6 \mathrm{e} ^ {-} = 2 \mathrm{Cr} ^ {3 +} + 7 \mathrm{H} _ {2} \mathrm{O} \quad \varphi^ {\ominus} = 1. 3 3 \mathrm{V}
$$

可见， $K_{2}Cr_{2}O_{7}$  的氧化能力比  $KMnO_{4}$  稍弱些，但它仍是一种较强的氧化剂。用重铬酸钾法（potassium dichromate method）能测定许多无机物和有机物。此法只能在酸性条件下使用，它的应用范围比高锰酸钾法窄些。它具有如下的优点:

(1) $K_{2}Cr_{2}O_{7}$ 易于提纯,可以准确称取一定质量干燥纯净的 $K_{2}Cr_{2}O_{7}$ ,直接配制成一定浓度的标准溶液,不必再进行标定。
(2)  $K_{2}Cr_{2}O_{7}$  溶液相当稳定, 只要保存在密闭容器中, 浓度可长期保持不变。
(3) 在  $1 \, mol \cdot L^{-1} \, HCl$  溶液中，在室温下不受  $Cl^{-}$ 还原作用的影响，可在 HCl

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① COD 为 chemical oxygen demand 的简称。用 KMnO$_{4}$ 法测定时称为 COD$_{Mn}$ 或“高锰酸盐指数”。</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 还原性物质主要有各种有机物（如有机酸、腐殖酸、脂肪酸、糖类化合物、可溶性淀粉等），以及还原性无机物质（如亚硝酸盐、亚铁盐、硫化物等）。</span></small>

溶液中进行滴定。

重铬酸钾法也有直接法和间接法之分。对一些有机试样，常在其  $H_{2}SO_{4}$  溶液中加入过量  $K_{2}Cr_{2}O_{7}$  标准溶液，加热至一定温度，冷却后稀释，再用  $Fe^{2+}$ （一般用硫酸亚铁铵）标准溶液返滴定。这种间接方法可以用于电镀液中有机物的测定 $^{①}$ 。

应用  $K_{2}Cr_{2}O_{7}$  标准溶液进行滴定时, 常用氧化还原指示剂, 如二苯胺磺酸钠或邻苯氨基苯甲酸等。

应该指出， $K_{2}Cr_{2}O_{7}$  有毒，使用时应注意废液的处理，以免污染环境。

## 应用示例

## 1. 铁的测定

重铬酸钾法测定铁是利用下列反应:

$$
6 \mathrm{Fe} ^ {2 +} + \mathrm{Cr} _ {2} \mathrm{O} _ {7} ^ {2 -} + 1 4 \mathrm{H} ^ {+} = 6 \mathrm{Fe} ^ {3 +} + 2 \mathrm{Cr} ^ {3 +} + 7 \mathrm{H} _ {2} \mathrm{O}
$$

试样(铁矿石等)一般用 HCl 溶液加热分解。在热的浓 HCl 溶液中, 将铁还原为亚铁, 然后用  $K_{2}Cr_{2}O_{7}$  标准溶液滴定。铁的还原方法除用  $SnCl_{2}$  还原外, 也采用  $SnCl_{2} + TiCl_{3}$  还原(无汞测铁法)。与高锰酸钾法测定铁相比, 两种方法在测定步骤上有如下不同之处:

（1）重铬酸钾的电极电位与氯的电极电位相近，因此在 HCl 溶液中进行滴定时，不会因氧化 Cl⁻ 而发生误差，因而滴定时不需加入 MnSO₄。
（2）滴定时需要采用氧化还原指示剂，如用二苯胺磺酸钠作指示剂。终点时溶液由绿色 $\left(\mathrm{Cr}^{3+}\right.$ 的颜色)突变为紫色或紫蓝色。已知二苯胺磺酸钠变色时的 $\varphi_{\ln}^{\ominus'}=0.84\ V$ （表6-2）。如 $Fe^{3+}/Fe^{2+}$ 电对按 $\varphi_{Fe^{3+}/Fe^{2+}}^{\ominus'}=0.68\ V$ 计算，则滴定至99.9%时的电极电位为

$$
\begin{array}{l} \varphi = \varphi_ {\mathrm{Fe} ^ {3 +} / \mathrm{Fe} ^ {2 +}} ^ {\ominus^ {\prime}} + 0. 0 5 9 \mathrm{V} \lg \frac {c _ {\mathrm{Fe(III)}}}{c _ {\mathrm{Fe(II)}}} \\ = 0. 6 8 \mathrm{V} + 0. 0 5 9 \mathrm{V} \lg \frac {9 9 . 9}{0 . 1} \\ = 0. 8 6 \mathrm{V} \\ \end{array}
$$

可见,当滴定进行至99.9%时,电极电位已超过指示剂变色的电位(>0.84 V),滴定终点将过早到达。为了减少终点误差,需要在试液中加入 $H_{3}PO_{4}$ ,使 $Fe^{3+}$ 生成无色的稳定  $\mathrm{Fe}(\mathrm{PO}_{4})_{2}^{3-}$  配位阴离子，这样既消除了  $Fe^{3+}$  的黄色影响，又降低了  $Fe^{3+}/Fe^{2+}$  电对的电极电位。例如，在  $1\ mol\cdot L^{-1}\ HCl$  与  $0.25\ mol\cdot L^{-1}\ H_{3}PO_{4}$  溶液中  $\varphi_{Fe^{3+}/Fe^{2+}}^{\ominus'} = 0.51\ V$ ，从而避免了过早氧化指示剂。

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 电镀液中若含无机酸和盐类,要测定其中的有机酸(如苯甲酸、柠檬酸等),就不能用酸碱滴定法进行滴定。如用重铬酸钾法,则可快速测定。</span></small>

## 2. 水样中化学需氧量的测定

在酸性介质中以  $K_{2}Cr_{2}O_{7}$  为氧化剂，测定水样中化学需氧量的方法记作  $COD_{Cr}$ 。反应式为

$$
2 \mathrm{Cr} _ {2} \mathrm{O} _ {7} ^ {2 -} + 3 \mathrm{C} + 1 6 \mathrm{H} ^ {+} \longrightarrow 4 \mathrm{Cr} ^ {3 +} + 3 \mathrm{CO} _ {2} \uparrow + 8 \mathrm{H} _ {2} \mathrm{O}
$$

该式表明  $2 \, mol \, Cr_{2}O_{7}^{2-}$  与 3 mol C 及 3 mol  $O_{2}$  转移电子数 (12 mol) 相当，则

$$
n _ {\mathrm{O} _ {2}} = \frac {3}{2} n _ {\mathrm{Cr} _ {2} \mathrm{O} _ {7} ^ {2 -}}
$$

## § 6-8 碘量法

## 概述

碘量法（iodometric methods）是利用  $I_{2}$  的氧化性和  $I^{-}$ 的还原性来进行滴定的分析方法。其半反应为

$$
\mathrm{I} _ {2} + 2 \mathrm{e} ^ {-} \rightleftharpoons 2 \mathrm{I} ^ {-}
$$

由于固体  $I_{2}$  在水中的溶解度很小 (0.00133 mol·L $^{-1}$ )，故实际应用时通常将  $I_{2}$  溶解在 KI 溶液中，此时  $I_{2}$  在溶液中以  $I_{3}^{-}$ 形式存在:

$$
\mathrm{I} _ {2} + \mathrm{I} ^ {-} \rightleftharpoons \mathrm{I} _ {3} ^ {-}
$$

半反应为

$$
\mathrm{I} _ {3} ^ {-} + 2 \mathrm{e} ^ {-} \rightleftharpoons 3 \mathrm{I} ^ {-} \quad \varphi_ {\mathrm{I} _ {3} ^ {-} / 3 \mathrm{I} ^ {-}} ^ {\ominus^ {\prime}} = 0. 5 3 4 \mathrm{V}
$$

但为方便起见， $I_{3}^{-}$ 一般仍简写为 $I_{2}$ 。

由 $\mathrm{I}_2 / 2\mathrm{I}^-$ 电对的条件电极电位或标准电极电位可见， $\mathrm{I}_2$ 是一种较弱的氧化剂，能与较强的还原剂[如 $\mathrm{Sn(II)}$ 、Sb(III)、 $\mathrm{As_2O_3}$ 、 $\mathrm{S}^{2 - }$ 、 $\mathrm{SO}_3^{2 - }$ 等]作用，例如:

$$
\mathrm{I} _ {2} + \mathrm{SO} _ {2} + 2 \mathrm{H} _ {2} \mathrm{O} = 2 \mathrm{I} ^ {-} + \mathrm{SO} _ {4} ^ {2 -} + 4 \mathrm{H} ^ {+}
$$

因此,可用  $I_{2}$  标准溶液直接滴定这类还原性物质,这种方法称为直接碘量法 (direct iodimetry)。另一方面, $I^{-}$ 作为一中等强度的还原剂,能被一般氧化剂(如  $K_{2}Cr_{2}O_{7}$ 、 $KMnO_{4}$ 、 $H_{2}O_{2}$ 、 $KIO_{3}$  等)定量氧化而析出  $I_{2}$ ,例如:

$$
2 \mathrm{MnO} _ {4} ^ {-} + 1 0 \mathrm{I} ^ {-} + 1 6 \mathrm{H} ^ {+} = 2 \mathrm{Mn} ^ {2 +} + 5 \mathrm{I} _ {2} + 8 \mathrm{H} _ {2} \mathrm{O}
$$

析出的  $I_{2}$  可用还原剂  $Na_{2}S_{2}O_{3}$  标准溶液滴定:

$$
\mathrm{I} _ {2} + 2 \mathrm{S} _ {2} \mathrm{O} _ {3} ^ {2 -} = 2 \mathrm{I} ^ {-} + \mathrm{S} _ {4} \mathrm{O} _ {6} ^ {2 -}
$$

因而可间接测定氧化性物质,这种方法称为间接碘量法(indirect iodimetry)。

直接碘量法的基本反应为

$$
\mathrm{I} _ {2} + 2 \mathrm{e} ^ {-} \rightleftharpoons 2 \mathrm{I} ^ {-}
$$

由于  $I_{2}$  的氧化能力不强, 能被  $I_{2}$  氧化的物质有限, 而且受溶液中  $H^{+}$ 浓度的影响较大, 所以直接碘量法的应用受到一定的限制。

但是,凡能与 KI 作用定量地析出  $I_{2}$  的氧化性物质及能与过量  $I_{2}$  在碱性介质中作用的有机物质 $^{①}$ ,都可用间接碘量法测定。间接碘量法的基本反应为

$$
\begin{array}{l} 2 \mathrm{I} ^ {-} - 2 \mathrm{e} ^ {-} = \mathrm{I} _ {2} \\ \mathrm{I} _ {2} + 2 \mathrm{S} _ {2} \mathrm{O} _ {3} ^ {2 -} = \mathrm{S} _ {4} \mathrm{O} _ {6} ^ {2 -} + 2 \mathrm{I} ^ {-} \\ \end{array}
$$

$I_{2}$  与硫代硫酸钠定量反应生成连四硫酸钠 $\left(\mathrm{Na}_{2}\mathrm{S}_{4}\mathrm{O}_{6}\right)$ 。

应该注意, $I_{2}$  和  $Na_{2}S_{2}O_{3}$  的反应须在中性或弱酸性 $^{②}$ 溶液中进行。因为在碱性溶液中,会同时发生如下反应:

$$
\mathrm{Na} _ {2} \mathrm{S} _ {2} \mathrm{O} _ {3} + 4 \mathrm{I} _ {2} + 1 0 \mathrm{NaOH} = 2 \mathrm{Na} _ {2} \mathrm{SO} _ {4} + 8 \mathrm{NaI} + 5 \mathrm{H} _ {2} \mathrm{O}
$$

而使氧化还原过程复杂化。而且在较强的碱性溶液中， $I_{2}$ 会发生歧化反应:

$$
3 \mathrm{I} _ {2} + 6 \mathrm{OH} ^ {-} = \mathrm{IO} _ {3} ^ {-} + 5 \mathrm{I} ^ {-} + 3 \mathrm{H} _ {2} \mathrm{O}
$$

会给测定带来误差。

如果需要在弱碱性溶液中滴定  $I_{2}$ ，应用  $Na_{3}AsO_{3}$  代替  $Na_{2}S_{2}O_{3}$ 。

因为  $I_{2}$  具有挥发性, 容易挥发损失;  $I^{-}$ 在酸性溶液中易被空气中氧所氧化:

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">①例如，甲醛在碱性溶液中被过量 $I_{2}$ 氧化为甲酸盐:</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">$\mathrm{I}_{2} + \mathrm{HCHO} + 3\mathrm{OH}^{-} \rightleftharpoons \mathrm{HCOO}^{-} + 2\mathrm{H}_{2}\mathrm{O} + 2\mathrm{I}^{-}$</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">反应完全后以 HCl 酸化, 然后用  $Na_{2}S_{2}O_{3}$  标准溶液滴定过量的  $I_{2}$  。在碱性溶液中,  $I_{2}$  虽可发生歧化反应生成  $IO_{3}^{-}$  和  $I^{-}$ , 但在酸化后仍将重新析出  $I_{2}$ :</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">$6\mathrm{H}^{+} + \mathrm{IO}_{3}^{-} + 5\mathrm{I}^{-} = 3\mathrm{I}_{2} + 3\mathrm{H}_{2}\mathrm{O}$</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">② 在较强酸性溶液中  $Na_{2}S_{2}O_{3}$  易分解，因此在较强酸性溶液中滴定时应注意搅拌，不使  $Na_{2}S_{2}O_{3}$  局部过浓，以减少  $Na_{2}S_{2}O_{3}$  分解所造成的误差。</span></small>

$$
4 \mathrm{I} ^ {-} + 4 \mathrm{H} ^ {+} + \mathrm{O} _ {2} = 2 \mathrm{I} _ {2} + 2 \mathrm{H} _ {2} \mathrm{O}
$$

此反应在中性溶液中进行极慢,但随溶液中  $H^{+}$ 浓度增加而加快,若直接受阳光照射,反应速率增加更快。所以碘量法一般在中性或弱酸性溶液中及低温(<25℃)下进行滴定。 $I_{2}$  溶液应保存于棕色密闭的容器中。在间接碘量法中,氧化析出的  $I_{2}$  必须立即进行滴定,滴定最好在碘量瓶中进行。为了减少  $I^{-}$ 与空气的接触,滴定时不应剧烈摇荡。

碘量法的终点常用淀粉指示剂来确定。在有少量  $I^{-}$ 存在下， $I_{2}$  与淀粉反应形成蓝色吸附配合物，根据蓝色的出现或消失来指示终点。在室温及少量  $\Gamma (\geqslant 0.001 \, \text{mol} \cdot \text{L}^{-1})$  存在下，该反应的灵敏度为  $[I_{2}] = 0.5 \sim 1 \times 10^{-5} \, \text{mol} \cdot \text{L}^{-1}$ ，无  $I^{-}$ 时反应的灵敏度降低。反应的灵敏度还随溶液温度升高而降低（50℃时的灵敏度只有25℃时的1/10）。乙醇及甲醇的存在均降低其灵敏度（醇含量超过50%的溶液不产生蓝色，小于5%的无影响）。

淀粉溶液应用新鲜配制的,若放置过久,则与  $I_{2}$  形成的配合物不呈蓝色而呈紫红色。这种紫红色吸附配合物在用  $Na_{2}S_{2}O_{3}$  滴定时褪色慢,终点不敏锐。

碘量法用的标准溶液主要有硫代硫酸钠和碘标准溶液两种,分述如下。

## 硫代硫酸钠标准溶液

硫代硫酸钠 $\left(\mathrm{Na}_{2}\mathrm{S}_{2}\mathrm{O}_{3}\cdot5\mathrm{H}_{2}\mathrm{O}\right)$ 一般都含有少量杂质，如 $S、Na_{2}SO_{3}、Na_{2}SO_{4}、Na_{2}CO_{3}、NaCl$ 等，同时还容易风化、潮解，因此不能直接配制成准确浓度的溶液，只能先配制成近似浓度的溶液，然后再标定。

$Na_{2}S_{2}O_{3}$  溶液浓度不稳定,容易改变,主要有以下几点原因:

(1) 溶解的  $CO_{2}$  的作用 在稀酸 (pH<4.6) 溶液中含有  $CO_{2}$  时, 会促使  $Na_{2}S_{2}O_{3}$  分解:

$$
\mathrm{Na} _ {2} \mathrm{S} _ {2} \mathrm{O} _ {3} + \mathrm{H} _ {2} \mathrm{CO} _ {3} = \mathrm{NaHCO} _ {3} + \mathrm{NaHSO} _ {3} + \mathrm{S} \downarrow
$$

此分解作用一般在配成溶液的最初十天内发生。

(2) 空气中  $O_{2}$  的作用

$$
2 \mathrm{Na} _ {2} \mathrm{S} _ {2} \mathrm{O} _ {3} + \mathrm{O} _ {2} = 2 \mathrm{Na} _ {2} \mathrm{SO} _ {4} + 2 \mathrm{S} \downarrow
$$

(3) 细菌的作用

$$
\mathrm{Na} _ {2} \mathrm{S} _ {2} \mathrm{O} _ {3} \xrightarrow {\mathrm{细菌}} \mathrm{Na} _ {2} \mathrm{SO} _ {3} + \mathrm{S} \downarrow
$$

此作用是使  $Na_{2}S_{2}O_{3}$  分解的主要原因。

因此，配制  $Na_{2}S_{2}O_{3}$  溶液时，为了赶去水中的  $CO_{2}$  和杀死细菌，应用新煮沸并冷却了的蒸馏水,加入少量  $\mathrm{Na_{2}CO_{3}}$  (约 0.02%) 使溶液呈微碱性,有时为了避免细菌的作用,加入少量  $\mathrm{HgI_{2}(10\ mg\cdot L^{-1})}$  。为了避免日光促进  $Na_{2}S_{2}O_{3}$  的分解,溶液应保存在棕色瓶中,放置暗处,经 8\~14 天再标定。长期保存的溶液,隔 1\~2 月标定一次,若发现溶液变浑,应弃去重配。

标定  $Na_{2}S_{2}O_{3}$  溶液的基准物质有纯碘、纯铜、 $KIO_{3}$ 、 $KBrO_{3}$ 、 $K_{2}Cr_{2}O_{7}$ 、 $K_{3}[Fe(CN)_{6}]$  等。这些物质除纯碘外，都能与KI反应而析出  $I_{2}$ :

$$
\mathrm{IO} _ {3} ^ {-} + 5 \mathrm{I} ^ {-} + 6 \mathrm{H} ^ {+} = 3 \mathrm{I} _ {2} + 3 \mathrm{H} _ {2} \mathrm{O}
$$

$$
\mathrm{BrO} _ {3} ^ {-} + 6 \mathrm{I} ^ {-} + 6 \mathrm{H} ^ {+} = 3 \mathrm{I} _ {2} + 3 \mathrm{H} _ {2} \mathrm{O} + \mathrm{Br} ^ {-}
$$

$$
\mathrm{Cr} _ {2} \mathrm{O} _ {7} ^ {2 -} + 6 \mathrm{I} ^ {-} + 1 4 \mathrm{H} ^ {+} = 2 \mathrm{Cr} ^ {3 +} + 3 \mathrm{I} _ {2} + 7 \mathrm{H} _ {2} \mathrm{O}
$$

$$
2 \left[ \mathrm{Fe} (\mathrm{CN}) _ {6} \right] ^ {3 -} + 2 \mathrm{I} ^ {-} = 2 \left[ \mathrm{Fe} (\mathrm{CN}) _ {6} \right] ^ {4 -} + \mathrm{I} _ {2}
$$

$$
2 \mathrm{Cu} ^ {2 +} + 4 \mathrm{I} ^ {-} = 2 \mathrm{CuI} \downarrow + \mathrm{I} _ {2}
$$

析出的  $I_{2}$  用  $Na_{2}S_{2}O_{3}$  标准溶液滴定: $2S_{2}O_{3}^{2-} + I_{2} = S_{4}O_{6}^{2-} + 2I^{-}$ 。这些标定方法是间接碘量法的应用。标定时应注意以下几点:

（1）基准物质（如  $K_{2}Cr_{2}O_{7}$ ）与KI反应时，溶液的酸度越大，反应速率越快，但酸度太大时， $I^{-}$ 容易被空气中的  $O_{2}$  氧化，所以在开始滴定时，溶液中  $[H^{+}]$  一般以0.8\~1.0 mol·L $^{-1}$ 为宜。

(2) $\mathrm{K}_{2} \mathrm{Cr}_{2} \mathrm{O}_{7}$ 与 KI 的反应速率较慢, 应将溶液在暗处放置一定时间 (5 min), 待反应完全后再以 $\mathrm{Na}_{2} \mathrm{~S}_{2} \mathrm{O}_{3}$ 溶液滴定。$\mathrm{KIO}_{3}$ 与 KI 的反应速率快, 不需要放置。

（3）在以淀粉作指示剂时，应先以  $Na_{2}S_{2}O_{3}$  溶液滴定至溶液呈浅黄色（大部分  $I_{2}$  已作用），然后加入淀粉溶液，用  $Na_{2}S_{2}O_{3}$  溶液继续滴定至蓝色恰好消失，即为终点。淀粉指示剂若加入太早，则大量的  $I_{2}$  与淀粉结合成蓝色物质，这一部分碘就不容易与  $Na_{2}S_{2}O_{3}$  反应，因而使滴定发生误差。

滴定至终点后,再经过几分钟,溶液又会出现蓝色,这是由于空气氧化I所引起的。

## 碘标准溶液

用升华法制得的纯碘,可以直接配制标准溶液。但通常是用市售的纯碘先配制成近似浓度的溶液,然后再进行标定。

由于碘几乎不溶于水,但能溶于KI溶液,所以配制溶液时应加入过量KI。

碘溶液应避免与橡胶等有机物接触,也要防止见光、遇热,否则浓度将发生变化。

标准碘溶液的浓度,可借与已知浓度的  $Na_{2}S_{2}O_{3}$  标准溶液比较求得。也可用  $As_{2}O_{3}$  (俗名砒霜, 剧毒!) 作基准物质来标定。 $As_{2}O_{3}$  难溶于水, 但易溶于碱性溶液中, 生成亚砷酸盐:

$$
\mathrm{As} _ {2} \mathrm{O} _ {3} + 6 \mathrm{OH} ^ {-} = 2 \mathrm{AsO} _ {3} ^ {3 -} + 3 \mathrm{H} _ {2} \mathrm{O}
$$

亚砷酸与碘的反应是可逆的:

$$
\mathrm{H} _ {3} \mathrm{AsO} _ {3} + \mathrm{I} _ {2} + \mathrm{H} _ {2} \mathrm{O} \rightleftharpoons \mathrm{H} _ {3} \mathrm{AsO} _ {4} + 2 \mathrm{I} ^ {-} + 2 \mathrm{H} ^ {+}
$$

反应应在微碱性溶液中(加入  $NaHCO_{3}$  使溶液的 pH≈8)进行。

## 应用示例

## 1. 硫化钠总还原能力的测定

在弱酸性溶液中， $I_{2}$  能氧化  $H_{2}S$ :

$$
\mathrm{H} _ {2} \mathrm{S} + \mathrm{I} _ {2} = \mathrm{S} \downarrow + 2 \mathrm{H} ^ {+} + 2 \mathrm{I} ^ {-}
$$

这是用直接碘量法测定硫化物。为了防止  $S^{2-}$  在酸性条件下生成  $H_{2}S$  而损失，在测定时应用移液管加硫化钠试液于过量酸性碘溶液中，反应完毕后，再用  $Na_{2}S_{2}O_{3}$  标准溶液回滴多余的碘。硫化钠中常含有  $Na_{2}SO_{3}$  及  $Na_{2}S_{2}O_{3}$  等还原性物质，它们也与  $I_{2}$  作用，因此测定结果实际上是硫化钠的总还原能力。

其它能与酸作用生成  $H_{2}S$  的试样（如某些含硫的矿石，石油和废水中的硫化物，钢铁中的硫，以及有机物中的硫等，都可使其转化为  $H_{2}S$ ），可用镉盐或锌盐的氨溶液吸收它们与酸反应时生成的  $H_{2}S$ ，然后用碘量法测定其中的含硫量。

## 2. 硫酸铜中铜的测定

二价铜盐与I⁻的反应如下:

$$
2 \mathrm{Cu} ^ {2 +} + 4 \mathrm{I} ^ {-} = 2 \mathrm{CuI} \downarrow + 2 \mathrm{I} _ {2}
$$

析出的碘用  $Na_{2}S_{2}O_{3}$  标准溶液滴定, 就可计算出铜的含量。

上述反应是可逆的,为了促使反应实际上趋于完全,必须加入过量的 KI。由于 CuI 沉淀强烈地吸附 I₂,会使测定结果偏低。

如果加入 KSCN, 使 CuI 转化为溶解度更小的 CuSCN 沉淀:

$$
\mathrm{CuI+KSCN} = \mathrm{CuSCN} \downarrow + \mathrm{KI}
$$

则不仅可以释放出被 CuI 吸附的  $I_{2}$ ，而且反应时再生出来的  $I^{-}$ 可与未作用的  $Cu^{2+}$  反应。这样，就可以使用较少的 KI 而能使反应进行得更完全。但是 KSCN 只能在接近终点时加入，否则  $SCN^{-}$ 可能被氧化而使结果偏低。

为了防止铜盐水解，反应必须在酸性溶液中进行（一般控制 $\mathrm{pH} = 3\sim 4$）。酸度过低,反应速率慢,终点拖长;酸度过高,则 $\mathrm{I}^{-}$ 被空气氧化为 $\mathrm{I}_{2}$ 的反应被 $\mathrm{Cu}^{2+}$ 催化而加速,使结果偏高。又因大量 $\mathrm{Cl}^{-}$ 与 $\mathrm{Cu}^{2+}$ 配位,因此应用 $\mathrm{H}_{2} \mathrm{SO}_{4}$ 而不用 HCl(少量 HCl 不干扰)溶液。

矿石(铜矿等)、合金、炉渣或电镀液中的铜,也可应用碘量法测定。对于固体试样,可选用适当的溶剂溶解后,再用上述方法测定。但应注意防止其它共存离子的干扰。例如,试样常含有 $Fe^{3+}$ ,由于 $Fe^{3+}$ 能氧化 $I^{-}$ :

$$
2 \mathrm{Fe} ^ {3 +} + 2 \mathrm{I} ^ {-} = 2 \mathrm{Fe} ^ {2 +} + \mathrm{I} _ {2}
$$

故它干扰铜的测定。若加入  $NH_{4}HF_{2}$ ，可使  $Fe^{3+}$  生成稳定的  $FeF_{6}^{3-}$  配位离子，使  $Fe^{3+}/Fe^{2+}$  电对的电极电位降低，从而可防止  $Fe^{3+}$  氧化  $I^{-}$ 。 $NH_{4}HF_{2}$  还可控制溶液的酸度，使 pH 为 3\~4。

## 3. 漂白粉中有效氯的测定

漂白粉的主要成分是 CaCl(OCl)，其它还有  $CaCl_{2}$ 、 $\mathrm{Ca(ClO_{3})_{2}}$  及 CaO 等。漂白粉的质量以有效氯（能释放出来的氯量）来衡量，用 Cl 的质量分数表示。

测定漂白粉中的有效氯时,使试样溶于稀  $H_{2}SO_{4}$  溶液中,加过量 KI,反应生成的  $I_{2}$  用  $Na_{2}S_{2}O_{3}$  标准溶液滴定,反应为

$$
\begin{array}{l} \mathrm{ClO} ^ {-} + 2 \mathrm{I} ^ {-} + 2 \mathrm{H} ^ {+} = \mathrm{I} _ {2} + \mathrm{Cl} ^ {-} + \mathrm{H} _ {2} \mathrm{O} \\ \mathrm{ClO} _ {2} ^ {-} + 4 \mathrm{I} ^ {-} + 4 \mathrm{H} ^ {+} = 2 \mathrm{I} _ {2} + \mathrm{Cl} ^ {-} + 2 \mathrm{H} _ {2} \mathrm{O} \\ \mathrm{ClO} _ {3} ^ {-} + 6 \mathrm{I} ^ {-} + 6 \mathrm{H} ^ {+} = 3 \mathrm{I} _ {2} + \mathrm{Cl} ^ {-} + 3 \mathrm{H} _ {2} \mathrm{O} \\ \end{array}
$$

## 4. 有机物的测定

对于能被碘直接氧化的物质,只要反应速率足够快,就可用直接碘量法进行测定(如抗坏血酸、巯基乙酸、四乙基铅及安乃近药物等)。抗坏血酸(即维生素C)是生物体中不可缺少的维生素之一,它具有抗坏血病的功能,也是衡量蔬菜、水果品质的常用指标之一。抗坏血酸分子中的烯醇基具有较强的还原性,能被 $I_{2}$ 定量氧化成二酮基:

$$
\mathrm{C} _ {6} \mathrm{H} _ {8} \mathrm{O} _ {6} + \mathrm{I} _ {2} = \mathrm{C} _ {6} \mathrm{H} _ {6} \mathrm{O} _ {6} + 2 \mathrm{HI}
$$

用直接碘量法可滴定抗坏血酸。从反应式看在碱性溶液中有利于反应向右进行,但碱性条件会使抗坏血酸被空气中氧所氧化,也造成 $I_{2}$ 的歧化反应。

间接碘量法更广泛地应用于有机物的测定中。例如，在葡萄糖的碱性试液中，加入一定量且过量的  $I_{2}$  标准溶液，葡萄糖被  $I_{2}$  氧化后的反应为

$$
\begin{array}{l} \mathrm{I} _ {2} + 2 \mathrm{OH} ^ {-} = \mathrm{IO} ^ {-} + \mathrm{I} ^ {-} + \mathrm{H} _ {2} \mathrm{O} \\ \mathrm{CH} _ {2} \mathrm{OH} (\mathrm{CHOH}) _ {4} \mathrm{CHO} + \mathrm{IO} ^ {-} + \mathrm{OH} ^ {-} = \mathrm{CH} _ {2} \mathrm{OH} (\mathrm{CHOH}) _ {4} \mathrm{COO} ^ {-} + \mathrm{I} ^ {-} + \mathrm{H} _ {2} \mathrm{O} \\ \end{array}
$$

碱液中剩余的  $IO^{-}$ ，歧化为  $IO_{3}^{-}$ 及  $I^{-}$ :

$$
3 \mathrm{IO} ^ {-} = \mathrm{IO} _ {3} ^ {-} + 2 \mathrm{I} ^ {-}
$$

溶液酸化后又析出  $I_{2}$ :

$$
\mathrm{IO} _ {3} ^ {-} + 5 \mathrm{I} ^ {-} + 6 \mathrm{H} ^ {+} = 3 \mathrm{I} _ {2} + 3 \mathrm{H} _ {2} \mathrm{O}
$$

最后以  $Na_{2}S_{2}O_{3}$  标准溶液滴定析出的  $I_{2}$ 。

## 费休法测定微量水分

卡尔·费休(Karl Fisher)于1935年提出的用碘量法测定微量水分的方法,长期以来被广泛应用于无机物和有机物中水分的测定。近年来,虽可用气相色谱法测定水分,但对难于汽化物质中的微量水分,费休法仍为较好而灵敏的测定方法。

费休法的基本原理是利用  $I_{2}$  氧化  $SO_{2}$  时, 需要定量的水参加反应:

$$
\mathrm{SO} _ {2} + \mathrm{I} _ {2} + 2 \mathrm{H} _ {2} \mathrm{O} \rightleftharpoons \mathrm{H} _ {2} \mathrm{SO} _ {4} + 2 \mathrm{HI}
$$

但此反应是可逆的,要使反应向右进行,需要加入适当的碱性物质以中和反应后生成的酸。采用吡啶 $\left(\mathrm{C}_{5}\mathrm{H}_{5}\mathrm{N}\right)$ 作溶剂可满足此要求,此时反应进行如下:

$$
\mathrm{C} _ {5} \mathrm{H} _ {5} \mathrm{N} \cdot \mathrm{I} _ {2} + \mathrm{C} _ {5} \mathrm{H} _ {5} \mathrm{N} \cdot \mathrm{SO} _ {2} + \mathrm{C} _ {5} \mathrm{H} _ {5} \mathrm{N} + \mathrm{H} _ {2} \mathrm{O} \longrightarrow 2 \mathrm{C} _ {5} \mathrm{H} _ {5} \mathrm{N} \begin{array}{c} \mathrm{H} \\ | \\ \mathrm{I} \end{array} + \begin{array}{c} \mathrm{SO} _ {2} \\ | \\ \mathrm{O} \end{array}
$$

生成的硫酸吡啶很不稳定,能与水发生副反应,消耗一部分水而干扰测定:

$$
\mathrm{C} _ {5} \mathrm{H} _ {5} \mathrm{N} \begin{array}{c} \mathrm{SO} _ {2} \\ | \\ \mathrm{O} \end{array} + \mathrm{H} _ {2} \mathrm{O} \longrightarrow \mathrm{C} _ {5} \mathrm{H} _ {5} \mathrm{N} \begin{array}{c} \mathrm{H} \\ | \\ \mathrm{SO} _ {4} \mathrm{H} \end{array}
$$

若有甲醇存在,则硫酸吡啶可生成稳定的甲基硫酸氢吡啶:

$$
\mathrm{C} _ {5} \mathrm{H} _ {5} \mathrm{N} \begin{array}{c} \mathrm{SO} _ {2} \\ \mathrm{O} \end{array} + \mathrm{CH} _ {3} \mathrm{OH} \longrightarrow \mathrm{C} _ {5} \mathrm{H} _ {5} \mathrm{N} \begin{array}{c} \mathrm{H} \\ \mathrm{SO} _ {4} \cdot \mathrm{CH} _ {3} \end{array}
$$

使反应能顺利地向右进行。

由上述可知,滴定时的标准溶液是含  $I_{2}$ 、 $SO_{2}$ 、 $C_{5}H_{5}N$  及  $CH_{3}OH$  的混合溶液。

此溶液称为费休试剂。

费休试剂具有  $I_{2}$  的棕色,与  $H_{2}O$  反应时,棕色立即褪去,当溶液中出现棕色时,即到达滴定的终点。对于微量水分的测定,根据颜色判断终点不够灵敏,最常使用电化学方法来指示终点。

此法不仅可用于水分测定,而且根据反应中生成或消耗的水分量,也可用来间接测定某些有机官能团。

费休法主要优点是应用范围广,测定速度快,缺点是试剂不稳定,标准溶液对水的滴定度下降较快。最近提出的改进试剂是在其它成分不变的情况下,用乙二醇单甲醚代替甲醇,这就扩大了试剂的适用范围,减少了有干扰的副反应。

## § 6-9 其它氧化还原滴定法

## 硫酸铈法

硫酸铈法( cerium sulphate method)是使用  $\mathrm{Ce(SO_{4})_{2}}$  作氧化剂的滴定法。

硫酸高铈  $\mathrm{Ce(SO_{4})_{2}}$  是一种强氧化剂，但要在酸度较高的溶液中使用，因在酸度较低的溶液中  $Ce^{4+}$  易水解。 $Ce^{4+}/Ce^{3+}$  电对的电极电位决定于酸的浓度和阴离子的种类（见附录九）。因为在  $HClO_{4}$  中  $Ce^{4+}$  不形成配合物，在其它酸中  $Ce^{4+}$  都可能与相应的阴离子（如  $Cl^{-}$  和  $SO_{4}^{2-}$  等）形成配合物，所以在分析上  $\mathrm{Ce(SO_{4})_{2}}$  在  $HClO_{4}$  或  $HNO_{3}$  溶液中比在  $H_{2}SO_{4}$  溶液中使用得更为广泛。

在  $H_{2}SO_{4}$  介质中， $\mathrm{Ce(SO_{4})_{2}}$  的条件电极电位介于  $KMnO_{4}$  与  $K_{2}Cr_{2}O_{7}$  之间，能用  $KMnO_{4}$  法测定的物质，一般也能用硫酸铈法测定。与高锰酸钾法相比，硫酸铈法具有如下特点:

(1)  $Ce^{4+}$  还原为  $Ce^{3+}$  时, 只有一个电子的转移:

$$
\mathrm{Ce} ^ {4 +} + \mathrm{e} ^ {-} \rightleftharpoons \mathrm{Ce} ^ {3 +}
$$

在还原过程中不生成中间价态的产物,反应简单。能在多种有机物(如醇类、甘油、醛类等)存在下测定  $Fe^{2+}$  而不发生诱导氧化。

(2) 能在较高浓度的盐酸中滴定还原剂。

(3) 可由易于提纯的  $\mathrm{Ce(SO_{4})_{2}\cdot2(NH_{4})_{2}SO_{4}\cdot2H_{2}O}$  直接配制标准溶液, 不必进行标定。铈的标准溶液很稳定, 放置较长时间或加热煮沸也不易分解, 而且铈不像在重铬酸钾法中六价铬那样有毒, 因此在废液处理上较为方便。

（4）在酸度较低( $\left[H^{+}\right]<1\ mol\cdot L^{-1}$ )时，磷酸有干扰，它可能生成磷酸高铈沉淀。
(5) $\mathrm{Ce(SO_4)_2}$ 溶液呈橙黄色, $\mathrm{Ce^{3+}}$ 无色, 用 $0.1\mathrm{mol}\cdot \mathrm{L}^{-1}\mathrm{Ce(SO_4)_2}$ 滴定无色溶液时, 可用它自身作指示剂, 但灵敏度不高。由于 $\mathrm{Ce^{4+}}$ 的橙黄色随温度升高而加深, 所以在热溶液中滴定时终点变色较明显。如用邻二氮菲-亚铁作指示剂, 则终点时变色敏锐, 效果更好。

## 溴酸钾法

溴酸钾法（potassium bromate method）是用  $KBrO_{3}$  作氧化剂的滴定方法。 $KBrO_{3}$  在酸性溶液中是一种强氧化剂，其半反应为

$$
2 \mathrm{BrO} _ {3} ^ {-} + 1 2 \mathrm{H} ^ {+} + 1 0 \mathrm{e} ^ {-} \rightleftharpoons \mathrm{Br} _ {2} + 6 \mathrm{H} _ {2} \mathrm{O} \quad \varphi_ {\mathrm{BrO} _ {3} ^ {-} / \mathrm{Br} _ {2}} ^ {\ominus} = + 1. 5 2 \mathrm{V}
$$

但  $KBrO_{3}$  本身和还原剂的反应进行得很慢,实际上常在  $KBrO_{3}$  标准溶液中加入过量 KBr(或在滴定前加入 KBr),当溶液酸化时  $BrO_{3}^{-}$ 即氧化  $Br^{-}$ 而析出游离溴:

$$
\mathrm{BrO} _ {3} ^ {-} + 5 \mathrm{Br} ^ {-} + 6 \mathrm{H} ^ {+} = 3 \mathrm{Br} _ {2} + 3 \mathrm{H} _ {2} \mathrm{O}
$$

此游离  $Br_{2}$  能氧化还原性物质:

$$
\mathrm{Br} _ {2} + 2 \mathrm{e} ^ {-} \rightleftharpoons 2 \mathrm{Br} ^ {-} \quad \varphi_ {\mathrm{Br} _ {2} / 2 \mathrm{Br} ^ {-}} ^ {\ominus} = + 1. 0 8 \mathrm{V}
$$

溴酸钾法也可用来直接测定一些能与  $KBrO_{3}$  迅速反应的物质。例如，欲测定矿石中锑的含量，可将矿样溶解，将 Sb(V) 还原为 Sb(Ⅲ)，在 HCl 溶液中以甲基橙为指示剂，用  $KBrO_{3}$  标准溶液滴定，至溶液有微过量的  $Br_{2}$  时，甲基橙被氧化而褪色，即为终点:

$$
3 \mathrm{Sb} ^ {3 +} + \mathrm{BrO} _ {3} ^ {-} + 6 \mathrm{H} ^ {+} = 3 \mathrm{Sb} ^ {5 +} + \mathrm{Br} ^ {-} + 3 \mathrm{H} _ {2} \mathrm{O}
$$

此法还可用来直接测定 As(Ⅲ)、Sn(Ⅱ)、Tl(Ⅰ)及联氨( $N_{2}H_{4}$ )等。

溴酸钾法常与碘量法配合使用,即用过量的  $KBrO_{3}$  标准溶液与待测物质作用,过量的  $KBrO_{3}$  在酸性溶液中与 KI 作用,析出游离  $I_{2}$ ,再用  $Na_{2}S_{2}O_{3}$  标准溶液滴定之。这种间接溴酸钾法在有机物分析中应用较多,特别是利用  $Br_{2}$  的取代反应可测定许多芳香族化合物,例如苯酚的测定就是利用苯酚与溴的反应:

![](images/page_184_image_16.webp)

<details>
<summary>chemical</summary>

Chemical reaction equation showing bromination of phenol with 3Br₂ to form a brominated benzene derivative and subsequent reduction
</details>

测定时可于苯酚试液中加一定量且过量的  $KBrO_{3}-KBr$  标准溶液，以 HCl 溶液酸化后， $KBrO_{3}$  与 KBr 反应产生一定量的游离  $Br_{2}$ ，此  $Br_{2}$  与苯酚进行上述反应。待反应完成后，使多余的  $Br_{2}$  与 KI 作用，置换出相当量的  $I_{2}$ ，再用  $Na_{2}S_{2}O_{3}$  标准溶液滴定。从加入的  $KBrO_{3}$  量中减去剩余量，即可算出试样中苯酚的含量。

应用相同方法还可测定甲酚、间苯二酚及苯胺等。

由于8-羟基喹啉能定量沉淀许多金属离子，因而可用溴酸钾法测定沉淀中8-羟基喹啉的含量，从而间接测定金属含量。8-羟基喹啉与 $\mathrm{Br}_2$ 的反应为

![](images/page_185_image_5.webp)

<details>
<summary>chemical</summary>

Chemical reaction equation showing bromination of a naphthalene derivative with 2Br₂ to form a brominated naphthalene derivative with 2H⁺ and 2Br⁻
</details>

溴酸钾很容易从水溶液中再结晶提纯,因此可用直接法配制准确浓度的标准溶液,不必进行标定,也可用基准物质(如  $As_{2}O_{3}$ )或用间接碘量法标定溴酸钾标准溶液。

## 亚砷酸钠-亚硝酸钠法

亚砷酸钠-亚硝酸钠法（sodium arsenite-sodium nitrate method）是使用$\mathrm{Na}_{3}\mathrm{AsO}_{3}-\mathrm{NaNO}_{2}$ 混合溶液作还原剂的滴定方法，可测定矿石、普钢及低合金钢中的锰。试样用磷酸分解，在$\mathrm{AgNO}_{3}$ 催化作用下，用过硫酸铵将$\mathrm{Mn(II)}$氧化为$\mathrm{Mn(VII)}$，然后用$\mathrm{Na}_{3}\mathrm{AsO}_{3}-\mathrm{NaNO}_{2}$标准溶液滴定，滴定反应如下:

$$
\begin{array}{l} 2 \mathrm{MnO} _ {4} ^ {-} + 5 \mathrm{AsO} _ {3} ^ {3 -} + 6 \mathrm{H} ^ {+} = 2 \mathrm{Mn} ^ {2 +} + 5 \mathrm{AsO} _ {4} ^ {3 -} + 3 \mathrm{H} _ {2} \mathrm{O} \\ 2 \mathrm{MnO} _ {4} ^ {-} + 5 \mathrm{NO} _ {2} ^ {-} + 6 \mathrm{H} ^ {+} = 2 \mathrm{Mn} ^ {2 +} + 5 \mathrm{NO} _ {3} ^ {-} + 3 \mathrm{H} _ {2} \mathrm{O} \\ \end{array}
$$

标准溶液的浓度用含锰标样(如标准钢样)标定。

试样中铜、镍、钴含量高时，可用氨水、过硫酸铵将锰以水合二氧化锰状态与其杂质分离，少量钼、钒对测定无影响。

## § 6-10 氧化还原滴定结果的计算

氧化还原滴定结果的计算主要依据被测物与滴定剂间的化学计量关系,确定化学计量数(或物质的量之比),计算出被测物的含量。

例 1 用 25.00 mL KMnO$_{4}$ 溶液恰能氧化一定质量的 KHC$_{2}$O$_{4}$·H$_{2}$O, 而同量 KHC$_{2}$O$_{4}$·H$_{2}$O 又恰能被 20.00 mL 0.2000 mol·L$^{-1}$ KOH 溶液中和。求 KMnO$_{4}$ 溶液的浓度。

解:由氧化还原反应式  $2MnO_{4}^{-} + 5C_{2}O_{4}^{2-} + 16H^{+} = 2Mn^{2+} + 10CO_{2} + 8H_{2}O$  可知化学计量关系为  $n_{KMnO_{4}} = \frac{2}{5}n_{C_{2}O_{4}^{2-}}$ ，故

$$
c _ {\mathrm{KMnO} _ {4}} \cdot V _ {\mathrm{KMnO} _ {4}} = \frac {2}{5} \cdot \frac {m _ {\mathrm{KHC} _ {2} \mathrm{O} _ {4} \cdot \mathrm{H} _ {2} \mathrm{O}}}{M _ {\mathrm{KHC} _ {2} \mathrm{O} _ {4} \cdot \mathrm{H} _ {2} \mathrm{O}}}
$$

$$
m _ {\mathrm{KHC} _ {2} \mathrm{O} _ {4} \cdot \mathrm{H} _ {2} \mathrm{O}} = c _ {\mathrm{KMnO} _ {4}} \cdot V _ {\mathrm{KMnO} _ {4}} \cdot \frac {5 M _ {\mathrm{KHC} _ {2} \mathrm{O} _ {4} \cdot \mathrm{H} _ {2} \mathrm{O}}}{2}
$$

在酸碱反应中  $n_{KOH}=n_{HC_{2}O_{4}^{-}}$ ，即

$$
c _ {\mathrm{KOH}} \cdot V _ {\mathrm{KOH}} = \frac {m _ {\mathrm{KHC} _ {2} \mathrm{O} _ {4} \cdot \mathrm{H} _ {2} \mathrm{O}}}{M _ {\mathrm{KHC} _ {2} \mathrm{O} _ {4} \cdot \mathrm{H} _ {2} \mathrm{O}}}
$$

$$
m _ {\mathrm{KHC} _ {2} \mathrm{O} _ {4} \cdot \mathrm{H} _ {2} \mathrm{O}} = c _ {\mathrm{KOH}} \cdot V _ {\mathrm{KOH}} \cdot M _ {\mathrm{KHC} _ {2} \mathrm{O} _ {4} \cdot \mathrm{H} _ {2} \mathrm{O}}
$$

已知两次作用的  $KHC_{2}O_{4} \cdot H_{2}O$  的量相同，而  $V_{KMnO_{4}} = 25.00 \, mL, V_{KOH} = 20.00 \, mL, c_{KOH} = 0.200 \, mol \cdot L^{-1}$ ，故

$$
c _ {\mathrm{KMnO} _ {4}} \cdot V _ {\mathrm{KMnO} _ {4}} \cdot \frac {5 M _ {\mathrm{KHC} _ {2} \mathrm{O} _ {4} \cdot \mathrm{H} _ {2} \mathrm{O}}}{2} = c _ {\mathrm{KOH}} \cdot V _ {\mathrm{KOH}} \cdot M _ {\mathrm{KHC} _ {2} \mathrm{O} _ {4} \cdot \mathrm{H} _ {2} \mathrm{O}}
$$

$$
c _ {\mathrm{KMnO} _ {4}} \times 2 5. 0 0 \mathrm{mL} \times \frac {5}{2} = 0. 2 0 0 0 \mathrm{mol} \cdot \mathrm{L} ^ {- 1} \times 2 0. 0 0 \mathrm{mL}
$$

$$
c _ {\mathrm{KMnO} _ {4}} = 0. 0 6 4 0 0 \mathrm{mol} \cdot \mathrm{L} ^ {- 1}
$$

例 2 以  $KIO_{3}$  为基准物质采用间接碘量法标定  $0.1000 \, mol \cdot L^{-1} \, Na_{2}S_{2}O_{3}$  溶液的浓度。若滴定时，欲将消耗的  $Na_{2}S_{2}O_{3}$  溶液的体积控制在 25 mL 左右，问应当称取  $KIO_{3}$  多少克？

解: 反应式为

$$
\mathrm{IO} _ {3} ^ {-} + 5 \mathrm{I} ^ {-} + 6 \mathrm{H} ^ {+} = 3 \mathrm{I} _ {2} + 3 \mathrm{H} _ {2} \mathrm{O}
$$

$$
\mathrm{I} _ {2} + 2 \mathrm{S} _ {2} \mathrm{O} _ {3} ^ {2 -} = 2 \mathrm{I} ^ {-} + \mathrm{S} _ {4} \mathrm{O} _ {6} ^ {2 -}
$$

由上式可知化学计量关系为  $1IO_{3}^{-} \sim 3I_{2} \sim 6S_{2}O_{3}^{2-}$ ，故

$$
n _ {\mathrm{10} _ {3} ^ {-}} = \frac {1}{6} n _ {\mathrm{S} _ {2} \mathrm{O} _ {3} ^ {2 -}} = \frac {1}{6} c _ {\mathrm{Na} _ {2} \mathrm{S} _ {2} \mathrm{O} _ {3}} \cdot V _ {\mathrm{Na} _ {2} \mathrm{S} _ {2} \mathrm{O} _ {3}}
$$

$$
n _ {\mathrm{KIO} _ {3}} = \frac {1}{6} c _ {\mathrm{Na} _ {2} \mathrm{S} _ {2} \mathrm{O} _ {3}} \cdot V _ {\mathrm{Na} _ {2} \mathrm{S} _ {2} \mathrm{O} _ {3}} = \frac {1}{6} \times 0. 1 0 0 0 \mathrm{mol} \cdot \mathrm{L} ^ {- 1} \times 2 5 \times 1 0 ^ {- 3} \mathrm{L} = 0. 0 0 0 4 1 7 \mathrm{mol}
$$

应称取  $KIO_{3}$  的质量为

$$
m _ {\mathrm{KIO} _ {3}} = n _ {\mathrm{KIO} _ {3}} \cdot M _ {\mathrm{KIO} _ {3}} = 0. 0 0 0 4 1 7 \mathrm{mol} \times 2 1 4. 0 \mathrm{g} \cdot \mathrm{mol} ^ {- 1} = 0. 0 8 9 2 \mathrm{g}
$$

例 3 0.1000 g 工业甲醇，在  $H_{2}SO_{4}$  溶液中与 25.00 mL 0.01667 mol·L $^{-1}$   $K_{2}Cr_{2}O_{7}$  溶液作用。反应完成后，以邻苯氨基苯甲酸作指示剂，用 $0.1000\mathrm{mol}\cdot \mathrm{L}^{-1}(\mathrm{NH}_4)_2\mathrm{Fe}(\mathrm{SO}_4)_2$ 溶液滴定剩余的 $\mathrm{K_2Cr_2O_7}$，用去 $10.00\mathrm{mL}$。求试样中甲醇的质量分数。

解: 在  $H_{2}SO_{4}$  介质中, 甲醇被过量的  $K_{2}Cr_{2}O_{7}$  氧化成  $CO_{2}$  和  $H_{2}O$ :

$$
\mathrm{CH} _ {3} \mathrm{OH} + \mathrm{Cr} _ {2} \mathrm{O} _ {7} ^ {2 -} + 8 \mathrm{H} ^ {+} = \mathrm{CO} _ {2} \uparrow + 2 \mathrm{Cr} ^ {3 +} + 6 \mathrm{H} _ {2} \mathrm{O}
$$

过量的  $K_{2}Cr_{2}O_{7}$ ，用  $Fe^{2+}$  溶液滴定，反应如下:

$$
\mathrm{Cr} _ {2} \mathrm{O} _ {7} ^ {2 -} + 6 \mathrm{Fe} ^ {2 +} + 1 4 \mathrm{H} ^ {+} = 2 \mathrm{Cr} ^ {3 +} + 6 \mathrm{Fe} ^ {3 +} + 7 \mathrm{H} _ {2} \mathrm{O}
$$

与  $CH_{3}OH$  作用的  $K_{2}Cr_{2}O_{7}$  的物质的量应为加入的  $K_{2}Cr_{2}O_{7}$  的总物质的量减去与  $Fe^{2+}$  作用的  $K_{2}Cr_{2}O_{7}$  的物质的量。由反应式可知如下化学计量关系:

$$
\begin{array}{l} 1 \mathrm{CH} _ {3} \mathrm{OH} \sim 1 \mathrm{Cr} _ {2} \mathrm{O} _ {7} ^ {2 -} \sim 6 \mathrm{Fe} ^ {2 +} \\ n _ {\mathrm{CH} _ {3} \mathrm{OH}} = n _ {\mathrm{Cr} _ {2} \mathrm{O} _ {7} ^ {2 -}}, n _ {\mathrm{Cr} _ {2} \mathrm{O} _ {7} ^ {2 -}} = \frac {1}{6} n _ {\mathrm{Fe} ^ {2 +}} \\ \end{array}
$$

$$
\begin{array}{l} w _ {\mathrm{CH} _ {3} \mathrm{OH}} = \frac {\left(c _ {\mathrm{K} _ {2} \mathrm{Cr} _ {2} \mathrm{O} _ {7}} \cdot V _ {\mathrm{K} _ {2} \mathrm{Cr} _ {2} \mathrm{O} _ {7}} - \frac {1}{6} c _ {\mathrm{Fe} ^ {2 +}} \cdot V _ {\mathrm{Fe} ^ {2 +}}\right) \cdot M _ {\mathrm{CH} _ {3} \mathrm{OH}}}{m _ {\mathrm{试}}} \times 1 0 0 \\ = \frac {\left(2 5 . 0 0 \times 0 . 0 1 6 6 7 - \frac {1}{6} \times 0 . 1 0 0 0 \times 1 0 . 0 0\right) \times 1 0 ^ {- 3} \mathrm{mol} \times 3 2 . 0 4 \mathrm{g} \cdot \mathrm{mol} ^ {- 1}}{0 . 1 0 0 0 \mathrm{g}} \times 1 0 0 \% \\ = 8.01\% \\ \end{array}
$$

例 4 称取苯酚试样 0.5015 g, 用 NaOH 溶液溶解后, 用水准确稀释至 250.0 mL, 移取 25 mL 试液于碘量瓶中, 加入 KBrO₃-KBr 标准溶液 25.00 mL 及 HCl 溶液, 使苯酚溴化为三溴苯酚。加入 KI 溶液, 使未反应的 Br₂ 还原并析出定量的 I₂, 然后用 0.1012 mol·L⁻¹ Na₂S₂O₃ 标准溶液滴定, 用去 15.05 mL。另取 25.00 mL KBrO₃-KBr 标准溶液, 加入 HCl 及 KI 溶液, 析出的 I₂ 用 0.1012 mol·L⁻¹ Na₂S₂O₃ 标准溶液滴定, 用去 40.20 mL。计算试样中苯酚的质量分数。

解:有关反应式如下:

$$
\begin{array}{l} \mathrm{KBrO} _ {3} + 5 \mathrm{KBr} + 5 \mathrm{HCl} = 6 \mathrm{KCl} + 3 \mathrm{Br} _ {2} + 3 \mathrm{H} _ {2} \mathrm{O} \\ \mathrm{C} _ {6} \mathrm{H} _ {5} \mathrm{OH} + 3 \mathrm{Br} _ {2} = \mathrm{C} _ {6} \mathrm{H} _ {2} \mathrm{Br} _ {3} \mathrm{OH} + 3 \mathrm{HBr} \\ \mathrm{Br} _ {2} + 2 \mathrm{KI} = \mathrm{I} _ {2} + 2 \mathrm{KBr} \\ \mathrm{I} _ {2} + 2 \mathrm{Na} _ {2} \mathrm{S} _ {2} \mathrm{O} _ {3} = 2 \mathrm{NaI} + \mathrm{Na} _ {2} \mathrm{S} _ {4} \mathrm{O} _ {6} \\ \end{array}
$$

化学计量关系为  $1C_{6}H_{5}OH \sim 3Br_{2} \sim 3I_{2} \sim 6Na_{2}S_{2}O_{3}$ ，故

$$
n _ {\mathrm{C} _ {6} \mathrm{H} _ {5} \mathrm{OH}} = \frac {1}{6} n _ {\mathrm{S} _ {2} \mathrm{O} _ {3} ^ {2 -}}
$$

$$
\begin{array}{l} w _ {\text {苯酚}} = \frac {\frac {1}{6} \times c _ {\mathrm{Na} _ {2} \mathrm{S} _ {2} \mathrm{O} _ {3}} \times \left(V _ {1 (\mathrm{Na} _ {2} \mathrm{S} _ {2} \mathrm{O} _ {3})} - V _ {2 (\mathrm{Na} _ {2} \mathrm{S} _ {2} \mathrm{O} _ {3})}\right) \cdot M _ {\mathrm{C} _ {6} \mathrm{H} _ {5} \mathrm{OH}}}{m _ {\text {试}} \times \frac {25.00 \mathrm{mL}}{250.0 \mathrm{mL}}} \times 100\% \\ \begin{array}{l} \frac {\frac {1}{6} \times 0 . 1 0 1 2 \mathrm{mol} \cdot \mathrm{L} ^ {- 1} \times (4 0 . 2 0 - 1 5 . 0 5) \times 1 0 ^ {- 3} \mathrm{L} \times 9 4 . 1 1 \mathrm{g} \cdot \mathrm{mol} ^ {- 1}}{0 . 5 0 1 5 \mathrm{g} \times \frac {2 5 . 0 0 \mathrm{mL}}{2 5 0 . 0 \mathrm{mL}}} \times 1 0 0 \% \\ = 7 9. 6 0 \% \end{array} \\ \end{array}
$$

## 思考题

1. 处理氧化还原反应平衡时,为什么要引入条件电极电位?外界条件对条件电极电位有何影响?
2. 为什么银还原器（金属银浸于  $1 \, mol \cdot L^{-1} \, HCl$  溶液中）只能还原  $Fe^{3+}$  而不能还原 Ti(IV)? 试由条件电极电位的大小加以说明。
3. 如何判断氧化还原反应进行的完全程度？是否平衡常数大的氧化还原反应都能用于氧化还原滴定？为什么？
4. 影响氧化还原反应速率的主要因素有哪些？如何加速反应的完成？
5. 解释下列现象:
（1）将氯水慢慢加入到含有  $Br^{-}$  和  $I^{-}$  的酸性溶液中，以  $CCl_{4}$  萃取， $CCl_{4}$  层变为紫色。如继续加氯水， $CCl_{4}$  层的紫色消失而呈红褐色。
（2）虽然  $\varphi_{I_{2}/2I^{-}}^{\ominus} > \varphi_{Cu^{2+}/Cu^{+}}^{\ominus}$  从电位的大小看，应该  $I_{2}$  氧化  $Cu^{2+}$ ，但是  $Cu^{2+}$  却能将  $I^{-}$ 氧化为  $I_{2}$ 。
(3) 用 $\mathrm{KMnO}_4$ 溶液滴定 $\mathrm{C}_2\mathrm{O}_4^{2-}$ 时, 滴入 $\mathrm{KMnO}_4$ 溶液的红色褪去的速度由慢到快。
(4)  $Fe^{2+}$  的存在加速  $KMnO_{4}$  氧化  $Cl^{-}$  的反应。
（5）以  $K_{2}Cr_{2}O_{7}$  标定  $Na_{2}S_{2}O_{3}$  溶液浓度时，使用的是间接碘量法。能否用  $K_{2}Cr_{2}O_{7}$  溶液直接滴定  $Na_{2}S_{2}O_{3}$  溶液？为什么？
6. 哪些因素影响氧化还原滴定的突跃范围的大小？如何确定化学计量点时的电极电位？
7. 氧化还原滴定中可用哪些方法检测终点？氧化还原指示剂为什么能指示滴定终点？
8. 氧化还原滴定前为什么要进行预处理？对预处理所用的氧化剂或还原剂有哪些要求？
9. 某溶液含有  $FeCl_{3}$  及  $H_{2}O_{2}$  。写出用高锰酸钾法测定其中  $H_{2}O_{2}$  及  $Fe^{3+}$  的步骤，并说明测定中应注意哪些问题。
10. 测定软锰矿中  $MnO_{2}$  含量时，在 HCl 溶液中  $MnO_{2}$  能氧化  $I^{-}$ 析出  $I_{2}$ ，可以用碘量法测定  $MnO_{2}$  的含量，但  $Fe^{3+}$  有干扰。实验说明，用磷酸代替 HCl 时， $Fe^{3+}$  无干扰，为什么？
11. 用间接碘量法测定铜时，$\mathrm{Fe}^{3+}$ 和 $\mathrm{AsO}_4^{3-}$ 都能氧化 $\Gamma$ 而干扰铜的测定。实验说明，加入 $\mathrm{NH}_4\mathrm{HF}_2$ 以使溶液的 $\mathrm{pH} \approx 3.3$，此时铁和砷的干扰都消除，为什么？
12. 拟定分别测定一混合试液中  $Cr^{3+}$  及  $Fe^{3+}$  的分析方案。

## 习题

1. 计算在  $H_{2}SO_{4}$  介质中， $H^{+}$ 浓度分别为  $1\ mol\cdot L^{-1}$  和  $0.1\ mol\cdot L^{-1}$  时  $VO_{2}^{+}/VO^{2+}$  电对的条件电极电位。已知  $\varphi^{\ominus}=1.00\ V$ ，忽略离子强度的影响。
2. 根据  $\varphi_{Hg^{2+}/Hg}^{\ominus}$  和  $Hg_{2}Cl_{2}$  的溶度积计算  $\varphi_{Hg_{2}Cl_{2}/Hg}^{\ominus}$ 。如果溶液中  $Cl^{-}$ 浓度为  $0.010\ mol\cdot L^{-1}$ ， $Hg_{2}Cl_{2}/Hg$  电对的电位为多少？
3. 计算以下半反应的条件电极电位。已知  $\varphi^{\ominus}=0.390\ V, pH=7$ ，抗坏血酸  $pK_{a_{1}}=4.10$ ， $pK_{a_{2}}=11.79$ 。

![](images/page_189_image_7.webp)

<details>
<summary>chemical</summary>

氢氧化还原反应方程式，展示脱氢抗坏血酸与抗坏血酸的化学结构变化
</details>

提示: 半反应为

$$
\mathrm{D} + 2 \mathrm{H} ^ {+} + 2 \mathrm{e} ^ {-} \rightleftharpoons \mathrm{H} _ {2} \mathrm{A}
$$

能斯特方程式为  $\varphi=\varphi^{\ominus}+\frac{0.059\ V}{2}\lg\frac{[D][H^{+}]^{2}}{[H_{2}A]}$ ，设  $c=[D]$ ，找出二元酸的分布系数。

4. 在  $1 \, mol \cdot L^{-1} HCl$  溶液中用  $Fe^{3+}$  溶液滴定  $Sn^{2+}$  时，计算:

（1）此氧化还原反应的平衡常数及化学计量点时反应进行的程度；
（2）滴定的电位突跃范围。在此滴定中应选用什么指示剂？用所选指示剂时滴定终点是否和化学计量点一致？

5. 计算 $\mathrm{pH} = 10.0, c_{\mathrm{NH_3}} = 0.1 \mathrm{~mol} \cdot \mathrm{L}^{-1}$ 的溶液中 $\mathrm{Zn^{2+}/Zn}$ 电对的条件电极电位（忽略离子强度的影响）。已知锌氨配离子的各级累积稳定常数为:$\lg \beta_1 = 2.27, \lg \beta_2 = 4.61, \lg \beta_3 = 7.01, \lg \beta_4 = 9.06; \mathrm{NH}_4^+$ 的解离常数为 $K_{\mathrm{a}} = 10^{-9.25}$。

6. 在酸性溶液中用高锰酸钾法测定  $Fe^{2+}$  时， $KMnO_{4}$  溶液的浓度是 0.02484 mol·L $^{-1}$ ，求:用（1）Fe；（2） $Fe_{2}O_{3}$ ；（3） $FeSO_{4}\cdot7H_{2}O$  表示的滴定度。

7. 称取软锰矿试样 0.5000 g，在酸性溶液中将试样与 0.6700 g 纯  $Na_{2}C_{2}O_{4}$  充分反应，最后以 0.02000 mol·L $^{-1}$   $KMnO_{4}$  溶液滴定剩余的  $Na_{2}C_{2}O_{4}$ ，至终点时用去 30.00 mL。计算试样中  $MnO_{2}$  的质量分数。

8. 称取褐铁矿试样 $0.4000 \mathrm{~g}$, 用 HCl 溶液溶解后, 将 $\mathrm{Fe}^{3+}$ 还原为 $\mathrm{Fe}^{2+}$, 用 $\mathrm{K}_{2} \mathrm{Cr}_{2} \mathrm{O}_{7}$ 标准溶液滴定。若所用 $\mathrm{K}_{2} \mathrm{Cr}_{2} \mathrm{O}_{7}$ 溶液的体积 (以 mL 为单位) 与试样中 $\mathrm{Fe}_{2} \mathrm{O}_{3}$ 的质量分数相等。求 $\mathrm{K}_{2} \mathrm{Cr}_{2} \mathrm{O}_{7}$ 溶液对铁的滴定度。

9. 盐酸羟氨( $NH_{2}OH\cdot HCl$ )可用溴酸钾法和碘量法测定。量取20.00 mL  $KBrO_{3}$  溶液与KI反应,析出的 $I_{2}$ 用0.1020 mol·L $^{-1}$   $Na_{2}S_{2}O_{3}$ 溶液滴定,需用19.61 mL。1 mL  $KBrO_{3}$ 溶液相当于多少毫克的 $NH_{2}OH\cdot HCl$ ?
10. 称取含 KI 之试样 1.000 g, 溶于水。加 10 mL 0.05000 mol·L $^{-1}$ KIO $_{3}$ 溶液处理, 反应后煮沸驱尽所生成的 I $_{2}$, 冷却后, 加入过量 KI 溶液与剩余的 KIO $_{3}$ 反应。析出的 I $_{2}$ 需用 21.14 mL 0.1008 mol·L $^{-1}$ Na $_{2}$ S $_{2}$ O $_{3}$ 溶液滴定。计算试样中 KI 的质量分数。
11. 将 $1.000 \mathrm{~g}$ 钢样中的铬氧化成 $\mathrm{Cr}_{2} \mathrm{O}_{7}^{2-}$, 加入 $25.00 \mathrm{~mL} 0.1000 \mathrm{~mol} \cdot \mathrm{L}^{-1} \mathrm{FeSO}_{4}$ 标准溶液, 然后用 $0.0180 \mathrm{~mol} \cdot \mathrm{L}^{-1} \mathrm{KMnO}_{4}$ 标准溶液 $7.00 \mathrm{~mL}$ 回滴剩余的 $\mathrm{FeSO}_{4}$ 溶液。计算钢样中铬的质量分数。
12. 10.00 mL 市售  $H_{2}O_{2}$  (相对密度 1.010) 需用 36.82 mL 0.02400 mol·L $^{-1}$   $KMnO_{4}$  溶液滴定。计算试液中  $H_{2}O_{2}$  的质量分数。
13. 称取铜矿试样 0.6000 g, 用酸溶解后, 控制溶液的 pH 为 3\~4, 用 20.00 mL  $Na_{2}S_{2}O_{3}$  溶液滴定至终点。1 mL  $Na_{2}S_{2}O_{3}$  溶液 \~0.004175 g KBrO $_{3}$ 。计算  $Na_{2}S_{2}O_{3}$  溶液的准确浓度及试样中  $Cu_{2}O$  的质量分数。
14. 现有硅酸盐试样 $1.000 \mathrm{~g}$, 用重量法测定其中铁及铝时, 得到 $\mathrm{Fe}_{2} \mathrm{O}_{3} + \mathrm{Al}_{2} \mathrm{O}_{3}$ 沉淀共重 $0.5000 \mathrm{~g}$ 。将沉淀溶于酸并将 $\mathrm{Fe}^{3+}$ 还原成 $\mathrm{Fe}^{2+}$ 后, 用 $0.03333 \mathrm{~mol} \cdot \mathrm{L}^{-1} \mathrm{K}_{2} \mathrm{Cr}_{2} \mathrm{O}_{7}$ 溶液滴定至终点时用去 $25.00 \mathrm{~mL}$ 。计算试样中 FeO 及 $\mathrm{Al}_{2} \mathrm{O}_{3}$ 的质量分数。
15. 称取含有  $As_{2}O_{3}$  和  $As_{2}O_{5}$  的试样 1.500 g，处理为含  $AsO_{3}^{3-}$  和  $AsO_{4}^{3-}$  的溶液。将溶液调节为弱碱性，以 0.05000 mol·L $^{-1}$  碘溶液滴定至终点，用去 30.00 mL。将此溶液用盐酸调节至酸性并加入过量 KI 溶液，释放出的  $I_{2}$  再用 0.3000 mol·L $^{-1}$   $Na_{2}S_{2}O_{3}$  溶液滴定至终点，用去 30.00 mL。计算试样中  $As_{2}O_{3}$  与  $As_{2}O_{5}$  的质量分数。

提示:弱碱性时滴定三价砷,反应如下:

$$
\mathrm{H} _ {3} \mathrm{AsO} _ {3} + \mathrm{I} _ {2} + \mathrm{H} _ {2} \mathrm{O} = \mathrm{H} _ {3} \mathrm{AsO} _ {4} + 2 \mathrm{I} ^ {-} + 2 \mathrm{H} ^ {+}
$$

在酸性介质中,反应如下:

$$
\mathrm{H} _ {3} \mathrm{AsO} _ {4} + 2 \mathrm{I} ^ {-} + 2 \mathrm{H} ^ {+} = \mathrm{H} _ {3} \mathrm{AsO} _ {3} + \mathrm{I} _ {2} + \mathrm{H} _ {2} \mathrm{O}
$$

16. 漂白粉中的“有效氯”①可用亚砷酸钠法测定:

$$
\mathrm{Ca(OCl)Cl+Na_3AsO_3=CaCl_2+Na_3AsO_4}
$$

现有含“有效氯”29.00%的试样0.3000 g，用25.00 mL  $Na_{3}AsO_{3}$  溶液恰能与之作用。每毫升  $Na_{3}AsO_{3}$  溶液含多少克的砷？又同样质量的试样用碘量法测定，需用  $Na_{2}S_{2}O_{3}$  标准溶液 (1 mL\~0.01250 g  $CuSO_{4}\cdot5H_{2}O$ ) 多少毫升？

17. 分析某一不纯的硫化钠, 已知其中除含  $Na_{2}S \cdot 9H_{2}O$  外, 还含有  $Na_{2}S_{2}O_{3} \cdot 5H_{2}O$ , 取此试样 10.00 g 配成 500 mL 溶液。

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">① 漂白粉可用 Ca(OCl)Cl 表示, 其中次氯酸根有漂白作用, 遇酸可放出具有氧化能力的“有效氯”:</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">$\mathrm{Ca(OCl)Cl + 2H^{+} = Cl_{2} + Ca^{2 + } + H_{2}O}$</span></small>

（1）测定  $Na_{2}S\cdot9H_{2}O$  和  $Na_{2}S_{2}O_{3}\cdot5H_{2}O$  的总量时，取试样溶液 25.00 mL，加入装有 50 mL 0.05250 mol·L $^{-1}$   $I_{2}$  溶液及酸的碘量瓶中，用 0.1010 mol·L $^{-1}$   $Na_{2}S_{2}O_{3}$  溶液滴定多余的  $I_{2}$，用去 16.91 mL。
（2）测定  $Na_{2}S_{2}O_{3}\cdot5H_{2}O$  的含量时，取 50 mL 试样溶液，用  $ZnCO_{3}$  悬浮液沉淀除去其中的  $Na_{2}S$  后 $^{①}$ ，取滤液的一半，用  $0.05000\ mol\cdot L^{-1}\ I_{2}$  溶液滴定其中的  $Na_{2}S_{2}O_{3}$ ，用去 5.65 mL。

由上述实验结果计算原试样中  $Na_{2}S\cdot9H_{2}O$  及  $Na_{2}S_{2}O_{3}\cdot5H_{2}O$  的质量分数，并写出主要反应。

18. 化学需氧量(COD)的测定。今取废水样 $100.0 \mathrm{~mL}$ 用 $\mathrm{H}_{2} \mathrm{SO}_{4}$ 酸化后, 加入 $25.00 \mathrm{~mL}$ $0.01667 \mathrm{~mol} \cdot \mathrm{L}^{-1} \mathrm{K}_{2} \mathrm{Cr}_{2} \mathrm{O}_{7}$ 溶液, 以 $\mathrm{Ag}_{2} \mathrm{SO}_{4}$ 为催化剂, 煮沸一定时间, 待水样中还原性物质较完全地氧化后, 以邻二氮菲-亚铁为指示剂, 用 $0.1000 \mathrm{~mol} \cdot \mathrm{L}^{-1} \mathrm{FeSO}_{4}$ 溶液滴定剩余的 $\mathrm{Cr}_{2} \mathrm{O}_{7}^{2-}$, 用去 $15.00 \mathrm{~mL}$ 。计算废水样中化学需氧量, 以 $\mathrm{mg} \cdot \mathrm{L}^{-1}$ 表示。
19. 称取丙酮试样 1.000 g, 定容于 250 mL 容量瓶中, 移取 25.00 mL 于盛有 NaOH 溶液的碘量瓶中, 准确加入 50.00 mL 0.05000 mol·L $^{-1}$ I $_{2}$ 标准溶液, 放置一定时间后, 加 H $_{2}$ SO $_{4}$ 调节溶液呈弱酸性, 立即用 0.1000 mol·L $^{-1}$ Na $_{2}$ S $_{2}$ O $_{3}$ 溶液滴定过量的 I $_{2}$, 用去 10.00 mL。计算试样中丙酮的质量分数。

提示:丙酮与碘的反应为

$$
\mathrm{CH} _ {3} \mathrm{COCH} _ {3} + 3 \mathrm{I} _ {2} + 4 \mathrm{NaOH} = \mathrm{CH} _ {3} \mathrm{COONa} + 3 \mathrm{NaI} + 3 \mathrm{H} _ {2} \mathrm{O} + \mathrm{CHI} _ {3}
$$

20. 称取含有  $Na_{2}S$  和  $Sb_{2}S_{5}$  的试样 0.2000 g, 溶解后, 使 Sb 全部变为  $SbO_{3}^{3-}$ , 然后在  $NaHCO_{3}$  介质中用 0.01000 mol·L $^{-1}$   $I_{2}$  溶液滴定至终点, 用去 20.00 mL; 另取同样质量的试样溶于酸后, 将产生的  $H_{2}S$  完全吸收于含有 70.00 mL 相同浓度  $I_{2}$  的溶液中, 用 0.02000 mol·L $^{-1}$   $Na_{2}S_{2}O_{3}$  溶液滴定过量的  $I_{2}$  溶液, 用去 10.00 mL。计算试样中  $Na_{2}S$  和  $Sb_{2}S_{5}$  的质量分数。
21. 称取含有 $\mathrm{PbO}$ 和 $\mathrm{PbO}_2$ 的混合试样 $1.234\mathrm{g}$, 用 $20.00\mathrm{mL}0.2500\mathrm{mol}\cdot \mathrm{L}^{-1}\mathrm{H}_2\mathrm{C}_2\mathrm{O}_4$ 溶液处理, 此时 $\mathrm{Pb(IV)}$ 被还原为 $\mathrm{Pb(II)}$, 将溶液中和后, 使 $\mathrm{Pb^{2+}}$ 定量沉淀为 $\mathrm{PbC_2O_4}$ 。过滤, 将滤液酸化, 用 $0.04000\mathrm{mol}\cdot \mathrm{L}^{-1}\mathrm{KMnO}_4$ 溶液滴定, 用去 $10.00\mathrm{mL}$ 。沉淀用酸溶解后, 用相同浓度 $\mathrm{KMnO}_4$ 溶液滴定至终点, 用去 $30.00\mathrm{mL}$ 。计算试样中 $\mathrm{PbO}$ 及 $\mathrm{PbO}_2$ 的质量分数。
22. 试剂厂生产的试剂  $FeCl_{3} \cdot 6H_{2}O$ ，为了检查质量，称取 0.5000 g 试样，溶于水，加浓 HCl 溶液 3 mL 和 KI 2g，最后用 0.1000 mol·L $^{-1}$   $Na_{2}S_{2}O_{3}$  标准溶液 18.17 mL 滴定至终点。计算该试剂中  $FeCl_{3} \cdot 6H_{2}O$  的质量分数。
23. 移取 20.00 mL HCOOH 和 HOAc 的混合试液, 用  $0.1000 \, mol \cdot L^{-1} NaOH$  溶液滴定至终点时, 共用去 25.00 mL。另取上述试液 20.00 mL, 准确加入  $0.02500 \, mol \cdot L^{-1} KMnO_{4}$  强碱性溶液 75.00 mL。 $KMnO_{4}$  与 HCOOH 反应完全后, 调节至酸性, 加入  $0.2000 \, mol \cdot L^{-1} Fe^{2+}$  标准溶液 40.00 mL, 将剩余的  $MnO_{4}^{-}$ 及  $MnO_{4}^{2-}$  歧化生成的  $MnO_{4}^{-}$ 和  $MnO_{2}$  全部还原为  $Mn^{2+}$ , 剩余的  $Fe^{2+}$  溶液用上述  $KMnO_{4}$  标准溶液滴定至终点，用去 24.00 mL。计算试液中 HCOOH 和 HOAc 的浓度。

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">①  $ZnCO_{3}$  与  $Na_{2}S$  反应如下:</span></small>

<small><span class="docvortex-page-footnote" data-block-type="page_footnote" style="color:#6b7280">$\mathrm{ZnCO_{3} + Na_{2}S = ZnS\downarrow + Na_{2}CO_{3}}$</span></small>

提示:在碱性溶液中反应为

$$
\mathrm{HCOOH} + 2 \mathrm{MnO} _ {4} ^ {-} + 2 \mathrm{OH} ^ {-} = \mathrm{CO} _ {2} + 2 \mathrm{MnO} _ {4} ^ {2 -} + 2 \mathrm{H} _ {2} \mathrm{O}
$$

酸化后的反应为

$$
3 \mathrm{MnO} _ {4} ^ {2 -} + 4 \mathrm{H} ^ {+} = 2 \mathrm{MnO} _ {4} ^ {-} + \mathrm{MnO} _ {2} + 2 \mathrm{H} _ {2} \mathrm{O}
$$

24. 移取一定体积的乙二醇试液, 用 $50.00 \mathrm{~mL}$ 高碘酸钾溶液处理, 待反应完全后, 将混合溶液调节至 $\mathrm{pH} = 8.0$, 加入过量 KI, 释放出的 $\mathrm{I}_{2}$ 用 $0.05000 \mathrm{~mol} \cdot \mathrm{L}^{-1}$ 亚砷酸盐溶液滴定至终点, 用去 $14.30 \mathrm{~mL}$ 。已知 $50.00 \mathrm{~mL}$ 该高碘酸钾的空白溶液在 $\mathrm{pH} = 8.0$ 时, 加入过量 KI, 释放出的 $\mathrm{I}_{2}$ 所消耗等浓度的亚砷酸盐溶液为 $30.10 \mathrm{~mL}$ 。计算试液中含乙醇的质量 (mg)。

提示: 反应式为

$$
\begin{array}{l} \mathrm{CH} _ {2} \mathrm{OHCH} _ {2} \mathrm{OH} + \mathrm{IO} _ {4} ^ {-} = 2 \mathrm{HCHO} + \mathrm{IO} _ {3} ^ {-} + \mathrm{H} _ {2} \mathrm{O} \\ \mathrm{IO} _ {4} ^ {-} + 2 \mathrm{I} ^ {-} + \mathrm{H} _ {2} \mathrm{O} = \mathrm{IO} _ {3} ^ {-} + \mathrm{I} _ {2} + 2 \mathrm{OH} ^ {-} \\ \mathrm{I} _ {2} + \mathrm{AsO} _ {3} ^ {3 -} + \mathrm{H} _ {2} \mathrm{O} = 2 \mathrm{I} ^ {-} + \mathrm{AsO} _ {4} ^ {3 -} + 2 \mathrm{H} ^ {+} \\ \end{array}
$$

25. 甲酸钠(HCOONa)和KMnO$_{4}$在中性介质中按下述反应式反应:

$$
3 \mathrm{HCOO} ^ {-} + 2 \mathrm{MnO} _ {4} ^ {-} + \mathrm{H} _ {2} \mathrm{O} = 2 \mathrm{MnO} _ {2} \downarrow + 3 \mathrm{CO} _ {2} + 5 \mathrm{OH} ^ {-}
$$

称取 HCOONa 试样 0.5000 g, 溶于水后, 在中性介质中加入过量的  $0.06000 \, mol \cdot L^{-1} \, KMnO_{4}$  溶液 50.00 mL, 过滤除去  $MnO_{2}$  沉淀, 以  $H_{2}SO_{4}$  酸化溶液后, 用  $0.1000 \, mol \cdot L^{-1} \, H_{2}C_{2}O_{4}$  溶液滴定过量的  $KMnO_{4}$  至终点, 用去 25.00 mL。计算试样中 HCOONa 的质量分数。

26. 在仅含有  $Al^{3+}$  的水溶液中，加  $NH_{3}-NH_{4}OAc$  缓冲溶液使 pH=9.0，然后加入稍过量的 8-羟基喹啉，使  $Al^{3+}$  定量地生成喹啉铝沉淀:

$$
\mathrm{Al} ^ {3 +} + 3 \mathrm{HOC} _ {9} \mathrm{H} _ {6} \mathrm{N} = \mathrm{Al} (\mathrm{OC} _ {9} \mathrm{H} _ {6} \mathrm{N}) _ {3} \downarrow + 3 \mathrm{H} ^ {+}
$$

将沉淀过滤并洗去过量的 8-羟基喹啉，然后将沉淀溶于 HCl 溶液中。用 15.00 mL 0.1238 mol·L $^{-1}$ KBrO $_{3}$ -KBr 标准溶液处理，产生的 Br $_{2}$ 与 8-羟基喹啉发生取代反应。待反应完全后，再加入过量的 KI，使其与剩余的 Br $_{2}$ 反应生成 I $_{2}$ :

$$
\mathrm{Br} _ {2} + 2 \mathrm{I} ^ {-} = \mathrm{I} _ {2} + 2 \mathrm{Br} ^ {-}
$$

最后用  $0.1028 \, mol \cdot L^{-1} Na_{2}S_{2}O_{3}$  标准溶液滴定析出的  $I_{2}$ ，用去  $5.45 \, mL$ 。计算试液中铝的质量（以 mg 表示）。

27. 用碘量法测定葡萄糖的含量。准确称取 $10.00 \mathrm{~g}$ 试样溶解后，定容于 $250 \mathrm{~mL}$ 容量瓶中，移取 $50.00 \mathrm{~mL}$ 试液于碘量瓶中，加入 $0.05000 \mathrm{~mol} \cdot \mathrm{L}^{-1} \mathrm{I}_{2}$ 溶液 $30.00 \mathrm{~mL}$ （过量的），在搅拌下加入 $40 \mathrm{~mL} 0.1 \mathrm{~mol} \cdot \mathrm{L}^{-1} \mathrm{NaOH}$ 溶液，摇匀后，放置暗处 $20 \mathrm{~min}$ 。然后加入 $0.5 \mathrm{~mol} \cdot \mathrm{L}^{-1} \mathrm{HCl} 8 \mathrm{~mL}$，析出的 $\mathrm{I}_{2}$ 用 $0.1000 \mathrm{~mol} \cdot \mathrm{L}^{-1} \mathrm{Na}_{2} \mathrm{~S}_{2} \mathrm{O}_{3}$ 溶液滴定至终点，用去 $9.96 \mathrm{~mL}$ 。计算试样中葡萄糖的质量分数。

提示: 反应式为

$$
\mathrm{C} _ {6} \mathrm{H} _ {1 2} \mathrm{O} _ {6} + \mathrm{I} _ {2} (\text {过量的}) + 2 \mathrm{NaOH} = \mathrm{C} _ {6} \mathrm{H} _ {1 2} \mathrm{O} _ {7} + 2 \mathrm{NaI} + \mathrm{H} _ {2} \mathrm{O}
$$

$$
\mathrm{I} _ {2} (\text {剩余的}) + 2 \mathrm{OH} ^ {-} = \mathrm{IO} ^ {-} + \mathrm{I} ^ {-} + \mathrm{H} _ {2} \mathrm{O}
$$

剩余的  $IO^{-}$ 在碱性条件下发生歧化反应:

$$
3 \mathrm{IO} ^ {-} = \mathrm{IO} _ {3} ^ {-} + 2 \mathrm{I} ^ {-}
$$

经酸化后又析出 $I_{2}$ :

$$
\mathrm{IO} _ {3} ^ {-} + 5 \mathrm{I} ^ {-} + 6 \mathrm{H} ^ {+} = 3 \mathrm{I} _ {2} + 3 \mathrm{H} _ {2} \mathrm{O}
$$

最后用  $Na_{2}S_{2}O_{3}$  溶液滴定析出的  $I_{2}$ :

$$
\mathrm{I} _ {2} + 2 \mathrm{S} _ {2} \mathrm{O} _ {3} ^ {2 -} = 2 \mathrm{I} ^ {-} + \mathrm{S} _ {4} \mathrm{O} _ {6} ^ {2 -}
$$

28. 丁基过氧化氢 $\left(\mathrm{C}_{4}\mathrm{H}_{9}\mathrm{OOH}\right)$ 的测定, 是在酸性条件下使它与过量KI反应, 析出的 $I_{2}$ 再用 $Na_{2}S_{2}O_{3}$ 标准溶液滴定, 反应式为

$$
\mathrm{C} _ {4} \mathrm{H} _ {9} \mathrm{OOH} + 2 \mathrm{I} ^ {-} + 2 \mathrm{H} ^ {+} = \mathrm{C} _ {4} \mathrm{H} _ {9} \mathrm{OH} + \mathrm{I} _ {2} + \mathrm{H} _ {2} \mathrm{O}
$$

$$
\mathrm{I} _ {2} + 2 \mathrm{S} _ {2} \mathrm{O} _ {3} ^ {2 -} = 2 \mathrm{I} ^ {-} + \mathrm{S} _ {4} \mathrm{O} _ {6} ^ {2 -}
$$

今称取含丁基过氧化氢试样 0.3150 g。滴定析出的  $I_{2}$  用去 0.1000 mol·L $^{-1}$   $Na_{2}S_{2}O_{3}$  溶液 18.20 mL。计算试样中丁基过氧化氢的质量分数。已知  $M_{C_{4}H_{9}OOH}=90.08\ g\cdot mol^{-1}$ 。

29. 称取一含  $MnO_{3}$   $Cr_{2}O_{3}$  矿样 2.000 g，用  $Na_{2}O_{2}$  熔融后，将浸取液煮沸，除去剩余过氧化物，溶液酸化，将沉淀滤去，向滤液中加入  $0.1000 \, mol \cdot L^{-1} FeSO_{4}$  溶液 50.00 mL，过量  $FeSO_{4}$  用  $0.01000 \, mol \cdot L^{-1} KMnO_{4}$  溶液滴定，用去 16.00 mL，沉淀用  $0.1000 \, mol \cdot L^{-1} FeSO_{4}$  溶液 10.00 mL 处理，过量  $FeSO_{4}$  又用  $0.0100 \, mol \cdot L^{-1} KMnO_{4}$  溶液滴定，用去 7.00 mL。计算矿样中 MnO 和  $Cr_{2}O_{3}$  的质量分数。

提示:试样溶解后,碱性溶液中生成  $MnO_{4}^{2-}$ 、 $CrO_{4}^{2-}$ 。酸化时,反应式为

$$
3 \mathrm{MnO} _ {4} ^ {2 -} + 4 \mathrm{H} ^ {+} = 2 \mathrm{MnO} _ {4} ^ {-} + \mathrm{MnO} _ {2} + 2 \mathrm{H} _ {2} \mathrm{O}
$$

$$
2 \mathrm{CrO} _ {4} ^ {2 -} + 2 \mathrm{H} ^ {+} = \mathrm{Cr} _ {2} \mathrm{O} _ {7} ^ {2 -} + \mathrm{H} _ {2} \mathrm{O}
$$

沉淀  $MnO_{2}$  与  $Fe^{2+}$  反应:

$$
\mathrm{MnO} _ {2} + 2 \mathrm{Fe} ^ {2 +} + 4 \mathrm{H} ^ {+} = \mathrm{Mn} ^ {2 +} + 2 \mathrm{Fe} ^ {3 +} + 2 \mathrm{H} _ {2} \mathrm{O}
$$

30. 一含 $\mathrm{Sb}_2\mathrm{S}_3$ 的试样，今用两种不同的方法测定试样中 $\mathrm{Sb}_2\mathrm{S}_3$ 的质量分数。已知 $M_{\mathrm{Sb}_2\mathrm{S}_3} = 339.7\mathrm{g}\cdot \mathrm{mol}^{-1}$。

方法一:称取 0.2000 g, 制成溶液后, 用 0.02500 mol·L $^{-1}$ I $_{2}$ 溶液 20.00 mL 滴定至 SbO $_{4}^{3-}$ 终点, 反应式为

$$
\mathrm{SbO} _ {3} ^ {3 -} + \mathrm{I} _ {2} + 2 \mathrm{HCO} _ {3} ^ {-} = \mathrm{SbO} _ {4} ^ {3 -} + 2 \mathrm{I} ^ {-} + 2 \mathrm{CO} _ {2} \uparrow + \mathrm{H} _ {2} \mathrm{O}
$$

方法二: 将上述试样 0.2000 g 置于燃烧管中, 在氧气流中燃烧所产生的  $SO_{2}$  气体全部通过  $FeCl_{3}$  吸收液, 使  $Fe^{3+}$  还原成  $Fe^{2+}$ , 然后用 0.01503 mol·L $^{-1}$  的  $KMnO_{4}$  标准溶液滴定, 用去 20.00 mL。反应式为

$$
\mathrm{Sb} _ {2} \mathrm{S} _ {3} + 3 \mathrm{O} _ {2} = 3 \mathrm{SO} _ {2} + 2 \mathrm{Sb}
$$

$$
\mathrm{SO} _ {3} ^ {2 -} + 2 \mathrm{Fe} ^ {3 +} + \mathrm{H} _ {2} \mathrm{O} = \mathrm{SO} _ {4} ^ {2 -} + 2 \mathrm{Fe} ^ {2 +} + 2 \mathrm{H} ^ {+}
$$

如何判断两种测定方法是否准确可靠？

![](images/page_194_image_4.webp)

<details>
<summary>text_image</summary>

QR code with a blue logo in the center, likely linking to a digital resource or website.
</details>

习题参考答案