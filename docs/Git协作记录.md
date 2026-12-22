# Git 协作记录

> **项目**：C 语言算法知识图谱 ·《计算机科学导论》结课作业 · 13 班 3 组
> **仓库**：<https://github.com/NULLFALSE-tech/Algorithm-graph>
> **记录基准**：远程 `main` = `a24e88e`（2026-12-22 导出）
> **说明**：本文的分支名、提交号、PR 号、合并关系全部取自真实 git 历史与 GitHub 页面；
> 截图来自仓库页面与本地终端实际输出，没有合成或改写。文末 §八 给出复核命令，任一数字可自行重算。

---

## 一、协作规则

1. `main` 分支始终可运行、可提交。功能性与结构性改动走「**开分支 → 提交 → 提 PR → 审阅 → `--no-ff` 合并 → 删分支**」。
2. 合并前必须 `python tools/verify.py` 全绿（12 项检查），CI 也拦这一道。
3. 提交信息统一 `type(scope): 一句话说明`（`feat` / `fix` / `docs` / `chore` / `test`）。
4. 分支合并后即删除，分支名与合并提交保留在本文 §四 与 `README.md` §6 的两张表里——**记录不删，分支可删**。

**实际规模**（基准 `a24e88e`）：

| 指标 | 数值 | 说明 |
|---|---:|---|
| 提交总数 | **82** | `git rev-list --count HEAD` |
| 合并节点 | **16** | 第一阶段 10 个 + 第二阶段 5 个 + 分支内同步合并 1 个 |
| 分支数 | **15** | 第一阶段 10 条 + 第二阶段 5 条 |
| Pull Request | **6** | #1–#6，全部 Merged |
| 直推 `main` 的非合并提交 | **38** | 含首次初始化 `822b2d4` 与文档逐字订正、`tools/whoami.py` 等小改；`README.md` §6 写的 37 次是截至 `607ff69`，`a24e88e` 又多 1 次巡检提交 |

> 表格如实区分两类提交：**功能与结构改动走 PR**；文档订正、脚本小改等直接提交 `main`，同样在 `verify.py` 全绿后才推送。
> 「所有改动都走 PR」与实际不符，这里按记录写。

---

## 二、团队分工与账号

| 代号 | 姓名 | GitHub 账号 | 第一阶段分支 | 第二阶段 PR | 主要交付 |
|---|---|---|---|---|---|
| P1 | **邓宇轩**（组长） | `NULLFALSE-tech` | `chore/repo-spec`、`feat/data-extract`、`feat/core-render`、`feat/verify-tests`、`docs/readme` | 合并全部 PR（#1–#6） | 仓库与流程、数据抽取、程序本体、集成与合并 |
| P2 | 王瑞 | `wangrui-maker` | `docs/req-01` | PR #1 | 需求「一、背景与目标」；第二阶段「二、知识原理」 |
| P3 | 郭子琪 | `guoziqi-higher` | `docs/req-02` | PR #2 | 需求「三、主要功能与数据」；第二阶段「四、可视化设计」 |
| P4 | 张超明 | `shayubei` | `docs/req-03` | PR #3 | 需求「五、技术方案与验收」+ 踩坑记录；第二阶段 README「主要功能」6 条与口径巡检 |
| P5 | 吴家溢 | `cthvme50` | `docs/ai-log` | PR #4、PR #5 | AI 使用记录；第二阶段 演示脚本（分镜与口播稿）及按实现订正 |
| P6 | 焦名远 | `JMY-0828` | `feat/search` | PR #6 | 第一阶段 检索页与列表页；第二阶段 §7.1 贡献说明 |

六人权限：P1 为 Owner，其余五人均为 Write（2026-11-22 核对，六人全部接受邀请）。

---

## 三、提交统计（按人）

```text
$ git shortlog -sne HEAD    # 原始输出为 12 行（同一成员用了本名 / GitHub 昵称两个身份）
```

按人合并后：

| 姓名 | 提交数 | 备注 |
|---|---:|---|
| 邓宇轩 | 65 | 含全部合并提交与主线整合 |
| 吴家溢 | 5 | `cthvme50` 3 次 + `吴家溢` 2 次 |
| 焦名远 | 4 | `JMY-0828` 2 次 + `焦明远` 2 次 |
| 王瑞 | 3 | `wangrui-maker` 2 次 + `王瑞` 1 次 |
| 张超明 | 3 | `张超明` 2 次 + `鲨鱼北` 1 次 |
| 郭子琪 | 2 | `guoziqi-higher` 1 次 + `郭子琪` 1 次 |
| **合计** | **82** | 与 `git rev-list --count HEAD` 一致 |

