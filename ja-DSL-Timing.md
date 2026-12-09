# DSL タイミングチャート

> :book: [English version here](en-DSL-Timing)

Aelm はモジュールレベルの `timing {}` ブロックから、データシート品質のデジタル信号タイミング図を描画します。タイミングチャートは純粋な装飾要素で、DRC やルーティングは無視します。回路図の一部として描画され（`aelm render`、`aelm export-svg`、エディタのキャンバス）、`aelm doc` のドキュメントにも図として含まれます。`0.7.0` から利用可能です。

## クイックサンプル

```
module SPI_Master {
    timing {
        T1: timing_chart {
            place: (0, 0)
            size: (100, 40)
            period: "100ns"

            signals {
                SCK:   wave "0pPpPpPpP0" label: "SCK"
                MOSI:  wave "x=.=.=.=.x" data: ["D7","D6","D5","D4"] label: "MOSI"
                MISO:  wave "z=.=.=.=.z" data: ["Q7","Q6","Q5","Q4"] label: "MISO" phase: 0.5
                CS_N:  wave "10.......1" label: "CS" active: low
            }

            edges {
                SCK -> MOSI   at: 1  label: "t_su(DI)" style: dimension
                SCK -> MISO   at: 2  label: "t_v(DO)"  style: dimension
                CS_N -> SCK   at: 1  label: "t_css"    style: dimension
            }

            config {
                hscale: 2
                head_text: "SPI Mode 0 (CPOL=0, CPHA=0)"
                foot_text: "f_SCK = 10 MHz"
                grid: true
                frame: true
            }
        }
    }
}
```

## チャートの構造

各チャートは `<id>: timing_chart { ... }` で宣言します。チャート ID はモジュール内で一意でなければなりません（`E_TIMING_ID`）。

| プロパティ | 意味 |
|---|---|
| `place: (x, y)` | 左上の位置。インスタンスのピンを基準にしたピン相対 `place:` も指定可能。存在しないインスタンス・ピン、およびユニット展開されたインスタンスへのピン相対指定は `E_TIMING_PLACE` |
| `size: (w, h)` | チャートのサイズ（グリッド単位、デフォルト `(80, 30)`）。幅・高さは正の数（`E_TIMING_SIZE`） |
| `period: "100ns"` | 表示用ラベルのみ。数値としては解釈されず、描画スケールにも影響しない |
| `lock:` | ロックレベル（他のアノテーションと同じ） |
| `signals { ... }` | 波形（後述） |
| `edges { ... }` | 時間制約アノテーション |
| `ranges { ... }` | 範囲ブラケット・ブレース・ライン |
| `cursors { ... }` | 垂直カーソルライン |
| `markers { ... }` | 波形上テキストマーカー |
| `comments { ... }` | チャート内コメント（矢印付きアノテーション） |
| `protocol <name> { ... }` | データから波形を自動生成（SPI / I2C / UART） |
| `config { ... }` | 装飾オプション |

## wave 文字

wave 文字列は 1 文字が 1 タイムスロットに対応します。

| 文字 | 意味 | 描画 |
|---|---|---|
| `1` | High | 上段の水平線 |
| `0` | Low | 下段の水平線 |
| `p` | 正エッジクロック | L → H → L のパルス |
| `n` | 負エッジクロック | H → L → H のパルス |
| `P` | 正エッジクロック（矢印付き） | `p` + エッジ矢印 |
| `N` | 負エッジクロック（矢印付き） | `n` + エッジ矢印 |
| `z` | ハイインピーダンス | 中段の破線 |
| `x` | 不定 / Don't care | ハッチング塗りつぶし |
| `.` | 前状態を継続 | 直前のスロットを延長 |
| `\|` | タイムギャップ | 波線（時間省略マーク） |
| `=` | バス（データ） | 菱形遷移 + 内部データラベル |
| `2`-`9` | バス（色分け） | 菱形遷移 + 色付き |
| `u` | アナログ上昇ランプ | 斜め上昇線 |
| `d` | アナログ下降ランプ | 斜め下降線 |

上記以外の文字や空の wave 文字列は `E_TIMING_WAVE` です。

## 信号

```
signals {
    SIG:  wave "01..10" label: "Signal Name" data: ["A","B"] phase: 0.3
    CS:   wave "10..01" active: low
    OUT:  wave "0.1..0" rise: 0.3 fall: 0.1
    TX:   bits [0xA5] order: msb_first label: "TX Data"
}
```

