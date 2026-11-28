# 给其它 AI 工具窗口的接管指令

> **用途**：任何 AI 工具 / 窗口 / 子智能体读到本文件，即可知道「周意晨对标·文稿转案例」这个窗口在执行什么、资料在哪、怎么接管或复现。
> **配套主档案**：`WINDOW_MANIFEST.md`（同仓库，含全部路径/脚本/字段/表ID/调度/判定/故障史）。

---

## 一、这个窗口是什么

- **作业系统**：把对标主播的直播逐字稿（.md）自动切成单麦，逐麦生成 13 个结构化字段写进飞书「案例库」，并把 DOCX / 深度解析 / 安全故事卡 / 详情HTML / 两个结果 ZIP 落云存储并回填源表。
- **机器做机械动作，AI 只做「读稿→四问判定→写 13 字段」**。
- **根目录**：`C:\Users\Administrator\zhou-duobianhao`
- **Python**：`D:\Python311\python.exe`

## 二、主档案在哪、怎么读

- **主档案**：仓库根目录 `WINDOW_MANIFEST.md`
- **在线地址**：`https://github.com/574210187-ship-it/zhou-livecase-manifest`
- **本地副本**：`C:\Users\Administrator\zhou-duobianhao\WINDOW_MANIFEST.md`
- 读它就能拿到：飞书 Base app_token 与 4 张表 table_id、COS 桶/前缀、源表 100 字段与案例库 73 字段清单、全部脚本职责、单篇 SOP、四问判定法、账号画像、4 个定时任务与 5 折窗口规则、故障史与验收口径。

## 三、接管作业的标准动作

1. 确认工作目录与 Python：`C:\Users\Administrator\zhou-duobianhao` + `D:\Python311\python.exe`。
2. 联网前清空 `HTTP_PROXY/HTTPS_PROXY/ALL_PROXY`。
3. `python3 _chk_now.py` 查候选；>0 才开工。
4. `ZHOU_SHARD="2/2" python3 auto_run.py next` 取稿。
5. `python3 _pre.py` 预筛（请讲=0且老师=0 / 券>200 / 下单+链接>200 → 归档；否则读稿）。
6. 归档：写 `state/lecture_<sid>.md` → `save_lecture.py <sid> 该md` → 回写源表「最终状态=纯讲解稿已归档」+「入库结果说明」→ 释放租约。
7. 取例：逐段读 `state/call_*.txt` → 写 `payload/call_NNN.json`（13 字段 + 卖货衔接）→ `python3 run_one.py <sid>`。
8. **【必做】**`python3 zip_backfill.py <sid>` 回填两个结果 ZIP。
9. 判成败只看 `run_one` 的「成功 [N] 失败 []」，不看 rc。
10. 循环，不要停；窗口外（工作日高峰段）停。

## 四、绝对红线

- 不在 C 盘新建业务项目/数据；DSH 数据已 junction 到 `E:\dsh`。
- 不把 `creds.env` 的密钥、Cookie、Token 写进聊天/日志/文档。
- 不改受保护文件：`zhou_ops.py`、`stage234.py`、`diag.py`、`boot.sh`、`BATCH_SOP.md`。
- 禁借元素永远写清法律/伦理/隐私要求，不照搬玄学冷读、性别歧视、外貌羞辱话术。
- 未获 688 明确要求，不建 git commit / push。

## 五、模型与成本

- 本项目**强制 DeepSeek-V4.1-Flash**；只在该模型的 5 折时段跑（工作日 18:00–次日09:00、12:00–14:00、周末全天）。
