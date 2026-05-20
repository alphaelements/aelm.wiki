# DSL — `calcs {}` ブロック

インタラクティブ計算ブロック。編集可能な変数ボックス (`var`) と
LaTeX 組版で表示される計算式結果 (`formula`) を配置し、WebView で
値を編集すると即座に再評価されます。

## クイック例

```
calcs {
    R: var 10k type: Ohm  place: (-2, -5) label_pos: below
    C: var 100n type: Farad place: (8, -5) label_pos: left

    fc: formula "1 / (2 * pi * R * C)"
        display: "$f_c = {fc}$ Hz"
        place: (18, -5)
}
```

## 変数 (`var`)

```
ID: var DEFAULT_VALUE [type: TYPE] [label_pos: POS] [place: COORD] [visible: BOOL] [lock: LEVEL] [style { ... }]
```

| プロパティ | 必須 | 説明 |
|---|---|---|
| `DEFAULT_VALUE` | 必須 | SI プレフィクス表記 (`1k`, `100n`, `4.7M`, `3.3`) |
| `type:` | 任意 | `Ohm \| Farad \| Henry \| Hertz \| Volt \| Ampere \| Watt \| Float` — 省略時は無単位 |
| `label_pos:` | 任意 | `above \| below \| left \| right` — 変数名ラベルの位置。省略時は `above` |
| `place:` | 任意 | 絶対座標 / ピン相対座標 |
| `visible:` | 任意 | 省略時 `true` |
| `lock:` | 任意 | `none \| position \| full` |
| `style { ... }` | 任意 | インラインスタイル |

### `label_pos:`

入力ボックスに対する変数名ラベル（および単位表記 `R [Ω]` のような部分）
の表示位置を制御します。

- `above`（既定）: ボックスの上に中央揃え
- `below`: ボックスの下に中央揃え
- `left`: ボックスの左に右揃え
- `right`: ボックスの右に左揃え

スタイルシートの `calc_var` 擬似要素経由でも同じプロパティが指定可能。
インラインの `label_pos:` が指定された場合はそちらが優先され、両方未指定
なら `above` になります。

## 計算式 (`formula`)

```
ID: formula "EXPR" [display: "TEMPLATE"] [place: COORD] [visible: BOOL] [lock: LEVEL] [style { ... }]
```

- `EXPR` は変数 (`R`)、他の計算式 (`fc`)、インスタンスパラメータ
  (`R1.resistance`) を参照可。組み込み関数: `sin`, `cos`, `tan`, `exp`,
  `log` (10 底), `ln`, `sqrt`, `abs`, `pow(a,b)`, `atan2(y,x)`,
  `max(a,b)`, `min(a,b)`、定数 `pi`, `e`。
- `display:` で `{ID}` 補間スロットを含む LaTeX テンプレートを指定可能。
  未指定なら `"ID = {ID}"` がデフォルト。
- `place:` は実質必須（formula の自動配置はフォールバックで重なる可能性あり）。

## calc → plot 連携

`plots {}` 内のトレース式から calc 識別子を直接参照できます。詳細は
[DSL — プロット](ja-DSL-Plot.md) の「calc 駆動トレース」を参照。

## インラインスタイル

```
calcs {
    R: var 10k type: Ohm style {
        font_size: 1.8;
        fill: "#222";
        background: "transparent";
        text_align: "left";
        label_pos: "below";
    }
}
```

サポートキー: `font_size`, `fill`, `background`, `text_align`,
`label_pos`。すべて任意で、未指定キーはスタイルシートの
`calc_var { ... }` セレクタを経由してエンジン既定値にフォールバックします。
