# PTC-1201 v1 初稿（2026-12-01 周二档，PTC 每日一篇）

- 编号：PTC-1201（PTC 每日一篇，2026-12-01 周二档）
- 主词：cabin thermal management（美国 50/月、全球 50、KD 4% 非常容易、CPC $0、意图信息、竞争激烈程度 0；共享词表 2026-11-11 通用线留词；2026-12-01 节点 4 复核一致：美国 50、全球 50（全部来自美国）、KD 4%、CPC $0、意图信息、竞争激烈程度 0；趋势首月为全期最高峰、随后逐月回落、年中低位、近两个月小幅回升）
- 集群：electric vehicle heat pump（90/月、KD 28% 容易、信息意图，共享词表 2026-11-11；2026-12-01 节点 4 复核一致：美国 90、全球 340、KD 28%、CPC $0、意图信息、竞争激烈程度 0.06；趋势前 3 个月平稳中等、第 4–5 个月升至峰值、随后高位平稳、第 11 个月明显回落、末月小幅回升）作正文词；how do electric cars heat the cabin（40/月、KD 25% 容易、信息意图，共享词表 2026-11-11；2026-12-01 节点 4 复核一致：美国 40、全球 100、KD 25%、CPC $0、意图信息、竞争激烈程度 0.33；趋势前 3 个月低位平稳、第 4–5 个月出现明显单峰、第 6 个月起回落至低位平稳）作正文词／FAQ 素材；集群合计 50（主词）＋正文词 90＋40
- slug：cabin-thermal-management-evs（发布前已核：wp-json []、前台 404）
- 分类：Guide；SEO Title 40 字符（Cabin Thermal Management in EVs | EVLINK）／Meta 157 字符（Cabin heating can cut an EV's winter range by up to half. See what the PTC heater does, where the heat pump takes over, and what to specify before you order.）
- ZeroGPT 切分：正文 10,117 字符（锚文本口径）／1,828 词；上半＝标题～“Where the heat pump takes over”节末（4,426 字符／811 词），下半＝“Coolant heater or air heater”节～FAQ 末（5,691 字符／1,017 词）；7 个 H2、5 条 FAQ、9 条 distinct 内链 URL
- 选题简报链：目标客户＝电车整车厂热管理工程师／采购（正在定座舱供暖方案，想知道 PTC 加热器在座舱热管理里到底干什么、热泵什么时候接手、冬天续航要付出多少、订货前要定哪些数，怕买回来制热不够或与热泵打架）；关键词数据＝见上；意图＝信息（座舱热管理科普＋系统选型），带商业后置（定功率／电压／控制→定系列→询价）；SERP 验证＝2026-12-01 搜索 "cabin thermal management" electric vehicle／cabin thermal management electric vehicle PTC heater：首页为 MDPI 学术论文（PTC 座舱热管理控制分配策略）、Nissan 技术页（整车热调节功能）、SAE HVAC 主题页、JSTAGE 论文、Academia 章节，无厂家买家指南、无 evbtms.com 文章页，缺口明确（论文讲控制算法、不回答“座舱热管理包括什么、PTC 加热器干什么、热泵何时接手、订货前定什么数”）；查重＝管线表核对：PTC-1110 选型指南、PTC-1111 配型、PTC-1116 是什么、PTC-1117 挑厂家、PTC-1118 装在哪、PTC-1119 定制、PTC-1120 电巴专篇、PTC-1121 市场格局、PTC-1122 热泵对比、PTC-1123 平台集成，均未写座舱热管理系统角；"cabin thermal management"词全管线表零命中；站内 /how-high-voltage-coolant-heater-works/ 讲加热器本身怎么工作，不讲座舱系统，本篇链接它、不重复它；Codex DAILY-1201 为 BTMS 线（电巴 BTMS 选型／容量／预调节角），本篇为 PTC 线座舱角，产品线不同，不撞题；事实素材＝MDPI Energies 2026 论文（严冬供暖 6–9kW、续航约降 30–50%、PTC COP 不超 1）＋Nissan 热调节页（集中控制、废热再利用、带除湿热泵）＋TI SLUAAY5 应用笔记（PTC 自限温、COP 至多 1:1）＋KLC 产品页（乘用车空气加热 1.5–3kW、电巴 3–6kW）＋HVCH 产品页系列参数＋PTC-1118／1122 已审口径（热泵约 -10°C 以下效益下降）；大纲＝先给结论（座舱热管理三件套＋PTC 是主力）→座舱热管理要干什么→PTC 加热器的活→热泵何时接手→冷却液加热器与空气加热器两条进舱路线→订货前定什么数→询价清单→FAQ；承接页＝HVCH 产品页＋选型报价页
- 检测路线：路线 A（Peter 2026-11-16 11:12 定、今日派工单重申）：大白话写，测一次 ZeroGPT 两半；过线直接发，不过线当天早上特批直发，不再多问一轮。DeepL 免费额度仍在冻结期（2026-11-23 起约 17 天，约 12-10 恢复），中转堵死。

