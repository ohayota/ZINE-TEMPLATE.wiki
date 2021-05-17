# DescriptionPage2

## 表示例

文章と画像2枚のページです．画像左．

![DescriptionPage2の画像（左）](https://github.com/ohayota/ZINE-TEMPLATE/wiki/images/Page8.png)

## 使用方法

画像素材や文章などを，このようなディレクトリ構造に配置します．

![ディレクトリ構造](https://github.com/ohayota/ZINE-TEMPLATE/wiki/images/desc2dir.png)

ディレクトリ名の`"description2"`の部分は，好きな名前で構いません（下記のページ生成のコードに書くパスも一緒に変更してください）．
`ZineTemplate.pde`内の関数`generatePages()`内で，下記のようにしてページを生成します．

``` Java
pages.add( new DescriptionPage2(Section.chap1_sec1, "description2/") );
```