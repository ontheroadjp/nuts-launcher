# L3 Per-file: tests/test_launcher.cjs

## 目的・役割

GNOME Shell の依存 API をスタブ化し、extension の検索、起動、設定、ライフサイクルを Node.js のテストランナーで検証する。

## 動作と統合ポイント

実際の `extension.js` と `config.js` を読み込み、VM 内で GNOME API のスタブと組み合わせる。検索モードのテストは Amazon、YouTube、GitHub、Docker Hub の空欄時のトップページ起動、および検索語の URL エンコードを確認する。

計算モードのテストは先頭の `=` による切り替え、他候補の非表示、無効な式、結果と式の表示・コピー、式の先頭の空白、空白付き式と単項符号、専用検索モードとの分離を確認する。根拠コード: `tests/test_launcher.cjs:264-365`。

表示ごとのアプリ一覧の更新、取り外し不可のドライブの表示、操作時の可否確認および開始時・完了時のエラー処理も検証する。

テーマ設定の既定値、無効値、既存設定の保持、およびライト／ダークの root クラス適用を検証する。根拠コード: `tests/test_launcher.cjs:78-94`, `tests/test_launcher.cjs:704-753`。

根拠コード: `tests/test_launcher.cjs:1-54`, `tests/test_launcher.cjs:400-455`

## 注意事項

スタブを用いたテストであり、GNOME Shell 上の UI やブラウザの実際の起動は実機での確認が必要。

`customLinks` の既定値と補完、検証、`gemini`、`chatgpt`、`chatgpt dots`、`dots` の入力での先頭表示とブラウザ起動も検証する。

## 変更履歴（git log より自動生成）

- b845d31 feat(#71): add default ChatGPT Dots link
- 28b8257 feat(#69): add default ChatGPT link
- ed9059e feat(#67): add configurable link items and a default Gemini link (#68)
- ae736a1 feat(#65): improve calculator result formatting (#66)
- 0a7de47 feat(#63): require explicit calculation mode (#64)
- a32d415 feat(#61): add flat light and dark launcher themes (#62)
- 62edb8f fix(#59): refresh apps and harden drive removal (#60)
- d3c5a4c test: cover ctrl enter application launch
- c87ec92 fix: handle ctrl enter for new windows
- f67f578 feat(#57): add GitHub and Docker Hub search (#58)
- 8f5264b feat(#55): open search home pages from modes (#56)
