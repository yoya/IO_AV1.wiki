[[Home]] > [[AV1 形式|Format]]

# AV1 形式

AV1 の動画データと、それを入れる IVF ファイルが、どう並んでいるかを段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_AV1 で読みたい人は「レベル 3」から読んでください。
IO_AV1 での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | 動画を扱ったことがある人 | AV1 とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | IVF、OBU ヘッダ、leb128、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | OBU の全種類、記法、シーケンスヘッダ、色の番号、プロファイルとレベル、メタデータの種類、特別な値、並び順 |
| 4. 実務 | 実際のファイルを扱う人 | 3 つの並べ方、MP4・Matroska の中の AV1、codecs 引数、落とし穴、安全、実装の癖と脆弱性、道具、うんちく |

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

`obu_type` は 4 ビットで、16 個の値のうち 10 個に名前が付いています (仕様書 6.2.2)。

| `obu_type` | 名前 | レイヤ固有 | 中身 | IO_AV1 |
|---|---|---|---|---|
| 0 | (予約) | - | 将来の拡張用 | 名前 `Reserved`。`obu_size` で飛ばす |
| 1 | `OBU_SEQUENCE_HEADER` | N | シーケンスヘッダ (プロファイル、操作点、最大の幅と高さ、符号化ツールのフラグ、color_config)。キーフレームの前に 1 つ以上 | 解釈する |
| 2 | `OBU_TEMPORAL_DELIMITER` | N | テンポラルユニットの始まり。ペイロードは 0 バイトで、`SeenFrameHeader` を 0 に戻すだけ | 解釈する |
| 3 | `OBU_FRAME_HEADER` | Y | フレームヘッダ (uncompressed_header)。この後にタイルグループ OBU が続く | 読み飛ばす |
| 4 | `OBU_TILE_GROUP` | Y | タイルグループ。どのタイルからどのタイルまでかと、各タイルのエントロピー符号化されたデータ | 読み飛ばす |
| 5 | `OBU_METADATA` | metadata_type による | `metadata_type` (leb128) と、その種類の本体 (下の表) | 読み飛ばす |
| 6 | `OBU_FRAME` | Y | フレームヘッダ、`byte_alignment()`、タイルグループを 1 つにしたもの | 読み飛ばす |
| 7 | `OBU_REDUNDANT_FRAME_HEADER` | Y | 同じフレームのフレームヘッダの写し。欠落への備え | 読み飛ばす |
| 8 | `OBU_TILE_LIST` | N | 大規模タイル (Annex D、large scale tile) 用のタイルの一覧 | 読み飛ばす |
| 9〜14 | (予約) | - | 将来の拡張用 | 名前 `Reserved`。`obu_size` で飛ばす |
| 15 | `OBU_PADDING` | どちらでも | パディング。値は任意で、復号に影響しない | 読み飛ばす |

- 予約の値の OBU は、AV1 のデコーダが無視します。読み飛ばしは `obu_size` で行います。
- 「レイヤ固有」(layer-specific) が N の OBU は、`obu_extension_flag` を 0 にします。パディングは拡張ヘッダがあればレイヤ固有、無ければ違います。この列は 1.0.0 Errata 1 の後、GitHub の作業版 (draft) で表に足されました。値の割り当ては変わっていません。
- IO_AV1 は、拡張ヘッダの `temporal_id` と `spatial_id` を読みますが、操作点による選別 (`drop_obu()`) には使いません。

