---
name: 本地文件整理专家
description: "整理本地硬盘、外置盘、网盘上的历史文件：盘点→隐私先行→去重→分层分类→载体前缀命名→建 Obsidian 可复用素材索引（只建索引）→检查，全程可回滚。开工先选视图模式或无视图模式。Use when the user asks 整理硬盘 / 整理备份盘 / 文件分类 / 加前缀 / 建素材索引 / 按岗位整理素材 / organize disk / archive / classify files. NOT for 正在被程序使用的目录、社媒聊天记录备份、删除文件。"
description_zh: "定向整理（已有一套固定分类法）：盘点→隐私先行→去重→分层分类→载体前缀命名→建 Obsidian 可复用素材索引→检查，全程可回滚。视图/无视图模式开工时选。"
description_en: "Reorganize historical files on local, external and cloud disks: inventory, privacy first, dedupe, layered classification, carrier-prefix naming, an Obsidian reuse index (index only), checks, fully reversible. Vision or no-vision mode is chosen at the start. Not for directories in use by programs, messenger chat backups, or deleting files."
version: 3.0.0
display_name: "本地文件整理专家（通用·定向）"
display_name_en: "Local File Organizer (General, directed)"
---
# 本地文件整理专家


> 本文件是**方法**（菜谱）。个人习惯不写在这里，写在对应的个人版 skill 里（口味卡）。

---

## 一、做什么 / 不做什么

**做**：本地盘、外置盘、网盘上"一堆历史文件"的重排——盘点、隐私隔离、去重、分层分类、载体命名、建 Obsidian 可复用素材索引，全程可回滚。

**不做**：

| 不做 | 原因 |
|---|---|
| 正在被程序使用的目录（AI 应用端在用的文件） | 路径一变程序就找不到 |
| 社媒 APP 聊天记录备份 | 另一套逻辑，单独做 |
| 删除文件 | 只移到待处理区，删不删由用户定 |
| 未经用户确认的移动 | 先出方案，确认后执行 |
| 格式转换 | 不是整理的事 |

**一句话**：只碰"安静的文件"。

---

## 二、三条总原则

```
        ┌─────────────────────────────┐
  阁楼   │  99-待整理和待处理           │  先堆着，定时清
        ├─────────────────────────────┤
  三层   │  Obsidian 可复用素材库（索引）│  按岗位开窗
        ├─────────────────────────────┤
  二层   │  照片 / 视频 / 文件 / 程序    │  各归各的房间
        ├─────────────────────────────┤
  一层   │  00-整理方案与记录           │  图纸
        ├─────────────────────────────┤
  地下室 │  01-隐私（文件/照片/视频分开）│  任何人不能进
        └─────────────────────────────┘
```

1. **地下室先建**。隐私没隔离完，上面不许开工。
2. **同一块盘，几种读法**。文件系统里按载体分（照片是照片、文件是文件）；进了 Obsidian，可以按岗位重新组一遍。
3. **整理不动内容**。只改目录和名字，不删不覆盖；同盘移动，全程留日志可回滚。

---

## 三、开工前先问（只问这几项，不许多问）

| 要问的 | 必需 | 说明 |
|---|---|---|
| 盘路径 | 是 | |
| 参考盘（可选） | 否 | 学它的**分层规律和命名规律**，不抄它的类目 |
| 不动清单 | 是 | 哪些目录不能碰 |
| 用哪种模式 | 是 | 视图模式还是无视图模式，见第六节。**建议视图模式**，由用户选 |
| 隐私词表 | 是 | 先给第十二节的默认参考，用户增补后再开工 |
| 隐私要不要加密 | 是 | 问用户。要就给地下室加密，**不加密就不加密**，不替用户决定 |
| 网盘 | 是 | 问："要不要连网盘一起整？用哪家？"网盘不能同盘移动、路径长度有限、同步客户端会占着文件——差异让用户自己选怎么处理 |
| 岗位清单 | 第三层再问 | 见 7.4 |

**本版能力已定**：见第六节。

---

## 四、第一层：搭框架

**顺序不能乱**：盘点 → 隐私 → 去重 → 分大块 → Obsidian 占位。

### 4.1 盘点（只读，不动）

- 看结构**只数目录不数文件**：`find <盘根> -type d`。实测 7.9 万个目录 3 分 46 秒；数文件要 35 分钟，没必要。
- 需要文件级数据（体积、扩展名）才跑 `find -type f -printf "%s\t%p\n"`，必须后台跑、结果写文件、**重活串行**。
- 出三张表：各块目录数、各块扩展名分布、伴生垃圾占比（`._*`、`.DS_Store`、`__pycache__`）。
- 目录超过 6 层的标出来。

```bash
cd "<盘根>"
find . -type d 2>/dev/null | wc -l

# 表：各顶层目录数
find . -mindepth 2 -type d 2>/dev/null | awk -F/ '{c[$2]++}END{for(k in c)print c[k]"\t"k}' | sort -rn
```

### 4.2 隐私先行——建地下室

**怎么识别（不看内容）**

| 手段 | 用什么 |
|---|---|
| 名字 | 文件名、目录名命中隐私词表 |
| 来源 | 哪个 APP 导出的、哪个备份包里的 |
| 元数据 | 只有文件属性，不开图、不缩略图、不 OCR |

**三条纪律**

1. 只看名字，不开内容。即使有图像识别能力，地下室里的东西也不看。
2. 拿不准的宁可放地下室。判不了的进 `待确认`，不进 Obsidian。
3. 地下室分五间，不能一锅端：

```
01-隐私-禁止浏览/
├─ 隐私-核心-账号密码与通讯录/    ← 最里面，将来加密
├─ 隐私-文件/                     证件、合同、客户清单
├─ 隐私-照片/                     不开、不缩略
├─ 隐私-视频/
└─ 隐私-待确认/                   拿不准的，等用户点头
```

