# OGP画像（images/ogp.png）の作り方

SNSでシェアしたときに表示される画像（1200×630px）の元データです。
ファーストビューと同じ画像・CSSで組んでいるので、ファーストビューのデザインを変えたら作り直してください。

- `ogp.html` … 画像の中身（ファーストビューと同じ部品）
- `ogp.css` … OGP画像用の配置の上書き
- このフォルダは名前が `_` で始まるため、GitHub Pages では公開されません

## 書き出し（ターミナルでこのリポジトリのフォルダから実行）

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu --hide-scrollbars --window-size=1440,756 --force-device-scale-factor=0.8333333 --virtual-time-budget=10000 --screenshot="$PWD/images/ogp.png" "file://$PWD/_ogp/ogp.html"
```

CSS上 1440×756 の画面を 0.8333倍で撮るので、ちょうど 1200×630px になります
（1440px幅で組むことで、ファーストビューはPCレイアウトのまま描かれます）。

画像を差し替えたあと、SNS側には古い画像が残ることがあります。
Facebook は「シェアデバッガー」で再取得すると更新されます。
