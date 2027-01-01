# 画师级诊断、手术级返修与生产质检手册

> **专业画师迭代观**：好图从来不是靠瞎换整段提示词碰运气，而是**精准识别“哪一个视觉维度崩了”，只动那个对应的词汇或参数，保住已经跑对的构图与神韵**。

---

## 一、12 类 Midjourney 高频翻车症状与手术级修法

| 翻车症状 | 根本原因归因 | 手术级修改处方 |
| --- | --- | --- |
| **1. 塑料脸 / 过度磨皮网红感** | 没开 `--raw`、`--s` 过高、写了 `flawless / gorgeous / 8k / ultra detailed` 或没锚定真实胶片 | ① 加 `--raw --s 50~75`；② 删光质量堆砌词；③ 正向加 `unretouched natural skin texture, subtle pores, shot on Kodak Portra 400`；④ 负向加 `--no airbrushed skin, plastic sheen` |
| **2. 油腻厚涂 / 廉价页游广告感** | 堆砌了过多华丽发光形容词（`epic glowing magical intricate ornate`）+ 高 `--s` | ① 删减 50% 修饰词，每张图只留 1–2 个工艺焦点；② 把 `glowing / vibrant` 换成 `matte / muted / weathered / restrained`；③ 降 `--s` 到 `80~120` |
| **3. V8.2/V9 画 2D 却串出 3D/欧美写实脸** | V 系列底层写实先验太强，或提示词里混入了 `85mm / bokeh / realistic` | ① 首选直接切 `--niji 8`；② 若必须留 V 系列：开 `--raw --s 50` + 删除所有镜头景深词 + 加 `flat 2D cel shading, minimal nose shading` + `--no 3d render, realistic nose shading, photorealistic` + 挂 Niji 图 `--sref` |
| **4. 构图呆板居中、大头贴证件照** | 未写景别、未指定主体在画框中的偏心落位、人物直盯镜头 | ① 加 `off-center rule of thirds, generous negative space`；② 改眼神为 `gazing softly past the lens / three-quarter profile`；③ 换合适画幅（如 `4:5`、`2:3`、`2.39:1`） |
| **5. 画面太满太乱、主体被背景吞没** | 背景元素列表太长，或者主光与背景光同样亮 | ① 背景精简到 1 个大环境词 + 雾/虚化/哑光墙面；② 明确背景压暗或留白（`quiet uncluttered dark backdrop / expansive mist negative space`）；③ 用 `::2` 提高主体语义块权重 |
| **6. 颜色脏污或廉价青橙高饱和** | 写了超过 4 种冲突颜色，或只写了 `cinematic lighting`（MJ 常默认套青橙调） | ① 明确 2–3 个受控色系（如 `muted slate gray, ivory, and tarnished brass`）；② 写明具体光源（如 `soft overcast window light`）替代泛泛的 `cinematic lighting`；③ 加 `--no oversaturated, teal and orange` |
| **7. 元素串色（Concept Bleeding）** | 强颜色词汇（如 red dress / blue mist）放在同一连续句里互相污染 | 使用 **Multi-Prompt `::` 隔离**：将主体与环境切成两个独立块，如 `woman in muted crimson coat::2 vast pale snow pine forest::1.5 --no pink snow` |
| **8. 暗部死黑或逆光导致人脸全黑** | 只写了 `dramatic backlighting / dark room`，未交代面部补光与暗部层次 | 加写 `soft natural bounce light illuminating the face, rich shadow detail without crushed blacks` |
| **9. 手部多指 / 武器持握穿模** | 复杂交叉手势、同时拿多件武器或极端广角边缘手部 | ① 简化手势为明确单一动作（`hand resting calmly on wooden table / fingers lightly touching teacup rim`）；② 已经出神图仅手部翻车时，直接进 **Edit Model 局部重绘手部区域** |
| **10. 道具设定图乱入人手或杂乱桌面** | 写了 `holding / wearing / on a busy desk`，或未明确 `isolated single object` | ① 句首锁定 `single isolated object centered on a plain matte dark stone surface, complete uncropped silhouette`；② 负向必加 `--no human hands, person, cluttered table` |
| **11. 古风工笔/水墨混入摄影虚化或现代妆** | 正向混写了 `bokeh / 85mm / cinematic`，或未锚定物理画材 | ① 句首锁死 `Song Dynasty gongbi on aged silk / ink wash on raw Xuan paper`；② 彻底删除所有摄影镜头词；③ 加 `--no bokeh, depth of field, 3d, photographic pores, modern makeup` |
| **12. 复杂多元素站位崩坏或画面文字乱码** | 空间关系过于复杂超出普通单步推理上限 | ① 切 **`--v 9 --thinking`** 开启规划推理；② 文字用英文双引号包裹且尽量简短（如 `a vintage enamel sign reading "NOCTURNE"`）；③ 多人/复杂空间明确 `left / center / right / foreground / background` |
| **13. 挂了强画风 `--sref`/`--p` 却跑出廉价平滑矢量/电光黑底** | 误开 `--raw` + 写了 `razor-sharp / glowing neon rim light / pure black background` 毒词，或正文过长压死了风格码，或忘了关默认 P 开关 | ① 关掉账户默认 P 开关并**去掉 `--raw`**；② 删光所有发光描边/纯黑底/锐利矢量词；③ 正文大幅砍短只留核心主体与构图；④ 上调 `--s 220~300`、`--sw 250~400` 把画风主权还给风格码 |

