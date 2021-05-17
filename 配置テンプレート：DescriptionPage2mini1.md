# DescriptionPage2mini1

## 表示例

文章と画像2枚（大きさが異なる）を書くページです．
長方形でも正方形でも配置できます．

![DescriptionPage2mini1の画像](https://github.com/ohayota/ZINE-TEMPLATE/wiki/images/Page6.png)

## 使用方法

画像素材や文章などを，画像のようなディレクトリ構造に配置します．

![ディレクトリ構造](https://github.com/ohayota/ZINE-TEMPLATE/wiki/images/desc2mini1_1dir.png)

ディレクトリ名の`"description2mini1_1/"`の部分は，好きな名前で構いません（下記のページ生成のコードに書くパスも一緒に変更してください）．
`ZineTemplate.pde`内の関数`generatePages()`内で，下記のようにしてページを生成します．

``` Java
pages.add( new DescriptionPage2mini1(Section.chap1_sec1, "description2mini1_1/") ); // DescriptionPage2mini1(2つとも長方形)の例
pages.add( new DescriptionPage2mini1(Section.chap1_sec1, "description2mini1_2/") ); // DescriptionPage2mini1(1つは正方形)の例
```