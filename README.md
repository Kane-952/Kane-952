<div align="center">

# Kane

**Agent Systems · Retrieval · Multimodal UAV Detection**

在确定的逻辑里，寻找无限的可能。

[English](https://github.com/Kane-952/Kane-952/blob/main/README.en.md) · [Projects](#-selected-work) · [Open Source](#-open-source) · [Activity](https://github.com/Kane-952?tab=overview#year-list-container)

</div>

---

## 🧠 Research Focus

| Agents & Retrieval | Multimodal UAV Detection |
| :--- | :--- |
| 混合检索、重排序与引用核验 | 可见光与红外图像中的无人机检测 |
| 多轮对话中的意图变化与状态更新 | 图像、雷达点云与音频的时间对齐 |
| 操作预览、用户确认与回归测试 | 昼夜变化与模态缺失条件下的鲁棒性评估 |

### 🛸 多模态无人机检测 · 在研

**天色变暗、画面模糊时，哪些传感器还能帮助发现无人机？**

我以可见光和红外图像为起点，研究雷达点云与声音能在什么条件下补充视觉信息。通过对比同一段飞行中不同传感器的观测，我关注两类变化：哪些漏检能被找回，哪些场景会引入新的误报。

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

**保持好奇，忠于自由。**

*Stay curious. Stay free.*

</div>
