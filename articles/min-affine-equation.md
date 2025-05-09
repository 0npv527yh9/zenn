---
title: "min を含む一次方程式の解法"
emoji: "🤔"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["競技プログラミング", "期待値DP", "一次方程式"]
published: false
---

## 概要

$x$ に関する以下の一次方程式

$$
  x = \min_i ( a_i x + b_i ) \quad (\forall i, a_i < 1)
$$

がちょうど 1 つの解 $\alpha$ をもち、各 $x = a_i x + b_i$ の解 $\alpha_i$ を用いて

$$
  \alpha = \min_i \alpha_i
$$

と表せることを示す。

## 動機

:::message
証明に関係ないので読み飛ばしてもかまいません。
:::

AtCoder Beginner Contest で期待値 DP が出題されたとき、よくある漸化式の形として

$$
  E[i] = \sum_j P_{i, j} ( W_{i, j} + E[j])
$$

や

$$
  E[i] = \min_j P_{i, j} ( W_{i, j} + E[j])
$$

のようなものを考えると思います。各記号は以下のイメージです。
- $i$: 状態
- $j$: $i$ から 1 ステップで遷移できる状態
- $P_{i, j}$: $i$ から $j$ に遷移する確率
- $W_{i, j}$: $i$ から $j$ に遷移するのかかるコスト
- $E[i]$: $i$ から終了状態に遷移するまでにかかるコストの期待値

ここで、$j = i$ となりうる場合 (状態 $i$ が自己ループの遷移をもつ場合) には右辺にも $E[i]$ が含まれます。このとき、うまく DP の計算をするために $E[i]$ を左辺に移項したくなると思います。

$\sum$ の場合は単に $E[i]$ の項を左辺に移項すればよいですが、$\min$ (, や $\max$) の場合はその変形が少し非自明のように感じます ($\min$ の中身を勝手にばらして移項していいのかなど)。

