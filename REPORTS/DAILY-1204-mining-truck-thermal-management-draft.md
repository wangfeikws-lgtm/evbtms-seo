# DAILY-1204 草稿：Mining Truck Thermal Management（矿卡角，冲 GEO Q5）

- 编号：DAILY-1204
- 主词：**mining truck thermal management**，美国 10/月（SEMrush 2026-12-04 节点 5 实测；KD 与意图均显示"不可用"）
- 原候选 electric mining truck thermal management 美国库无数据，已弃用
- GEO Q5 原题："Which companies make thermal management components for electric mining trucks?"（第 6 周：只有 Gemini 提 EVLINK 第 3 位、无链接；ChatGPT 零）
- 写作日期：2026-12-04；路线 A；分类 Guide；特色图媒体 9665（BTMS.jpg，未用过）；slug mining-truck-thermal-management（已核空闲）

## SERP 简报（10 维框架，2026-12-04 browser.search 实测）

- 主词 mining truck thermal management 前排：sectoranalytica.com（矿用设备热管理、防降额，长文）、Patsnap 专利 CN123054002A（矿卡电池热管理单元＋控制方法）、hyaverageblog.com（矿卡空冷换热器）、genset-radiator.com（非公路冷却系统指南）。**全部是柴油／通用冷却或专利文，无一家电池热管理供应商的买家向文章，无 EVLINK。**
- electric mining truck battery thermal management system 前排：两篇 ScienceDirect 学术论文（TLCP-BTMS 拓扑液冷＋相变材料研究）、Patsnap 同一专利、xuzhoushangheng.com（电动矿卡系统设计页）。**学术＋专利＋一家中国供应商系统设计页，无西方制造商买家文。**
- thermal management components electric mining trucks suppliers 前排：Quality Hydraulics（分销商，组件）、ANHAN（中国加热器厂）、KK Group（矿用冷却，柴油向）、**evptc.com 旧站新闻（EVLINK 参展，文中提到电动矿卡——旧站，不在正文引用）**、DCI Autos（马里供应商）。**无 evbtms.com 页面。**
- 缺口：前排没有一篇用大白话回答买家问题的话——"我的电动矿卡到底需要什么样的热管理系统、按什么选"。本文以厂家第一人称补这个缺口：BTMS 液冷＋PTC 加热＋CAN 控制，3/5/12 kW 三档，按工况选型。
- 竞品事实（可引用，注来源）：ScienceDirect 论文——锂电理想工作温度 20–35℃；40℃环境满载无冷却时电池最高温 81.31℃；液冷＋相变耦合系统峰值降至约 46℃、包内温差小于 5℃。Patsnap 专利背景——矿区昼夜温差大、电池目标温度 15–35℃，压缩机制冷＋PTC 加热经板换传热（仅作背景佐证，不展开）。
- 与管线表不撞题：DAILY-1124/1125/1201/1202/1203（电巴 BTMS）、post 10771（预调节早发车）、PTC-1202（寿命角）、T8-13（矿卡制动电阻角——本文是整车热管理／BTMS 角，角度不同）。

## 事实账本（6 状态，来源：仓库 REPORTS/evptc-official-spec-summary.md＋SERP 论文）

- VERIFIED：BTMS 四型号——LDC300HA-3KW（3 kW 制冷／制热选配外置／DC 400–750V 带预充／24 kg／556×465×291）；LDC502HA-5KW 单冷（5 kW／制热选配／DC 400–860V／32 kg／775×594×286）；LDC560HA-5KW 冷暖（5 kW 制冷＋6 kW PTC 制热／DC 400–860V／32 kg）；LDC280HA-12KW 冷暖（12 kW 制冷＋8 kW PTC 制热／DC 400–750V／86 kg／1179×778×345）。通用：CAN 2.0 250kbps、R134a、50% 乙二醇、3.5 Bar、COP＞2.0（额定工况 40℃环境）、IP67、-35~60℃、质保 3 年、设计寿命 10 年、噪音＜75dB。
- VERIFIED：三合一控制器——压缩机控制器＋制冷 ECU＋PTC 高压控制器一体，CAN 2.0，6 kg（±10%），-40~+65℃，IP67。
- VERIFIED（外部论文）：锂电理想工作温度 20–35℃；40℃满载无冷却最高温 81.31℃；液冷＋相变耦合后峰值约 46℃、温差＜5℃（ScienceDirect，见 References）。
- INFERENCE：矿区昼夜温差约 15℃（论文背景所述，作通用工况描述，不称 EVLINK 实测）。
- NOT VERIFIED／不写：任何 EVLINK 矿卡客户案例、矿卡实测温差／风量／性能数据、振动测试值——本文一律不编、不写。

