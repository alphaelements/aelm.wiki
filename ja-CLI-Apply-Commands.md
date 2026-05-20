# CLI Apply コマンド

> **[English version / 英語版](en-CLI-Apply-Commands.md)**

## 概要

Apply コマンドは `.aelm` ファイルをプログラム的に変更します。主にエディタのリバースシンクエンジンが内部的に使用するデバッグツールですが、スクリプトや自動化にも活用できます（これらのコマンドは `.astyle` を変更しません）。

デフォルトでは、すべての apply コマンドはファイルをインプレースで変更します。バージョン管理と併用してください。

### プレビューと構造化出力 (`--dry-run` / `--json`)

すべての apply コマンドは、非破壊かつ機械可読な利用のための 2 つのグローバルフラグを受け付けます 。

| フラグ | 効果 |
|--------|------|
| `--dry-run` | 変更後のソースを **標準出力** に書き出し、ファイルは変更しない。編集をコミットする前のプレビューに最適。 |
| `--json` | `{ success, data, diagnostics }` エンベロープを標準出力に出力する（ファイルは **書き換えない**）。`data.source` は変更後の完全なソース、`data.changes` は `{ line, old, new }` の行単位差分配列。 |

```jsonc
// aelm apply-move circuit.aelm R1 12.7 20.32 --json
{
  "success": true,
  "data": {
    "source": "...変更後の .aelm ソース全体...",
    "changes": [
      { "line": 3, "old": "        R1: Resistor", "new": "        R1: Resistor place: (5, 8)" }
    ]
  },
  "diagnostics": []
}
```

いずれのフラグも無い場合、従来のインプレース書き込み動作は変わりません。

## コマンド

### `apply-move`

コンポーネントを新しい位置に移動します。

```bash
aelm apply-move input.aelm instance_name x y
```

| 引数 | 説明 |
|------|------|
| `input.aelm` | 入力 `.aelm` ファイル（必須） |
| `instance_name` | コンポーネントインスタンス名（例: `R1`） |
| `x` | X 座標（mm 単位、2.54mm グリッドに自動スナップ） |
| `y` | Y 座標（mm 単位、2.54mm グリッドに自動スナップ） |

`.aelm` ファイルの `place:` インラインヒントを変更します。対象インスタンスに `place:` ヒントが無い場合は新規追加し、既に存在する場合は値を更新します。座標は 2.54mm グリッドに自動的にスナップされます。`.astyle` ファイルは変更されません。

### `apply-lock`

コンポーネントのロックレベルを変更します。

```bash
aelm apply-lock input.aelm instance_name level
```

| 引数 | 説明 |
|------|------|
| `instance_name` | コンポーネントインスタンス名 |
| `level` | ロックレベル（下表参照） |

ロックレベル:

| レベル | 説明 |
|--------|------|
| `unlocked` | 完全に編集可能 |
| `group_locked` | グループ解除不可 |
| `layout_locked` | 位置がロック |
| `route_locked` | 位置と配線がロック |
| `full_locked` | 完全ロック（変更不可） |

`.aelm` ファイルの `lock:` インラインヒントを変更します。`unlocked` を指定した場合は、冗長な注釈を残さないようヒントを削除します。`.astyle` ファイルは変更されません。

### `apply-rotate`

コンポーネントを回転します。

```bash
aelm apply-rotate input.aelm instance_name degrees
```

| 引数 | 説明 |
|------|------|
| `instance_name` | コンポーネントインスタンス名 |
| `degrees` | 回転角度: `0`, `90`, `180`, `270` |

`.aelm` ファイルの `rot:` ヒントを変更します。

### `apply-mirror`

コンポーネントをミラーリングします。

```bash
aelm apply-mirror input.aelm instance_name axis
```

| 引数 | 説明 |
|------|------|
| `instance_name` | コンポーネントインスタンス名 |
| `axis` | ミラー軸: `horizontal`（水平）または `vertical`（垂直） |

`.aelm` ファイルの `mirror:` ヒントを変更します。

### `apply-wire-reconnect`

ワイヤーの接続先ピンを変更します。

```bash
aelm apply-wire-reconnect input.aelm old_pin new_pin
```

| 引数 | 説明 |
|------|------|
| `old_pin` | 現在のピン参照（`instance.pin` 形式、例: `R1.p1`） |
| `new_pin` | 新しいピン参照（`instance.pin` 形式、例: `R1.p2`） |

