# 🌱 SeedMem

**How little code does it take to give an AI agent memory that actually works?**

SeedMem is a minimal reference implementation of agent memory in the design stage. The goal is to follow a correction from one session to the next, change the code, and test the result on your own task.

> **Memory begins where the conversation ends.**

## Just this once or from now on?

Imagine two agents that use the same invoice prefix, `A3`. Give them the same invoice and change just one phrase in the instruction.

| | Just this once | From now on |
| --- | --- | --- |
| Instruction | Use B7 **just this once**. | Use B7 **from now on**. |
| First invoice | `B7-001.pdf` | `B7-001.pdf` |
| New session | File this invoice. | File this invoice. |
| Expected next file | **`A3-002.pdf`** | **`B7-002.pdf`** |

Both agents get the first invoice right. The second invoice reveals whether they kept the right rule.

This is a proposed experiment. The implementation and results are still to come.

---

## 中文

**让 AI Agent 拥有真正有效的记忆，最少需要多少代码？**

SeedMem 是一份正在设计中的极简 Agent 记忆参考实现。我们希望你能看清一次纠正怎样改变下一次行动，再改一处代码，用自己的任务验证。

> **当对话结束，记忆才开始。**

### 「这次」和「以后」，你的 Agent 分得清吗？

假设发票的默认前缀是 `A3`。给两个 Agent 同一张发票，指令只改两个字。

| | 临时例外 | 长期变更 |
| --- | --- | --- |
| 本次指令 | **这次**用 B7 作为前缀 | **以后**用 B7 作为前缀 |
| 本次归档 | `B7-001.pdf` | `B7-001.pdf` |
| 开启新会话 | 归档这张发票 | 归档这张发票 |
| 下次归档的预期结果 | **`A3-002.pdf`** | **`B7-002.pdf`** |

第一张发票，两边都能做对。等到第二张，才能看出它们记住的规则有没有区别。

目前处于设计阶段。表格展示的是预期行为，实际结果待实现后验证。
