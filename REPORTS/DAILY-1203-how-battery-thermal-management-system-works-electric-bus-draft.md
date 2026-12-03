# DAILY-1203 草稿：《How Does a Battery Thermal Management System Work on an Electric Bus?》

> 任务：DAILY-1203（BTMS 每日一篇，Muse 写＋发，路线 A）。本文件只交稿，不发布。
> 主词：**battery thermal management**——美国 590/月、KD 19%（共享词表 REPORTS/keyword-data-shared.md，2026-11-09 记录）。今日未复核（SEMrush 浏览器后台 12-02 被 Cap 人机验证拦截，复核由今日查词任务另行完成；量值以 11-09 记录为准，不编数）。
> 支撑词：battery thermal management system（170/月、KD 33%）、ev thermal management system（210/月、KD 30%）、battery cooling（210/月、KD 5%），均引自同一词表 2026-11-09。

---

## 一、SERP 简报（先调研后动笔）

**买家问题**：电巴买家／选型工程师想知道 BTMS 到底怎么工作——冷却、加热、控制各走哪条路，买之前要看什么。

**SERP 前排（2026-12-03 查）**：
1. Modine《How It Works: Battery Thermal Management System》——制造商原理文：加热／被动冷却／主动冷却三段，电芯带 20–45°C。https://www.modine.com/news/how-it-works-battery-thermal-management-system/
2. Busworld《Battery Thermal Management Systems for Commercial Electric Vehicles》——商用电车综述：液冷为主流，电巴多用液冷；CAN 通讯；TKT 模块化 3–10 kW 带选配 PTC。https://one.busworld.org/news/battery-thermal-management-systems-for-commercial-electric-vehicles
3. Futrun《E-Bus Battery Heating and Winter Charging Explained》——电巴冬季充电加热，供应商口吻。https://www.auto-airconditioners.com/blog/how-does-e-bus-thermal-management-handle-battery-cooling-during-winter-charging-6588424.html
4. Grayson《Understanding Battery Thermal Management Systems (BTMS)》——制造商原理文：液冷回路、被动／主动冷却、加热。https://www.graysonts.com/understanding-battery-thermal-management-systems-btms/
5. Wevolver《Battery Thermal Management for EV Battery Packs》——工程深文：电芯最佳带 15–35°C，液冷＋冷板为主流。https://www.wevolver.com/article/battery-thermal-management-for-ev-battery-packs
6. MathWorks《Battery Thermal Management System》——主动／被动／混合方案。https://www.mathworks.com/discovery/battery-thermal-management-system.html
7. Zenodo 学术综述《A Comprehensive Review of Battery Thermal Management Systems in Electric Vehicles》（Hossen & Setu, 2026）——电芯最佳带 15–35°C。https://zenodo.org/records/20829593/files/304-Article%20Text-563-1-10-20260618.pdf
8. evbattery.us《EV Battery Thermal Management Systems Explained》——乘用车科普：15–35°C“舒适区”。https://evbattery.us/ev-battery-thermal-management-systems/

**缺口判断**：前排是学术／工程深文、乘用车科普、制造商原理页，没有一篇从电巴供应商车间视角、用真实产品参数讲“这套系统怎么工作、买之前看什么”的文章。EVLINK 的打法：厂家第一人称＋真实 3/5/12 kW 参数＋买家问题，直接对位 Modine／Grayson 的原理文。

**意图**：信息型（how-it-works），带选型意图；承接页为 BTMS 产品页；冲 GEO Q1 电巴 BTMS 缺口。

**撞题核查（2026-12-03，站内实查）**：
- 站内没有讲 BTMS 工作原理的文章：DAILY-1109 是接口清单，DAILY-1102／选型文是 3/5/12 kW 选型，DAILY-1201 是高温快充，DAILY-1202 是电池寿命，DAILY-1125 是流量平衡，post 10771 与 9845 是预调节。
- 拟用 slug `how-battery-thermal-management-system-works-electric-bus/` 经 curl 核查为 404（空闲）；`/battery-thermal-management-system/` 301 至产品页，不用。
- 不撞 PTC-1202（寿命角）、T8-12（斩波器架构）。

**内链目标页核验（2026-12-03，全部 curl 200）**：见文末内链清单。

---

## 二、纯正文版

# How Does a Battery Thermal Management System Work on an Electric Bus?

A BTMS is a closed loop with one job. It moves heat. Coolant picks heat up from the battery pack, a refrigeration circuit throws that heat outside, and a PTC heater warms the coolant when the pack is cold. That is the whole system. Everything else is control and plumbing.

I have watched buyers overthink this. They ask for a spec sheet full of numbers. The real question is simpler. Can the loop hold every cell in the pack inside a narrow temperature band, on your route, in your weather? If it can, the battery lasts. If it cannot, no spec sheet saves it.

## The loop, in plain words