![OBU の種類の分類](https://raw.githubusercontent.com/wiki/yoya/IO_AV1/images/av1-obu-types.svg)

## 仕様書の記法

仕様書のシンタックス表は、OBU の中身をビット単位で読む手順で、次の記法を使います。ビット単位の値は上位ビットから並びます。

| 記法 | 意味 | IO_AV1_Bit のメソッド |
|---|---|---|
| `f(n)` | n ビットの符号無し整数 | `get_f(n)` |
| `uvlc()` | 先頭の 0 の数で長さが決まる可変長の整数 | `get_uvlc()` |
| `le(n)` | n バイトのリトルエンディアンの整数 | `get_le(n)` |
| `leb128()` | 上の leb128 | `get_leb128()` |
| `su(n)` | n ビットの 2 の補数の符号付き整数 | なし |
| `ns(n)` | 0〜n−1 の値。2 のべき乗でない範囲を、下の側を 1 ビット短く表す | なし |
| `L(n)` | 算術符号で n 個のフラグとして読むリテラル | なし (タイルの中で使う) |
| `S()` | 算術符号で、文脈に応じた CDF から読む 16 種類以下の記号 | なし (タイルの中で使う) |
| `NS(n)` | `ns(n)` と同じ値を算術符号で読む | なし (タイルの中で使う) |

`f(n)` から `ns(n)` まではビット列をそのまま読み、`L(n)` `S()` `NS(n)` はタイルのデータの算術符号の復号で使います。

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

AV1 の仕様書の表に載っている色の番号です (値の意味は ISO/IEC 23091-4 / ITU-T H.273 による)。IO_AV1 はダンプで番号の後に名前を付けます (`color_primaries:1(CP_BT_709)`)。

| `color_primaries` | 名前 | | `transfer_characteristics` | 名前 | | `matrix_coefficients` | 名前 |
|---|---|---|---|---|---|---|---|
| 1 | `CP_BT_709` | | 0 | `TC_RESERVED_0` | | 0 | `MC_IDENTITY` (恒等。GBR) |
| 2 | `CP_UNSPECIFIED` | | 1 | `TC_BT_709` | | 1 | `MC_BT_709` |
| 4 | `CP_BT_470_M` | | 2 | `TC_UNSPECIFIED` | | 2 | `MC_UNSPECIFIED` |
| 5 | `CP_BT_470_B_G` | | 3 | `TC_RESERVED_3` | | 3 | `MC_RESERVED_3` |
| 6 | `CP_BT_601` | | 4 | `TC_BT_470_M` | | 4 | `MC_FCC` |
| 7 | `CP_SMPTE_240` | | 5 | `TC_BT_470_B_G` | | 5 | `MC_BT_470_B_G` |
| 8 | `CP_GENERIC_FILM` | | 6 | `TC_BT_601` | | 6 | `MC_BT_601` |
| 9 | `CP_BT_2020` (BT.2100 も) | | 7 | `TC_SMPTE_240` | | 7 | `MC_SMPTE_240` |
| 10 | `CP_XYZ` (SMPTE 428) | | 8 | `TC_LINEAR` | | 8 | `MC_SMPTE_YCGCO` |
| 11 | `CP_SMPTE_431` | | 9 | `TC_LOG_100` | | 9 | `MC_BT_2020_NCL` |
| 12 | `CP_SMPTE_432` | | 10 | `TC_LOG_100_SQRT10` | | 10 | `MC_BT_2020_CL` |
| 22 | `CP_EBU_3213` | | 11 | `TC_IEC_61966` | | 11 | `MC_SMPTE_2085` |
| | | | 12 | `TC_BT_1361` | | 12 | `MC_CHROMAT_NCL` |
| | | | 13 | `TC_SRGB` | | 13 | `MC_CHROMAT_CL` |
| | | | 14, 15 | `TC_BT_2020_10_BIT`, `TC_BT_2020_12_BIT` | | 14 | `MC_ICTCP` |
| | | | 16 | `TC_SMPTE_2084` (PQ) | | | |
| | | | 17 | `TC_SMPTE_428` | | | |
| | | | 18 | `TC_HLG` | | | |

| `chroma_sample_position` | 名前 | 位置 |
|---|---|---|
| 0 | `CSP_UNKNOWN` | 不明 (伝達特性などはビットストリームの外で伝える) |
| 1 | `CSP_VERTICAL` | 横は輝度 (0, 0) と同じ列、縦は 2 つの輝度の間 |
| 2 | `CSP_COLOCATED` | 輝度 (0, 0) と同じ位置 |
| 3 | `CSP_RESERVED` | 予約 |

`matrix_coefficients` が `MC_IDENTITY` (0) のときは、色差を間引けません (`subsampling_x` と `subsampling_y` は 0)。IO_AV1 の定数の名前は、仕様書の `TC_BT_2020_10_BIT` を `TC_BT_2020_10BIT` と、`CSP_COLOCATED` を `CSP_COLOCAED` と綴っています。

## プロファイル

| `seq_profile` | 名前 | ビット深度 | 白黒 | 色差 |
|---|---|---|---|---|
| 0 | Main | 8, 10 | 可 | 4:2:0 |
| 1 | High | 8, 10 | 不可 | 4:4:4 |
| 2 | Professional | 8, 10 | 可 | 4:2:2 |
| 2 | Professional | 12 | 可 | 4:2:0, 4:2:2, 4:4:4 |

3〜7 は予約です。IO_AV1 は 3 以上だと color_config で例外を投げます。

## レベル

`seq_level_idx` は 5 ビットで、レベル X.Y を `X = 2 + (seq_level_idx >> 2)`、`Y = seq_level_idx & 3` で表します (Annex A)。

| `seq_level_idx` | レベル | 最大の画素数 (MaxPicSize) | 最大の幅 × 高さ | 例 (仕様書の表) |
|---|---|---|---|---|
| 0 | 2.0 | 147456 | 2048 × 1152 | 426x240@30fps |
| 1 | 2.1 | 278784 | 2816 × 1584 | 640x360@30fps |
| 2, 3 | 2.2, 2.3 | (未定義) | | |
| 4 | 3.0 | 665856 | 4352 × 2448 | 854x480@30fps |
| 5 | 3.1 | 1065024 | 5504 × 3096 | 1280x720@30fps |
| 6, 7 | 3.2, 3.3 | (未定義) | | |
| 8 | 4.0 | 2359296 | 6144 × 3456 | 1920x1080@30fps |
| 9 | 4.1 | 2359296 | 6144 × 3456 | 1920x1080@60fps |
| 10, 11 | 4.2, 4.3 | (未定義) | | |
| 12 | 5.0 | 8912896 | 8192 × 4352 | 3840x2160@30fps |
| 13 | 5.1 | 8912896 | 8192 × 4352 | 3840x2160@60fps |
| 14 | 5.2 | 8912896 | 8192 × 4352 | 3840x2160@120fps |
| 15 | 5.3 | 8912896 | 8192 × 4352 | 3840x2160@120fps |
| 16 | 6.0 | 35651584 | 16384 × 8704 | 7680x4320@30fps |
| 17 | 6.1 | 35651584 | 16384 × 8704 | 7680x4320@60fps |
| 18 | 6.2 | 35651584 | 16384 × 8704 | 7680x4320@120fps |
| 19 | 6.3 | 35651584 | 16384 × 8704 | 7680x4320@120fps |
| 20〜23 | 7.0〜7.3 | (未定義) | | |
| 24〜30 | (予約) | | | |
| 31 | Maximum parameters | 制限なし | | |

「未定義」の行は、番号の割り当てだけがあって、制限の値がまだ決まっていないレベルです (仕様書の注記)。
ティア (`seq_tier`) は `seq_level_idx` が 7 より大きい (4.0 以上) ときだけ 1 ビットで書かれ、それ以外は 0 とみなします。High ティアの上限のビットレート (HighMbps) も 4.0 以上にしかありません。
`tests/data/basic.obu` は `seq_level_idx` 8 (4.0)、`seq_tier` 1 (High) です。`reduced_still_picture_header` の `still.obu` は 31 で、この場合ティアは読まずに 0 です。

## メタデータ OBU の種類

メタデータ OBU のペイロードは、`metadata_type` (leb128) で始まります (仕様書 5.8、6.7)。IO_AV1 はメタデータ OBU を解釈しません。

| `metadata_type` | 名前 | レイヤ固有 | 本体 |
|---|---|---|---|
| 0 | (AOM の予約) | - | |
| 1 | `METADATA_TYPE_HDR_CLL` | N | `max_cll` f(16)、`max_fall` f(16)。CEA-861.3 の最大コンテンツ輝度と最大フレーム平均輝度 |
| 2 | `METADATA_TYPE_HDR_MDCV` | N | 三原色と白色点の色度 x, y (各 f(16)、0.16 の固定小数点)、`luminance_max` f(32) (24.8 の固定小数点、cd/m²)、`luminance_min` f(32) (18.14 の固定小数点) |
| 3 | `METADATA_TYPE_SCALABILITY` | N | `scalability_mode_idc` f(8) (下の表)。14 (`SCALABILITY_SS`) のときは `scalability_structure()` で層の構造を自由に書く |
| 4 | `METADATA_TYPE_ITUT_T35` | ペイロードによる | `itu_t_t35_country_code` f(8)。0xFF なら拡張の 1 バイトが続く。その後は T.35 の国コードと事業者コードで決まる中身 |
| 5 | `METADATA_TYPE_TIMECODE` | N | `counting_type` f(5)、各種フラグ、`n_frames` f(9)、時・分・秒 (省略可)、`time_offset_length` f(5) と `time_offset_value` |
| 6〜31 | Unregistered user private | - | 利用者が自由に使う |
| 32 以上 | (AOM の予約) | - | |

- 意味を知らない `metadata_type` のメタデータ OBU は、OBU ごと無視します。
- メタデータ OBU とパディング OBU のペイロードは、「最後の 0 でないバイト」までが有効です。末尾の 0 のバイトを trailing bits の続きと見なして捨てるシステムがあっても、中身が欠けないようにするための決まりです。そのため、ペイロードがあるときは、trailing bits も含めて少なくとも 1 バイトは 0 以外になります。
- スケーラビリティのメタデータは、最初のシーケンスヘッダと最初のフレームヘッダの間に置くことが勧められています。

| `scalability_mode_idc` | 名前 | 空間レイヤ | 解像度の比 | 時間レイヤ | レイヤ間予測 |
|---|---|---|---|---|---|
| 0, 1 | `SCALABILITY_L1T2`, `L1T3` | 1 | | 2, 3 | |
| 2〜4 | `L2T1`, `L2T2`, `L2T3` | 2 | 2:1 | 1〜3 | あり |
| 5〜7 | `S2T1`, `S2T2`, `S2T3` | 2 | 2:1 | 1〜3 | なし |
| 8〜10 | `L2T1h`, `L2T2h`, `L2T3h` | 2 | 1.5:1 | 1〜3 | あり |
| 11〜13 | `S2T1h`, `S2T2h`, `S2T3h` | 2 | 1.5:1 | 1〜3 | なし |
| 14 | `SCALABILITY_SS` | (`scalability_structure()` で記述) | | | |
| 15〜17 | `L3T1`, `L3T2`, `L3T3` | 3 | 2:1 | 1〜3 | あり |
| 18〜20 | `S3T1`, `S3T2`, `S3T3` | 3 | 2:1 | 1〜3 | なし |
| 21, 22 | `L3T2_KEY`, `L3T3_KEY` | 3 | 2:1 | 2, 3 | あり |
| 23, 24 | `L4T5_KEY`, `L4T7_KEY` | 4 | 2:1 | 5, 7 | あり |
| 25〜28 | `L3T2_KEY_SHIFT`, `L3T3_KEY_SHIFT`, `L4T5_KEY_SHIFT`, `L4T7_KEY_SHIFT` | 3, 3, 4, 4 | 2:1 | 2, 3, 5, 7 | あり |
| 29〜255 | (予約) | | | | |

名前の L は空間レイヤ間の予測があるもの、S は無いもの、末尾の h は 1.5 倍の比です。
1.0.0 (2018 年 6 月) では 15〜255 が予約でした。15〜28 は 2018 年 12 月のコミットで足され、1.0.0 Errata 1 に入っています。そのコミットの題名は「8 つのモードを追加」ですが、表に増えたのは 14 個です。

## 特別な意味を持つ値と決まり

| 対象 | 値 | 意味 |
|---|---|---|
| `obu_forbidden_bit` | 0 | 常に 0。MPEG-2 TS のストリーム ID に見える並びを作らないため (仕様書の注記) |
| `obu_reserved_1bit`、`extension_header_reserved_3bits` | 0 | 書く側は 0 にし、読む側は値を無視する |
| `obu_has_size_field` | 0 | `obu_size` が無い。OBU はデータの残り全部 (`sz − 1 − obu_extension_flag` バイト) |
| `obu_size` | 0 | ヘッダだけの OBU。trailing bits も無い (テンポラルデリミタは常にこれ) |
| leb128 | 8 バイト目の最上位ビット | 0 でなければならない。8 バイトより長くはならない |
| leb128 | 値 | 2^32 − 1 以下 |
| leb128 | `80 80 00` のような冗長な形 | 許される。最短の形でなくてよい。後で値を埋めるために、場所を先に取っておける |
| `uvlc()` | 先頭の 0 が 32 個以上 | 値を読まずに 2^32 − 1 を返す |
| trailing bits | `1` の後に `0` | ペイロードの最後のビットの後ろに 1 を 1 つ置き、バイト境界まで (または余分のパディングとして) 0 を続ける。タイルグループ、タイルリスト、フレームの OBU では算術符号の終わりの処理が読む |
| `operating_point_idc` | 0 | スケーラビリティの情報が無い。全 OBU を復号し、拡張ヘッダは付けない |
| `operating_point_idc` | ビット 0〜7 / 8〜11 | 時間レイヤ k / 空間レイヤ j を含むか。同じ値の操作点を 2 つ書けない |
| `seq_level_idx` | 31 | 制限なし (Maximum parameters) |
| `seq_profile` | 3〜7 | 予約。準拠するストリームには現れない |
| `color_primaries` など | 2 | 未指定 (unspecified)。`color_description_present_flag` が 0 のときもこの値とみなす |
| `color_primaries`, `transfer_characteristics`, `matrix_coefficients` | 1, 13, 0 | sRGB。このときは `color_range` を 1、4:4:4 と決めて読まない |
| `initial_display_delay_minus_1` | 書かれていないとき | `BUFFER_POOL_MAX_SIZE − 1` とみなす |
| `still_picture` | 1 | シーケンスのフレームが 1 つだけ。`reduced_still_picture_header` が 1 なら必ず 1 |

`still_picture` が 1 で `reduced_still_picture_header` が 0 の組み合わせも許されます。動画のキーフレーム 1 枚を、1 ビット書き換えるだけで静止画として扱えるようにするためだと、仕様書の注記にあります。

### OBU の並び順

仕様書 7.5 の決まりです。IO_AV1 は並び順を検査しません。

![テンポラルユニットの中の OBU の並び](https://raw.githubusercontent.com/wiki/yoya/IO_AV1/images/av1-tu-order.svg)

- テンポラルユニットは、テンポラルデリミタ、シーケンスヘッダ (任意)、メタデータ (任意)、フレームヘッダとそれに続くタイルグループ (1 組以上) の順に並びます。パディングはどこにあってもかまいません。
- 新しい符号化ビデオシーケンス (coded video sequence) は、最初のフレームヘッダより前にシーケンスヘッダがあり、そのフレームが `show_frame` 1 のキーフレーム (`temporal_id` 0、`show_existing_frame` 0) であるテンポラルユニットから始まります。
- 1 つのシーケンスの中では、シーケンスヘッダは operating_parameters_info を除いてビット単位で同じでなければなりません。中身を変えるには新しいシーケンスを始めます。
- スケーラビリティを使わないとき、1 つのテンポラルユニットに表示されるフレームはちょうど 1 つです。
- `spatial_id` が 0 より大きい OBU は、テンポラルユニットの中で `spatial_id` の小さい順に並びます。
- キーフレームのあるテンポラルユニットごとにシーケンスヘッダを入れる必要はありません。ただし、シーケンスヘッダの無いテンポラルユニットはランダムアクセス点とはみなされません。

### tests/data/basic.obu で見る特別な形

`basic.obu` は make.php で作る 240 バイトの生成データで、上の特別な形を 1 つのテンポラルユニットに入れています (フレームなどのペイロードはダミー)。

![basic.obu のバイト配置](https://raw.githubusercontent.com/wiki/yoya/IO_AV1/images/av1-basic-obu.svg)

```
00000000: 1200 0a10 0000 0046 abbf c37a bffd 7620  .......F...z..v 
00000010: 2020 3680 3648 0410 2030 402a 8380 0001    6.6H.. 0@*....
00000020: 0203 7ac8 01aa aaaa aaaa aaaa aaaa aaaa  ..z.............
(中略)
000000e0: aaaa aaaa aaaa aaaa aaaa aaaa aa18 5566  ..............Uf
```

| 位置 | バイト | OBU |
|---|---|---|
| 0x00 | `12 00` | テンポラルデリミタ、大きさ 0 |
| 0x02 | `0a 10` + 16 バイト | シーケンスヘッダ。最後の `80` は trailing bits の `1` と `0` 7 個 |
| 0x14 | `36 48 04` + 4 バイト | フレーム (6)。`obu_extension_flag` が 1 で、拡張ヘッダ `48` は `temporal_id` 2、`spatial_id` 1 |
| 0x1b | `2a 83 80 00` + 3 バイト | メタデータ (5)。`obu_size` を 3 バイトの冗長な leb128 (`83 80 00` = 3) で書いたもの |
| 0x22 | `7a c8 01` + 200 バイト | パディング (15)。`c8 01` = 0x48 + 1 × 128 = 200 |
| 0xed | `18` + 2 バイト | フレームヘッダ (3)。`obu_has_size_field` が 0 で、データの最後までが中身 |

IO_AV1 の解析結果 (`_offset` はペイロードの位置、`_leb128Bytes` は leb128 のバイト数) です。

```
0 OBU_TEMPORAL_DELIMITER offset:2 size:0 leb:1
1 OBU_SEQUENCE_HEADER offset:4 size:16 leb:1
2 OBU_FRAME offset:23 size:4 leb:1
3 OBU_METADATA offset:31 size:3 leb:3
4 OBU_PADDING offset:37 size:200 leb:2
5 OBU_FRAME_HEADER offset:238 size:2 leb:-
```

最後の OBU は大きさを持たないので、Low Overhead Bitstream Format としては準拠しません (5.2 節は全 OBU に `obu_size` を求める)。MP4 のサンプルの最後の OBU では、この形が許されます。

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

### ISOBMFF に入れるときの細かい決まり

AV1 Codec ISO Media File Format Binding (v1.3.0) の決まりです。

| 項目 | 決まり |
|---|---|
| ブランド | `ftyp` の互換ブランドに `av01` を入れる (SHALL)。構造のブランドは `iso6` などを入れる (SHOULD) |
| サンプルエントリ | `av01`。幅と高さはシーケンスヘッダの `max_frame_width_minus_1 + 1` と `max_frame_height_minus_1 + 1` |
| compressorname | `"\012AOM Coding"` が推奨。先頭の `\012` は 8 進の 12、つまり残りの文字数 10 |
| `av1C` の先頭ビット | `marker` は常に 1。1 バイト目の最上位ビットが 1 なので、`obu_forbidden_bit` が 0 の OBU ヘッダと見分けられる |
| configOBUs | シーケンスヘッダは多くとも 1 つで、置くなら先頭。各 OBU は `obu_has_size_field` が 1。同期サンプルが無いトラックでは、シーケンスヘッダを必ず置く |
| サンプル | テンポラルユニット 1 つ。最後の OBU だけ `obu_size` を省ける |
| 入れない方がよい OBU | テンポラルデリミタ、パディング、冗長フレームヘッダ (SHOULD NOT) |
| 入れてはいけない OBU | タイルリスト (SHALL NOT) |
| 同期サンプル | 最初のフレームが `show_frame` 1 のキーフレームで、最初のフレームヘッダより前にシーケンスヘッダがあるもの |
| `ctts` | 使わない (SHALL NOT)。ムービーフラグメントのコンポジションオフセットも同じ |
| timing_info | `timing_info_present_flag` は 0 が推奨。1 でも、時刻は ISOBMFF の構造の方を使う |
| `colr` | `nclx` の `colr` を推奨。configOBUs にシーケンスヘッダが無いときは必須。ビットストリームで 2 (未指定) の値は `colr` の値で上書きできる |

サンプルグループの種類です。

| grouping_type | 意味 |
|---|---|
| `av1f` | 表示しないキーフレーム (Delayed Random Access Point) を含むサンプル。`fwd_distance` (8 ビット) 先に、それを表示する `show_existing_frame` のサンプルがある |
| `av1m` | 複数のフレームを含むサンプル |
| `av1s` | スイッチフレームで始まるサンプル |
| `av1M` | メタデータ OBU を含むサンプル。grouping_type_parameter の上位 8 ビットが `metadata_type`、下位 24 ビットは T.35 なら `metadata_itut_t35` の先頭 24 ビット |

`av1M` の `metadata_type` は 8 ビットなので、leb128 で 256 以上になる `metadata_type` は扱えません。

### codecs 引数

DASH や HTML の `type` 属性で使う RFC 6381 の codecs 引数は、`av01.<profile>.<level><tier>.<bitDepth>` と、任意の `.<monochrome>.<chromaSubsampling>.<colorPrimaries>.<transferCharacteristics>.<matrixCoefficients>.<videoFullRangeFlag>` です。

- level は `seq_level_idx` の値を 2 桁の 10 進で書きます。X.Y の形ではありません。`av01.0.04M.10` は `seq_level_idx` 4、つまりレベル 3.0 です。
- tier は `M` (0) か `H` (1)、chromaSubsampling は `subsampling_x`、`subsampling_y`、`chroma_sample_position` の 3 桁です (4:2:0 でなければ 3 桁目は 0)。
- 後半を省いたときの値は `.0.110.01.01.01.0` で、この並びで終わるなら省くことが推奨されています。
- `colr` も色の記述も無いと、BT.709 (1/1/1) を名乗ることになります。仕様書は、意図しない宣言を避けるために `colr` を付けるよう勧めています。

`sample.ivf` の `av1C` (`81 00 0c 00`) なら `av01.0.00M.08` です。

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

## 実装の違いと癖

IVF には仕様書がありません。libvpx の `ivfenc.c` と `ivfdec.c` が事実上の定義です。

- libvpx はヘッダの 16 バイト目を `rate` (タイムベースの分母)、20 バイト目を `scale` (分子) と呼びます。フレームヘッダのタイムスタンプは、64 ビットの値を下位 32 ビット、上位 32 ビットの順に書きます。
- libvpx の `ivfdec.c` は、版が 0 でないと警告を出しますが、読み続けます。IO_AV1 は IVF と見なさずに OBU の列として読みます。
- libvpx の `ivfdec.c` は、フレームの大きさが 256 MiB を超えると不正な値として扱います。
- libvpx の `ivfdec.c` には、古い vpxenc がタイムベースを 1/(2 × fps) で書いていたことへの補正があります。16 バイト目の値が 1000 未満 (20 バイト目が 10 億未満) なら 2 倍の分を戻し、それ以外は 30 fps とみなします。

## 脆弱性の例

| CVE | 実装 | 内容 |
|---|---|---|
| CVE-2024-5171 | libaom 3.9.0 より前 | 内部関数 `img_alloc_helper` の整数オーバーフローによるヒープバッファオーバーフロー。`aom_img_alloc()` などに大きな寸法を渡すと起きる |
| CVE-2024-1580 | dav1d 1.4.0 より前 | フレームサイズの大きい動画を復号するときの整数オーバーフローによるメモリ破壊 |

どちらも大きな寸法で起きる整数オーバーフローで、上の「安全」の「値の範囲」に当たります。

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

## うんちく

- `obu_forbidden_bit` は、MPEG-2 TS に入れたときに TS のストリーム ID に見える並びを作らないためのビットです (仕様書 6.2.2 の注記)。HEVC の `forbidden_zero_bit` と同じく、先頭ビットを 0 に固定しています。
- `av1C` の先頭の `marker` ビットは逆に 1 に固定しています。OBU ヘッダは最上位ビットが必ず 0 なので、`av1C` の中身を OBU の列と取り違えることがありません (AV1-ISOBMFF の注記)。
- `still_picture` と `reduced_still_picture_header` が別のフラグなのは、`still_picture` を 1 ビット書き換えるだけで、動画のフレームを静止画として扱えるようにするためです (仕様書の注記)。AVIF の仕様書の注記は、ヘッダを短くするために、できるなら両方を 1 にするとよいと書いています。
- 仕様書の版は 1.0.0 (2018 年 6 月 25 日のタグ) と 1.0.0 Errata 1 (2019 年 1 月 8 日のタグ) です。GitHub の作業版はその後も直されていて、OBU とメタデータの表の「レイヤ固有」の列は Errata 1 の後に足されたものです。
- レベル 2.2、2.3、3.2、3.3、4.2、4.3 と 7.x には番号だけがあり、制限の値はまだ決まっていません。番号を先に確保しておく作りです。
- IVF のヘッダとフレームヘッダは、AV1 の他の部分 (ビッグエンディアンのビット列、leb128) と違ってリトルエンディアンです。FourCC は、libvpx では VP8 が `VP80`、VP9 が `VP90` で、AV1 では `AV01` です。

## 仕様

- [AV1 Bitstream & Decoding Process Specification](https://aomediacodec.github.io/av1-spec/av1-spec.pdf) (AOMedia。1.0.0 Errata 1)
  - 5 シンタックス、6.2 OBU の種類、6.4 シーケンスヘッダ、Annex A プロファイルとレベル、Annex B Length delimited 形式
- [AV1 Codec ISO Media File Format Binding](https://aomediacodec.github.io/av1-isobmff/) (MP4 の `av1C`)
- [Duck IVF](https://wiki.multimedia.cx/index.php/Duck_IVF) (MultimediaWiki の IVF の説明)
- [AV1 Bitstream & Decoding Process Specification のソース](https://github.com/AOMediaCodec/av1-spec) (GitHub。タグ `v1.0.0`、`v1.0.0-errata1` と作業版。6.7 メタデータ、7.5 OBU の並び順、4.10 記法)
- [AV1 Codec ISO Media File Format Binding v1.3.0](https://aomediacodec.github.io/av1-isobmff/v1.3.0.html) (サンプルの決まり、サンプルグループ、codecs 引数)
- [libvpx の ivfenc.c / ivfdec.c](https://github.com/webmproject/libvpx) (IVF の読み書きの実装)
- [CVE-2024-5171](https://www.cve.org/CVERecord?id=CVE-2024-5171) (libaom)、[CVE-2024-1580](https://www.cve.org/CVERecord?id=CVE-2024-1580) (dav1d)
