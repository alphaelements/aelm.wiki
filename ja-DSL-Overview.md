# DSL 概要

> :book: [English version](en-DSL-Overview)

AELM はテキストベースのドメイン固有言語（DSL）を使って電子回路を記述します。このページでは、DSL のファイル種別、ドキュメント構造、基本構文について概要を説明します。

## ファイル種別

AELM プロジェクトは4種類のファイルで構成されます：

| 拡張子 | 用途 | 説明 |
|--------|------|------|
| `.aelm` | 回路ソース | 部品定義とモジュール定義を含むメインの回路ファイル |
| `.alib` | 部品ライブラリ | 再利用可能な部品定義。構文は `.aelm` と同じだが、プロジェクト間での共有を目的とする |
| `.astyle` | スタイルシート | 回路図の描画をカスタマイズする CSS ライクな構文 |
| `.aproj` | プロジェクト設定 | グリッド設定、ルーティングオプション、デフォルト値、DRC ルールなどのプロジェクトレベル設定 |

### `.aelm` -- 回路ソースファイル

最も基本的なファイル種別です。各 `.aelm` ファイルには `use` 文、`part` 定義、`module` 定義を記述できます。一般的なプロジェクトでは、1つ以上の `.aelm` ファイルで回路を定義します。

### `.alib` -- 部品ライブラリファイル

ライブラリファイルは `.aelm` と同じ構文を使いますが、再利用可能な部品定義を格納する目的で設計されています。標準ライブラリ（`std::`）は `.alib` ファイルとして配布されます。独自のライブラリを作成して、プロジェクト間で部品を共有することも可能です。

### `.astyle` -- スタイルシートファイル

スタイルシートファイルは CSS ライクな構文を使って、回路図の見た目を制御します。部品、配線、ラベルなどの視覚要素を、種別や名前で指定してスタイルを適用できます。

### `.aproj` -- プロジェクト設定

プロジェクト設定ファイルは JSON ライクな構文を使い、グリッドサイズ、ルーティングアルゴリズムのパラメータ、デフォルト値、デザインルールチェック（DRC）の閾値などのプロジェクト全体の設定を定義します。

## ドキュメント構造

`.aelm` ファイルは3つのセクションで構成されます（すべて省略可能）：

1. **`use` 文** -- ライブラリから部品をインポート
2. **`part` 定義** -- コンポーネントテンプレートを定義
3. **`module` 定義** -- インスタンスと接続を持つ回路ブロックを定義

完全な例を以下に示します：

```
// Import from standard library
use std::passive::Resistor
use std::power::{VCC, GND}

// Custom part definition
part CustomSensor {
    params {
        threshold: Volt = 2.5
    }
    pins {
        vcc: power @1
        gnd: ground @2
        out: output @3
    }
    symbol: ic(left: 1, right: 1, top: 1)
}

// Circuit module
module SensorBoard {
    instances {
        S1: CustomSensor(threshold: 3.3)
        R1: Resistor(value: 10k)
        PWR: VCC
        GND1: GND
    }
    connections {
        PWR.pin -> S1.vcc
        S1.gnd -> GND1.pin
        S1.out -> R1.p1
    }
}
```

## Use 文（インポート）

`use` 文はライブラリから部品定義をインポートします。

### 単一インポート

```
use std::passive::Resistor
```

### グループインポート

波括弧を使って、同じカテゴリから複数の部品をインポートできます：

```
use std::passive::{Resistor, Capacitor, Inductor}
```

### パス構造

インポートパスは以下の構造に従います：

```
library_name::category::PartName
```

- **`library_name`** -- インポート元のライブラリ（例：標準ライブラリの場合 `std`）
- **`category`** -- ライブラリ内のグループ分け（例：`passive`、`power`、`semiconductor`）
- **`PartName`** -- インポートする部品名（PascalCase）

標準ライブラリは `std::` プレフィックスを使用します。カスタムライブラリは独自の名前空間を使用します。

## コメント

### 行コメント

`//` で単一行コメントを記述します：

```
// This is a line comment
R1: Resistor(value: 10k)  // Inline comment
```

### ドキュメントコメント

`///` でドキュメントコメントを記述します。LSP のホバーツールチップに表示されます：

```
/// Pull-up resistor for I2C SDA line
R1: Resistor(value: 4.7k)
```

## 命名規則

| 要素 | 規則 | 例 |
|------|------|-----|
| 部品名 | PascalCase | `Resistor`、`OpAmpCircuit`、`CustomSensor` |
| モジュール名 | PascalCase | `SensorBoard`、`PowerSupply` |
| インスタンス名 | UPPER_SNAKE_CASE または PascalCase | `R1`、`Q1`、`AMP1`、`GND1` |
| ポート/ピン名 | snake_case または UPPER | `vcc`、`gnd`、`p1`、`VCC`、`GND` |

## インデントとフォーマット

- インデントには**スペース4つ**を使用（タブは不可）
- `aelm fmt` コマンドで `.aelm` と `.alib` ファイルを自動フォーマット
- `rot:` と `place:` はインスタンスレベルのプロパティであり、`()` 内には記述しない

```
module Example {
    instances {
        R1: Resistor(value: 10k)
            rot: 90
            place: (10, 20)
    }
}
```

## 関連ページ

- [クイックスタート](Getting-Started) -- 最初の回路を作るためのクイックスタートガイド
- [部品定義](DSL-Part-Definition) -- 部品定義の詳細な構文
- [モジュール定義](DSL-Module-Definition) -- モジュール定義の詳細な構文
- [Notes](ja-DSL-Notes) -- Phase 1 アノテーション層（テキスト）
- [Math](ja-DSL-Math) -- Phase 3 アノテーション層（LaTeX 数式組版）
- [Plot](ja-DSL-Plot) -- Phase 4 アノテーション層（データプロット・関数トレース）
- [Timing](ja-DSL-Timing) -- デジタルタイミングチャート（`timing {}`: 波形・edges・SPI/I2C/UART プロトコルエンコード）
