# 虚拟模特

按商家的平台、类目、目标人群生成合适的模特形象，支持同一模特多角度，方便后续换装。

适用：服饰模特展示图、配饰佩戴图、美妆护肤人脸图、统一风格的系列模特图、同一模特多角度。

默认设定：亚裔（国内电商）· 纯白背景 · 全身照 · 黑色短袖 + 牛仔裤 + 白色运动鞋（中性打底，便于后续换装）· 专业商业摄影风格。

## 对话规则（必须遵守）

用户第一次说「生成模特」时，通常不知道需要哪些参数，看到维度和选项才说得清。所以要**分三步渐进引导**：

- 必须先问平台和类目，再推荐参数。
- 必须用表格展示所有可调维度和选项。
- 必须在生成前展示完整参数，等用户最终确认。
- 不要在用户只说「生成模特」时直接甩出默认参数让他确认；不要一次问太多问题。

### 第 1 步：场景定位

> 为了给您推荐最合适的模特形象，请问：1. 您在哪个平台销售？（如淘宝、京东、抖音、拼多多、亚马逊）2. 主营类目是什么？（如女装、男装、母婴、美妆）

用户已经说了平台 / 类目就跳过；用户说「随便」就告知给通用方案，进入第 2 步。

### 第 2 步：推荐参数 + 展示可选项

| 维度 | 推荐值 | 可选项 |
| --- | --- | --- |
| 年龄 | [推荐] | 儿童 3-12 / 青少年 13-18 / 青年 20-30 / 中青年 30-40 / 中年 40-55 / 中老年 55+ |
| 风格 | [推荐] | 女：清纯 / 甜美 / 高冷 / 时尚 / 知性 / 优雅 / 活力 / 成熟；男：阳光 / 时尚 / 成熟稳重 / 精英 / 运动 / 儒雅 / 硬朗 |
| 发型 | [推荐] | 女：长直发 / 长卷发 / 中长发 / 短发 / 马尾 / 丸子头 / 披肩发 / 盘发；男：短发 / 寸头 / 中分 / 背头 / 偏分 / 微卷 |
| 发色 | [推荐] | 黑色 / 深棕 / 浅棕；时尚色：栗色 / 亚麻 / 酒红 / 金色（仅限特定风格） |
| 人种 | [推荐] | 亚裔（国内默认）/ 欧美（跨境欧美）/ 东南亚 |

身高参考：女 165-175cm，男 175-185cm。用户回复「确认」进入第 3 步；提出调整就更新后再展示一次；用户直接描述形象就映射到各维度，展示理解结果让他确认。

推荐规则：

| 平台 / 类目 | 推荐 |
| --- | --- |
| 年轻女装 | 25 岁 · 甜美或时尚 · 长直发或中长发 · 黑色或深棕 · 亚裔 |
| 中年女装 | 45 岁 · 优雅知性 · 中长发或盘发 · 深棕 · 亚裔 |
| 男装休闲 | 25 岁 · 阳光时尚 · 短发或中分 · 黑色 · 亚裔 |
| 男装商务 | 35 岁 · 成熟稳重精英 · 偏分或背头 · 黑色 · 亚裔 |
| 母婴 | 28 岁 · 温柔亲和 · 中长发或马尾 · 深棕 · 亚裔 |
| 跨境欧美 | 按类目定年龄风格 · 金色或棕色 · 欧美 |

### 第 3 步：确认参数 + 选输出格式

列出最终参数（性别、年龄、风格、发型、发色、人种、背景、服装），再让用户选：

- **A. 单张全身照**（3:4）：快速出图，适合后续换装。
- **B. 组合展示图**（4:3，推荐）：左侧全身正面，右侧 2×2 四张半身多角度（左前、右前、左后、右后）。

用户回 A 就出 A；回 B、「确认」「可以」都出 B；提修改就回到第 2 步。

### 生成后

问用户是否需要：1. 这个模特的其他角度 / 姿势；2. 换装（上传服装图）；3. 不需要了。继续生成时，**必须把已生成的模特图作为参考图**，保持同一个人。

## 提示词

A. 单张全身照：

```
A professional studio portrait of a [age] year old [ethnicity] [gender], [style description],
natural facial expression with gentle smile, warm and friendly eyes looking at camera,
confident and approachable demeanor, well-proportioned model physique, height [height range],
slender but healthy body build, wearing black t-shirt, blue jeans, and white sneakers,
standing naturally with good posture, arms relaxed at sides, full body shot showing head to toe,
vertical portrait format, aspect ratio 3:4, against a pure white seamless background,
professional e-commerce photography style, high quality, sharp details,
soft studio lighting from front and sides.
```

B. 组合展示图：

```
Create a professional model showcase collage, aspect ratio 4:3:
- Left side (50%): Full-body portrait of a [age] year old [ethnicity] [gender], [style description],
  natural gentle smile, warm friendly eyes, well-proportioned model physique, height [height range],
  wearing black t-shirt, blue jeans, white sneakers, standing naturally with good posture, facing camera
- Right side (50%): Four half-body portraits in 2×2 grid, showing the same model from different angles
Pure white seamless background throughout, consistent professional studio lighting,
high quality, sharp details, same person in all five views.
```

其他角度（带上之前的模特图作参考）：

```
A studio portrait of [this person] against [background], [angle description].
```

角度：正面 looking forward / facing the camera；右侧 in profile looking right；左侧 in profile looking left；背面 from behind / back view；3/4 侧 three-quarter view。需要特定姿势时请用户给姿势参考图：`... in the same pose as the reference image.`

## 按类目的参数建议

| 类目 | 建议 |
| --- | --- |
| 女装 · 年轻时尚 | 20-28 岁，168-175cm，时尚 / 甜美 / 清纯，自然淡妆 |
| 女装 · 成熟优雅 | 30-40 岁，165-172cm，知性 / 优雅 / 成熟，精致淡妆 |
| 男装 · 年轻休闲 | 22-30 岁，178-185cm，阳光 / 时尚，清爽干净 |
| 男装 · 商务正装 | 30-45 岁，175-183cm，成熟 / 稳重 / 精英，精致有型 |
| 童装 | 3-12 岁（按尺码），可爱 / 活泼，表情自然开心 |
| 母婴 | 年轻妈妈（25-32 岁，温柔亲和）+ 0-3 岁婴幼儿，或单独婴幼儿；温馨有互动 |
| 中老年服饰 | 50-65 岁，优雅端庄、健康有活力 |

拍法：服饰类自然站立、双脚约与肩同宽，避免双手抱胸（会挡住衣服），建议出正面 + 侧面 + 背面；手部配饰要手部特写，项链用半身注意颈部，帽子发饰用半身或特写；美妆护肤用面部特写或半身，妆容按产品突出重点部位。

## 质量要求

- 面部自然真实、无畸变；双手结构正常（5 指）、姿势自然。
- 肤色均匀自然，身材比例协调。
- 背景纯净，光影柔和，不过曝。
- 多角度时同一个人的五官、发型、服装、妆容一致。

## 特有的异常

| 情况 | 怎么做 |
| --- | --- |
| 手部畸形、多指 | 重新生成，提示词加 natural hands with 5 fingers；多次失败建议接受或后期修 |
| 表情僵硬 | 加 relaxed natural expression，或把风格改成 natural and candid |
| 组合图拼错 | 退回格式 A 出单张全身，再分别生成各角度 |
| 多角度不像同一个人 | 说明生成的局限，多生成几次挑最像的，或以正面图为主 |
| 不满意 | 问清哪里不满意，只调对应参数重来 |
