---
name: skill-toolbox
description: 开工先翻的 skill 手术包。接到任务先看这里：写稿改稿、四卡短视频、AE 动效、科研全流程、PPT/设计、读文件等常见活儿已配好取用顺序，也给长得像的 skill 定好默认走谁。不确定该取哪些 skill、或准备同时取两个以上 skill 时，先取它。
---

# skill-toolbox · 开工前的手术包

盒子只放 skill：取用口令 + 按活儿配好的手术包 + 易混裁决。全量目录不抄——系统给的那张 skill 一览表就是总台账；脚本、命令行工具、MCP 不进这个盒子。

## 取用口令

1. 接到任务，先从上到下扫一遍「手术包」的触发句。
2. 命中一包：先取包里的第 1 件（入口），做完再取下一件。一次只取当前这一步要用的，不整包一次性加载。
3. 没命中：到系统 skill 一览表里按任务想 2–3 个候选再取；名字照抄一览表，别凭记忆编。
4. 本会话取过的不再取第二次。取来的 skill 怎么说就怎么做——盒子只定「取谁、什么顺序」。
5. 手术包是近路不是围墙：包里缺什么就回一览表补；和 skill 自己的描述冲突时，以 skill 为准。

## 手术包

### 四卡短视频 / 竖屏成片
触发：做《AI 四张卡》系列、四卡推荐/知识短视频、改一期四卡台词重新出片、做竖版封面。
1. `content-psych` — 先把稿子/选题按四本心理书过一遍
2. `music-vibe-map` — 定配乐类型与音量进出点；拿不准旋律时 `hot-song-classify` 查热歌
3. `ai-sika-video` — 写稿、配音、字幕、逐帧动画、成片
4. 要 AE 动效时转「AE 动效」包：先 `laohu-ae` 查库，再 `after-effects`

### AE 动效
触发：After Effects 项目、翻牌/发牌/逐字标题/转场/粒子、四卡里的动效。
1. `laohu-ae` — 先按画面查九转还魂丹索引，能复用就复用
2. `after-effects` — 真驱动 AE：写脚本、改工程、出片

### 科研全流程
触发：提 idea、写论文、审稿意见、rebuttal、软著、查文献、画论文图、排版、选期刊。
1. `light-orchestrator` — 总控，听它决定当前阶段和该取哪个 `light-*`
2. 常驻：`light-memory-pm`（续跑/交接）、`light-consistency`（改定义后回扫）、`light-research-ethics`（诚信红线）
3. 其他 `light-*` 不凭感觉取：orchestrator 说走到哪一步，再取那一步的（如 `light-idea-critique`、`light-result-analysis`、`light-typesetting`）

### 内容写稿 / 改稿
触发：短视频脚本、口播、标题、评论回复、CTA；改「太绕/不信/不转/没人看/爹味」。
1. `content-psych` — 总控，四副眼镜过一遍
2. 按症状才取对应的单本：`psych-thinking-fast-slow`（太绕、记不住）、`psych-influence`（不信、不动）、`psych-contagious`（不转、不收藏）、`psych-nvc`（爹味、对立）
3. 去 AI 腔、精修表达：`humanizer`
4. 要配乐：`music-vibe-map`

### 做 PPT / 原型 / 页面
触发：PPT、幻灯片、网页、落地页、海报、高保真原型、信息图、设计评审。
1. `ppt-master` — 要做 PPT/PPTX 走它
2. `huashu-design` — 原型、落地页、海报、信息图、HTML/MP4 走它
3. 没定风格的新设计：先 `huashu-design` 出三个方向再审

## 易混裁决

| 看到什么活儿 | 默认取 | 什么时候换 |
|---|---|---|
| 成片视频 | 竖屏四卡 → `ai-sika-video`；长解说/宣传/纪录片 → `openmontage` | 只是剪已有素材，两包都不对，回一览表找 |
| 动效 | 先 `laohu-ae` 再 `after-effects` | 纯网页逐帧动画（非 AE）→ `ai-sika-video` 或 `huashu-design` |
| 设计 | PPT → `ppt-master`；页面/原型/海报/信息图 → `huashu-design`；论文图表 → `light-figure`；架构图/流程图 → `diagram-design` | 要后端的生产级 Web App 不归 `huashu-design` |
| 读一个文件 | `light-file-reading` | 要创建/编辑/渲染 Office → 再取 `office` |
| 找/装/写 skill | 找现成 skill → `find-skills`；装/更新/发布或管理 ClawHub → `clawhub-cli`；写或改自己的 skill → `writing-skills` | 造「某个人/某种思维」的 skill → `huashu-nuwa` |
| 网上搜/读帖子 | `agent-reach` | 自带 web 搜索/抓取能用时先用自带的 |

## 维护

- 系统 skill 一览表是唯一全量目录；盒子不抄。
- 常做的活儿每次都要现挑，就给「手术包」加一包；只在真会选错的地方加「易混裁决」一行。
- 一览表里消失或改名的 skill，就地从盒子里删掉/改名；包里的名字必须和一览表完全一致。