信号 ID はチャート内で一意でなければなりません（`E_TIMING_ID`）。`wave` の後にコロンを付けた `wave: "..."` も受理されます。

| 属性 | 意味 | 診断 |
|---|---|---|
| `label: "..."` | 表示名（省略時は ID） | - |
| `data: ["..", ..]` | `=` スロットに順に割り当てるラベル | `=` の数と件数が違うと `E_TIMING_DATA` |
| `phase: f` | 波形のサブスロットオフセット（1 スロットに対する `0.0`-`1.0`）。setup/hold のずれ表現用 | 範囲外は `E_TIMING_PHASE` |
| `active: low` | 信号名にオーバーバーを表示（表示専用） | `low` 以外は `E_TIMING_ACTIVE` |
| `rise: f` / `fall: f` | 信号ごとの遷移幅（スロット幅に対する比率、デフォルト `0.15`）、`0.01`-`0.49` | 範囲外は `E_TIMING_RISE` |
| `bits [0xA5, ...]` | IR 構築時に `0`/`1` の wave へ展開。`wave` とは排他 | `E_TIMING_BITS` |
| `order: msb_first \| lsb_first` | `bits` のビット順（デフォルト `msb_first`） | 他の値は `E_TIMING_ORDER` |
| `width: N` | `bits` の明示ビット幅（`1`-`64`）。省略時は最大値が収まる最小の 8/16/32/64 | `wave` 信号への指定、範囲外、`width:` を超える値は `E_TIMING_BITS` |
| `data_points: [f, ...]` | アナログ波形データ。各値は `0.0`-`1.0` の振幅で信号行の高さにマッピングされる。`wave` / `bits` とは排他 | 空リスト・非有限値（NaN/Infinity）・`wave`/`bits` との併用は `E_TIMING_DATA_POINTS` |
| `interpolation: linear \| spline` | `data_points` の補間モード。`linear`（折れ線）または `spline`（滑らかな曲線） | `data_points` なしでの指定、未知のキーワードは `E_TIMING_INTERPOLATION` |

例: `data_points: [0.0, 0.3, 0.7, 1.0, 0.8, 0.5, 0.2, 0.0] interpolation: spline` はスプライン補間のアナログ波形を描画します。

例: `bits [0xA5]` は `10100101`、`bits [0xA5] width: 16` は `0000000010100101` に展開されます。複数の値を並べると連結されます。`bits` の展開長がチャート内の他の信号と異なる場合は `W_TIMING_LENGTH`（警告）です。

### 信号グループ

信号はタイトル付きでグループ化できます。グループラベルはヘッダ行として描画されます。

```
signals {
    ["入力"] {
        CLK:  wave "pPpPpP" label: "CLK"
        DIN:  wave "0.1..0" label: "DIN"
    }
    ["出力"] {
        DOUT: wave "z.=..z" data: ["Q"] label: "DOUT"
    }
}
```

## edges（時間制約アノテーション）

`edges {}` は 2 つの信号間の時間制約を描画します。スロット番号は 0 始まりです。

```
edges {
    SIG_A -> SIG_B   at: 2  label: "t_prop"
    CLK -> DATA      at: 1  label: "t_su = 5ns"  style: dimension
    OUT -> OUT       at: 3  label: "t_r = 10ns"  style: rise_time
    CLK -> DATA      at: 2  label: "t_hold"  anchor: edge
    SIG_A ~> SIG_B   from: 1  to: 3  label: "t_w"
    CLK <-> DATA     at: 2  label: "t_sym"
}
```

矢印トークンでデフォルトのスタイルが決まります: `->` は矢印、`~>` は波線矢印、`<->` は双方向矢印。`style:` で上書きできます。

| `style:` | 描画 | 用途 |
|---|---|---|
| `arrow` | 直線矢印 | 因果関係・伝播遅延 |
| `wave` | 波線矢印 | 期間・周期 |
| `bidirect` | 双方向矢印 | 対称な時間関係 |
| `dimension` | 寸法線（水平バー + 垂直ティック + 中央ラベル） | setup / hold / propagation |
| `rise_time` | 立ち上がり時間マーカー（10%-90%） | `t_r` |
| `fall_time` | 立ち下がり時間マーカー | `t_f` |

| キー | 意味 |
|---|---|
| `at: N` | 両信号に共通のスロット |
| `from: N` / `to: N` | 始点信号・終点信号で別々のスロット |
| `label: "..."` | アノテーションに描くテキスト |
| `anchor: edge`（デフォルト） | 遷移の 50% ポイントにスナップ |
| `anchor: slot` | スロット境界に配置 |
| `offset: N` | 寸法線を段積みにする |
| `font_size: f` | ラベルのフォントサイズ（mm 単位）。省略時はレンダラがスタイル依存のデフォルトを使用 |

