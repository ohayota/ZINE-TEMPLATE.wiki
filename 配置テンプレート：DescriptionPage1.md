# DescriptionPage1

## 表示例

文章と画像1枚のページです．画像右．

![DescriptionPageの画像（右）](https://github.com/ohayota/ZINE-TEMPLATE/wiki/images/Page7.png)

## 使用方法

`ZineTemplate.pde`内の関数`generatePages()`内で，下記のようにしてページを生成します．

``` Java
pages.add( new DescriptionPage1(Section.chap1_sec1, "description1/") );
```