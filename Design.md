[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、プロパティとメソッドの一覧は [[機能|API]] にあります。

## クラス

| クラス | ファイル | 役割 |
|---|---|---|
| `IO_AV1` | `IO/AV1.php` | 入口。先頭が IVF なら `IO_AV1_IVF` に、そうでなければ `IO_AV1_OBU` に渡す |
| `IO_AV1_IVF` | `IO/AV1/IVF.php` | IVF コンテナ。ヘッダと各フレームを読み、フレームの中身を `IO_AV1_OBU` で解釈する |
| `IO_AV1_OBU` | `IO/AV1/OBU.php` | OBU の列 |
| `IO_AV1_Bit` | `IO/AV1/Bit.php` | `IO_Bit` の派生。仕様書の記法に合わせた読み込み |
| `IO_Bit` (別パッケージ) | | ビット単位の読み込み |

## データの持ち方

### IO_AV1

`parse()` の結果は、IVF なら `IVF` に、OBU の列なら `OBU` に入ります。使わない方は `null` です。

### IO_AV1_IVF

| プロパティ | 内容 |
|---|---|
| `signature` | `"DKIF"` |
| `version` | 0 |
| `headerLength` | ヘッダの大きさ (通常 32) |
| `codec` | FourCC (`"AV01"`) |
| `width` / `height` | 幅・高さ |
| `fpsNum` / `fpsDenom` / `fps` | フレームレートの分子・分母と、その商 |
| `frameNum` | ヘッダに書かれたフレーム数 (そのまま) |
| `frames` | フレームの配列 |
| `_ivfData` | `parse()` に渡したデータ |

`frames` の各要素は、`frameSize` (中身の大きさ)、`timestamp`、`payload` (中身のバイト列)、`obu` (中身を読んだ `IO_AV1_OBU`)、`_offset` (元のデータでのフレームヘッダの位置) を持つ配列です。

### IO_AV1_OBU

`OBUs` が OBU の配列、`_data` が渡したデータです。各 OBU は次のキーを持つ配列です。

| キー | 内容 |
|---|---|
| `obu_header` | `obu_forbidden_bit` `obu_type` `obu_extension_flag` `obu_has_size_field` `obu_reserved_1bit`。拡張ヘッダがあれば `obu_extention_header` (`temporal_id` `spatial_id` `reserved_3bits`) |
| `obu_size` | 中身の大きさ。`obu_has_size_field` が 0 なら、データの残りから求める |
| `_offset` | 中身の先頭の位置 (OBU ヘッダと大きさの後) |
| `_leb128Bytes` | `obu_size` の leb128 のバイト数 (`obu_has_size_field` が 1 のときだけ) |
| `sequence_header_obu` | sequence header のときだけ |

`sequence_header_obu` は、仕様書 (5.5) のシンタックス要素名をキーにした配列です。
操作点ごとの値 (`operating_point_idc`, `seq_level_idx`, `seq_tier`, `decoder_model_present_for_this_op`, `initial_display_delay_present_for_this_op`, `initial_display_delay_minus_1`, `operating_parameters_info`) は、操作点の番号を添字にした配列です。
`timing_info`, `decoder_model_info`, `color_config` は入れ子の配列です。
ビットストリームに無く、条件から決まる値 (reduced_still_picture_header のときのフラグや、`color_description_present_flag` が 0 のときの `color_primaries` など) も入ります。

デコードの途中で使う変数 (`OperatingPointIdc`, `OrderHintBits`, `BitDepth`, `NumPlanes`, `SeenFrameHeader`) は、`IO_AV1_OBU` のプロパティに入ります。

## parse の流れ

1. `IO_AV1::parse()` は `IO_AV1_IVF::isIVF()` で、32 バイト以上あり、先頭が `DKIF` で、バージョンが 0 かを見る。
2. IVF なら、ヘッダ (32 バイト) のあと、データの終わりまでフレーム (大きさ 4 バイト、タイムスタンプ 8 バイト、中身) を読む。ヘッダのフレーム数は使わない (書き出し側がシークできないと、0 や 0xFFFFFFFF が入るため)。
3. OBU の列は、OBU ヘッダと大きさを読み、sequence header と temporal delimiter は中身を解釈する。そのあと、中身の先頭から `obu_size` 進んだ位置に移る。中身を解釈しない OBU も、この位置で次に進む。

## build の流れ

1. `IO_AV1::build()` は、`IVF` があれば `IO_AV1_IVF::build()`、`OBU` があれば `IO_AV1_OBU::build()` を呼ぶ。
2. OBU の列: OBU ごとに、`obu_header` (と `obu_extention_header`) の値からヘッダを書き、`obu_has_size_field` が 1 なら中身の長さを leb128 で書き (元の `_leb128Bytes` が最短より長ければそのバイト数で)、中身を元のバイト列のまま書く。
3. IVF: ヘッダ (32 バイト) を各プロパティから書き (frameNum の後ろの 4 バイトは入力のまま)、フレームごとに `obu` の `build()` の結果を中身にして、その長さを `frameSize` に、`timestamp` はそのまま書く。

手を加えずに parse したものは、入力と同じバイト列になります。

# 実装詳細

- `IO_AV1_Bit` の読み込み: `get_f(n)` は n ビット (MSB から)、`get_uvlc()` は先頭の 0 の数を数えて読む可変長 (32 個以上なら 2^32 - 1)、`get_le(n)` は n バイトのリトルエンディアン、`get_leb128()` は最大 8 バイトの LEB128。`get_position()` はバイト境界でないと例外を投げる。
- 操作点は 0 番を選びます (`choose_operating_point()` は常に 0)。
- `seq_profile` が 3 以上だと、color_config で例外になります。
- `getFrameNum()` は実際に読んだフレーム数を返します。ヘッダの `frameNum` と違うと、`dump()` が標準エラーに警告を出します。
- `isIVF()` は、`DKIF` でバージョンが 0 でないと、標準エラーにメッセージを出して偽を返します。その場合、データは OBU の列として読まれます。
- ダンプで `(...)` に囲まれた値は、ビットストリームから読まずに条件から決まる値です。`-h` (`hexdump` オプション) を付けると、OBU ごとに中身を 16 進ダンプで表示します。IVF では、ヘッダ (32 バイト) と各フレームのヘッダ (12 バイト) も入力の先頭からの位置で表示します。OBU の中身のアドレスは、IVF ではフレームの中身の先頭からの位置です。

## エラー

- temporal delimiter 以外で `obu_size` が 0 の OBU があると `Exception` を投げます。
- データが足りないときは `IO_Bit_Exception` が出ます。
- `av1dump.php` は、`parse()` の例外をメッセージとスタックトレース付きで標準出力に出し、終了コード 1 で終わります。
- `build()` は、値がビット幅に収まらないとき、`codec` / `signature` が 4 バイトでないとき、中身が切れた OBU があるときに `Exception` を投げます。`av1rebuild.php` は例外のメッセージを標準エラーに出し、終了コード 1 で終わります。

# 既知の制限

- frame header、tile group、metadata などの OBU は解釈しない。
- temporal delimiter 以外で `obu_size` が 0 の OBU (大きさ 0 の padding など) があると、そこで例外になる。
- 操作点は 0 固定で、拡張ヘッダの temporal_id / spatial_id による選別はしない。
- Annex B (Length delimited) 形式 (`aomenc --annexb=1` など) には対応していない。見分けもしないので、渡すと先頭の長さを OBU ヘッダとして読み、エラーにならずに誤った値を出す。
- `OperatingPointIdc` などは OBU の列ごとに 1 つなので、sequence header が複数あると最後のものの値になる。
- reduced_still_picture_header の sequence header のダンプは、条件から決まる値が改行されずに 1 行に並ぶ。
- av1dump.php の `-t` `-v` `-d` は効果が無い。
- PHP 8.2 以降では動的プロパティの Deprecated メッセージが出る。`php -d error_reporting='E_ALL & ~E_DEPRECATED' ...` で消せる。
- `build()` は `sequence_header_obu` などの解釈した値を書き直さない。変えても出力には反映されない。
- 最後の OBU の `obu_size` がデータの残りより大きい (途中で切れた) 入力は parse できるが、`build()` は例外にする。
