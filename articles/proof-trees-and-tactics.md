---
title: "証明木から証明項を構築する"
emoji: "🌳"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["証明木", "lean"]
published: true
---

## 概要

Lean や Rocq のようなカリー・ハワード対応に基づく定理証明支援系では、基本的に tactic と呼ばれるコマンドを使って証明を進めます。裏では処理系が tactic から証明項を構築し、最終的に得られた証明項の型検査をすることで証明全体の正しさの検証を行います。

人間が最初から証明項を与えることも可能ですが、与えられた命題の証明項を直接与えるのはかなり難しいです。一方で、tactic で証明を進めるのはかなりやりやすいです。この違いは背景にある証明木を見てみるとわかりやすいです。

この記事では以下を見ていきます。
1. 題材とする命題からどのような証明木が構築できるのか
1. tactic と証明木の構築のつながり
1. 証明木から機械的に証明項を構築する方法

## 結論

- 証明木は根から葉へ向かって構築できる
  - tactic での証明もこのステップ
- 証明項は証明木の葉から根に向かって機械的に構築できる
- tactic での証明が書ける → 証明木が書ける → 証明項を構築できる

## 題材

$$
  \lnot \lnot \lnot P \to \lnot P
$$

ぱっと証明項が見えづらいのでこちらの命題を選びます。

### 変形

本記事では否定の形を特別視したくないため、一般化します。

まず、一般的な直観主義論理と同じく $\lnot P$ は $P \to \bot$ の別記であるとします ($\bot$ は矛盾を意味します)。
そうすると、

$$
  (((P \to \bot) \to \bot) \to \bot) \to (P \to \bot)
$$

と表せます。
($\to$ は右結合のため、一番右の $(P \to \bot)$ のかっこは外せますが、わかりやすさのためつけています。)

### 証明する命題

上記の命題は矛盾を特別視することなく証明可能なため、より一般化した、

$$
  (((P \to Q) \to Q) \to Q) \to (P \to Q)
$$

という命題を以下では扱います。
最後に $Q := \bot$ で置き換えるともとの命題に対する証明が得られます。

## 命題から証明項を直接与えるのは難しい

いきなりですが、上記の命題に対する証明項 (の一つ) は以下です。

$$
  λf. λp. f (λg. g\ p)
$$

普通のプログラミング言語になれている人だと以下のほうが読みやすいかもしれません。

```
fun f -> fun p -> f (fun g -> g p)
```

上記の命題からこの証明項を一発で思いつくのはかなり難しいと思います。特に $f (λg. g\ p)$ の部分が難しい気がします。