---

## 二、廉价 AI 味 vs 专业画师高级感：5 组正反例逐词拆解

### 对照 1：高级人像写真
- ❌ **廉价写法**：`beautiful Asian girl in a cafe, masterpiece, 8k, photorealistic, cinematic lighting, bokeh, smiling at camera, gorgeous face, ultra detailed --ar 4:5`
  - *问题*：必出网红磨皮塑料脸 + 杂乱暖黄柔光 + 僵硬假笑。
- ✅ **画师高级写法**：`Medium format Hasselblad candid portrait, 50mm lens, off-center medium shot of a poised East Asian woman in her late 20s wearing an oversized charcoal wool coat, seated quietly by a rain-streaked cafe window looking down at a matte ceramic cup, soft diffused overcast daylight from the left sculpting natural cheekbone shadows, unretouched authentic skin texture and stray hair strands, muted cool-neutral palette, subtle film grain --ar 4:5 --v 9 --raw --s 55 --no airbrushed skin, smiling at camera, plastic sheen, oversaturated`
  - *升级点*：锚定中画幅实拍 + 偏心抓拍松弛感 + 单侧阴天窗光 + 真实肤质与材质 + `--raw --s 55`。

### 对照 2：中式古典美学
- ❌ **廉价写法**：`ancient Chinese princess in red dress, golden dragon palace, glowing magic petals, 8k, epic cinematic, beautiful ink painting style --ar 2:3`
  - *问题*：摄影、仙侠网游、水墨三个媒介彻底打架，色彩庸俗爆炸。
- ✅ **画师高级写法**：`Song Dynasty gongbi painting on aged warm raw silk, a serene noblewoman in pale celadon and ivory layered silk robes standing beside a solitary weeping willow branch in gentle river mist, delicate iron-wire ink outlines, restrained translucent mineral washes, generous blank silk negative space across the upper left, authentic subtle silk weave and antique patina --ar 2:3 --v 8.2 --raw --s 100 --no 3d, bokeh, photographic skin, glowing particles, neon, modern anime eyes`
  - *升级点*：媒介纯正（宋画素绢工笔）、低饱和矿物青灰、计白当黑、彻底清除 3D 与摄影词。

### 对照 3：二次元单人高级构图
- ❌ **廉价写法**：`cool anime boy with black hair and glowing blue eyes, dark city, super handsome, masterpiece, best quality, epic lighting --v 8.2`
  - *问题*：用错 V 引擎导致欧美 2.5D 油腻脸，光效俗气，构图大头贴。
- ✅ **画师高级写法**：`Sleek dark urban Korean webtoon illustration, subtle low-angle medium shot of a slender young man standing in the right third beside a rain-streaked glass window, tailored matte obsidian trench coat, sharp jawline and wind-swept black hair catching pale cold moonlight, calm detached sideways gaze, vast hazy nocturnal skyline leaving airy negative space on the left, crisp sharp linework blended with refined semi-painterly cel shading --ar 2:3 --niji 8 --raw --s 120 --no 3d cgi, realistic western nose, smiling, messy neon`
  - *升级点*：切 Niji 8 + 微仰偏心留白 + 克制冷月光 + 利落剪影。

### 对照 4：意境氛围图
- ❌ **廉价写法**：`lonely house in snow at night, aurora borealis, shooting stars, glowing windows, magical forest, fairies, ultra detailed 8k wallpaper --ar 16:9`
  - *问题*：把极光、流星、精灵、魔法森林全塞进去，变成廉价手机主题壁纸。
- ✅ **画师高级写法**：`Poetic 35mm film still shot on CineStill 800T, extreme wide quiet view of a snow-covered Nordic hillside at deep blue hour twilight, a tiny solitary dark timber cabin nestled in the lower right third with a single warm tungsten window spilling soft golden light onto untouched pale blue snow, thin chimney smoke dissolving into vast hushed indigo sky, generous serene negative space, delicate organic film grain --ar 2.39:1 --v 9 --raw --s 90 --no aurora, glowing magic, bright stars, hdr, oversaturated`
  - *升级点*：做极致减法，只留蓝调雪原 + 一扇孤灯暖窗 + 一缕炊烟，情绪力翻倍。

### 对照 5：独立道具设定
- ❌ **廉价写法**：`ancient magical sword held by warrior, glowing blue runes, epic fire background, 8k unreal engine 5 --ar 1:1`
  - *问题*：混入人物和火焰特效，根本看不清剑本身的结构和工艺。
