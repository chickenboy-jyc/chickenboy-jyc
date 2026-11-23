# 潘一琪 / chickenboy-jyc

我在做一件事：**让不懂技术的人也能安全地使用 Agent。**

不是把模型变聪明，而是把「能不能动手、算不算完成」从提示词搬进确定性代码。
模型会换代；门槛不会自动下降。

## 三个仓库，一条线

| 仓库 | 是什么 | 状态 | 先看什么 |
|---|---|---|---|
| [panyiqi-claw](https://github.com/chickenboy-jyc/panyiqi-claw) | 三负重轮 + 门禁链的可运行内核 | 可运行 · 35 tests / 4 gates | `npm test && npm run demo && npm run gates` |
| [agent-intent-gate](https://github.com/chickenboy-jyc/agent-intent-gate) | 从真实死锁里抽出的意图 + 交付门 | 可运行 · 11/11 tests | `node src/demo.mjs "把这份诊断报告存成 Word 文件"` |
| [douya-claw](https://github.com/chickenboy-jyc/douya-claw) | 上一代完整 Electron Agent 的源码快照（0.21.34，522 文件） | **快照 · 不可一键运行** | [DESIGN.md](https://github.com/chickenboy-jyc/douya-claw/blob/main/DESIGN.md) / [AGENTS.md](https://github.com/chickenboy-jyc/douya-claw/blob/main/AGENTS.md) |

**建议路径：**

1. **5 分钟**看 `agent-intent-gate`：跑 demo，听那个「把诊断报告存成 Word 文件」的真实死锁。  
   这是“会定位问题”的证据。
2. **10 分钟**看 `panyiqi-claw`：`npm test && npm run demo && npm run gates` 全绿。  
   这是“能把坑变成判据”的证据。
3. **翻** `douya-claw` 的 `DESIGN.md` / `AGENTS.md`：522 文件、几十个技能、门禁纪律。  
   这是“做过真系统”的证据。  
   ⚠️ 这是源码快照，不可一键运行——别现场 `npm install` 演社会性死亡。

## 三仓关系

阅读链是一条线：

```text
agent-intent-gate   最小判据：意图 / 交付授权
      ↓
panyiqi-claw        可运行内核：三负重轮 + 门禁链
      ↓
douya-claw          产品快照：完整系统、证据链、200+ smoke 门禁
```

血缘上要更准确一点：

```text
douya-claw（0.21.34 快照）
  ├─ agent-intent-gate   兄弟：从 intentGate.js 抽出的最小判据
  └─ 潘一琪 CLAW（私有）
        └─ panyiqi-claw  从私有版抽出的可运行内核
```

`agent-intent-gate` 和 `panyiqi-claw` 是**兄弟**，不是父子；
`panyiqi-claw` 也不是从公开的 `douya-claw` 直接抠出来的，中间隔了一代私有改造。

## 我在意的事

- **门槛，不是上限。** 模型变强只让本来会用的人更强；产品要让不会用的人也能完成第一个真实任务。
- **证据，不是自述。** “声明通过但没证据”不算通过；机器能判的先判。
- **能验收，才叫完成。** 没有 `confirmedBy` 就没有 baseline；没有 baseline，Do 不启动。
- **人保留最终判断权。** Pro 是参谋，不是老板；它可以建议做什么，但不能替用户拍板，也不能自己跑去执行。
- **不陪聊。** 聊天是入口，不是目的；目标是把工作接过去，让人有时间去生活。

## 已知边界

- `panyiqi-claw` 是抽取后的**最小内核**：证据链只到 `artifacts` + `acceptance`，
  `artifactCustody` / `runtimeEvidence` / `evidenceQuality` 未完整回迁。
- `agent-intent-gate` 只做意图 / 交付授权，不含执行器、三负重轮编排、证据链。
- `douya-claw` 是**源码快照**，不是发行版：二进制、`python-runtime/`、部署脚本与数据已剥离。
- 通用基建（多租户、可观测性、部署、生态、企业管控）不是这三个仓库的强项，别拿它们当平台产品评估。

## 联系

- 站点：<https://panyiqi.com/>
- 邮箱：<panyiqi911@gmail.com>
