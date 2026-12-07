# DS Emulator

ブラウザ上で動作する Nintendo DS エミュレーターの試作フロントエンドです。

## 使い方

1. ページを開きます。
2. 自分の `.nds` ファイルを選びます。
3. 「選んだROMで起動」を押します。
4. 必要であれば「この端末に保存」を押すと、ブラウザの端末内保存領域（OPFS）にROMを保存し、次回から選び直さずに起動できます。

ROMはサーバーへ送信されません。このリポジトリにはROMやBIOSファイルは含まれていません。

## 注意

- 大きなROMは、端末のメモリやブラウザの保存容量によって起動・保存できない場合があります。
- すべてのゲームの動作を保証するものではありません。
- 自分が使用する権利を持つファイルだけを使ってください。

## 使用しているもの

エミュレーター本体には、DeSmuME-wasm の埋め込み版である [Desmond](https://js-emulators.github.io/desmond/) を読み込んでいます。詳細は `THIRD_PARTY_NOTICES.md` を参照してください。

## GitHub Pages

GitHub Pages の公開元を GitHub Actions に設定すると、`.github/workflows/pages.yml` によってこの静的サイトが公開されます。
