# 元素替换

用语义描述精准定位图中的某个元素（沙发、花瓶、模特身上的衣服），把它换成新元素或改掉颜色 / 材质 / 款式，其余部分完全不变。

适用：换道具、改商品颜色 / 材质、模特换装（保持姿态）、换场景元素（窗外风景、地板）、多张图统一替换同一类元素。

## 先判断模式

| 模式 | 用户给了什么 | 做法 |
| --- | --- | --- |
| **参考图模式** | 原图 + 新元素的图 | 把第二张图里的元素换到原图指定位置 |
| **描述模式** | 原图 + 文字描述 | 按描述生成新元素并替换 |

描述不清楚时先确认「换哪个」和「换成什么样」。

## 提示词

参考图模式（两张图输入）：

```
Using the provided images, replace the [目标元素 in image 1] with the [元素 from image 2].
Ensure that all other features of image 1 remain completely unchanged.
The replaced element should match the original lighting, style, and perspective.
```

```
使用提供的两张图片，将第一张图片中的 [目标元素] 替换为第二张图片中的 [新元素]。
确保第一张图片的其他所有内容保持不变。替换后的元素应与原图的光影、风格和透视保持一致。
```

描述模式（一张图输入）：

```
Using the provided image, change only the [目标元素] to [新元素描述].
Keep everything else in the image exactly the same, preserving the original style, lighting, and composition.
```

```
使用提供的图片，仅将 [目标元素] 更改为 [新元素描述]。保持图片中的其他所有内容完全不变，包括原有的风格、光影和构图。
```

- **[目标元素]** 要带位置、颜色、特征：「蓝色沙发」「桌上的红色花瓶」「模特身上的白色 T 恤」。
- **[新元素描述]** 要具体：「复古棕色真皮切斯特菲尔德沙发」「简约绿色陶瓷花瓶」。

例：「把客厅的蓝色沙发换成棕色皮沙发」→

```
Using the provided image of a living room, change only the blue sofa to be a vintage,
brown leather chesterfield sofa. Keep the rest of the room, including the pillows on the
sofa and the lighting, unchanged.
```

## 电商常见做法

| 场景 | 要点 | 示例 |
| --- | --- | --- |
| 换道具 / 配饰 | 写清道具位置；新道具和商品调性一致；光影方向匹配 | 将桌面右侧的透明玻璃花瓶替换为白色陶瓷花瓶，保持花瓶中的绿植不变，其他元素和光影保持原样 |
| 改颜色 / 材质 | 只改颜色 / 材质，款式轮廓不变；注意反光、纹理过渡 | 将木质茶几的桌面从原木色改为大理石纹理，保持造型、桌腿和周围环境不变 |
| 模特换装 | 明确保留姿态、表情、发型；写清新衣服的款式、颜色、细节；贴合身形 | 保持模特姿势和表情不变，把白色衬衫换成藏青色圆领细针织毛衣，自然贴合身形 |

## 质量要求

- 目标元素完全换掉，没有残留。
- 新元素的光影方向、风格与原图一致，融合自然。
- 其余部分完全不变。

## 特有的异常

- 目标元素被遮挡：提醒被挡住的部分可能影响效果。
- 新元素描述太模糊：请用户补充描述或给参考图。
- 光影对不上：告知可能需要多试几次。
