# L3 Per-file: nuts-launcher@local/config.js

## 目的・役割

ランチャーの永続設定を読み書きし、検証済みの設定値を提供する。設定ファイルの場所は GLib のユーザー設定ディレクトリにある `nuts-launcher/config.json` で、XDG の設定に従う。根拠コード: `nuts-launcher@local/config.js:13-18`。

## 動作と設計

生成時に設定を読み込み、ファイルが存在しなければ既定値を作成する。読み込み・作成の失敗はログに記録し、既定値で動作する。不正な JSON やオブジェクト以外の値は採用しない。根拠コード: `nuts-launcher@local/config.js:20-95`。

`maxResults` は 8〜100 の整数で、既定値は 10。更新時には他の設定項目を保持して保存し、成功後にメモリ上の値を更新する。書き込み失敗は呼び出し元に伝える。根拠コード: `nuts-launcher@local/config.js:3-5`, `nuts-launcher@local/config.js:97-137`。

`general.shortcut` は GNOME アクセラレータ文字列（既定 `<Control><Shift>space`）、`general.switchInputOnLaunch` は FepSwitcher 連携の有無（既定 true）。既存設定には不足項目を追加する。根拠コード: `nuts-launcher@local/config.js:45-68`, `nuts-launcher@local/config.js:112-120`。

`general.theme` は `dark` または `light` を選択する。欠落時は既存設定を保持して `dark` を補い、無効値も `dark` として扱う。根拠コード: `nuts-launcher@local/config.js:7`, `nuts-launcher@local/config.js:65-68`, `nuts-launcher@local/config.js:125-128`。

## 統合と制限

`extension.js` が有効化時に生成し、検索結果の上限として参照する。実行中の設定ファイル変更は自動監視しないため、反映には extension の再有効化が必要。根拠コード: `nuts-launcher@local/extension.js:90-92`, `nuts-launcher@local/extension.js:564-566`。

設定は `general.maxResults` と `customSearch` に分ける。Open URL と既存の Web・Amazon・YouTube・GitHub・Docker Hub 検索について有効化とアイコンを設定でき、検索項目には表示名、検索 URL テンプレート、キーワードを指定できる。既定の YouTube キーワードは `yt`。既存形式の設定は値を保って移行し、不足項目を補う。検索 URL の `{query}` は URL エンコードされた入力に置換される。根拠コード: `nuts-launcher@local/config.js:6-13`, `nuts-launcher@local/config.js:44-95`, `nuts-launcher@local/config.js:103-122`。

`customLinks` は固定 URL のリンク項目（`enabled`、`displayName`、`url`、`keywords`、`icon`）を定義する。既定は `gemini`（`https://gemini.google.com/app?hl=ja`、キーワード `gemini`、アイコン `gemini.svg`）。不足する既定項目と欄は補完し、ユーザー追加の項目は保持する。`links` ゲッターは無効化、HTTP(S) 以外・空白を含む URL、不正な項目を除外し、表示名とキーワードの欠落時はキー名を使う。

既定の `chatgpt` は `https://chatgpt.com/` を開き、キーワード `chatgpt` と `web-browser-symbolic` アイコンを使う。既定の `chatgptDots` は `https://chatgpt.com/dots` を開き、キーワード `dots` と `chatgpt dots`、同じアイコンを使う。根拠コード: `nuts-launcher@local/config.js:17-22`。

## 変更履歴（git log より自動生成）

- b845d31 feat(#71): add default ChatGPT Dots link
- 28b8257 feat(#69): add default ChatGPT link
- ed9059e feat(#67): add configurable link items and a default Gemini link (#68)
- a32d415 feat(#61): add flat light and dark launcher themes (#62)
- f67f578 feat(#57): add GitHub and Docker Hub search (#58)
- 63073b4 feat(#53): manage configurable shortcut in extension (#54)
- f0c6ba4 feat(#47): add persistent configuration foundation (#52)
