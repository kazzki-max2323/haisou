# haisou

新潟市8区のEC事業者リスト（710件）を載せている静的ページ。

公開URL: https://kazzki-max2323.github.io/haisou/niigata-shops.html
（https://kazzki-max2323.github.io/haisou/ を開いても同じページに移動する）

- `niigata-shops.html` — リスト本体。住所（番地まで）・ショップ／会社・ジャンル・出店先・電話・配送会社・クール便を載せ、区・配送会社・出店先・ジャンル・キーワードで絞り込める。配送会社のグラフは絞り込みに合わせて変わる。データもページの中に入っていて、このファイル1つで動く
- `index.html` — `niigata-shops.html` へ移動するだけのページ
- `niigata-chokuso.html` — 新潟直送計画のまとめ（ヤマトとの連携・出店の費用・営業のポイント）
- `netlify.toml` — Netlify（人に渡す用のURL）の設定。リストのページ2枚だけを公開する
- `HANDOFF.md` — 作業の引き継ぎメモ
- `work/` — データを作り直すためのスクリプトと元データ

検索サイトに載らないよう noindex を入れている。
