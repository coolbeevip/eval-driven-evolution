# Eval-Driven Evolution

**评测驱动的软件演进** · An agent skill for testing whether a software change actually helps users.

让 AI 从一次真实失败中提出改进假设，设计可比较的实验，并说明哪些改动值得保留。每轮结束时，再看能否用更少的时间和成本发现下一次退步。

[技能定义](skills/eval-driven-evolution/SKILL.md) · [跨领域示例](skills/eval-driven-evolution/references/examples.md) · [决策记录模板](skills/eval-driven-evolution/references/examples.md#一轮结束时建议留下什么)

## 先看一个例子

> 自动对账的错误率下降了 60%，可以全量切换吗？

假设两个版本各处理了 10,000 笔订单。

| 观察项 | 原版本 | 候选版本 |
| --- | ---: | ---: |
| 自动完成 | 9,800 笔 | 8,000 笔 |
| 自动完成中的错账 | 49 笔 | 16 笔 |
| 自动完成中的错误率 | 0.50% | 0.20% |
| 转人工处理 | 200 笔 | 2,000 笔 |

自动完成的错误率确实下降了 60%，同时转人工的订单增加到原来的 10 倍。假如候选版本同时改了匹配规则和转人工门槛，仅凭这张表还无法判断哪项改动起作用。

**此时建议暂缓切换。** 用同一批已核对的订单，交叉测试新旧规则与门槛。在相同自动完成率下比较规则，再按全部订单衡量最终错账、处理成本和等待时间。以后每次报告错误率，同时展示自动完成率，减少重复误判。

## 安装

通过 [Skills CLI](https://github.com/vercel-labs/skills) 添加到支持 Agent Skills 的开发工具。

```sh
npx skills add coolbeevip/eval-driven-evolution --skill eval-driven-evolution
```

也可以直接在 Codex 中发送以下请求。

```text
$skill-installer 从 https://github.com/coolbeevip/eval-driven-evolution/tree/main/skills/eval-driven-evolution 安装这个技能。
```

## 在 Codex 中使用

**尚无数据，先设计验收。**

```text
$eval-driven-evolution 我正在设计一个导出功能。还没有用户数据，
请用真实任务定义第一版的验收标准，列出容易被忽略的失败案例。
```

**已有失败，先选方向。**

```text
$eval-driven-evolution 分析这次回归，找出最早能观察到的差异。
给我三个机制不同的方案，说明代价、风险和验证方法，等我选择后再改代码。
```

**方向已定，实施并验证。**

```text
$eval-driven-evolution 按已选方案优化 SDK 的内存开销。
保留现有 API 和调用语义，比较改动前后的资源消耗及兼容性，先不发布。
```

## 让下一轮研发也受益

一次迭代可以留下两类成果。

- **产品改进**。明确哪些用户任务变好、哪些退步、哪些仍缺证据，并记录如何复现和回退。
- **研发方法改进**。把新发现的反例变成候选回归检查。用后续独立案例验证能否更早发现问题，同时记录误判、漏检和额外成本。

技能沿用项目现有工具和约定。用户决定优化目标、取舍和授权范围。评测通过、切换默认版本和正式发布分别判断。

## 维护

核心流程放在 [SKILL.md](skills/eval-driven-evolution/SKILL.md)。提交改进时，建议附一个脱敏或虚构的任务，说明原流程在哪个判断上出错，以及如何验证新规则不会妨碍其他场景。产品专用的指标、路径和审批要求由使用方项目维护。
