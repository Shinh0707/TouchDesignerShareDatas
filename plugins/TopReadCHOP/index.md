<!-- https://shinh0707.github.io/TouchDesignerShareDatas/plugins/TopReadCHOP/ -->

# TOP Read (TopReadCHOP)

## 概要

TOP の画像を CHOP に読みます。標準の TOP to CHOP と同じ値を、1 本の長いチャンネル(行を順につないだもの)で出せるのが違いです。行数の多い画像(ニューラルネットのバッチなど、1 行 = 1 データ)を毎フレーム読むときに使います。

TOP to CHOP は行ごとに 1 チャンネルを作るので、行が多いと時間がかかります(1088 行 × 854 で約 14 ms)。この CHOP で 1 本に読み、Shuffle CHOP(Split N Samples、N = 画像の幅)で行に分けると、同じ結果がその数分の 1 の時間で得られます。

32 ビット浮動小数の画像(Mono、RG、RGBA)は、画像の値をビットごとそのまま写します。ほかの形式は TouchDesigner が RGBA 32 ビット浮動小数に直した値です。

## リファレンス

| 項目 | 値 |
|---|---|
| OP Type | `Topread` |
| ラベル | TOP Read |
| 種類 | CHOP |
| 入力数 | 0 – 0 |
| バージョン | 1.0 |
| 作者 | Shinh0707 |

### ダウンロード

