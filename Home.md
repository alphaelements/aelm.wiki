# AELM -- Agent-native Electronic Layout Markup

<div align="center">

<img src="images/aelm-logo-text.svg" alt="AELM Logo" width="240">

**Design circuits with code, not clicks.**

コードで回路を設計しよう。

</div>

---

AELM (**A**gent-native **E**lectronic **L**ayout **M**arkup) is a text-based electronic circuit CAD tool that runs as a VSCode extension powered by Rust and WebAssembly. Define circuits using a dedicated DSL, render schematics automatically, and manage your designs with version control.

AELM（**A**gent-native **E**lectronic **L**ayout **M**arkup）は、RustとWebAssemblyで構築されたVSCode拡張機能として動作する、テキストベースの電子回路CADツールです。専用DSLで回路を定義し、回路図を自動レンダリングし、バージョン管理でデザインを管理できます。

---

## Quick Start / クイックスタート

- **English**: [Getting Started](en-Getting-Started)
- **日本語**: [はじめに](ja-Getting-Started)

---

## Documentation / ドキュメント

### 1. DSL & Style Reference / DSL・スタイルリファレンス

Define parts, modules, connections, and visual styles using AELM's domain-specific language.

DSLを使って部品、モジュール、接続、ビジュアルスタイルを定義します。

| English | 日本語 |
|---------|--------|
| [DSL Overview](en-DSL-Overview) | [DSL概要](ja-DSL-Overview) |
| [Part Definition](en-DSL-Part-Definition) | [部品定義](ja-DSL-Part-Definition) |
| [Module Definition](en-DSL-Module-Definition) | [モジュール定義](ja-DSL-Module-Definition) |
| [Connections](en-DSL-Connections) | [接続](ja-DSL-Connections) |
| [Block & Flow Diagrams](en-DSL-Block-Diagram) | [ブロック図・フロー図](ja-DSL-Block-Diagram) |
| [Port Bundles](en-DSL-Port-Bundle) | [ポートバンドル](ja-DSL-Port-Bundle) |
| [Placement Hints](en-DSL-Placement-Hints) | [配置ヒント](ja-DSL-Placement-Hints) |
| [Expressions & Values](en-DSL-Expressions-Values) | [式と値](ja-DSL-Expressions-Values) |
| [Project Config](en-DSL-Project-Config) | [プロジェクト設定](ja-DSL-Project-Config) |
| [Notes (annotations)](en-DSL-Notes) | [ノート（注釈）](ja-DSL-Notes) |
| [Field Display](en-DSL-Fields) | [フィールド表示](ja-DSL-Fields) |
| [Style System](en-Style-Reference) | [スタイルシステム](ja-Style-Reference) |
| [Parts Catalog](en-Stdlib-Parts) | [部品カタログ](ja-Stdlib-Parts) |
| [Symbol Templates](en-Stdlib-Symbols) | [シンボルテンプレート](ja-Stdlib-Symbols) |
| [DRC Rules](en-DRC-Rules) | [DRCルール](ja-DRC-Rules) |

### 2. Editor Reference / エディタリファレンス

Use AELM inside VSCode with live preview, wiring tools, and language server features.

VSCode内でライブプレビュー、配線ツール、言語サーバー機能を利用できます。

| English | 日本語 |
|---------|--------|
| [Editor Overview](en-Editor-Overview) | [エディタ概要](ja-Editor-Overview) |
| [Viewport](en-Editor-Viewport) | [ビューポート](ja-Editor-Viewport) |
| [Components](en-Editor-Components) | [コンポーネント](ja-Editor-Components) |
| [Wiring](en-Editor-Wiring) | [配線](ja-Editor-Wiring) |
| [Commands](en-Editor-Commands) | [コマンド](ja-Editor-Commands) |
| [LSP Features](en-Editor-LSP) | [LSP機能](ja-Editor-LSP) |
| [Breadcrumb Navigation](en-Editor-Breadcrumb) | [パンくずナビ](ja-Editor-Breadcrumb) |
| [Markdown Preview](en-Editor-Markdown-Preview) | [Markdownプレビュー](ja-Editor-Markdown-Preview) |

### 3. CLI Reference / CLIリファレンス

Build, check, and transform circuits from the command line.

コマンドラインから回路のビルド、チェック、変換を行います。

| English | 日本語 |
|---------|--------|
| [CLI Commands](en-CLI-Reference) | [CLIコマンド](ja-CLI-Reference) |
| [Apply Commands](en-CLI-Apply-Commands) | [Applyコマンド](ja-CLI-Apply-Commands) |

### Guides / ガイド

| English | 日本語 |
|---------|--------|
| [Circuit Patterns](en-Circuit-Patterns) | [回路パターン](ja-Circuit-Patterns) |
| [Common Mistakes](en-Common-Mistakes) | [よくある間違い](ja-Common-Mistakes) |

### Releases / リリース

Aelm ships as a coordinated toolchain — VSCode extension, `aelm` CLI,
and the `@alphaelements/aelm-renderer` npm package share one version.

ツールチェーン（VSCode 拡張・CLI・renderer npm）は一つに揃った
バージョンで配布されます。

| English | 日本語 |
|---------|--------|
| [Compatibility Matrix](en-Compatibility) | [互換性マトリクス](ja-Compatibility) |
| [Feature Versions](en-Feature-Versions) | [機能バージョン](ja-Feature-Versions) |