---

## 四、分支记录（15 条）

### 4.1 第一阶段：10 条（2026-11-14–11-16，均已合并后删除）

| 分支 | 负责人 | 内容 | 合并提交 |
|---|---|---|---|
| `chore/repo-spec` | P1 邓宇轩 | `.gitignore`、PR 模板、CI 工作流、任务书 | `e74225b` |
| `feat/data-extract` | P1 邓宇轩 | 从单文件 HTML 抽 76 条元数据、剥离 87 张 SVG、搬运 76 个 `.c` | `b39738c` |
| `feat/core-render` | P1 邓宇轩 | `eg/` 五个模块 + `app.py` + 样式表 | `12a446b` |
| `docs/req-01` | P2 王瑞 | 需求文档第一章「背景与目标」 | `d288fac` |
| `docs/req-02` | P3 郭子琪 | 需求文档第二章「功能与数据」 | `fc71543`（**含冲突解决**，见 §6.1） |
| `docs/req-03` | P4 张超明 | 需求文档第三章「技术方案与验收」+ 踩坑记录 | `08e73f1` |
| `feat/search` | P6 焦名远 | 列表页计数提示、搜索框快捷键与无结果引导 | `8ac8c87` |
| `docs/ai-log` | P5 吴家溢 | `AI_Prompts_Log.md` 骨架与六人记录 | `b696538` |
| `feat/verify-tests` | P1 邓宇轩 | `verify.py` 12 项、10 个单元测试、分工查询脚本 | `0abb684` |
| `docs/readme` | P1 邓宇轩 | README 定稿：截图、贡献者、协作记录 | `ebd5f61` |

全部为 `--no-ff` 合并，合并后分支删除。

### 4.2 第二阶段：5 条（2026-11-19–11-23，一行一 PR，合并后删除）

| 分支 | 负责人 | 内容 | PR / 合并提交 | 状态 |
|---|---|---|---|---|
| `feature/req-knowledge` | P2 王瑞 | 需求文档重编号 + 新增「二、知识原理」 | PR #1，`311109d`（单线合入，无独立合并节点） | 已合并，已删除 |
| `feature/rep-visual` | P3 郭子琪 | 需求文档新增「四、可视化设计」（分支名把 `req` 误拼成 `rep`，内容无误） | PR #2，`f9dcd94`（单线合入） | 已合并，已删除 |
| `feat/readme-mainfunc` | P4 张超明 | README 补「主要功能」6 条 + 开头口径修正 | PR #3，`3b0514e`（`850a3af` 合入） | 已合并，11-22 删除 |
| `feature/demo-script` | P5 吴家溢 | 新建 `docs/演示脚本.md`；首版合并后按实现订正 12 处，同名分支重建、二次提交 | PR #4 `8493606`；PR #5 `82e5c87`（`22acc18` 合入） | 已合并，已删除 |
| `feature/p6-conflict` | P6 焦名远 | §7.1 贡献说明 + 一次真实冲突处理 | PR #6 `96ab8e6`（冲突合并 `93978d2`） | 已合并，已删除 |

> **为什么 P5 有两个 PR 号**：PR #4 合并后，P1 逐条对照 `render.py` / `codeview.py` / `app.py` 核对演示稿，发现 10 处与实现不符
> （其中 3 处是页面根本没有的功能：滚轮缩放/拖拽平移、详情页填样例数据点运行、`/all` 按章节折叠）。
> P5 在重建的同名分支上补提交 `22acc18`，另开 PR #5 订正 12 处事实与组号，因此 `feature/demo-script` 登记了两个 PR 号。

---

## 五、Pull Request 记录（#1–#6）

6 个 PR **全部 Merged**，合并人均为组长 P1（`NULLFALSE-tech`）。时间为北京时间。

