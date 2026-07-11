---
title: "Σ Σ min(i, j) = Σ k^2"
emoji: "🧱"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["数学", "数え上げ"]
published: false
---

## 概要

$$
  \sum_{i = 1}^n \sum_{j = 1}^n \min(i, j) = \sum_{k = 1}^n k^2 \quad \cdots (*)
$$

## 既出

図形による証明がエレガントです。

https://math.stackexchange.com/questions/62167/a-combinatorial-proof-for-the-identity-sum-i-sum-j-mini-j-sum-k-k2

## 証明 1: 愚直に計算

$$
  \begin{align*}
    \sum_{k = 1}^n k^2 
    &= \sum_{k = 1}^n \left ( k(k - 1) + k \right ) \\
    &= \sum_{k = 1}^n \left ( \frac 1 3 k(k - 1) \left ((k + 1) - (k - 2) \right ) \right ) + \sum_{k = 1}^n k \\
    &= \frac 1 3 \sum_{k = 1}^n \left ((k - 1)k(k + 1) - (k - 2)(k - 1) k \right ) + \frac 1 2 n (n + 1) \\
    &= \frac 1 3 (n - 1)n(n + 1) + \frac 1 2 n (n + 1)  \\
    &= \frac 1 6 n(n + 1) (2n - 2 + 3) \\
    &= \frac 1 6 n(n + 1) (2n + 1) \\
    \sum_{i = 1}^n \sum_{j = 1}^n \min(i, j) 
    &= \sum_{i = 1}^n \left ( \sum_{j = 1}^i \min(i, j) + \sum_{j = i + 1}^n \min(i, j) \right ) \\
    &= \sum_{i = 1}^n \left ( \sum_{j = 1}^i j + \sum_{j = i + 1}^n i \right ) \\
    &= \sum_{i = 1}^n \left ( \frac 1 2 i (i + 1) + i (n - i) \right ) \\
    &= \sum_{i = 1}^n \left ( - \frac 1 2 i (i - 1) + n i \right ) \\
    &= - \frac 1 2 \cdot \frac 1 3 (n - 1)n(n + 1) + n \cdot \frac 1 2 n (n + 1)  \\
    &= \frac 1 6 n (n + 1) (- (n - 1) + 3n) \\
    &= \frac 1 6 n (n + 1) (2n + 1)
  \end{align*}
$$

## 証明 2: 図形的発想

https://math.stackexchange.com/questions/62167/a-combinatorial-proof-for-the-identity-sum-i-sum-j-mini-j-sum-k-k2 の図が非常にわかりやすいです。


$n \times n$ のグリッドを考える。
上から $i$ 行目、左から $j$ 列目のマスを $(i, j)$ とする。

マス $(i, j)$ に $\min(i, j)$ を書き込む。
(*) の左辺はこれらのマスに書かれた数の和である。

### 例: $n = 5$

```
1 1 1 1 1
1 2 2 2 2
1 2 3 3 3
1 2 3 4 4
1 2 3 4 5
```

### 発想

このグリッドを平面ではなく立体として見る。
各マスには、そこに書かれた個数だけブロックが積み重なっているとする。
そうすると、求めたい値はそのブロックの個数となる。

ここでさらに立体的に考えて、各 $k$ 段目のブロックをまとめて足し合わせるとする。
1 段目のブロックは $n \times n$ 個、
2 段目のブロックは $(n - 1) \times (n - 1)$ 個、
...
$k$ 段目のブロックは $(n + 1 - k) \times (n + 1 - k)$ 個
であるから、ブロックの総数は

$$
  \sum_{k = 1}^n (n + 1 - k)^2
$$

となる。$k' = n + 1 - k$ とおくと、$1 \le k' \le n$ なので、まさに (*) の右辺の形になる。

$$
  \sum_{k = 1}^n k^2
$$

## 証明 3: 主客転倒

$(*)$ の左辺を計算するにあたって、$i, j$ を固定するのではなく、$k = \min(i, j)$ を固定したときの $(i, j)$ の個数を数え上げる。
これは、$i, j$ ともに $k$ 以上である組み合わせのうち、いずれかは $k$ である、すなわち「ともに $k + 1$ 以上」ではない組み合わせの総数。

$i, j$ がともに $k$ 以上である組み合わせの総数を $C(k)$ とおくと、$k = \min(i, j)$ となる $(i, j)$ の個数は、

$$
  \begin{aligned}
    &  C(k) - C(k + 1) \\ 
    &= (n - k + 1)^2 - (n - k)^2 \\
    &= 2(n - k) + 1
  \end{aligned}
$$

よって、

$$
  \begin{aligned}
    \sum_{i = 1}^n \sum_{j = 1}^n \min(i, j) 
    &= \sum_{k = 1}^n k \cdot \left ( 2 (n - k) + 1 \right ) \\
    &= -2 \sum_{k = 1}^n k (k - 1) + (2n - 1) \sum_{k = 1}^n k \\
    &= - \frac 2 3 (n - 1)n(n + 1) + (2n - 1) \frac 1 2 n (n + 1) \\
    &= \frac 1 6 n(n + 1) (-4n + 4 + 6n - 3) \\
    &= \frac 1 6 n(n + 1) (2n + 1) 
  \end{aligned}
$$

となり、(*) の等式の右辺に一致する。

## ケーススタディ

$n \times n$ のグリッドに含まれる $k \times k \ (1 \le k \le n)$ の正方形の総数は $(*)$ の左辺に一致する。

### 証明

右下のマスが $(i, j)$ である正方形の個数は $\min(i, j)$ である。
(一辺の長さは $1, 2, \ldots, \min(i, j)$ から選べるため。)

そのため、求める値は 

$$
  \sum_{i = 1}^n \sum_{j = 1}^n \min(i, j) 
$$

となる。
したがって、$n \times n$ のグリッドに含まれる正方形の総数は、$(*)$ より

$$
  \sum_{k = 1}^n k^2
$$

でもある。
