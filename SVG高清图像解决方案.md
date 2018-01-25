# SVG高清图像解决方案
FEZ使用[阿里IconFont](http://www.iconfont.cn/)平台推荐的symbol方式在项目中使用SVG，这是一种全新的使用方式，应该说这才是未来的主流，也是业界目前推荐的用法。这种用法其实是做了一个svg的集合，具有如下特点：
- 支持多色图标了，不再受单色限制。
- 通过一些技巧，支持像字体那样，通过font-size,color来调整样式。
- 兼容性较差，支持 ie9+,及现代浏览器。

## 开始使用
- 在`src/static/`目录下创建`svg`目录
- 将设计师导出的所有svg文件存放在`src/static/svg/`目录下
```
src
└── static
    └── svg
        ├── business.svg
        ├── camera.svg
        ├── filter.svg
        ├── graphics.svg
        └── machine.svg
```
- 在项目的`fez.config.js`中开启`svgSymbol`配置
```
export default {
  svgSymbol: {
    available: true, //启用svg图标自动化symbol合并
    autoInject: true, //启用将合并后的symbol.svg自动化注入到html页面
  }
}
```
- 在公共样式中添加如下样式：
```
.icon {
  /* 通过设置 font-size 来改变图标大小 */
  width: 1em;
  height: 1em;
  /* 图标和文字相邻时，垂直对齐 */
  vertical-align: -0.15em;
  /* 通过设置 color 来改变 SVG 的颜色/fill */
  fill: currentColor;
  /* path 和 stroke 溢出 viewBox 部分在 IE 下会显示 normalize.css 中也包含这行 */
  overflow: hidden;
}
```
- 在页面中使用SVG
```
<svg class="icon" aria-hidden="true">
  <use xlink:href="#fez-business"></use>
</svg>
```
在样式中通过'font-size'和'color'来改变svg图像的大小及颜色

> FEZ默认为添加`fez-`前缀，页面中使用图标时需要加上`fez-`前缀，可在高级配置中设置前缀。

## 高级配置
```
//fez.config.js
export default {
   /**
   * Svg图标symblo形式使用配置
   */
  svgSymbol: {
    available: true, //启用svg图标自动化symbol合并
    autoInject: true, //启用将合并后的symbol.svg自动化注入到页面

    /**
     * symblo配置参考：
     * https://github.com/Hiswe/gulp-svg-symbols#options
     */
    options: {
      id: 'fez-%f',
      class: '.fez-%f'
    }
  }
}
```