# 整合Tinypng深度无损压缩图片
> 本功能必须先申请 [TinyPNG Developer API Key](https://tinypng.com/developers) 才能使用。
- 首先在`src/static/`目录下创建`tinypic`目录
```
└── src
    └── static
        └── tinypic
```
- 将所有需要压缩的图片放在`tinypic`目录下 比如：
```
└── src
    └── static
        └── tinypic
            ├── view.png
            ├── bg
            │   ├── index_bg.jpg
            │   └── sale_bg.jpg
            └── index
                ├── bower.jpg
                └── node.png
```

- 在项目`fez.config.js`配置在[tinypng.com](https://tinypng.com/developers)申请的apikey
```
//fez.config.js
export default {
  tinypic: {
    apikey: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxx'
  }
}
```
- 在项目目录执行`gulp tinypic`，压缩后的所有图片将被保存在`src/static/images/`目录下
```
└── src
    └── static
        ├── tinypic
        └── images
            ├── view.png
            ├── bg
            │   ├── index_bg.jpg
            │   └── sale_bg.jpg
            └── index
                ├── bower.jpg
                └── node.png
```
> 压缩命令完成后`tinypic`目录默认不保存原图片，`images`中的图片目录结构和原先`tinypic`图片目录结构保持一致

## 高级配置
#### keep

Type: `boolean`<br>
Default: `false`

保存`tinypic`目录中源图片

```
export default {
  tinypic: {
    apikey: 'xxxxxxxxxxxxxxxxxxxxxxxxxxxx',
    keep: true //是否保存 tinypic 目录中的源图片
  }
}
```

## 相关说明

[Tinypng](https://tinypng.com/) 是一款 PNG/JPG 图片压缩工具，拥有非常牛X的算法，压缩率能达到 50% 以上，图片在压缩之前和之后几乎看不出差别。

> Tinypng 在设计师人群中比较流行，它的原理是通过合并图片中相似的颜色，通过将 24 位的 PNG 图片压缩成小得多的 8 位色值的图片，并且去掉了图片中不必要的 metadata（元数据，从 Photoshop 等工具中导出的图片都会带有此类信息），这种方式几乎能完美支持原图片的透明度。

Tinypng可以[在线使用](https://tinypng.com/)，还可以通过其提供的 [PhotoShop 插件](https://tinypng.com/photoshop)来导出图片，$50 美刀的价格也略贵(好东西都是收费的)，Tinypng 提供了 HTTP API，使用之前需要先申请 key，免费版每月可以处理 500 张图片，对于一般项目来说够用了。