| PR | 标题 | 作者 | 分支 → 目标 | 提交数 | 增删 | 合并提交 | 合并时间 | 合并人 |
|---:|---|---|---|---:|---|---|---|---|
| #1 | docs(req): 需求文档重编号并新增「二、知识原理」 | P2 王瑞（`wangrui-maker`） | `feature/req-knowledge` → `main` | 3 | +62 −30 | `311109d` | 11-19 13:22 | `NULLFALSE-tech` |
| #2 | docs(req): 新增「四、可视化设计」输入-处理-展示-交互 | P3 郭子琪（`guoziqi-higher`） | `feature/rep-visual` → `main` | 1 | +39 −0 | `f9dcd94` | 11-21 11:39 | `NULLFALSE-tech` |
| #3 | docs(readme): 补主要功能六条并统一数据结构口径 | P4 张超明（`shayubei`） | `feat/readme-mainfunc` → `main` | 1 | +10 −1 | `3b0514e` | 11-22 20:25 | `NULLFALSE-tech` |
| #4 | docs: 新增演示视频口播稿（6 分 30 秒分镜） | P5 吴家溢（`cthvme50`） | `feature/demo-script` → `main` | 1 | +50 −0 | `8493606` | 11-22 21:17 | `NULLFALSE-tech` |
| #5 | docs: 新增演示视频口播稿（6 分 30 秒分镜） | P5 吴家溢（`cthvme50`） | `feature/demo-script`（重建）→ `main` | 2 | +2 −2 | `82e5c87` | 11-22 21:56 | `NULLFALSE-tech` |
| #6 | docs(readme): 补 §7.1 P6 任务与贡献说明 | P6 焦名远（`JMY-0828`） | `feature/p6-conflict` → `main` | 3 | +1 −1 | `96ab8e6` | 11-23 11:27 | `NULLFALSE-tech` |

### 5.1 PR 列表页：`Closed 6`，全部 Merged

![GitHub Pull requests 页面，Closed 标签选中，显示 6 个 PR 全部 merged](Git协作记录_图片/01_github_PR列表_Closed6.png)

*图 1　PR 页默认只显示 `Open 0`，点 `Closed` 后才看到 6 个 PR：#1–#6 全为 merged，作者分别为 wangrui-maker、guoziqi-higher、shayubei、cthvme50 ×2、JMY-0828。*

### 5.2 各 PR 页面

**PR #1**（P2 王瑞）：需求文档重编号 + 新增「二、知识原理」；3 个提交，合并提交 `311109d`。

