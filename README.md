# 潘一琪 / chickenboy-jyc

我在做一件事：**让不懂技术的人也能安全地使用 Agent。**

不是把模型变聪明，而是把「能不能动手、算不算完成」从提示词搬进确定性代码。
模型会换代；门槛不会自动下降。

---

## 半年探索，三个月落地

| 时间 | 在做什么 | 撞到了什么 |
|---|---|---|
| 2026.06–09 | 玩 prompt：单 prompt 分身 → 多 prompt 人格分区 | 越多 prompt 越聪明，也越漂、越幻觉。prompt 撑不起真任务 |
| 2026.09 | 开始把判断搬进代码，做豆芽 | 多 agent 网状协商，一个环节卡死全链路死 |
| 2026.10 | 加角色分工：干活 / 替补 / 监督 / 方向门 | 定位到根因：**意图门与交付门死锁**——两道门读的不是同一份事实，在用户看不见的地方互相否定 |
| 2026.10 | 旗舰 / Flash 报告制隔离 | 两个模型互相打架、互烧缓存 → 只交换结构化验收报告 |
| 2026.11 | 判据从 prompt 搬进确定性代码 | 抽出三个独立仓库，全部可跑、可测 |

> 三个月迭代到 **0.21.67**，67 个 patch，67,605 行，99 个模块，52 个技能。

---

## 三个代码仓库，一条线

| 仓库 | 是什么 | 状态 | 先看什么 |
|---|---|---|---|
| [agent-intent-gate](https://github.com/chickenboy-jyc/agent-intent-gate) | 从真实死锁抽出的意图 + 交付授权门 | 可运行 · 11/11 tests · 零依赖 | `node src/demo.mjs "把这份诊断报告存成 Word 文件"` |
| [panyiqi-claw](https://github.com/chickenboy-jyc/panyiqi-claw) | 基准冻结 + 三权责隔离的可运行内核 | 可运行 · 35/35 tests · 4/4 gates | `npm test && npm run gates` |
| [douya-claw](https://github.com/chickenboy-jyc/douya-claw) | 上一代完整 Electron Agent 源码快照 | **快照 · 不可一键运行** | [DESIGN.md](https://github.com/chickenboy-jyc/douya-claw/blob/main/DESIGN.md) |

**5 分钟**：跑 `agent-intent-gate` 的 demo，看那个「存成 Word 文件」死锁。
**10 分钟**：`panyiqi-claw` 的 `npm test && npm run gates` 全绿。
**想了解全貌**：翻 `douya-claw` 的 DESIGN.md。

⚠️ `douya-claw` 是源码快照，别现场 `npm install`。

---

## 一份判断集，不是代码

| 仓库 | 是什么 | 在线 |
|---|---|---|
| [AIkefu](https://github.com/chickenboy-jyc/AIkefu) | 客服 AI 的边界设计：**什么时候不许它答** | [mmmclaw.com/kf](https://mmmclaw.com/kf) |

上面三个仓在解决「怎么让 Agent 把任务做完」；这一份反过来，解决「什么情况下不许它动手」。

七篇文档，全部带实测数据，其中包括 **五个被自己数据否决的方案**——召回方案三次降级、给历史台账挂商品四条路全灭、品类覆盖预估 60–80% 实测 24.7%。

> 一个上线前被推翻的假设，比一个上线后被验证的成功值钱：前者说明你有一套能发现错误的方法。

`mmmclaw.com/kf` 是它的生产形态（无人时段值守）。问判断题它会直出，问开放式问题会转人工——**那是设计，不是失败**。

---

## 我在意的事

- **门槛，不是上限。** 模型变强只让本来会用的人更强；产品要让不会用的人也能完成第一个真实任务。
- **证据，不是自述。** "声明通过但没证据"不算通过；机器能判的先判。
- **能验收，才叫完成。** 没有 `confirmedBy` 就没有 baseline；没有 baseline，Do 不启动。
- **人保留最终判断权。** Pro 是参谋，不是老板。
- **不陪聊。** 聊天是入口，不是目的。

---

## 已知边界

- `panyiqi-claw` 是抽取后的**最小内核**：证据链只到 `artifacts` + `acceptance`，`artifactCustody` / `runtimeEvidence` / `evidenceQuality` 未完整回迁。
- `agent-intent-gate` 只做意图 / 交付授权，不含执行器、编排、证据链。
- `douya-claw` 是**代表性文件快照**，二进制、`python-runtime/`、部署脚本与业务数据已剥离。
- `AIkefu` 是**方法论文档，不含代码**；结论绑在特定品类和特定语料上，换场景要重新测。
- 通用基建（多租户、可观测性、部署、生态、企业管控）不是这三个代码仓的强项。
- 没有标准 benchmark，效果靠人工判断——这是短板。

---

## 联系

- 站点：https://panyiqi.com/
- 邮箱：panyiqi911@gmail.com
