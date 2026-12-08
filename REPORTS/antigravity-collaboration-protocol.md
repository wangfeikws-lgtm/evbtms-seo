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
