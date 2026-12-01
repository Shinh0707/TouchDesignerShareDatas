<!-- https://shinh0707.github.io/TouchDesignerShareDatas/plugins/AdamWCHOP/ -->

# AdamW (AdamWCHOP)

## 概要

AdamW の 1 ステップを 1 つの CHOP で行います。学習するパラメータ(target)とその勾配(deriv)を入れると、更新したパラメータを出します。モーメント m、v とステップ数はこの CHOP が持ちます。

m ← β₁m + (1 − β₁)g、v ← β₂v + (1 − β₂)g²、θ ← θ − Lr · (m̂ / (√v̂ + 0.0001) + Lambda · θ)。m̂、v̂ はバイアス補正(1 − βᵗ で割る)です。

パレットの `AutoDiff/NN/NNAdamW` が Math CHOP など 24 個で行っていたのと同じ計算です(100 ステップ以上回して差は 100 万分の 1 程度)。今の NNAdamW は中でこの CHOP を使っています。重み行列が大きいときは、下の「チャンネルが多いとき」の使い方で 6〜7 倍速くなります。

## リファレンス

| 項目 | 値 |
|---|---|
| OP Type | `Adamw` |
| ラベル | AdamW |
| 種類 | CHOP |
| 入力数 | 1 – 2 |
| バージョン | 1.0 |
| 作者 | Shinh0707 |

### ダウンロード

