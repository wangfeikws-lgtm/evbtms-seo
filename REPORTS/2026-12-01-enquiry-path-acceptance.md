# HVCH／三合一询盘路径验收报告（2026-12-01）

- 验收时间：2026-12-01 12:51–12:52（+08），云端浏览器 Environment 1
- 验收对象：四周询盘计划 12/01 项（周二派工第 3 项，原派 Codex，Codex 未交，Muse 补位执行）
- 结论：桌面端两页询盘路径均通，无障碍；**移动端 390px 已补测**：两页＋contact 页均无页面级横向溢出、表单可用；HVCH 对照表横滑修复已于 15:18 实测通过（见末节）；仅剩三合一弹窗手机打开未证实一项。

## 页面 1：三合一控制器页 https://evbtms.com/products/three-in-one-controller/

- 咨询入口存在且可点击：首屏按钮“Discuss Your Controller Project”；页尾同文案链接；文中链接“Request a Controller Interface Review”。三者均指向同一个 Elementor 弹窗（popup id 5418），不跳转新页面。
- 点击首屏按钮后，弹窗“Submit Your Sourcing Request”立即打开，标题与说明完整显示。
- 表单字段齐全，共 6 项：First Name、Last Name、Email（* 必填）、Phone Number/WhatsApp、Subject、Your Message（* 必填），均可见、可定位。
- 提交按钮“SUBMIT FORM”呈蓝色、可见，元素状态未显示禁用，判定为启用。未点击提交，未发送测试咨询。

## 页面 2：HVCH 产品页 https://evbtms.com/products/high-voltage-coolant-heater/

- 咨询入口存在：首屏按钮是“Compare Heater Models”（非咨询）；正文首段即有咨询链接“Discuss your project”；页内另有多个同类入口（“Send Project Inputs”“Request Model Recommendation”“Discuss Validation Requirements”及页尾“Discuss Your Coolant Heater Project”），经核查均指向 https://evbtms.com/contact/。
- 点击“Discuss your project”后正常跳转至 https://evbtms.com/contact/ ，页面标题“Contact EVLINK | EV Thermal Management Solutions”，标题“Discuss Your EV Thermal Management Project”与表单“PROJECT INQUIRY / Tell Us About Your Project”正常加载，无报错、无空白。
- 表单字段与页面 1 相同，共 6 项，均可见。
- 向下滚动后提交按钮“SUBMIT FORM”完整可见、呈蓝色，元素状态未显示禁用，判定为启用。未点击提交，未发送测试咨询。

## 未发现的障碍

两页均未出现缺失入口、按钮失效、表单不加载或字段缺失的问题；两页表单结构一致。

## 移动端窄屏布局（2026-12-01 13:18 补测，已验证）

- 方法：本地镜像＋无头 Chrome CDP，390×844 视口、DSF 2、Pixel 8 UA，三页实测（非桌面截图缩放）。样式与 jQuery／Elementor 前端 JS 均已加载（第二轮测量；第一轮 13:12 因 JS 未加载、HVCH 视口异常 innerWidth 1560，作废）。
- 三合一页：390px 下文档宽 390、无横向溢出；首屏按钮为真实样式按钮（269×43），可见可点。
- HVCH 页：390px 下文档宽 390、无页面级横向溢出；页内“Discuss your project”点击后实际跳转至 contact 页（镜像内导航成功）。
- Contact 页：表单 308px 宽，6 字段上下排列（各 308×50）、提交按钮“SUBMIT FORM”（166×62）可见可用；无溢出。页内第二个表单实例为隐藏状态（0×0），疑为页脚重复表单，不影响使用。
- 测量与截图文件：`~/workspace/goals/evbtms-com-seo-traffic-growth/hidden_files/enquiry-path-390px-2026-12-01/`（results-390px.json＋各页截图）。

## 移动端遗留一项

1. **HVCH 对照表横滑修复已验证通过（2026-12-01 15:14–15:18，Peter 15:07 批修）**：原问题为对照表实宽 877px、390px 下右缘被切。修复：Elementor 文本编辑器小部件（data-id e4e81d2）内，表格包进 `<div style="overflow-x: auto; -webkit-overflow-scrolling: touch;">`，表格内联样式加 `min-width: 800px`；文字、数字、链接一字未改；桌面端外观未变（9 列全可见）。390px 复测（本地镜像＋CDP，table-wrap-probe.json＋hvch-390-table-scrolled.png）：容器 clientW 370、scrollW 877、可横滑 507px；横滑到底后最末列 Weight（left 309、right 379）完整可见，Control interface 列亦可滑到；页面本身无横向溢出。此项关闭。
2. **三合一弹窗手机打开未证实（仍 open）**：镜像里点按钮后弹窗仍为 display:none，未打开；疑为 Elementor Pro 相关 JS chunk 未随镜像加载，是镜像缺口、不是站上缺陷的证据。桌面端已实测弹窗立即打开。手机打开行为仍需真机或线上法复核一次。

## 备注

- HVCH 页首屏主按钮是“Compare Heater Models”而非咨询入口，但页内咨询入口有多个，路径是通的，不算障碍。
- 验收未提交任何表单，实收询盘不受影响。
