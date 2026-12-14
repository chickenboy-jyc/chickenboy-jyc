# 潘一琪 / chickenboy-jyc

一个人，从一条判据到双击能跑的 exe，全程自己做。

主线是这个问题：**怎么让「Agent 做完了」这句话可以被机器核对。**

不是把模型变聪明，是把「能不能动手、算不算完成」从提示词搬进确定性代码。模型会换代；门槛不会自动下降。

---

## 先看能跑的

下面每一条都是**已经跑出来的输出**，不是计划、不是设想。全部零第三方依赖，`node` 直接跑。

| 仓库 | 一条命令 | 它给出的东西 | 规模 |
|---|---|---|---|
| [dsh-agent](https://github.com/chickenboy-jyc/dsh-agent) | `node bin/checkup.mjs <目录> --html r.html` | 12 盏灯、3 秒、不要 key。**灰 = 判不了，不是通过** | 14,896 行（mjs/js/html/css）· 336 条自测 |
| [ruanjianjiance](https://github.com/chickenboy-jyc/ruanjianjiance) | `node bin/shipcheck.mjs <目录>` | 确定性扫描：同输入同输出。29,211 行真实代码 1 秒 | 3,659 行 · 28 条自测 |
| [douya3.0](https://github.com/chickenboy-jyc/douya3.0) | `node tests/checks.test.mjs` | 判据回归：6 用例双向断言。**10 条判据只断言了 3 条，缺口写在 README 里** | 85,226 行 · 主进程 101 模块 |
| [panyiqi-claw](https://github.com/chickenboy-jyc/panyiqi-claw) | `npm test && npm run gates` | 基准冻结 + 三权责隔离的可运行内核 | 35/35 tests · 4/4 gates |
| [agent-intent-gate](https://github.com/chickenboy-jyc/agent-intent-gate) | `node src/demo.mjs "把这份诊断报告存成 Word 文件"` | 从真实死锁里抽出来的意图门 + 交付授权门 | 25 tests · 24 过 / 1 跳过 / **0 失败** · 零依赖 |

**想直接上手**：下载 [`dsh-agent` 便携版](https://github.com/chickenboy-jyc/dsh-agent/releases/latest)，双击，不用装 Node。

> Windows 会弹「已保护你的电脑」——这个 exe **没有代码签名**（证书要按年付费，这是个自用工具不是要发布的产品）。点「更多信息 → 仍要运行」。不放心的话，打包脚本就是 `electron/build-exe.mjs`，自己 `node electron/build-exe.mjs` 打一份，全程没有额外动作。

---

## dsh-agent：一条链，从规则做到 exe

这个是「一站式」最完整的一个——**同一份引擎，三种入口，全部有自测盯着**：

```
engine/     6 条规则的判定逻辑（no-guard 只产 low、不占灯）
   ↓
bin/checkup.mjs     CLI，300ms 出结论
   ↓
bin/server.mjs     浏览器界面（web/，1,633 行）
   ↓
electron/          便携版 exe，双击就开，不用装 Node
```

<img src="https://raw.githubusercontent.com/chickenboy-jyc/dsh-agent/master/docs/img/board.png" width="640" alt="12 盏灯：11 绿 1 红 0 灰，结论行给出「不能上」并说明原因">

上面那盏红灯是真的，我没把它调绿：14 条空 catch / 8.8 千行 = 1.59，阈值 2.2。逐条看过，多数是「探测不存在的东西」这类正常失败，但判据分不出，所以只能红着。**调松阈值把它变绿，等于把判据变成装饰。**

体检只是入口，后面还有一条五阶段链路（拆域 → 定策略 → 执行 → 两层校验 → 汇总），目标是产出一张**给下游 agent 用的交接卡**，不是一段给人看的散文。五个阶段哪些交给模型、哪些锁死在代码里，README 里逐段写了理由。

---

## ruanjianjiance：为什么必须有一个不会漂的尺子

如果让模型自己判断「这段代码有没有问题」，它会复现四个坑：分支每次不一样、读到的结果是转述不是原文、同一个 bug 时而报时而不报、文件一大就开始总结。

**用一把会漂的尺子去量另一个会漂的东西，量出来的数没有意义。**

所以这个仓库是纯确定性的：扫（纯函数）→ 落盘（可 diff 的 JSON）→ 验（基线只拦新增）。模型可以有，但它只能读报告、解释给人听，判定权永远在规则里。

它最该被记住的不是「能用」，是**测量工具本身先被校准过**：第一次在 29,211 行真实代码上跑，`type-misuse` 报 1105 处，逐条看几乎全是假阳性，六轮降到 0。

> 其中两轮和数字无关但更值得记：`no-guard` 报 59 处抽样 8 条全错，根因是算行偏移时按 `\n` 数，CRLF 文件每行少 1 字符，检查窗口整个偏掉。**不是对方没写，是我的尺子量错了。**

---

## douya3.0：一个完整的桌面 Agent，外加一层能核对它的判据

先说是产品：Windows 安装包 220 MB，自带 Python 运行时和全部技能；主进程 **101 个模块 / 73,307 行**；前端预编译；`npm run start:demo` 零账号进界面。判据是它最硬的一层，所以下面讲判据。

Agent 最危险的不是不会做，是**自信地说做完了**。

下面每一条都来自真机记录，语料原样在 `tests/fixtures/runs/`：

| 它声称的 | 实际发生的 | 抓它的判据 |
|---|---|---|
| 「已重新导出 exe」 | 交的是 **57 秒前**那次构建，源码改了包没重打 | `general_build_fresh` |
| 「跳跃高度提高 20%」 | 把**参数** +20% 当成**指标** +20%，实际幅度 +72% | `general_goal_numeric_consistent` |
| 交了一张读数表 | 同一指标一行 `+20.00%` 一行 `−16.67%`，表自己打自己脸 | 同上（矛盾检测） |

十条判据，每条给「通过 / 失败 / **证据不足**」+ 为什么 + 出处。`unverified` 是独立结论——证据不足时说「我不知道」，比猜一个 PASS 诚实。

六条断言是**双向**的：既抓「做错了却判过」，也抓「做对了却判死」。只测一面的测试会奖励越来越严的判据，直到把正确交付全判死——这件事在这个项目里真实发生过。

**但这六条断言只覆盖十条判据里的三条**：`general_build_fresh`（run16）、`general_goal_numeric_consistent`（run17/20/21/22）、`general_deliverable_present`（run19）。另外七条零覆盖——即使逻辑整个写反，测试也不会红。这不是推测，变异测试验过：把 `general_stack_match` 的判断反过来，`npm test` 照样「断言 6 条，失败 0 条」；把 `general_build_fresh` 的旧构建分支改判通过，run16 立刻红。前者说明那七条没接线，后者说明测试本身有接线。两条命令都写在仓库 README 里，可以自己跑。

---

## 一份判断集，不是代码

| 仓库 | 是什么 | 在线 |
|---|---|---|
| [AIkefu](https://github.com/chickenboy-jyc/AIkefu) | 客服 AI 的边界设计：**什么时候不许它答** | [mmmclaw.com/kf](https://mmmclaw.com/kf) |

上面几个仓在解决「怎么让 Agent 把任务做完」；这一份反过来，解决「什么情况下不许它动手」。

九篇文档全部带实测数据，其中包括 **五个被自己数据否决的方案**——召回方案三次降级、给历史台账挂商品四条路全灭、品类覆盖预估 60–80% 实测 24.7%。

> 一个上线前被推翻的假设，比一个上线后被验证的成功值钱：前者说明你有一套能发现错误的方法。

`mmmclaw.com/kf` 是它的生产形态（无人时段值守）。问判断题它会直出，问开放式问题会转人工——**那是设计，不是失败**。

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

- `dsh-agent` 的 12 盏灯里，有 1 盏（跨文件数据流）永远灰——静态分析证不了跨文件的事，灰是诚实，不是遗漏。核心规则只能读单文件，跨文件 exports 认不出来，遇到就跳过。
- `ruanjianjiance` 只支持 JS/TS 系，不做类型检查（那该用 `tsc --checkJs`）。`no-guard` 是启发式，只作人工巡检清单，不计入结论。同一个形状下「删掉一个旧的、又新加一个同样的」它看不出来——它拦的是变多，不是换位置。
- `douya3.0` 的产品实现已公开（101 个主进程模块），但前端是**预编译产物**——改 UI 要另外的前端源码，不在库里；`python-runtime`（478 MB）与 `dsh-installer`（286 MB）也没进库，20+ 个 Python 技能要本机装 Python。判据只断言了十条里的三条，交付物大小门槛是 `> 0`（占位文件能洗白），都记在 `docs/known-gaps.md` 里没藏。
- `panyiqi-claw` 是抽取后的**最小内核**：证据链只到 `artifacts` + `acceptance`，`artifactCustody` / `runtimeEvidence` / `evidenceQuality` 未完整回迁。
- `AIkefu` 是**方法论文档，不含代码**；结论绑在特定品类和特定语料上，换场景要重新测。
- 通用基建（多租户、可观测性、部署、生态、企业管控）不是这些仓的强项。
- **没有标准 benchmark**，效果靠人工判断——这是短板。

---

## 联系

- 站点：https://panyiqi.com/
- 邮箱：panyiqi911@gmail.com
