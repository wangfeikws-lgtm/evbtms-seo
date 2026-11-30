# PTC-1123 v1 初稿（2026-11-30 周一档，PTC 每日一篇）

- 编号：PTC-1123（PTC 每日一篇，2026-11-30 周一档）
- 主词：high voltage ptc heater for ev platforms（美国 10/月、全球 10、KD 不可用、CPC $0、意图不可用、竞争激烈程度 0.00；共享词表 2026-11-09 PTC 补充留词；2026-11-30 节点 4 复核一致：美国 10、全球 10、KD 不可用；趋势前半段基本为零／无柱、后半段零星低量波动、中间某月一次明显单月峰值后迅速回落）
- 集群：high voltage ptc heater（50/月、KD 4% 非常容易、商业意图，共享词表 2026-11-09；2026-11-30 节点 4 复核一致：美国 50、全球 150、KD 4%、CPC $0、意图商务；趋势前 7 个月持平中等、第 8–9 个月回落至低点、第 10 个月全年最高峰、第 11 个月最低、第 12 个月小幅回升）作正文词；ptc heater electric vehicle（20/月、KD 不可用，共享词表 2026-11-09；2026-11-30 节点 4 复核一致：美国 20、全球 120、KD 不可用、CPC $0、意图不可用、竞争激烈程度 0.20；趋势 12 个月完全平稳直线）作正文词；集群合计 10（主词）＋正文词 50＋20
- slug：high-voltage-ptc-heater-for-ev-platforms（发布前已核：wp-json []、前台待 404 复核）
- 分类：Guide；SEO Title 49 字符（High Voltage PTC Heater for EV Platforms | EVLINK）／Meta 144 字符（A high voltage PTC heater that fits one EV platform may not fit another. Check voltage, power, coolant, control and connectors before you order.）
- ZeroGPT 切分：正文 9,661 字符（锚文本口径）／1,744 词；上半＝标题～“The coolant loop is half the job”节末，下半＝“Control: CAN, enable, or thermostat”节～FAQ 末；8 个 H2、5 条 FAQ、8 条清单、9 条 distinct 内链 URL（11 处锚点）
- 选题简报链：目标客户＝电车整车厂平台工程师／热管理工程师＋采购（正在把高压 PTC 加热器装进一个具体平台，想知道电压、功率、冷却液回路、控制、接插件这五处怎么对上，怕买回来装不上）；关键词数据＝见上；意图＝信息（平台集成确认清单），带商业后置（对上五处→定系列→询价）；SERP 验证＝2026-11-30 搜索 high voltage PTC heater for EV platforms／high voltage PTC heater EV platform integration coolant heater：首页为 KLC 产品页（DirectIndustry）、Grayson 新品报道（emobility-engineering）、KLC 供应商页、Ecer 产品页、Eberspaecher 800V 新品报道、老站 Q 系产品页，无厂家买家指南、无 evbtms.com 文章页，缺口明确（产品页讲自家参数，不回答“装进平台前要确认哪五处、电压窗口怎么给、冷却液回路怎么对”）；查重＝管线表核对：PTC-1110 选型指南、PTC-1111 配型、PTC-1116 是什么、PTC-1117 挑厂家、PTC-1118 装在哪、PTC-1119 定制、PTC-1120 电巴专篇、PTC-1121 市场格局、PTC-1122 热泵对比，均未写平台集成角；“platforms”词全管线表零命中；Codex DAILY-1130 为 BTMS 线（电巴 BTMS 选型／容量／预调节角），本篇为 PTC 线，产品线不同，不撞题；事实素材＝SERP 首页供应商公开参数（注明来源、不当 EVLINK 定论）＋HVCH 产品页系列参数＋PTC-1116 自限温／PTC-1118 热泵约 -10°C 以下效益下降已审口径；大纲＝先给结论（五处确认）→电压窗口→功率按平台分级→冷却液回路→控制→接插件与安全→询价清单→FAQ；承接页＝HVCH 产品页＋选型报价页
- 检测路线：路线 A（Peter 2026-11-16 11:12 定、今日派工单重申）：大白话写，测一次 ZeroGPT 两半；过线直接发，不过线当天早上特批直发，不再多问一轮。DeepL 免费额度仍在 17 天冻结期，中转堵死。

