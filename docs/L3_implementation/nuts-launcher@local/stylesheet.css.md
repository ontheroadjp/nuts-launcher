# L3 Per-file: nuts-launcher@local/stylesheet.css

## 目的・役割

ランチャー UI のフラットなライト／ダーク表示を定義する。設定に応じて root に付くテーマクラスで色を切り替える。

## クラス一覧

| クラス | 対象要素 | 役割 |
|--------|---------|------|
| `.nuts-launcher-box` | メインコンテナ (`St.BoxLayout`) | 背景・角丸・幅・ボーダー |
| `.nuts-launcher-entry` | 検索入力欄 (`St.Entry`) | テキスト入力欄のスタイル |
| `.nuts-launcher-entry:focus` | フォーカス時の入力欄 | テーマ由来のフォーカス影を抑止 |
| `.nuts-launcher-dark` / `.nuts-launcher-light` | メインコンテナ | 背景、文字、選択行などのテーマ別スタイル |
| `.nuts-launcher-results` | 結果コンテナ (`St.BoxLayout`) | 結果リストの外枠 |
| `.nuts-launcher-row` | 各アプリ行 (`St.BoxLayout`) | 行のパディング・角丸 |
| `.nuts-launcher-row:selected` | 選択中の行 | 背景色でハイライト。`add_style_pseudo_class('selected')` で付与される |
| `.nuts-launcher-icon` | アプリ・システムアクションアイコン (`St.Icon`) | アイコンサイズ 24px、symbolic アイコン色: white |
| `.nuts-launcher-label` | アプリ名 (`St.Label`) | テキストサイズ・色 |

## 設計ポリシー

- 設定 UI はなく、設定ファイルでテーマを選択する。
- Yaru の `!important` 付きフォーカス影を打ち消すため、入力欄の影にも `!important` を指定する。

根拠コード: `nuts-launcher@local/stylesheet.css`

## 変更履歴（git log より自動生成）

- be1920b feat(#61): add flat light and dark launcher themes
- f2d2058 style(#5): set icon color to white for system action visibility
- fd357fc feat(#1): implement nuts-launcher@local GNOME Shell extension