![PR #1 页面](Git协作记录_图片/02_github_PR1_需求文档重编号.jpg)

**PR #2**（P3 郭子琪）：新增「四、可视化设计」；1 个提交，合并提交 `f9dcd94`。

![PR #2 页面](Git协作记录_图片/03_github_PR2_可视化设计.jpg)

**PR #3**（P4 张超明）：README 补主要功能 6 条 + 统一「数据结构」口径；1 个提交，合并提交 `3b0514e`。

![PR #3 页面](Git协作记录_图片/04_github_PR3_主要功能.jpg)

**PR #4**（P5 吴家溢）：新建演示视频口播稿；1 个提交，合并提交 `8493606`。

![PR #4 页面](Git协作记录_图片/05_github_PR4_口播稿新建.jpg)

**PR #5**（P5 吴家溢）：同名分支重建后按实现订正演示稿 12 处；2 个提交，合并提交 `82e5c87`。

![PR #5 页面](Git协作记录_图片/06_github_PR5_口播稿订正.jpg)

**PR #6**（P6 焦名远）：补 §7.1 P6 任务与贡献说明；3 个提交，合并提交 `96ab8e6`，合并前经过一次真实冲突（见 §6.2）。

![PR #6 页面](Git协作记录_图片/07_github_PR6_冲突与贡献说明.jpg)

### 5.3 合并后只有 `main`

![GitHub Branches 页面，只剩 main 一个分支](Git协作记录_图片/08_github_分支页只剩main.png)

*图 2　已合并分支已按规范删除，Branches 页只剩默认分支 `main`；15 条分支的名称与合并提交记录在 `README.md` §6 两张表中（图 3）。*

![README 第六节两张分支表](Git协作记录_图片/09_github_README第六节分支表.png)

*图 3　`README.md` §6：第一阶段 10 条分支与第二阶段 5 条分支（带 PR 号与合并提交）。*

---

## 六、冲突处理记录

### 6.1 第一次真实冲突（第一阶段）：同一张目录表相邻两行

- **涉及分支**：`docs/req-01`（P2 王瑞）与 `docs/req-02`（P3 郭子琪），从同一基线平行分出。
- **撞车位置**：`docs/Project_Requirements_and_Design.md` 的**同一张目录表**，两人各加自己那一行，且两行相邻。
- **Git 报的冲突现场**（合并 `docs/req-02` 时，`CONFLICT (content): Merge conflict in docs/Project_Requirements_and_Design.md`）：

```text
<<<<<<< HEAD
| 一、背景与目标 | P2 王瑞 | 已完成 |
=======
| 二、功能与数据 | P3 郭子琪 | 已完成 |
>>>>>>> docs/req-02
```

- **判断过程（不是无脑选一侧）**：
  1. 两边改的不是同一个单元格——P2 加「一、背景与目标」行，P3 加「二、功能与数据」行；
  2. 两章正文各自写在自己的章节里，互不引用，无语义冲突；
  3. **两行都保留，顺序按章节号排**（一在前、二在后），删掉 `<<<<<<< / ======= / >>>>>>>` 三行标记。
- **记录位置**：`docs/踩坑记录.md` 第 6 条（P4 先遣员记录、P1 补记），`README.md` §6.1 留了同一份精简版。
- **教训**：`data/algos.json` 采用「一条算法一行」的写法，同一行改两个字段就必然冲突；好处是冲突范围永远可控，坏处是并行时要约定「谁改哪个字段」。

![GitHub 上 docs/踩坑记录.md 第 6 条的冲突现场](Git协作记录_图片/10_github_踩坑记录第6条冲突现场.png)

*图 4　`docs/踩坑记录.md` 第 6 条「那次合并冲突是怎么解决的（P1 补记）」，渲染后可见 `<<<<<<< HEAD` / `=======` / `>>>>>>> docs/req-02` 三行标记。*

### 6.2 第二次真实冲突（第二阶段，PR #6）：§7.1 表格改版撞上 P6 单行补充

- **起因**：P6 在基线 `66159bc` 上把 `README.md` §7.1 的 P6 行由「自检加 2 项」改为如实描述（提交 `1a1aec4`，修正行尾误敲后为 `4c33a67`）；
  同时 P1 在 `main` 上把**整张 §7.1 分工表**从 4 列改成 5 列（新增「交付物」「验证方式」两列，提交 `c145725`）。
- **结果**：两人改的是同一块文本所在表格，PR #6 变成 `mergeable=false / dirty`，GitHub 判冲突。
- **解决方式（两边都留）**：**保留五列表结构，把 P6 写明的三个细节（列表计数提示、搜索框快捷键、无结果引导）并进五列表的 P6 行**——一条信息不丢。
  合并提交 `93978d2`（父 `4c33a67` + `c145725`），随后 PR #6 以 `96ab8e6` 合入 `main`。
- **谁解的（如实记录）**：这次由 P1 代为解冲突，是六人里**唯一一次不是本人解掉的冲突**。原因：P6 那边的网络拦住了 GitHub 静态资源 CDN
  （`github.githubassets.com`），PR 页能开、冲突标记能看到，但冲突编辑器（Monaco）渲染不出来，`Mark as resolved` 按钮不出现，刷新无效；
  同一台机器上 `raw.githubusercontent.com` 不可达，而普通文件编辑页可用（他 11-22 的两笔提交就是这样提的）。
  过程见 P6 的网页提交操作流程图（图 5）。
- **教训**：同一张表被两个人同时改时，先看有没有「一个人改整表结构、一个人改单元格」——这类冲突要合并结构再并入内容，不能二选一。

![P6 焦名远 PR #6 网页提交操作流程图](Git协作记录_图片/11_PR6_网页提交操作流程图.jpg)

*图 5　P6 的网页提交操作流程图（2026-11-22）：不走连接器提交，直接在 GitHub 网页编辑页改 §7.1 一行、在同一分支上提交并开 PR。*

### 6.3 另两次口径冲突（非合并冲突，记录在案）

| # | 冲突 | 怎么处理 | 结果 |
|---|---|---|---|
| 1 | 第二阶段开工时，同一人的任务在两份文档里写成两件事：任务卡写「更新 README §7.1 引导语与整表」，`README.md` §7.1 写「README 补主要功能 6 条 + 口径巡检」 | 以 README §7.1（仓库现行口径）为准，任务卡视为一次性快照；PR #3 原样合并 | `README.md` §6.2 记录经过；教训是「一处定义、多处引用」 |
| 2 | P5 演示稿首版与实现不符：10 处描述对不上，其中 3 处是页面根本没有的功能（滚轮缩放/拖拽平移、详情页填数据点运行、`/all` 折叠） | P1 逐条对照 `eg/render.py`、`eg/codeview.py`、`app.py` 核对；P5 同名分支重建、以 PR #5 订正 12 处 | 合并 `82e5c87`；`README.md` §6 注明返工来由 |

---

## 七、协作效果

- 6 个 PR 全部合并，`main` 在每次合并前 `verify.py` 12 项全绿；`unittest` 10 项通过。
- 15 条分支各有明确负责人与单一主题；合并后删除，历史留在 `git log --graph` 与 §四 两张表。
- 两次真实冲突都写进了记录并留下截图：一次是并行分支抢相邻行（§6.1），一次是表格改版撞上单行补充（§6.2）。
- 一处返工（P5 演示稿）被完整记录，没有悄悄覆盖（§6.3）。

### `git log --graph` 全历史

![git log --graph --oneline --decorate origin/main 的完整输出](Git协作记录_图片/12_git_history_graph.png)

*图 6　`git log --graph --oneline --decorate origin/main`（116 行，2026-12-22 导出）。顶部 `a24e88e` 为当前 main；图中可见 `e74225b`…`ebd5f61` 的第一阶段 10 个合并节点、`3b0514e`/`8493606`/`82e5c87`/`96ab8e6` 的 PR 合并节点，以及 `93978d2` 的冲突合并（位于 `96ab8e6` 下方分叉处）。*

---

## 八、可复核命令

```bash
git clone https://github.com/NULLFALSE-tech/Algorithm-graph.git
cd Algorithm-graph

git rev-list --count HEAD                                # 82  提交总数
git rev-list --count --merges HEAD                       # 16  合并节点
git rev-list --count --first-parent --no-merges HEAD     # 38  直推 main 的非合并提交
git shortlog -sne HEAD                                   # 按作者统计（本名与昵称分列）
git log --graph --oneline --decorate origin/main         # 图 6 的来源
git ls-remote --heads origin                             # 远程只剩 refs/heads/main
python tools/verify.py                                   # 12 项全过
python -m unittest discover -s tests -q                  # 10 项通过
```

> 以上数字以 `a24e88e` 为基准。之后若继续提交，`git rev-list` 的数值会顺延；PR #1–#6、15 条分支、16 个合并节点不变。

---

## 九、截图与素材清单

| # | 文件（`Git协作记录_图片/`） | 内容 | 来源 |
|---:|---|---|---|
| 1 | `01_github_PR列表_Closed6.png` | PR 列表：`Closed 6`，6 个 PR 全 Merged | GitHub Pull requests 页 |
| 2 | `02_github_PR1_需求文档重编号.jpg` | PR #1 详情 | GitHub |
| 3 | `03_github_PR2_可视化设计.jpg` | PR #2 详情 | GitHub |
| 4 | `04_github_PR3_主要功能.jpg` | PR #3 详情 | GitHub |
| 5 | `05_github_PR4_口播稿新建.jpg` | PR #4 详情 | GitHub |
| 6 | `06_github_PR5_口播稿订正.jpg` | PR #5 详情 | GitHub |
| 7 | `07_github_PR6_冲突与贡献说明.jpg` | PR #6 详情 | GitHub |
| 8 | `08_github_分支页只剩main.png` | Branches 页只剩 `main` | GitHub |
| 9 | `09_github_README第六节分支表.png` | README §6 两张分支表 | GitHub |
| 10 | `10_github_踩坑记录第6条冲突现场.png` | 踩坑记录第 6 条（冲突三行标记） | GitHub |
| 11 | `11_PR6_网页提交操作流程图.jpg` | P6 网页提交 6 步流程图 | 2026-11-22 制作 |
| 12 | `12_git_history_graph.png` | `git log --graph --oneline --decorate` 全图 | 本地 git 实际输出渲染 |

*另：`结课作业/_录屏操作卡_2026-11-29/` 中保存了 11-29 录屏前抓取的一批 GitHub 页面原始截图（PR 列表、Branches、README §6、踩坑记录、AI 日志），与本文图 1–4 同源。*
