> [!NOTE]
> [English version](en-Getting-Started)

# AELM をはじめよう

<img src="images/aelm-logo-text.svg" alt="AELM Logo" width="200">

## 1. AELM とは？

AELM（**A**gent-native **E**lectronic **L**ayout **M**arkup）は**テキストベースの電子回路図エディタ**です。グラフィカルツールでコンポーネントをドラッグ＆ドロップする代わりに、`.aelm` ファイルにコードとして回路を記述すると、AELM がプロフェッショナル品質の回路図としてレンダリングします。

主な特徴:

- **回路をコードで記述** -- バージョン管理、差分比較、コードレビューが可能
- **VSCode 拡張機能**によるライブプレビュー -- 左側で編集、右側で回路図がリアルタイム更新
- **標準ライブラリ** -- 抵抗、コンデンサ、LED、IC など一般的な電子部品を収録
- **デザインルールチェック (DRC)** -- 配線ミスを基板製造前に検出

## 2. ファイルタイプ

AELM では4種類のファイルを使用します:

| 拡張子    | 用途 |
|-----------|------|
| `.aelm`   | 回路ソースファイル -- 回路図の設計データ |
| `.alib`   | パーツライブラリファイル -- 再利用可能な部品定義 |
| `.astyle` | スタイル/テーマファイル -- 色、フォント、線幅の制御 |
| `.aproj`  | プロジェクト設定 -- 複数ファイルの設計を管理 |

通常は `.aelm` ファイルの編集が中心です。標準ライブラリが `.alib` ファイルを提供するため、一般的な部品を自分で定義する必要はほとんどありません。

## 3. はじめての回路 -- LED ドライバ

電源から抵抗と LED を通してグランドに電流を流す、シンプルな LED ドライバ回路を作りましょう。これは電子回路の「Hello, World!」です。

`led_driver.aelm` というファイルを作成し、以下の内容を記述します:

```aelm
// My first AELM circuit -- LED driver

part Resistor {
    params {
        value: Ohm = 10k
    }
    pins {
        p1: passive @1
        p2: passive @2
    }
    symbol: resistor
}

part LED {
    pins {
        a: passive @1
        k: passive @2
    }
    symbol: led
}

part VCC {
    pins {
        pin: passive @1
    }
    symbol: power_flag
}

part GND {
    pins {
        pin: passive @1
    }
    symbol: gnd_flag
}

module LedDriver {
    instances {
        R1: Resistor(value: 330)
        D1: LED
        PWR: VCC
        GND1: GND
    }
    connections {
        PWR.pin -> R1.p1
        R1.p2 -> D1.a
        D1.k -> GND1.pin
    }
}
```

> **`symbol:` について** — `resistor`、`led`、`power_flag`、`gnd_flag` は AELM バイナリに同梱される**ビルトインシンボルテンプレート**であり、`use` 文なしで常に利用可能。35 種の一覧は [Stdlib-Symbols](ja-Stdlib-Symbols) を参照。`use std::...` で import する *stdlib のパーツ* は、これらのビルトインシンボルに対して定型的なピン名とフットプリントを束ねた薄いラッパーに過ぎず、上記のような `part` 定義を毎回書かずに済ませたい時の共通化である。

![ja-Getting-Started example 0](images/ja-Getting-Started_0.svg)

### コードの解説

#### `part` ブロック -- 部品の定義

各 `part` ブロックは電子部品の種類を定義します:

```
part Resistor {
    params {
        value: Ohm = 10k       // パラメータ: 名前、単位、デフォルト値
    }
    pins {
        p1: passive @1          // ピン名、電気的タイプ、ピン番号
        p2: passive @2
    }
    symbol: resistor        // 描画するシンボル
}
```

- **`params`** -- 抵抗値、容量、電圧などの部品パラメータ。名前、単位、オプションのデフォルト値を持ちます。
- **`pins`** -- 物理的な接続点。各ピンには名前、電気的タイプ、ピン番号(`@N`)があります。
- **`symbol`** -- 回路図のレンダリングに使用するグラフィカルシンボルを選択します。

#### 電気的タイプ

ピンの電気的タイプにより、デザインルールチェックが可能になります:

| タイプ    | 意味                       | 例                   |
|-----------|----------------------------|----------------------|
| `passive` | 双方向パッシブ接続         | 抵抗のリード線       |
| `input`   | 信号入力                   | オペアンプの非反転入力 |
| `output`  | 信号出力                   | オペアンプの出力     |
| `power`   | 電源ピン                   | VCC                  |
| `ground`  | グランド基準               | GND                  |

#### `module` ブロック -- 回路の構築

`module` は部品を組み合わせて回路を構成します:

```
module LedDriver {
    instances {
        R1: Resistor(value: 330)    // インスタンス名: 部品タイプ(パラメータ)
        D1: LED                     // パラメータ不要
        PWR: VCC
        GND1: GND
    }
    connections {
        PWR.pin -> R1.p1            // VCC から抵抗の入力へ
        R1.p2 -> D1.a              // 抵抗の出力から LED のアノードへ
        D1.k -> GND1.pin           // LED のカソードからグランドへ
    }
}
```

- **`instances`** -- 部品の名前付きインスタンスを作成します。括弧内でデフォルトパラメータ値をオーバーライドできます。
- **`connections`** -- `->` 演算子でピン同士を配線します。`インスタンス名.ピン名` の形式で指定します。

`->` 演算子は左から右へ接続をチェーンし、信号の流れを読みやすく表現します: 電力は VCC から R1 を通り、D1 を通り、GND へと流れます。

## 4. 標準ライブラリの利用

すべての部品をゼロから定義するのは手間がかかります。AELM には一般的な電子部品の標準ライブラリが付属しています。`use` 文でインポートしましょう:

```
use std::passive::{Resistor, Capacitor}
use std::semiconductor::LED
use std::power::{VCC, GND}

module LedDriver {
    instances {
        R1: Resistor(value: 330)
        D1: LED
        PWR: VCC
        GND1: GND
    }
    connections {
        PWR.pin -> R1.p1
        R1.p2 -> D1.a
        D1.k -> GND1.pin
    }
}
```

先ほどと同じ回路が、より少ない行数で記述できます。標準ライブラリの内容:

- **`std::passive`** -- Resistor, Capacitor, Inductor など
- **`std::semiconductor`** -- LED, Diode, NPN, PNP, NMOS, PMOS など
- **`std::power`** -- VCC, GND などの電源シンボル
- **`std::ic`** -- よく使われる集積回路

## 5. 次のステップ

はじめての回路ができたら、以下のトピックでさらに学びましょう:

- [DSL 概要](DSL-Overview) -- 言語リファレンス全体
- [DSL パーツ定義](DSL-Part-Definition) -- パラメータ、ピングループ、カスタムシンボルを使った高度な部品定義
- [DSL モジュール定義](DSL-Module-Definition) -- 階層モジュール、バス、レイアウト制御
- [DSL 接続構文](DSL-Connections) -- 接続構文、バス、ネットラベル、高度な配線

---

## 関連ページ

- [DSL 概要](DSL-Overview)
- [DSL パーツ定義](DSL-Part-Definition)
- [DSL モジュール定義](DSL-Module-Definition)
- [DSL 接続構文](DSL-Connections)
