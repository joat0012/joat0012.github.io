# joat0012.github.io

joat0012 が個人開発して Google Play で公開しているアプリの紹介ページです。

https://joat0012.github.io/

## 掲載アプリ

| アプリ | 内容 |
| --- | --- |
| [Najimi](https://play.google.com/store/apps/details?id=io.github.joat0012.najimi) | 行きつけの店ランキング・グルメ記録 |
| [Rove](https://play.google.com/store/apps/details?id=io.github.joat0012.rove) | バイク走行ログ |
| [Qino](https://play.google.com/store/apps/details?id=io.github.joat0012.qino) | QR コードリーダー |
| [TUNE STATION](https://play.google.com/store/apps/details?id=io.github.joat0012.tunestation) | ギター／ベースチューナー |
| [Yomino](https://play.google.com/store/apps/details?id=io.github.joat0012.docfold) | PDF リーダー・PDF 編集 |
| [Spirit Level](https://play.google.com/store/apps/details?id=io.github.joat0012.spiritlevel) | 水準器 |

## 構成

- `index.html` — ページ本体（CSS を含む 1 ファイル。ビルド不要）
- `assets/` — アプリアイコン（192×192 PNG）
- `app-ads.txt` — AdMob の認証用。削除しないこと

各アプリのプライバシーポリシーは別リポジトリ [joat0012/privacy-policy](https://github.com/joat0012/privacy-policy) で公開しています（`/privacy-policy/<アプリ名>/`）。

## アプリを追加するとき

1. アイコンを 192×192 の PNG にして `assets/` に置く
2. `index.html` の `<ul class="apps">` に、既存の `<li class="app">` をコピーして追加する
3. main にプッシュすると GitHub Pages に反映される