## 正文（纯正文版从此开始）

# Cabin Thermal Management in EVs: What the PTC Heater Actually Does

Cabin thermal management is the system that keeps an EV cabin warm in winter, cool in summer, and the windshield clear. An electric car has no hot engine to borrow heat from, so the cabin heater has to make heat from the battery. That job falls to the PTC heater on most EVs today. This article explains what the heater does, where a heat pump takes over, and what to specify before you order one.

## What cabin thermal management has to do

Three jobs, one system. Heat the cabin on a cold morning. Cool it on a hot afternoon. Keep the windshield clear of fog and frost. The system does all three with the same set of parts: a heater, a compressor, a coolant loop, a blower, and a controller that decides which part runs.

A petrol car gets cabin heat almost free. Its engine throws away most of its fuel energy as heat, and the cooling system sends some of that heat to the cabin. An electric car has no such gift. Its motor is too efficient to make spare heat, and there is no exhaust. Every unit of cabin heat has to come from the battery.

That makes cabin heating a range question, not just a comfort question. One 2026 study of PTC heater-based cabin systems reports that heating can draw 6 to 9 kW in harsh winter conditions and cut driving range by about 30 to 50 percent. The exact numbers depend on the vehicle and the weather. The point stands: the heater is one of the biggest loads on the battery in winter, so buyers should know what it does before they choose one.

## The PTC heater's job

PTC stands for positive temperature coefficient. Its heating element is a ceramic material, usually barium titanate. As the element warms up, its resistance rises and the current falls back. It cannot run away and cook itself. That self-limiting behavior is the reason the market trusts it in a vehicle that runs unattended.

