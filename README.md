# shibacho.github.io

shibacho の個人ページです。GitHub Pages で公開しています。

https://shibacho.github.io/

## 掲載しているもの

- **SFEN Reader（クラウド将棋局面図ジェネレーター）**
  SFEN 文字列を含む URL から将棋の局面図を PNG 画像で生成するサービスです。
  - サービス: https://sfenreader2.appspot.com/
  - ソースコード: https://github.com/shibacho/sfenreader2
- GitHub / ブログ / X へのリンク

## 構成

- 静的な HTML のみで、ビルドは不要です。
- スタイルは [Pico CSS](https://picocss.com/) を CDN から読み込んでいます。

## ローカルでの確認

```sh
python3 -m http.server 8000
```

ブラウザで http://localhost:8000/ を開きます。
