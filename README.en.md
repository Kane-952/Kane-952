<div align="center">

# Kane

**Agent Systems · Retrieval · Multimodal UAV Detection**

Exploring infinite possibilities within the certainty of logic.

[简体中文](https://github.com/Kane-952) · [Projects](#-selected-work) · [Open Source](#-open-source) · [Activity](https://github.com/Kane-952?tab=overview#year-list-container)

</div>

---

## 🧠 Research Focus

| Agents & Retrieval | Multimodal UAV Detection |
| :--- | :--- |
| Hybrid retrieval, reranking and citation checks | Drone detection in visible and infrared imagery |
| Tracking changes of intent across turns | Temporal alignment of images, radar point clouds and audio |
| Edit previews, user approval and regression tests | Robustness across day, night and missing sensor inputs |

### 🛸 Multimodal UAV Detection · Ongoing Research

**When daylight fades or the image blurs, which sensors can still help us spot a drone?**

I start with visible and infrared imagery and study when radar point clouds and audio can complement vision. Comparing sensor observations from the same flight lets me ask which missed detections we can recover and when extra inputs introduce false alarms.

## ⚡ Selected Work

| Project | Question and approach |
| :--- | :--- |
| **[LUOJIA Agent Harness](https://github.com/Kane-952/LUOJIA-Agent-Harness)** | Two editions of a university policy list different phone numbers. Which one should I call? LUOJIA checks the department and policy version, then quotes the relevant clause by number. |
| **[JIDE](https://github.com/Kane-952/jide-planner)** · [Live demo](https://kane-952.github.io/jide-planner/) | Dinner is off. I still owe you a book. JIDE separates events from tasks in chats and screenshots so I can cancel dinner and keep the reminder. |
| **[Candidate RAG Assistant](https://github.com/Kane-952/candidate-rag-assistant-public)** | Does the résumé say the candidate led the project or contributed to it? The assistant retrieves the relevant passages and checks claims and citations before answering. |

## 🌐 Open Source

| Project | Contribution |
| :--- | :--- |
| **[Qwen-Agent](https://github.com/QwenLM/Qwen-Agent)** · [PR #1134](https://github.com/QwenLM/Qwen-Agent/pull/1134) | Submitted a parser change that reuses one Excel workbook across sheets. Workbook loads dropped **from 3 to 1** in the two-sheet regression test. |
| **[Pydantic AI](https://github.com/pydantic/pydantic-ai)** · [Proposal #16871](https://github.com/pydantic/pydantic-ai/pull/16871) | Proposed sending Pax request-limit notices to `stderr` in print mode so scripts can keep reading the answer from `stdout`. |

## 💭 Research Notes

- **Time matters in retrieval.** An outdated rule can match a question word for word. Check the department and effective date before choosing a clause.
- **Show the edit.** A preview like “18:30 → 19:00” saves someone from rereading a whole conversation.
- **Count what changed.** To test workbook reuse, count loads on a two-sheet file and verify the headers, sheet order and cell values.

## 🧭 Research Philosophy

I like to start with a sentence that can trip up a system. “Let’s skip dinner. You can give me the book next time.” I write down what should survive the change and turn that sentence into a test I can run again when I change the model, search pipeline or interface.

---

<div align="center">

**Stay curious. Stay free.**

</div>
