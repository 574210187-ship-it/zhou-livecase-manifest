# 窗口全档案 · 周意晨对标「文稿转案例」流水线

> 本文档描述**当前这个 DSH 窗口（agent 名 `lead`，自称「小狗币」）到底在执行什么**：目标、程序、脚本、路径、数据表、字段、云存储、定时任务、状态文件、判定规则、故障史与验收口径。任何 AI 工具窗口读到本文，即可完整接管或复现本窗口的作业。
>
> — 生成时间：2026-11-28 · 工作目录：`C:\Users\Administrator\zhou-duobianhao`

---

## 1. 一句话定位

把「对标主播的直播逐字稿（.md）」自动切成单麦、逐麦生成 13 个结构化字段写进飞书多维表格「案例库」，并把产物（DOCX / 深度解析 / 安全故事卡 / 详情HTML / 两个结果 ZIP）落云存储、回填源表。**机器做机械动作，AI 只做「读稿→判断→写 13 字段」这一步。**

---

## 2. 环境与路径

| 项 | 值 |
|---|---|
| 工作目录（项目根） | `C:\Users\Administrator\zhou-duobianhao` |
| Python | `D:\Python311\python.exe`（用 `python3` shim 亦可，3.11.9） |
| 互联网代理 | 每次联网前**清空** `HTTP_PROXY` / `HTTPS_PROXY` / `ALL_PROXY`，否则会 `[WinError 10061]` |
| 凭据文件 | `creds.env`（飞书 runner/auditor、COS writer/auditor、桶名、Base token、企微 webhook、租约后端；**不入库、不外泄**） |
| 会话身份 | 根 agent 名 `lead`；人格名统一「小狗币」；用户唯一称呼「688」 |
| 模型 | 本项目**强制 DeepSeek-V4.1-Flash**（0.11x 折扣），禁止其它模型 |

### 2.1 受保护文件（未经 688 批准不改）
`zhou_ops.py`、`stage234.py`、`diag.py`、`boot.sh`、`BATCH_SOP.md`

---

## 3. 数据存储

### 3.1 飞书多维表格（Base）
- **Base app_token**：`YVDlbBcSCaJOYos30qPcOpADnMf`

| 逻辑名 | table_id | 用途 |
|---|---|---|
| 源表（直播稿总表） | `tblNuLU3X29HGU2o` | 每场直播一行；本窗口读取候选、回填状态与两个结果 ZIP |
| 案例库 | `tblfb6WgPk3Eo9LS` | 每个单麦一行（13 字段 + 卖货衔接 + 云存储路径）|
| 麦手 Q50 | `tbldGsx7xJYDtMLk` | 麦手匹配专项记录（71 字段）|
| 报告表 | `MOJZbR6jTaq7HKsqsbXcvCYQnRf` / `tbldUi7L7rpRVYTe` | 生产报告 |

### 3.2 腾讯云 COS
- 桶 / 区域 / 前缀由 `creds.env` 的 `COS_BUCKET` / `COS_REGION` / `COS_PREFIX`（默认前缀 `zhou-livecase`）决定。
- 关键 key 结构：
  - 整篇逐字稿：`{PREFIX}/transcripts/<sid>/src.md`
  - 分麦逐字稿：`{PREFIX}/production/<sid>/calls/NNN/transcript.md`
  - 深度解析：`calls/NNN/deep.json` 等
- **坑**：COS key 含中文会导致 `'ascii' codec can't encode` → 用 `c.sign("GET","/"+key)` 后拼 `https://{host}/{quote(key)}?{sig}`。

---

## 4. 核心字段（写进案例库，每麦 13+1 项）

案例库每行必填：
`稿件类型`（固定「连麦」）、`故事标题`、`故事概要`、`主方向`、`次方向`、`关系标签`、`冲突标签`、`单麦作用及依据`、`冲突索引`、`连麦结构索引`、`语言风格索引`、`看事索引`、`可借鉴元素`、`禁借元素`、`卖货衔接`。

- **源表 100 个字段**（关键）：`最终状态`、`入库结果`、`逐字稿整理结果ZIP_附件`、`深度解析结果ZIP_附件`、`逐字稿ZIP暂存`、`深度解析ZIP暂存`、`逐字稿ZIP SHA256`、`深度解析ZIP SHA256`、`解析结果状态`、`纯讲解稿整理`、`直播稿doc`、`录屏名称`、`账号名称`、`最后处理时间`。
- **案例库 73 个字段**（关键）：上述 13+1，加 `状态`、`来源编号`、`单麦序号`、`可入库结论`（注意：此表**没有**`入库结果`字段）、`逐字稿DOCX`、`同步状态`、`逐字稿DOCX COS路径`、`详情HTML云存储路径`、`安全故事卡云存储路径`。

---

