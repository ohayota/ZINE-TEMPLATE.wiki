# DescriptionPageCode

## 表示例

文章とコードを書くページです．画像左．

![DescriptionPageCodeの画像（左）](https://github.com/ohayota/ZINE-TEMPLATE/wiki/images/Page4.png)

## 使用方法

`ZineTemplate.pde`内の関数`generatePages()`内で，下記のようにしてページを生成します．

``` Java
pages.add( new DescriptionPageCode(Section.chap1_sec1, "largeImage2/", 424) );
```