Start with the coolant. A pump pushes a 50% glycol mix through cold plates under the battery modules. The coolant soaks up heat from the cells and carries it to the chiller. There, a refrigeration circuit pulls the heat out and dumps it outside through a condenser. The cooled fluid goes back to the pack. Round and round.

The refrigerant in our units is R134a. The loop holds 3.5 Bar. The controller talks CAN 2.0 at 250 kbps. Those are not marketing numbers. They are the numbers your workshop will check when the unit arrives and the harness does not match. Ask for them before you order, not after.

A battery pack is not one big cell. It is hundreds of cells wired together, and they do not heat evenly. The middle of the pack runs hotter than the edges. The loop has to deal with that, not with an average temperature on a datasheet.

## Cooling has two gears

On a mild day the system does not need the compressor. Coolant runs through a radiator and the outside air does the work. That is passive cooling. It costs almost nothing to run.

When the air is hot, or the bus is fast charging, passive cooling runs out of room. Then the refrigeration circuit cuts in. That is active cooling. The compressor does the heavy lifting and the coolant comes back cold.

Here is the part most brochures skip. A system that only works in one mode will fail you twice a year. In spring it wastes power running the compressor for nothing. In a heat wave it cannot keep up. Ours switches between the two on its own. The COP is above 2.0 at rated conditions, L40W18. That number tells you how much cooling you get for each kilowatt you spend. Ask any supplier for their COP at a stated condition. If they will not give you the condition, the number means nothing.

## Heating does half the job

Cold is the other half of the work. A cold pack charges slowly and gives back less power. Below freezing, charging can stop altogether. The heater exists so the bus can leave the depot on a winter morning.

Our 5 kW cold-and-heat unit carries a 6 kW PTC heater as standard. The 12 kW unit carries 8 kW. The heater warms the same coolant that cools the pack in summer. One loop, two jobs.

Preconditioning is where this pays off. Heat the pack before the bus leaves, while it is still plugged in, and the first charge of the day runs at full speed. We wrote about what happens when dispatch moves the departure time up. The short version: a pack that starts cold stays slow all morning.

## The part buyers forget: even temperature

Everybody asks about cooling power. Almost nobody asks about evenness. That is backwards.

Cells age at different speeds when they run at different temperatures. One hot module in a pack drags the whole pack down with it. The pack is only as good as its hottest cell. I have seen fleets chase a bigger kilowatt number while their real problem was one corner of the pack running hot. We wrote about why one pack runs hotter than another on the same loop. Read it before you compare cooling numbers.

## Who decides when to cool and when to heat

The battery management system watches cell temperatures. It tells the BTMS what to do over CAN. The BTMS answers with pump speed, valve position, compressor on or off, heater on or off.

Our units run CAN 2.0 at 250 kbps. That is the same bus most commercial vehicle controllers already speak. If your vehicle controller speaks something else, say so early. A CAN mismatch found on the workshop floor costs a week. A CAN mismatch found in an email costs a day.

## Three sizes, one loop

We build three sizes. The 3 kW unit is the small one, 24 kg, for smaller packs. The 5 kW unit is the middle one, 32 kg, and it comes as cooling-only or with the 6 kW PTC heater built in. The 12 kW unit is the big one, 86 kg, with 8 kW of PTC heat. All three run the same loop and the same CAN control. All three are IP67 and work from -35 to 60°C.

Pick the size by the pack and the route, not by the brochure. A 12 kW unit on a small pack is wasted money and wasted weight. A 3 kW unit on a bus that fast charges all day is a battery killer. We wrote a sizing guide for exactly this choice.

## What to ask before you order

Five questions. Ask them in this order:

1. What cooling capacity at what ambient temperature? A kilowatt number without an ambient temperature is a wish.
2. What is the COP, and at what condition?
3. Does the heater come standard, and how many kilowatts?
4. What does the unit speak, CAN 2.0, and at what speed?
5. What is the weight and the footprint? A roof unit that does not fit the roof is a paperweight.

## FAQ

**What is a BTMS?**
A battery thermal management system. It heats and cools the battery pack to hold it inside its working temperature band. On an electric bus it is usually a liquid-cooled loop with a refrigeration circuit and a PTC heater.

**What temperature does a lithium-ion battery pack need?**
Most engineering sources put the sweet spot around 15–35°C. Modine, another BTMS maker, quotes 20–45°C. The exact band depends on the cell. Our units work in -35 to 60°C ambient and hold the pack inside its band.

**Does a BTMS use a lot of power?**
It uses power when it works. Passive cooling costs almost nothing. Active cooling runs a compressor, and a COP above 2.0 at rated conditions tells you the return. Heating runs the PTC. Preconditioning while plugged in keeps that power off the battery.

**Air cooling or liquid cooling, which is better for an electric bus?**
Air is simple and cheap. Liquid wins on big packs because it moves more heat and holds temperature even across the pack. Most electric buses run liquid.

