# DescriptionPage

## 表示例

文章だけを書くページです．画像右．

![DescriptionPageの画像（右）](https://github.com/ohayota/ZINE-TEMPLATE/wiki/images/Page2.png)

## 使用方法

画像素材や文章などを，このようなディレクトリ構造に配置します．

![ディレクトリ構造](https://github.com/ohayota/ZINE-TEMPLATE/wiki/images/descdir.png)

ディレクトリ名の`"description"`の部分は，好きな名前で構いません（下記のページ生成のコードに書くパスも一緒に変更してください）．
`ZineTemplate.pde`内の関数`generatePages()`内で，下記のようにしてページを生成します．

``` Java
pages.add( new DescriptionPage(Section.chap1_sec1, "description/") );
```