## 5. 程序清单（按使用频率）

### 5.1 主流水线（三步）

| 脚本 | 作用 |
|---|---|
| `auto_run.py` | 全自动流水线。`window` 判 5 折时段；`next` 取下一篇→fetch→切麦→落 boundaries→传 transcript；`finish <sid>` 详情见下 |
| `_pre.py` | 预筛：统计请讲/老师/下单/链接/券次数，输出 `state/_prescreen.txt`，给「归档 or 读稿」初判 |
| `run_one.py <sid>` | 读 `payload/call_NNN.json` → 逐麦写案例库 → 生成 DOCX/深度/安全故事卡/详情HTML → 挂 Q50 → 回写源表 → 租约释放（结尾打印 ✓ 崩 GBK 编码属正常，看「成功 [N] 失败 []」判成败）|
| `zip_backfill.py [sid]` | **必做**：回填源表两个结果 ZIP（逐字稿ZIP、深度ZIP + SHA256）；不带参全表扫描 |
| `save_lecture.py <sid> <md>` | 归档流程：把纯讲解稿 MD 挂到源表「纯讲解稿整理」并上传附件 |

### 5.2 支撑模块

| 脚本 | 作用 |
|---|---|
| `zhou_ops.py` | 核心库：飞书 & COS 客户端、`CFG` 配置、`Feishu.list_fields/update/get_record/search_all`、`COS.put/get/_sign`、`lease_release`、`flat`、`now_iso` |
| `stage234.py` | 逐麦入库底层（run_one 调用）|
| `fill_fields.py` | 生成 DOCX 与字段填充（run_one 收尾调用）|
| `check_filled.py <sid>` | 查某篇已写多少麦 |
| `ledger.py` | 开工/收工账本（`finish --runner zhou-X --code N`）|
| `find_calls.py` / `mkshard.py` / `mark_not_duilian.py` / `mark_skipped_call.py` | 切麦、分片、非连麦标记 |
| `diag.py` | 环境自检（飞书/COS/桶/租约等健康探针）|
| `accounts_board.py` / `pick_account.py` | WorkBuddy 账号看板与选号（本项目一般不涉及）|

### 5.3 自检与巡检脚本（本窗口自建）
`_chk_now.py`（候选数）、`_zipinsp.py`（ZIP 异常巡检）、`_deepcheck.py`（案例库完整性体检）、`_zipchk.py`（ZIP 覆盖统计）。

### 5.4 一次性作业脚本
项目根有大量 `_*.py`（如 `_p825.py`、`_rd826.py`、`_mk827.py`、`_finalN.py`）——**这些是每批为「读稿判定 / 写 payload / 跑单篇 / 终验」临时生成的驱动脚本，非长期资产**，命名随批次变化。

---

## 6. 单篇作业 SOP（一次开工的完整动作）

1. `python3 _chk_now.py` 查候选数（>0 才继续）。
2. `ZHOU_SHARD="2/2" python3 auto_run.py next` 取稿（落地 `src.md`、`state/todo_current.json`、`state/call_*.txt`、`boundaries-*.json`）。
3. `python3 _pre.py` 预筛。判归档条件：`请讲=0 且 老师=0`，或 `券>200`，或 `下单+链接>200`。
4. **归档分支**：写 `state/lecture_<sid>.md` → `save_lecture.py <sid> 该md` → 回写源表 `最终状态=纯讲解稿已归档` + `入库结果`（注明「归档行无需结果ZIP」）→ `lease_release`。
5. **取例分支**：逐段读 `state/call_*.txt` → 写 `payload/call_NNN.json`（13 字段 + 卖货衔接）→ `python3 run_one.py <sid>`。
6. **【必做】**`python3 zip_backfill.py <sid>` 回填两个结果 ZIP。
7. 若 `fill_fields rc=1` 重跑一次 `fill_fields.py <sid>`。
8. 回到第 2 步继续，连续跑。

### 6.1 四问案例判定法（取案例 vs 归档）
任一缺失 → 不取案例（归档）：
① 有**具体当事人**（谁、多大、做什么、什么处境）；
② 有**明确困扰**（具体冲突/事件，不是泛泛「过不好」）；
③ 主播有**真实追问**（顺着困扰问细节，不是盘问羞辱/冷读）；
④ 主播/当事人有**可执行方案**（不是只有断言/毒鸡汤）。
非案例类别：纯带货 / 纯讲解 / 视频闲聊 / 时事评论 / 用户见证 / 内容密度过低 / 玄学灵修输出 / 毒鸡汤带货。