$(((P \to Q) \to Q) \to Q) \to (P \to$ の部分を見て `fun f -> fun p -> ` まではスッと思いつくかもしれませんが、最後の $Q$ という命題だけを頼りに `f (fun g -> g p)` を直接構築するのは難しそうです。

一方で定理証明支援系を使ったことがある方だと、tactic を使いながらサクサク証明できるかもしれません。

そして、実は全く同じことを証明木の構築でも行うことができます。


## 証明体系

ここでは、含意 (ならば) だけを扱う自然演繹の証明体系を使います。

:::message
標準的な体系の簡易版の定義なのですでに何かしらの体系に理解がある方は読み飛ばせます。
よくわからない場合も 3 つの推論規則の形だけ確認できれば大丈夫です。
:::

### 構文

- 命題変数 $P, Q$
- 命題 $A, B ::= P \mid Q \mid A \to B$
- 文脈 $\Gamma ::= \emptyset \mid \Gamma, A$

今回の体系で扱う記号や構文を導入します。
命題変数は具体的な命題 (原子命題) を抽象的に表す変数です。

命題はメタ変数 $A, B$ を使って再帰的に定義しています。たとえば $P, Q, P \to P, P \to Q, (P \to Q) \to P$ などは全て命題です。

文脈は命題の集合を表します。たとえば $\emptyset$ や $P, Q$ です (この体系では $\{\cdot\}$ のかっこは省略します)。

ここまでで定めたのは、どのような式や文脈を書けるかです。含意と文脈が証明の中でどんな役割を持つかは、このあと推論規則で示します。

### 判断

命題の証明では「何かが成り立つ」ということを示していくことになります。その「何かが成り立つ」ことを表した構文を**判断** (**judgment**) と呼び、以下で表します。

$$
  \Gamma \vdash A
$$

直感的には $\Gamma$ に含まれる命題が成り立つならば $A$ が成り立つというものです。

### 推論規則

推論規則は、どのような判断を導出できるかを定めます。
推論規則は、真ん中の横線を境に上側が前提、下側が結論であり、上側の全ての判断が成り立つならば下側の判断が導けることを表しています。

$$
\begin{array}{cll}
\dfrac{}{\Gamma \vdash A}
  & (\text{where } A \in \Gamma)
  & \mathrm{Hyp}
  \\[1em]
\dfrac{\Gamma, A \vdash B}{\Gamma \vdash A \to B}
  & & {\to}I
  \\[1em]
\dfrac{\Gamma \vdash A \to B \qquad \Gamma \vdash A}{\Gamma \vdash B}
  & & {\to}E
\end{array}
$$

$\mathrm{Hyp}$ は、$A$ が $\Gamma$ に含まれていれば $\Gamma \vdash A$ を導けるという規則です。この規則によって、文脈に並べた命題は仮定として使えるという意味が与えられたことになります。

${\to}I$ は、$\Gamma$ に $A$ を仮定として加えて $B$ を導ければ、元の文脈 $\Gamma$ で $A \to B$ を導けるという規則です。${\to}I$ は $A \to B$ がその構成子 $A, B$ からどのように作られるかを表しており、そのような規則は**導入規則** (**Introduction rule**) と呼ばれます。

${\to}E$ は、同じ文脈 $\Gamma$ のもとで $A \to B$ と $A$ を導ければ、$B$ を導けるという規則です。論理結合子 $\to$ に着目すると、これは $A \to B$ がどのように使われるかを表しており、**除去規則** (**Elimination rule**) と呼ばれます。

このように、一般にある論理結合子について導入規則と除去規則によりその意味を与えることができます。この例では $\to$ に一般的な含意 (ならば) の意味をもたせることができました。


## 証明木の構築

では上記の推論規則をもとに実際に $(((P \to Q) \to Q) \to Q) \to (P \to Q)$ の証明木を書いていきます。

証明木の構築のコツは以下です。
- 根から葉に向かって推論規則を適用
- 証明すべき判断の形を見てどの推論規則を適用できるか決める

今回の構築に限って言えば以下のパターンマッチで機械的に構築可能です。
- $\Gamma \vdash A \to B$ は ${\to}I$ を使って $\Gamma, A \vdash B$ にする
- $\Gamma, A \to B \vdash B$ は ${\to}E$ を使って $\Gamma, A \to B \vdash A$ にする

### 構築

では実際に証明木を構築します。

```html-embed
<div class="proof-demo" role="group" aria-label="文脈付き証明木の組み立て">
  <input id="pt0" name="proof-step" type="radio" aria-label="1枚目。初期状態" checked>
  <input id="pt1" name="proof-step" type="radio" aria-label="2枚目。含意導入を適用">
  <input id="pt2" name="proof-step" type="radio" aria-label="3枚目。含意導入を適用">
  <input id="pt3" name="proof-step" type="radio" aria-label="4枚目。含意除去を適用">
  <input id="pt4" name="proof-step" type="radio" aria-label="5枚目。仮定規則を適用">
  <input id="pt5" name="proof-step" type="radio" aria-label="6枚目。含意導入を適用">
  <input id="pt6" name="proof-step" type="radio" aria-label="7枚目。含意除去を適用">
  <input id="pt7" name="proof-step" type="radio" aria-label="8枚目。仮定規則を適用">
  <input id="pt8" name="proof-step" type="radio" aria-label="9枚目。仮定規則を適用">
  <input id="pt9" name="proof-step" type="radio" aria-label="10枚目。完成">

  <div class="proof-controls">
    <div class="proof-step" data-step="0">
      <span class="step-arrow" aria-hidden="true">←</span>
      <span class="step-info">
        <span>初期状態</span>
        <span class="step-count">1 / 10</span>
      </span>
      <label class="step-arrow" for="pt1" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="1">
      <label class="step-arrow" for="pt0" title="前のステップ">←</label>
      <span class="step-info">
        <span>→I</span>
        <span class="step-count">2 / 10</span>
      </span>
      <label class="step-arrow" for="pt2" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="2">
      <label class="step-arrow" for="pt1" title="前のステップ">←</label>
      <span class="step-info">
        <span>→I</span>
        <span class="step-count">3 / 10</span>
      </span>
      <label class="step-arrow" for="pt3" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="3">
      <label class="step-arrow" for="pt2" title="前のステップ">←</label>
      <span class="step-info">
        <span>→E</span>
        <span class="step-count">4 / 10</span>
      </span>
      <label class="step-arrow" for="pt4" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="4">
      <label class="step-arrow" for="pt3" title="前のステップ">←</label>
      <span class="step-info">
        <span>Hyp</span>
        <span class="step-count">5 / 10</span>
      </span>
      <label class="step-arrow" for="pt5" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="5">
      <label class="step-arrow" for="pt4" title="前のステップ">←</label>
      <span class="step-info">
        <span>→I</span>
        <span class="step-count">6 / 10</span>
      </span>
      <label class="step-arrow" for="pt6" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="6">
      <label class="step-arrow" for="pt5" title="前のステップ">←</label>
      <span class="step-info">
        <span>→E</span>
        <span class="step-count">7 / 10</span>
      </span>
      <label class="step-arrow" for="pt7" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="7">
      <label class="step-arrow" for="pt6" title="前のステップ">←</label>
      <span class="step-info">
        <span>Hyp</span>
        <span class="step-count">8 / 10</span>
      </span>
      <label class="step-arrow" for="pt8" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="8">
      <label class="step-arrow" for="pt7" title="前のステップ">←</label>
      <span class="step-info">
        <span>Hyp</span>
        <span class="step-count">9 / 10</span>
      </span>
      <label class="step-arrow" for="pt9" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="9">
      <label class="step-arrow" for="pt8" title="前のステップ">←</label>
      <span class="step-info">
        <span>完成</span>
        <span class="step-count">10 / 10</span>
      </span>
      <span class="step-arrow" aria-hidden="true">→</span>
    </div>
  </div>

  <div class="proof-view">
    <div class="proof-tree" role="group" aria-label="証明木。結論は一番下">
      <div class="branch">
        <div class="premises" data-show="1 2 3 4 5 6 7 8 9">
          <div class="branch">
            <div class="premises" data-show="2 3 4 5 6 7 8 9">
              <div class="branch">
                <div class="premises" data-show="3 4 5 6 7 8 9">
                  <div class="branch">
                    <span class="inference" data-show="4 5 6 7 8 9" data-rule="4">Hyp</span>
                    <span class="judgment" data-show="3 4 9">
                      <math>
                        <mrow class="context"><mrow data-highlight="4"><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi></mrow><mo>,</mo><mi>P</mi></mrow>
                        <mo lspace="0.35em" rspace="0.35em">⊢</mo>
                        <mrow class="conclusion" data-highlight="4"><mrow class="match-single" data-highlight="3"><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo></mrow><mo data-highlight="3">→</mo><mi data-highlight="3" class="match-double">Q</mi></mrow>
                      </math>
                    </span>
                    <span class="judgment" data-show="5 6 7 8">
                      <math aria-label="5枚目で Hyp を適用した判断を省略"><mo>⋯</mo></math>
                    </span>
                  </div>
                  <div class="branch">
                    <div class="premises" data-show="5 6 7 8 9">
                      <div class="branch">
                        <div class="premises" data-show="6 7 8 9">
                          <div class="branch">
                            <span class="inference" data-show="7 8 9" data-rule="7">Hyp</span>
                            <span class="judgment">
                              <math>
                                <mrow class="context"><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo>,</mo><mi>P</mi><mo>,</mo><mrow data-highlight="7"><mi>P</mi><mo>→</mo><mi>Q</mi></mrow></mrow>
                                <mo lspace="0.35em" rspace="0.35em">⊢</mo>
                                <mrow class="conclusion" data-highlight="7"><mi data-highlight="6">P</mi><mo data-highlight="6">→</mo><mi data-highlight="6">Q</mi></mrow>
                              </math>
                            </span>
                          </div>
                          <div class="branch">
                            <span class="inference" data-show="8 9" data-rule="8">Hyp</span>
                            <span class="judgment">
                              <math>
                                <mrow class="context"><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo>,</mo><mi data-highlight="8">P</mi><mo>,</mo><mi>P</mi><mo>→</mo><mi>Q</mi></mrow>
                                <mo lspace="0.35em" rspace="0.35em">⊢</mo>
                                <mrow class="conclusion"><mi data-highlight="6 8">P</mi></mrow>
                              </math>
                            </span>
                          </div>
                        </div>
                        <span class="inference" data-show="6 7 8 9" data-rule="6">→E</span>
                        <span class="judgment">
                          <math>
                            <mrow class="context"><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo>,</mo><mi>P</mi><mo>,</mo><mrow data-highlight="5"><mi>P</mi><mo>→</mo><mi>Q</mi></mrow></mrow>
                            <mo lspace="0.35em" rspace="0.35em">⊢</mo>
                            <mrow class="conclusion"><mi data-highlight="5 6">Q</mi></mrow>
                          </math>
                        </span>
                      </div>
                    </div>
                    <span class="inference" data-show="5 6 7 8 9" data-rule="5">→I</span>
                    <span class="judgment">
                      <math>
                        <mrow class="context"><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo>,</mo><mi>P</mi></mrow>
                        <mo lspace="0.35em" rspace="0.35em">⊢</mo>
                        <mrow class="conclusion">
                          <mrow class="match-single" data-highlight="3"><mrow data-highlight="5"><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo></mrow><mo data-highlight="5">→</mo><mi data-highlight="5">Q</mi></mrow>
                        </mrow>
                      </math>
                    </span>
                  </div>
                </div>
                <span class="inference" data-show="3 4 5 6 7 8 9" data-rule="3">→E</span>
                <span class="judgment">
                  <math>
                    <mrow class="context"><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo>,</mo><mi data-highlight="2">P</mi></mrow>
                    <mo lspace="0.35em" rspace="0.35em">⊢</mo>
                    <mrow class="conclusion"><mi data-highlight="2 3" class="match-double">Q</mi></mrow>
                  </math>
                </span>
              </div>
            </div>
            <span class="inference" data-show="2 3 4 5 6 7 8 9" data-rule="2">→I</span>
            <span class="judgment">
              <math>
                <mrow class="context match-single" data-highlight="1"><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi></mrow>
                <mo lspace="0.35em" rspace="0.35em">⊢</mo>
                <mrow class="conclusion match-double" data-highlight="1"><mi data-highlight="2">P</mi><mo data-highlight="2">→</mo><mi data-highlight="2">Q</mi></mrow>
              </math>
            </span>
          </div>
        </div>
        <span class="inference" data-show="1 2 3 4 5 6 7 8 9" data-rule="1">→I</span>
        <span class="judgment">
          <math>
            <mrow class="context"><mo>∅</mo></mrow>
            <mo lspace="0.35em" rspace="0.35em">⊢</mo>
            <mrow class="conclusion"><mrow class="match-single" data-highlight="1"><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo></mrow><mo data-highlight="1">→</mo><mrow class="match-double" data-highlight="1"><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo></mrow></mrow>
          </math>
        </span>
      </div>
    </div>
    <div class="proof-description">
      <div>
        <p data-show="0">証明したい命題を証明木の根に置き、文脈は空でスタートします。</p>
        <p data-show="1">
          この命題の一番外側は <math><mi>A</mi><mo>→</mo><mi>B</mi></math> の形です。そこで、結論がこの形になる規則 →I を適用できます。
          すると <math><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi></math> が仮定に加わり、示すべき命題は <math><mi>P</mi><mo>→</mo><mi>Q</mi></math> になります。
        </p>
        <p data-show="2">こちらも同様に <math><mi>A</mi><mo>→</mo><mi>B</mi></math> の形なので、→I を適用します。</p>
        <p data-show="3">
          文脈を見ると <math><mi>Q</mi></math> を結論とする含意があるので、→E を適用します。
          右の枝で示すべき命題は <math><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi></math> になります。
        </p>
        <p data-show="4">
          左の枝の結論は文脈にある命題なので、Hyp を適用できます。
          Hyp には前提となる判断がないので、この部分はここで証明完了です。
        </p>
        <p data-show="5 6 7 8">
          以降、同様に結論の形と文脈を見て、→I、→E、Hyp を機械的に適用します。
        </p>
        <div class="proof-summary" data-show="9">
          <p>証明木で示すべきことが残っている部分がなくなったのでこれで証明木が完成しました。</p>
        </div>
      </div>
      <div class="proof-rule-reference" data-show="1 2 3 4 5 6 7 8">
        <div data-show="1 2 5">
          <math display="block" aria-label="含意導入規則">
            <mfrac>
              <mrow><mi>Γ</mi><mo>,</mo><mi>A</mi><mo>⊢</mo><mi>B</mi></mrow>
              <mrow><mi>Γ</mi><mo>⊢</mo><mi>A</mi><mo>→</mo><mi>B</mi></mrow>
            </mfrac>
            <mspace width="0.5em"/>
            <mtext>→I</mtext>
          </math>
        </div>
        <div data-show="3 6">
          <math display="block" aria-label="含意除去規則">
            <mfrac>
              <mrow>
                <mi>Γ</mi><mo>⊢</mo><mi>A</mi><mo>→</mo><mi>B</mi>
                <mspace width="1em"/>
                <mi>Γ</mi><mo>⊢</mo><mi>A</mi>
              </mrow>
              <mrow><mi>Γ</mi><mo>⊢</mo><mi>B</mi></mrow>
            </mfrac>
            <mspace width="0.5em"/>
            <mtext>→E</mtext>
          </math>
        </div>
        <div data-show="4 7 8">
          <math display="block" aria-label="仮定規則">
            <mfrac>
              <mrow></mrow>
              <mrow><mi>Γ</mi><mo>⊢</mo><mi>A</mi></mrow>
            </mfrac>
            <mspace width="0.5em"/>
            <mtext>Hyp</mtext>
          </math>
          <math display="block" aria-label="適用条件">
            <mo>(</mo><mtext>where</mtext><mspace width="0.3em"/><mi>A</mi><mo>∈</mo><mi>Γ</mi><mo>)</mo>
          </math>
        </div>
      </div>
    </div>
  </div>
</div>

<style>
  body { margin: 0; }

  .proof-demo {
    --line: #8b8b8b;
    --accent: #b00020;
    box-sizing: border-box;
    position: relative;
    margin-inline: auto;
    padding: 12px;
    color: #000;
    background: #fff;
    font: 14px/1.45 system-ui, sans-serif;
  }

  .proof-demo > input {
    position: absolute;
    inline-size: 1px;
    block-size: 1px;
    opacity: 0;
  }

  .proof-controls { width: fit-content; margin-inline: auto; }

  #pt0:checked ~ .proof-controls,
  #pt9:checked ~ .proof-controls {
    --line: #000;
    --accent: #000;
  }

  .proof-step {
    display: grid;
    grid-template-columns: 40px 9ch 40px;
    align-items: center;
    gap: 8px;
    text-align: center;
    white-space: nowrap;
  }

  .step-arrow {
    display: inline-grid;
    place-items: center;
    min-height: 36px;
    border: 1px solid var(--line);
    border-radius: 5px;
    font-size: 19px;
  }

  label.step-arrow {
    cursor: pointer;
  }

  label.step-arrow:hover { background: #f5f5f5; }
  span.step-arrow { opacity: 0.35; }

  .step-info { display: grid; line-height: 1.3; }
  .step-count { font-size: 12px; font-variant-numeric: tabular-nums; }

  .proof-demo > input:focus-visible ~ .proof-controls {
    outline: 2px solid var(--accent);
    outline-offset: 3px;
  }

  #pt0:checked ~ .proof-controls [data-step]:not([data-step="0"]),
  #pt1:checked ~ .proof-controls [data-step]:not([data-step="1"]),
  #pt2:checked ~ .proof-controls [data-step]:not([data-step="2"]),
  #pt3:checked ~ .proof-controls [data-step]:not([data-step="3"]),
  #pt4:checked ~ .proof-controls [data-step]:not([data-step="4"]),
  #pt5:checked ~ .proof-controls [data-step]:not([data-step="5"]),
  #pt6:checked ~ .proof-controls [data-step]:not([data-step="6"]),
  #pt7:checked ~ .proof-controls [data-step]:not([data-step="7"]),
  #pt8:checked ~ .proof-controls [data-step]:not([data-step="8"]),
  #pt9:checked ~ .proof-controls [data-step]:not([data-step="9"]) { display: none; }

  .proof-tree {
    --judgment-height: 26px;
    --inference-height: 18px;
    --max-depth: 6;
    overflow-x: auto;
    padding: 10px 3px 4px;
    font-family: "Latin Modern Math", "STIX Two Math", "Cambria Math", Cambria, serif;
  }

  .proof-tree math { font-family: inherit; }

  .proof-description {
    display: grid;
    grid-template-columns: minmax(0, 2fr) minmax(0, 1fr);
    align-items: center;
    gap: 12px;
    margin: 10px auto 0;
    line-height: 1.55;
  }

  #pt0:checked ~ .proof-view .proof-description,
  #pt9:checked ~ .proof-view .proof-description {
    max-inline-size: 62ch;
    grid-template-columns: minmax(0, 1fr);
  }

  .proof-description p { margin: 0; }

  .proof-rule-reference {
    padding: 10px 8px;
    border: 1px solid var(--line);
    border-radius: 5px;
    overflow-x: auto;
    overflow-y: hidden;
    font: 16px "Latin Modern Math", "STIX Two Math", "Cambria Math", Cambria, serif;
  }

  .proof-rule-reference math { font-family: inherit; }

  @media (max-width: 560px) {
    .proof-description { grid-template-columns: minmax(0, 1fr); }
  }
  .proof-summary p + p { margin-block-start: 0.5em; }

  .branch { display: grid; justify-items: center; align-content: end; }
  .proof-tree > .branch {
    width: max-content;
    min-block-size: calc(var(--max-depth) * (var(--judgment-height) + var(--inference-height)));
    margin-inline: auto;
  }

  .premises { display: flex; align-items: end; gap: 10px; padding-inline: 4px; }

  .judgment {
    box-sizing: border-box;
    display: grid;
    place-items: center;
    block-size: var(--judgment-height);
    font-size: 16px;
    line-height: 1.25;
    padding-inline: 5px;
    border-radius: 4px;
    white-space: nowrap;
  }

  .inference {
    box-sizing: border-box;
    display: grid;
    grid-template-columns: 1fr auto;
    align-items: center;
    gap: 5px;
    justify-self: stretch;
    min-width: 56px;
    block-size: var(--inference-height);
    color: #000;
    font-size: 12px;
    line-height: 1.2;
    white-space: nowrap;
  }

  .inference::before {
    content: "";
    border-block-start: 1px solid #000;
  }

  #pt1:checked ~ .proof-view [data-rule="1"],
  #pt2:checked ~ .proof-view [data-rule="2"],
  #pt3:checked ~ .proof-view [data-rule="3"],
  #pt4:checked ~ .proof-view [data-rule="4"],
  #pt5:checked ~ .proof-view [data-rule="5"],
  #pt6:checked ~ .proof-view [data-rule="6"],
  #pt7:checked ~ .proof-view [data-rule="7"],
  #pt8:checked ~ .proof-view [data-rule="8"] { color: var(--accent); }

  #pt0:checked ~ .proof-view [data-show]:not([data-show~="0"]),
  #pt1:checked ~ .proof-view [data-show]:not([data-show~="1"]),
  #pt2:checked ~ .proof-view [data-show]:not([data-show~="2"]),
  #pt3:checked ~ .proof-view [data-show]:not([data-show~="3"]),
  #pt4:checked ~ .proof-view [data-show]:not([data-show~="4"]),
  #pt5:checked ~ .proof-view [data-show]:not([data-show~="5"]),
  #pt6:checked ~ .proof-view [data-show]:not([data-show~="6"]),
  #pt7:checked ~ .proof-view [data-show]:not([data-show~="7"]),
  #pt8:checked ~ .proof-view [data-show]:not([data-show~="8"]),
  #pt9:checked ~ .proof-view [data-show]:not([data-show~="9"]) { display: none; }

  .proof-view [data-highlight] { --match-underline: 0; }
  .proof-view .match-single { --match-underline: 1px solid currentColor; }
  .proof-view .match-double { --match-underline: 3px double currentColor; }

  #pt1:checked ~ .proof-view [data-highlight~="1"],
  #pt2:checked ~ .proof-view [data-highlight~="2"],
  #pt3:checked ~ .proof-view [data-highlight~="3"],
  #pt4:checked ~ .proof-view [data-highlight~="4"],
  #pt5:checked ~ .proof-view [data-highlight~="5"],
  #pt6:checked ~ .proof-view [data-highlight~="6"],
  #pt7:checked ~ .proof-view [data-highlight~="7"],
  #pt8:checked ~ .proof-view [data-highlight~="8"] {
    color: var(--accent);
    font-weight: 700;
  }

  #pt1:checked ~ .proof-view [data-highlight~="1"],
  #pt3:checked ~ .proof-view [data-highlight~="3"] {
    border-block-end: var(--match-underline);
  }

</style>
```

10 / 10 で完成した証明木を見ると大きく複雑に見えますが、一つひとつのステップは推論規則の単純な適用であることがわかりました。


## 証明木と tactic の関係

tactic での証明は、実は証明木を構築するステップとつながっています。
そのつながりを再度証明木を作ることで確認します。

定理証明支援系は何でもよいですが、ここでは Lean を例にします。
左下が Lean のコード、右下がそのインタラクティブ画面です。

このあと証明項を構築する際に役立つので、命題を仮定に加えるときに名前 ($f$ など) を付けるようにしておきます。
(文脈に $f: P$ があれば、$f$ は命題 $P$ に対する証明とみなすことができます。)

```html-embed
<div class="proof-demo" role="group" aria-label="文脈付き証明木の組み立て">
  <input id="pt0" name="proof-step" type="radio" aria-label="1枚目。初期状態" checked>
  <input id="pt1" name="proof-step" type="radio" aria-label="2枚目。intro f">
  <input id="pt2" name="proof-step" type="radio" aria-label="3枚目。intro p">
  <input id="pt3" name="proof-step" type="radio" aria-label="4枚目。apply f">
  <input id="pt4" name="proof-step" type="radio" aria-label="5枚目。intro g">
  <input id="pt5" name="proof-step" type="radio" aria-label="6枚目。apply g">
  <input id="pt6" name="proof-step" type="radio" aria-label="7枚目。exact p">

  <div class="proof-controls">
    <div class="proof-step" data-step="0">
      <span class="step-arrow" aria-hidden="true">←</span>
      <span class="step-info">
        <span>初期状態</span>
        <span class="step-count">1 / 7</span>
      </span>
      <label class="step-arrow" for="pt1" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="1">
      <label class="step-arrow" for="pt0" title="前のステップ">←</label>
      <span class="step-info">
        <code>intro f</code>
        <span class="step-count">2 / 7</span>
      </span>
      <label class="step-arrow" for="pt2" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="2">
      <label class="step-arrow" for="pt1" title="前のステップ">←</label>
      <span class="step-info">
        <code>intro p</code>
        <span class="step-count">3 / 7</span>
      </span>
      <label class="step-arrow" for="pt3" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="3">
      <label class="step-arrow" for="pt2" title="前のステップ">←</label>
      <span class="step-info">
        <code>apply f</code>
        <span class="step-count">4 / 7</span>
      </span>
      <label class="step-arrow" for="pt4" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="4">
      <label class="step-arrow" for="pt3" title="前のステップ">←</label>
      <span class="step-info">
        <code>intro g</code>
        <span class="step-count">5 / 7</span>
      </span>
      <label class="step-arrow" for="pt5" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="5">
      <label class="step-arrow" for="pt4" title="前のステップ">←</label>
      <span class="step-info">
        <code>apply g</code>
        <span class="step-count">6 / 7</span>
      </span>
      <label class="step-arrow" for="pt6" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="6">
      <label class="step-arrow" for="pt5" title="前のステップ">←</label>
      <span class="step-info">
        <code>exact p</code>
        <span class="step-count">7 / 7</span>
      </span>
      <span class="step-arrow" aria-hidden="true">→</span>
    </div>
  </div>

  <div class="proof-view">
    <div class="proof-tree" role="group" aria-label="証明木。結論は一番下">
      <div class="branch">
        <div class="premises" data-show="1 2 3 4 5 6">
          <div class="branch">
            <div class="premises" data-show="2 3 4 5 6">
              <div class="branch">
                <div class="premises" data-show="3 4 5 6">
                  <div class="branch">
                    <span class="inference" data-show="3 4 5 6" data-rule="3">Hyp</span>
                    <span class="judgment" data-show="3">
                      <math>
                        <mrow class="context"><mi data-highlight="3">f</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mrow><mrow class="match-single" data-highlight="3"><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo></mrow><mo data-highlight="3">→</mo><mi data-highlight="3" class="match-double">Q</mi></mrow><mo>,</mo><mi>p</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mi>P</mi></mrow>
                        <mo lspace="0.35em" rspace="0.35em">⊢</mo>
                        <mrow class="conclusion"><mrow class="match-single" data-highlight="3"><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo></mrow><mo data-highlight="3">→</mo><mi data-highlight="3" class="match-double">Q</mi></mrow>
                      </math>
                    </span>
                    <span class="judgment" data-show="4 5 6">
                      <math aria-label="4枚目で使った仮定の判断を省略"><mo>⋯</mo></math>
                    </span>
                  </div>
                  <div class="branch">
                    <div class="premises" data-show="4 5 6">
                      <div class="branch">
                        <div class="premises" data-show="5 6">
                          <div class="branch">
                            <span class="inference" data-show="5 6" data-rule="5">Hyp</span>
                            <span class="judgment">
                              <math>
                                <mrow class="context"><mi>f</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo>,</mo><mi>p</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mi>P</mi><mo>,</mo><mi data-highlight="5">g</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mrow><mi data-highlight="5" class="match-single">P</mi><mo data-highlight="5">→</mo><mi data-highlight="5" class="match-double">Q</mi></mrow></mrow>
                                <mo lspace="0.35em" rspace="0.35em">⊢</mo>
                                <mrow class="conclusion"><mi data-highlight="5" class="match-single">P</mi><mo data-highlight="5">→</mo><mi data-highlight="5" class="match-double">Q</mi></mrow>
                              </math>
                            </span>
                          </div>
                          <div class="branch">
                            <span class="inference" data-show="6" data-rule="6">Hyp</span>
                            <span class="judgment">
                              <math>
                                <mrow class="context"><mi>f</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo>,</mo><mi data-highlight="6">p</mi><mo data-highlight="6" lspace="0.15em" rspace="0.15em">:</mo><mi data-highlight="6">P</mi><mo>,</mo><mi>g</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mi>P</mi><mo>→</mo><mi>Q</mi></mrow>
                                <mo lspace="0.35em" rspace="0.35em">⊢</mo>
                                <mrow class="conclusion"><mi data-highlight="5 6" class="match-single">P</mi></mrow>
                              </math>
                            </span>
                          </div>
                        </div>
                        <span class="inference" data-show="5 6" data-rule="5">→E</span>
                        <span class="judgment">
                          <math>
                            <mrow class="context"><mi>f</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo>,</mo><mi>p</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mi>P</mi><mo>,</mo><mi data-highlight="4 5">g</mi><mo data-highlight="4" lspace="0.15em" rspace="0.15em">:</mo><mrow data-highlight="4"><mi data-highlight="5" class="match-single">P</mi><mo data-highlight="5">→</mo><mi data-highlight="5" class="match-double">Q</mi></mrow></mrow>
                            <mo lspace="0.35em" rspace="0.35em">⊢</mo>
                            <mrow class="conclusion"><mi data-highlight="4 5" class="match-double">Q</mi></mrow>
                          </math>
                        </span>
                      </div>
                    </div>
                    <span class="inference" data-show="4 5 6" data-rule="4">→I</span>
                    <span class="judgment">
                      <math>
                        <mrow class="context"><mi>f</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo>,</mo><mi>p</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mi>P</mi></mrow>
                        <mo lspace="0.35em" rspace="0.35em">⊢</mo>
                        <mrow class="conclusion">
                          <mrow class="match-single" data-highlight="3"><mrow data-highlight="4"><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo></mrow><mo data-highlight="4">→</mo><mi data-highlight="4">Q</mi></mrow>
                        </mrow>
                      </math>
                    </span>
                  </div>
                </div>
                <span class="inference" data-show="3 4 5 6" data-rule="3">→E</span>
                <span class="judgment">
                  <math>
                    <mrow class="context"><mi data-highlight="3">f</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mrow><mrow class="match-single" data-highlight="3"><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo></mrow><mo data-highlight="3">→</mo><mi data-highlight="3" class="match-double">Q</mi></mrow><mo>,</mo><mi data-highlight="2">p</mi><mo data-highlight="2" lspace="0.15em" rspace="0.15em">:</mo><mi data-highlight="2">P</mi></mrow>
                    <mo lspace="0.35em" rspace="0.35em">⊢</mo>
                    <mrow class="conclusion"><mi data-highlight="2 3" class="match-double">Q</mi></mrow>
                  </math>
                </span>
              </div>
            </div>
            <span class="inference" data-show="2 3 4 5 6" data-rule="2">→I</span>
            <span class="judgment">
              <math>
                <mrow class="context match-single" data-highlight="1"><mi>f</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi></mrow>
                <mo lspace="0.35em" rspace="0.35em">⊢</mo>
                <mrow class="conclusion match-double" data-highlight="1"><mi data-highlight="2">P</mi><mo data-highlight="2">→</mo><mi data-highlight="2">Q</mi></mrow>
              </math>
            </span>
          </div>
        </div>
        <span class="inference" data-show="1 2 3 4 5 6" data-rule="1">→I</span>
        <span class="judgment">
          <math>
            <mrow class="context"><mo>∅</mo></mrow>
            <mo lspace="0.35em" rspace="0.35em">⊢</mo>
            <mrow class="conclusion"><mrow class="match-single" data-highlight="1"><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo></mrow><mo data-highlight="1">→</mo><mrow class="match-double" data-highlight="1"><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo></mrow></mrow>
          </math>
        </span>
      </div>
    </div>
    <div class="lean-panels">
      <pre class="lean-code" aria-label="対応する Lean のコード"><code>example (P Q : Prop) :
    (((P → Q) → Q) → Q) → (P → Q) := by<span data-show="1 2 3 4 5 6">
  intro f</span><span data-show="2 3 4 5 6">; intro p</span><span data-show="3 4 5 6">
  apply f</span><span data-show="4 5 6">; intro g</span><span data-show="5 6">
  apply g</span><span data-show="6">; exact p</span></code></pre>
      <div class="lean-state" role="group" aria-label="Lean の文脈とゴール">
        <div data-show="0 1 2 3 4 5">
          <div><strong>P Q</strong> : Prop</div>
          <div data-show="1 2 3 4 5"><strong>f</strong> : ((P → Q) → Q) → Q</div>
          <div data-show="2 3 4 5"><strong>p</strong> : P</div>
          <div data-show="4 5"><strong>g</strong> : P → Q</div>
          <div class="lean-target" data-show="0"><strong>⊢</strong> (((P → Q) → Q) → Q) → P → Q</div>
          <div class="lean-target" data-show="1"><strong>⊢</strong> P → Q</div>
          <div class="lean-target" data-show="2 4"><strong>⊢</strong> Q</div>
          <div class="lean-target" data-show="3"><strong>⊢</strong> (P → Q) → Q</div>
          <div class="lean-target" data-show="5"><strong>⊢</strong> P</div>
        </div>
        <div data-show="6">No goals</div>
      </div>
    </div>
    <div class="lean-explanation">
      <div data-show="0">
        <p>左のようなステートメントを書くとインタラクティブな画面に右のような証明の進行状態が表示されます。</p>
      </div>
      <div data-show="1">
        <p>
          <code>intro f</code> はゴールが A → B のとき、A を仮定に加え、ゴールを B にします。
          ここでの <code>intro</code> は、まさに含意の導入規則 (Introduction rule)の適用です。
        </p>
        <p>
          Lean に合わせて、文脈に命題を加えるときに <code>f</code> という名前を付けておきます。
          この名前は、あとで証明項を組み立てるときに役立ちます。
        </p>
      </div>
      <div data-show="2">
        <p>こちらも同様です。</p>
      </div>
      <div data-show="3">
        <p>
          <code>apply f</code> は、ゴールが B で <code>f</code> の型が A → B という形の場合、ゴールを A に変えます。これは <math><mo>→</mo><mtext>E</mtext></math> の右の枝に移ることに対応します。
        </p>
        <p>
          ここで <code>f</code> は仮定の中から選んでいるので左の枝に対する Hyp の適用は自動的に成り立ちます。そのため、Lean ではこの場合における Hyp に相当する tactic は書く必要がありません。
        </p>
      </div>
      <div data-show="4 5">
        <p>同様に、<code>intro</code> と <code>apply</code> を適用します。</p>
      </div>
      <div data-show="6">
        <p>ゴールは仮定 <code>p : P</code> の型と一致するので、<code>exact p</code> (Hyp)で証明完了です。</p>
      </div>
    </div>
  </div>
</div>

<style>
  body { margin: 0; }

  .proof-demo {
    --line: #8b8b8b;
    --accent: #b00020;
    box-sizing: border-box;
    position: relative;
    max-width: 700px;
    margin-inline: auto;
    padding: 12px;
    color: #000;
    background: #fff;
    font: 14px/1.45 system-ui, sans-serif;
  }

  .proof-demo > input {
    position: absolute;
    inline-size: 1px;
    block-size: 1px;
    opacity: 0;
  }

  .proof-controls { width: fit-content; margin-inline: auto; }

  #pt0:checked ~ .proof-controls {
    --line: #000;
    --accent: #000;
  }

  .proof-step {
    display: grid;
    grid-template-columns: 40px 9ch 40px;
    align-items: center;
    gap: 8px;
    text-align: center;
    white-space: nowrap;
  }

  .step-arrow {
    display: inline-grid;
    place-items: center;
    min-height: 36px;
    border: 1px solid var(--line);
    border-radius: 5px;
    font-size: 19px;
  }

  label.step-arrow {
    cursor: pointer;
  }

  label.step-arrow:hover { background: #f5f5f5; }
  span.step-arrow { opacity: 0.35; }

  .step-info { display: grid; line-height: 1.3; }
  .step-count { font-size: 12px; font-variant-numeric: tabular-nums; }

  .proof-demo > input:focus-visible ~ .proof-controls {
    outline: 2px solid var(--accent);
    outline-offset: 3px;
  }

  #pt0:checked ~ .proof-controls [data-step]:not([data-step="0"]),
  #pt1:checked ~ .proof-controls [data-step]:not([data-step="1"]),
  #pt2:checked ~ .proof-controls [data-step]:not([data-step="2"]),
  #pt3:checked ~ .proof-controls [data-step]:not([data-step="3"]),
  #pt4:checked ~ .proof-controls [data-step]:not([data-step="4"]),
  #pt5:checked ~ .proof-controls [data-step]:not([data-step="5"]),
  #pt6:checked ~ .proof-controls [data-step]:not([data-step="6"]) { display: none; }

  .proof-tree {
    --judgment-height: 26px;
    --inference-height: 18px;
    --max-depth: 6;
    overflow-x: auto;
    padding: 10px 3px 4px;
    font-family: "Latin Modern Math", "STIX Two Math", "Cambria Math", Cambria, serif;
  }

  .proof-tree math { font-family: inherit; }

  .lean-panels {
    --lean-line-height: 15px;
    --lean-vertical-padding: 6px;
    --lean-scroll-space: 12px;
    display: grid;
    grid-template-columns: minmax(0, 1.6fr) minmax(0, 1fr);
    align-items: start;
    gap: 10px;
    margin-block-start: 8px;
  }

  .lean-code,
  .lean-state {
    box-sizing: border-box;
    min-inline-size: 0;
    margin: 0;
    padding: var(--lean-vertical-padding) 8px;
    overflow: auto;
    scrollbar-width: thin;
    border: 1px solid #d4d4d4;
    border-radius: 5px;
    font: 13px/var(--lean-line-height) ui-monospace, Consolas, monospace;
  }

  .lean-code {
    block-size: calc(5 * var(--lean-line-height) + 2 * var(--lean-vertical-padding) + 2px + var(--lean-scroll-space));
    white-space: pre;
  }

  .lean-code code { font: inherit; }
  .lean-state { white-space: nowrap; }
  .lean-target { margin-block-start: 4px; }

  .lean-explanation {
    margin-block-start: 10px;
    line-height: 1.55;
  }

  .lean-explanation p { margin: 0; }
  .lean-explanation p + p { margin-block-start: 0.5em; }

  @media (max-width: 560px) {
    .lean-panels { grid-template-columns: minmax(0, 1fr); }
    .lean-state {
      block-size: calc(5 * var(--lean-line-height) + 2 * var(--lean-vertical-padding) + 6px + var(--lean-scroll-space));
    }
  }

  .branch { display: grid; justify-items: center; align-content: end; }
  .proof-tree > .branch {
    width: max-content;
    min-block-size: calc(var(--max-depth) * (var(--judgment-height) + var(--inference-height)));
    margin-inline: auto;
  }
  .premises { display: flex; align-items: end; gap: 10px; padding-inline: 4px; }

  .judgment {
    box-sizing: border-box;
    display: grid;
    place-items: center;
    block-size: var(--judgment-height);
    font-size: 16px;
    line-height: 1.25;
    padding-inline: 5px;
    border-radius: 4px;
    white-space: nowrap;
  }

  .inference {
    box-sizing: border-box;
    display: grid;
    grid-template-columns: 1fr auto;
    align-items: center;
    gap: 5px;
    justify-self: stretch;
    min-width: 56px;
    block-size: var(--inference-height);
    color: #000;
    font-size: 12px;
    line-height: 1.2;
    white-space: nowrap;
  }

  .inference::before {
    content: "";
    border-block-start: 1px solid #000;
  }

  #pt1:checked ~ .proof-view [data-rule="1"],
  #pt2:checked ~ .proof-view [data-rule="2"],
  #pt3:checked ~ .proof-view [data-rule="3"],
  #pt4:checked ~ .proof-view [data-rule="4"],
  #pt5:checked ~ .proof-view [data-rule="5"],
  #pt6:checked ~ .proof-view [data-rule="6"] { color: var(--accent); }

  #pt0:checked ~ .proof-view [data-show]:not([data-show~="0"]),
  #pt1:checked ~ .proof-view [data-show]:not([data-show~="1"]),
  #pt2:checked ~ .proof-view [data-show]:not([data-show~="2"]),
  #pt3:checked ~ .proof-view [data-show]:not([data-show~="3"]),
  #pt4:checked ~ .proof-view [data-show]:not([data-show~="4"]),
  #pt5:checked ~ .proof-view [data-show]:not([data-show~="5"]),
  #pt6:checked ~ .proof-view [data-show]:not([data-show~="6"]) { display: none; }

  .proof-view [data-highlight] { --match-underline: 0; }
  .proof-view .match-single { --match-underline: 1px solid currentColor; }
  .proof-view .match-double { --match-underline: 3px double currentColor; }

  #pt1:checked ~ .proof-view [data-highlight~="1"],
  #pt2:checked ~ .proof-view [data-highlight~="2"],
  #pt3:checked ~ .proof-view [data-highlight~="3"],
  #pt4:checked ~ .proof-view [data-highlight~="4"],
  #pt5:checked ~ .proof-view [data-highlight~="5"],
  #pt6:checked ~ .proof-view [data-highlight~="6"] {
    color: var(--accent);
    font-weight: 700;
  }

  #pt1:checked ~ .proof-view [data-highlight~="1"],
  #pt3:checked ~ .proof-view [data-highlight~="3"],
  #pt5:checked ~ .proof-view [data-highlight~="5"] {
    border-block-end: var(--match-underline);
  }

</style>
```


## 型システム

証明木から証明項を構築するために、先ほどの証明体系に対応する型システムを導入します。カリー・ハワード対応では、命題は型に、証明は項に対応します。

### 構文

- 変数 $x, f, g, p$
- 項 $t, u ::= x \mid \lambda x.\,t \mid t\,u$
- 型 $A, B ::= P \mid Q \mid A \to B$
- 型環境 $\Gamma ::= \emptyset \mid \Gamma, x : A$

項は変数 $x$, λ 抽象 (無名関数) $\lambda x.\,t$, 関数適用 $t\,u$ です。
`fun x -> t` と `t(u)` と思ってもらってよいです。

型は先ほどの命題と同じ形です。型環境は、文脈の各仮定に $x : A$ のように変数名を付けたものです。

### 型付け判断

型環境 $\Gamma$ のもとで項 $t$ が型 $A$ を持つ、という**型付け判断** (typing judgment) を次のように書きます。

$$
  \Gamma \vdash t : A
$$

カリー・ハワード対応では、この判断の $t$ を命題 $A$ の証明項とみなせます。

### 型付け規則

型付け規則は、型付け判断をどのように導けるかを定めます。証明体系の推論規則のそれぞれと対応します。

$$
\begin{array}{cll}
\dfrac{}{\Gamma \vdash x : A}
  & (\text{where } (x : A) \in \Gamma)
  & \mathrm{T\text{-}Var}
  \\[1em]
\dfrac{\Gamma, x : A \vdash t : B}
      {\Gamma \vdash \lambda x.\,t : A \to B}
  & & \mathrm{T\text{-}Abs}
  \\[1em]
\dfrac{\Gamma \vdash f : A \to B \qquad \Gamma \vdash u : A}
      {\Gamma \vdash f\,u : B}
  & & \mathrm{T\text{-}App}
\end{array}
$$

## 証明項の構築

では証明木から証明項を構築します。
先ほど作った証明木で、$\mathrm{Hyp}$、$\mathord{\to}I$、$\mathord{\to}E$ を、それぞれ対応する $\mathrm{T\text{-}Var}$、$\mathrm{T\text{-}Abs}$、$\mathrm{T\text{-}App}$ に置き換えます。

次に、葉から根に向かって型付け判断に項を付けていきます。
項をどう構築するかは型付け規則により定められているため、この操作は機械的に行えます。

最終的に根の型付け判断の項が証明項として得られます。

```html-embed
<div class="proof-demo" role="group" aria-label="文脈付き証明木の組み立て">
  <input id="pt0" name="proof-step" type="radio" aria-label="1枚目。初期状態" checked>
  <input id="pt1" name="proof-step" type="radio" aria-label="2枚目。T-Var">
  <input id="pt2" name="proof-step" type="radio" aria-label="3枚目。T-Var">
  <input id="pt3" name="proof-step" type="radio" aria-label="4枚目。T-App">
  <input id="pt4" name="proof-step" type="radio" aria-label="5枚目。T-Abs">
  <input id="pt5" name="proof-step" type="radio" aria-label="6枚目。T-Var">
  <input id="pt6" name="proof-step" type="radio" aria-label="7枚目。T-App">
  <input id="pt7" name="proof-step" type="radio" aria-label="8枚目。T-Abs">
  <input id="pt8" name="proof-step" type="radio" aria-label="9枚目。T-Abs">

  <div class="proof-controls">
    <div class="proof-step" data-step="0">
      <span class="step-arrow" aria-hidden="true">←</span>
      <span class="step-info">
        <span>初期状態</span>
        <span class="step-count">1 / 9</span>
      </span>
      <label class="step-arrow" for="pt1" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="1">
      <label class="step-arrow" for="pt0" title="前のステップ">←</label>
      <span class="step-info">
        <code>T-Var</code>
        <span class="step-count">2 / 9</span>
      </span>
      <label class="step-arrow" for="pt2" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="2">
      <label class="step-arrow" for="pt1" title="前のステップ">←</label>
      <span class="step-info">
        <code>T-Var</code>
        <span class="step-count">3 / 9</span>
      </span>
      <label class="step-arrow" for="pt3" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="3">
      <label class="step-arrow" for="pt2" title="前のステップ">←</label>
      <span class="step-info">
        <code>T-App</code>
        <span class="step-count">4 / 9</span>
      </span>
      <label class="step-arrow" for="pt4" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="4">
      <label class="step-arrow" for="pt3" title="前のステップ">←</label>
      <span class="step-info">
        <code>T-Abs</code>
        <span class="step-count">5 / 9</span>
      </span>
      <label class="step-arrow" for="pt5" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="5">
      <label class="step-arrow" for="pt4" title="前のステップ">←</label>
      <span class="step-info">
        <code>T-Var</code>
        <span class="step-count">6 / 9</span>
      </span>
      <label class="step-arrow" for="pt6" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="6">
      <label class="step-arrow" for="pt5" title="前のステップ">←</label>
      <span class="step-info">
        <code>T-App</code>
        <span class="step-count">7 / 9</span>
      </span>
      <label class="step-arrow" for="pt7" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="7">
      <label class="step-arrow" for="pt6" title="前のステップ">←</label>
      <span class="step-info">
        <code>T-Abs</code>
        <span class="step-count">8 / 9</span>
      </span>
      <label class="step-arrow" for="pt8" title="次のステップ">→</label>
    </div>
    <div class="proof-step" data-step="8">
      <label class="step-arrow" for="pt7" title="前のステップ">←</label>
      <span class="step-info">
        <code>T-Abs</code>
        <span class="step-count">9 / 9</span>
      </span>
      <span class="step-arrow" aria-hidden="true">→</span>
    </div>
  </div>

  <div class="proof-view">
    <div class="proof-tree" role="group" aria-label="証明木。結論は一番下">
      <div class="branch">
        <div class="premises">
          <div class="branch">
            <div class="premises">
              <div class="branch">
                <div class="premises">
                  <div class="branch">
                    <span class="inference" data-show="5 6" data-highlight="5">T-Var</span>
                    <span class="judgment" data-show="5 6">
                      <math>
                        <mrow class="context"><mi data-highlight="5">f</mi><mrow data-highlight="5"><mo lspace="0.15em" rspace="0.15em">:</mo><mrow><mrow><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo></mrow><mo>→</mo><mi>Q</mi></mrow></mrow><mo>,</mo><mi>p</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mi>P</mi></mrow>
                        <mo lspace="0.35em" rspace="0.35em">⊢</mo>
                        <mrow class="conclusion">
                          <mrow><mi data-highlight="5 6" data-match="single">f</mi><mo data-highlight="5 6" lspace="0.15em" rspace="0.15em">:</mo></mrow>
                          <mrow data-highlight="5 6"><mrow><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo></mrow><mo>→</mo><mi>Q</mi></mrow>
                        </mrow>
                      </math>
                    </span>
                    <span class="judgment" data-show="0 1 2 3 4 7 8">
                      <math aria-label="仮定 f の判断を省略"><mo>⋯</mo></math>
                    </span>
                  </div>
                  <div class="branch">
                    <div class="premises">
                      <div class="branch">
                        <div class="premises" data-show="0 1 2 3">
                          <div class="branch">
                            <span class="inference" data-highlight="1">T-Var</span>
                            <span class="judgment">
                              <math>
                                <mrow class="context"><mi>f</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo>,</mo><mi>p</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mi>P</mi><mo>,</mo><mi data-highlight="1">g</mi><mrow data-highlight="1"><mo lspace="0.15em" rspace="0.15em">:</mo><mrow><mi>P</mi><mo>→</mo><mi>Q</mi></mrow></mrow></mrow>
                                <mo lspace="0.35em" rspace="0.35em">⊢</mo>
                                <mrow class="conclusion">
                                  <mrow data-show="1 2 3">
                                    <mi data-highlight="1 3">g</mi>
                                    <mo data-highlight="1 3" lspace="0.15em" rspace="0.15em">:</mo>
                                  </mrow>
                                  <mrow data-highlight="1 3"><mi>P</mi><mo>→</mo><mi>Q</mi></mrow>
                                </mrow>
                              </math>
                            </span>
                          </div>
                          <div class="branch">
                            <span class="inference" data-highlight="2">T-Var</span>
                            <span class="judgment">
                              <math>
                                <mrow class="context"><mi>f</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo>,</mo><mi data-highlight="2">p</mi><mrow data-highlight="2"><mo lspace="0.15em" rspace="0.15em">:</mo><mi>P</mi></mrow><mo>,</mo><mi>g</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mi>P</mi><mo>→</mo><mi>Q</mi></mrow>
                                <mo lspace="0.35em" rspace="0.35em">⊢</mo>
                                <mrow class="conclusion">
                                  <mrow data-show="2 3">
                                    <mi data-highlight="2 3">p</mi>
                                    <mo data-highlight="2 3" lspace="0.15em" rspace="0.15em">:</mo>
                                  </mrow>
                                  <mrow data-highlight="2 3"><mi>P</mi></mrow>
                                </mrow>
                              </math>
                            </span>
                          </div>
                        </div>
                        <span class="judgment" data-show="4 5 6 7 8">
                          <math aria-label="変数 g と p の枝を省略"><mo>⋯</mo></math>
                        </span>
                        <span class="inference" data-highlight="3">T-App</span>
                        <span class="judgment">
                          <math>
                            <mrow class="context"><mi>f</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo>,</mo><mi>p</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mi>P</mi><mo>,</mo><mi data-highlight="4" data-match="single">g</mi><mrow data-highlight="4"><mo lspace="0.15em" rspace="0.15em">:</mo><mrow><mi>P</mi><mo>→</mo><mi>Q</mi></mrow></mrow></mrow>
                            <mo lspace="0.35em" rspace="0.35em">⊢</mo>
                            <mrow class="conclusion">
                              <mrow data-show="3 4 5 6 7 8">
                                <mrow data-highlight="4" data-match="double">
                                  <mi data-highlight="3">g</mi><mspace width="0.25em"/><mi data-highlight="3">p</mi>
                                </mrow>
                                <mo data-highlight="3 4" lspace="0.15em" rspace="0.15em">:</mo>
                              </mrow>
                              <mrow data-highlight="3 4"><mi>Q</mi></mrow>
                            </mrow>
                          </math>
                        </span>
                      </div>
                    </div>
                    <span class="inference" data-highlight="4">T-Abs</span>
                    <span class="judgment">
                      <math>
                        <mrow class="context"><mi>f</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo>,</mo><mi>p</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mi>P</mi></mrow>
                        <mo lspace="0.35em" rspace="0.35em">⊢</mo>
                        <mrow class="conclusion">
                          <mrow data-show="4 5 6 7 8">
                            <mrow data-highlight="6" data-match="double">
                              <mrow data-highlight="4" data-match="single"><mo lspace="0" rspace="0">λ</mo><mi>g</mi></mrow>
                              <mo data-highlight="4" lspace="0" rspace="0.25em">.</mo>
                              <mrow data-highlight="4" data-match="double">
                                <mi>g</mi><mspace width="0.25em"/><mi>p</mi>
                              </mrow>
                            </mrow>
                            <mo data-highlight="4 6" lspace="0.15em" rspace="0.15em">:</mo>
                          </mrow>
                          <mrow data-highlight="4 6"><mrow><mrow><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo></mrow><mo>→</mo><mi>Q</mi></mrow></mrow>
                        </mrow>
                      </math>
                    </span>
                  </div>
                </div>
                <span class="inference" data-highlight="6">T-App</span>
                <span class="judgment">
                  <math>
                    <mrow class="context"><mi>f</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mrow><mrow><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo></mrow><mo>→</mo><mi>Q</mi></mrow><mo>,</mo><mi data-highlight="7" data-match="single">p</mi><mrow data-highlight="7"><mo lspace="0.15em" rspace="0.15em">:</mo><mi>P</mi></mrow></mrow>
                    <mo lspace="0.35em" rspace="0.35em">⊢</mo>
                    <mrow class="conclusion">
                      <mrow data-show="6 7 8">
                        <mrow data-highlight="7" data-match="double">
                          <mi data-highlight="6" data-match="single">f</mi><mspace width="0.25em"/><mo stretchy="false">(</mo>
                          <mrow data-highlight="6" data-match="double">
                            <mo lspace="0" rspace="0">λ</mo><mi>g</mi><mo lspace="0" rspace="0.25em">.</mo>
                            <mi>g</mi><mspace width="0.25em"/><mi>p</mi>
                          </mrow>
                          <mo stretchy="false">)</mo>
                        </mrow>
                        <mo data-highlight="6 7" lspace="0.15em" rspace="0.15em">:</mo>
                      </mrow>
                      <mrow data-highlight="6 7"><mi>Q</mi></mrow>
                    </mrow>
                  </math>
                </span>
              </div>
            </div>
            <span class="inference" data-highlight="7">T-Abs</span>
            <span class="judgment">
              <math>
                <mrow class="context"><mi data-highlight="8" data-match="single">f</mi><mrow data-highlight="8"><mo lspace="0.15em" rspace="0.15em">:</mo><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi></mrow></mrow>
                <mo lspace="0.35em" rspace="0.35em">⊢</mo>
                <mrow class="conclusion">
                  <mrow data-show="7 8">
                    <mrow data-highlight="8" data-match="double">
                      <mrow data-highlight="7" data-match="single"><mo lspace="0" rspace="0">λ</mo><mi>p</mi></mrow>
                      <mo data-highlight="7" lspace="0" rspace="0.25em">.</mo>
                      <mrow data-highlight="7" data-match="double">
                        <mi>f</mi><mspace width="0.25em"/><mo stretchy="false">(</mo>
                        <mo lspace="0" rspace="0">λ</mo><mi>g</mi><mo lspace="0" rspace="0.25em">.</mo>
                        <mi>g</mi><mspace width="0.25em"/><mi>p</mi><mo stretchy="false">)</mo>
                      </mrow>
                    </mrow>
                    <mo data-highlight="7 8" lspace="0.15em" rspace="0.15em">:</mo>
                  </mrow>
                  <mrow data-highlight="7 8"><mi>P</mi><mo>→</mo><mi>Q</mi></mrow>
                </mrow>
              </math>
            </span>
          </div>
        </div>
        <span class="inference" data-highlight="8">T-Abs</span>
        <span class="judgment">
          <math>
            <mrow class="context"><mo>∅</mo></mrow>
            <mo lspace="0.35em" rspace="0.35em">⊢</mo>
            <mrow class="conclusion">
              <mrow data-show="8">
                <mrow data-highlight="8" data-match="single"><mo lspace="0" rspace="0">λ</mo><mi>f</mi></mrow>
                <mo data-highlight="8" lspace="0" rspace="0.25em">.</mo>
                <mrow data-highlight="8" data-match="double">
                  <mo lspace="0" rspace="0">λ</mo><mi>p</mi><mo lspace="0" rspace="0.25em">.</mo>
                  <mi>f</mi><mspace width="0.25em"/><mo stretchy="false">(</mo>
                  <mo lspace="0" rspace="0">λ</mo><mi>g</mi><mo lspace="0" rspace="0.25em">.</mo>
                  <mi>g</mi><mspace width="0.25em"/><mi>p</mi><mo stretchy="false">)</mo>
                </mrow>
                <mo data-highlight="8" lspace="0.15em" rspace="0.15em">:</mo>
              </mrow>
              <mrow data-highlight="8"><mrow><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo></mrow><mo>→</mo><mrow><mo stretchy="false">(</mo><mi>P</mi><mo>→</mo><mi>Q</mi><mo stretchy="false">)</mo></mrow></mrow>
            </mrow>
          </math>
        </span>
      </div>
    </div>
    <div class="proof-description" data-show="1 2 3 4 5 6 7 8">
      <div>
        <div data-show="1">
          <p>まず、赤い部分の型付け判断について、<code>T-Var</code> の <math><mi>A</mi></math> に <math><mi>P</mi><mo>→</mo><mi>Q</mi></math> を当てはめると、型環境で <math><mi>x</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mi>A</mi></math> に当たるのは <math><mi>g</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mi>P</mi><mo>→</mo><mi>Q</mi></math> です。そのため、証明項として <math><mi>g</mi></math> が得られます。</p>
        </div>
        <div data-show="2">
          <p>型環境に <math><mi>p</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mi>P</mi></math> があるので、証明項は <math><mi>p</mi></math> です。</p>
        </div>
        <div data-show="3">
          <p>関数 <math><mi>g</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mi>P</mi><mo>→</mo><mi>Q</mi></math> を引数 <math><mi>p</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mi>P</mi></math> に適用し、<math><mi>g</mi><mspace width="0.25em"/><mi>p</mi><mo lspace="0.15em" rspace="0.15em">:</mo><mi>Q</mi></math> が得られます。そのため証明項は <math><mi>g</mi><mspace width="0.25em"/><mi>p</mi></math> となります。</p>
        </div>
        <div data-show="4">
          <p>少し複雑ですが、<code>T-Abs</code> の前提部分に着目し、<math><mi>A</mi><mo>:=</mo><mi>P</mi><mo>→</mo><mi>Q</mi></math>、<math><mi>B</mi><mo>:=</mo><mi>Q</mi></math>、<math><mi>x</mi><mo>:=</mo><mi>g</mi></math>、<math><mi>t</mi><mo>:=</mo><mi>g</mi><mspace width="0.25em"/><mi>p</mi></math> を当てはめます。そうすると、結論の形から証明項として <math><mo lspace="0" rspace="0">λ</mo><mi>g</mi><mo lspace="0" rspace="0.25em">.</mo><mi>g</mi><mspace width="0.25em"/><mi>p</mi></math> が得られます。</p>
        </div>
        <div data-show="5 6 7">
          <p>以降は同様に、型付け規則に基づいて機械的に証明項を組み立てます。</p>
        </div>
        <div data-show="8">
          <p>根まで到達し、もとの命題の証明項が得られました。</p>
        </div>
      </div>
      <div class="proof-rule-reference">
        <div data-show="1 2 5">
          <math display="block" aria-label="変数の型付け規則">
            <mfrac>
              <mrow></mrow>
              <mrow><mi>Γ</mi><mo>⊢</mo><mi>x</mi><mo>:</mo><mi>A</mi></mrow>
            </mfrac>
            <mspace width="0.5em"/>
            <mtext>T-Var</mtext>
          </math>
          <math display="block" aria-label="適用条件">
            <mo>(</mo><mtext>where</mtext><mspace width="0.3em"/>
            <mo>(</mo><mi>x</mi><mo>:</mo><mi>A</mi><mo>)</mo><mo>∈</mo><mi>Γ</mi><mo>)</mo>
          </math>
        </div>
        <div data-show="3 6">
          <math display="block" aria-label="関数適用の型付け規則">
            <mfrac>
              <mrow>
                <mi>Γ</mi><mo>⊢</mo><mi>f</mi><mo>:</mo><mi>A</mi><mo>→</mo><mi>B</mi>
                <mspace width="0.8em"/>
                <mi>Γ</mi><mo>⊢</mo><mi>u</mi><mo>:</mo><mi>A</mi>
              </mrow>
              <mrow><mi>Γ</mi><mo>⊢</mo><mi>f</mi><mspace width="0.25em"/><mi>u</mi><mo>:</mo><mi>B</mi></mrow>
            </mfrac>
            <mspace width="0.5em"/>
            <mtext>T-App</mtext>
          </math>
        </div>
        <div data-show="4 7 8">
          <math display="block" aria-label="ラムダ抽象の型付け規則">
            <mfrac>
              <mrow><mi>Γ</mi><mo>,</mo><mi>x</mi><mo>:</mo><mi>A</mi><mo>⊢</mo><mi>t</mi><mo>:</mo><mi>B</mi></mrow>
              <mrow>
                <mi>Γ</mi><mo>⊢</mo><mo lspace="0" rspace="0">λ</mo><mi>x</mi><mo lspace="0" rspace="0.25em">.</mo><mi>t</mi>
                <mo>:</mo><mi>A</mi><mo>→</mo><mi>B</mi>
              </mrow>
            </mfrac>
            <mspace width="0.5em"/>
            <mtext>T-Abs</mtext>
          </math>
        </div>
      </div>
    </div>
  </div>
</div>

<style>
  body { margin: 0; }

  .proof-demo {
    --line: #8b8b8b;
    --accent: #b00020;
    box-sizing: border-box;
    position: relative;
    margin-inline: auto;
    padding: 12px;
    color: #000;
    background: #fff;
    font: 14px/1.45 system-ui, sans-serif;
  }

  .proof-demo > input {
    position: absolute;
    inline-size: 1px;
    block-size: 1px;
    opacity: 0;
  }

  .proof-controls { width: fit-content; margin-inline: auto; }

  .proof-step {
    display: grid;
    grid-template-columns: 40px 9ch 40px;
    align-items: center;
    gap: 8px;
    text-align: center;
    white-space: nowrap;
  }

  .step-arrow {
    display: inline-grid;
    place-items: center;
    min-height: 36px;
    border: 1px solid var(--line);
    border-radius: 5px;
    font-size: 19px;
  }

  label.step-arrow {
    cursor: pointer;
  }

  label.step-arrow:hover { background: #f5f5f5; }
  span.step-arrow { opacity: 0.35; }

  .step-info { display: grid; line-height: 1.3; }
  .step-count { font-size: 12px; font-variant-numeric: tabular-nums; }

  .proof-demo > input:focus-visible ~ .proof-controls {
    outline: 2px solid currentColor;
    outline-offset: 3px;
  }

  #pt0:checked ~ .proof-controls [data-step]:not([data-step="0"]),
  #pt1:checked ~ .proof-controls [data-step]:not([data-step="1"]),
  #pt2:checked ~ .proof-controls [data-step]:not([data-step="2"]),
  #pt3:checked ~ .proof-controls [data-step]:not([data-step="3"]),
  #pt4:checked ~ .proof-controls [data-step]:not([data-step="4"]),
  #pt5:checked ~ .proof-controls [data-step]:not([data-step="5"]),
  #pt6:checked ~ .proof-controls [data-step]:not([data-step="6"]),
  #pt7:checked ~ .proof-controls [data-step]:not([data-step="7"]),
  #pt8:checked ~ .proof-controls [data-step]:not([data-step="8"]) { display: none; }

  .proof-tree {
    --judgment-height: 26px;
    --inference-height: 18px;
    overflow-x: auto;
    padding: 10px 3px 4px;
  }

  .proof-tree,
  .proof-description math,
  .proof-description code {
    font-family: "Latin Modern Math", "STIX Two Math", "Cambria Math", Cambria, serif;
  }

  .proof-tree math { font-family: inherit; }

  .proof-description {
    display: grid;
    grid-template-columns: minmax(0, 2fr) minmax(0, 1fr);
    align-items: center;
    gap: 12px;
    margin: 10px auto 0;
    line-height: 1.55;
  }

  .proof-rule-reference {
    padding: 10px 8px;
    border: 1px solid var(--line);
    border-radius: 5px;
    overflow-x: auto;
    overflow-y: hidden;
    font-size: 16px;
  }

  @media (max-width: 560px) {
    .proof-description { grid-template-columns: minmax(0, 1fr); }
  }

  .proof-description p { margin: 0; }
  .proof-description p + p { margin-block-start: 0.5em; }

  .branch { display: grid; justify-items: center; align-content: end; }
  .proof-tree > .branch {
    width: max-content;
    margin-inline: auto;
  }
  .premises { display: flex; align-items: end; gap: 10px; padding-inline: 4px; }

  .judgment {
    box-sizing: border-box;
    display: grid;
    place-items: center;
    block-size: var(--judgment-height);
    font-size: 16px;
    line-height: 1.25;
    padding-inline: 5px;
    border-radius: 4px;
    white-space: nowrap;
  }

  .inference {
    box-sizing: border-box;
    display: grid;
    grid-template-columns: 1fr auto;
    align-items: center;
    gap: 5px;
    justify-self: stretch;
    min-width: 56px;
    block-size: var(--inference-height);
    color: #000;
    font-size: 12px;
    line-height: 1.2;
    white-space: nowrap;
  }

  .inference::before {
    content: "";
    border-block-start: 1px solid #000;
  }

  #pt0:checked ~ .proof-view [data-show]:not([data-show~="0"]),
  #pt1:checked ~ .proof-view [data-show]:not([data-show~="1"]),
  #pt2:checked ~ .proof-view [data-show]:not([data-show~="2"]),
  #pt3:checked ~ .proof-view [data-show]:not([data-show~="3"]),
  #pt4:checked ~ .proof-view [data-show]:not([data-show~="4"]),
  #pt5:checked ~ .proof-view [data-show]:not([data-show~="5"]),
  #pt6:checked ~ .proof-view [data-show]:not([data-show~="6"]),
  #pt7:checked ~ .proof-view [data-show]:not([data-show~="7"]),
  #pt8:checked ~ .proof-view [data-show]:not([data-show~="8"]) { display: none; }

  #pt1:checked ~ .proof-view [data-highlight~="1"],
  #pt2:checked ~ .proof-view [data-highlight~="2"],
  #pt3:checked ~ .proof-view [data-highlight~="3"],
  #pt4:checked ~ .proof-view [data-highlight~="4"],
  #pt5:checked ~ .proof-view [data-highlight~="5"],
  #pt6:checked ~ .proof-view [data-highlight~="6"],
  #pt7:checked ~ .proof-view [data-highlight~="7"],
  #pt8:checked ~ .proof-view [data-highlight~="8"] { color: var(--accent); }

  .proof-view [data-match="single"] { --match-underline: 1px solid currentColor; }
  .proof-view [data-match="double"] { --match-underline: 3px double currentColor; }

  #pt4:checked ~ .proof-view [data-highlight~="4"][data-match],
  #pt6:checked ~ .proof-view [data-highlight~="6"][data-match],
  #pt7:checked ~ .proof-view [data-highlight~="7"][data-match],
  #pt8:checked ~ .proof-view [data-highlight~="8"][data-match] {
    border-block-end: var(--match-underline);
  }

</style>
```

こうして命題 $(((P \to Q) \to Q) \to Q) \to (P \to Q)$ に対する証明項 $λf. λp. f (λg. g\ p)$ がついに得られました。

## 考察

証明木が得られている場合、証明項は機械的に得られることがわかりました。
逆に証明項とその型が得られている場合、証明木の復元も機械的に行うことができます。そのため、証明項は証明の情報を圧縮して保持しているとみなすことができます。実際、Lean ではより複雑な tactic をもとに証明項を構築したあと、証明項をカーネルに通して再度型検査を行うことで証明の正しさを検証しています。

原理的には正しい tactic を選択していればその適用のみで形式的な正しさは検証できるはずですが、実用的な tactic はかなり複雑です。上で見たような推論規則と tactic が一対一対応するわけではなく、複数の推論規則を一気に適用できるようにすることで、tactic での証明を簡潔に書けるようにしています。

一方で、証明が正しいかどうかの検証では機械的に型付け規則を一つずつ順に適用していけばよいです。そこで、証明項の構築ステップと検証ステップをわけることで、構築でどれだけ複雑で技巧的なことをやっていたり、または tactic にバグがあったりしたとしても、検証を担当するカーネルを小さく堅牢に保てるという利点があります。

また、証明木を構築していない状態で一発で証明項を与えるというのは、無数にありえる (正しいかどうかはまだわからない) 証明木の候補の中から一つ見極めたうえで葉から証明項を作り上げることに相当します。そのため、一般にはかなり難しいです。

なお、Lean では証明木を作ったあと葉から証明項を組み立てているわけではなく、tactic を適用しながらもとの命題の証明項の未完成部分を埋めるような処理になっているようです。
https://lean-lang.org/doc/reference/latest/Tactic-Proofs/
