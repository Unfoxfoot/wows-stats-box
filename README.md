# 《战舰世界》对局统计系统
# World of Warships Statistics Toolkit

把回放批量拆成结构化统计集，并在游戏内实时给出「这个位置、这个时间，接下来通常会发生什么」。

Turns replays into a structured dataset, and shows in-game what usually happens next from the current position and time.

**全部本地计算，不调用任何 AI / 大模型接口**：识图用模板匹配，读数用 Windows OCR，检索是查表。
**Fully local — no AI or LLM API is involved**: template matching for images, Windows OCR for text, table lookup for retrieval.

---

## 目录 / Layout

| 路径 Path | 内容 Contents |
| --- | --- |
| `wows-data\` | 归档库：`replays\`、`meta\`、`timelines\`、`index.json`<br>Archive: replays, meta, timelines, index |
| `tools\ingest.py` | 回放入库：按文件名 + SHA256 去重<br>Archive replays, dedupe by name + SHA256 |
| `tools\build_timeline.py` | **单局拆成每秒一帧的统计集**<br>Build the 1 Hz dataset for one battle |
| `tools\update.py` | 一条命令：入库 → 构建 → 报表<br>One command: ingest → build → report |
| `tools\dedupe.py` | 清理完全重复的记录<br>Remove byte-identical duplicates |
| `tools\extract_shots.py` | 逐发命中 + 入射角分桶<br>Per-hit extraction with angle buckets |
| `ui\app.py` | 游戏内浮窗<br>In-game overlay |
| `ui\mainboard.py` | 设置与数据窗口<br>Settings and data window |
| `ui\retrieve_live.py` | 历史检索（浮窗「建议」栏用）<br>Historical lookup behind the advice panel |
| `ui\selfpos.py` / `ocr.py` / `shipicon.py` | 位置 / 文字 / 舰种图标识别<br>Position, text and class-icon recognition |
| `_src\wows-toolkit-release\tools` | 预编译 CLI：`replayshark.exe` 等<br>Prebuilt CLIs |
| `out\` | 生成的报表与截图<br>Generated reports and screenshots |

> 所有路径都从脚本自身位置推导，整个目录可以改名或搬走。
>
> Every path is derived from each script's own location, so the folder can be renamed or moved freely.

---

## 1. 回放解析 / Replay parsing

```powershell
$root = 'D:\ai-work-dve\wows-stats'
$t = "$root\_src\wows-toolkit-release\tools\replayshark.exe"
$r = 'D:\World_of_Warships\replays\<某局>.wowsreplay'

& $t -g 'D:\World_of_Warships' analyze $r                       # 版本/地图/玩家
& $t -g 'D:\World_of_Warships' packets --kind Position $r       # 坐标流
& $t -g 'D:\World_of_Warships' packets --kind ShotKills $r      # 逐发命中
```

`-g` 只指向游戏安装目录，不需要额外下载数据包。官方只保留最近 30 局回放，**要留数据必须定期入库**。

`-g` only needs the game install folder. The game keeps just the latest 30 replays, so **archive them regularly**.

---

## 2. 统计集 / Dataset

```powershell
python "$root\tools\update.py"            # 增量：入库 + 构建 + 报表
python "$root\tools\update.py" --report   # 只看报表，不写盘
```

单局产出 `wows-data\timelines\<局名>.jsonl`，每秒一行：

Each battle yields one JSONL line per second:

```json
{"t":100,
 "u":[{"i":"1180146","c":"BB","n":"Colorado","x":4.1,"z":487.2,"g":"I6","y":180.0,"s":0}],
 "e":[],"f":[],"k":[],"d":[]}
```

| 字段 Field | 含义 Meaning |
| --- | --- |
| `t` | 距开局秒数 / seconds since start |
| `u` | 友方全部舰船：实体、舰种、船名、坐标、格号、朝向、是否被点亮<br>friendly ships: entity, class, name, position, grid, heading, spotted |
| `e` | 当时可见的敌舰（只含我方视野内）<br>visible enemies (own team's vision only) |
| `f` / `k` / `d` | 该秒开火 / 命中 / 受伤的实体<br>entities that fired / hit / took damage |

配套 `meta\<局名>.json` 记录地图、模式、录像者、双方舰船名单。

The sibling `meta\<stem>.json` records map, mode, recorder and both team rosters.

**重要设计**：统计集只存观测，不存标签。「点亮敌人 / 被点亮」在查询时按你选的
`30/60/120 秒` 现算，所以改参数**不需要重建数据**。

**Key design**: the store holds observations only. Labels such as "spotted an enemy" are computed at query time from the chosen horizon, so **changing the parameter never requires a rebuild**.

---

## 3. 检索与建议 / Retrieval

`ui\retrieve_live.py` 接收 `(地图, 时刻, 格号, 舰种)`，返回未来一段时间内的概率与置信区间：

It takes `(map, elapsed, cell, class)` and returns probabilities with Wilson intervals:

```
Tears of the Desert F6 · 第 6:40 · BB · 样本 159 条/3 局　已镜像
未来 60 秒：
  点亮敌人   16%  [11–23]
  被点亮     89%  [83–93]