[リリース一覧](https://github.com/Shinh0707/TouchDesignerShareDatas/releases?q=TopReadCHOP)

### 使用例

どれもダウンロードした zip に `.toe` で入っていて、プラグインと同じフォルダにあればインストールしなくても開けます。ネットワークは `TopReadCHOP` の `examples/` にある手順(Python)から自動で作っています。

#### 画像を 1 本のチャンネルに読む

![画像を 1 本のチャンネルに読む](https://shinh0707.github.io/TouchDesignerShareDatas/assets/examples/TopReadCHOP-default.svg)

32 x 8 のノイズ画像(32 ビット浮動小数)の赤を、1 本のチャンネルに読んだ例です。下の行から順に 1 行ずつ並ぶので、
長さは 32 × 8 = 256 サンプルです。図はそれを Shuffle CHOP(Split N Samples、N = 画像の幅)で行ごとの
チャンネルに戻したもので、標準の TOP to CHOP と同じ値になります。チャンネルの多い出力は TouchDesigner 側で
時間がかかるので、1 本で出してから分けるほうが速くなります。

ネットワーク: `noise1` (noiseTOP: `type=sparse`, `mono=True`, `period=4`, `outputresolution=custom`, `resolutionw=32`, `resolutionh=8`, `format=mono32float`) → `plugin` (CPlusPlus CHOP: `Top=noise1`) → `shuffle1` (shuffleCHOP: `method=splitn`, `nval=32`) → `out1`

TouchDesigner 099.2025.33230(macOS)で開いて確認済み(2026-12-02)。TD 上の処理時間 **0.270 ms** — 余裕の無い 60 fps のプロジェクトなら **59.0 fps**(-1.0)。

ファイル: `TopReadCHOPExample.toe`

??? note "手順(examples/default.py)"

    ```python
    """画像を 1 本のチャンネルに読む

    32 x 8 のノイズ画像(32 ビット浮動小数)の赤を、1 本のチャンネルに読んだ例です。下の行から順に 1 行ずつ並ぶので、
    長さは 32 × 8 = 256 サンプルです。図はそれを Shuffle CHOP(Split N Samples、N = 画像の幅)で行ごとの
    チャンネルに戻したもので、標準の TOP to CHOP と同じ値になります。チャンネルの多い出力は TouchDesigner 側で
    時間がかかるので、1 本で出してから分けるほうが速くなります。
    """

    def build(ex):
        image = ex.source("noiseTOP", type="sparse", mono=True, period=4, outputresolution="custom", resolutionw=32,
                          resolutionh=8, format="mono32float")
        read = ex.plugin(Top=image)
        ex.out(ex.op("shuffleCHOP", input=read, method="splitn", nval=32))
    ```

**TouchDesigner テスト: 8 / 8 件合格**(test_an_8_bit_image_is_read_as_its_values, test_another_size_is_followed, test_late_has_no_image_in_its_first_frame, test_mono_and_red_green_images, test_one_channel_is_the_rows_of_top_to_chop_one_after_the_other, test_one_channel_per_row_is_top_to_chop, test_top_row_first, test_without_a_top_a_warning)

### パラメータ: TOP Read

| Name | Label | Type | Default | Range / Menu | Slider |
|---|---|---|---|---|---|
| `Top` | TOP | TOP |  |  |  |
| `Channel` | Channel | Menu | `Red` | `Red` / `Green` / `Blue` / `Alpha` |  |
| `Output` | Output | Menu | `Flat` | `Flat` One Channel (Row after Row) / `Rows` One Channel per Row |  |
| `Flip` | Top Row First | Toggle | Off |  |  |
| `Late` | One Frame Late (No Wait) | Toggle | Off |  |  |

## 使い方

`TOP` に読みたい TOP を指定します(入力端子はありません)。`Channel` で赤・緑・青・アルファのどれを読むかを選びます。

### 並び順

- **One Channel (Row after Row)**: チャンネルは 1 本(名前は `r` `g` `b` `a`)、長さは 幅 × 高さ。サンプル `y × 幅 + x` が画素 (x, y) です。y = 0 は**一番下**の行です(TOP to CHOP の `r0`、GLSL の `gl_FragCoord.y` が 0.5 の行)。
- **One Channel per Row**: チャンネル `r0`, `r1`, … が下の行から順に並び、サンプル x が左からの位置です。TOP to CHOP(Crop = Full Image)と同じ形と名前です。行が多いと TouchDesigner 側で時間がかかります。
- **Top Row First** をオンにすると、行の順だけが逆(一番上の行が最初)になります。

画像の形式にないチャンネルは、TouchDesigner が表示する値になります。Mono の画像は赤・緑・青が同じ値でアルファは 1、RG の画像は青が 0 でアルファは 1 です(TOP の `numpyArray()` やシェーダーで読む値と同じです。TOP to CHOP は RG の画像の青だけ 1 を出すので、そこだけ値が違います)。

### 行に分ける

Shuffle CHOP をつなぎ、Method = Split N Samples、N = 画像の幅 にします。幅と高さは Info CHOP の `width` `height` でも読めます。

!!! warning "N を式で決めるときは 0 を通さない"
    Shuffle CHOP は N が 0 以下でも 1 として動き、**サンプル 1 個ごとに 1 チャンネル**を作ります(1000 サンプルなら 1000 チャンネル)。
    N を他の CHOP の値から式で決めるときは、値がまだ無い瞬間に全体が 1 チャンネルのまま残る形にします。

    ```python
    int(op('geo')['width']) or op('topread1').numSamples
    ```

    TOP to CHOP は画像の行からチャンネルを作るので、この問題は起きません。行数が少なく、式が複雑なら TOP to CHOP か Output = One Channel per Row のほうが安全です。

### One Frame Late

オンにすると、1 フレーム前に頼んだ画像を出します。グラフィックカードの処理が終わるのをそのフレームで待たないので、待ち時間のぶん速くなりますが、出てくる値は 1 フレーム前の画像です。最初のフレームと、画像の大きさが変わった直後のフレームは 0 を出し、Info CHOP の `valid` が 0 になります。オンの間は毎フレーム cook します。

### 時間の目安

TouchDesigner の中で、毎フレーム変わる RG 32 ビット浮動小数の画像を読んだときの cook 時間(中央値、ミリ秒。macOS、バックグラウンドの TouchDesigner、1 回の測定)です。測定の手順は `notes/topread-chop-2026-12-01/measure.py` にあります。

| 画像(行 × 幅) | TOP to CHOP | TOP Read(1 本)+ Shuffle | TOP Read(行ごと) | TOP Read(1 本、Late)+ Shuffle |
|---|---|---|---|---|
| 80 × 840 | 1.83 | 0.45 | 0.49 | 0.13 |
| 320 × 854 | 3.78 | 0.53 | 0.76 | 0.20 |
| 1088 × 854 | 12.5 | 0.90 | 3.8 | 0.43 |
| 1152 × 854 | 13.6 | 0.90 | 4.0 | 0.46 |

Late でないときの時間の大半は、グラフィックカードの処理を待つ時間です(画像を作る側が重いほど長くなります)。
