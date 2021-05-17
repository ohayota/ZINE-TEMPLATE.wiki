# DescriptionPage12

## 表示例

文章と画像12枚のページです．画像右．

![DescriptionPage12の画像（右）](https://github.com/ohayota/ZINE-TEMPLATE/wiki/images/Page10.png)

## 使用方法

画像素材や文章などを，このようなディレクトリ構造に配置します．

![ディレクトリ構造](https://github.com/ohayota/ZINE-TEMPLATE/wiki/images/desc12dir.png)

ディレクトリ名の`"description12"`の部分は，好きな名前で構いません（下記のページ生成のコードに書くパスも一緒に変更してください）．
`ZineTemplate.pde`内の関数`generatePages()`内で，下記のようにしてページを生成します．

``` Java
pages.add( new DescriptionPage12(Section.chap1_sec1, "description12/") );
```