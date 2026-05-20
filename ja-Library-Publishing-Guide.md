# ライブラリ配布ガイド

> **[English version / 英語版](en-Library-Publishing-Guide.md)**

第三者が作成した parts ライブラリを AELM 回路から `use` で参照できるように配布する手順をまとめる（`0.2.0` で導入）。

## 命名規則

各 `.alib` の `library {}` ヘッダにおける `name` には、リバース DNS 風の `@aelm/<name>` を用いる:

```
library {
    name: "@aelm/analog-basic"
    version: "0.1.0"
    license: "MIT OR Apache-2.0"
    authors: ["Alice", "Bob"]
    aelm_version: ">=0.1.0"
}
```

`name` は consumer が import する全ライブラリで一意である必要がある。`version` は [semver](https://semver.org/) に従う。`aelm_version` は [VersionReq](https://docs.rs/semver/latest/semver/struct.VersionReq.html) 形式で、AELM CLI は実行中のバージョンがこれを満たさない場合に `E_LIB_001` を発行する（`--ignore-version` で一時的に抑制可能、[CLI リファレンス](ja-CLI-Reference.md#グローバルフラグ) 参照）。

## フォルダ構成

最小の配布レイアウト:

```
my-library/
├── LICENSE
├── README.md
└── parts/
    ├── analog.alib
    └── digital.alib
```

各 `.alib` は冒頭に `library {}` ヘッダを置く。関連する part とカスタム `symbol {}` ブロックは同一ファイルにまとめると見通しが良い。consumer はサーチパス登録後、`use "<name>.alib"` でファイル単位にアクセスする。

## MIT LICENSE テンプレ

```
MIT License

Copyright (c) <YEAR> <AUTHOR>

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, ...
```

（実際の配布時は正規の MIT 本文に置換すること）

## README テンプレ

````markdown
# @aelm/<name>

ライブラリの簡単な説明。

## インストール

本リポジトリを clone し、`.aproj` の `libraries {}` に登録する:

```
libraries {
    my_lib: "./vendor/aelm-my-lib/parts"
}
```

または CLI で `-L path/to/parts` を渡す。

## 使用例

```
use "my_lib/analog.alib"

module Demo {
    instances {
        A1: OpAmp
    }
}
```

## ライセンス

MIT OR Apache-2.0
````

## GitHub への公開

1. GitHub 組織下に `@aelm/<name>` リポジトリを作る。
2. `v0.1.0`, `v0.1.1` … と `library.version` に合わせて tag を切る。
3. Phase 3 では中央レジストリを持たない。consumer は `git clone` または submodule で取得する。

## ライブラリの取り込み

consumer 側から AELM にライブラリ位置を伝える 3 つの手段:

- CLI `-L /path/to/parts`（実行ごと）
- `.aproj` の `libraries { my_lib: "/path/to/parts" }`（プロジェクトごと）
- 環境変数 `AELM_LIBRARY_PATH=/path/to/parts`（シェルごと）

`libraries {}` ブロックの文法は [DSL プロジェクト設定](ja-DSL-Project-Config.md) を参照。

## 検証

公開前に linter を実行する:

```bash
aelm lib validate ./parts
aelm lib validate ./parts --strict
```

`--strict` は `library {}` ヘッダ欠如や `library.name` 空などのメタデータ警告をエラーに昇格させる。ルール一覧は [CLI リファレンス](ja-CLI-Reference.md#lib-validate-134-p3) を参照。

## SVG からカスタム symbol を生成する

ベクタ編集ツールで作った図版を AELM DrawCommand に変換する:

```bash
aelm lib compile vendor-glyph.svg -o vendor-glyph.json
aelm lib compile vendor-glyph.json --to-aelm -o vendor-glyph.alib
```

受理する SVG 要素: `<line>`, `<rect>`, `<circle>`, `<polyline>`, `<polygon>`。ピンは `xmlns:aelm="http://aelm.dev/ns"` 名前空間の `<aelm:pin name="..." x="..." y="..." direction="left|right|up|down"/>` で表現する。

`symbol {}` DSL 全体については [Symbol Authoring](ja-Symbol-Authoring.md) を参照。

## バージョニングポリシー

- patch (`0.1.0` → `0.1.1`): part 名・pin 名・symbol 形状・メタデータに破壊的変更なし。全 consumer が安全に採用可能。
- minor (`0.1.x` → `0.2.0`): 追加のみ（新 part・新 symbol バリアント）。削除・リネームなし。
- major (`0.x.y` → `1.0.0`): 破壊的変更。新しい AELM に依存する変更を含む場合は `aelm_version` も引き上げる。

consumer 側で再エクスポートする場合は `^0.1` または `>=0.1.0, <0.2.0` 形式の要件を自身の `library {}` ヘッダに記述する。
