[[Home]] > [[機能|API]]

# 機能

クラスごとのメソッドの一覧です。プロパティと配列のキーは [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## IO_AV1

| メソッド | 内容 |
|---|---|
| `parse($av1Data, $opts = array())` | IVF か OBU の列を読み、`IVF` か `OBU` に入れる |
| `dump($opts = array())` | 構造を表示する。`$opts['hexdump']` が真なら OBU ごとに中身の 16 進ダンプも出す (IVF ではヘッダと各フレームのヘッダも) |
| `build($opts = array())` | `IVF` か `OBU` からバイト列を書き出し、文字列で返す。`parse()` の前に呼ぶと `Exception` |

## IO_AV1_IVF

| メソッド | 内容 |
|---|---|
| `IO_AV1_IVF::isIVF($data)` | IVF (32 バイト以上、`DKIF`、バージョン 0) か |
| `parse($data, $opts = array())` | IVF を読む |
| `getFrameNum()` | 読んだフレームの数 |
| `getPayload($i)` | `$i` 番目のフレームの中身 (OBU の列のバイト列) |
| `dump($opts = array())` | 表示する。`$opts['hexdump']` が真なら、ヘッダ (32 バイト) と各フレームのヘッダ (12 バイト) の 16 進ダンプも出す |
| `build($opts = array())` | IVF を書き出す。ヘッダは各プロパティから (frameNum の後ろの 4 バイトは入力のまま)、各フレームの中身は `obu` の `build()` で書き、`frameSize` はその長さにする。`timestamp` はそのまま |

## IO_AV1_OBU

| メソッド | 内容 |
|---|---|
| `parse($data, $opts = array())` | OBU の列を読み、`OBUs` を作る |
| `dump($opts = array())` | 表示する。`$opts['hexdump']` が真なら OBU ごとに中身の 16 進ダンプも出す |
| `build($opts = array())` | OBU の列を書き出す。OBU ヘッダ・拡張ヘッダは `obu_header` から、`obu_size` は中身の長さから leb128 で (元が最短より長いバイト数ならそのバイト数で)、中身は元のバイト列のまま |
| `IO_AV1_OBU::buildLEB128($value, $minBytes = 1)` | `$value` を、`$minBytes` バイト以上の leb128 にする |
| `IO_AV1_OBU::getOBUTypeName($obu_type)` | obu_type の名前 (`OBU_SEQUENCE_HEADER` など。予約は `Reserved`、範囲外は `UNKNOWN`) |
| `IO_AV1_OBU::getCPName($cp)` `getTCName($cp)` `getMCName($cp)` `getCSPName($cp)` | color_primaries, transfer_characteristics, matrix_coefficients, chroma_sample_position の名前 |
| `choose_operating_point()` | 選ぶ操作点 (常に 0) |
| `parse_obu_header($bit, $opts = array())` `parse_obu_extention_header($bit, $opts = array())` | OBU ヘッダ / 拡張ヘッダを読む |
| `parse_sequence_header_obu($bit)` | sequence header を読む |
| `parse_color_config($bit, $obu)` | color_config を読む (`$obu` は読みかけの sequence header) |
| `parse_timing_info($bit)` `parse_decoder_model_info($bit)` | timing_info / decoder_model_info を読む |
| `parse_operating_parameters_info($bit, $decoder_model_info)` | 操作点 1 つ分の operating_parameters_info を読む |
| `parse_temporal_delimiter_obu($bit)` | temporal delimiter (`SeenFrameHeader` を 0 にする) |
| `dump_*` | それぞれの表示 (`dump()` の中で使う) |

`build()` は、値がビット幅に収まらないとき、`codec` や `signature` が 4 バイトでないとき、最後の OBU の中身がデータの終わりで切れているときに `Exception` を投げます。

obu_type などの値は、クラス定数 (`IO_AV1_OBU::OBU_SEQUENCE_HEADER`, `CP_BT_709`, `TC_SRGB`, `MC_IDENTITY`, `CSP_UNKNOWN` など) でも書けます。

## IO_AV1_Bit

`IO_Bit` のメソッドに加えて、次のものがあります。

| メソッド | 内容 |
|---|---|
| `get_f($n)` | n ビットの符号無し整数 (MSB から) |
| `get_uvlc()` | uvlc() |
| `get_le($n)` | n バイトのリトルエンディアン |
| `get_leb128()` | leb128() |
| `get_position()` | 現在のバイト位置。バイト境界でなければ例外 |
| `set_position($posi)` | バイト位置を設定する |
