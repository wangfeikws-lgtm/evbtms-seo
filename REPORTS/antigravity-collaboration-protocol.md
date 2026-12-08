# Antigravity 协作对接协议（Peter 2026-12-08 定）

三方共用一个仓库 wangfeikws-lgtm/evbtms-seo，不靠聊天传稿。

## 分工
- Muse：查词锁主词、SERP 调研、写 brief、审稿、ZeroGPT 检测、发布、前台核验、管线表回填。
- Antigravity：按 brief 写英文稿初稿，交到 REPORTS/。
- Codex：每日 GSC/GA4 数据快照、站内实施、公开面核验记录。
- Peter：给真实素材、做选择题、点批准。

## 派工
Muse 每天在 DAILY_PLAN.md / TASKS.md 顶节给 Antigravity 派 1 篇，写明：编号、主词（量/KD/意图）、承接页、内链清单、事实红线、交稿文件路径、死线（上午 10:15 前）。

## 交稿
Antigravity 把稿交到 REPORTS/AG-YYYYMMDD-<slug>-draft.md，文件头写：编号、主词、标题、字数、自查（参数来源/内链/FAQ）。
Muse 收到后审稿＋检测：过线直接发布并回填管线表；不过线在 TASKS 顶节写明问题退回，Antigravity 改后重交同一文件。

## 共享事实源
- 词表：REPORTS/keyword-data-shared.md（查词结果都记这里）
- 管线表：REPORTS/article-pipeline-and-inventory.md（查重、发布记录）
- 产品事实以仓库既有规格为准，不编参数/认证/案例。

## 状态流转
READY（已派工）→ DOING（Antigravity 写稿中）→ REVIEW（已交稿待 Muse 审）→ VERIFIED（已发布核验）／退回 READY（写明问题）。

## 查词同步（Peter 2026-12-08 定）
Muse 每天查的词当天全部同步进共享词表 REPORTS/keyword-data-shared.md 并推仓，Antigravity 写稿前先读词表最新版选词/核量；新查到的有量词由 Muse 排进写稿包或派工，不只查不落地。

## 写文章要求（Peter 定，Antigravity 必读）
1. 动笔前：主词必须有量（共享词表核过量/KD/意图），一词一页，无量词不开题；先看 SERP 首页在讲什么，角度避开已发文章不撞题。
2. 写法：大白话、短句、口语化，厂家第一人称，带车间/项目细节；开头先给简短直接答案，再展开；关键数字注明来源；文末 FAQ 4-5 个。
3. 禁 AI 味：不用 delve/furthermore/moreover/it's important to note/in conclusion；不堆破折号；不写等长段落；不用「不是 X 是 Y」对仗和三连排比；不数着来列一二三；不写安全正确的废话，要有真实观点和取舍。
4. 事实红线：不编参数、认证、客户案例、测试数据；产品数字只用 brief 给的或仓库规格；不确定就写未确认。
5. 内链：按 brief 清单加，锚文本用目标词原词；每篇必链对应产品页和询盘入口。
6. 特色图：不重复用同一张，按主题场景配图；产品主体用 EVLINK 真实产品图，禁 AI 生成产品图冒充；无图先报 Muse 向 Peter 要。
7. 交稿格式：纯正文版（标题、正文、FAQ、来源、内链），文件头写编号/主词/量KD/字数；SERP brief、事实账本等过程内容不混进正文。
8. 检测与发布：Muse 做 ZeroGPT 两半检测（≤30% 过线直发；不过线按路线 A 当天特批或退回重写，不手工改句降分）；Antigravity 不直接发布。

## 交稿通道补充（2026-12-08 核实）
仓库是公开仓库，任何人可读；写入需要 GitHub 写权限凭证，Antigravity 当前没有，不能直接上传属实。现阶段：Antigravity 写完初稿由 Peter 转发给 Muse（贴全文或发文件），Muse 上传到 REPORTS/AG-YYYYMMDD-<slug>-draft.md 并继续审稿/检测/发布。不要把 GitHub 密码或 token 发到聊天或写进仓库。以后 Antigravity 环境登录 Peter 的 GitHub 或被加为协作者后，再恢复直接 commit/push。同步内容（查词/brief/写作要求/产品计划）仍由 Muse 推仓，Antigravity 只读即可。

## 授权直传（Peter 2026-12-08 12:53 定）
Peter 决定给 Antigravity 账号授权直接上传，不走转发。账号密码/token 不经 Muse、不进聊天和仓库，由 Peter 本人在 Antigravity 环境完成 GitHub 登录授权。Antigravity 先在 REPORTS/ 建 AG-ACCESS-TEST.md 做测试 commit/push 并回报 commit 号；Muse 在仓库核实落地后，恢复它直接交稿到 REPORTS/AG-YYYYMMDD-<slug>-draft.md；核实前保留 Peter 转发兜底。
