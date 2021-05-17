# DescriptionPage1Code

## 表示例

文章とコードと画像1枚のページです．画像左．

![DescriptionPage1Codeの画像（左）](https://github.com/ohayota/ZINE-TEMPLATE/wiki/images/Page7.png)

## 使用方法

画像素材や文章などを，このようなディレクトリ構造に配置します．

![ディレクトリ構造](https://github.com/ohayota/ZINE-TEMPLATE/wiki/images/desc1Codedir.png)

ディレクトリ名の`"description1Code"`の部分は，好きな名前で構いません（下記のページ生成のコードに書くパスも一緒に変更してください）．
`ZineTemplate.pde`内の関数`generatePages()`内で，下記のようにしてページを生成します．

``` Java
pages.add( new DescriptionPage1Code(Section.chap1_sec1, "description1Code/", 538) );
```

`538`の部分は，コード表示エリア（グレー部分）の上端のY座標です．ちょうど良い高さに調整してください．