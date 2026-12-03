# T8-12 DAILY-1203 初稿（2026-12-03，Muse 写，路线 A）

- 系列：T8 制动电阻 30 篇 · 支柱 B 技术原理 第 12 篇
- 英文标题：`Integrated vs. Split Chopper-Brake Architectures`
- SEO 标题：`Integrated vs. Split Chopper-Brake Architectures for Electric Trucks | EVLINK`
- Meta：`One box or two? The choice comes down to where your brake chopper lives and whether it can carry the current at your highest bus voltage.`
- Slug（发布时显式设定）：`integrated-vs-split-chopper-brake-architectures`
- 分类：Guide
- 特色图：媒体库另选一张未用过的 HVH-R1402 实物图（不用媒体 9971）；若库中无第二张，报缺、不代用 AI 图
- 主词：brake chopper（110/月、KD 8%，2026-12-03 复核：美国量与 10-23 一致未变，KD 10%→8%；全球 920、CPC $0、竞争激烈程度 0.04）
- 内链（8 条，发布时按锚点插入正文 HTML）：
  - 制动电阻产品页 https://evbtms.com/products/braking-resistor/ （锚点：“braking resistor product page”）
  - 原理篇 https://evbtms.com/how-braking-resistors-work-electric-vehicles/ （锚点：“how braking resistors work in electric vehicles”）
  - 故障诊断 https://evbtms.com/brake-chopper-fault-diagnosis/ （锚点：FAQ “Our fault diagnosis article”）
  - 类型与安装 https://evbtms.com/braking-resistor-types-and-installation-guide/ （锚点：“Our types and installation guide”）
  - NTC＋HVIL 安全回路 https://evbtms.com/ntc-temperature-sensing-hvil-braking-resistor-safety-loop/ （锚点：“Our NTC temperature sensing and HVIL article”）
  - 连续 vs 峰值 https://evbtms.com/continuous-vs-peak-power-braking-resistor/ （锚点：“our continuous versus peak power article”）
  - 占空比 https://evbtms.com/duty-cycle-braking-resistor-sizing/ （锚点：“Our duty cycle guide”）
  - 阻值计算 https://evbtms.com/braking-resistor-resistance-calculation/ （锚点：“Our article on resistance calculation”）
- 发布：✅ 已发布 2026-12-03，post 10844，https://evbtms.com/integrated-vs-split-chopper-brake-architectures/（Guide 分类；slug、前台、8 内链均核验通过；GSC 索引已请求；无特色图——媒体库无第二张 HVH-R1402 实物图，9971 已用过不复用，待 Peter 补图后补设）
- 流程备注：DeepL 中转冻结中（约 12-10 恢复），本次不走 DeepL；ZeroGPT 2026-12-03 单次检测：上半 100%／下半 100%（未过线，浏览器实测 09:01–09:04，免费未登录状态）；按路线 A 当天早上特批直发，不再重测、不改写。无翻译丢项记录（未做中转）。事实相反词：无（全文数字均引自 T8-8 Peter 版已验算数与 2026-10-13 产品事实）。

---

# Integrated vs. Split Chopper-Brake Architectures

Here is the short answer. Both architectures work. The choice comes down to one question: where does your brake chopper live, and can it carry the current your resistor will draw at your highest bus voltage? Get that answer right and the rest is packaging. Get it wrong and no box shape will save you.

A brake chopper is a switch. It watches the DC bus voltage and connects the resistor when the voltage climbs past a set point. The resistor is the part that turns the energy into heat. Our article on how braking resistors work in electric vehicles covers the switch and the heat sink in full. People argue about integrated versus split as if it were a contest between two products. It is not. It is a question about where the switch sits.

## Three ways to put the system together

There are three ways to build the braking circuit, and we sell all three, so I have no reason to push one over the other. All three start from the same liquid-cooled resistor family on our braking resistor product page.

The first way is the pure resistor. Your inverter already has a chopper output built in, with a rated current high enough for your resistor. Then you only need the resistor. Nothing else to buy, nothing else to cool, nothing else to wire. This is the simplest setup we see, and when it fits, it is the right one.

The second way is split. The chopper is a separate dynamic braking resistor chopper module, and the resistor is a separate unit. The switch lives in its own housing, the resistor lives in its own housing, and a cable joins them. You size each part on its own terms.

The third way is integrated. The chopper and the resistor live in one box. One housing, one coolant connection, one supplier to call. Accelera by Cummins showed this direction at IAA Transportation with its integrated brake chopper resistor, a liquid-cooled unit rated to dissipate up to 150 kW. The industry is moving that way. That does not make it right for every truck.

So the real decision is two questions, in order. Does your inverter already give you a chopper output? If it does, do you still want a separate switch? Answer those and the architecture picks itself.

## What your brake chopper has to carry

This is the calculation that decides it. Everything else is preference.

The power a resistor dissipates equals the square of the bus voltage divided by the resistance. Current equals voltage divided by resistance. The resistor stays the same. The numbers move fast when the voltage moves.

Take our HVH-R1402 as the example. Cold resistance is 2.24 ohms. At 450 V it dissipates about 90 kW and carries about 201 A when fully on. At 850 V the same resistor dissipates about 323 kW and the current reaches about 379 A. Allow for the cold tolerance of plus or minus 10 percent, and the current at 850 V can reach about 422 A.

Read that again. The resistor never changed. The voltage roughly doubled, and the current the switch must carry more than doubled with it.

So ask your inverter supplier one question before you choose an architecture: what is the rated current of your chopper output at my maximum bus voltage? If the number covers your resistor current with margin, the pure resistor setup works. If it does not, you need a separate chopper or an integrated box, and the switch in that box must be rated for the same current. A switch rated for the resistor at 450 V is not automatically rated for it at 850 V. Our article on resistance calculation walks through the same math step by step.