## 正文（纯正文版从此开始）

# High Voltage PTC Heater for EV Platforms: What to Confirm Before You Fit One

A high voltage PTC heater that fits one EV platform may not fit the next one. Same part, different platform, different result. The platform sets the voltage, the space, the coolant loop and the control language. The heater has to match all four. Get one wrong and the heater arrives and sits in the warehouse.

Here is the short version. Confirm the voltage window first: minimum, nominal, maximum. Then the power at your coldest day. Then the coolant loop: flow, mixture, inlet temperature, pressure drop. Then the control: CAN plus enable, or thermostat. Then the connectors and the safety behavior. Five checks. Do them before you order, not after the heater lands.

## The platform decides the heater, not the other way round

Buyers often start with the heater. They pick a kilowatt number from a catalogue and ask for a price. That is backwards. The platform already fixed the answers. Its voltage is set. Its coolant loop is routed. Its controller speaks one language. Its mounting space is what it is.

Start with the platform. Write down its voltage window, its coldest operating day, its coolant and flow rate, its control interface, and the space where the heater will sit. Then match a heater to that list. A supplier who asks for the list first is a supplier who has fitted heaters before. A supplier who quotes from the kilowatt number alone is guessing.

Our [selection guide](https://evbtms.com/high-voltage-ptc-heater-selection-guide/) lists the numbers to send with an enquiry. This article explains why each one matters, and what breaks when it is missing.

## Start with the voltage window

EV platforms run at different voltages. Passenger cars run 400 V. Newer ones run 800 V. Buses and trucks run 400 V up to 1100 V. A heater rated for 400 V will not survive an 800 V platform. A heater rated for 800 V will not deliver its rated power on a 400 V platform. It will run. It will just run weak.

Ask for the full window, not the nominal number. A platform called 800 V may dip toward 600 V under load and spike past 900 V during charging. Tell the supplier the minimum, the nominal and the maximum. Our A series covers 400 to 800 V. Our Q series covers up to 1100 V. If your window runs past 800 V, say so up front. Do not find out at integration.

Other makers solve the same problem their own way. Grayson builds three modules around it: 5 kW at 350 V, 7 kW at 800 V and 10 kW at 800 V. Eberspaecher's new 800 V coolant heater delivers up to 12 kW and still delivers at 400 V, so the same heater covers both charging worlds. KLC rates its high-voltage series for 400 V to 800 V platforms, with galvanic isolation and thermal fuses. The point is the same everywhere. Match the heater to the platform voltage, not to the catalogue headline.

## Size the power to the platform class

Power follows the vehicle, not the heater catalogue. Air heaters run smaller. One supplier puts passenger-car air heating at 1.5 to 3 kW and bus air heating at 3 to 6 kW. Coolant heaters run bigger, because one unit heats the cabin and the battery together.

Our A series covers 6 to 18 kW. That fits passenger cars and smaller commercial vehicles. Our Q series covers 15 to 35 kW. That fits buses and trucks. Our E series covers 20 to 24 kW. A bus that needs 35 kW takes the Q series. A truck that needs more stacks units. Six 35 kW units on one truck give 210 kW of heating where a single heater cannot reach.

Size for the coldest day, not the average one. Ask for the rated conditions behind the kilowatt number: voltage, coolant, flow rate, inlet temperature. A kilowatt without conditions is not a real number. Our [sizing guide](https://evbtms.com/high-voltage-coolant-heater-sizing-evs/) explains the inputs. If a supplier cannot give them, the number is not real.

A heat pump changes the math but not the check. On mild days it carries the cabin and the PTC heater rests. Below about -10°C it fades and the PTC heater takes over. Our [heat pump comparison](https://evbtms.com/electric-vehicle-heat-pump-vs-ptc-heater/) covers the split. Size the PTC heater for the day the heat pump cannot cover. That is the day that decides the platform.

## The coolant loop is half the job

The heater does not heat the cabin directly. It heats coolant. The coolant carries the heat to the cabin heat exchanger and to the battery loop. The loop decides how much of the rated power actually arrives.

Confirm the flow direction the heater allows, and the pressure drop it adds. A heater that chokes the loop starves the battery circuit. Confirm the coolant mixture too. Glycol concentration changes how much heat the loop can carry. Confirm the inlet temperature the rating assumes. A heater rated at a warm inlet will deliver less on a cold start.

Ask where the heater sits in the loop. Before the battery, after the battery, or on its own branch. Each position changes the warm-up time. A heater on the battery branch warms the pack first. A heater on the cabin branch warms the driver first. One heater can feed both jobs, but only if the loop lets it. Our [automotive PTC guide](https://evbtms.com/ptc-heater-automotive/) covers where one heater sits when it feeds cabin and battery together.

## Control: CAN, enable, or thermostat

A heater that cannot talk to the vehicle cannot be controlled. Our A and Q series run on CAN plus an enable signal, coordinated by the vehicle controller. The E series uses a thermostat and has no CAN, for simpler thermal control. Check what your platform speaks before you order. A CAN heater on a platform with no CAN bus arrives and sits in the warehouse.

Ask who owns the control logic. The vehicle controller, or the heater itself. Ask what happens on a fault. Ask how the heater reports back. A heater that runs blind is a heater you cannot diagnose on a cold morning in the depot.

The PTC element itself helps. PTC stands for positive temperature coefficient. As the element warms up, its resistance rises and the current falls back. It cannot run away and cook itself. Read our [guide to what a PTC heater is](https://evbtms.com/what-is-a-ptc-heater/) if the basics are new. That self-limiting behavior is the reason the market trusts it in a vehicle that runs unattended. It is a safety floor, not a control system. You still need the control interface to match.

## Connectors, isolation, and the questions to ask

High voltage means the connections matter as much as the heater. Ask for the connector type and the mating part number. Ask how the high-voltage interlock behaves when a connector is pulled. Ask for the isolation rating between the live parts and the coolant. These are not details for later. A connector that does not mate with your harness stops the build.

Ask for the protection rating too, and where the heater is allowed to sit. Under the floor, in the engine bay, on the frame rail. Water, dust and vibration are different in each spot. A heater built for a dry bay will not last under a truck chassis.

Ask what the supplier needs from you to confirm all of this. A good answer is a short list: voltage window, power at your coldest temperature, coolant and flow rate, control interface, mounting space. A vague answer is a warning. Our [custom heater guide](https://evbtms.com/custom-high-voltage-ptc-heater/) covers what to specify first when the heater is built for your platform. Our [electric bus guide](https://evbtms.com/high-voltage-coolant-heater-electric-bus/) covers what changes when the vehicle gets big.

## What to send with your enquiry

Do not start with "how much." A price without numbers is a guess. We do not guess. Send us the numbers below, and we come back with a series, a price, and a sample plan.

- Platform voltage: minimum, nominal, maximum. Not just nominal.
- Vehicle type and use: car, bus, truck, or off-road. And where the vehicle sleeps at night.
- Cabin heating, battery heating, or both. And which one matters more on a cold morning.
- Power need at your coldest operating temperature. Not at room temperature.
- Coolant: what mixture, and what flow rate.
- Control: CAN plus enable, or thermostat.
- Installation space and mounting position.
- Annual volume.

[Start with the numbers](https://evbtms.com/high-voltage-coolant-heater-selection-quote/). A heater that matches the platform fits the first time. A heater picked from a catalogue headline comes back. Send us the numbers through our [selection and quote page](https://evbtms.com/high-voltage-coolant-heater-selection-quote/). We will build the heater around them. If you are still deciding between suppliers, our [manufacturer guide](https://evbtms.com/ptc-heater-manufacturer/) covers how to judge a supplier on more than price.

## FAQ

**Can one high voltage PTC heater fit any EV platform?**

No. Platforms differ in voltage, space, coolant loop and control language. A heater rated for 400 V will not survive an 800 V platform, and a CAN heater will not run on a platform with no CAN bus. Confirm the five checks in this article before you order.

**What voltage do EV platforms run?**

Passenger cars run 400 V, newer ones 800 V. Buses and trucks run 400 V up to 1100 V. Always give the supplier the full window: minimum, nominal and maximum. Our A series covers 400 to 800 V and our Q series covers up to 1100 V.

**How much power does my platform need?**

It depends on the vehicle and the coldest day. Our A series covers 6 to 18 kW for cars and smaller commercial vehicles. Our Q series covers 15 to 35 kW for buses and trucks. Big platforms stack units: six 35 kW units give 210 kW. Size for the coldest day, not the average one.

**Does the heater need CAN?**

It depends on your platform. Our A and Q series run on CAN plus an enable signal, coordinated by the vehicle controller. Our E series uses a thermostat and has no CAN. Check what your platform speaks before you order.

**What should I send with an enquiry?**

Your platform voltage window, your power need at your coldest temperature, your coolant mixture and flow rate, your control interface, and your installation space. Our [selection and quote page](https://evbtms.com/high-voltage-coolant-heater-selection-quote/) takes those numbers and comes back with a series, a price, and a sample plan.

## 来源

- KLC／DirectIndustry《Air heater - STW series》（高压系列覆盖 400–800V 平台、电气隔离、热熔断器；乘用车空气加热 1.5–3kW、电巴 3–6kW）：https://www.directindustry.com/prod/taiwan-king-lung-chin-ptc-co-ltd/product-4620479-2853318.html
- Grayson／emobility-engineering《High-Voltage PTC Electric Water Heaters》（EW3 7kW@800V、EW4 10kW@800V、EW5 5kW@350V、CAN 总线）：https://www.emobility-engineering.com/grayson-thermal-systems-high-voltage-electric-water-heaters/
- Eberspaecher／Powertrain International《800-volt heating solutions from Eberspaecher》（800V 冷却液加热器最高 12kW、400V 下仍可工作、2027 年投产；空气加热器 3–8kW、400/800V）：https://www.powertraininternationalweb.com/components/eberspaecher-800-volt-thermal-management/
- NEWBASE／Ecer《20kW 600V Liquid-Cooled PTC Heater for EV Battery Thermal Management》（20kW@600V、-20°C 至 15°C 30 分钟内，供应商自称数据）：https://www.ecer.com/corp/details-uuuf8q5-p1kz6ap-20kw-600v-liquid-cooled-high-voltage-ptc-heater-for-electric-vehicle-battery-thermal-management.html
- EVLINK 高压冷却液加热器产品页（系列参数表 A/Q/E/H、2021 年起量产、6 台 35kW 并联 210kW）：https://evbtms.com/products/high-voltage-coolant-heater/
- PTC-1110《High Voltage PTC Heater Selection Guide for EVs》（选型指南）：https://evbtms.com/high-voltage-ptc-heater-selection-guide/
- PTC-1111《High Voltage Coolant Heater Sizing for EVs》（配型：流量／温度／功率）：https://evbtms.com/high-voltage-coolant-heater-sizing-evs/
- PTC-1116《What Is a PTC Heater?》（PTC 自限温）：https://evbtms.com/what-is-a-ptc-heater/
- PTC-1118《Automotive PTC Heater》（热泵约 -10°C 以下效益下降、座舱＋电池布置）：https://evbtms.com/ptc-heater-automotive/
- PTC-1119《Custom High Voltage PTC Heater》（按平台定制先定什么）：https://evbtms.com/custom-high-voltage-ptc-heater/
- PTC-1120《High Voltage Coolant Heater for Electric Bus》（电巴 15–35kW、6 台并联 210kW）：https://evbtms.com/high-voltage-coolant-heater-electric-bus/
- PTC-1122《Electric Vehicle Heat Pump vs PTC Heater》（热泵与 PTC 分工、-10°C 分界线）：https://evbtms.com/electric-vehicle-heat-pump-vs-ptc-heater/

## Stage 7 自审（2026-11-30，检测已完成；发布后复核待填）

- 事实核对：Grayson EW3 7kW@800V／EW4 10kW@800V／EW5 5kW@350V＋CAN 总线引自 emobility-engineering 报道页；Eberspaecher 800V 冷却液加热器最高 12kW、400V 下仍可工作、2027 年投产、空气加热器 3–8kW 引自 Powertrain International 报道页；KLC 高压系列 400–800V 平台、电气隔离、热熔断器、乘用车空气加热 1.5–3kW／电巴 3–6kW 引自 DirectIndustry 产品页；NEWBASE 20kW@600V、-20°C 至 15°C 30 分钟内为供应商自称数据（Ecer 页，仅列入来源、正文未引用）；A 系 6–18kW／400–800V、Q 系 15–35kW／400–1100V、E 系 20–24kW／恒温器无 CAN、H 系按项目提供、2021 年起量产、6 台 35kW 并联 210kW 均与 HVCH 产品页一致；PTC 自限温沿用 PTC-1116 口径；热泵约 -10°C 以下效益下降沿用 PTC-1118 v4 已审口径；正文只写 EVLINK 的 PTC 冷却液加热器、未称 EVLINK 卖热泵；未编客户案例、认证、测试数据；接插件／隔离／防护等级均写为向供应商提问、未编 EVLINK 具体数值。
- 标准核对：短句为主；禁用词 delve／furthermore／moreover／in conclusion／it's important to note／whether you're 零命中；em-dash 正文 0 处；"not X, but Y" 句式 0 处；主词标题出现 1 次（与 PTC-1120／1121／1122 同口径：主词正文出现 1 次为标题；集群词作正文词、按主题覆盖）；段落结构拉开（短段 1–2 句、场景段、说明段交错）；无计数式修辞（询价清单为功能性清单，无计数导语）。
- 内链：9 条 distinct URL（11 处锚点）全部在正文以 markdown 链接标出锚点；发布后前台复核：前台 200、标题与 H1 一致、SEO 标题即浏览器标题、Meta 描述与稿件一致（Rank Math 字段完整，144/160 字符；未直接读原始 HTML 的 meta 标签原文，留此一处保留项）、特色图文件出现在页面中；8 个 H2、5 条 FAQ、8 条清单、9 条 distinct 内链（11 处锚点）均已渲染。
- 检测：2026-11-30 08:57–09:00 ZeroGPT 测一次两半，上半 100%（页面显示 5,043 字符／922 词，与本地计数一致）、下半 100%（页面显示 4,634 字符／821 词；本地 831 词，差 10 词系粘贴时 markdown 链接只取锚文本、URL 未计入，与 PTC-1119／1120／1121／1122 同口径），未过线；按路线 A（Peter 2026-11-16 定、今日派工单重申）当天早上特批直发，未改写、未重测。DeepL 免费额度仍在 17 天冻结期，中转堵死。
- 结论：PASS WITH WARNINGS（警告：ZeroGPT 两半 100% 未过线，按路线 A 特批直发；与 PTC-1116/1117/1118/1119/1120/1121/1122 同一检测关未过模式，DeepL 中转仍在 17 天冻结期；另 Meta 描述未直接读源码原文，留一处保留项）。
- 发布：2026-11-30 09:16（北京时间），post 10748，https://evbtms.com/high-voltage-ptc-heater-for-ev-platforms/ ；slug 发布前核验未占用（wp-json []、前台 404）；分类 Guide；SEO 标题 49 字符、Meta 144 字符（稿件口径）；特色图媒体 10096 hvch-insulation-check-20261019.png（EVLINK HVCH 实物图，1672×941；核查最近 100 篇文章与 100 个页面 featured_media，从未用作特色图，不在禁用清单 5764／6089／9422／9475／9918／10406／3186／5570／10297／10601 之中；近似图 10679 已是文章 10097 特色图、10694 已是文章 10576 特色图，均已避开）；REST 核对 id 10748、date 2026-11-30T01:16:32、status publish、categories [11]、featured_media 10096、内容完整。
