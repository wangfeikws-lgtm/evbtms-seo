# EVLINK 重点页公开核验与优化稿 · 2026-12-07

本记录为公开页面核验及实施稿。待 WordPress 保存和公开读回后再登记为上线。

## 高压冷却液加热器产品页

- 公开页返回 200，canonical 自指，正文只有一个 H1。页面现有「Compare Heater Models」跳转到 `#hvch-models`，现有「Discuss your project」指向联系页。选型询价页返回 200。 [产品页](https://evbtms.com/products/high-voltage-coolant-heater/) · [选型询价页](https://evbtms.com/high-voltage-coolant-heater-selection-quote/)
- 现标题 `High Voltage Coolant Heater Manufacturer | EVLINK`。首轮维持标题，先补全搜索描述和现有按钮名称，方便保持标题试验变量一致。现搜索描述仅提 A、Q 两个系列，公开型号目录已含 D 系列。 [All models](https://evbtms.com/products/high-voltage-coolant-heater/high-voltage/) · [D 系列](https://evbtms.com/d-series-dual-flow-ptc-coolant-heater/)

| 字段 | 改前 | 拟改 |
| --- | --- | --- |
| Rank Math SEO Description | Explore EVLINK high-voltage coolant heaters for battery and cabin heating in electric buses and trucks. Compare A and Q series by voltage, power and application. | Compare EVLINK high-voltage coolant heaters for battery and cabin heating. Check voltage, heating power and coolant-loop fit for electric buses and trucks. |
| Elementor 首屏联系按钮 | Discuss your project | Request Heater Selection Support |
| Elementor 型号区内链 | 产品页主要引导至本页型号比较区和分型号链接 | 在型号比较区末尾加一条 `View the full coolant heater model range`，连接现有 All models 目录。若更新时正文已有等效目录链，只保留已有入口。 |

验收时普通公开 URL 返回 200，新描述和按钮文案在页面源和屏幕上显示。分别检查 1440px 和 390px 的主按钮可用，原有 `#hvch-models` 及联系页仍可到达，目录含 D 系列。按钮优先延用当前联系目标，保留已验收路径。7 天后复核同页 GSC 的点击、曝光和 CTR，并记录是否观察到 Google 采用新摘要。

## 制动电阻原理文章

- 公开正文 `Next Steps` 已有产品页链接 `braking resistor page`。页面的 T8-12 链接在推荐区出现。产品页和 T8-12 均返回 200，canonical 自指。 [原理文章](https://evbtms.com/how-braking-resistors-work-electric-vehicles/) · [产品页](https://evbtms.com/products/braking-resistor/) · [T8-12](https://evbtms.com/integrated-vs-split-chopper-brake-architectures/)
- 在 Step 5 段落末尾新增一处正文链接，引到构型对比。把尾段原有的通用产品链接文字改为更具体的型号入口。现有产品链接沿用原 URL。

Step 5 拟新增段落

> If you are deciding where the brake chopper should sit, compare [integrated and split chopper-brake layouts](https://evbtms.com/integrated-vs-split-chopper-brake-architectures/) before you finalize the coolant routing and service access.

尾段原锚文本 `braking resistor page` 改为 `EVLINK liquid-cooled braking resistor configurations`，仍指向同一产品 URL。保存后检查两条链接实际出现在正文、目标页返回 200，文章 URL、单一 H1 和原有 H2 顺序一致。采用相同 GA4 落地页维度和等长窗口对比改前后的参与会话，小样本先记录方向。