先日、[ABC 350 E - Toward 0 の解説](https://atcoder.jp/contests/abc350/editorial/9812) を読んだところ、
>$X$に関する方程式$X=\min(c,pX+q)$は$p<1$のとき常にちょうど1つの解を持ちます（証明略）

との記述があったので、おそらく $\min$ についても移項することで解決できそうだと思いました。
本記事はその一般化として以下の一次方程式について考えます。

## 問題設定

$f_i(x)$ を $x$ に関する一次関数 $f_i (x) = a_i x + b_i$ とする。
ここで $a_i < 1$ とする。

$x$ に関する一次方程式

$$
  x = \min_i f_i(x) = \min_i ( a_i x + b_i )
$$

がちょうど 1 つの解 $\alpha$ をもち、

$$
  \alpha = \min_i \alpha_i  
$$

と表せることを示す。ただし、$\alpha_i$ は各 $x = f_i(x)$ の解とする。
つまり、$\min$ の中身ごとに方程式を解き、各解の $\min$ をとれば元の方程式の解となるということである。

証明は以下の 2 ステップで行う。
1. Step 1: 解が存在すれば高々 1 つ
1. Step 2: 解が存在する

1, 2 を合わせると解がちょうど 1 つ存在し、その解が $\alpha = \min_i \alpha_i$ と表せることが示せる。

## Step 1: 解が存在すれば高々 1 つ

:::details グラフによる直感的な証明

![step1-graph](/images/min-affine-equation/step1.png)

$y = x$, $y = \min_i f_i(x)$ の交点が存在すると仮定して、その 1 つ任意に $\beta_1$ とおく。
このとき、$\min_i f_i(\beta_1) = f_{i_1}(\beta_1)$ となる $i_1$ が存在する。
$\beta_1$ は $y = x$ と $y = f_{i_1}(x) = a_{i_1} x + b_{i_1}$ の交点の $x$ 座標でもある。
1. $a_{i_1} < 1$ なので、$\beta_1 < x$ の範囲では $y = f_{i_1}(x)$ は常に $y = x$ の下側にある。
1. $y = \min_i f_i(x)$ は各 $f_i(x)$ の $\min$ をとっているので、$y = f_{i_1}(x)$ より上側に来ることはない。

すなわち、$y = \min_i f_i(x)$ は $\beta_1 < x$ の範囲で $y = x$ と交わることはない。
$\beta_1$ は任意にとっているので、どのように選んでも $y = x$, $y = \min_i f_i(x)$ の交点は高々 1 つしか存在しないことがわかる。

上記のイメージをもとに、以下の証明では 2 個目の交点 $\beta_2$ の存在も仮定して矛盾を導くという背理法で示している。
:::

背理法で示す。すなわち、$x = \min_i f_i(x)$ の相異なる解が 2 つ以上存在すると仮定して矛盾を導く。
解を任意に 2 つとり、$\beta_1, \beta_2 (\beta_i < \beta_2)$ とおく。

このとき、

$$
  \begin{aligned}
    \beta_1 &= \min_i f_i(\beta_1) \\
    \beta_2 &= \min_i f_i(\beta_2) \quad \ldots (1)
  \end{aligned}
$$ が成り立つ。

$\min$ の定義から $\min_i f_i(\beta_1) = f_{i_1}(\beta_1), \min_i f_i(\beta_2) = f_{i_2}(\beta_2)$ となる $i_1, i_2$ が存在する。

ゆえに、

$$
  \begin{aligned}
    \beta_1 &= f_{i_1}(\beta_1) = a_{i_1} \beta_1 + b_{i_1} \ldots (2)
  \end{aligned}
$$

が成り立つ。このとき、

$$
  \begin{aligned}
    f_{i_1} (\beta_2) &= a_{i_1} \beta_2 + b_{i_1} \\
    &= a_{i_1} \beta_2 + (\beta_1 - a_{i_1} \beta_1) \quad (\because (2))\\
    &= a_{i_1} (\beta_2 - \beta_1) + \beta_1 \\ 
    &< (\beta_2 - \beta_1) + \beta_1 \quad (\because a_{i_1} < 1) \\
    &= \beta_2 \ldots (3)
  \end{aligned}
$$

<!-- となるので $\beta_2 \neq f_{i_1}(\beta_2)$ であり、(4) と合わせると $i_1 \neq i_2$ となる。 -->

ここで $x = \beta_2$ における $\min_i f_i(x)$ の値に着目すると、

$$
  \begin{aligned}
    \min_i f_i(\beta_2) &\le f_{i_1}(\beta_2) \quad (\because \min \textrm{の定義})\\
    & < \beta_2 \quad (\because (3))
  \end{aligned}
$$

となるので、$(1)$ に矛盾する。


## Step 2: 解が存在する

:::details グラフによる直感的な証明

![step2-graph](/images/min-affine-equation/step2.png)

$\min_i \alpha_i = \alpha_j$ となる $j$ が存在する。
$x = \alpha_j$ において $\min_i f_i(x) = f_j(x)$ となることを示す。

これが成り立てば元の方程式 $x = \min_i f_i(x)$ の解が存在して $\min_i \alpha_i$ と表せることが示せる。

$\min_i f_i(x) = f_j(x)$ とならない可能性があるとすれば、$x = \alpha_j$ において $f_k(x) < f_j(x)$ となる $k$ が存在するということになるが、これがありえないことを示す。
$y = f_k(x) = a_k x + b_k$ は $a_k < 1$ なので、$y = x$ と $y = f_k(x)$ の交点の $x$ 座標 $\alpha_k$ は $\alpha_j$ より小さくなることが示せる。
これは $\min_i \alpha_i = \alpha_j$ に矛盾する。
:::

$\min$ の定義から $\min_i \alpha_i = \alpha_j$ となる $j$ が存在する。

さらに、$\min$ の定義から $\min_i f_i (\alpha_j) \le f_j (\alpha_j)$ が成り立つ。この不等式の等号が成立するかどうかで場合分けを行う。ただし、成り立たない場合は矛盾が生じることから空虚に真であることを示す。

### $\min_i f_i (\alpha_j) = f_j (\alpha_j)$ の場合

$$
  \min_i f_i (\alpha_j) = f_j(\alpha_j) = \alpha_j
$$

が成り立つので、$\alpha_j$ は $x = \min_i f_i(x)$ の解である。



### $\min_i f_i (\alpha_j) < f_j (\alpha_j)$ の場合

$\min$ の定義から $\min_i f_i(\alpha_j) = f_k(\alpha_j)$ となるような $k$ が存在する。

このとき、

$$
  f_k(\alpha_j) = \min_i f_i (\alpha_j) < f_j (\alpha_j) \ldots (4)
$$

$\alpha_j, \alpha_k$ はそれぞれ $x = f_j(x) = a_j x + b_j, x = f_k(x) = a_k x + b_k$ の解なので、

$$
  \alpha_j = \frac{b_j}{1 - a_j}, \alpha_k = \frac{b_k}{1 - a_k} \ldots (5)
$$

が成り立つ。

(4) より

$$
  \begin{aligned}
    f_k(\alpha_j) &< f_j(\alpha_j) \\
    a_k \alpha_j + b_k &< a_j \alpha_j + b_j \quad (\because f_j, f_k \text{の定義})\\
    a_k \left(  \frac{b_j}{1 - a_j} \right) + b_k &< a_j \left(  \frac{b_j}{1 - a_j} \right) + b_j \quad (\because (5))\\
    \therefore a_k b_j - a_j b_k - b_j + b_k &< 0 \ldots (6)
  \end{aligned}
$$

が成り立つ。


$$
  \begin{aligned}
    \alpha_k - \alpha_j 
    &= \frac{b_k}{1 - a_k} - \frac{b_j}{1 - a_j} = \frac{b_k (1 - a_j) - b_j (1 - a_k)}{(1 - a_k) (1 - a_j)} \\ 
    &= \frac{a_k b_j - a_j b_k - b_j + b_k}{(1 - a_k) (1 - a_j)} < 0 \quad (\because (6), a_j < 1, a_k < 1) \\
    \therefore \alpha_k &< \alpha_j
  \end{aligned}
$$

これは $\min_i \alpha_i = \alpha_j$ に矛盾するため、このケースは空虚に真である。
