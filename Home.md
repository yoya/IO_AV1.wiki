# 紹介

IO_AV1 は、AV1 のビットストリームを解釈してダンプする PHP ライブラリです。
IVF コンテナと、OBU (Open Bitstream Unit) を並べただけのデータ (Low Overhead Bitstream Format) を読めます。
ビット単位の読み込みに [IO_Bit](https://github.com/yoya/IO_Bit) を使っています。

ライセンスは MIT です。

# 概要

## インストール

composer でも、PHP の include_path に置いても動きます。PHP 5.4 以降と IO_Bit (2.4.3 以降か 4.x) が必要です。

```
% composer require yoya/io_av1
```

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_AV1.git
% cp -r IO_Bit/IO IO_AV1/IO <PHP_INCLUDE_DIR>/.
```

## できること

- IVF のヘッダ (コーデック、幅・高さ、フレームレート、フレーム数) と各フレームを読む
- OBU の列を読む: OBU ヘッダ・拡張ヘッダ、大きさ
- sequence header を解釈する: プロファイル、レベル、操作点、timing_info、decoder_model_info、operating_parameters_info、画像の大きさ、符号化ツールのフラグ、color_config
- temporal delimiter を解釈する
- 仕様書の記法 (`f(n)`, `uvlc()`, `le(n)`, `leb128()`) での読み込み (`IO_AV1_Bit`)
- 解釈した結果から IVF・OBU の列を書き出す (`build()`)。OBU ヘッダ・IVF ヘッダは値から書き、`obu_size` と `frameSize` は計算し直す
- 構造のダンプ (`sample/av1dump.php`、`-h` で 16 進ダンプ付き)、書き出し直し (`sample/av1rebuild.php`)

## できないこと

- frame header、tile group、metadata などの OBU は中身を解釈しません。
- `build()` は sequence header などの中身を書き直しません。解釈した値を変えても出力には反映されません。

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_AV1/wiki/Design) | クラスの構成、IVF と OBU のデータの持ち方、parse と build の流れ、既知の制限 |
| [利用方](https://github.com/yoya/IO_AV1/wiki/Usage) | 画像の大きさ・OBU の一覧・フレームの取り出し・書き換えて書き出す・IO_AV1_Bit のコード例、av1dump.php、av1rebuild.php |
| [機能](https://github.com/yoya/IO_AV1/wiki/API) | クラスごとのプロパティとメソッドの一覧 |
| [AV1 形式](https://github.com/yoya/IO_AV1/wiki/Format) | AV1 の構造の解説 (入門から実務まで、図付き) |

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_AVIF](https://github.com/yoya/IO_AVIF/wiki) | AVIF の画像データは AV1 (av1C と OBU) |
| [IO_Matroska](https://github.com/yoya/IO_Matroska/wiki) | WebM・Matroska に AV1 の映像が入る |
| [IO_ISOBMFF](https://github.com/yoya/IO_ISOBMFF/wiki) | MP4 (ISOBMFF) に AV1 の映像が入る |

ほかの動画の形式: [IO_FLV](https://github.com/yoya/IO_FLV/wiki), [IO_F4V](https://github.com/yoya/IO_F4V/wiki), [IO_HEVC](https://github.com/yoya/IO_HEVC/wiki), [IO_VP6](https://github.com/yoya/IO_VP6/wiki)。IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php tests/run.php
```

失敗すると終了コード 1 を返します。IO_Bit は vendor/ (composer install) か include_path から読みます。composer install していなければ `php -d include_path=.:../IO_Bit tests/run.php` で動かします。