edges の診断:

- `E_TIMING_EDGE` - 端点がチャートの signals に存在しない、未知の `style:` / `anchor:` キーワード、または `rise_time` / `fall_time` マーカーの `from` 信号が指定スロットに遷移を持たない（または逆向きの遷移である）。
- `E_TIMING_SLOT` - `at:` が短い方の wave 長以上、または `from:` / `to:` が対応する信号の wave 長以上。
- `E_TIMING_ANCHOR` - 明示した `anchor: edge` のスロットに遷移がない。

## ranges（範囲ブラケット）

`ranges {}` は時間範囲を示すブラケット・ブレース・ラインを描画します。
各エントリは 1 行のキー値ペアです。スロット番号は 0 始まりです。
`signal:` で特定の信号行にブラケットを配置すると、信号間のスペースが自動で拡張されます。

| キー | 意味 |
|---|---|
| `from: N` | 開始スロット（必須） |
| `to: N` | 終了スロット（必須、`from > to` で `E_TIMING_RANGE`） |
| `label: "..."` | アノテーションテキスト |
| `position:` | `above`、`below`（デフォルト）、`left`、`right`。left/right は縦方向ブラケットで、`from`/`to` は信号インデックス（0 始まり表示順） |
| `style:` | `bracket`（デフォルト、内向きティック）、`brace`（滑らかなベジェ曲線 `{}`）、`line`（ティックなし直線） |
| `offset: N` | 段違い配置のティア（0 始まり） |
| `signal: "ID"` | 特定の信号行にブラケットを配置。チャート枠と行間は自動拡張される |

```aelm
ranges {
    from: 0 to: 4 label: "Setup" position: above signal: "CLK" style: brace
    from: 2 to: 7 label: "Valid Data" position: below signal: "DATA" style: bracket
    from: 0 to: 9 label: "Full Cycle" position: below style: bracket
    from: 0 to: 2 label: "Signals" position: left style: bracket
}
```

## cursors（カーソル）

`cursors {}` は指定したタイムスロットに垂直カーソルラインを描画します。サンプリングポイントやイベントの時刻を明示するのに使います。

```aelm
cursors {
    c1: 2 label: "Sample 1"
    c2: 5 label: "Sample 2"
    c3: 1 height: signals from: clk to: data
    c4: 3.5
}
```

各エントリは `<id>: <slot>` で宣言します。`slot` は小数も可（スロット間の位置指定）。

| キー | 意味 |
|---|---|
| `<id>: <slot>` | カーソル ID とスロット位置（必須）。ID はチャート内で一意（`E_TIMING_ID`） |
| `label: "..."` | カーソルに添えるテキスト |
| `height: full` | 全信号エリアをカバー（デフォルト） |
| `height: signals from: <sig> to: <sig>` | 指定した 2 信号間のみカバー |
| `height: absolute y0: <f> y1: <f>` | チャート原点からの絶対 Y 座標（グリッドセル単位） |

不正な `height:` キーワード、存在しない信号、スロット範囲外は `E_TIMING_CURSOR` です。

## markers（マーカー）

`markers {}` は波形上の特定位置にテキストアノテーションを配置します。データシートのサンプルポイントラベルなどに使います。

```aelm
markers {
    input 0 "Sample n" anchor: above
    input 6 "Sample n + 6" anchor: above
    data 12 "Sample n data" anchor: below
}
```

各エントリは `<signal> <slot> "<text>"` で宣言します。`slot` は小数も可。

| キー | 意味 |
|---|---|
| `<signal> <slot> "<text>"` | 対象信号、スロット位置、表示テキスト（すべて必須） |
| `anchor:` | ラベルの配置位置。`above`（デフォルト）、`below`、`left`、`right` |
| `offset: f` | デフォルトのアンカー位置からのオフセット（mm 単位） |

存在しない信号、未知の `anchor:` キーワードは `E_TIMING_MARKER` です。

## comments（チャート内コメント）

`comments {}` はチャート内の任意位置にテキストと矢印引き出し線を配置します。パワーアップシーケンスの注釈や回路動作の説明に使います。

```aelm
comments {
    text: "Start of Clock" at: (8, -1)
    text: "Device Ready" at: (20, 5) arrow: CS 2
    text: "Data Valid" at: (20, 2) arrow: DATA 4 style: elbow
}
```