### 6.2 归档判定账号画像（经验）
- 笑笑心智化成长 = 玄学输出（一律归档）
- 叼馋姥姥 = 毒鸡汤 + 带货（归档）
- 二狗得系 = 视频闲聊为主（归档，除非整段完整咨询）
- 云凤咨询驿站 = 看事型，需细读 call 判实体咨询
- 娜姐-赋爱 = 咨询场但有大量观点输出/性别歧视言论（正文可用、话术禁借）
- 舒舒情感倾听 / 龙飞姐 = 高密度真咨询（多取）

---

## 7. 定时任务（DSH 调度，session 级）

| 任务 | 时间（Asia/Shanghai）| 作用 |
|---|---|---|
| 文稿转案例批次启动 | 每日 18:00 | 进窗口→按 SOP 连跑 |
| 文稿转案例批次收工 | 每日 09:00 | 停批、确认不在窗口、出收工报告 |
| 文稿转案例午间窗口 | 每日 12:00（cron `0 12 * * *`）| 午间 5 折窗口跑批 |
| 批次自检与任务守护 | 每日 17:00（cron `0 17 * * *`）| 检查 4 任务在、查候选、ZIP 巡检、有候选则处理 |

**5 折窗口规则**：工作日 18:00–次日 09:00、12:00–14:00；**周末全天**。高峰原价：工作日 09:00–12:00、14:00–18:00。

> 调度是「提醒投递」不是常驻 daemon；真正的「自动跑」要 DSH 会话在投递时被唤起。Agents Anywhere connector 曾出现不稳定（`Connector control service is unresponsive`），与本套 DSH 调度是两回事。

---

## 8. 状态文件与产物

| 路径 | 内容 |
|---|---|
| `state/todo_current.json` | 当前在跑篇的 sid / sha256 / 麦数 / calls 列表 |
| `state/call_001.txt …` | 切好的逐段逐字稿 |
| `state/_prescreen.txt` | 预筛统计 |
| `state/lecture_<sid>.md` | 归档稿分析 |
| `state/boundaries-<sid>.json` | 切麦边界 |
| `state/batch-gate.json` / `stage234-journal.json` / `ledger-*.json` | 批次闸门 / 入库日志 / 账本 |
| `state/_r*.txt` / `_finalN.txt` / `_完整性体检报告.md` | 各批运行回执 / 终验 / 体检报告 |
| `payload/call_NNN.json` | 单麦写入载荷（13+1 字段）|
| `src.md` | 当前篇整段逐字稿 |

---

## 9. 当前运行规模（截至 2026-11-28）

- 源表：**829** 条（含最新 828/829 待处理：笑笑心智化成长 11-27 / 11-28）
- 案例库：**4,376** 条
- ZIP 覆盖：逐字稿 569/829、深度 736/829（缺的大多是归档/POISON 行，本就不产生解析产物）
- 已知非欠账项：655 条早期案例溯源断链（旧源记录已清理）、71 条旧批次缺来源编号（源组合键当时即缺失）、177 组同源同标题（实为同场不同单麦）——均不影响案例可用。

---

## 10. 故障史与坑（长期有效）

1. **只查「状态」字段会漏行**：曾漏 205 条。必须扫全部状态字段；案例表用 `可入库结论` 不是 `入库结果`（否则 `1254045 FieldNameNotFound`）。
2. **ZIP 漏项**：早期流水线从不写两个结果 ZIP，已由 `zip_backfill.py` 补齐；缺 ZIP 行必须带「COS已清理」说明，否则算异常。
3. **run_one rc=1 假警报**：打印 ✓ 时 GBK 编码崩，属正常；以「成功 [N] 失败 []」判成败。
4. **cos key 含中文**：用 `_sign` + `quote` 绕过 ascii 编码错误。
5. **死代理**：子进程前必须清空 `*_PROXY`。
6. **PowerShell 环境变量置空报错**：`$psi.EnvironmentVariables["X"]=""` 抛「无法对 Null 数组进行索引」是无害噪音，忽略。
7. **payload 参数个数**：`mk()` 固定 13 参，多传会 `TypeError`；写 payload 时字段顺序务必对齐（t,s,md,sd,r,se,b,rel,cf,ci,li,st,kan + 卖货衔接）。
8. **禁借元素必写**：涉及法律/伦理/隐私/家暴/出轨/事故/性别歧视的，`禁借元素` 必须写明依法与尊重人格，不照搬主播冷读/歧视/羞辱话术。

---

## 11. 验收口径（verified 才算完）

一篇完成 = `run_one` 输出「成功 [N] 失败 []」+ 四方读回一致（COS / 案例库 / Q50 / 源表）+ `zip_backfill` 回填两 ZIP。状态分层：attempted（下达）/ completed（写完）/ verified（读回一致）严格区分。

---

## 12. GitHub 仓库

本文档随项目名册一起托管在：`https://github.com/574210187-ship-it/zhou-livecase-manifest`（见同目录 `HANDOFF_INSTRUCTION.md`）。