### 4.3 去重

- 判重键：文件名 + 大小（不用哈希，太慢）。
- 整包算**独有率**：0–2% 的整包重复，**不拆**，整包进 99。独有率 50% 以上有独立价值，要拆开看；20–50% 逐子目录判。
- 这是整个流程里最省力的一刀：200 GB 的重复包独有率 0% 的话，不用花时间拆。

```bash
# 各备份世代的独有率
awk -F'\t' 'NR==FNR{base[$0]=1;next}
 {n=split($2,a,"/"); g=a[2]; tot[g]++; if(!($0 in base)) uniq[g]++}
 END{for(g in tot) printf "%-45s %6d/%6d  独有率 %.0f%%\n", g, uniq[g]+0, tot[g], (uniq[g]+0)*100/tot[g]}' base.tsv gen.tsv
```

### 4.4 分大块

**槽位固定，顺序可调，槽位不删**：

| 槽位 | 装什么 |
|---|---|
| `00` 整理方案与记录 | 规则、映射表、日志、架构表 |
| `01` 隐私 | 地下室 |
| 文件 | 工作作品、知识资料、**程序代码**（放文件下，不单占顶层）、素材资产、软件安装、系统备份、其他 |
| 照片 | 个人生活照、工作证件名片合影、非生活非工作 |
| 视频 | 生活、AI 产出、录制 |
| 社媒备份 | 原始包，占位不动（本 skill 不碰） |
| AI 应用端产出 | 正在用的，占位不动 |
| `99` 待整理和待处理 | 见 4.5 |
| Obsidian 可复用素材库 | 第三层做 |

**编号风格二选一，用到底**：`00–99 数字` 或 `一、二、三 中文序号`。**已有的结构不迁**，换盘才选新风格。

### 4.5 99 里分五格

```
99-待整理和待处理/
├─ 重复文件-含不能删的/     现在不动
├─ 已清空的/
├─ 空壳-待清理/             清之前先查有没有漏网的
├─ 散件-待看/
└─ 待整理的文件/            ← 过期的 AI 应用端产出放这儿，定时清
```

**第一层交付物**：架构表 CSV（全深度目录 + 前 3 层摘要）、映射表 CSV（原路径 → 当前路径，可回滚）、隐私清单（只列路径）、重复包清单与独有率。

---

## 五、第二层：每个大块里怎么分

**前提**：照片是不是都找出来了、视频是不是都分开了。前提没满足不进第二层。

**通用做法**：每个大块里**先按来源分，再按内容分**。来源能确定（拍的 / 截的 / 下载的 / 生成的），内容判断成本高。先把能确定的做完。

### 5.1 照片

**先按年份，每年下面分五格**：

```
照片/
├─ <年份>/
│   ├─ 照片-精修/            美图类精修照。单独一格——精修过和没精修的，存法不一样
│   ├─ 照片-人物/            本人单人照
│   ├─ 照片-合影/            家人、朋友合影，按人分组      ← 以上三格不做素材
│   ├─ 照片-风景/            没有人头的                     ← 可做素材
│   └─ 照片-物品/            东西、道具、室内室外           ← 可做素材
│        └─ 按地点 排
├─ 图片-工作证件名片合影/       证件进地下室，名片进作品
└─ 图片-非生活非工作/           生图、审美参考、logo 图集
```

- **排列**：先按年份，再按拍摄地点。年份取拍摄时间，地点取 GPS 反查城市。
- **命名**：`照片-时间-是什么`。一组照片后缀 `-01` `-02` `-03` `-04`。
- **精修照为什么单列**：精修过的和原片是两张不同的照片，女孩子要找的是精修那张。混在一起就找不到。

### 5.2 截图与下载图（从相册里摘出来）

**统一放一个夹，先按年，再按用途**：

```
手机截图/
└─ <年份>/
    ├─ 截图-聊天记录/          聊天记录截图 → 本地静存，不上传、不分析
    ├─ 截图-博主重点内容/       同一博主同一内容的重点截图 → 要 OCR、要进条目表
    ├─ 截图-视频画面/           短视频平台截图
    │     ├─ 带人头或头像的     → 图生视频参考
    │     └─ 漂亮风景的        → 风景参考
    ├─ 截图-文字/              生活经验、要记住的东西；区分批量 / 单张
    ├─ 图片-头像/              只有一个头像 → 生图素材参考
    └─ 截图-未分类/            分不出的先放这儿，以后再看
```

> 精修自拍不在这里，见 5.1 的 `照片-精修`。

**截图的去向**：

| 截图类型 | 去哪 | 要不要分析 |
|---|---|---|
| 聊天记录截图 | 只进本地文件库 | 不 |
| 博主重点内容截图 | OCR 成条目 → 条目表 | 要：哪个博主、写了什么 |
| 生活经验文字截图 | OCR 成条目 | 要：文字内容、重点、保留原因 |
| 知识类套图 | 按套整体保留，不拆散 | 要，但成套 |
| 视频画面截图、头像 | Obsidian 素材索引 | 作为生图 / 生视频参考 |

### 5.3 视频

```
视频/
├─ 视频-生活/           不做参考
├─ 视频-AI产出/         是产出，分段产出留作成片库
└─ 视频-录制/           屏幕录制、教程录屏
```

### 5.4 文件

```
文件/
├─ 工作作品/       做完 / 没做完 / 只是参考的 / 已过时
├─ 知识资料/       书籍按图书馆分类法
├─ 程序代码/       一个项目一个夹；第三方源码、依赖目录分开
├─ 素材资产/       3D 资产、参考图
├─ 软件安装/       按系统 / 开发环境各一夹
├─ 系统备份/
└─ 其他/
```

**工作作品分到哪一步为止**：做到"做完 / 没做完 / 参考 / 过时"四分，再按用户自己的行业板块粗分一层就停。**不替用户发明行业分类**——同一份作品可能属于两个行业，文件系统只能放一处，行业维度交给第三层的岗位库。用户有自己的板块清单就用用户的。

