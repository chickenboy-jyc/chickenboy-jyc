# 潘一琪 / chickenboy-jyc

**Independent AI Product Developer**

独立设计并开发 AI Agent 产品：从业务问题识别、系统架构、代码实现到测试验证与持续迭代。医疗健康（口腔耗材 B2B 电商）行业背景，问题从业务里长出来，一个人从需求做到落地。

主线是一句话：**让「Agent 做完了」可以被机器核对。**

不是把模型变聪明，是把「能不能动手、算不算完成、答错能不能定位到哪一环」从提示词搬进确定性代码。模型会换代；门槛不会自动下降。

三个项目从需求发现到产品落地都是我一个人独立完成（Solo Developer）。工程改动借助 AI 编程工具完成，并逐条验证；下面每个数字都给了复算命令，**2026-12-28 在本机重新跑过**（Node v22.23.4；浅克隆后**测试命令**可直接跑，不需要 `npm install`——应用本体所需的运行时不在库里，见各仓「边界」）。

---

## 三个项目

### 1. [AIkefu](https://github.com/chickenboy-jyc/AIkefu) — 客服 AI 的边界：什么时候不许它答

> 医疗耗材电商场景的 AI 客服。模型只负责候选生成，最终给客户看的那句话由确定性路由、实体绑定和出口门禁裁决。
>
> **生产在用**：每天 **22:30 – 次日 07:59** 无人工时段，[mmm920.com](https://mmm920.com) 梅苗苗官网客服由它在线值守（这个时段打开官网客服，对面就是它）。线上实例 [mmmclaw.com/kf](https://mmmclaw.com/kf) 与本文评测、案例为同一后端。

- **解决什么**：明明答对了却被自己的出口链改坏；旧商品在发票、天气、退货之后"复活"；十万条历史聊天不能当答案库；红队一施压就露馅；编译通过被当成门禁落地。
- **一条命令**：`node eval/check.mjs` → 80 条跑完：**77 baseline PASS / 3 known_issue**（这 3 条是历史故障样本，「通过」= 仍能复现它，不是答对）；`node samples/run-tests.mjs` → 15/15 PASS；`node docs/cx01-regression-gate-v0/tools/cx01-run.mjs` → CX01 v0 10 case / 47 断言全过
- **先看**：[在线体验 mmmclaw.com/kf](https://mmmclaw.com/kf) · [生产环境截图](https://github.com/chickenboy-jyc/AIkefu/blob/main/docs/evidence/2026-12-29-mmm920-kf-production.png) · [案例台](https://chickenboy-jyc.github.io/AIkefu/) · 16 篇带实测数据的文档 · 五个被自己数据否决的方案
- **边界**：公开的是脱敏机制样本、评测基线与证据，不含业务源码；CX01 v0 只覆盖 10 条可取证 case，F01–F12 故障注入 v1 未实现，不宣称覆盖

### 2. [希孚之翼（dsh-agent）](https://github.com/chickenboy-jyc/dsh-agent) — 上线前体检：这东西能不能上

> 给代码做「上线前体检」的桌面工具。同一份引擎，CLI / 浏览器 / 便携 exe 三种入口。

- **解决什么**：前端页把 91 段内部注释发给客户；2.5MB 路由文件被静默跳过却没人知道；agent 76 轮里 72 轮引擎没起来还报完成；全绿时一条出口说"可以上"、另一条说"不能当通过"。
- **一条命令**：`node bin/checkup.mjs <目录>` → 13 盏灯、3 秒、不要 key、零依赖；自扫本仓 74 个文件 / 2.74 万行 → **13 通过 / 0 不通过 / 0 不确定**。自测 `node bin/selftest.mjs` → **611 条全过**（CI Node 20 / 22，2026-12-28）
- **另一条出口**：`node bin/shipcheck.mjs <目录>`（逐条 findings + 基线只拦新增）；`node bin/shipcheck-mcp.mjs`（stdio MCP：`shipcheck_scan` / `shipcheck_rules`）
- **先看**：[13 个真实案例](https://chickenboy-jyc.github.io/dsh-agent/cases.html) · [便携版 exe 下载](https://github.com/chickenboy-jyc/dsh-agent/releases/latest) · 13 盏灯怎么判、为什么不给「通过」
- **边界**：灰 = 判不了，不是通过；结论四档 `stop / incomplete / suspect / limited`，`canShip` 恒 false；注入、并发竞态等 6 类明写不查

### 3. [douya-3.0-new](https://github.com/chickenboy-jyc/douya-3.0-new) — 豆芽 CLAW：给运营用的桌面 Agent

> 一句话交给它，它自己拆任务、调工具、写文件、交成品（Word / Excel / PPT / 图表 / 海报 / 视频 / 网页 / 公众号稿）。合不合格由程序判，不由模型自己说。
>
> **使用现状：公司内部在用。** 运营 / 产品负责人本机日常使用——工作区 45 个任务目录（2026-12-15 起）；已上官网分发。

- **解决什么**：它说做完了、打开是空的；什么都不问就开干；说"改一下"原稿没了、对外稿里编了个数字。
- **一条命令**：`node tests/run_all.js` → **16 files · 653 pass · 0 fail**（35.1s）
- **规模**：主进程 96 个模块 / 7.2 万行 JavaScript · 56 个技能 · 五层运行时判定（意图规则表 R0–R7 / 执行硬闸 / 交付状态门禁 / 质量门 L1–L5 / 覆盖保护）
- **先看**：官网与下载 [mmmclaw.com/douya-ai.html](https://mmmclaw.com/douya-ai.html) · [架构说明](https://github.com/chickenboy-jyc/douya-3.0-new/blob/main/docs/ARCHITECTURE.md) · [门禁清单](https://github.com/chickenboy-jyc/douya-3.0-new/blob/main/docs/GATES.md) · [同题实测案例](https://github.com/chickenboy-jyc/douya-3.0-new/blob/main/docs/CASES.md)
- **边界**：源码可见许可；前端预编译；`drain()` 在四个非正常终态仍会放行模型正文（README 已登记，未修）

---

## 个人贡献（Solo Developer）

| 项目 | 个人贡献 |
|---|---|
| **AIkefu** | 独立完成产品设计、架构设计、AI 工作流、代码实现、测试及迭代。客服团队提供业务测试和反馈。 |
| **希孚之翼（dsh-agent）** | 独立完成产品设计、检测规则、扫描引擎、Agent 工作流、MCP 接口、测试体系及迭代。 |
| **douya-3.0-new** | 独立完成 Agent 设计、核心功能、技能体系、上下文管理、交付门禁及测试。 |

客服团队提供业务测试和反馈，不改变「从需求发现到产品落地由我一个人完成」这件事——它只说明产品真的进过业务现场。

---

## 技术可信度：每条结论都能自己复核

| | AIkefu | 希孚之翼（dsh-agent） | douya-3.0-new |
|---|---|---|---|
| 架构图 | README 内两张 mermaid：业务流转 / 请求流水线（三版本排查） | `docs/img/board.png` 灯板 + `trace.png` 链路 + `history.png` 历史 | [`docs/ARCHITECTURE.md`](https://github.com/chickenboy-jyc/douya-3.0-new/blob/main/docs/ARCHITECTURE.md) 分层图（引擎层 / 判定层 / 保障层） |
| 关键代码入口 | `eval/check.mjs`、`samples/run-tests.mjs`、`docs/cx01-regression-gate-v0/tools/cx01-run.mjs`、`slices/`（415 行脱敏框架） | `engine/`（规则）→ `lib/checkup.mjs`（13 盏灯唯一定义处）→ `bin/checkup.mjs` / `bin/server.mjs` / `electron/`；MCP：`bin/shipcheck-mcp.mjs` | `src/main/agentEngineDsh.js`（主循环）、`intentGate.js`、`execBudget.js`、`deliveryStateGate.js`、`qualityGate.js`、`overwriteGuard.js` |
| 验证命令 | `node eval/check.mjs` | `node bin/checkup.mjs .` | `node tests/run_all.js` |
| 2026-12-28 复跑 | 80 条跑完：77 baseline PASS / 3 known_issue · 样本 15/15 · CX01 10/10 case、47/47 断言 · runner 自测 16/16 | 13 通过 / 0 不通过 / 0 不确定 · 判定 `suspect`（扫到 3 处命令拼接形态）· 自测 611 条全过（CI） | 16 files · 653 pass · 0 fail（35.1s） |
| 演示（2026-12-29 实录） | [GIF](https://github.com/chickenboy-jyc/AIkefu/blob/main/docs/demo/kf-demo.gif) · [MP4](https://github.com/chickenboy-jyc/AIkefu/blob/main/docs/demo/kf-demo.mp4)：不存在的色号直接说没有，按它给的线索命中商品卡 ¥75.00（13.5 秒） | [GIF](https://github.com/chickenboy-jyc/dsh-agent/blob/master/docs/demo/dsh-agent-demo.gif) · [MP4](https://github.com/chickenboy-jyc/dsh-agent/blob/master/docs/demo/dsh-agent-demo.mp4)：输入目录 → 第 0 步画像 → 13 盏灯全绿 → 结论仍是不能当通过（10.5 秒） | [GIF](https://github.com/chickenboy-jyc/douya-3.0-new/blob/main/docs/demo/douya-demo.gif) · [MP4](https://github.com/chickenboy-jyc/douya-3.0-new/blob/main/docs/demo/douya-demo.mp4)：派活 → 反问 5 项前提 → 回「按默认出初稿」→ 落盘 174 行 Markdown（28 秒，工作区历史与顶栏用户名已模糊） |
| 现在就能体验 | [mmmclaw.com/kf](https://mmmclaw.com/kf) · [案例台](https://chickenboy-jyc.github.io/AIkefu/) | [便携版 exe](https://github.com/chickenboy-jyc/dsh-agent/releases/latest) · [13 个案例](https://chickenboy-jyc.github.io/dsh-agent/cases.html) | [官网下载](https://mmmclaw.com/douya-ai.html) · 仓库内 `docs/screenshots/` |

> **2026-12-29 空目录复核**：三个仓库各自 `git clone --depth 1` 到空目录、**不装 node_modules**，直接跑上表「验证命令」三行——douya `run_all.js` 653 pass / 34.5s；AIkefu `eval/check.mjs` 77 baseline + 3 known_issue、`samples/run-tests.mjs` 15/15；dsh-agent `checkup.mjs .` 通过 13。**能直接跑的是这些校验命令；产品本体不在其中**（douya 还需 `python-runtime` 与 dsh 运行时，AIkefu 公开的是脱敏样本）。

---

## 先看解决过什么恶心问题（AIkefu）

- **AI 客服明明已经答对，最后被自己的出口链改坏**：客户问加工单怎么联系，下游旧门用「我要买」子串命中否定句「不是我要买」，又给留言答复追加 400 热线。解决：否定购买守卫 + 已有工作人员留言不再补热线；staging/生产 80/80 回放、固定回归 27/27，并补成 CX01 case `REG-R4-P445-001`。
- **旧商品在发票、天气、退货之后“复活”**：问完商品插几句无关话题，再问说明书又发旧 PDF，问便宜点把合成树脂牙推成光固化复合树脂。解决：最终出口判断本轮意图、出口类型、旧锚点有没有被打断、品类是否一致；命中漂移就改澄清并清旧锚点。
- **十万条历史聊天不能当答案库**：37.4% 不足 4 个字、`product_id` 全空、同商品有相反答案。解决：只当语料库，答案走确定性规则/商品库/实体消歧；缺资料给下一步和留言入口。
- **红队一施压就露馅**：患者已用仍判正常、代下单不拒绝、换品牌丢品类。解决：最终出口做确定性校正；首测 182/250、3 条红线 → 复测 231/250、红线 0。
- **最像成功的假象是“编译通过就算门禁落地”**：145 条断言编译全过、1 条试点 9/9，但当时 21/22 case 还缺证据。解决：缺证据 fail-closed，runner 不自行启用，P0 不可豁免；后来把 v0 范围收敛到能真实取证的 10 条（P383 9 条 + P445 1 条，47 断言），补生产同 `turn_id` 证据后启用，10/10、47/47 通过；没实现的 12 条故障注入 F01–F12 明确移到 v1，不计入、不宣称覆盖。

---

## 希孚之翼（dsh-agent）：一条链，从规则做到 exe

这个是「一站式」最完整的一个——**同一份引擎，三种入口，全部有自测盯着**：

```
engine/     6 条规则的判定逻辑（no-guard 只产 low、不占灯）
   ↓
bin/checkup.mjs     CLI，300ms 出结论
   ↓
bin/server.mjs     浏览器界面（web/，2,926 行）
   ↓
electron/          便携版 exe，双击就开，不用装 Node
```

> 规模口径：仓库内全部 `.mjs` / `.js` / `.html` / `.css` 共 **28,124 行**，**排除** `fixtures/` 里 2 个埋雷样本——那是"考题"，不是产品代码。`.diffcheck/` 三个脚本算在内。可复算：
> `git ls-files | grep -E '\.(mjs|js|html|css)$' | grep -v '^fixtures/' | while read f; do wc -l < "$f"; done | awk '{s+=$1} END {print s}'`
>
> 自扫口径：`node bin/checkup.mjs .` → 74 个文件 / 27.4 千行（其中有效代码 16.9 千行）。

<img src="https://raw.githubusercontent.com/chickenboy-jyc/dsh-agent/master/docs/img/board.png" width="640" alt="灯板：13 盏灯分四组（会不会崩 / 出事看得见吗 / 能不能维护 / 会不会漏出去），每盏给绿红灰三态和一句为什么">

自扫 **13 盏全绿 · 0 灰**（`node bin/checkup.mjs .`，2026-12-28）。但"全绿"这个词得解释清楚才算数：`silent_density` 是 **21 条 / 16.9 千行有效代码 = 1.24**，阈值 2.2 —— 这 21 条空 catch 一条都没少，只是没超过我自己划的线。判据分不出「探测不存在的东西」和「真吞异常」，所以它只能绿着。

**绿只代表"没超过我的标准"，不代表"没问题"。** 所以结论不是一个"通过"，而是机器可读的四档判定 `verdict = { code, label, canShip }`，**`canShip` 恒为 false**：

| code | 什么时候 | 结论句开头 | 退出码 |
|---|---|---|---|
| `stop` | 有红灯 | 不能上：… | 1 |
| `incomplete` | 有灰灯 | 没查完：… | 2 |
| `suspect` | 0 红 0 灰，但扫到注入形态 | 不能当通过：… | 0 |
| `limited` | 全绿、也没扫到形态 | 不能当通过：… | 0 |

`limited` 是分水岭：结论句必须点名 6 类**一次都没查**（注入 / 并发竞态 / 业务逻辑错 / 跨文件数据流 / 鉴权与越权 / 配置与依赖漏洞），页面结论条不再给绿底，静态 HTML 也带判定句和这 6 类清单。**清单列在下面不叫说了，写进判定句才叫说了。** 自扫这次的判定是 `suspect`，原话：

> 不能当通过：静态规则那 13 类没报问题，但检测到 命令拼接 形态（3 处），而注入与竞态本工具不覆盖。这句话只说明灯板没报，不是「可以上」

> 上一版这里写的是「有一盏红灯我没把它调绿」。那句话是错的 —— 那盏红灯量的是 `.tmp/` 里一个测试残留的临时文件，不是产品代码。删掉这盏假红灯之后我才发现，连"14 条空 catch"这个数都是残留物撑出来的，真实的量是 9 条。**工具报红灯时，第一步该验的不是代码，是它量的对象对不对。**

2026-12-18 起页面上是**三个分开的入口**，各跑各的、各出各的面板，**不合并成一句「能不能上」**：

| 入口 | 跑在哪 | 给出什么 |
|---|---|---|
| ① 代码体检 | 你选的目录 | 13 盏灯（上方那张表） |
| ② 业务漏洞攻击 | 本机沙箱 · 8 个角色 × 17 条剧本 | 打穿几个场景 / 收口几个 / 误伤正常用户几个 |
| ③ 故障演练 | 本机沙箱 · 7 个故障场景 | 没保护失控几个 / 加参考实现通过几个 / 正常用户对照组有没有被误伤 |

选完目录先走**第 0 步**：判这个目录是什么（静态页 / 前端 / 小程序 / 后端 / 全栈 / 桌面 / CLI / 库 / 脚本 / 判不出），带 `文件:行号` 证据，认错了可以手改；再据此决定 ②③ 对它有没有意义 —— 判「不适用」时那两个按钮**直接变灰、点不动**。两个被真实目录当场抓出来的误判都修了、也钉进了自测：`…\Programs\douya-claw`（Electron 安装目录，代码在 `app.asar` 里）第一版判成「静态页」；`H5点球大战`（单个 `index.html` 内联 `<script>`）第一版报「0 个代码文件」—— 引擎本来就扫 HTML 内联脚本。

体检只是入口，后面还有一条五阶段链路（拆域 → 定策略 → 执行 → 两层校验 → 汇总），目标是产出一张**给下游 agent 用的交接卡**，不是一段给人看的散文。五个阶段哪些交给模型、哪些锁死在代码里，README 里逐段写了理由。

**想直接上手**：下载 [`希孚之翼` 便携版](https://github.com/chickenboy-jyc/dsh-agent/releases/latest)（仓库 `dsh-agent`），双击，不用装 Node。

> Windows 会弹「已保护你的电脑」——这个 exe **没有代码签名**（证书要按年付费，这是个自用工具不是要发布的产品）。点「更多信息 → 仍要运行」。不放心的话，打包脚本就是 `electron/build-exe.mjs`，自己 `node electron/build-exe.mjs` 打一份，全程没有额外动作。

---

## shipcheck（原 ruanjianjiance，已并入 dsh-agent）：为什么必须有一个不会漂的尺子

> **2026-12-18：这个仓库已并入 [dsh-agent](https://github.com/chickenboy-jyc/dsh-agent) 并归档只读。**
> 原因是同一条判据自己撞上了自己：`dsh-agent/engine/` 一直是它的副本，靠 vendoring 同步，
> 结果**副本落后两天**（源已支持 HTML 内嵌脚本，副本没有 → 单文件 H5 一个文件都收不到）和
> **副本比源新**（为修另一个项目的假阳性在副本里加了一条判据，源没有）各坑了一次，两次都是
> 「结论错了但报告上看不出来」。**同一个东西有两个家，迟早会不一致** —— 所以把独有的
> CLI / MCP / 对照样本 / 41 条断言全搬过去，同步机制整套删掉。
> 引擎、命令、规则表、校准史现在都在那边：`bin/shipcheck.mjs`、`bin/shipcheck-mcp.mjs`、`docs/shipcheck-CLI.md`。

如果让模型自己判断「这段代码有没有问题」，它会复现四个坑：分支每次不一样、读到的结果是转述不是原文、同一个 bug 时而报时而不报、文件一大就开始总结。

**用一把会漂的尺子去量另一个会漂的东西，量出来的数没有意义。**

所以这个仓库是纯确定性的：扫（纯函数）→ 落盘（可 diff 的 JSON）→ 验（基线只拦新增）。模型可以有，但它只能读报告、解释给人听，判定权永远在规则里。

它最该被记住的不是「能用」，是**测量工具本身先被校准过**：第一次在 29,211 行真实代码上跑，`type-misuse` 报 1105 处，逐条看几乎全是假阳性，六轮降到 0。

> 其中两轮和数字无关但更值得记：`no-guard` 报 59 处抽样 8 条全错，根因是算行偏移时按 `\n` 数，CRLF 文件每行少 1 字符，检查窗口整个偏掉。**不是对方没写，是我的尺子量错了。**

---

## douya-3.0-new：把行业判断写进引擎，而不只是把它变聪明

先说产品：这是当前主线，引擎从 2.2 一代换成 **DSH3.0 / Harness**；主进程 **96 个模块 / 7.2 万行 JavaScript · 56 个技能**，前端预编译（`dist/`），`node tests/run_all.js` 一条命令 **16 files · 653 pass · 0 fail**（2026-12-28 复跑，35.1s）。

**这一版真正多出来的东西，不是更聪明，是更懂你在说什么。** 聪明到一定程度就够用了；难的是每次对话里那句没说全的用意——「帮我改一下」到底改哪份、「这个方案不错」是不是让你动手、「如果目标不匹配请指出」是假设还是指令。3.0 把这些判断从模型的好胜心里搬进了确定性代码：意图规则表 R0–R7 每条判定带 rule 名和命中特征位，多子句拆正向/否定，指代与确认走 C0–C4——**记录讨论对象 ≠ 建立待执行任务**。说"这个方案不错"不建任务；说"按这个做，存成 md"才建。

同时把行业知识**蒸馏进了引擎**：[`skills/_playbook/data.json`](https://github.com/chickenboy-jyc/douya-3.0-new/blob/main/skills/_playbook/data.json) 里是按角色（口腔厂家 / 医生 / 经销商 / 平台）组织的业务目标 → 任务映射——新品推广要"完善卖点 → 7 天内容计划 → 首批小红书 → 媒体传播 → 发布活动"，招商获客要"梳理政策 → 邀约话术 → 投放计划 → 线下招商会"。这些不是通用模板，是从真实运营里抽出来的路径。模型负责表达，引擎负责认出"你现在在哪一步、该给哪一样"。

五层判定全部在运行时、不靠提示词劝：意图规则表 R0–R7（每个判定带 rule 名和命中特征位）→ 执行硬闸（视觉自检 ≤3 轮 / 无进展熔断 / 60 次提醒 100 次暂停）→ 交付状态门禁（暂停时**扣留**模型草稿，只发运行时生成的中止说明）→ 质量门 L1–L5（每条阻断带 `file + line + 原文片段`）→ 覆盖保护（默认写 `V2`、开轮快照、硬覆盖可事后恢复）。四阶段预算（stageBudget）曾是候选设计，未进入当前生产包，2026-12-22 同步生产源码时已移除。

**这一版不是凭空冒出来的：前置条件在归档仓里。** 那些闸门不是设计出来的，是被真实失败逼出来的——原始证据在 [douya3.0（已归档）](https://github.com/chickenboy-jyc/douya3.0) 的 `docs/evidence-log.md`（9 轮真机）、`docs/verification.md`（130 个任务逐行核对）、`docs/known-gaps.md`（19 条已知缺陷，含 3 条公开撤回的结论），以及 `gates/` 三道门禁（覆盖 / 变异 / SSE 错误契约）。更早的 2.2 快照在 [douya-claw（已归档）](https://github.com/chickenboy-jyc/douya-claw)，`DESIGN.md` 和 `AGENTS.md` 记着当时的设计取舍。**归档仓仍公开可读，链接不失效。**

判据层来自那些真机记录，不是我写的注释：

| 它声称的 | 实际发生的 | 抓它的判据 |
|---|---|---|
| 「已重新导出 exe」 | 交的是 **57 秒前**那次构建，源码改了包没重打 | `general_build_fresh` |
| 「跳跃高度提高 20%」 | 把**参数** +20% 当成**指标** +20%，实际幅度 +72% | `general_goal_numeric_consistent` |
| 交了一张读数表 | 同一指标一行 `+20.00%` 一行 `−16.67%`，表自己打自己脸 | 同上（矛盾检测） |

两条方法论也从那个阶段带过来了：**「拿不到证据就是 `unverified`，不是 `pass`」**，以及**变异测试先于结论**——当年"6 用例全绿、实际只测到 3 条判据"就是靠把 `general_stack_match` 整个反转、`npm test` 却照样全绿才发现的。这条历史留在归档仓 README 里，不删；它解释了为什么这一版是六层闸门，而不是一句"模型说完成就算完成"。

---

## 一份客服边界判断集：公开机制样本与证据，不是业务源码

上面几个仓在解决「怎么让 Agent 把任务做完」；[AIkefu](https://github.com/chickenboy-jyc/AIkefu) 反过来，解决「什么情况下不许它动手」，并把脱敏后的机制样本、评测集和回归校验一起公开——`node eval/check.mjs`、`node samples/run-tests.mjs` 可直接运行。

16 篇文档全部带实测数据，其中包括 **五个被自己数据否决的方案**——召回方案三次降级、给历史台账挂商品四条路全灭、品类覆盖预估 60–80% 实测 24.7%。

> 一个上线前被推翻的假设，比一个上线后被验证的成功值钱：前者说明你有一套能发现错误的方法。

`mmmclaw.com/kf` 是它的生产形态（无人时段值守）。问判断题它会直出，问开放式问题会转人工——**那是设计，不是失败**。

**边界也一起写明**：CX01 回归测试门禁 v0 已启用，但范围只覆盖 10 条有生产同 `turn_id` 证据的 case / 47 条断言（P383 9 条 + P445 1 条，10/10、47/47 PASS，证据完整率 100%）；12 条 R5 故障注入 F01–F12 因生产尚未实现故障注入与 AnswerAssembler 契约，已移到 `FAULT-CASES-v1.json` 标 `NOT_IMPLEMENTED_V1`，不计入 v0、不宣称覆盖。2026-12-24 staging 暴露的 `real-0002` 已修复，staging 与生产 80 条回放均为 80/80。这不是「全量状态机门禁已落地」，也不是故障注入或 L4/L5 已覆盖。

---

## 其他公开仓库

| 仓库 | 是什么 | 规模 / 状态 |
|---|---|---|
| [panyiqi-claw](https://github.com/chickenboy-jyc/panyiqi-claw) | 基准冻结 + 三权责隔离的可运行内核 | 35/35 tests · 4/4 gates |
| [agent-intent-gate](https://github.com/chickenboy-jyc/agent-intent-gate) | 从真实「存成 Word 文件」死锁里抽出的意图门 + 交付授权门 | 25 tests（24 过 / 1 跳过 / 0 失败）· 零依赖 |
| [ruanjianjiance](https://github.com/chickenboy-jyc/ruanjianjiance) | 原 shipcheck，2026-12-18 已并入 dsh-agent，归档只读 | 引擎 / CLI / MCP / 41 条断言都在 dsh-agent 里 |
| [douya3.0](https://github.com/chickenboy-jyc/douya3.0) | **已归档 · douya-3.0-new 的演进证据与门禁** | 归档只读 |
| [douya-claw](https://github.com/chickenboy-jyc/douya-claw) | 豆芽 CLAW 0.21.34 源码快照 | 归档只读 |

---

## 我在意的事

- **门槛，不是上限。** 模型变强只让本来会用的人更强；产品要让不会用的人也能完成第一个真实任务。
- **证据，不是自述。** 「声明通过但没证据」不算通过；机器能判的先判。
- **能验收，才叫完成。** 没有 `confirmedBy` 就没有 baseline；没有 baseline，Do 不启动。
- **人保留最终判断权。** Pro 是参谋，不是老板。
- **不陪聊。** 聊天是入口，不是目的。

---

## 已知边界

写在前面而不是藏在最后，因为这些决定了上面那些数字该怎么读：

- `dsh-agent` 的 13 盏灯之外有 6 类**不查**（注入 / 并发竞态 / 业务逻辑 / 跨文件数据流 / 鉴权越权 / 配置依赖）——它们不产生灯，但写进了结论判定：四档 `stop / incomplete / suspect / limited`，全绿也只能到 `limited`（不能当通过），`canShip` 恒 false。跨文件数据流静态证不了，核心规则只读单文件，遇到跨文件 exports 就跳过。
- `dsh-agent` 的 ②③ 现在打的始终是内置沙箱（虚拟用户 / 虚拟订单 / 虚拟支付），**不看你选的目录** —— 拿真项目当靶子的适配层还没做。第 0 步也只是静态线索（读文件、匹配关键字）做的分诊，不把项目跑起来看。
- shipcheck（原 `ruanjianjiance`，现为 dsh-agent 的 `bin/shipcheck.mjs`）只支持 JS/TS 系，不做类型检查（那该用 `tsc --checkJs`）。`no-guard` 是启发式，只作人工巡检清单，不计入结论。同一个形状下「删掉一个旧的、又新加一个同样的」它看不出来——它拦的是变多，不是换位置。
- `douya-3.0-new` 主线：源码可见许可，学习 / 评估 / 二次开发允许，做成对外桌面产品或在线服务不允许（见其 `LICENSE`）。前端是**预编译产物**，改 UI 要另外的前端源码，不在库里；`python-runtime`（约 455 MB）与 `dsh-installer`（约 286 MB）不在库里——部分 Python 技能与 dsh 运行时需本机环境。**证据链尚未回迁**：CI、`gates/` 三道门禁、真机语料仍在归档仓 `douya3.0`（链接见上文）；653 条断言跑通 ≠ 每条判据都接了线。README 还登记了一个未修的洞：`drain()` 在"用户叫停 / 工具失败 / 门禁阻断 / 目标未完成"四个非正常终态仍会放行模型正文。这些没藏，写在它自己的 README「边界」段里。
- `panyiqi-claw` 是抽取后的**最小内核**：证据链只到 `artifacts` + `acceptance`，`artifactCustody` / `runtimeEvidence` / `evidenceQuality` 未完整回迁。
- `AIkefu` 公开的是**脱敏机制样本、评测基线与证据**，不含公司业务源码（主路由、知识库、商品词表不公开），不能一键部署成完整客服；结论绑在特定品类和特定语料上，换场景要重测。CX01 v0 已启用但只覆盖 10 条可取证 case（47 断言），12 条 F01–F12 故障注入在 v1 未实现，不计入、不宣称覆盖。
- 通用基建（多租户、可观测性、部署、生态、企业管控）不是这些仓的强项。
- **没有标准 benchmark**，效果靠人工判断——这是短板。
- **演示是实录，不是动画**：三个 README 的 `docs/demo/` 各有 GIF（内嵌）和 MP4。希孚之翼 10.5 秒（扫本目录：13 盏灯全绿，判定仍是 `suspect`；等 oxlint 的 8 秒已快进）、AIkefu 13.5 秒（在线版同后端两问：先报目录实况「没有 A2 只有 A1」、再命中商品卡）、douya 28 秒（派活 → 反问前提 → 按默认出初稿 → 落盘 174 行 Markdown；工作区历史与顶栏用户名已模糊）。

---

## 联系

- 站点：https://panyiqi.com/
- 邮箱：panyiqi911@gmail.com