This is also why a braking chopper vs braking resistor comparison misses the point. They are not two options. They are two halves of one circuit. The chopper switches, the resistor burns. The question is only where the switch lives.

## Where the one-box unit wins

An integrated unit wins on three things.

It wins on space. One box takes less room than two boxes plus the cable between them. On a bus or a truck, that room is real. It is the difference between a clean install and a bracket you have to invent on the shop floor.

It wins on cooling. One box means one coolant connection. Our liquid-cooled unit runs on a single DN32 loop. One loop to plumb, one loop to bleed, one loop to check. Our types and installation guide covers the mounting side of this in detail.

It wins on matching. The switch and the resistor arrive as a pair, rated against each other by the same supplier. The matching check is done before the box leaves our factory, not on your shop floor.

There is a trade here, and I will say it plainly. When the switch and the resistor share one box, they also share one fate. If the switch fails, you pull the whole box. The swap itself is fast. The spare you carry is bigger. That is the price of the clean install.

## Where split wins

Split wins on three things too.

It wins when your inverter already has the output. Buying a second switch you already own makes no sense. If the inverter chopper output is rated high enough, buy the resistor only and stop there. If it is not rated high enough, buy a separate chopper sized to the duty and keep the resistor you already picked.

It wins on service. A failed switch means replacing the switch. A tired resistor means replacing the resistor. On a bus that has to run tomorrow, swapping one part beats swapping a whole box, and the spare parts shelf stays smaller.

It wins on freedom. You can size the resistor for the route and the switch for the current, each on its own terms. A long downhill route with a heavy load wants a resistor rated for that duty cycle. A high bus voltage wants a switch rated for that current. Split lets you answer each question separately. Our duty cycle guide and our continuous versus peak power article both feed into this sizing work.

One warning belongs here. Split does not mean mix and match without checking. Never add a second resistor in parallel on your own to fix overheating without re-checking the chopping current. That changes the resistance across the switch, and the failure point moves from the cheap resistor to the expensive switching transistor. Overheating comes from too much energy in and too little heat out. Fix the duty or the cooling. Do not guess at the resistance.

## Cooling decides more than the box does

Here is the point buyers miss. The box shape does not decide whether the system holds up on a long descent. The cooling loop does.

Our liquid-cooled unit holds 140 kW continuous for 20 minutes. That takes a coolant flow of 172 liters per minute at the DN32 connection. Over 20 minutes the loop has to carry away 168 megajoules of heat. If the flow or the temperature at the install point does not meet the numbers in the sizing math, the resistor derates or trips on a route where it worked fine before. Then the fault looks like a chopper problem, and it is not. It is a plumbing problem.

This is true for both architectures. An integrated box with a starved coolant loop derates just like a split system does. A split system with a healthy loop holds up just like an integrated one. So before you argue about one box or two, check the loop. Ask for the flow rate and the temperature at the resistor location, not just the numbers on the design drawing. Our NTC temperature sensing and HVIL article explains how the temperature signal and the interlock fit into this, and why you never bypass either one to keep a vehicle running.

The threshold rule does not change with the architecture either. The chopper turn-on voltage must sit above the battery maximum charging voltage and below the inverter trip threshold. That window is the same whether the switch is in the inverter, in its own box, or in the same box as the resistor. If the window is too narrow for your route, talk to the inverter supplier about the protection point and the charging limit. Do not raise the threshold on the roadside to make a warning light go away.

## What to send your supplier

If you want a straight answer on which architecture fits your vehicle, send us this list. We can size both options from the same numbers, and the comparison will be honest because the inputs are the same.

- DC bus voltage range, minimum to maximum
- Your inverter chopper output, if it has one, and its rated current
- Resistor cold resistance value, if you already picked one
- Threshold settings in your interface specification
- Route duty: longest descent, load, and how often it repeats
- Coolant flow rate and temperature at the resistor location
- What changed recently, if this is a fix for an existing vehicle: route, load, software, or hardware

Tell us the duty first. A city bus and a mining truck can run the same voltage and need different answers. The route decides the energy. The energy decides the resistor. The resistor current at your highest bus voltage decides the switch. The switch decides the architecture.

## Frequently Asked Questions

**My inverter already has a brake output. Does that rule out an integrated unit?**

No. It means you may only need the resistor. Buying an integrated box anyway means paying for a switch you already own. Check the rated current first. If the inverter output covers your resistor current at maximum bus voltage with margin, stop at the resistor. Our fault diagnosis article covers the same check from the troubleshooting side.

**Which architecture is easier to fix on a bus that has to run tomorrow?**

Split, in most cases. You swap the failed part and the bus goes back out. With an integrated box you swap the whole box, which is a faster job but a bigger spare to carry. If your fleet stocks spares, split keeps the shelf smaller. If your fleet has no shop of its own, the integrated box means one part number to order and one swap to do.

**Can I change the resistor value later if the route gets steeper?**

In a split system, yes, but re-check the chopping current at your maximum bus voltage before you order. A lower resistance means more current through the same switch. In an integrated unit, ask the supplier first. The pair is matched, and changing one half means re-matching the pair. Either way, do the math on paper before anyone touches the vehicle.

**Does integrated cost less?**

I will not put a number on that, because it depends on your duty cycle and your install. An integrated box saves a housing, a coolant branch, and integration hours. It also puts two parts into one spare. Get a quote for both architectures against the same duty cycle and the same route, and compare the full install, not the box price alone.

**Does the choice change the threshold settings?**

No. The turn-on voltage rule is the same either way. It must sit above the battery maximum charging voltage and below the inverter trip threshold. That window belongs to your battery and your inverter, not to the box shape. If the window is too narrow, fix it with the inverter supplier, not by picking a different box.
