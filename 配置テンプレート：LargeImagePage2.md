# LargeImagePage2

## 表示例

画像2枚だけを置くページです．画像右．

![LargeImagePage2の画像（右）](https://github.com/ohayota/ZINE-TEMPLATE/wiki/images/Page5.png)

## 使用方法

`ZineTemplate.pde`内の関数`generatePages()`内で，下記のようにしてページを生成します．

``` Java
pages.add( new LargeImagePage2(Section.chap1_sec1, "largeImage2/") );
```