[[Home]] > [[AV1 形式|Format]]

# AV1 形式

AV1 の動画データと、それを入れる IVF ファイルが、どう並んでいるかを段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_AV1 で読みたい人は「レベル 3」から読んでください。
IO_AV1 での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | 動画を扱ったことがある人 | AV1 とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | IVF、OBU ヘッダ、leb128、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | OBU の種類、シーケンスヘッダのフィールド、プロファイルとレベル |
| 4. 実務 | 実際のファイルを扱う人 | 3 つの並べ方、MP4・Matroska の中の AV1、落とし穴、道具 |

例に使う `sample.ivf` と `sample.obu` は、libaom の `aomenc` で 64x48 の 3 フレームを符号化した、988 バイトと 920 バイトのファイルです。

```
% ffmpeg -f lavfi -i testsrc=size=64x48:rate=30 -frames:v 3 -pix_fmt yuv420p src.y4m
% aomenc --limit=3 --ivf -o sample.ivf src.y4m
% aomenc --limit=3 --obu -o sample.obu src.y4m
```

# レベル 1: 入門

## AV1 とは

AV1 (AOMedia Video 1) は、動画を圧縮する方式 (コーデック) です。Google、Mozilla、Netflix などが 2015 年 9 月に作った Alliance for Open Media (AOMedia) が、Google の VP9 の後継として開発しました。
ロイヤリティ無しで使えることを目指しています。仕様書 (AV1 Bitstream & Decoding Process Specification) は無料で公開されていて、2018 年 6 月に 1.0.0 版、2019 年 1 月に誤りを直した 1.0.0 Errata 1 版が出ています。

