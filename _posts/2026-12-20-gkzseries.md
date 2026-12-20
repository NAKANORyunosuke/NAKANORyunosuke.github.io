---
layout: post
title_ja: "GKZSeries で対数解と rank jump を計算する"
title: "Computing logarithmic solutions and rank jumps with GKZSeries"
description_ja: "同じ方程式でも級数展開の向きによって対数が現れる例と, パラメータを変えると解が 1 本増える例を計算する."
description: "Two examples in Julia, Macaulay2 and Risa/Asir show how a change of weight introduces a logarithm and a change of parameter raises the rank."
date: 2026-12-20 20:24:00 +0000
permalink: /notes/gkzseries/
categories: [programming, mathematics]
tags: [GKZSeries, A-hypergeometric systems, Julia, Macaulay2, Risa/Asir]
lang: ja
math: true
---

斉次 $A$-超幾何系 (GKZ 系) の形式級数解を計算するパッケージ GKZSeries を作った.
パラメータの各成分が有理数なら, 共鳴する場合も級数解の基底を求められる.

同じ GKZ 系でも, 級数展開の向きによってはどの基底にも対数が現れる.
GKZSeries では, 指定した向きでの解空間全体の次元と, 対数を含まない解がなす部分空間の次元を計算できる.
この 2 つの次元が等しければ, 対数なしで基底が取れる.