### 5.5 待处理

| 格子 | 动作 |
|---|---|
| 重复文件 | 现在不动 |
| 已清空 / 空壳 | 先查有没有漏网的再清（实测"空壳"里查出过 409 张没归位的手机照片） |
| 散件 | 逐件看，归位的归位，无家的进 `散件-待看` |

---

## 六、两种模式：视图模式 / 无视图模式（开工时先问用户选）

**问法**：「这台机器能不能看图？**建议开**。看不到图也能整，只是靠画面才能定的那部分要进"待确认"。」由用户选，不替用户定。

**先自检能力**：

```bash
command -v exiftool   # 有 → 能读拍摄时间和 GPS；没有 → 用文件名和修改时间
```

有没有视觉模型、有没有 OCR，按当前 AI 环境的实际情况声明。

| | 视图模式（推荐） | 无视图模式 |
|---|---|---|
| 靠什么 | 文件名、路径、元数据 **+ 看图 + OCR** | 只有文件名、路径、大小、扩展名、时间 |
| 能做 | 认人按人分组、判有没有人头、分风景 / 室内 / 物品、判截图类型、读文字 | 分来源、分年份、分载体 |
| 做不了 | — | 一切靠画面才能定的判断 |

### 视图模式怎么保护隐私

1. **地下室里的东西永远不看**，即使能看图也不看。
2. **先压小再看**：把图缩成很小的缩略图再判断，只够分辨"风景 / 人像 / 文字"，看不清人脸细节；判断完不留存缩略图。
3. **先筛后看**：先用文件名和元数据筛，筛不动的才看。
4. **只记结论**：看过的图把 `路径 → 判定 → 依据` 写进清单，不存图。
5. **拿不准进待确认**，不硬判。

| 判断 | 怎么做 | 用在 |
|---|---|---|
| 人物分组 | 看图认人，按人建夹 | 5.1 |
| 画面有没有人头 | 画面里有没有可识别的人 | 素材入库 |
| 风景 / 室内 / 室外 / 物品 | 画面主体 | 照片-风景、照片-物品 |
| 截图是哪一类 | 读图判断是聊天记录 / 视频画面 / 文字 | 5.2 |
| 文字识别 | OCR 出文字 | 条目表 |

### 无视图模式的替代办法

**纪律只有一条：不猜画面。**

| 想做的判断 | 替代办法 | 做不了的怎么办 |
|---|---|---|
| 人物分组 | 按来源文件夹 + 文件名里的人名关键词 | → `待确认-按人` |
| 画面有没有人头 | 做不到 | **全部按来源判**：生活照整支不进素材；截图按来源整批进候选 |
| 风景 / 室内 / 物品 | 用 GPS、来源夹名（旅行 / 家 / 工程） | 判不了的按时间排 |
| 是不是截图 | 分辨率等于屏幕尺寸、无拍摄机型、文件名含 截屏 / Screenshot | 判不了的留在原处 |
| 截图是哪一类 | 看来源夹和文件名 | → `截图-未分类` |
| 文字识别 | 做不到 | 条目表只列路径，等有 OCR 的环境再补 |

无视图模式另外三条：
1. 凡是靠画面才能定的，一律进 `待确认`，在 README 里列一张"需要看图才能做完的清单"。
2. README 顶部写明：本盘是**无视图模式**整理的，哪些没做。
3. 素材入库按来源整批判，不逐张判。
4. 等有了图像识别的环境，回来把 `待确认` 补一遍。

### 两种模式共用的一条

**生活照里的人不进素材；截图里的人进素材。** 判据是**来源**（拍的还是截的），不是画面。生活照是别人的生活，截图是用户特意存下来做参考的。

---

## 七、第三层：Obsidian 可复用素材库（只建索引）

**目标**：把盘上"可以给 AI 各岗位用"的东西挑出来，**建索引**挂进一个与原盘隔离的 Obsidian 库，按岗位开窗。**不复制素材**（文件留在原盘，库里是链接和笔记；只有很小的素材才允许复制）。

### 7.1 建库（每块盘一个）

```
Obsidian可复用素材库-<盘名>/
├─ 00-入库规则.md          什么能进、什么不能进
├─ attachment/             索引：每个夹里是 md 链接，指向原盘素材
│   ├─ 图片-参考图-人物与头像/
│   ├─ 图片-参考图-环境场景/
│   ├─ 图片-头像-生图参考/
│   ├─ 视频-短剧素材/
│   ├─ 截图-视频画面/
│   └─ 未分配/
├─ 岗位/                  每个岗位一个夹，里面是索引笔记
└─ 条目库/                 截图 OCR 出来的条目
```

### 7.2 什么能进库

| 能进 | 不能进 |
|---|---|
| 风景、室内、室外、物品（不带人头） | 本人、家人、朋友的生活照 |
| 环境照、道具照 | 证件、合同、通讯录、任何地下室里的东西 |
| 参考图、插画、设计稿 | 聊天记录截图（本地存就行） |
| 生图、视频片段 | 含姓名、电话、账号、金额的（或脱敏后才进） |
| **截图里**带人头的 | 只对某一个客户有用的东西 |
| 头像 | |

### 7.3 站在 AI 的角度评一遍

对每个候选问四个问题：

1. 换个项目还能用吗？（能 → 进；只对某个客户有用 → 不进）
2. 里面有能认出具体人的脸吗？（生活照且有 → 不进；无视图模式下生活照整支不进）
3. 里面有姓名、电话、账号、金额吗？（有 → 不进，或脱敏后进）
4. 它对应哪个岗位？（答不上 → `未分配`）

**复用等级**（贴在每个包上）