- ✅ **画师高级写法**：`Museum archival studio photograph of a single ancient Chinese bronze jian sword laid horizontally centered on a clean matte charcoal slate backdrop, complete uncropped silhouette from pommel to tip; weathered oxidized dark bronze blade with crisp geometric lozenge patterns and subtle verdigris patina along the central ridge, wrapped dark cord grip, restrained carved celadon jade guard and pommel; soft directional raking studio light from upper left revealing metallic texture and authentic aged wear, razor-sharp focus across entire blade --ar 16:9 --v 9 --raw --s 50 --no human hands, person, glowing magic runes, fire, cluttered background, text`
  - *升级点*：纯粹单物、结构全览、材质氧化对比、零人物与特效干扰。

---

## 三、交付前 15 项画师硬核自检清单

每次向用户交付最终 Prompt 前，在脑中快速过一遍这 15 项，有任一项不通过立即修正：

1. **引擎匹配**：纯 2D/动漫/日漫/韩漫用了 `--niji 8`（或 7）吗？写实/3D/传统画材/复杂结构用了 `--v 9` 或 `--v 8.2` 吗？
2. **垃圾词清零**：彻底删掉了 `masterpiece, best quality, 8k, ultra detailed, photorealistic, trending on artstation` 吗？
3. **单一主媒介**：整段提示词是否只忠于一个主媒介载体，没有把摄影词（`85mm, bokeh, pores`）漏进工笔/水墨/纯 2D 里？
4. **句首高权重**：最重要的“媒介 + 核心风格 + 构图景别”是否放在了前 15 个英文单词内？
5. **破除呆板居中**：单人图/氛围图是否明确了偏心落位、留白方向、机位高度或框景关系？
6. **画幅匹配**：`--ar` 是否服务于画面气场（如电影 `2.39:1`、杂志 `4:5`、立绘 `2:3`、大场景 `16:9`、道具 `1:1`）？
7. **视觉焦点克制**：全图焦点是否控制在 1 主 + 1–2 辅，没有把花瓣、烟雾、粒子、霓虹、复杂纹样同时堆满？
8. **物理真实材质**：是否把“高级/精致”落实成了具体织物、纸纹、金属包浆、皮肤肌理或笔触特征？
9. **去千人一面**：人物是否具备清晰的年龄段、骨相特征、神态松弛感，而非泛泛的 `beautiful girl`？
10. **光源方向明确**：是否交代了主光来源、方向、软硬度与阴影过渡，而不是只写了 `cinematic lighting`？
11. **色盘收敛**：全图主色 + 辅色 + 锚点色是否控制在 2–3 个和谐色系？必要时是否用 `::` 防串色？
12. **去 AI 美化参数**：写实、传统画材、道具、高级极简图是否开启了 `--raw` 并把 `--s` 控制在 `50–150`？
13. **复杂逻辑护航**：复杂多主体、宏大精密建筑或含清晰文字的画面是否启用了 `--v 9 --thinking`？
14. **负向精准无冲突**：`--no` 是否只含 4–8 个当前风格最易翻车的精准词，且不与正向描述矛盾？
15. **无工程/协议违规**：道具设定是否排除了人手干扰？单人设定母版是否避免了意外生成多格拼贴？

---

## 四、生产级多轮迭代与套图 A/B 工作流 SOP

当用户要出一张**封面级神图**或**一整套风格统一的商业/剧本视觉图**时，推荐按以下 5 步走，效率最高、成本最低：

1. **阶段 1｜美学采风定调（Exploration）**
   - 用精简主体词 + `--sref random --c 20` 跑 2–3 轮盲盒，或挑出 8–12 张高审美电影静帧/画册图建 **Moodboard**。
   - 产出：锁定 **1 个风格码 `--sref <code>`** 或 **1 个项目 Moodboard**。
2. **阶段 2｜构图与光影定骨（Layout Lock）**
   - 挂上锁定的 `--sref` / Moodboard，加上完整的构图、景别、光影词，保持 `--raw --s 60~120` 跑 4 宫格。
   - 选出构图呼吸感、人物骨相与光比最顶级的那 1 张（即使手指、耳环或某个小细节有微瑕也果断选它）。
3. **阶段 3｜手术级局部精修（Edit Refinement）**
   - 切入 **V8.2 Edit Model**（写实/3D/插画）或 **Niji 8 Edit Model**（二次元），只涂抹修补局部瑕疵（手指、视线、领口纹理、背景杂物），绝不推翻整张构图重跑。
4. **阶段 4｜同角色/同世界观跨图延展（Consistency Scale）**
   - 角色跨场景：用 Edit Model 将已锁定的角色母版图 + 新场景图融合，保持全套角色脸型、发型、服饰与画风统一。
   - 场景/道具延展：保持同一 `--sref` / Moodboard + 同一色盘与主媒介词，替换四段场景/六段道具主体词。
5. **阶段 5｜成品高清交付（Final Upscale）**
   - 使用 V9 原生 **4K Upscaler**（或 V8.2 `--hd` 精放）输出最终成品；注意检查放大后是否出现额外锐化或肤质塑料化，必要时选 Subtle（柔和保真）放大模式。
