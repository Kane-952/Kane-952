<div align="center">

# Kane

**Agent Systems · Retrieval · AI Products**

我做能把答案追溯到原文、把下一步交给人确认的 AI 工具。

[English](https://github.com/Kane-952/Kane-952/blob/main/README.en.md) · [Projects](#-selected-work) · [Open Source](#-open-source) · [Activity](https://github.com/Kane-952?tab=overview#year-list-container)

</div>

---

## 🧠 Research Focus

| Retrieval & Evidence | Agents & Interaction |
| :--- | :--- |
| 关键词与向量混合检索、重排序 | 多轮对话中的意图变化与状态更新 |
| 条款版本、适用范围与引用核验 | 操作预览、差异对比与用户确认 |
| 从用户反馈构建回归测试 | 任务终止条件与结果反馈 |

**我关心的问题**　当一条新消息推翻了之前的约定，AI 怎么判断哪些事要改，哪些事还得记着？

## ⚡ Selected Work

| Project | 我在解决什么问题 |
| :--- | :--- |
| **[LUOJIA Agent Harness](https://github.com/Kane-952/LUOJIA-Agent-Harness)** | 两版校规给出了不同的选课咨询电话，该拨哪个？系统按院系和生效版本选择条款，回答时附上条号和原文。 |
| **[记得 JIDE](https://github.com/Kane-952/jide-planner)** · [在线体验](https://kane-952.github.io/jide-planner/) | 聚餐取消了，书还得还。记得从聊天或截图中提取日程和待办，让用户分别确认哪些要取消、哪些要保留。 |
| **[Candidate RAG Assistant](https://github.com/Kane-952/candidate-rag-assistant-public)** | 简历里写着“参与”，回答里能写“主导”吗？系统先检索候选人资料，再逐项核对回答中的事实和引用。 |

## 🌐 Open Source

| Project | Contribution |
| :--- | :--- |
| **[Qwen-Agent](https://github.com/QwenLM/Qwen-Agent)** · [PR #1134](https://github.com/QwenLM/Qwen-Agent/pull/1134) | 提交 Excel 解析优化，多个工作表共用一次打开的工作簿。双表回归测试中，工作簿加载次数从 **3 次降至 1 次**。 |
| **[Pydantic AI](https://github.com/pydantic/pydantic-ai)** · [提案 #16871](https://github.com/pydantic/pydantic-ai/pull/16871) | 为 Pax 设计请求次数触顶时的提示方式。命令行模式将提示写入 `stderr`，方便下游程序继续从 `stdout` 读取答案。 |

## 💭 Research Notes

- **检索要看时间。** 旧版校规可能和问题逐字匹配。选出条款前，先确定提问者所在的院系和适用日期。
- **确认要看变化。** 把“18:30 → 19:00”摆在用户面前，改期时就不必重读整段聊天。
- **测试要能复现。** 复用工作簿省了几次读取？用一份双表文件计数，同时检查表头、顺序和单元格内容。

## 🧭 Research Philosophy

我喜欢从一句容易让系统犯错的话开始，比如“饭改天吧，书下次再拿”。先写下用户希望保留的结果，再把这句话做成测试。下一次换模型、调检索或改界面时，我会用同一个例子检验改动。

---

<div align="center">

**让人看得懂依据，也改得了结果。**

*Show the source. Keep the next step editable.*

</div>