| 级 | 含义 | 举例 |
|---|---|---|
| R1 生产原料 | 能直接喂 AI，换主体即可复用 | 提示词库、方案模版、方法论 |
| R2 案例参考 | 完整结构，换数据可套 | 申报书、立项书、规划图 |
| R3 灵感触发 | 图、视频、审美参考 | 参考图、生图、成片 |
| R4 只存不产 | 锁起来 | 证照、合同、隐私 |

### 7.4 岗位库怎么来（不预先内置岗位名）

AI 本身知道全人类各行各业的岗位，所以 skill 里**不写具体岗位名**，每次为当前用户现场生成：

1. **生成与确认**：先看完全局（第一、二层做完，素材有什么数清楚），再根据盘里的东西和用户资料，生成一份岗位清单给用户看。用户确认，这份清单就定下。
2. **个性化补充**：从用户的信息里读出偏好，加上几个必要岗位；用户自己也可以加。
3. **不固定的举例**：像"图生视频"这类参考素材，无论用户岗位是什么，都要留。广告、编剧、电影、短剧创作这些岗位**不是固定的**——用户是做这个的才有，不是就没有。
4. **要不要把全行业岗位清单也存进知识库当参考**：列出来给用户看，由用户决定。
5. **最终**：全局看完后，生成一份用户能接受的岗位库，之后就用那一份。

### 7.5 索引怎么做

- 每条素材一行：原盘绝对路径 → 入库分类 → 岗位 → 复用等级。
- `attachment/<分类>/` 里放索引笔记，笔记里用链接指向原盘文件；不搬文件。
- `岗位/<岗位名>/` 里是索引笔记，链到 attachment 里的索引。
- 映射表追加一段，索引可整体撤销。

### 7.6 三个 Agent 的分工

| Agent | 干什么 |
|---|---|
| 整理 Agent | 跑第一、二层，产出架构表、映射表、隐私清单 |
| 库管理 Agent | 跑第三层，按入库规则建索引 |
| 岗位 Agent | 从库里找自己岗位要的东西 |

**第三层交付物**：入库索引 CSV、岗位索引笔记、条目表。

---

## 八、第四层：做完检查

每层做完过一遍，四层全做完总查一遍。

| # | 检查项 | 怎么验 |
|---|---|---|
| 1 | 地下室建全了吗 | 隐私清单每条都进了 `01`；Obsidian 库里搜不到任何隐私路径 |
| 2 | 照片都找出来了吗 | 全盘按扩展名搜图，和照片块数量对得上 |
| 3 | 视频都分开了吗 | 同上 |
| 4 | 截图和生活照分开了吗 | 截图夹里没有相机原图 |
| 5 | 不动目录动了吗 | 对比整理前后路径，必须一致 |
| 6 | 每个夹有载体前缀吗 | 第 2 层起，第一个词是 9 个前缀之一 |
| 7 | 没带时间的合理吗 | 书、安装包、提示词不带；其余要带 |
| 8 | 没有 emoji 和非法字符 | `/ \ : * ? " < > |` 和 emoji 全搜一遍 |
| 9 | 重复包还在原地吗 | 99 里的数量和独有率清单一致 |
| 10 | 能回滚吗 | 映射表每条反向执行能还原 |
| 11 | 架构表和磁盘一致吗 | 抽 20 条路径 `ls`，全部存在 |
| 12 | 层级没失控吗 | 没有只含一个子夹的叶子层；同层不超过 12 个夹；不足 5 个文件的夹没再往下分 |
| 13 | 模式写明了吗 | 无视图模式的，README 顶部已写明，`待确认` 里的东西已列成清单 |
| 14 | 加密按用户说的做了吗 | 要加密的已加密；没要的没加 |

---

## 九、命名规则

### 9.1 格式

```
序号-载体-时间-备注
```

**九个载体前缀（只有九个）**

| 前缀 | 装什么 | 怎么判 |
|---|---|---|
| `文件-` | 文档 | 打开能读字 |
| `照片-` | 实景照 | 有拍摄信息、相机/手机原图 |
| `图片-` | 参考图、设计图、生图 | 无拍摄时间、来源是下载或生成 |
| `截图-` | 屏幕截图 | 分辨率等于屏幕、无机型 |
| `视频-` | 能播 | |
| `音频-` | 能听 | |
| `表-` | 数据表 | 有行列数据 |
| `包-` | 压缩包、安装包 | 要解压或要装 |
| `码-` | 代码 | 有 package.json / .git / venv |

**混合内容按占多数写**，其余在 README 注明。第 2 层起强制。

### 9.2 时间

`2014` 单年 ｜ `2014至2024` 区间 ｜ `201406` 年月 ｜ `20140612` 到天（照片用）
**不带时间**：书、安装包（版本号自带）、提示词库、长期有效的方法论、分类索引。

### 9.3 层级：不设上限，但每层只回答一个问题

```
第1层  哪个大类？
第2层  哪个项目/主题？
第3层  哪一部分？
第4层  什么载体？
```

**三条刹车**

1. 叶子层不准只有一个子夹——合并掉。
2. 同一层不超过 12 个夹——超过说明混了两个维度。
3. 少于 5 个文件不再往下分。

### 9.4 禁用字符

`/ \ : * ? " < > |` 和 **emoji**。跨系统同步、命令行、Obsidian 路径都会出问题。

### 9.5 不硬塞

参考盘给的是**精髓**，不是格子。目标盘没有的东西不许造格子；有的、参考盘没有的，自己新建类。判据是**包内扩展名分布和子目录名**，不是包名。

---

## 十、落地执行

### 10.1 安全移动（自动建父目录 + 冲突跳过 + 写日志）

```bash
LOG="00-整理方案与记录/移动日志_$(date +%Y%m%d).tsv"
rn(){ mkdir -p "$(dirname "$2")"
      if [ -e "$2" ]; then echo "冲突跳过: $2"
      elif [ ! -e "$1" ]; then echo "缺: $1"
      else mv "$1" "$2" && printf "%s\t%s\t已移\n" "$PWD/$1" "$PWD/$2" >> "$LOG"; fi; }
```