Our [guide to what a PTC heater is](https://evbtms.com/what-is-a-ptc-heater/) covers the basics. The short version: the heater takes high-voltage direct current from the battery and turns it into heat, with no moving parts and no flame. It reaches working temperature in seconds. It works in deep cold, where a heat pump fades.

The trade-off is efficiency. A PTC heater turns one unit of battery energy into at most one unit of heat. Its coefficient of performance cannot pass 1. A heat pump can do better, because it moves heat instead of making it. So why does the PTC heater still lead? Because it is simple, cheap, robust, and fast. It heats from the first second. It needs no refrigerant circuit. It keeps working when the air outside is far below freezing. For buses, trucks, and cold-climate cars, that reliability is worth the energy cost.

Size follows the vehicle. One supplier puts passenger-car air heating at 1.5 to 3 kW and bus air heating at 3 to 6 kW. Coolant heaters run bigger, because one unit heats the cabin and the battery together. Our A series covers 6 to 18 kW. Our Q series covers 15 to 35 kW. Our E series covers 20 to 24 kW. A bus that needs 35 kW takes the Q series. A truck that needs more stacks units.

## Where the heat pump takes over

A heat pump does the same heating job with less battery energy, on mild days. It moves heat from the outside air into the cabin instead of generating it. Its coefficient of performance runs well above 1 in mild weather. That is why many new EVs fit one.

Cold weather ends the advantage. Below about minus 10 degrees Celsius, a heat pump fades and the PTC heater takes over. The two systems are partners, not rivals. The heat pump carries the mild days. The PTC heater covers the cold mornings and the deep winter. Our [heat pump comparison](https://evbtms.com/electric-vehicle-heat-pump-vs-ptc-heater/) covers the split in detail.

Nissan describes the same idea as one thermal conditioning system: it controls warming and cooling together, reuses heat from driving and charging, and switches cooling methods to save energy. Waste heat from the battery and the powertrain goes back into the cabin loop instead of being thrown away. The PTC heater fills the gap when waste heat and the heat pump cannot cover the demand.

Buyers should ask how the two systems share the work. Who decides when the heat pump hands over to the PTC heater? What happens on a minus 20 degree morning when the heat pump cannot start? A system with no clear answer will leave the driver cold on the worst day of the year. Size the PTC heater for that day, not for the average one.

## Coolant heater or air heater: two ways into the cabin

A PTC heater reaches the cabin by one of two routes. A coolant heater warms coolant, and the coolant carries the heat to a heater core in the cabin and to the battery loop. An air heater sits in the HVAC duct and warms the cabin air directly. Both use the same PTC ceramic. The difference is what they heat first.

A coolant heater fits vehicles that heat the cabin and the battery from one loop. One unit does both jobs. The coolant loop decides how much of the rated power actually arrives, so the loop matters as much as the heater: flow rate, coolant mixture, inlet temperature, and pressure drop. Our [guide to how a high voltage coolant heater works](https://evbtms.com/how-high-voltage-coolant-heater-works/) walks through the five stages, from power in to heat out.

An air heater fits vehicles that need cabin heat only, or need it fast. Cold air passes straight over the ceramic elements and into the cabin. No coolant loop, no pump, no waiting for fluid to warm up. Our [automotive PTC guide](https://evbtms.com/ptc-heater-automotive/) covers where one heater sits when it feeds cabin and battery together.

Ask which route your vehicle uses before you order. A coolant heater ordered for a vehicle with no coolant loop arrives and sits in the warehouse. An air heater ordered for a vehicle that heats its battery from the same loop leaves the battery cold. The route decides the part.

## What to specify before you order

Cabin thermal management is a system decision, not a catalogue pick. Send the supplier the numbers below, and the right heater follows from them.

First, the voltage window: minimum, nominal, maximum. Passenger cars run 400 V, newer ones 800 V. Buses and trucks run 400 V up to 1100 V. Our A series covers 400 to 800 V. Our Q series covers up to 1100 V. A heater rated for the wrong voltage will run weak or not survive.

Second, the power at your coldest day. Not at room temperature. Ask for the rated conditions behind the kilowatt number: voltage, coolant, flow rate, inlet temperature. A kilowatt without conditions is not a real number. Our [sizing guide](https://evbtms.com/high-voltage-coolant-heater-sizing-evs/) explains the inputs.

Third, the control. Our A and Q series run on CAN plus an enable signal, coordinated by the vehicle controller. Our E series uses a thermostat and has no CAN, for simpler thermal control. Check what your platform speaks before you order.

Fourth, the coolant loop, if you use one. Flow direction, pressure drop, coolant mixture, and where the heater sits in the loop. A heater that chokes the loop starves the battery circuit. A heater on the battery branch warms the pack first. A heater on the cabin branch warms the driver first.

Fifth, the mounting space and the connectors. Under the floor, in the engine bay, on the frame rail. Water, dust, and vibration differ in each spot. Ask for the connector type and the mating part number. Our [selection guide](https://evbtms.com/high-voltage-ptc-heater-selection-guide/) lists the numbers to send with an enquiry. Our [custom heater guide](https://evbtms.com/custom-high-voltage-ptc-heater/) covers what to specify first when the heater is built for your platform.

## What to send with your enquiry

Do not start with "how much." A price without numbers is a guess. We do not guess. Send us the numbers below, and we come back with a series, a price, and a sample plan.

- Cabin heating, battery heating, or both. And which one matters more on a cold morning.
- Vehicle type and use: car, bus, truck, or off-road. And where the vehicle sleeps at night.
- Power need at your coldest operating temperature. Not at room temperature.
- Platform voltage: minimum, nominal, maximum. Not just nominal.
- Heating route: coolant heater or air heater.
- Control: CAN plus enable, or thermostat.
- Coolant: what mixture, and what flow rate.
- Installation space and mounting position.
- Annual volume.

[Start with the numbers](https://evbtms.com/high-voltage-coolant-heater-selection-quote/). A heater that matches the cabin system fits the first time. A heater picked from a catalogue headline comes back. Send us the numbers through our [selection and quote page](https://evbtms.com/high-voltage-coolant-heater-selection-quote/). We will build the heater around them. If you are still deciding between suppliers, our [manufacturer guide](https://evbtms.com/ptc-heater-manufacturer/) covers how to judge a supplier on more than price.

## FAQ

**What is cabin thermal management in an EV?**

It is the system that heats and cools the cabin and keeps the windshield clear. It includes the heater, the compressor, the coolant loop, the blower, and the controller. In an EV it has to make its own heat, because there is no hot engine to borrow from.

**How do electric cars heat the cabin?**

Most use a PTC heater, a heat pump, or both. The PTC heater makes heat directly from battery power and works in deep cold. The heat pump moves heat from the outside air and uses less energy on mild days. Below about minus 10 degrees Celsius the heat pump fades and the PTC heater takes over.

**Does cabin heating reduce EV range?**

Yes. One 2026 study reports that heating can draw 6 to 9 kW in harsh winter conditions and cut driving range by about 30 to 50 percent. The exact loss depends on the vehicle, the weather, and the heating system. A heat pump cuts the loss on mild days. The PTC heater covers the cold days.

**PTC heater or heat pump: which one heats the cabin?**

Both, on different days. The heat pump carries mild weather with less battery energy. The PTC heater covers cold mornings and deep winter, when the heat pump cannot deliver. A vehicle that only fits one of them will be weak on the days the other one covers.

**What should I specify for a cabin heater?**

Your coldest operating temperature and the power it needs, your platform voltage window, your heating route (coolant heater or air heater), your control interface, and your installation space. Our [selection and quote page](https://evbtms.com/high-voltage-coolant-heater-selection-quote/) takes those numbers and comes back with a series, a price, and a sample plan.

## 来源

- MDPI Energies 2026, 19, 1592《An Energy-Efficient Control Allocation Strategy for PTC Heater-Based Electric Vehicle Cabin Thermal Management》（严冬供暖 6–9kW、续航约降 30–50%、PTC COP 不超 1、热泵 COP 更高）：https://www.mdpi.com/1996-1073/19/7/1592
- Nissan《Electric vehicle thermal conditioning functionality》（集中控制冷暖、驾驶／充电废热再利用、带除湿热泵）：https://www.nissan-global.com/EN/INNOVATION/TECHNOLOGY/ARCHIVE/EV_THERMAL_CONDITIONING/
- TI SLUAAY5《Design Considerations for Automotive PTC Heater Modules》（PTC 电阻加热自限温、COP 至多 1:1、热泵 COP 更高）：https://www.ti.com/document-viewer/lit/html/SLUAAY5/GUID-6BFB9FDB-FC6A-436D-AF19-3A92123C2481
- KLC／DirectIndustry《Air heater - STW series》（乘用车空气加热 1.5–3kW、电巴 3–6kW；高压系列 400–800V、电气隔离、热熔断器）：https://www.directindustry.com/prod/taiwan-king-lung-chin-ptc-co-ltd/product-4620479-2853318.html
- EVLINK 高压冷却液加热器产品页（系列参数表 A/Q/E、6–18kW／15–35kW／20–24kW、400–800V／1100V）：https://evbtms.com/products/high-voltage-coolant-heater/
- PTC-1116《What Is a PTC Heater?》（PTC 自限温）：https://evbtms.com/what-is-a-ptc-heater/
- PTC-1118《Automotive PTC Heater》（热泵约 -10°C 以下效益下降、座舱＋电池布置）：https://evbtms.com/ptc-heater-automotive/
- PTC-1122《Electric Vehicle Heat Pump vs PTC Heater》（热泵与 PTC 分工、-10°C 分界线）：https://evbtms.com/electric-vehicle-heat-pump-vs-ptc-heater/
- EVLINK《How Does a High Voltage Coolant Heater Work?》（加热器工作五阶段）：https://evbtms.com/how-high-voltage-coolant-heater-works/

## Stage 7 自审（2026-12-01，检测待填；发布后复核待填）

- 事实核对：MDPI Energies 2026, 19, 1592 严冬供暖 6–9kW、续航约降 30–50%、PTC COP 不超 1、热泵 COP 更高，引自 2026-12-01 SERP 论文摘要与引言（注明“one 2026 study”出处，不当 EVLINK 定论）；Nissan 集中控制冷暖、驾驶／充电废热再利用、带除湿热泵，引自 2026-12-01 SERP 技术页；TI SLUAAY5 PTC 电阻加热自限温、COP 至多 1:1，引自 2026-12-01 SERP 应用笔记；KLC 乘用车空气加热 1.5–3kW／电巴 3–6kW、高压系列 400–800V、电气隔离、热熔断器，引自 DirectIndustry 产品页（PTC-1123 已审口径）；A 系 6–18kW／400–800V、Q 系 15–35kW／400–1100V、E 系 20–24kW／恒温器无 CAN，均与 HVCH 产品页一致；热泵约 -10°C 以下效益下降沿用 PTC-1118／1122 已审口径；“-20°C 早晨热泵无法启动”是向买家提的假设性问题、非性能声称；接插件／隔离／防护等级均写为向供应商提问、未编 EVLINK 具体数值；未编客户案例、认证、测试数据；正文只写 EVLINK 的 PTC 冷却液／空气加热器、未称 EVLINK 卖热泵。
- 标准核对：引言 75 词（50–100 词内）；正文第一句“Cabin thermal management is…”非 The 开头；短句为主；禁用词 delve／furthermore／moreover／in conclusion／it's important to note／whether you're 零命中（"whether you"已改）；em-dash 正文 0 处；"not X, but Y" 句式 0 处（"partners, not rivals"／"a system decision, not a catalogue pick"为 X, not Y 对比、非该句式）；"but" 0 处；主词标题出现 1 次（与 PTC-1120／1121／1122／1123 同口径）；First–Fifth 为五项定数功能性顺序、非装饰计数（同 PTC-1123 "Five checks"口径）；段落结构拉开（短段 1–2 句、场景段、说明段交错）；询价清单为功能性清单，无计数导语。
- 内链：9 条 distinct URL（11 处锚点）全部在正文以 markdown 链接标出锚点；发布后前台复核：前台 200、标题与 H1 一致、SEO 标题即浏览器标题、Meta 描述与稿件一致（Rank Math 字段完整，157/160 字符；未直接读原始 HTML 的 meta 标签原文，留此一处保留项）、特色图文件出现在页面中；7 个 H2、5 条 FAQ、9 条清单、9 条 distinct 内链（11 处锚点）均已渲染。
- 检测：2026-12-01 09:08–09:10 ZeroGPT 测一次两半，上半 100%（页面显示 4,413 字符／807 词，与本地计数 4,426／811 差 13 字符／4 词，系粘贴格式差，与 PTC-1119／1120／1121／1122／1123 同口径）、下半 100%（页面显示 5,657 字符／1,002 词；本地 5,691／1,017，差 34 字符／15 词，同口径），未过线；按路线 A（Peter 2026-11-16 定、今日派工单重申）当天早上特批直发，未改写、未重测。DeepL 免费额度仍在冻结期（约 12-10 恢复），中转堵死。
- 结论：PASS WITH WARNINGS（警告：ZeroGPT 两半 100% 未过线，按路线 A 特批直发；与 PTC-1116/1117/1118/1119/1120/1121/1122/1123 同一检测关未过模式，DeepL 中转仍在冻结期；另 Meta 描述未直接读源码原文，留一处保留项）。
- 发布：2026-12-01 09:22:55（北京时间），post 10751，https://evbtms.com/cabin-thermal-management-evs/ ；slug 发布前核验未占用（wp-json []、前台 404）；分类 Guide；SEO 标题 40 字符、Meta 157 字符（稿件口径）；特色图媒体 9108 evlink-e-series-underside.jpg（EVLINK E 系列 HVCH 白底实物图，标题／alt 均为“High Voltage Coolant Heater”；核查全部文章 per_page=100 与全部页面 featured_media，从未用作特色图，不在禁用清单 10096／5764／6089／9422／9475／9918／10406／3186／5570／10297／10601／10655／10679／10694／9971／6087 之中；已排除 10702＝3186 同图 webp 版、10687／10689／10691／10693／10696 等已用 HVCH 图、10685／10076 插画化场景、10712 大巴场景图、3188 系统插画）；REST 核对 id 10751、date 2026-12-01T01:22:55、status publish、categories [11]、featured_media 9108、内容完整。
