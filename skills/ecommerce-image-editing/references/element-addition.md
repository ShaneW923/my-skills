# 元素添加

底图完全不变，往上加新元素：大促角标、品牌 Logo、水印、徽章、装饰、道具、饰品。

## 先判断模式

| 模式 | 用户给了什么 | 做法 |
| --- | --- | --- |
| **固定样式** | 底图 + 元素图（第一张底图，第二张元素） | 把元素图叠到底图指定位置 |
| **描述生成** | 一张图 + 文字描述 | 按描述生成元素并融进原图 |

位置没说时要问：左上 / 右上 / 左下 / 右下 / 顶部中央 / 底部中央 / 中心 / 某个物体上。描述生成模式还要确认元素的大小比例。

## 提示词

固定样式（两张图输入）：

```
Using the provided images, place [element from image 2] onto [element from image 1].
Ensure that the features of [element from image 1] remain completely unchanged.
The added element should [description of how the element should integrate].
```

```
使用提供的两张图片，将第二张图片中的 [元素描述] 放置到第一张图片的 [位置]。
确保第一张图片的所有内容保持完全不变。添加的元素应 [融合方式描述]。
```

例：把 Logo 印到模特的黑色 T 恤上，要求模特面部和特征不变，Logo 像印在面料上一样、顺着衣服的褶皱。

描述生成（一张图输入）：

```
Using the provided image of [subject], please add [element] to/onto [location].
Ensure the change matches the original style, lighting, and perspective of the image.
```

```
使用提供的 [主体描述] 图片，请在 [位置] 添加 [元素描述]。确保添加的元素与原图的风格、光照和透视效果保持一致。
```

## 融合方式怎么写

| 效果 | 写法 |
| --- | --- |
| 贴合表面（印花、刺绣） | look like it's naturally printed on the fabric；follow the contours / folds of the surface |
| 叠加展示（角标） | overlay on top of the image；place at the corner without blending |
| 自然融入（道具） | blend naturally with the scene；match the lighting and shadows |
| 透明水印 | semi-transparent watermark style；subtle branding mark |

## 电商常见做法

| 场景 | 要点 | 示例 |
| --- | --- | --- |
| 批量加大促角标 | 一般在右上或左上；不遮挡商品主体；整批位置和大小一致 | 将第二张图里的促销角标放到商品图右上角，约占图片宽度 20%、高度 10%，商品图其他内容完全不变 |
| 加品牌 Logo / 水印 | 一般在右下或左下；可半透明；不挡商品细节 | 将品牌 Logo 加到右下角，大小适中，半透明融入，不影响商品展示 |
| 加装饰徽章 | 风格与商品调性一致；不干扰主体 | 在左上角加一个金色「新品」徽章，风格与整体调性协调 |

批量时先确认：同一个元素、同一个位置、同一个大小。

## 质量要求

- 底图内容完全不变（颜色、细节、位置）。
- 元素清晰、位置准确、大小比例合适。
- 光影、风格与底图协调。

## 特有的异常

- 元素图的背景：透明 PNG 最好；白底、纯色底、绿幕都能识别，提示词里写「提取元素主体」；复杂背景要写清楚提取哪个元素、忽略背景。
- 指定位置已有重要内容：建议换位置，或问用户是否接受覆盖。
- 元素和底图风格差距大：提示词里强调风格适配。