### 10.2 目录被占用时的绕过

症状：`mv` 报 `Permission denied`，但目录可写、父目录可建。原因是有程序占着目录句柄。
绕过：不改名，改成"新建目标 + 平移内容 + 删空壳"。

```bash
flatten_move(){ o="$1"; parent="$2"; name="$(basename "$o")"; n="$parent/$name"; mkdir -p "$n"; c=0
  while IFS= read -r f; do mv "$f" "$n/" 2>/dev/null && c=$((c+1)); done < <(find "$o" -mindepth 1 -maxdepth 1)
  left=$(find "$o" -mindepth 1 | wc -l); [ "$left" -eq 0 ] && rmdir "$o" 2>/dev/null
  printf "%s\t%s\t平移内容-%d项-剩余%d\n" "$o" "$n" "$c" "$left" >> "$LOG"; }
```

### 10.3 不要做的事

- 不用复制——同盘 `mv` 是零拷贝。
- 不删任何文件——"可清理"的先进 99。
- 不逐个读文件内容改名，只改层级、前缀、时间。
- 不动代码依赖内部（node_modules、venv）、不动安装包内部。
- 不用 `du -sh`（大盘上会超时），体积从 `find -printf "%s"` 清单用 awk 算。
- 不在 awk 里用正则处理路径，用 `substr()`；处理 TSV 必须写 `BEGIN{FS="\t"}`。

### 10.4 踩坑清单

| # | 坑 | 解法 |
|---|---|---|
| 1 | 并发跑两个 find，两个都慢 | 重活串行 |
| 2 | `._` 资源叉当图片统计，数量翻倍 | 统计前排除 `._*` `.DS_Store` |
| 3 | 父目录没建，mv 失败 | `mkdir -p "$(dirname "$2")"` |
| 4 | 目录被占用 | 10.2 的绕过 |
| 5 | 夹名骗人（"提示词库"里全是截图） | 先看扩展名分布，再看子目录名 |
| 6 | 体积当价值 | 用 R1–R4 分级，不看 GB |
| 7 | 一次想做完，中断后不知道做到哪 | 分批 + 每批日志 + 断点续跑 |
| 8 | 方案写完不落地 | 方案确认后立即改磁盘，让用户能核对 |
| 9 | 只扫前 3 层就交差 | 架构表要能看全深度 |

---

## 十一、交付物

| 交付物 | 放哪 |
|---|---|
| README-整理说明.md（用途、现状、整理顺序、注意细节、回滚、待办） | 盘根 |
| 架构表 CSV（全深度 + 前 3 层摘要） | `00` |
| 映射表 CSV（原路径 → 当前路径） | `00` |
| 移动日志、改名日志 | `00` |
| 隐私清单（只列路径） | `00` |
| 重复包清单与独有率 | `00` |
| 入库索引 CSV、岗位索引笔记、条目表 | Obsidian 素材库 |
| 检查报告 | `00` |

---

## 十二、隐私关键词参考表（默认参考，请用户增补）

**用法**：先把这张表给用户看，让用户按自己的语言和情况增补，增补完再开工。

| 类别 | 例词（各语言都要列） |
|---|---|
| 证件 | 身份证、护照、户口、驾照、社保、签证、ID、passport |
| 账号密码 | 密码、账号、登录、账号表、password、account |
| 财务 | 银行卡、流水、工资、报税、发票、银行、bank、salary、invoice |
| 通讯录 | 联系人、通讯录、客户名单、contacts |
| 合同 | 合同、协议、投资协议、contract |
| 学业 | 成绩单、学籍、毕业证、transcript、diploma |
| 医疗 | 病历、体检、处方、medical |
| 私密影像 | 私密照、私密视频 |
| 他人事务 | 替别人办的事、别人的材料 |

**注意**：关键词只用来**搬**，不用来**看**。命中了就整包进地下室，不打开核对。
---

# Local File Organizer (English)

> This file is the **method** (the recipe). Personal habits never go here; they live in a personal companion skill.

## 1. Scope

**Does**: reorganize "a pile of historical files" on local disks, external drives and cloud drives — inventory, privacy isolation, dedupe, layered classification, carrier naming, an Obsidian reuse index, fully reversible.

**Does not**: directories in use by programs (AI app working files); social-messenger chat backups; deleting files; moving anything before the user confirms; format conversion.

**One line**: only touch "quiet files".

## 2. Three principles

1. **Build the basement first.** Nothing above starts until privacy is isolated.
2. **One disk, several readings.** The file system is split by carrier; Obsidian can regroup by role.
3. **Reorganizing never changes content.** Only folders and names change; nothing is deleted or overwritten; same-disk moves; every step logged and reversible.

```
Attic     99 to-organize / to-process      park here, clean periodically
3rd floor Obsidian reuse library (index)   one window per role
2nd floor photos / videos / files / code    each in its own room
1st floor 00 plans-and-records              the blueprints
Basement  01 privacy (files / photos / videos kept apart)  nobody enters
```

## 3. Ask before starting (only these)

| Ask | Required | Notes |
|---|---|---|
| Disk path | yes | |
| Reference disk | no | Learn its **layering and naming logic**; never copy its categories |
| Do-not-touch list | yes | |
| Mode | yes | vision or no-vision, see §6. **Vision is recommended**; the user chooses |
| Privacy keyword list | yes | Show the default list in §12; the user adds to it before work starts |
| Encrypt the privacy area? | yes | Ask. Encrypt if wanted; **if not, don't** — never decide for the user |
| Cloud drive | yes | Ask "also a cloud drive? which one?" Cloud drives cannot do same-disk moves, have path-length limits and sync clients hold files — let the user choose how to handle the differences |
| Role list | layer 3 only | see 7.4 |