connections ブロック内の `old_pin` 参照を `new_pin` に置換します。

### `apply-add-connection`

新しいワイヤー接続を追加します。

```bash
aelm apply-add-connection input.aelm from_pin to_pin
```

| 引数 | 説明 |
|------|------|
| `from_pin` | 接続元ピン（`instance.pin` 形式、例: `R1.p2`） |
| `to_pin` | 接続先ピン（`instance.pin` 形式、例: `Q1.b`） |

重複（逆方向を含む）は拒否されます。`connections` ブロックが存在しない場合は自動的に作成します。

### `apply-update-waypoints`

接続の配線ウェイポイントを更新します。

```bash
aelm apply-update-waypoints input.aelm from_pin to_pin "waypoints"
```

| 引数 | 説明 |
|------|------|
| `from_pin` | 接続元ピン（`instance.pin` 形式） |
| `to_pin` | 接続先ピン（`instance.pin` 形式） |
| `waypoints` | ウェイポイント座標（`(x,y),(x2,y2)` 形式）、またはクリアする場合は空文字列 `""` |

### `apply-delete-connection`

ワイヤー接続を削除します。

```bash
aelm apply-delete-connection input.aelm from_pin to_pin
```

| 引数 | 説明 |
|------|------|
| `from_pin` | 接続元ピン（`instance.pin` 形式） |
| `to_pin` | 接続先ピン（`instance.pin` 形式） |

### `apply-toggle-note-visibility`

ブロック形式ノートの `visible:` ヒントを切り替えます。`visible: false` のノートも「ここにメモがある」ことを示すメモアイコンが描画されるため、キャンバスで非表示メモを選択して再表示する操作にそのまま使えます。

```bash
aelm apply-toggle-note-visibility input.aelm note_id true|false
```

| 引数 | 説明 |
|------|------|
| `note_id` | `<id>: note "..."` の `<id>` (ブロック形式のみ対応) |
| `visible` | `true` (`visible: false` を取り除く) または `false` (`visible: false` を書き込む) |

## 使用例

```bash
# R1 をグリッド位置 (5, 8) に移動 — mm 単位で入力
aelm apply-move circuit.aelm R1 12.7 20.32

# Q1 を 90 度回転
aelm apply-rotate circuit.aelm Q1 90

# U1 を水平方向にミラー
aelm apply-mirror circuit.aelm U1 horizontal

# C1 の位置をロック
aelm apply-lock circuit.aelm C1 layout_locked

# R1.p2 から Q1.b への接続を追加
aelm apply-add-connection circuit.aelm R1.p2 Q1.b

# ワイヤーを R1.p1 から R2.p1 に再接続
aelm apply-wire-reconnect circuit.aelm R1.p1 R2.p1

# 接続にウェイポイントを設定
aelm apply-update-waypoints circuit.aelm R1.p2 Q1.b "(25.4,12.7),(25.4,20.32)"

# ウェイポイントをクリア
aelm apply-update-waypoints circuit.aelm R1.p2 Q1.b ""

# 接続を削除
aelm apply-delete-connection circuit.aelm R1.p2 Q1.b

# ファイルを書き換えずに移動をプレビュー（変更後ソースを標準出力へ）
aelm apply-move circuit.aelm R1 12.7 20.32 --dry-run

# 編集結果を構造化ソース＋行単位差分として取得
aelm apply-move circuit.aelm R1 12.7 20.32 --json
```

## 注意事項

- デフォルトでは、すべての apply コマンドはファイルを**インプレース**で変更します。非破壊のプレビューには `--dry-run` または `--json` を使ってください。常にバージョン管理を使用して変更を追跡してください。
- これらのコマンドは主にリバースシンクエンジンのデバッグとテスト用です。
- 座標はミリメートル単位で、2.54mm グリッドに自動的にスナップされます。
- ピン参照は `instance.pin` 形式を使用します（例: `R1.p1`, `Q1.b`, `U1.vcc`）。

## 関連ページ

- [CLI リファレンス](CLI-Reference.md) — コア CLI コマンド（エクスポート、チェック、フォーマット）
- [DSL 接続](DSL-Connections.md) — `.aelm` ファイルの接続構文
- [DSL 配置ヒント](DSL-Placement-Hints.md) — 配置ヒント構文（`rot:`, `mirror:`）