| 使われている所 | 入れ物 |
|---|---|
| YouTube、Netflix などの配信 | MP4 (fMP4)、WebM |
| ブラウザのビデオ会議 (WebRTC) | RTP |
| 画像 (`.avif`) | HEIF / ISOBMFF ([IO_AVIF](https://github.com/yoya/IO_AVIF)) |
| 開発やテスト (`.ivf` `.obu`) | IVF、または入れ物なし (この 2 つを IO_AV1 が読む) |

## 全体の形

AV1 のデータは、**OBU** (Open Bitstream Unit) という単位の並びです。OBU には、設定を運ぶもの (シーケンスヘッダ) と、画像そのものを運ぶもの (フレーム) などがあります。
1 つの時刻に表示する分の OBU のまとまりを **テンポラルユニット** と呼び、それぞれは **テンポラルデリミタ** (TD) という中身の無い OBU で始まります。

![IVF に入れた AV1 の全体像](https://raw.githubusercontent.com/wiki/yoya/IO_AV1/images/av1-overview.svg)

- IVF は、VP8・VP9 の開発用ツール (libvpx) で使われてきた簡単な入れ物です。32 バイトのヘッダの後に、12 バイトのフレームヘッダとテンポラルユニット 1 つの組が並びます。
- .obu (Low Overhead Bitstream Format) は、入れ物を使わずに OBU をそのまま並べたものです。

# レベル 2: 基礎

## IVF のヘッダ

IVF の数はすべてリトルエンディアン (下の桁のバイトが先) です。

| 位置 | 大きさ | 内容 | IO_AV1_IVF のプロパティ |
|---|---|---|---|
| 0 | 4 | シグネチャ `DKIF` | `signature` |
| 4 | 2 | 版 (0) | `version` |
| 6 | 2 | ヘッダの大きさ (32) | `headerLength` |
| 8 | 4 | コーデックの FourCC (AV1 なら `AV01`) | `codec` |
| 12 | 2 | 幅 | `width` |
| 14 | 2 | 高さ | `height` |
| 16 | 4 | タイムベースの分母 (1 秒あたりの刻みの数) | `fpsNum` |
| 20 | 4 | タイムベースの分子 | `fpsDenom` |
| 24 | 4 | フレームの数 | `frameNum` |
| 28 | 4 | 未使用 | |

フレームごとのヘッダは 12 バイトです。

| 位置 | 大きさ | 内容 | IO_AV1 のキー |
|---|---|---|---|
| 0 | 4 | 中身の大きさ (このヘッダを含まない) | `frameSize` |
| 4 | 8 | タイムスタンプ (タイムベースの刻みの数) | `timestamp` |
| 12 | | 中身 (テンポラルユニット) | `payload` |

IO_AV1 は、16 バイト目を分子 `fpsNum`、20 バイト目を分母 `fpsDenom` と名付けて、その商を `fps` にしています。タイムベース (1/30 秒) の逆数がフレームレート (30) なので、値の意味は同じです。

## OBU ヘッダ

どの OBU も、1 バイトの OBU ヘッダで始まります。

![OBU ヘッダと大きさ](https://raw.githubusercontent.com/wiki/yoya/IO_AV1/images/av1-obu-header.svg)

| ビット | 名前 | 内容 |
|---|---|---|
| 1 | `obu_forbidden_bit` | 常に 0 |
| 4 | `obu_type` | OBU の種類 (レベル 3 の表) |
| 1 | `obu_extension_flag` | 拡張ヘッダ (1 バイト) が続くか |
| 1 | `obu_has_size_field` | 大きさ `obu_size` が続くか |
| 1 | `obu_reserved_1bit` | 予約 (0) |

拡張ヘッダは、スケーラブル符号化のときの時間方向・空間方向の層 (`temporal_id` 3 ビット、`spatial_id` 2 ビット) と予約 3 ビットです。

## leb128

`obu_size` は leb128 という可変長の整数です。各バイトの下位 7 ビットが値で、下の桁から並びます。最上位ビットが 1 なら次のバイトに続きます。
仕様では最大 8 バイトで、値は 2^32 − 1 以下です。たとえば `f4 05` は `0x74 + 0x05 × 128 = 756` です。

## 実際のバイト列

`sample.ivf` を `xxd` で見ると、先頭はこうなっています。

```
00000000: 444b 4946 0000 2000 4156 3031 4000 3000  DKIF.. .AV01@.0.
00000010: 1e00 0000 0100 0000 0300 0000 0000 0000  ................
00000020: 0503 0000 0000 0000 0000 0000 1200 0a0a  ................
00000030: 0000 0002 aff7 bf7f 3008 32f4 0514 0020  ........0.2.... 
```

- 0〜31 バイト目が IVF のヘッダです。`AV01`、幅 `40 00` (64)、高さ `30 00` (48)、`1e 00 00 00` (30) と `01 00 00 00` (1)、フレーム数 3 です。
- 32 バイト目からがフレーム 0 のヘッダで、大きさ `05 03 00 00` (773)、タイムスタンプ 0 です。
- 44 (0x2c) バイト目から OBU が並びます。`12 00` がテンポラルデリミタ (中身 0 バイト)、`0a 0a` がシーケンスヘッダ (中身 10 バイト)、`32 f4 05` がフレーム (中身 756 バイト) の始まりです。

`sample.obu` は、IVF のヘッダとフレームヘッダを除いた OBU の部分だけを並べたものです。

```
00000000: 1200 0a0a 0000 0002 aff7 bf7f 3008 32f4  ............0.2.
```

## IO_AV1 で見る

`sample/av1dump.php` は、IVF のヘッダ、フレーム、OBU を順に表示します ([[利用方|Usage]] の「av1dump.php」)。

```
% php sample/av1dump.php -f sample.ivf
signature:DKIF version:0 headerLength:32
codec:AV01 width:64 height:48 frameRate:30=30/1 frameNum:3
[0]frameSize:773 time:0 payload:12 00 0a 0a 00 00 00 02 ...
  [0]obu_type:2 (OBU_TEMPORAL_DELIMITER)  obu_size:0
  obu_header:
    obu_forbidden_bit:0 obu_type:2 obu_extension_flag:0
    obu_has_size_field:1 obu_reserved_1bit:0
  dump_temporal_delimiter_obu:
    SeenFrameHeader:0
  [1]obu_type:1 (OBU_SEQUENCE_HEADER)  obu_size:10
(以下略)
```

OBU の列 (`sample.obu`) を [[利用方|Usage]] の「OBU の一覧」のコードで出すと、こうなります。`offset` は中身の先頭の位置です。

```
0 OBU_TEMPORAL_DELIMITER offset:2 size:0
1 OBU_SEQUENCE_HEADER offset:4 size:10
2 OBU_FRAME offset:17 size:756
3 OBU_TEMPORAL_DELIMITER offset:775 size:0
4 OBU_FRAME offset:777 size:72
5 OBU_TEMPORAL_DELIMITER offset:851 size:0
6 OBU_FRAME offset:853 size:67
```

PHP 8.2 以降では動的プロパティの Deprecated メッセージが出るので、`php -d error_reporting='E_ALL & ~E_DEPRECATED'` で動かします。

# レベル 3: 詳細

## OBU の種類

| `obu_type` | 名前 | 内容 | IO_AV1 |
|---|---|---|---|
| 0 | | 予約 | |
| 1 | `OBU_SEQUENCE_HEADER` | シーケンスヘッダ (大きさ、プロファイル、色など) | 解釈する |
| 2 | `OBU_TEMPORAL_DELIMITER` | テンポラルユニットの始まり。中身は無い | 解釈する |
| 3 | `OBU_FRAME_HEADER` | フレームヘッダ | 読み飛ばす |
| 4 | `OBU_TILE_GROUP` | タイルグループ (画像のデータ) | 読み飛ばす |
| 5 | `OBU_METADATA` | メタデータ (HDR の情報、タイムコードなど) | 読み飛ばす |
| 6 | `OBU_FRAME` | フレームヘッダとタイルグループを 1 つにしたもの | 読み飛ばす |
| 7 | `OBU_REDUNDANT_FRAME_HEADER` | フレームヘッダの写し (欠落への備え) | 読み飛ばす |
| 8 | `OBU_TILE_LIST` | タイルリスト (大規模タイル用) | 読み飛ばす |
| 9〜14 | | 予約 | |
| 15 | `OBU_PADDING` | パディング | 読み飛ばす |

## 仕様書の記法

仕様書のシンタックス表は、OBU の中身をビット単位で読む手順で、次の記法を使います。ビット単位の値は上位ビットから並びます。

| 記法 | 意味 | IO_AV1_Bit のメソッド |
|---|---|---|
| `f(n)` | n ビットの符号無し整数 | `get_f(n)` |
| `uvlc()` | 先頭の 0 の数で長さが決まる可変長の整数 | `get_uvlc()` |
| `le(n)` | n バイトのリトルエンディアンの整数 | `get_le(n)` |
| `leb128()` | 上の leb128 | `get_leb128()` |

## シーケンスヘッダ

ストリーム全体に共通の設定です。キーフレームの前に置き、途中で同じ内容のものを繰り返してもかまいません。

![シーケンスヘッダ OBU のビット配置](https://raw.githubusercontent.com/wiki/yoya/IO_AV1/images/av1-seqhdr.svg)

主なフィールドです。IO_AV1 では `sequence_header_obu` の配列に、同じ名前のキーで入ります。

| ビット | 内容 | キー |
|---|---|---|
| 3 | プロファイル (下の表) | `seq_profile` |
| 1 | 静止画か | `still_picture` |
| 1 | 静止画向けの短いヘッダか (1 なら下の多くを省く) | `reduced_still_picture_header` |
| 1 | timing_info があるか | `timing_info_present_flag` |
| 1 | 初期表示遅延の情報があるか | `initial_display_delay_present_flag` |
| 5 | 操作点の数 − 1 | `operating_points_cnt_minus_1` |
| 操作点ごとに 12 | その操作点が使う層 (下位 8 ビットが時間方向、上位 4 ビットが空間方向) | `operating_point_idc` |
| 操作点ごとに 5 | レベル (下の表) | `seq_level_idx` |
| 操作点ごとに 0 か 1 | ティア (`seq_level_idx` が 7 より大きいときだけある) | `seq_tier` |
| 4, 4 | 幅・高さを表すビット数 − 1 | `frame_width_bits_minus_1` `frame_height_bits_minus_1` |
| 可変, 可変 | 最大の幅 − 1、高さ − 1 | `frame_width_minus_1` `frame_height_minus_1` |
| 1 | フレーム ID があるか | `frame_id_numbers_present_flag` |
| 1 ずつ | 符号化ツールを使うかのフラグ | `use_128x128_superblock` 〜 `enable_restoration` |
| | 色の設定 (下) | `color_config` |
| 1 | フィルムグレインの情報があるか | `film_grain_params_present` |

`sample.ivf` では、幅を表すのに 6 ビット使い (`frame_width_bits_minus_1` = 5)、`frame_width_minus_1` = 63 なので幅は 64 です。

## color_config

| 内容 | キー |
|---|---|
| 8 ビットより深いか | `high_bitdepth` |
| 12 ビットか (プロファイル 2 で `high_bitdepth` が 1 のときだけある) | `twelve_bit` |
| 白黒か (プロファイル 1 では無く、0) | `mono_chrome` |
| 色の情報があるか | `color_description_present_flag` |
| 色域、伝達特性、行列 (各 8 ビット。値は H.273 と同じ) | `color_primaries` `transfer_characteristics` `matrix_coefficients` |
| 値の範囲 (0: 狭い範囲。8 ビットなら 16〜235、1: 全範囲) | `color_range` |
| 色差の間引き (横、縦) | `subsampling_x` `subsampling_y` |
| 4:2:0 の色差の位置 | `chroma_sample_position` |
| U と V で量子化の差を分けるか | `separate_uv_delta_q` |

色の情報が無いときは、色域などは「未指定」(2) として扱います。sRGB (BT.709 の色域、sRGB の伝達特性、行列が恒等) のときは、`color_range` は 1、間引き無し (4:4:4) と決まっていて読みません。
IO_AV1 のダンプで `(subsampling_x:1)` のように括弧の付いた値は、こうしてビット列から読まずに決まった値です。

## プロファイル

| `seq_profile` | 名前 | ビット深度 | 白黒 | 色差 |
|---|---|---|---|---|
| 0 | Main | 8, 10 | 可 | 4:2:0 |
| 1 | High | 8, 10 | 不可 | 4:4:4 |
| 2 | Professional | 8, 10 | 可 | 4:2:2 |
| 2 | Professional | 12 | 可 | 4:2:0, 4:2:2, 4:4:4 |

3〜7 は予約です。IO_AV1 は 3 以上だと color_config で例外を投げます。

## レベル

`seq_level_idx` は、レベル X.Y を `X = 2 + (seq_level_idx >> 2)`、`Y = seq_level_idx & 3` で表します。0 は 2.0、1 は 2.1、4 は 3.0、8 は 4.0、12 は 5.0 です。
31 は「制限なし」(maximum parameters) です。ティア (`seq_tier`) は 4.0 以上 (`seq_level_idx` が 8 以上) でだけ書かれます。

# レベル 4: 実務

## 3 つの並べ方

AV1 の OBU の並べ方には、次の 3 つがあります。どれも中の OBU は同じで、区切り方だけが違います。

| 並べ方 | 区切り方 | IO_AV1 |
|---|---|---|
| Low Overhead Bitstream Format (5.2 節) | 各 OBU が `obu_size` を持つ (`obu_has_size_field` は 1) | 読める |
| IVF | 上をフレームごとに 12 バイトのヘッダで包む | 読める |
| Length delimited (Annex B) | テンポラルユニット・フレームユニット・OBU のそれぞれの前に leb128 の長さを置く。OBU 自体は `obu_size` を持たなくてよい | 読めない |

同じ映像を `aomenc --annexb=1 --obu` で Annex B にすると、先頭はこうなります。

```
00000000: 8706 8506 0110 0b08 0000 0002 aff7 bf7f  ................
```

`87 06` (775) がテンポラルユニットの長さ、`85 06` (773) がフレームユニットの長さ、`01` が次の OBU の長さで、`10` が大きさを持たないテンポラルデリミタ、`0b` (11) の後の `08` が大きさを持たないシーケンスヘッダです。
HEVC の「Annex B」(開始コードで区切る形) とは名前が同じでも中身が違います。IO_AV1 にこれを渡すと、先頭のバイトを OBU ヘッダと見なして誤った値を出します (エラーにはなりません)。

## 仕様どおりの読み方

1. テンポラルデリミタでテンポラルユニットの始まりを知る。
2. シーケンスヘッダを覚える。途中で内容が変わったら、新しいシーケンスとして扱う。
3. 操作点を選び (普通は 0)、`operating_point_idc` に含まれない層の OBU (拡張ヘッダの `temporal_id` `spatial_id` で判断) を捨てる。
4. フレームヘッダとタイルグループを、シーケンスヘッダの値を使って読む。

IO_AV1 は 1、2 と、OBU ヘッダの読み込みまでを行います。操作点は 0 に固定で、層による選別やフレームヘッダの解釈はしません ([[設計|Design]] の「既知の制限」)。

## MP4 や Matroska の中の AV1

- MP4 (ISOBMFF): サンプルエントリ `av01` の中の `av1C` ボックスに、プロファイルなどの要約 (4 バイト) とシーケンスヘッダ OBU (configOBUs) を入れます。各サンプルはテンポラルユニット 1 つ分の Low Overhead 形式です。テンポラルデリミタ・パディング・冗長フレームヘッダは入れない方がよいとされ、最後の OBU だけは大きさを省いてもかまいません。
- Matroska / WebM: CodecID は `V_AV1` で、CodecPrivate は `av1C` と同じ 4 バイトと、続くシーケンスヘッダ OBU です。各ブロックは MP4 のサンプルと同じ形です。

`sample.ivf` を `ffmpeg -c copy` で MP4 にすると、`av1C` は次のようになります。

```
00 00 00 18 61 76 31 43 81 00 0c 00 0a 0a 00 00 00 02 af f7 bf 7f 30 08
```

`81` が marker と版 (1)、`00` がプロファイル 0・レベル 0、`0c` がティア 0・8 ビット・4:2:0 (subsampling_x, subsampling_y が 1) で、`0a 0a` からがシーケンスヘッダ OBU です。
ボックスの構造は [IO_ISOBMFF の ISOBMFF 形式](https://github.com/yoya/IO_ISOBMFF/wiki/Format)、AVIF の画像は [IO_AVIF](https://github.com/yoya/IO_AVIF) の Wiki、Matroska の構造は [IO_Matroska の Matroska 形式](https://github.com/yoya/IO_Matroska/wiki/Format) を見てください。

## よくある落とし穴

- 大きさの無い OBU: `obu_has_size_field` が 0 の OBU は、データの残りすべてが中身です。Low Overhead 形式では使えませんが、Annex B の中や、MP4・Matroska のサンプルの最後の OBU では使えます。IO_AV1 は、大きさの無い OBU をデータの終わりまでとして扱います。
- IVF のフレーム数: 書き出す側がファイルの先頭に戻れないと、ヘッダのフレーム数が 0 や 0xFFFFFFFF のままになります。IO_AV1 はフレーム数を使わず、データの終わりまで読みます。
- IVF の版: 版が 0 でないと、IO_AV1 は IVF と見なさず、OBU の列として読みます。
- 大きさ 0 の OBU: テンポラルデリミタ以外でも、パディングなどは大きさ 0 でかまいませんが、IO_AV1 はそこで例外を投げます。
- 幅と高さ: シーケンスヘッダの幅・高さは最大値です。フレームごとの大きさはフレームヘッダにあり、スーパーレゾリューションを使うと符号化する幅と表示する幅も変わります。

## 安全

AV1 のデータを読むプログラムでは、次の点に気を付けます。

- 大きさの検査: `obu_size` や IVF の `frameSize`、Annex B の各長さが、残りのデータより大きくないかを確かめます。
- leb128 の長さ: 8 バイトを超えて続くものや、2^32 − 1 を超える値を受け付けないようにします。
- 値の範囲: 予約のプロファイル (3〜7)、幅・高さのビット数、操作点の数 (最大 32) などを、配列の大きさやメモリの確保に使う前に確かめます。
- 読みすぎ: 中身を解釈した後は、中身をどこまで読んだかではなく `obu_size` で次の OBU に進みます (IO_AV1 もそうしています)。

## 道具

| 道具 | 使い方 |
|---|---|
| `aomenc` / `aomdec` | libaom の符号化・復号。`--ivf` `--obu` `--annexb=1` で並べ方を選ぶ |
| `dav1d -i in.ivf -o out.y4m` | 復号する |
| `ffmpeg -i in.ivf -c copy -bsf:v trace_headers -f null -` | シーケンスヘッダやフレームヘッダの全フィールドを出す |
| `ffmpeg -i in.mp4 -c:v copy -f obu out.obu` | MP4 や WebM の中の AV1 を Low Overhead 形式で取り出す |
| `xxd in.ivf` | バイト列をそのまま見る |
| `php sample/av1dump.php -f in.ivf` | IO_AV1 で構造を出す (`-h` で OBU ごとの 16 進ダンプ) |

## 16 ビットの幅フィールドで 65536 を表す

tests/data の `still.obu` のシーケンスヘッダでは、`frame_width_bits_minus_1` と `frame_height_bits_minus_1` がともに 15 で、続く幅と高さに 16 ビットずつ使います。幅の格納値は `FFFF`、高さは `0000` で、それぞれ 1 を足すと最大フレームサイズは 65536 × 1 です。1 つ目の「minus_1」はフィールドのビット幅に、2 つ目の「minus_1」は画素数に掛かります。

この例は `reduced_still_picture_header` が 1 です。通常の動画のシーケンスヘッダと同じ順序で timing_info などを読もうとすると、以降のビット位置がずれます。条件で省かれたシンタックス要素を飛ばした位置から、この幅・高さのフィールドを読みます。

[テストデータ生成コード](https://github.com/yoya/IO_AV1/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_AV1/blob/master/tests/run.php)

## 仕様

- [AV1 Bitstream & Decoding Process Specification](https://aomediacodec.github.io/av1-spec/av1-spec.pdf) (AOMedia。1.0.0 Errata 1)
  - 5 シンタックス、6.2 OBU の種類、6.4 シーケンスヘッダ、Annex A プロファイルとレベル、Annex B Length delimited 形式
- [AV1 Codec ISO Media File Format Binding](https://aomediacodec.github.io/av1-isobmff/) (MP4 の `av1C`)
- [Duck IVF](https://wiki.multimedia.cx/index.php/Duck_IVF) (MultimediaWiki の IVF の説明)