**This edition's capability is fixed**: see §6.

## 4. Layer 1 — build the frame

**Order is fixed**: inventory → privacy → dedupe → big blocks → Obsidian placeholder.

**4.1 Inventory (read-only).** To see structure, count **directories only**: `find <root> -type d` (79,000 dirs in under 4 minutes; counting files takes 35). Run file-level scans (`find -type f -printf "%s\t%p\n"`) only when you need sizes or extensions — in background, to a file, **one heavy job at a time**. Produce three tables: dirs per block, extensions per block, junk share (`._*`, `.DS_Store`, `__pycache__`). Flag anything deeper than 6 levels.

**4.2 Privacy first — the basement.** Identify by **names** (keyword hit), **origin** (which app exported it, which backup) and **metadata** only. Never open, thumbnail or OCR. Rules: (1) look at names only — even with vision, basement contents are never viewed; (2) when unsure, it goes to the basement — to `待确认` (to-confirm), never into Obsidian; (3) the basement has five rooms, not one pile:

```
01-privacy-no-browsing/
├─ privacy-core-passwords-and-contacts/   innermost, encrypt later
├─ privacy-files/        IDs, contracts, client lists
├─ privacy-photos/       never opened, never thumbnailed
├─ privacy-videos/
└─ privacy-to-confirm/   unsure items, wait for the user's nod
```

**4.3 Dedupe.** Key = filename + size (no hashing). Compute a package's **unique rate**: 0–2% means the whole package is a duplicate — do not split it, send it to 99. Above 50% it has independent value and must be examined; 20–50% judge per subfolder. This is the cheapest decision in the whole flow.

```bash
awk -F'\t' 'NR==FNR{base[$0]=1;next}
 {n=split($2,a,"/"); g=a[2]; tot[g]++; if(!($0 in base)) uniq[g]++}
 END{for(g in tot) printf "%-45s %6d/%6d  unique %.0f%%\n", g, uniq[g]+0, tot[g], (uniq[g]+0)*100/tot[g]}' base.tsv gen.tsv
```

**4.4 Big blocks.** Slots are fixed; order may change; slots are never deleted:

| Slot | Holds |
|---|---|
| `00` plans and records | rules, mapping table, logs, architecture table |
| `01` privacy | the basement |
| Files | work, knowledge, **code (under Files, not top-level)**, assets, installers, system backups, other |
| Photos | personal life, work IDs/cards/group shots, neither-life-nor-work |
| Videos | life, AI output, recordings |
| Social backups | raw packages, placeholder only — not handled here |
| AI app output | in use, placeholder only |
| `99` to-organize | see 4.5 |
| Obsidian reuse library | layer 3 |

**Numbering style: pick one and keep it** — `00–99 digits` or `Chinese numerals`. **Existing structures are never migrated**; choose a style only for a new disk.

**4.5 Five bins inside 99.**

```
99-to-organize/
├─ duplicates-keep/        leave alone for now
├─ emptied/
├─ empty-shells/           check for strays before clearing
├─ loose-items/
└─ files-to-organize/      ← expired AI-app output lands here, cleaned on a schedule
```

**Layer 1 deliverables**: architecture table CSV (full depth + 3-level summary), mapping table CSV (old path → current path, reversible), privacy list (paths only), duplicate list with unique rates.

## 5. Layer 2 — inside each block

**Precondition**: all photos found, all videos separated. Otherwise stay in layer 1.

**General rule**: **by origin first, then by content.** Origin is cheap (shot / screenshotted / downloaded / generated); content is expensive. Do the certain things first.

**5.1 Photos — by year first, then five slots per year**

```
photos/
├─ <year>/
│   ├─ retouched/      editor-retouched selfies. Their own slot — retouched and unretouched photos are stored differently
│   ├─ person/         the user alone
│   ├─ group-shots/    family and friends, grouped per person      ← these three never become material
│   ├─ scenery/        no heads                                        ← reusable
│   └─ objects/        things, props, indoor, outdoor                 ← reusable
│        └─ by place
├─ work-IDs-cards-group-shots/   IDs go to the basement, cards to portfolio
└─ neither-life-nor-work/        generated images, aesthetic refs, logo sets
```

Arrange by **year first, then place**. Name `photo-date-what`; a set gets `-01 -02 -03 -04`. Retouched photos get their own slot because a retouched photo and the original are two different pictures — the one being looked for is the retouched one.

**5.2 Screenshots and downloaded images** (pulled out of the camera roll). One folder, **by year first, then by purpose**:

```
screenshots/
└─ <year>/
   ├─ chat-records/        stored locally only — never uploaded, never analyzed
   ├─ creator-highlights/  key screenshots of one creator → OCR into entries
   ├─ video-frames/        short-video app frames
   │     ├─ with faces/heads   → image-to-video reference
   │     └─ scenery            → scenery reference
   ├─ text/                life notes, things to remember; batch vs single
   ├─ avatars/             a lone avatar → generation reference
   └─ unsorted/            what cannot be classified yet
```

Retouched selfies do not go here — see `retouched/` in 5.1.

| Screenshot type | Where | Analyze? |
|---|---|---|
| Chat records | local library only | no |
| Creator highlights | OCR into the entry table | yes: who, what they said |
| Life-notes text | OCR into entries | yes: content, key point, why kept |
| Knowledge image sets | kept whole, never split | yes, as a set |
| Video frames, avatars | Obsidian reuse index | as generation reference |

**5.3 Videos**: `life` (not reference) / `AI output` (product; segments feed a future cut library) / `recordings` (screen, tutorials).

**5.4 Files**

```
files/
├─ work/          finished / unfinished / reference-only / obsolete
├─ knowledge/      books by library classification
├─ code/           one folder per project; third-party source and dependency dirs apart
├─ assets/         3D assets, reference images
├─ installers/     one folder per OS / dev environment
├─ system-backups/
└─ other/
```

