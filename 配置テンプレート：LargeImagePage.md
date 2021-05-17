# LargeImagePage

## 表示例

画像1枚だけのページです．画像右．

![LargeImagePageの画像（右）](https://github.com/ohayota/ZINE-TEMPLATE/wiki/images/Page4.png)

## 使用方法

`ZineTemplate.pde`内の関数`generatePages()`内で，下記のようにしてページを生成します．

``` Java
pages.add( new LargeImagePage(Section.chap1_sec1, "largeImage/") );
```