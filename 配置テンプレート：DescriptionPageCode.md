# DescriptionPageCode

## 表示例

文章とコードを書くページです．画像左．

![DescriptionPageCodeの画像（左）](https://github.com/ohayota/ZINE-TEMPLATE/wiki/images/Page4.png)

## 使用方法

画像素材や文章などを，このようなディレクトリ構造に配置します．

![ディレクトリ構造](https://github.com/ohayota/ZINE-TEMPLATE/wiki/images/largeImagedir.png)

ディレクトリ名の`"largeImage"`の部分は，好きな名前で構いません（下記のページ生成のコードに書くパスも一緒に変更してください）．
`ZineTemplate.pde`内の関数`generatePages()`内で，下記のようにしてページを生成します．

``` Java
pages.add( new DescriptionPageCode(Section.chap1_sec1, "largeImage/", 424) );
```

`424`の部分は，コード表示エリア（グレー部分）の上端のY座標です．ちょうど良い高さに調整してください．