# kessan-navi-status

TASQ＋決算ナビ（https://kessan-navi.com）の「運営からのお知らせ」の切り替え用ファイルです。

- サイトの全ページとアプリは `status.json` を読み、`"notice": true` のときだけページの先頭にお知らせを表示します。
- 書式：`{"notice": false, "since": "YYYY-MM-DD", "message": ""}`
  - `since`：運営者の最終操作日（お知らせの文中に表示）
  - `message`：空なら既定の文言を表示
- 運営者が長期間操作できない状態になったとき、週次の自動チェックがこのファイルを書き換えます。
- 利用者のデータはここには送られません。