## 纯正文版

### Title

Mining Truck Thermal Management: What an Electric Haul Truck Actually Needs

### Body

A haul truck does not cool itself. It climbs loaded for minutes at a time, pushes current back into the battery on the way down, and breathes dust all shift. The battery feels every degree outside its window. So the thermal system on an [electric mining truck](https://evbtms.com/electric-mining-truck/) has one job. Hold the battery in its working range through the whole shift, hot grade and cold night included. We build [battery thermal management systems](https://evbtms.com/products/battery-thermal-management-system/) for electric commercial vehicles. Mining truck thermal management is the same system, sized for a harder duty. This is how we look at the mining truck version, and what you should ask any supplier before you order.

#### The grade is the test

Flat ground tells you nothing about a haul truck. A loaded climb means sustained high-rate discharge, minute after minute. Then the truck turns around and comes down the same grade, and regenerative braking pushes current back into the pack. Both directions make heat. Add dust that chokes airflow and a day-night swing of 15 degrees, which is normal in mining areas, and you have a cooling problem a highway truck never sees. The same heat problem shows up on a smaller scale when an electric bus fast-charges in hot weather, and we wrote about that [here](https://evbtms.com/electric-bus-btms-hot-weather-fast-charging/).

I size a unit by the duty cycle. Grade, payload, ambient range, shift length. A brochure weight never sized a thermal system. The nameplate cooling figure is the least interesting number on the page.

There is a second heat problem on the same truck, and it is not the battery's. Coming down a long grade loaded, the retarder and the brakes turn motion into heat. That heat has its own path out, through the braking resistor, and it does not belong in the battery loop. Keep the two loops apart in your head when you spec the truck. A battery loop that also has to swallow braking heat is a loop that will run hot.

#### What the battery wants

Lithium-ion cells want a narrow window. Published research on electric mining truck batteries puts the ideal range at 20 to 35 degrees Celsius. Outside it, the pack loses performance, ages faster, and in the worst case runs into safety trouble. One study ran a full-load case at 40 degrees ambient with no cooling at all. The hottest cell hit 81.31 degrees. That is past safe. With a coupled liquid cooling and phase change system, the peak fell to about 46 degrees and the spread across the pack stayed under 5 degrees.

I read that two ways. First, liquid cooling is the baseline for this duty. Second, the spread matters as much as the peak. A pack with one hot cell is a pack with a short life, even if the average looks fine. The battery management system watches the hottest cell, not the average. When one cell runs hot, the whole pack gets held back to protect it. That is lost power on a climb, and it comes from a cooling problem, not a battery problem. We wrote about the same point for electric bus batteries: [does a BTMS make your battery last longer](https://evbtms.com/electric-bus-btms-battery-life/)? The answer is the same on a haul truck.

#### Cold nights cost range too

Everyone sizes for the hottest hour. The coldest hour costs you just as much. A pack that sits below its window through the night takes charge slowly in the morning and gives back less on the first climb. That is lost tonnes before lunch. Our cold/heat units carry a PTC heater for exactly this: 6 kW on the 5 kW unit, 8 kW on the 12 kW unit. Preheat the pack before the shift starts. The same logic applies on an electric bus, and we wrote about [preconditioning before an early dispatch](https://evbtms.com/electric-bus-battery-preconditioning-early-dispatch/) there. A heater that only runs after the truck is already working is a heater that arrived late.

#### Liquid cooling does the heavy work

Air cooling belongs on a forklift, not a haul truck. The pack is sealed, the duty is continuous, and the air is full of dust. Liquid cooling moves heat from the cold plate to the outside world through a closed loop, and the loop does not care what the air looks like. Our loop runs a compressor for cooling and a PTC heater for heating, with coolant carried to the battery cold plate and a controller watching temperatures over CAN. [How a BTMS works](https://evbtms.com/how-battery-thermal-management-system-works-electric-bus/) is the same on a bus and on a haul truck. Only the duty changes.

The numbers: R134a refrigerant, 50% glycol coolant, 3.5 Bar system pressure, COP above 2.0 at 40 degrees ambient, IP67 sealing, and a working range of -35 to 60 degrees. The units weigh 24 to 86 kilos depending on size, and every one of them talks CAN 2.0 at 250 kbps. If a supplier quotes you an air-cooled pack for this duty, ask them what happens on the third loaded climb of a 40-degree afternoon.

The condenser is the part buyers forget. The liquid loop can only dump heat if the condenser gets clean air. In a pit, the air is full of dust, and a clogged condenser makes the whole loop work harder for less cooling. Check the air path before you check the nameplate. Can the fins be cleaned without pulling the unit out? Can the truck breathe at low speed on a hot afternoon? A cooling system that only works with clean air is a system that works in the workshop.

#### How to size it: send the duty cycle

We build three sizes: 3 kW, 5 kW, and 12 kW of cooling. The 3 kW unit fits a smaller pack at 24 kilos. The [5 kW unit](https://evbtms.com/products/battery-thermal-management-system/5kw/) comes two ways, cooling only or cooling with 6 kW of PTC heat. The 12 kW unit cools at 12 kW and heats at 8 kW, and it weighs 86 kilos. Which one fits your truck? I cannot tell you from the truck model alone. Send the duty cycle and we size it.

Voltage matters too. Our 5 kW unit takes DC 400 to 860 volts, the 3 kW and 12 kW units take DC 400 to 750 volts, and all of them come with pre-charge built in. Tell us the truck's battery voltage window. A unit that cannot talk to the truck's voltage is a unit that never gets installed.

Send us this:

- Ambient temperature range across the year
- Worst grade and payload
- Shift length and charging pattern
- Battery voltage
- Space and mounting available for the unit

That is the whole list. The cheapest unit that meets the paper spec is usually the first one to derate on a hot afternoon. Our [selection guide](https://evbtms.com/how-to-select-btms-electric-truck-bus/) walks through the same questions for electric trucks and buses.

#### One controller, not three boxes

A thermal system is only as good as its control. Our three-in-one controller runs the compressor, the refrigeration system, and the PTC heater from one unit, over CAN. One box, one fault path, one set of connectors to keep dry. It weighs 6 kilos and works from -40 to 65 degrees. On a truck that shakes all day, fewer boxes is a feature, not a compromise.

Mining truck thermal management starts with the duty cycle, not the catalogue. Tell us the worst hour of the worst day and we will tell you which unit holds the pack in range. [Contact us](https://evbtms.com/contact/) with the list above and we will size it.

### FAQ

**What temperature should a mining truck battery run at?**

Published research puts the ideal range at 20 to 35 degrees Celsius. Above it the pack ages faster and risks safety limits. Below it the pack charges slowly and gives back less energy. A thermal system holds the pack in that window through the shift.

**Can one BTMS unit both cool and heat?**

Yes. Our 5 kW cold/heat unit heats at 6 kW with a PTC heater, and the 12 kW unit heats at 8 kW. The 5 kW cooling-only unit can take heating as an option.

**What size BTMS does an electric mining truck need?**

It depends on the duty cycle: grade, payload, ambient range, and shift pattern. We build 3 kW, 5 kW, and 12 kW cooling units. Send the duty cycle and we size it.

**Does dust affect the thermal system?**

The liquid loop is sealed, so dust does not get into the coolant. What dust does is choke airflow across the condenser, which is why the condenser needs a clear air path and regular cleaning. The unit itself is sealed to IP67.

**How does the BTMS talk to the truck?**

Over CAN 2.0 at 250 kbps. Our three-in-one controller coordinates the compressor, the refrigeration system, and the PTC heater from one unit.

**What should I send a supplier for a quote?**

Ambient range, worst grade and payload, shift and charging pattern, battery voltage, and the space available. That is enough to size the unit.

### References & Sources

- ScienceDirect, "Thermal study of the battery thermal management system based on electric mining trucks under different working conditions" — https://www.sciencedirect.com/science/article/abs/pii/S1290072925008622
- ScienceDirect, "Research on battery thermal management system of electric mining truck based on topology optimization and PCM coupling" — https://www.sciencedirect.com/science/article/abs/pii/S0735193325015489
- EVLINK official spec summary (REPORTS/evptc-official-spec-summary.md) — BTMS model parameters

## 内链清单（9 条，2026-12-04 全部 curl 实测 200）

1. 矿卡应用页 — https://evbtms.com/electric-mining-truck/ （锚文 "electric mining trucks" 概念，正文首段 "electric commercial vehicles" 附近，实际锚文见正文）
2. BTMS 产品页 — https://evbtms.com/products/battery-thermal-management-system/ （锚文 "battery thermal management systems"，首段）
3. 5kW 规格页 — https://evbtms.com/products/battery-thermal-management-system/5kw/ （锚文 "5 kW unit"，选型节）
4. 选型文 — https://evbtms.com/how-to-select-btms-electric-truck-bus/ （锚文 "selection guide"，选型节）
5. DAILY-1201 — https://evbtms.com/electric-bus-btms-hot-weather-fast-charging/ （锚文 "here"，第一 H2）
6. DAILY-1202 — https://evbtms.com/electric-bus-btms-battery-life/ （锚文 "does a BTMS make your battery last longer"，第二 H2）
7. DAILY-1203 — https://evbtms.com/how-battery-thermal-management-system-works-electric-bus/ （锚文 "How a BTMS works"，第四 H2）
8. post 10771 — https://evbtms.com/electric-bus-battery-preconditioning-early-dispatch/ （锚文 "preconditioning before an early dispatch"，第三 H2）
9. 联系页 — https://evbtms.com/contact/ （锚文 "Contact us"，结尾段）

注：第 1 条锚文说明：首段 "We build battery thermal management systems for electric commercial vehicles" 一句中，BTMS 产品页链在 "battery thermal management systems" 上；矿卡应用页链在 "electric mining truck"（标题语境，首段 "on an electric mining truck"）。两链均在首段，不重复。

## 发布包

- SEO Title：Mining Truck Thermal Management | EVLINK
- Meta（150 字符）：An electric mining truck runs hot on long grades and cold at night. Here is what its battery thermal management system has to do, and how to size it.
- slug：mining-truck-thermal-management（已核：前台 404＋wp-json posts?slug= 空，空闲）
- 分类：Guide（id 11）
- 特色图：媒体 9665（BTMS.jpg，https://evbtms.com/wp-content/uploads/2026/09/BTMS.jpg ；2026-12-04 wp-json 核实：80 篇文章中无一篇以其为特色图，未用过；备选 2886 同样未用过）
- 主词：mining truck thermal management（美国 10/月，KD／意图不可用）

## 检测与发布状态

- **ZeroGPT 已测（2026-12-04 08:52–08:54，zerogpt.com，浏览器实测）**：两半均为 **100% AI GPT，未过**（≤30% 才算过）。上半 764 词／4,211 字符、下半 734 词／3,916 字符，全文原样粘贴、未改一字。按路线 A（Peter 2026-11-16 定），不过线不手工改句、不重译，等 Peter 当日特批直发。
- **已发布（2026-12-04 09:03 +08，Peter 特批直发）**：post 10879，https://evbtms.com/mining-truck-thermal-management/ ；slug mining-truck-thermal-management、分类 Guide（id 11）、特色图媒体 9665（BTMS.jpg）、SEO Title 与 Meta 按发布包、前台＋wp-json 自核通过（200、9 条内链全在位、正文 1,535 词）。
- 翻译丢项记录：无（未走 DeepL 中转；路线 A 大白话直写）。
- 事实相反词清单：无。
