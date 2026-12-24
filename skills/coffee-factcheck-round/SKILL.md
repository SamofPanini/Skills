---
name: coffee-factcheck-round
description: 对 SamOfPanini vault 的咖啡认知文件夹（_3.PROJECT/coffee instr/：城市节点、产区节点、比较框架）做一轮成批的事实核查或复核——普查无源数字与最高级、清「未核」、回原文抽查、残余不确定性复核。当用户说「开始 P1-x」「核查／复核咖啡节点」「清未核」「回原文抽查」，或要对这个文件夹做任何成批的事实订正时使用。只给 Claude Code 用。
---

# 咖啡文件夹 · 一轮事实核查（coffee-factcheck-round）

正典在文件夹内，本档只写**怎么跑一轮**：
- 证据纪律（三层标记、时段、最高级、口径、**只认原文**）→ `instructions_coffee.md` §证据纪律
- 进度与下一件事 → `plan.md` §0.1；历轮账 → `factcheck_*.md`；修订记录 → `CHANGELOG_coffee.md`
- 打不开的站与替代源 → `tools/fetch_notes.md`

## 0. 开工三查（任一不对先查原因，不开工）

```
git status --porcelain -- .                       # 看工作区里有哪些尚未由用户提交的改动（vault 提交由用户手动）
python3 -I tools/count_unverified.py . --baseline   # 读数应与上次收尾一致
python3 -I tools/verify_pointers.py .
```
时间戳：写任何时刻前**单独先跑** `date '+%Y-%m-%d %H:%M +0900'`（future_time_gate 会拦估计值）。

## 1. 列清单 → 先分类再计数

- 普查新数字／最高级：`python3 -I tools/scan_numeric_claims.py . --tsv <scratch>/scan.tsv`，只看 NUM／SUP 行。
- 复核「未核」：读 `tools/unverified_baseline.json`；复核残余：`count_unverified.py` 附带报数。
- 逐行分类：V 前轮已核（只挂指针）／A 时间锚／X 框架内分析判断（不核）／B 量化论断／C 排名与最高级／H 有意假说（保留）。只有 B、C 进检索。
- 体量 > 约 80 项 ⇒ 按文件分批，每批单独收尾并提交。

## 2. 核查：一遍到原文（不要「先信摘要、再回原文」）

1. WebSearch 只用来**找网址**；结论一律来自 WebFetch 打开的原文里读到的句子。
2. 每条记下：原文网址、日期、读到的原句或数字。摘要说「出自 X」时，打开 X 确认——实测挂错率高。
3. 打不开：先查 `tools/fetch_notes.md` 的替代源；仍不行 ⇒ 正文就地写「原网页本轮打不开」或「据天下系报道」，**不写成查实，也不写成无源**。新撞到的墙追加进 fetch_notes。
4. 同一条消息里并行开 4–5 个 fetch；PDF 拿到二进制时用 Read 读本地存档。
5. 处置词：查实（补出处）／订正／删除（无据的最高级或细节）／降级（「未核」「二手转引」「仅见」「待对」「口径不一」）／恢复（前轮误删）。
6. 订正一个值时，全夹搜同值（`grep -n`），所有写入面同轮改掉；旧写法进 BAD 表。

## 3. 改正文：用编辑单，不手写替换脚本

写 JSON 编辑单（格式见 `tools/apply_edits.py` 文首），先 `--dry-run` 再实写：
```
python3 -I tools/apply_edits.py . <scratch>/edits.json --dry-run
python3 -I tools/apply_edits.py . <scratch>/edits.json
```
它保证：每个 old 恰好出现 1 次、页头版本号与日期一起升、factcheck 档名进页头、BAD 串追加——任一不满足整单不写。

## 4. 记账（先断言、后落盘）

- 新开或续写 `factcheck_YYYY-MM-DD_rN.md`，每节结构固定：`### 结果分类`（结果｜项数）→ **读数**（一两句）→ `### 逐项`（文件｜条目｜结果｜原文读到的｜原文）→ `### 我方处置`。
- 写完跑 `python3 -I tools/check_tables.py factcheck_…_rN.md`：分类合计必须等于逐项行数。
- `CHANGELOG_coffee.md` 顶部追加一段；有意新增的「未核」写明条数与理由后 `count_unverified.py --write-baseline`。
- 收官时：`plan.md` §0.1 与对应 P 行打 ✅；`_3.PROJECT/STEWARD.md` §1 咖啡行与 frontmatter `last_updated`（改前 `git show <分支>:_3.PROJECT/STEWARD.md | cmp -` 确认无他人改动）。

## 5. 收尾校验（vault 本地的提交与合并由用户手动；不另建分支）

```
python3 -I tools/verify_pointers.py . && python3 -I tools/count_unverified.py . --baseline && python3 -I tools/scan_numeric_claims.py .
```
退出码一律不经管道取（`| tail` 会吞掉退出码）。只改工作区文件，不 `git add`／`commit`。
只有用户明确要求分支提交时，才用 `tools/commit_branch.sh <分支> <消息文件> <文件...>`（临时 index＋commit-tree，不切工作区；会逐文件 cmp）。

## 6. 汇报

结论先行：本批处置分类表＋被推翻的几条＋仍停在「打不开」的几条＋计数器读数（未核 X→Y、残余 X→Y）＋提交号。中途犯的流程错（估时、断言在写之后等）如实说一句。

## 7. 本 skill 自身的同步

正本＝vault `.claude/skills/coffee-factcheck-round/SKILL.md`；公开副本＝GitHub `SamofPanini/Skills` 仓库的 `skills/coffee-factcheck-round/SKILL.md`。
改了正本 ⇒ 同轮开 PR 把副本改成逐字相同并合并（squash），合并后 `cmp` 确认两边一致。仓库是公开的：正本里不写人名、本机绝对路径、凭据。
