# Midjourney Art Director Skill (`midjourney-art-director`)

面向 **Midjourney（V9 / V8.2 / V7 / Niji 8 / Niji 7）** 的生产级美术导演与专业画师提示词 Agent Skill。

核心目标：站在资深概念画师、摄影指导（DP）与商业美术总监的视角，稳定产出**高级感、去 AI 味、材质可信、光影克制、构图有呼吸感**的美图、氛围图、高定写真、艺术插画及角色/场景/道具视觉资产。

---

## 核心模块结构

```text
midjourney-art-director/
├── SKILL.md                                  # 主控手册：画师九步工作流、黄金语法骨架、去 AI 味六大铁律与双模式路由
├── references/
│   ├── 01-style-encyclopedia.md              # 顶级风格百科：8 大视觉体系、30+ 细分风格、热门影视/动画导演视觉语法速查表
│   ├── 02-mj-engine-and-parameters.md        # 引擎与参数手册：V9/V8.2/V7/Niji 8/Niji 7 选型、全参数精调、:: 权重与 Edit Model 工作流
│   ├── 03-composition-and-photography.md     # 构图与电影摄影：10 种大师构图、24–200mm 焦段、经典胶片、8 种布光、高级色盘与媒介隔离
│   ├── 04-subject-playbooks.md               # 分品类实战手册：单人高级感构图、角色设定、三联连续性设定卡、场景四段法、道具单体、氛围图、高定写真
│   ├── 05-master-qa-and-repair.md            # 画师级质检与返修：13 类翻车诊断与手术级修法、正反例逐词拆解、15 项自检清单与 A/B 迭代 SOP
│   └── 06-sref-enum-library.md               # SREF/Profile 分类枚举库：100 条唯一风格枚举（含 9 套 MJ V9 实测卡、52 组画师亲审严选 SREF、29 条经典码与 6 套多码混调配方）
└── Discover_Portable/                        # 离线 MJ SREF 风格参考图库（457 组完整拼图与单图，双击 index.html 离线检索，按 #组号 对应枚举库）
```

## 覆盖风格与能力亮点

- **八大顶级风格体系**：中式美学（宋画工笔/写意水墨/敦煌岩彩/新中式高定/古装实拍/东方神话/中式赛博）、热门 2D 动漫与知名导演风格（新海诚/宫崎骏/今敏/细田守/90s OVA/ufotable/MAPPA/国漫水墨）、热门 3D 与 CG（Arcane 手绘贴图 3D/国漫电影 3D/皮克斯/3A 暗黑神话/手工定格）、日漫、韩漫半厚涂、欧美（法漫 Moebius/美漫/古典油画哥特/A24）、高定插画（水粉/Risograph/时装手绘/刮刀油画）与写实电影写真。
- **六大核心品类实战写法**：高级感角色单人构图、角色基础设定（含影视实拍级左 40% 特写｜中 30% 无脸正面｜右 30% 背面三联连续性设定卡）、场景空间四段法、独立道具设定、意境氛围图（7-2-1 留白法则）、高级质感写真。
- **双模式出图引擎**：
  - **纯提示词模式**：无垃圾质量堆砌词，严格执行媒介隔离与物理光影克制。
  - **SREF / Profile 风格码模式**：内置 **100 条唯一风格枚举**（含 9 套 MJ V9 零垫图实测高定卡、52 组画师逐图亲审严选 SREF、29 条经典核验码与 6 套多码混调配方），自动执行“正文让路原则”防止风格词与风格码打架。

---

## 快速安装与使用

将本仓库克隆至对应 Agent 的 Skills 目录即可自动发现与按需加载：

```bash
# 项目级工作区（Antigravity / 通用 Agent Skills）
git clone https://github.com/liukangjia666/midjourney-art-director.git .agents/skills/midjourney-art-director

# 或全局 Skills 目录（示例）
git clone https://github.com/liukangjia666/midjourney-art-director.git ~/.gemini/config/skills/midjourney-art-director
```

### 常用唤起方式示例
- 纯提示词创作：`帮我写一个中式仙侠漫剧清冷男主的单人高级感构图 MJ 提示词`
- 指定风格枚举直出：`用 DISCOVER_CN_INK_PORTRAIT（清冷淡彩水墨仙侠）生成一个雪梅青衣剑客` 或 `用 V9_COLD_WHITE_GOUACHE_3D（冷白水粉电影）生成一个雪夜执剑角色`
- 自动配 SREF 风格码：`给我写一组雨夜港风胶片写真提示词，带 sref 风格码`
- 影视实拍三联设定卡：`按三联连续性角色设定卡母版，为参考图角色生成 16:9 实拍设定图提示词`