**How far to split work**: stop at "finished / unfinished / reference / obsolete", plus one coarse layer of the user's own industry sectors if they have a list. **Never invent industry categories for the user** — one work may belong to two industries, the file system holds it once, so the industry dimension belongs to the role library in layer 3.

**5.5 To-process**: duplicates — leave alone; emptied / empty shells — check for strays first (a "shell" once held 409 unfiled phone photos); loose items — file what you can, the rest to `loose-items`.

## 6. Two modes: vision / no-vision (ask the user which one at the start)

**How to ask**: "Can this machine see pictures? **Recommended: yes.** It also works without — whatever needs the picture simply goes to to-confirm." The user chooses; never decide for them.

**Probe the capability first**:

```bash
command -v exiftool   # present → capture time and GPS available; absent → file names and modification dates
```

Vision model and OCR availability are declared by the actual AI environment.

| | Vision mode (recommended) | No-vision mode |
|---|---|---|
| Based on | names, paths, metadata **+ looking at the picture + OCR** | names, paths, sizes, extensions, dates only |
| Can | group by person, detect heads, tell scenery / indoor / objects, classify screenshots, read text | split by origin, year, carrier |
| Cannot | — | anything that needs the picture |

### How vision mode protects privacy

1. **Never view anything in the basement**, even when viewing is possible.
2. **Shrink before looking**: judge from a very small thumbnail — enough to tell scenery / portrait / text, not enough to see facial detail; the thumbnail is not kept afterwards.
3. **Filter first**: names and metadata first, look only at what is left.
4. **Record verdicts only**: every viewed item gets a `path → verdict → evidence` row; no image is stored.
5. **Unsure → to-confirm.** Never force a verdict.

| Judgment | How | Used in |
|---|---|---|
| Group by person | recognize people, one folder per person | 5.1 |
| Heads present? | recognizable people in the frame | library intake |
| Scenery / indoor / outdoor / objects | main subject | scenery, objects |
| Screenshot type | read the image: chat / video frame / text | 5.2 |
| Text | OCR | entry table |

### No-vision substitutes

**One rule above all: never guess what a picture shows.**

| Judgment wanted | Substitute | When it cannot be done |
|---|---|---|
| Group by person | source folder + names in file names | → `to-confirm-by-person` |
| Heads present? | not possible | **decide by origin**: life photos never enter the library; screenshots enter as candidates by batch |
| Scenery / indoor / objects | GPS, source folder names | undecidable ones go by date |
| Is it a screenshot? | resolution equals a screen, no camera model, name contains 截屏 / Screenshot | undecidable ones stay put |
| Screenshot type | source folder, file name | → `screenshot-unsorted` |
| Read text | not possible | entry table lists paths only |

Three more rules for no-vision mode:
1. Anything that needs the picture goes to `to-confirm`; the README lists "what still needs vision".
2. The README states at the top that the disk was organized in **no-vision mode**, and what was not done.
3. Library intake is decided by origin, per batch.
4. When a vision-capable environment is available, come back and clear `to-confirm`.

### The rule both modes share

**People in life photos never become material; people in screenshots do.** The test is **origin** (shot vs screenshotted), not the picture. Life photos are other people's lives; screenshots were saved on purpose as reference.

---

## 7. Layer 3 — Obsidian reuse library (INDEX ONLY)

**Goal**: pick out what "any AI role could use", and **build an index** in an Obsidian library isolated from the source disk, one window per role. **Never copy material** — files stay on the disk; the library holds links and notes (only very small items may be copied).

**7.1 Structure** (one library per disk)

```
Obsidian-reuse-library-<disk>/
├─ 00-intake-rules.md      what may enter, what may not
├─ attachment/             index: md links pointing at the source files
│   ├─ image-ref-people-and-avatars/
│   ├─ image-ref-settings/
│   ├─ image-avatar-generation-ref/
│   ├─ video-short-drama/
│   ├─ screenshot-video-frames/
│   └─ unassigned/
├─ roles/                  one folder per role, holding index notes
└─ entries/                OCR'd screenshot entries
```

**7.2 What may enter**

| May | May not |
|---|---|
| scenery, indoor, outdoor, objects (no heads) | life photos of the user, family, friends |
| setting and prop shots | IDs, contracts, contacts — anything in the basement |
| reference images, illustrations, design drafts | chat-record screenshots (local only) |
| generated images, video clips | anything with names, phones, accounts, amounts (or only after de-identification) |
| **heads inside screenshots** | anything useful to one client only |
| avatars | |

**7.3 Judge from an AI's point of view.** For each candidate: (1) would it work on another project? (2) is there a recognizable face? (life photo + face → no; in no-vision mode life photos never enter) (3) any name, phone, account, amount? (yes → no, or de-identify) (4) which role uses it? (none → `unassigned`).

**Reuse grades** — R1 raw material (feeds AI directly: prompt libraries, templates, methods) / R2 case reference (full structure, swap the data) / R3 inspiration (images, video, aesthetic refs) / R4 store-only (licenses, contracts, privacy).

**7.4 Where the role list comes from (no role names are pre-loaded).** The AI already knows every occupation in the world, so the skill stores **no role names**; it generates them for the current user each time:

1. **Generate and confirm.** After the whole disk has been seen (layers 1–2 done, material counted), generate a role list from what the disk holds and what the user does. The user confirms it; that list is fixed.
2. **Personal supplement.** Read the user's preferences from their information and add the few necessary roles; the user may add more.
3. **A non-fixed example.** "Image-to-video" reference material is kept regardless of role. Roles such as advertising, screenwriting, film or short-drama creation are **not fixed** — they exist only if the user does that work.
4. **Whether to also store the all-industry role list in the knowledge base** as a reference: show it, let the user decide.
5. **Finally**, after the whole picture is seen, generate a role library the user accepts and use that one from then on.

