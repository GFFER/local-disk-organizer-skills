# 本地文件整理专家 · 让硬盘和网盘里的资料，变成人和 AI 都能直接复用的东西

**Local File Organizer — turn the mess on your disk or cloud drive into material that both humans and AI can reuse.**

硬盘、外接盘、网盘里躺着十年的文件。找东西找不到，喂 AI 不敢喂——因为通讯录、证件、合同混在照片和资料里。
这套 skill 让 AI 替你整理：**先把私密的拿出去锁好，再把剩下的分成"是什么、哪年的、能不能复用"，最后建成索引，人和 AI 都能直接取用。**

- **安全**：隐私最先隔离，全程只看文件名、不打开内容；要不要加密由你定
- **能复用**：资料分好类、建成索引，换一个项目、换一个 AI 岗位直接拿来用；放在网盘上，手机、电脑、AI 都能取
- **省时间**：同一个盘只整一次。以后是"找"的时间，不再是"翻"的时间
- **不后悔**：只移动和改名，不删除、不覆盖，每一步都有日志，可以整体回滚

---

## 它怎么工作：一栋四层的别墅

```
        ┌─────────────────────────────┐
  阁楼   │  99 待整理 / 待处理          │  重复包、空壳先堆着，定时清
        ├─────────────────────────────┤
  三层   │  可复用素材索引               │  按"岗位"开窗：编导要的、投资经理要的
        ├─────────────────────────────┤
  二层   │  照片 / 视频 / 文件 / 程序    │  各归各的房间
        ├─────────────────────────────┤
  一层   │  00 整理方案与记录           │  图纸、映射表、日志
        ├─────────────────────────────┤
  地下室 │  01 隐私（文件/照片/视频分开）│  任何 AI 不能进
        └─────────────────────────────┘
```

| 层 | 做什么 | 你得到什么 |
|---|---|---|
| **地下室** | 按文件名、来源识别私密内容，单独隔离；文件、照片、视频分开 | 一份隐私清单（只列路径） |
| **一层** | 只数目录不数文件，几分钟看完结构；算出哪些包是整包重复 | 架构表、可回滚的映射表 |
| **二层** | 每个文件夹名字里写清"是什么"：`照片-20240612-是什么`、`文件-2023-合同` | 打开就知道里面是什么 |
| **三层** | 挑出能复用的东西，建成索引（不复制） | 按岗位取用的素材库 |
| **阁楼** | 重复包、空壳、散件 | 等你拍板，不擅自删 |
| **检查** | 14 项验收 | 检查报告 |

**顺序不能乱**：地下室没建好，上面不开工。否则 AI 每天都在读你的通讯录。

---

## 仓库里有什么

| Skill | 给谁 | 特点 |
|---|---|---|
| [`本地文件整理专家`](skills/本地文件整理专家/SKILL.md) | 已经知道"我想怎么分"的人 | **定向**：自带一套完整分类法和命名规则，问得少，确认框架后说一声就开始 |

中英双语。**带视图和不带视图是同一份 skill**，开工时 AI 问你选哪种。

**同系列的另外两份**

