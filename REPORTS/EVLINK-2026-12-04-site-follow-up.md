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

## 首页页脚、BTMS 和 D 系列收尾

- [首页](https://evbtms.com/) 页脚既有隐藏规则通过实测。1440px 桌面与 390px 手机视口下，旧站链接仍在页脚源码，访客界面不可见。以 [BTMS 总页](https://evbtms.com/products/battery-thermal-management-system/) 作内页对照，其旧站页脚链接仍显示。此轮查验只覆盖这两个公开页面。
- BTMS 总页在 1440px 和 390px 均返回 200、有一个可见 H1，无页面横向溢出。3 kW、5 kW、12 kW 卡片的链接均返回 200，三个型号页 canonical 与各自链接一致。
- [GSC 联合快照](../hidden_files/gsc-snapshots/EVLINK-GSC-GA4-snapshot-2026-12-01.json) 截至 12 月 1 日，下面的排名是各 URL 全部可统计查询的平均值。

| BTMS URL | 近 7 天点击／曝光／平均排名 | 近 28 天点击／曝光／平均排名 |
|---|---:|---:|
| 产品总页 | 0／21／43.14 | 0／40／49.85 |
| 3 kW 型号 | 0／1／19.00 | 0／4／5.75 |
| 5 kW 型号 | 2／7／5.29 | 4／23／5.13 |
| 12 kW 型号 | 1／8／8.63 | 1／20／31.25 |

截至 11 月 29 日的滚动 28 天，5 kW 为 3 点击、19 曝光、平均排名 5.05。截至 12 月 1 日为 4 点击、23 曝光、平均排名 5.13。两个窗口重叠，5 kW 样本也较小，暂只记为连续出现点击。总页的近期曝光尚未转成点击。本轮完成候补 C-1 核验，保留页面结构和型号分工。

[新 D 系列详情页](https://evbtms.com/d-series-dual-flow-ptc-coolant-heater/) 公开回读 200、canonical 正常。Semrush 美国库对新增选题词 `dual zone coolant heater`、`dual circuit coolant heater` 均未返回数据。共享词表原有 `dual flow PTC coolant heater` 也无量值。候补 C-2 结论为暂缓新文章，现有产品详情承接双流道选型。矿卡大类词 `electric mining truck` 已有 110/月的美国库记录，继续以矿卡应用页承接整车方案；此大类数据不作为 T8-13 制动电阻长尾的搜索量依据。 [共享词表](keyword-data-shared.md)

待办保留 T8-12 新实物图、T8-13 主词及配图、PTC-1202 改题方向和独立 SEO 看板同步。今日 GSC 及 GA4 联合数据已入仓，独立看板待取得对应页面。

## Q 系列电压原表核对与更正

用户指定的 11 月 24 日双语原始参数表中，`Q系列!C2` 是 600 V 或 800 V DC 额定（可定制），`Q系列!C3` 是额定电压 ±25%，`Q系列!C4` 是 15–35 kW。按原表计算，600 V 额定对应 450–750 V，800 V 额定对应 600–1,000 V。原表没有列出 1,100 V 对应的获批定制型号。计算值用于解释系列口径，具体型号的工作范围以配置确认。

- HVCH 总页原有 11 个位置，包括 8 张 Q 卡片、比较表、正文和 FAQ，改用系列额定选项与配置确认说明。选型指南原有 3 处改用相同口径。普通公开页面已经回读新内容。
- Q1 至 Q4 型号页只将原先套用的通用 400–1100 V 改为按具体配置确认，避免从系列表反推单个型号。Q1 和 Q2 的搜索摘要、WPCode 10644 中 Q1 至 Q4 的 Product 描述均已同步。公开回读六页均返回 200，HTML 中没有旧 1100 V 表述，Q1 至 Q4 的原 Product 节点均在位。改前页面数据已在本地留存。
- 确认 1,100 V 定制方案仍需要工程提供具体型号和获批电压窗口。A、H 和 F35 的差异仍按原工程清单处理。 [HVCH 产品页](https://evbtms.com/products/high-voltage-coolant-heater/) · [PTC 选型指南](https://evbtms.com/high-voltage-ptc-heater-selection-guide/)

## 制动电阻与 PTC 文章余项

- **T8-12** 已发布。复核产品资料目录里的 4 个图片文件，只有同角度产品图及 CAD 图，未核实到新的实物角度。继续待新实物素材。 [已发布文章](https://evbtms.com/integrated-vs-split-chopper-brake-architectures/)
- **T8-13**。本轮补查 `braking resistors for mining trucks`、`mining truck dynamic braking resistor`，Semrush 美国库均无数据，三条备选核完。大纲已改掉把电阻视作所有整车唯一制动能量路径的说法。正文与独立特色图留待主词及素材具备后推进。 [大纲](T8-13-braking-resistors-electric-mining-trucks-brief.md)
- **PTC-1202**。新方向为将原寿命问答改成现有选型指南的采购核验 FAQ。美国库 `ptc heater troubleshooting`、`ptc heater testing`、`coolant heater not working` 未返回数据，`ptc heater failure` 返回 0。保留原稿，独立文章暂缓。下面英文段由 Codex 整理，待审阅。

**What should I ask a supplier about heater service life?**

Ask for the life-test record for the exact part number. Look for heating hours, power-on cycles, coolant conditions, the voltage window and what the supplier counted as a failure. Compare the test cycle with your vehicle's cold starts and normal shifts. Ask separately which limits the warranty covers.

## 独立 SEO 看板同步记录

GSC 与 GA4 共用截止日 12 月 1 日。近 7 天为 15 次自然点击、1,080 次曝光、CTR 1.39%、平均排名 25.01、GA4 全渠道会话 124。近 28 天为 36 次自然点击、2,883 次曝光、CTR 1.25%、平均排名 27.12、GA4 全渠道会话 249。数据已在联合快照及任务台账可读。当前可访问的 Pages/Spaces 仍无独立看板入口，等待原看板链接或页面权限。 [联合快照](../hidden_files/gsc-snapshots/EVLINK-GSC-GA4-snapshot-2026-12-01.json)

## PTC 寿命 FAQ 上线与制动电阻复核

- 12 月 4 日，Codex 将上节英文寿命 FAQ 加入既有 PTC 选型指南的 Frequently Asked Questions。公开 URL 返回 200，问答已在页内显示，标题仍为 `High Voltage PTC Heater Selection Guide for EVs | EVLINK`。现有文章 ID、正文其余内容、首次发布时间、链接和特色图均已回读核对。PTC-1202 以现有内容更新交付。 [查看 FAQ](https://evbtms.com/high-voltage-ptc-heater-selection-guide/#frequently-asked-questions)
- Semrush 美国库补查 `dynamic braking resistor`，月搜索量 210、KD 9。`liquid cooled braking resistor` 未返回数据。公开搜索样本中有工业 AC 驱动器的制动电阻说明，210 属于大词的搜索量。T8-13 的矿卡采购主词仍待证据，保留大纲。 [工业驱动器厂商资料](https://moen.nidec.com/drives/-/media/Project/Nidec/ControlTechniques/documents/en-us/bro_unim_access.ashx?la=en-us#page=22)
- T8-12 的公开 WordPress 记录仍为无特色图，现有素材目录无新角度实拍。矿卡稿已按最新发布记录核对为媒体 10884，确认为 WebP，与缺图的 T8-12 分开统计。 [矿卡稿当前图片](https://evbtms.com/wp-content/uploads/2026/12/electric-mining-truck-thermal-management-haul-cycle-1.webp)

## 全站旧电压表述复查

公开读取文章站点地图与页面站点地图，共 151 个 URL，全部返回 200。继前一轮六页修订后，另发现 12 个公开页面有 30 处旧 1100 V 表述。本轮在下列页面逐处修订，以 11 月 24 日原表的 Q 系列额定选项 600 V／800 V DC 为准。涉及车型选型时，改为核对实际最低与最高电压。定制 1100 V 型号仍待工程签认。

| 网页 | 修改处数 | 普通公开链接复验 |
|---|---:|---|
| [定制高压 PTC](https://evbtms.com/custom-high-voltage-ptc-heater/) | 4 | 200，旧表述 0 处 |
| [电车热泵与 PTC 对比](https://evbtms.com/electric-vehicle-heat-pump-vs-ptc-heater/) | 1 | 200，旧表述 0 处 |
| [电巴冷却液加热器](https://evbtms.com/high-voltage-coolant-heater-electric-bus/) | 3 | 200，旧表述 0 处 |
| [EV 座舱热管理](https://evbtms.com/cabin-thermal-management-evs/) | 2 | 200，旧表述 0 处 |
| [HVCH 尺寸与功率选型](https://evbtms.com/high-voltage-coolant-heater-sizing-evs/) | 4 | 200，旧表述 0 处 |
| [HVCH 选型询价](https://evbtms.com/high-voltage-coolant-heater-selection-quote/) | 1 | 200，旧表述 0 处 |
| [EV 平台 PTC 集成](https://evbtms.com/high-voltage-ptc-heater-for-ev-platforms/) | 4 | 200，旧表述 0 处 |
| [HVCH 制造商比较](https://evbtms.com/high-voltage-coolant-heater-manufacturers/) | 2 | 200，旧表述 0 处 |
| [汽车 PTC 加热器](https://evbtms.com/ptc-heater-automotive/) | 2 | 200，旧表述 0 处 |
| [EV PTC 市场](https://evbtms.com/ptc-heater-for-ev-market/) | 1 | 200，旧表述 0 处 |
| [PTC 加热器制造商](https://evbtms.com/ptc-heater-manufacturer/) | 3 | 200，旧表述 0 处 |
| [PTC 加热器原理](https://evbtms.com/what-is-a-ptc-heater/) | 3 | 200，旧表述 0 处 |

WordPress 回读确认这 12 个页面保留原标题、URL、特色图和首次发布日期。制造商比较文章的 Elementor 渲染缓存已重新生成并单页回读。

## 制动电阻素材和关键词补充

- 复查 EVLINK 原制动电阻产品目录全部 9 页。目录第 2 页展示同一圆柱设计的斜视和侧视渲染图，目录示意图不能作为新角度实拍的证据。T8-12 已上线，特色图继续等待新实物图。
- Semrush 美国库另查 `haul truck braking resistor`、`mining truck brake resistor`、`mining truck retarder`，三词均未返回数据。T8-13 保留已交大纲，等待矿卡制动电阻购买意图的主词与独立图源。
- 当前连接仍未列出独立 SEO 看板。联合数据的仓库记录可用，原看板同步待取得页面链接或权限。