**7.5 How the index works.** One row per item: absolute source path → library category → role → reuse grade. `attachment/<category>/` holds index notes linking to source files; nothing is moved. `roles/<role>/` holds notes linking to those indexes. The mapping table gets an extra section so the index can be undone as a whole.

**7.6 Three agents.** Organizer (layers 1–2: architecture, mapping, privacy list) / Librarian (layer 3: index by intake rules) / Role agent (finds what its role needs).

**Layer 3 deliverables**: intake index CSV, role index notes, entry table.

## 8. Layer 4 — checks

Run after each layer, and a full pass at the end.

| # | Check | How |
|---|---|---|
| 1 | basement complete | every privacy item is in `01`; no privacy path findable in Obsidian |
| 2 | all photos found | search the whole disk by extension; matches the photo block |
| 3 | all videos separated | same |
| 4 | screenshots apart from life photos | no camera originals inside the screenshot folders |
| 5 | do-not-touch dirs untouched | before/after paths identical |
| 6 | carrier prefix on every folder | from level 2 down, first word is one of the 9 prefixes |
| 7 | undated items justified | books, installers, prompts undated; everything else dated |
| 8 | no emoji, no illegal chars | `/ \ : * ? " < > \|` and emoji |
| 9 | duplicates still in place | 99 matches the unique-rate list |
| 10 | reversible | every mapping row restores in reverse |
| 11 | architecture table matches disk | sample 20 paths with `ls` |
| 12 | depth under control | no leaf with a single subfolder; ≤12 folders per level; no split under 5 files |
| 13 | mode stated | in no-vision mode the README says so at the top and `to-confirm` is listed |
| 14 | encryption as the user asked | encrypted where wanted; not encrypted where not |

## 9. Naming

**Format** `number-carrier-date-note`. **Nine carrier prefixes only**: 文件- (document) / 照片- (real-life photo) / 图片- (reference or generated image) / 截图- (screenshot) / 视频- (video) / 音频- (audio) / 表- (data table) / 包- (archive or installer) / 码- (code). Mixed content takes the majority and the rest is noted in the README. Mandatory from level 2.

**Dates**: `2014` / `2014to2024` / `201406` / `20140612` (to the day, for photos). **Undated**: books, installers (version is the date), prompt libraries, evergreen methods, indexes.

**Depth has no limit, but each level answers one question** (which block? which project? which part? which carrier?). **Three brakes**: no leaf with a single subfolder; at most 12 folders per level; stop splitting below 5 files.

**Forbidden characters**: `/ \ : * ? " < > |` and **emoji**.

**Never force-fit.** A reference disk offers the **essence**, not the slots. Never create a slot for something the target disk lacks; create a new category for what the reference lacks. Judge by **extension distribution and subfolder names**, never by the folder name.

## 10. Execution

**Safe move** (creates parents, skips conflicts, logs):

```bash
LOG="00-records/move-log_$(date +%Y%m%d).tsv"
rn(){ mkdir -p "$(dirname "$2")"
      if [ -e "$2" ]; then echo "skip exists: $2"
      elif [ ! -e "$1" ]; then echo "missing: $1"
      else mv "$1" "$2" && printf "%s\t%s\tmoved\n" "$PWD/$1" "$PWD/$2" >> "$LOG"; fi; }
```

**Locked folder** (`mv` says `Permission denied` yet the folder is writable): do not rename — create the target, move the contents one by one, remove the empty shell.

```bash
flatten_move(){ o="$1"; parent="$2"; name="$(basename "$o")"; n="$parent/$name"; mkdir -p "$n"; c=0
  while IFS= read -r f; do mv "$f" "$n/" 2>/dev/null && c=$((c+1)); done < <(find "$o" -mindepth 1 -maxdepth 1)
  left=$(find "$o" -mindepth 1 | wc -l); [ "$left" -eq 0 ] && rmdir "$o" 2>/dev/null
  printf "%s\t%s\tflattened-%d-left%d\n" "$o" "$n" "$c" "$left" >> "$LOG"; }
```

**Never**: copy (same-disk `mv` is free) / delete anything (to 99 first) / read files one by one to rename / touch dependency internals (`node_modules`, `venv`) or installer internals / run `du -sh` on a big disk (it times out — compute sizes from the `find -printf "%s"` list) / use regex on paths in awk (use `substr()`); a TSV awk must start with `BEGIN{FS="\t"}`.

**Pitfalls**: two concurrent `find`s both slow down → heavy jobs serially · `._` resource forks counted as photos double the count → exclude first · missing parent breaks `mv` → `mkdir -p` · lying folder names ("prompt library" that is all screenshots) → read extensions first · size mistaken for value → grade R1–R4 · doing everything in one go loses the place → batches + logs + resume · a plan never lands on disk → apply right after approval · scanning only 3 levels → the architecture table must cover full depth.

## 11. Deliverables

README at disk root (purpose, current state, order, gotchas, rollback, to-dos) · architecture table CSV (full depth + summary) · mapping table CSV · move and rename logs · privacy list (paths only) · duplicate list with unique rates · intake index CSV, role index notes, entry table (in the Obsidian library) · check report.

## 12. Privacy keyword reference (default; the user adds to it)

Show this to the user first; they add words in their own languages and situations; work starts after that.

| Category | Example words |
|---|---|
| ID documents | national ID, passport, household register, driver's licence, visa, social security |
| Accounts | password, account, login, credential list |
| Finance | bank card, statements, salary, tax, invoice |
| Contacts | contacts, address book, client list |
| Contracts | contract, agreement, investment agreement |
| Education | transcript, enrolment, diploma |
| Medical | medical record, check-up, prescription |
| Private media | private photos, private videos |
| Third-party affairs | materials handled for other people |

**Note**: keywords are used to **move**, never to **look**. A hit sends the whole package to the basement without opening it to verify.