**Can one BTMS cool and heat?**
Yes. Ours does both through the same coolant loop: a refrigeration circuit for cooling, a PTC heater for heating. The 5 kW cold-and-heat unit has 6 kW of heat, the 12 kW unit 8 kW.

**How do I pick 3, 5 or 12 kW?**
By pack size, charging power and route. Our sizing guide walks through it. Short version: small pack and slow charging, 3 kW; standard city bus, 5 kW; big pack or heavy fast charging, 12 kW.

## References & Sources

- Modine, "How It Works: Battery Thermal Management System" — https://www.modine.com/news/how-it-works-battery-thermal-management-system/
- Busworld, "Battery Thermal Management Systems for Commercial Electric Vehicles" — https://one.busworld.org/news/battery-thermal-management-systems-for-commercial-electric-vehicles
- Wevolver, "Battery Thermal Management for EV Battery Packs" — https://www.wevolver.com/article/battery-thermal-management-for-ev-battery-packs
- Hossen, M.A., & Setu, S.S. (2026), "A Comprehensive Review of Battery Thermal Management Systems in Electric Vehicles" — https://zenodo.org/records/20829593/files/304-Article%20Text-563-1-10-20260618.pdf
- MathWorks, "Battery Thermal Management System" — https://www.mathworks.com/discovery/battery-thermal-management-system.html
- EVLINK 官方技术参数总表（REPORTS/evptc-official-spec-summary.md）：BTMS 三型号、CAN 2.0、R134a、50% 乙二醇、3.5 Bar、COP、IP67、-35~60°C——产品参数来源（站内不挂链接）。

## 内链清单（全部 2026-12-03 curl 核验 200）

1. BTMS 产品页：https://evbtms.com/products/battery-thermal-management-system/（"Three sizes"段与文末）
2. 5 kW 规格页：https://evbtms.com/products/battery-thermal-management-system/5kw/（"Three sizes"段）
3. BTMS 选型文：https://evbtms.com/how-to-select-btms-electric-truck-bus/（"Three sizes"段＋FAQ 第 6 问）
4. DAILY-1201 高温快充：https://evbtms.com/electric-bus-btms-hot-weather-fast-charging/（"Cooling has two gears"段）
5. DAILY-1202 电池寿命：https://evbtms.com/electric-bus-btms-battery-life/（开头段）
6. DAILY-1125 流量平衡：https://evbtms.com/electric-bus-btms-battery-pack-flow-balance/（"even temperature"段）
7. post 10771 预调节早发车：https://evbtms.com/electric-bus-battery-preconditioning-early-dispatch/（"Heating"段）
8. 联系页：https://evbtms.com/contact/（文末 CTA）

---

## 三、发布包

- **标题**：How Does a Battery Thermal Management System Work on an Electric Bus?
- **SEO Title**：How Does a BTMS Work on an Electric Bus? | EVLINK
- **Meta 描述**（146 字符）：A BTMS moves heat. Coolant, a refrigeration circuit and a PTC heater hold an electric bus battery in its working band. Here is how the loop works.
- **slug**：how-battery-thermal-management-system-works-electric-bus（已核 404 空闲）
- **分类**：Guide（id 11）
- **特色图**：媒体 3618 `5kwbtms.png`（5 kW BTMS 产品实拍图，未用过；文件 https://evbtms.com/wp-content/uploads/2026/08/5kwbtms.png，2026-12-03 核 200）。备选：媒体 9665／2886 BTMS.jpg（均已核存在）。
- **内链**：上列 8 条，全部 200 已核。

---

## 四、检测与事实说明（给主 agent，不上页面）

- **检测路线**：DeepL 中转冻结（额度约 12-10 恢复），本稿为大白话直写版，按路线 A 测一次 ZeroGPT 两半；过线直发，不过线当天早上特批直发，不手工改句、不重译。
- **事实相反词／口径差异**：
  - 电芯最佳温度带：多数工程来源 15–35°C（Wevolver、Zenodo 综述、evbattery.us），Modine 报价 20–45°C——正文与 FAQ 已按来源分开写，未取一边冒充共识，未编 EVLINK 数据。
  - EVLINK BTMS 工作温度 -35~60°C 是**环境温度**（规格表值），与电芯最佳温度带不是同一口径，正文已区分。
  - COP＞2.0 @L40W18 为规格表值，已注条件；未写任何实测温差／风量／性能数据（BTMS 实测气流数据暂缺，不再向 Peter 催要）。
  - 5 kW 机型分两种：LDC502HA-5KW 单冷（制热选配）、LDC560HA-5KW 冷暖（6 kW PTC 标配）——正文写“5 kW 冷暖机型 6 kW PTC 标配”，未混淆；3 kW 机型制热为选配（外置），正文未写 3 kW 带标配加热。
  - 未用 Futrun 文中“5°C 温差损寿命 20%”等第三方营销数字；未编客户案例、测试数据、认证。
- **翻译丢项记录**：本稿直写英文，无 DeepL 回译，无丢项。