| 仓库 | 给谁 |
|---|---|
| [`human-disk-organizer-skills`](https://github.com/GFFER/human-disk-organizer-skills) | 没想好怎么分的人——**非定向**：AI 一层层问你，答案由你给 |
| `banruo-disk-organizer-skills` | 作者本人的个人版，不公开 |

---

## 照片是怎么分的

先按年份，每年下面五格：

```
照片/
└─ 2024/
   ├─ 照片-精修/   美图类精修照——精修过和没精修的，存法不一样，单独一格
   ├─ 照片-人物/   本人单人照
   ├─ 照片-合影/   家人、朋友合影，按人分组
   ├─ 照片-风景/   没有人头的
   └─ 照片-物品/   东西、道具、室内室外
```

- 一组照片后缀 `-01 -02 -03 -04`
- 手机截图单独放，按年再按用途：聊天记录（只本地存，不上传不分析）/ 博主重点内容（要 OCR）/ 视频画面 / 文字
- **一条最容易搞混、也最要紧的规则**：生活照里的人不进素材；截图里的人进素材。判据是**来源**——生活照是别人的生活，截图是你特意存下来做参考的

---

## 两种模式：能不能"看图"

开工时 AI 会问你选哪种，建议选能看图的。

| | 视图模式（推荐） | 无视图模式 |
|---|---|---|
| 靠什么 | 文件名、元数据 + 看图 + 文字识别 | 只有文件名、路径、大小、时间 |
| 能做 | 按人分组、分风景和物品、判截图类型、读图中文字 | 分来源、分年份、分载体 |
| 做不了 | — | 一切靠画面才能定的判断，进"待确认" |

**视图模式下隐私怎么保护**：地下室的文件永远不看，即使能看图也不看；其余的先压成很小的缩略图再判断，只够分"风景 / 人像 / 文字"，看不清人脸细节，判断完不留存。无视图模式从不猜画面，拿不准的一律进"待确认"，等换了能看图的环境再补。

---

## 快速开始

### WorkBuddy / Claude Code / 任何支持 skill 的 AI

1. 下载本仓库，把 `skills/本地文件整理专家/` 整个文件夹放进 AI 的 skills 目录
   - WorkBuddy：`~/.workbuddy/skills/`
   - Claude Code：`~/.claude/skills/`
2. 对 AI 说一句：

```
帮我整理 E 盘，先整文件，照片先不碰。
```

还没想好怎么分？用非定向版：https://github.com/GFFER/human-disk-organizer-skills

3. AI 先问几个问题（盘在哪、先整哪块、能不能看图、隐私要不要加密），然后出方案，你点头之后才动文件。

### 不用 AI，只想要方法

两份 skill 的正文就是完整的手册：分类判据、九个载体前缀、时间格式、去重算法、防越分越深的三条刹车、踩坑清单。直接照着做也可以。

---

## 命名规则一句话版

```
序号-载体-时间-备注        例：04-文件-2023至2024-合同
```

**九个载体前缀，只有九个**：`文件-` 文档 ｜ `照片-` 实景照 ｜ `图片-` 参考图、生图 ｜ `截图-` ｜ `视频-` ｜ `音频-` ｜ `表-` 数据表 ｜ `包-` 压缩包、安装包 ｜ `码-` 代码

- 书、安装包、提示词库不带时间
- 层级不设上限，但每层只回答一个问题；同层不超过 12 个夹；不足 5 个文件不再往下分
- 不用 emoji，不用 `/ \ : * ? " < > |`
- **不硬塞**：参考盘给的是精髓，不是格子。盘里没有的东西不许造格子

---

## 约定

- **只移动，不删除。** "可清理"的东西一律先进待处理区，删不删你定
- **只改名和目录，不改内容。** 同盘移动零拷贝，不产生双份
- **每一步可回滚。** 映射表记录原路径 → 新路径，可以整体还原
- **方案确认之前不动任何文件**

---

## 路线图

| Skill | 状态 |
|---|---|
| 本地文件整理专家（定向） | 已发布 |
| 全人类网盘整理（非定向） | 已发布 |
| 社媒 APP 聊天记录整理（微信等） | 规划中，与本套搭配使用 |
| AI 应用端产出整理 | 规划中 |

---

## 许可证

[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh) — **署名-非商业性使用 4.0 国际**

任何人都可以**使用、修改、分享**，**不得用于商业用途**。引用请注明出处。

---

# English

## Local File Organizer — turn the mess on your disk or cloud drive into material that both humans and AI can reuse

Ten years of files on a disk or a cloud drive. You cannot find things, and you dare not feed them to an AI because contacts, ID documents and contracts sit among the photos. These skills let an AI organize it for you: **pull the private material out and lock it first, then split the rest by what it is, when it is from and whether it can be reused, and finally build an index that both humans and AI can draw from.**

- **Safe** — privacy is isolated first, by file name only; nothing is opened; encryption is your call
- **Reusable** — classified and indexed, the material serves the next project or the next AI role directly; on a cloud drive, phone, computer and AI all reach it
- **Time-saving** — organize a disk once; from then on it is finding, not digging
- **Regret-free** — moves and renames only; nothing deleted or overwritten; every step logged and reversible

### The four-floor house

Basement (privacy, split into files / photos / videos — no AI enters) → first floor (inventory, dedupe, big blocks) → second floor (photos / videos / files / code, each folder name says what it is) → third floor (a reuse index with one window per role) → attic (duplicates, empty shells, loose items — parked, never deleted without you). **The order is fixed**: nothing above starts before the basement is built.

### What is in this repo

| Skill | For | Style |
|---|---|---|
| [`本地文件整理专家`](skills/本地文件整理专家/SKILL.md) | people who already know how they want things split | **directed**: a complete classification and naming system; few questions, starts once you confirm the frame |

Bilingual (Chinese and English). **Vision and no-vision are one skill** — the AI asks which mode you want at the start.

**Related editions**

| Repo | For |
|---|---|
| [`human-disk-organizer-skills`](https://github.com/GFFER/human-disk-organizer-skills) | people who have not decided — **non-directed**: the AI asks layer by layer, you supply the answers |
| `banruo-disk-organizer-skills` | the author's personal edition, not public |

### Quick start

1. Copy a folder from `skills/` into your AI's skills directory (`~/.workbuddy/skills/`, `~/.claude/skills/`, …).
2. Say: "Organize drive E, files first, don't touch the photos" — or "I don't know how to classify this, ask me layer by layer."
3. The AI asks a few questions (where is the disk, where to start, can it see images, encrypt the privacy area?), proposes a plan, and moves nothing until you approve it.

### Naming in one line

`number-carrier-date-note`, e.g. `04-docs-2023to2024-contracts`. Nine carrier prefixes only: 文件- (document), 照片- (photo), 图片- (image), 截图- (screenshot), 视频- (video), 音频- (audio), 表- (table), 包- (archive), 码- (code). Books, installers and prompt libraries carry no date. No emoji. Never force-fit: a reference disk offers the essence, not the slots.

### Promises

Moves only, never deletes · names and folders only, never content · every step reversible · nothing moves before the plan is confirmed.

### Roadmap

Directed organizer — released · Non-directed organizer — released · Messenger chat-history organizer — planned · AI-app output organizer — planned.

### License

[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) — use, modify and share freely; **no commercial use**.
