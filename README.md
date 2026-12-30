# skill-toolbox

中文 | [English](#english)

给 agent 用的「手术包」式 skill 取用手册。它不抄全量 skill 目录，只写三样东西：开工时的取用口令、按常见活儿预配的手术包、长得像的 skill 默认走谁。

## 为什么不是全量目录

agent 的上下文里本来就有一张 skill 一览表（名字 + 一句话）。再抄一遍既费 token 又会过时。真正缺的是接到活儿那一下的判断：先取哪件、按什么顺序、两个像的选哪个。这张纸就补这个。

## 怎么用

把整个目录放进你的 skill 目录即可（DSH 里是在 profile 的 `cordis.patch.yml` 中把所在目录加进 `skill-filesystem.customSkillDirs`）。agent 在开工时先取 `skill-toolbox`，然后按手术包逐个取用真正的 skill。

## 里面有什么

- 取用口令：先扫包 → 先取入口 → 做完一步再取下一件 → 没命中回一览表 → 同一会话不重复取。
- 手术包（按该手册作者的常用活儿预配）：四卡短视频、AE 动效、科研全流程、内容写稿/改稿、PPT/原型/页面。
- 易混裁决表：成片视频走 `ai-sika-video` 还是 `openmontage`、PPT 走 `ppt-master` 还是 `huashu-design` 等。

## 自己改

手术包是私人习惯，不是标准答案。拿它当模板，把包换成你常做的活儿、把裁决换成你会选错的地方。包里的名字必须与你环境里的 skill 列表完全一致。

## 许可

MIT

---

## English

**skill-toolbox** is a "surgical tray" style skill picker for agents. It does not duplicate the full skill catalog; it only holds three things: a short pick-up routine, pre-assembled trays for common jobs, and tie-breakers for confusable skills.

### How to use

Copy this folder into your agent's skills directory (in DSH: add its parent directory to `skill-filesystem.customSkillDirs` in the profile's `cordis.patch.yml`). On a new task, the agent loads `skill-toolbox` first, then loads only the actual skills needed for the current step.

### What's inside

- Pick-up routine: scan the trays → take the entry skill first → take the next one when the current step is done → fall back to the full skill list if no tray matches → never load the same skill twice in one session.
- Five pre-assembled trays (built around the author's own routine): four-card short videos, After Effects motion, Light research pipeline, content writing/editing, and PPT/prototypes/pages.
- A tie-breaker table: e.g. vertical four-card videos → `ai-sika-video`, long narrated videos → `openmontage`; PPT → `ppt-master`, pages/prototypes → `huashu-design`.

### Make it yours

The trays are personal habits, not a standard. Treat this as a template: swap in the jobs you do often and the places you usually pick wrong. Every skill name in a tray must exactly match a skill installed in your environment. The skill names referenced here (`content-psych`, `ai-sika-video`, `laohu-ae`, `light-*`, …) are the author's local skills and are not bundled in this repo.

### License

MIT