[リリース一覧](https://github.com/Shinh0707/TouchDesignerShareDatas/releases?q=AdamWCHOP)

### 処理時間

| ケース | 入力 | Mac<br>Apple M4 Pro | Windows<br>AMD Ryzen 9 7940HS w/ Radeon 780M Graphics |
|---|---|---|---|
| 26x64 | CHOP 26ch x 64 + CHOP 26ch x 64 | 0.004 ms<br>60→60.0 fps | 0.011 ms<br>60→60.0 fps |
| 3080x512 | CHOP 3080ch x 512 + CHOP 3080ch x 512 | 2.14 ms<br>60→53.2 fps 🔻 | 8.52 ms<br>60→39.7 fps 🔻 |
| 776x256 | CHOP 776ch x 256 + CHOP 776ch x 256 | 0.278 ms<br>60→59.0 fps | 0.965 ms<br>60→56.7 fps 🔻 |

cook 1 回の中央値(Release ビルド、TouchDesigner 外での CPU 処理時間)。「60→N fps」は、フレームに余裕の無い 60 fps のプロジェクトに足したときのフレームレート(最悪の場合)。🔻 は 2 fps 以上落ちるケース。計測日: Mac 2026-12-01, Windows 2026-12-01。⚠ はその入力でエラー表示が出たケース。
### 使用例

どれもダウンロードした zip に `.toe` で入っていて、プラグインと同じフォルダにあればインストールしなくても開けます。ネットワークは `AdamWCHOP` の `examples/` にある手順(Python)から自動で作っています。

#### AdamW の 1 ステップ

![AdamW の 1 ステップ](https://shinh0707.github.io/TouchDesignerShareDatas/assets/examples/AdamWCHOP-default.svg)

正弦波(target、今のパラメータ)と、その勾配(deriv。ここでは target と目標の余弦波との差の 2 倍)を入れた例です。出力は
1 ステップ更新したパラメータで、最初のステップではどの値も Lr(ここでは 0.2)だけ勾配と逆向きに動きます。学習では、出力を
Feedback CHOP で target に戻して毎フレーム 1 ステップずつ進めます(m、v とステップ数はこの CHOP が持っています)。

ネットワーク: `in0` (patternCHOP: `wavetype=sin`, `length=120`, `channelname=w`) → `goal` (patternCHOP: `wavetype=cos`, `length=120`, `channelname=w`) → `in1` (mathCHOP: `chopop=sub`, `gain=2`) → `plugin` (CPlusPlus CHOP: `Lr=0.2`, `Lambda=0.0`) → `out1`

TouchDesigner 099.2025.33230(macOS)で開いて確認済み(2026-12-02)。TD 上の処理時間 **0.012 ms** — 余裕の無い 60 fps のプロジェクトなら **60.0 fps**(-0.0)。

ファイル: `AdamWCHOPExample.toe`

??? note "手順(examples/default.py)"

    ```python
    """AdamW の 1 ステップ

    正弦波(target、今のパラメータ)と、その勾配(deriv。ここでは target と目標の余弦波との差の 2 倍)を入れた例です。出力は
    1 ステップ更新したパラメータで、最初のステップではどの値も Lr(ここでは 0.2)だけ勾配と逆向きに動きます。学習では、出力を
    Feedback CHOP で target に戻して毎フレーム 1 ステップずつ進めます(m、v とステップ数はこの CHOP が持っています)。
    """

    def build(ex):
        target = ex.input("patternCHOP", wavetype="sin", length=120, channelname="w")
        goal = ex.op("patternCHOP", name="goal", wavetype="cos", length=120, channelname="w", x=-440, y=-130)
        deriv = ex.input("mathCHOP", input=[target, goal], chopop="sub", gain=2)
        ex.plugin(target, deriv, Lr=0.2, Lambda=0.0)
    ```

**TouchDesigner テスト: 3 / 3 件合格**(test_another_shape_is_a_warning, test_names_shape_and_no_step_on_the_first_frame, test_one_channel_output_and_shuffle_give_the_same_matrix)

### パラメータ: AdamW

| Name | Label | Type | Default | Range / Menu | Slider |
|---|---|---|---|---|---|
| `Lr` | Learning Rate | Float | 0.001 | 0 … ∞ | 0 … 0.1 |
| `Lambda` | Lambda (Weight Decay) | Float | 0.01 | 0 … ∞ | 0 … 0.1 |
| `Beta1` | Beta 1 | Float | 0.9 | 0 … 1 | 0 … 1 |
| `Beta2` | Beta 2 | Float | 0.999 | 0 … 1 | 0 … 1 |
| `Output` | Output | Menu | `Target` | `Target` Same as Target / `Flat` One Channel (Fast with Many Channels) |  |
| `Reset` | Reset | Toggle | Off |  |  |

## 使い方

入力(この順)

- 入力 1 target: 今のパラメータ θ(C チャンネル × S サンプル)
- 入力 2 deriv: 勾配 g(target と同じ形)

出力は target と同じ形・同じチャンネル名の、更新したパラメータです。NNAdamW と同じく、外の Feedback CHOP で出力を target に戻して使います。

- ステップは 1 フレームに 1 回です。同じフレームの中で何度 cook されても 2 回は進みません(そのフレームのステップを、今の入力でやり直します)。
- Reset がオンの間は、モーメントとステップ数を 0 に戻し、target をそのまま出します(NNAdamW は Reset 中も最初の 1 ステップを出します。違いはここだけです)。
- target の形(チャンネル数・サンプル数)が変わると、モーメントは 0 からやり直します。形が新しくなったとき(置いた直後の最初の cook を含む)と、勾配が来ない・形が違うフレームのあとは、勾配が届いてから 2 フレームの間ステップせず、target をそのまま出します。その次のフレームが最初の 1 ステップです(組み立てた直後や大きさを変えた直後は勾配が 1〜2 フレーム乱れることがあり、それを覚えると長い間ステップが小さくなるため)。Reset を切ったあとは、次のフレームからステップします。
- deriv をつながない、または形が target と違うときは、ステップせず target をそのまま出します(形が違うときは警告)。
- 勾配が数でない(NaN、inf)要素は、その要素だけ更新を見送ります(モーメントに残って学習が止まるのを防ぐため)。
- Info CHOP の `steps` が、これまでのステップ数です。

### チャンネルが多いとき(Output = One Channel)

TouchDesigner の CPlusPlus CHOP は、出力のチャンネル数が多いと、計算とは別に時間がかかります(チャンネル数のほぼ 2 乗。776 チャンネルで約 1 ms、3080 チャンネルで約 18 ms)。Output を One Channel にすると、target の全チャンネルを順に並べた 1 本のチャンネル(名前 `w`)を出すので、この時間がかかりません。その後ろに Shuffle CHOP(Method = Split N Samples、N = target のサンプル数)を置くと、元の形(チャンネル × サンプル)に戻ります。値は Same as Target とまったく同じです。チャンネル名は `w0`、`w1`、… になります。

1 回の cook の時間(M 系 Mac、TouchDesigner の中で計測):

| target(チャンネル × サンプル) | 以前の NNAdamW(24 個の CHOP の合計) | Same as Target | One Channel + Shuffle CHOP |
|---|---|---|---|
| 26 × 64 | 0.14 ms | 0.04 ms | 0.02 + 0.003 ms |
| 776 × 256 | 1.17 ms | 1.23 ms | 0.15 + 0.01 ms |
| 3080 × 512 | 7.29 ms | 19.6 ms | 1.04 + 0.12 ms |

チャンネルが数十までなら Same as Target のままで構いません。