[Julia 版](https://github.com/NAKANORyunosuke/GKZSeries.jl), [Macaulay2 版](https://github.com/NAKANORyunosuke/GKZSeries-M2), [Risa/Asir 版](https://github.com/NAKANORyunosuke/GKZSeries-Asir) の 3 つを公開している.

## Julia で使う準備

Julia 1.10 以上を用意して, ターミナルで次を実行する.

```bash
git clone https://github.com/NAKANORyunosuke/GKZSeries.jl.git
cd GKZSeries.jl
julia --project=.
```

Julia が起動したら `GKZSeries` を読み込む.

```julia
using Pkg
Pkg.instantiate()
using GKZSeries
```

`Pkg.instantiate()` は初回に実行しておけばよい.

## 展開の向きと対数の有無

行列 $A$ とパラメータ $\beta$ を

$$
A=\begin{pmatrix}1&1&1\\0&1&2\end{pmatrix},
\qquad \beta=(0,0)
$$

とする. $A$ の列に左から $0,1,2$ と番号をつけ, 対応する変数を $x_0,x_1,x_2$ と書く.

`GKZSystem` の第 3 引数で級数展開の向きを決める重み $w$ を指定する.
`G` と `H` は $A,\beta$ が同じで, $w$ だけが異なる.

```julia
A = [1 1 1; 0 1 2]
β = [0, 0]
G = GKZSystem(A, β, [0, 1, 0])
H = GKZSystem(A, β, [1, 0, 1])

for S in (G, H)
    println(holonomic_rank(S), "  ", logarithmic_profile(S))
end
```

```text
2  [2, 0, 0]
2  [1, 1, 0]
```

1 行目が `G`, 2 行目が `H` の計算結果である.
どちらの行も左の 2 は系の階数 (holonomic rank) で, 解空間の次元に等しい.

級数の各係数を $\log x_0,\log x_1,\log x_2$ の多項式とみる.
その総次数が**全ての係数**について $q$ 以下となる解の空間を $F_q$ とする.
$F_{-1}=0$ とおいて

$$
P_w(t)=\sum_{q\geq 0}\dim(F_q/F_{q-1})\,t^q
$$

と書くと, `logarithmic_profile` が返す右の配列には $P_w(t)$ の係数が定数項から順に並ぶ.
従って $P_w(0)$ は対数を含まない解の空間の次元で, $P_w(1)$ は解空間全体の次元になる.

`G` では $P_w(t)=2$ なので $P_w(0)=P_w(1)=2$ となり, 基底の 2 本とも対数なしで書ける.
`H` では $P_w(t)=1+t$ なので $P_w(0)=1$, $P_w(1)=2$ である.
対数を含まない解の空間は 1 次元しかないので, どのように基底を取っても対数が現れる.

下の図では $A$ の第 2 行に並ぶ各点 $j$ を高さ $w_j$ まで持ち上げ, 下側の辺を太線で描いた.

{% include gkzseries-weights.html %}

太線を横軸に射影すると, `G` では区間 $[0,2]$ がそのまま残り, `H` では点 $1$ で 2 つに分かれる.
それぞれの分割は `triangulation(G)`, `triangulation(H)` で取得できる.

### 級数解の基底を表示する

`series_basis` で基底を取り, `series_string` で各級数の初めの数項を表示する.
`series_string` の第 2 引数 `4` は重みによる打ち切りの上限である.
`logarithmic_profile` を計算するときにはこの上限を指定する必要がない.

```julia
for S in (G, H)
    for f in series_basis(S)
        println(series_string(f, 4))
    end
end
```

どちらの基底にも定数解 $1$ がある.

$$
y=\frac{x_1}{\sqrt{x_0x_2}},\qquad
z=\frac{x_0x_2}{x_1^2}=\frac{1}{y^2}
$$

とおくと, `G` のもう 1 本の解は

$$
y+\frac{y^3}{24}+\frac{3y^5}{640}+\cdots,
$$

`H` では

$$
\log z+2z+3z^2+\cdots
$$

となる. ここで $\log z=\log x_0-2\log x_1+\log x_2$ と書いた.

重み $w$ に従って $x_j$ を $s^{w_j}x_j$ に置き換え, $s$ を 0 に近づける.
`G` では $y$ が $sy$ に, `H` では $y$ が $y/s$ になる.
つまり, `G` では $y=0$ のまわりで, `H` では $y=\infty$ のまわりで展開している.

### 無限遠点で対数が現れる理由

$\partial_j=\partial/\partial x_j$, $\theta_j=x_j\partial_j$ とおくと, 方程式は

$$
\begin{aligned}
(\theta_0+\theta_1+\theta_2)f&=0,\\
(\theta_1+2\theta_2)f&=0,\\
\partial_0\partial_2 f&=\partial_1^2 f
\end{aligned}
$$

である. 最初の 2 式から, 各 $x_j$ が 0 でないところでは局所的に $f=F(y)$ と書ける.
これを最後の式に代入すると

$$
(y^2-4)F''(y)+yF'(y)=0.
$$

従って $F^{\prime}(y)$ は $1/\sqrt{4-y^2}$ の定数倍である.
$F(0)=0$, $F^{\prime}(0)=1$ とすれば $F(y)=2\arcsin(y/2)$ となる.
`G` の級数はこの逆正弦関数を原点で Taylor 展開したものである.

一方, 無限遠点で $\sqrt{y^2-4}\sim y$ となる枝を取り, `H` の出力に合わせて定数倍を選ぶと

$$
\begin{aligned}
F'(y)&=\frac{-2}{\sqrt{y^2-4}}\\
&=-\frac{2}{y}-\frac{4}{y^3}-\frac{12}{y^5}-\cdots.
\end{aligned}
$$

最初の項を積分すると $-2\log y=\log z$ が出る.
あとは項別に積分すれば $2z+3z^2+\cdots$ となり, `H` の級数が得られる.
定数解をいくら足してもこの対数は消えない.

## パラメータと rank jump

$A$ を 4 列の行列 `B` に取り替える.
`B` と重みを固定し, パラメータを $(1,2.01)$ から $(1,2)$ に変える.
Julia では $2.01$ を有理数として正確に扱うために `201//100` と入力する.

```julia
B = [1 1 1 1; 0 1 3 4]
w = [0, 1, 2, 0]
for b in (201//100, 2)
    S = GKZSystem(B, [1, b], w)
    println((normalized_volume(S), holonomic_rank(S),
             rank_jump(S), logarithmic_profile(S)))
end
```

```text
(4, 4, 0, [4, 0, 0])
(4, 5, 1, [5, 0, 0])
```

各行の最初の 2 つの数は正規化体積と系の階数である.
3 番目の数は階数から正規化体積を引いた値 (rank jump) で, 最後の配列は $P_w(t)$ の係数である.

`B` の第 2 行に並ぶ $0,1,3,4$ の凸包は区間 $[0,4]$ で, 格子の刻みは 1 なので正規化体積は 4 である.
$\beta=(1,2)$ に変えると階数が 4 から 5 に上がり, 解が 1 本増えた.
このとき `rank_jump` が返す値は $5-4=1$ である.

2 行目の `[5, 0, 0]` から, この重みでは 5 本とも対数なしで書けることが分かる.
このうち 2 本は $x_1^2/x_0$ と $x_2^2/x_3$ という Laurent 単項式である.

`euler_koszul_ranks` は Euler–Koszul ホモロジーの階数を第 0 次から順に返す.

```julia
J = GKZSystem(B, [1, 2], w)
println(euler_koszul_ranks(J))
```

```text
[5, 1, 0]
```

第 0 次の階数は先ほどの 5 で, 第 1 次の階数は 1 である.
交代和を取ると $5-1+0=4$ となり, 正規化体積に一致する.

## Macaulay2 と Risa/Asir での計算

どちらの出力でも 1 行目と 2 行目にはそれぞれ `G` と `H` の $P_w(t)$ の係数が並ぶ.
3 行目には行列 `B` と $\beta=(1,2)$ に対する正規化体積, 系の階数, rank jump がこの順に並ぶ.

### Macaulay2

[GKZSeries-M2](https://github.com/NAKANORyunosuke/GKZSeries-M2) を `git clone` で取得し, `GKZSeries.m2` があるディレクトリで Macaulay2 1.24 以上を起動する.

{% raw %}
```text
needsPackage("GKZSeries", FileName => "./GKZSeries.m2")
A = {{1,1,1},{0,1,2}}
G = gkzSystem(A, {0,0}, {0,1,0})
H = gkzSystem(A, {0,0}, {1,0,1})
print logarithmicProfile G
print logarithmicProfile H

B = {{1,1,1,1},{0,1,3,4}}
J = gkzSystem(B, {1,2}, {0,1,2,0})
print (normalizedVolume J, gkzRank J, rankJump J)
```
{% endraw %}

```text
{2, 0, 0}
{1, 1, 0}
(4, 5, 1)
```

### Risa/Asir

[GKZSeries-Asir](https://github.com/NAKANORyunosuke/GKZSeries-Asir) を `git clone` で取得し, `gkzseries.rr` があるディレクトリで OpenXM 版の Risa/Asir を起動する.
この計算には asir-contrib の `noro_module_syz.rr` を使う.

```text
load("gkzseries.rr")$
A = [[1,1,1],[0,1,2]]$
G = gkzs.gkz_system(A,[0,0],[0,1,0])$
H = gkzs.gkz_system(A,[0,0],[1,0,1])$
print(gkzs.logarithmic_profile(G))$
print(gkzs.logarithmic_profile(H))$

B = [[1,1,1,1],[0,1,3,4]]$
J = gkzs.gkz_system(B,[1,2],[0,1,2,0])$
print([gkzs.normalized_volume(J),
       gkzs.holonomic_rank(J),gkzs.rank_jump(J)])$
```

```text
[2,0,0]
[1,1,0]
[4,5,1]
```

## マニュアルとプレプリント

一般に, 行が一次独立で行空間に $(1,\ldots,1)$ を含む整数行列 $A$ と, 有理数のパラメータ $\beta$ を使う.
重み $w$ はトーリックイデアルの初期イデアル $\operatorname{in}_w(I_A)$ が単項式イデアルになるように選ぶ.
最初の例なら $w_0+w_2\ne 2w_1$ がこの条件にあたる.

各関数の使い方や入力の条件については [Julia 版](https://github.com/NAKANORyunosuke/GKZSeries.jl/blob/main/docs/manual.md), [Macaulay2 版](https://github.com/NAKANORyunosuke/GKZSeries-M2/blob/main/docs/manual.md), [Risa/Asir 版](https://github.com/NAKANORyunosuke/GKZSeries-Asir/blob/main/docs/manual.md) のマニュアルを参照されたい.

関連するプレプリントは [GKZSeries-papers](https://github.com/NAKANORyunosuke/GKZSeries-papers/tree/v1) にまとめてある.

1. [対数級数解と rank jump (PDF)](/assets/pdf/preprints/logarithmic-series-rank-jumps.pdf) では, $P_w(t)$ と Euler–Koszul ホモロジーの階数の計算法を与えた. このノートの最初の例が [Remark 5.6](/assets/pdf/preprints/logarithmic-series-rank-jumps.pdf#page=24), 2 番目の例が [Example 5.5](/assets/pdf/preprints/logarithmic-series-rank-jumps.pdf#page=23) である.
2. [Koszul 複体の列の変動 (PDF)](/assets/pdf/preprints/koszul-column-variation.pdf) では, 組合せデータを固定して複体に現れる行列の列を動かすと, 対数次数の分布の計算結果がどう変わるかを調べた.
3. [Koszul 複体の列の分割 (PDF)](/assets/pdf/preprints/koszul-column-partitions.pdf) では, 行列の列をいくつかのブロックに分け, ブロックごとに独立に可逆な線形変換を施す. このとき対数次数の分布の計算結果が変わらないような分割のうち, 最も細かいものを求める方法を与えた.