```

三个可调参数（主板「检索参数」）：

Three tunables (mainboard → lookup parameters):

| 参数 | 取值 | 作用 |
| --- | --- | --- |
| 位置容差 | 2 / 3 / 5 km | 同格之外再按半径放宽 |
| 参考发展时间 | 30 / 60 / 120 s | 看之后多久内会发生什么 |
| 最小样本数 | 8 / 10 / 12 条 | 低于此值只报「样本不足」 |
| 友方方位归一 | 开 / 关 | 南侧出生的对局翻转 180° |

**为什么要镜像**：同一张图里「己方在北」和「己方在南」是镜像局面——同一个格号，一个是在推进、一个是在撤退。时间标签分不开这一点，所以按友方出生质心把南侧的局翻转，让格号含义一致。

**Why mirror**: on the same map, "team north" and "team south" are mirrored situations — the same cell means pushing or retreating depending on the side. The time label cannot separate that, so battles whose team spawned south are rotated 180°.

---

## 4. 游戏内浮窗 / In-game overlay

双击 `ui\开始统计助手.lnk` 启动，`Ins` 键全局显隐。

Launch via the shortcut; `Ins` toggles it globally.

| 显示项 | 数据来源 |
| --- | --- |
| 当前地图 | 手动选图（`maps.json` 54 张，中英对照） |
| 时间 | 截图区域 OCR，带跳变与跳秒保护 |
| 我的舰种 | 舰名 OCR（`ships.json` 1700+ 条）或舰种图标模板匹配 |
| 我的位置 | 小地图白色箭头模板匹配，输出格号 + 归一化坐标 |
| 建议 | 上面第 3 节的检索结果 |

三个框选区域必须指向正确位置，程序会检查形状是否符合预期（地图近正方形、时间与舰种是宽扁条）。

The three capture regions must point at the right places; the app validates their shape (map nearly square, clock and ship rows wide and flat).

---

## 5. 已知限制 / Limitations

- **敌方只在我方视野内出现**。看不见的敌舰没有坐标，这是回放协议本身的限制。
  Enemies appear only when visible to your team — invisible ships have no coordinates; this is a protocol limit.
- **联合作战（打电脑）** 在 meta 里标记 `reference: false`，统计时默认排除。
  Co-op battles are flagged `reference: false` and excluded from statistics.
- **样本量决定一切**。每张地图需 8 局以上才有稳定信号；当前多数地图只有 1–2 局，建议栏会如实显示「样本不足」。
  Sample size dominates: maps need 8+ battles for stable signal; most currently have 1–2 and the panel reports "insufficient samples" honestly.
- **位置识别依赖白色箭头模板**，冰雪地图上白色礁石是干扰源，已用「连通块预筛 + 多角度模板 + 孤立性罚分」压制，但仍建议核对。
  Position detection relies on the white arrow template; snowy maps have white rocks as distractors. Candidate pre-filtering, multi-angle templates and an isolation penalty suppress them, but verify the reading.

---

## 6. 踩过的坑 / Pitfalls

1. `replayshark` 不带 `-g` 会报 `Game directory or extracted files directory must be supplied`。
   Without `-g`, replayshark refuses to run.
2. 解析回放会为每种 packet 起子进程；父进程是 `pythonw` 时每个都会弹黑框 → 统一加 `CREATE_NO_WINDOW`。
   Each packet kind spawns a child process; under `pythonw` every one pops a console → `CREATE_NO_WINDOW` is forced.
3. 子进程输出是 GBK，主程序按 UTF-8 解码会得到乱码 → 子进程环境强制 `PYTHONIOENCODING=utf-8`。
   Child output is GBK while the parent decodes UTF-8, producing mojibake → force `PYTHONIOENCODING=utf-8` in the child env.
4. 世界坐标换算是 `norm = 0.0008 * world + 0.4989`，在 1 万+ 配对样本上拟合，**各图一致**。
   The world-to-map transform is fitted on 10k+ samples and is identical across maps.
5. Tk 在 `pythonw` 下回调异常不落日志，界面表现为「点了没反应」→ 装了 `report_callback_exception` 钩子。
   Tk swallows callback exceptions under `pythonw`, which looks like "the button does nothing" → a reporting hook logs them.
6. 定时循环只能用一处 `after()` 重新排期，排两处会让回调指数增长，几秒内卡死。
   Re-arm the periodic loop in exactly one place; two re-arms grow exponentially and freeze the UI within seconds.

---

## 7. 相关文档 / Related docs

| 文件 | 内容 |
| --- | --- |
| `ui\README.md` | 浮窗与主板操作细节 / Overlay and mainboard details |
| `out\shots.jsonl` | 逐发命中样例 / Sample per-hit data |
| `D:\ai-work-dve\wows-train\` | 与本项目无关的 LoRA 微调环境（已分离）<br>Unrelated LoRA fine-tune environment, kept separate |