### 位置指定

`at:` はコメントテキストの配置位置です。2 つの形式があります:

- **絶対座標** `at: (x, y)` — チャート原点からのグリッドセル座標。負の y 値はチャート上方。
- **信号・スロット** `at: <signal> <slot>` — 指定した信号行のスロット位置に配置。

### 属性

| キー | 意味 |
|---|---|
| `text: "..."` | 表示テキスト（必須） |
| `at: (x, y)` | チャート原点からの絶対座標（グリッドセル単位） |
| `at: <signal> <slot>` | 信号行のスロット位置 |
| `arrow: <signal> <slot>` | 指定した信号・スロットへの引き出し線（矢印付き） |
| `style: straight` | 直線の引き出し線（デフォルト） |
| `style: elbow` | 直角ルーティングの引き出し線 |

存在しない信号、`at:` の欠落、未知の `style:` キーワードは `E_TIMING_COMMENT` です。

## config

```
config {
    hscale: 2
    head_text: "SPI Mode 0"
    foot_text: "f_SCK = 10 MHz"
    grid: true
    frame: true
    separator: true
    slot_labels: true
}
```

| キー | 型 | デフォルト | 意味 |
|---|---|---|---|
| `hscale` | 正の数 | `1` | 水平スケール倍率 |
| `head_text` | 文字列 | なし | チャート上部のヘッダテキスト |
| `foot_text` | 文字列 | なし | チャート下部のフッタテキスト |
| `grid` | bool | `false` | スロット境界の縦破線 |
| `frame` | bool | `false` | 全体を囲む角丸フレーム |
| `separator` | bool | `false` | 信号間の水平区切り線 |
| `slot_labels` | bool | `false` | 時間軸上のスロット番号 |
| `skin` | 文字列 | なし | 受理・保持されるがスタイルシートのスキン用に予約されており、現時点で描画への影響はない |

未知のキー、型の不一致、正でない `hscale` は `E_TIMING_CONFIG` です。

## protocol ブロック

波形を手書きする代わりに、`protocol <name> {}` ブロックへ送信データを書くと、オシロスコープで観測される波形が自動生成されます。対応プロトコルは `spi` / `i2c` / `uart` で、それ以外は `E_TIMING_PROTO` です。protocol と `signals {}` は共存でき、自動生成された信号が先に、手書きの信号が後に並びます。生成される ID（`CS`、`SCK` など）が手書きの信号と衝突してはいけません（`E_TIMING_ID`）。生成された行も手書きの信号と同じ検証を通ります。

### SPI

```
protocol spi {
    mode: 0
    bits: 8
    cs_active: low
    clk_idle: 2
    frames {
        { mosi: [0xA0]  miso: [0xFF]  label: "CMD" }
        { mosi: [0x55]  miso: [0x42]  label: "DATA" }
    }
}
```

`CS`、`SCK`、`MOSI`、`MISO` を生成します。ワードは MSB first で展開されます。

| キー | 値 | デフォルト |
|---|---|---|
| `mode` | `0`-`3`（CPOL/CPHA） | `0` |
| `bits` | ワード幅 `1`-`32` | `8` |
| `cs_active` | `low` / `high` | `low` |
| `clk_idle` | フレームの前・間・後のアイドルスロット数（SCK アイドル・CS 非アクティブ）、`1`-`64` | `1` |

フレームのキーは `mosi: [...]`、`miso: [...]`、`label: "..."` です。`label` はチップセレクト期間にかかる寸法線のラベルになります。

### I2C

```
protocol i2c {
    speed: standard
    address_bits: 7
    frames {
        { type: start }
        { type: address  addr: 0x50  rw: write }
        { type: data     bytes: [0x41, 0x42, 0x43] }
        { type: stop }
    }
}
```

`SCL` と `SDA` を生成します（START → アドレス MSB first + R/W → ACK → データ → ACK → STOP）。トランザクション中の `start` フレームは繰り返し START になります。

| キー | 値 | デフォルト |
|---|---|---|
| `speed` | `standard` / `fast` / `fast_plus`（エッジの傾きを決める） | `standard` |
| `address_bits` | `7` / `10` | `7` |

フレーム種別: `start`、`stop`、`address`（`addr:`、`rw: write|read`、任意で `ack: ack|nack`）、`data`（`bytes: [...]`、任意で `ack: ack|nack`）。

### UART

```
protocol uart {
    baud: 9600
    data_bits: 8
    parity: none
    stop_bits: 1
    frames {
        { tx: [0x48, 0x65, 0x6C] }
    }
}
```

