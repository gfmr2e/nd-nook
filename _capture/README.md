# スマホ用の画像の作り方

## images/about-cards.png（「ND nookとは？」のカード）

スマホでもPCと同じ2カラムで見せるため、PCのカード部分を画像にしてスマホだけで表示しています。
PCのカード（文言・イラスト・CSS）を変えたら、`about-cards.html` も合わせて直し、書き出し直してください。

書き出し（ターミナルでこのリポジトリのフォルダから実行）：

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu --hide-scrollbars --window-size=800,536 --force-device-scale-factor=2 --virtual-time-budget=10000 --screenshot="$PWD/images/about-cards.png" "file://$PWD/_capture/about-cards.html"
```

PCの見た目（800×536）を2倍の 1600×1072px で書き出します。
