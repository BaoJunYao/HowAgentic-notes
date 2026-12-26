# Task01｜认识智能体

[学习目录](https://github.com/BaoJunYao/HowAgentic-notes#章节目录) · [旅行助手源码](https://github.com/BaoJunYao/HowAgentic-notes/blob/main/chapters/chapter01/travel_assistant/main.py) · [旅行偏好 A.md](https://github.com/BaoJunYao/HowAgentic-notes/blob/main/chapters/chapter01/travel_assistant/documents/A.md) · [行程约束 B.md](https://github.com/BaoJunYao/HowAgentic-notes/blob/main/chapters/chapter01/travel_assistant/documents/B.md)

同样是规划杭州两日游，教材示例在第 4 轮给出了行程，实验记录中的助手却在第 4 轮继续请求搜索，直到第 5 轮才作答。两次运行的区别，体现了智能体根据已有信息选择下一步行动的机制。

本文结合 Datawhale《从零开始设计智能体》第 1 章（第 9–24 页）和旅行助手的实验记录，分析模型如何获取任务约束、工具反馈如何影响后续决策，以及如何检验最终方案。

## 1. 从任务目标到行动循环

智能体（Agent）围绕目标感知环境，选择并执行行动，再根据观察到的结果调整下一步。把**感知、决策、行动和反馈**反复组织起来，就形成了行动循环（Agent Loop）。

<picture>
  <source media="(max-width: 680px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BaoJunYao/HowAgentic-notes/main/chapters/chapter01/notes/agent-loop-mobile-dark.png">
  <source media="(max-width: 680px)" srcset="https://raw.githubusercontent.com/BaoJunYao/HowAgentic-notes/main/chapters/chapter01/notes/agent-loop-mobile-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BaoJunYao/HowAgentic-notes/main/chapters/chapter01/notes/agent-loop-dark.png">
  <img src="https://raw.githubusercontent.com/BaoJunYao/HowAgentic-notes/main/chapters/chapter01/notes/agent-loop-light.png" width="100%" alt="智能体行动循环。程序组织上下文，模型选择行动，程序校验并执行工具，将结果或拒绝原因写入消息列表，供下一轮决策。模型给出回答后，再对照原始要求验收。">
</picture>

以杭州两日游为例，目标是生成包含路线、交通、预算和待确认事项的行程。旅行资料中的不同要求，决定了方案应如何取舍。

| 要求类型 | 示例 | 对规划的影响 |
| --- | --- | --- |
| 明确约束 | 每天步行不超过 8 公里，第 2 天 17:00 前回龙翔桥取行李 | 分别检查每天的步行总量，并从取行李的截止时间倒推最晚出发时间 |
| 出行偏好 | 喜欢历史文化、博物馆和自然风景，优先乘坐公交和地铁 | 在满足约束的候选路线中优先选择符合偏好的方案 |
| 预算目标 | 一人两日约 1500 元，不含往返杭州的大交通 | 汇总住宿、餐饮、市内交通和门票估算，注明估算范围 |
| 未知条件 | 出行日期未定，住宿尚未预订 | 暂以龙翔桥为规划起点，保留闭馆或无法预约时的备选安排 |

### 感知、规划与行动

旅行资料和外部网页构成了助手可以访问的部分环境。通过工具获取信息属于**感知**，一次调用返回的文件正文、搜索摘要或错误提示属于**观察结果**。例如，`read_document` 是可用的工具，指定 `{"name":"A.md"}` 并读取该文件是一次具体的行动，返回的正文包含每天的步行上限。

**规划**把总体目标拆成可以处理的子任务。了解出行偏好后，可以先筛选候选景点，再补查交通和开放条件。如果资料显示某个场馆在出行当天闭馆，后续行动可以改为查找替代场馆或调整游览顺序。

### 固定工作流与模型决策

若程序预先规定“读取文件 → 搜索一次 → 生成方案”，搜索次数和步骤顺序就由程序确定。即使每一步都调用模型，后续行动仍受预设流程约束。

旅行助手采用了另一种分工。系统提示要求先读取资料，程序限制可使用的工具和调用次数。模型则可以依据已有结果选择搜索词、补充资料或结束搜索。**在给定边界内，根据反馈调整行动**，体现了这个案例中的智能体自主性（Agentic）。

## 2. 模型、行动循环与运行系统

| 组成部分 | 职责 | 旅行助手中的实现 |
| --- | --- | --- |
| 大语言模型（LLM） | 根据当前输入选择行动或生成回答 | 提出读取、搜索请求，或整理行程 |
| 行动循环（Agent Loop） | 组织多轮模型调用、工具执行和结果反馈 | [`agent_loop()`](https://github.com/BaoJunYao/HowAgentic-notes/blob/main/chapters/chapter01/travel_assistant/main.py#L168-L181) 每轮调用一次模型，再逐个处理本轮的工具请求 |
| 智能体运行系统（Agent Harness） | 支撑行动循环，管理上下文、工具、执行限制和运行记录 | 组装模型请求，校验文件路径与参数，控制调用次数，保存消息和答案 |

一次工具调用需要模型和程序分别完成以下工作。

1. **声明工具。** 程序把 [`TOOLS`](https://github.com/BaoJunYao/HowAgentic-notes/blob/main/chapters/chapter01/travel_assistant/main.py#L56-L83) 随请求发送给模型，说明工具用途、参数名称和类型。此时文件正文仍在资料目录中。
2. **提出请求。** 模型通过 `tool_calls` 给出工具名、参数和调用编号。一条模型回复可以包含多个请求。
3. **校验并执行。** [`run_tool()`](https://github.com/BaoJunYao/HowAgentic-notes/blob/main/chapters/chapter01/travel_assistant/main.py#L141-L165) 核对工具名、参数和额度。读取文件时，[`read_document()`](https://github.com/BaoJunYao/HowAgentic-notes/blob/main/chapters/chapter01/travel_assistant/main.py#L24-L35) 还会检查目标路径是否位于允许访问的 `documents/` 目录内。
4. **返回观察结果。** 程序把工具输出写入 `role="tool"` 的消息，使用 `tool_call_id` 关联原请求。下一轮模型调用可以据此区分各份结果。

系统提示还规定，文件和网页仅作为参考资料。例如，网页中的“立即订票”属于网页内容，不构成用户授权。该助手只接入了文件读取和网页搜索工具，无法执行订票操作。

## 3. 从文件到上下文

首次调用模型时，`messages` 中只有系统规则和用户任务。[`call_model()`](https://github.com/BaoJunYao/HowAgentic-notes/blob/main/chapters/chapter01/travel_assistant/main.py#L106-L138) 通过独立的 `tools` 字段提供工具说明。此时模型知道要读取哪些文件，但还没有收到文件中的具体要求。

在五轮实验记录中，第一轮结束后，消息列表从 **2 条增加到 5 条**。

| 顺序 | 角色 | 消息内容 |
| --- | --- | --- |
| 1 | `system` | 先读资料再搜索，搜索最多 4 次 |
| 2 | `user` | 读取 A.md 和 B.md，规划杭州两日游 |
| 3 | `assistant` | 同一条回复中提出两个 `read_document` 请求 |
| 4 | `tool` | A.md 正文，含每天步行不超过 8 公里、优先使用公共交通等要求 |
| 5 | `tool` | B.md 正文，含约 1500 元的预算和第 2 天取行李的截止时间 |

**步行上限出现在第 4 条消息中，到第 2 次调用模型时才成为模型输入的一部分。** 如果工具只返回“读取成功”，模型就无法从这条反馈中获得具体的距离限制。

### 上下文、运行状态与记忆

- **上下文（Context）** 指模型在本次调用中实际接收到的信息，包括系统规则、任务、历史消息、工具结果和工具说明。
- **运行状态（State）** 还包括程序维护的变量。例如，`counts["searches"]` 记录已占用的搜索次数。模型可以看到程序返回的额度提示，无法直接读取这个变量。
- **记忆（Memory）** 使信息能够跨轮次或跨任务复用。该示例通过消息历史保留本次任务的信息。每次启动都会新建消息列表，程序没有自动载入上次运行的日志。

## 4. 教材示例与实验记录对照

下表以**一次模型调用为一轮**。教材示例和实验记录分别呈现了两条运行路径，具体检索对象、轮次和停止时机都可能随输入与模型输出而变化。

| 轮次 | 教材示例（4 轮） | 实验记录（5 轮） |
| --- | --- | --- |
| 1 | 请求读取 A.md 和 B.md，获得偏好与约束 | 同一条回复请求读取两份文件，程序分别返回正文 |
| 2 | 查询浙江省博物馆之江馆、西湖的参观及交通资料 | 查询杭州博物馆、西湖和灵隐寺，两次搜索各返回 3 条结果 |
| 3 | 补查龙翔桥站交通和中国茶叶博物馆双峰馆的参观信息 | 查询雷峰塔、河坊街和南宋御街，累计用完 4 次搜索额度 |
| 4 | 给出路线、交通、预算和待确认事项，循环结束 | 请求查询环湖公交和中国丝绸博物馆，程序拒绝这两次搜索并说明额度已用尽 |
| 5 | 已结束 | 根据已有资料生成行程，说明尚未查到的交通信息 |

### 模型调用、工具请求与联网搜索的计数

五轮实验共包含 **5 次模型调用、8 个工具请求和 4 次实际联网搜索**。其中，2 个请求用于读取文件，6 个请求用于搜索。程序先打印工具名称，再检查搜索额度，所以终端出现了 6 行 `search_web`，只有前 4 次请求发往 Tavily。

前四轮每轮增加 1 条模型回复和 2 条工具结果，第五轮只增加 1 条最终回答。加上初始的 2 条消息，消息总数依次为 **2 → 5 → 8 → 11 → 14 → 15**。

### 停止条件与异常处理

- **正常返回。** 模型回复通过结束状态检查，且没有提出新的工具请求时，循环返回回复正文。
- **返回限制信息。** 搜索额度用尽后，程序仍可将拒绝原因作为工具结果返回。第 4 轮的两条反馈由此进入第 5 轮的输入。
- **异常终止。** 按示例默认设置，收到第 9 个工具请求，或完成 6 轮模型调用仍未得到最终回答时，程序会抛出异常。模型接口请求超时也可能中断循环。

## 5. 行程的验收与证据范围

循环结束只说明程序到达了停止条件。检验行程时，需要把同一次运行的 `messages.json` 和 `answer.md` 与原始要求对照。前者用于确认模型收到了哪些信息，后者用于检验方案是否落实了这些要求。

| 原始要求 | 五轮实验的输出 | 验收结论 |
| --- | --- | --- |
| 第 2 天 17:00 前回龙翔桥取行李 | 计划 16:00 前返回 | 计划预留 1 小时，仍需核对末站至龙翔桥的交通和换乘时间 |
| 总预算约 1500 元 | 两天合计估算 605～895 元 | 按所列分项估算在预算内，实际住宿和门票价格待确认 |
| 每天步行不超过 8 公里 | 行程概览写为“日均步行 ≤ 8 公里” | 缺少逐日步行总量，无法据此判定达标 |

**“每天”与“日均”对应不同的验收条件。** 设两天的步行距离分别为 `d₁` 和 `d₂`，单位为公里。原要求是 `max(d₁, d₂) ≤ 8`。若两天分别步行 10 公里和 6 公里，平均值为 8 公里，第一天仍超出限制。核算时应按天累加景点内部步行、站点接驳和换乘等路段。

搜索结果同样需要核对适用范围。实验行程引用的 2024 年春节通告只能说明特定时段的安排。出行日期尚未确定时，常规开放时间可用于初步规划，具体日期的开放和预约情况仍需另行核实。

### 从信息获取到环境变更

上述循环也适用于整理下载目录。助手先查看文件列表，再根据类别请求移动文件。若目标位置存在同名文件，程序可以按禁止覆盖的规则拒绝操作，并将冲突原因交回助手。

读取文件主要改变助手掌握的信息，移动文件还会改变目录状态。如果移动请求超时，可能出现操作已经完成、回执尚未送达的情况。此时应先核对源目录和目标目录的实际状态，再决定是否重试。

## 实验附录

<details>
<summary>运行环境与复现方法</summary>

旅行助手需要 Python、支持工具调用的模型服务和 Tavily 搜索服务。五轮实验使用 Python 3.13，通过 AMD Token Factory 调用模型。其他支持相应接口的模型也可用于复现，搜索词、轮次和输出可能有所不同。

教材示例目录为 `code/chapter01/`，本仓库对应目录为 `chapters/chapter01/`。在章节目录的 `.env` 中配置以下变量，密钥应保存在版本控制范围之外。

| 变量 | 用途 |
| --- | --- |
| `BOOK_BASE_URL` | 模型接口根地址，程序会追加 `/chat/completions` |
| `BOOK_MODEL` | 模型标识 |
| `BOOK_API_KEY` | 模型服务密钥 |
| `TAVILY_API_KEY` | 搜索服务密钥 |

在已激活的 Python 虚拟环境中，进入章节目录后执行以下命令。

```shell
python -m pip install -r requirements.txt
python -X utf8 travel_assistant/main.py
```

每次运行会在 `travel_assistant/runs/` 下创建带时间戳的目录。正常返回后，程序将行程保存为 `answer.md`。进入循环后即使发生异常，程序也会在 `finally` 中尝试把已有消息保存为 `messages.json`。

</details>

<details>
<summary>调试记录与处理依据</summary>

| 现象 | 定位与处理 |
| --- | --- |
| 第二次模型请求超时 | 已保存的消息包含两份文件正文，异常发生在等待模型响应时。仅凭超时信息无法确定网络或服务端的具体原因。 |
| 模型接口返回 HTTP 400 | 错误信息指出 `reasoning_content` 期望字符串，却收到了 `null`。程序在发送用的消息副本中将该空值转换为空字符串，保留原始消息。 |
| 生成行程但未读取偏好 | 一次调试中，模型连续四次请求未登记的 `read_file`。任务提示明确了 `read_document` 和参数 `name` 后，后续运行中两次读取均返回 `ok: true`。 |

</details>

## 来源与许可

教材与配套代码来自 Datawhale [《从零开始设计智能体》第 1 章](https://github.com/datawhalechina/how-agentic/tree/main/code/chapter01)。旅行助手沿用 [CC BY-NC-SA 4.0](https://github.com/BaoJunYao/HowAgentic-notes/blob/main/chapters/LICENSE)，改动包括模型请求的空值处理、HTTP 错误提示和文件读取指令。