`TX` を生成します。各ワードは スタートビット → データ LSB first → （パリティ）→ ストップビット の順です。

| キー | 値 | デフォルト |
|---|---|---|
| `baud` | 正の整数 | `9600` |
| `data_bits` | `5`-`9` | `8` |
| `parity` | `none` / `even` / `odd` | `none` |
| `stop_bits` | `1` / `2` | `1` |

### protocol の診断

| コード | 意味 |
|---|---|
| `E_TIMING_PROTO` | 未対応のプロトコル名 |
| `E_TIMING_PROTO_MODE` | SPI `mode` が `0`-`3` の整数でない |
| `E_TIMING_PROTO_ADDR` | I2C `addr` が設定したアドレス幅に収まらない |
| `E_TIMING_PROTO_FRAME` | 不正なフレーム: `frames {}` の欠落・空、未知のフレームキー、型の不一致、範囲外の値、`type` / `rw` / `addr` / `bytes` / `tx` の欠落、エンコードできないフレーム列 |
| `E_TIMING_PROTO_CONFIG` | 未知・重複・範囲外のプロトコル属性、不正なキーワード値、または `frames {}` が複数ある |

エラーが 1 つでもある protocol ブロックは信号を生成しません。

## エラーコード一覧

| コード | 重大度 | 意味 |
|---|---|---|
| `E_TIMING_ID` | error | チャート ID または信号 ID の重複 |
| `E_TIMING_PLACE` | error | ピン相対 `place:` が存在しないインスタンス・ピン、またはユニット展開済みインスタンスを指す |
| `E_TIMING_SIZE` | error | `size:` の幅・高さが正の数でない |
| `E_TIMING_WAVE` | error | 空の wave、または wave 文字表にない文字 |
| `E_TIMING_DATA` | error | `data:` の件数が `=` スロット数と不一致 |
| `E_TIMING_BITS` | error | `bits` と `wave` の併用、空の `bits`、不正な `width:`、`width:` を超える値 |
| `E_TIMING_RISE` | error | `rise:` / `fall:` が `0.01`-`0.49` の範囲外 |
| `E_TIMING_PHASE` | error | `phase:` が `0.0`-`1.0` の範囲外 |
| `E_TIMING_ACTIVE` | error | `active:` が `low` 以外 |
| `E_TIMING_ORDER` | error | `order:` が `msb_first` / `lsb_first` 以外 |
| `E_TIMING_EDGE` | error | 未知の edge 信号、未知の `style:` / `anchor:`、対応する遷移のない `rise_time` / `fall_time` マーカー |
| `E_TIMING_SLOT` | error | edge のスロット番号が wave 長を超過 |
| `E_TIMING_ANCHOR` | error | `anchor: edge` のスロットに遷移がない |
| `E_TIMING_RANGE` | error | 不正な range: `from > to`、必須キーの欠落 |
| `E_TIMING_CURSOR` | error | 不正なカーソル: 未知の `height:` キーワード、存在しない信号、範囲外のスロット |
| `E_TIMING_MARKER` | error | 不正なマーカー: 存在しない信号、未知の `anchor:` キーワード |
| `E_TIMING_COMMENT` | error | 不正なコメント: 存在しない信号、`at:` の欠落、未知の `style:` キーワード |
| `E_TIMING_DATA_POINTS` | error | 不正な `data_points`: 空リスト、非有限値（NaN/Infinity）、`wave` / `bits` との併用 |
| `E_TIMING_INTERPOLATION` | error | 不正な `interpolation`: `data_points` なしでの指定、未知のキーワード |
| `E_TIMING_CONFIG` | error | 未知の `config` キー、型の不一致、正でない `hscale` |
| `E_TIMING_PROTO` | error | 未対応のプロトコル名 |
| `E_TIMING_PROTO_MODE` | error | 不正な SPI mode |
| `E_TIMING_PROTO_ADDR` | error | I2C アドレスが範囲外 |
| `E_TIMING_PROTO_FRAME` | error | 不正な protocol フレーム |
| `E_TIMING_PROTO_CONFIG` | error | 不正な protocol 属性、または `frames {}` の重複 |
| `E_TIMING_SYNTAX` | error | timing ブロック内容の構文不正（数値として解釈できないなど） |
| `W_TIMING_LENGTH` | warning | `bits` の展開長が他の信号と異なる |
| `W_TIMING_EMPTY` | warning | チャートに信号も `protocol` ブロックもない（protocol のみのチャートは警告されない） |
