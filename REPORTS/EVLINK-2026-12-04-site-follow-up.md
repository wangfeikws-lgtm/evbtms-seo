# EVLINK 新站补充优化与公开验收 · 2026-12-04

## 两篇已发布文章的特色图

| 文章 | 改前 | 改后 | WordPress 媒体 |
|---|---|---|---|
| [Mining Truck Thermal Management: What an Electric Haul Truck Actually Needs](https://evbtms.com/mining-truck-thermal-management/) | 通用 BTMS JPEG，媒体 9665 | 独立矿区运输工况示意图，WebP，1536×1024，286,502 字节 | [10882](https://evbtms.com/wp-content/uploads/2026/12/electric-mining-truck-thermal-management-haul-cycle.webp) |
| [How Does a Battery Thermal Management System Work on an Electric Bus?](https://evbtms.com/how-battery-thermal-management-system-works-electric-bus/) | 5 kW BTMS 产品实拍 PNG，媒体 3618 | 同一张实拍图无损转换为 WebP，1523×1032，667,224 字节 | [10883](https://evbtms.com/wp-content/uploads/2026/12/evlink-5kw-btms-for-electric-bus.webp) |

两张图片均添加了对应英文 Alt。矿卡图的媒体文字标为工况示意。两篇文章使用原文章 ID 更新特色图。后台读回标题、正文、摘要、URL 和首次发布时间一致。公开 URL 均返回 HTTP 200，公开 WordPress REST 读到新媒体 ID，常规页面与独立查询请求的 `og:image` 均为对应的新 WebP。两个公开图片响应为 `image/webp`，文件哈希与上传前的选定图片一致。

以 11 月 30 日至 12 月 4 日上午新增的 8 篇文章为统计范围，更新后 7 篇已设 WebP 特色图。T8-12 发布仍在位，特色图待一张未使用过的 HVH-R1402 实物图。 [T8-12](https://evbtms.com/integrated-vs-split-chopper-brake-architectures/)

## 390px 公开站手机询盘路径

2026-12-04 13:00（北京时间），Chrome 390×844 触屏视口。新会话访问公开页，选择拒绝 Cookie 后，通过可见按钮实际操作。

- [三合一控制器](https://evbtms.com/products/three-in-one-controller/) HTTP 200。点击首屏 “Discuss Your Controller Project” 打开弹窗 5418。表单 6 个字段，滚动后 “Submit Form” 可达、启用且点击位置未被盖住。打开前后页面宽度均为 390px。这条结果补齐 12 月 1 日镜像测试留下的手机弹窗待验项。
- [HVCH 主产品页](https://evbtms.com/products/high-voltage-coolant-heater/) HTTP 200。点击 “Discuss your project” 跳转到 [联系页](https://evbtms.com/contact/)。表单 6 个字段，滚动后提交按钮可达且启用。两页文档宽度均为 390px。
- 未填写或提交测试询盘。验收范围为两个公开询盘入口到提交控件。截图和测试明细保存在 EVLINK 本地工作区 `reports/EVLINK-2026-12-04-mobile-enquiry/`。

## PTC 选型指南搜索标题

- 页面 [High Voltage PTC Heater Selection Guide for EVs](https://evbtms.com/high-voltage-ptc-heater-selection-guide/)，WordPress 文章 10465。
- GSC 截至 2026-12-01。近 28 天 278 次曝光、3 次点击、CTR 1.08%、平均排名 9.33。近 7 天 95 次曝光、2 次点击、CTR 2.11%、平均排名 7.38。 [GSC 基线](../hidden_files/gsc-snapshots/EVLINK-GSC-GA4-snapshot-2026-12-01.json)
- 改前 `High Voltage PTC Heater Selection Guide for EVs | 6–35 kW, 400–1100V`。
- 改后 `High Voltage PTC Heater Selection Guide for EVs | EVLINK`。选型主词保留，搜索标题去掉待确认适用范围的数值。
- 修改字段为 Rank Math SEO Title。回读验证 H1、摘要、正文、canonical、robots、特色图、文章链接和首次发布时间一致。LiteSpeed 按单一文章 URL 清理缓存后，普通公开 URL 返回 HTTP 200，HTML 标题为新值。
- 正文仍有三处 1100 V 表述，已纳入 [HVCH 参数复核](2026-12-01-hvch-spec-closeout.md) 的待确认范围。后续以 Google 实际展示标题、同页查询明细和等长窗口点击率验收。
- 独立 SEO 看板在当前连接中未列出。已核截止日与数据保留在仓库联合快照。
