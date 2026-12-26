# Task01 学习笔记｜认识智能体

本文以 Datawhale《从零开始设计智能体》第一章的旅行助手为例，分析智能体如何获取信息、选择行动，并根据执行结果调整下一步。教材源码固定到 How-Agentic 的 `V1.0.0` 版本。[章节说明](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/README.md) · [旅行助手运行指南](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/README.md) · [教材源码](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py) · [实验源码](https://github.com/BaoJunYao/HowAgentic-notes/blob/9a962cb223163f86e8b4ae06b394cf186d92125e/chapters/chapter01/travel_assistant/main.py)

“每天步行不超过 8 公里”最初只出现在旅行偏好文件中。程序读取文件后，这条约束进入下一轮模型输入。最终行程却把“每天”写成了“日均”。沿着这条约束，可以分别检查资料读取、上下文传递和方案验收三个环节。

> **示例范围**　[运行复盘](#杭州两日游运行复盘)区分教材图 1-3 的四轮示例和一次五轮实验。后者使用调整过任务提示及接口处理逻辑的程序。两次运行的搜索对象和轮数不同，仅凭这两条记录无法判定差异由哪一项改动引起。

| 阅读路线 | 章节 |
| --- | --- |
| 项目概览 | [旅行助手的任务](#旅行助手的任务) · [智能体的基本特征](#智能体的基本特征) · [项目架构](#项目架构) · [目录结构](#目录结构) |
| 从启动到执行 | [程序入口](#程序入口) · [运行框架](#运行框架) · [行动循环](#行动循环) · [工具调用与执行](#工具调用与执行) · [模型通信](#模型通信) |
| 运行复盘 | [上下文与反馈](#上下文与反馈) · [杭州两日游运行复盘](#杭州两日游运行复盘) · [输出与日志](#输出与日志) · [行程核验](#行程核验) |
| 继续学习 | [源码索引](#源码索引) · [复习自测](#复习自测) · [后续实验](#后续实验) · [资料来源](#资料来源) |

## 旅行助手的任务

旅行助手（Travel Assistant）根据两份输入资料规划杭州两日游。预期产物为包含路线、交通建议、预算估算、待确认事项和来源链接的行程答复。

| 输入资料 | 主要内容 | 对规划的影响 |
| --- | --- | --- |
| [A.md](https://github.com/BaoJunYao/HowAgentic-notes/blob/9a962cb223163f86e8b4ae06b394cf186d92125e/chapters/chapter01/travel_assistant/documents/A.md) 旅行偏好 | 喜欢历史文化、博物馆和自然风景，每天安排 2 至 3 个主要地点，优先使用公共交通 | 筛选候选地点，控制游览节奏 |
| A.md 步行限制 | 每天步行不超过 8 公里 | 分别核算两天的步行总量 |
| [B.md](https://github.com/BaoJunYao/HowAgentic-notes/blob/9a962cb223163f86e8b4ae06b394cf186d92125e/chapters/chapter01/travel_assistant/documents/B.md) 时间与地点 | 以龙翔桥附近为起点，第 2 天 17:00 前返回取行李 | 从截止时间倒推最后一个景点的最晚离开时间 |
| B.md 预算与日期 | 一人两日约 1500 元，不含往返杭州的大交通，出行日期未定 | 按项目估算费用，保留开放、预约和天气等待确认事项 |

**偏好和约束的作用不同。** 喜欢博物馆可以影响候选景点的排序。若增加一个展馆会导致返程超时，就需要缩短游览时间、调整顺序或取消该地点。

本章模型通过读取和搜索获取信息，最终回复由程序保存到 `answer.md`。文件写入由 `main()` 完成，模型可用的工具中没有保存行程或回读行程的函数。

## 智能体的基本特征

智能体（Agent）围绕目标感知环境、做出决策并采取行动。行动产生的结果可以改变下一次决策。以同一条步行限制为例，各环节的作用如下。

| 环节 | 在旅行助手中的表现 |
| --- | --- |
| 感知（Perception） | 通过文件读取工具获取旅客偏好，通过搜索工具获取候选景点资料 |
| 观察结果（Observation） | 读取 A.md 后获得“每天步行不超过 8 公里”这条具体信息 |
| 规划（Planning） | 将任务拆分为筛选地点、安排交通、估算费用和核对约束等子任务 |
| 决策（Decision） | 根据当前资料判断需要补查哪些信息，或决定生成行程 |
| 行动（Action） | 发起一次有明确参数的操作，例如查询候选地点之间的公共交通 |
| 反馈（Feedback） | 程序把搜索摘要或失败原因写入消息列表，供下一轮决策使用 |

### 固定工作流与自主决策

假设第一批资料显示某个场馆在出行当天闭馆。若程序预先规定“读取资料 → 搜索一次 → 生成方案”，模型只能在已有资料中调整行程，除非程序另行设置补查分支。

采用行动循环时，模型可以根据闭馆信息选择查询附近的替代场馆、调换两天的游览顺序或说明缺少哪些信息。运行程序仍然限制可用工具、允许访问的文件和搜索次数。

这种**在既定边界内依据反馈调整行动**的能力，体现了智能体的自主性（Agentic）。判断流程中哪些决策交给了模型，可以观察搜索词、下一步操作和停止时机分别由谁确定。

## 项目架构

第一章将模型通信、工具执行和行动循环集中在 [`main.py`](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py) 中。`main()` 准备初始消息和运行状态，`agent_loop()` 组织多轮调用，`run_tool()` 负责分发工具请求。

<picture>
  <source media="(max-width: 680px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BaoJunYao/HowAgentic-notes/main/chapters/chapter01/notes/agent-loop-mobile-dark.png">
  <source media="(max-width: 680px)" srcset="https://raw.githubusercontent.com/BaoJunYao/HowAgentic-notes/main/chapters/chapter01/notes/agent-loop-mobile-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BaoJunYao/HowAgentic-notes/main/chapters/chapter01/notes/agent-loop-dark.png">
  <img src="https://raw.githubusercontent.com/BaoJunYao/HowAgentic-notes/main/chapters/chapter01/notes/agent-loop-light.png" width="100%" alt="智能体行动循环。程序组织上下文，模型选择行动，程序校验并执行工具，将结果或拒绝原因写入消息列表，供下一轮决策。模型给出回答后，再对照原始要求验收。">
</picture>

| 组成部分 | 核心职责 | 示例中的实现 |
| --- | --- | --- |
| 大语言模型（LLM） | 结合当前输入提出行动请求或生成回复 | `call_model()` 向模型服务发送请求并取得回复 |
| 行动循环（Agent Loop） | 组织模型决策、工具执行和反馈 | `agent_loop()` 维护消息顺序，判断是否继续调用模型 |
| 运行框架（Agent Harness） | 提供上下文、工具、执行限制、异常处理和记录机制 | 由 `main()`、`call_model()`、`run_tool()` 和行动循环等共同实现 |

**行动循环是运行框架的一部分。** 图中的“核对要求”需要对照原始资料另行完成。本章程序没有自动计算每天的步行总量。

## 目录结构

教材章目录为 `code/chapter01/`，本仓库对应目录为 `chapters/chapter01/`。下图只列出与运行有关的文件，`.venv/` 和 `.env` 在环境准备阶段创建，`runs/` 由程序生成。

```text
chapter01/
├── .venv/                         Python 虚拟环境
├── .env                           模型与搜索服务配置
├── requirements.txt               依赖清单
└── travel_assistant/
    ├── main.py                    程序入口、模型调用、工具与循环
    ├── documents/
    │   ├── A.md                   旅行偏好
    │   └── B.md                   行程约束
    └── runs/
        └── <运行时间戳>/
            ├── messages.json      对话和工具交互记录
            └── answer.md          正常返回后保存的答复
```

## 程序入口

源码见 [`main()`](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py#L172-L199) · [`load_config()`](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py#L14-L21)

在章节目录中准备 Python 3.13 虚拟环境并激活，按[运行指南](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/README.md#安装与运行)配置模型服务和 Tavily 搜索服务。安装依赖并启动程序的命令如下。

```shell
python -m pip install -r requirements.txt
python -X utf8 travel_assistant/main.py
```

以脚本方式执行时，程序从以下入口进入 `main()`。

```python
if __name__ == "__main__":
    main()
```

### 1. 读取运行配置

`ROOT` 指向 `main.py` 所在的 `travel_assistant/` 目录。`load_config()` 从其上一级目录加载 `.env`，并检查以下四项配置。任意一项为空，程序都会在进入行动循环前停止。

| 环境变量 | 作用 |
| --- | --- |
| `BOOK_BASE_URL` | 模型服务的接口根地址，程序会追加 `/chat/completions` |
| `BOOK_MODEL` | 支持工具调用的模型标识 |
| `BOOK_API_KEY` | 模型服务密钥 |
| `TAVILY_API_KEY` | Tavily 搜索服务密钥 |

配置文件包含服务密钥，应保存在版本控制范围之外。程序读取的资料会进入模型请求，搜索词会发往搜索服务，示例资料宜使用虚构的出行信息。

### 2. 初始化消息和计数器

```python
config = load_config()
search_client = TavilyClient(api_key=config["TAVILY_API_KEY"])
messages = [
    {"role": "system", "content": SYSTEM},
    {"role": "user", "content": TASK},
]
counts = {"tools": 0, "searches": 0}
```

`messages` 保存本次任务的交互历史。`counts` 分别记录程序已受理的工具请求数和已占用的搜索次数。每次启动都会重新创建这两个对象。

### 3. 连接模型与工具

```python
def model(current_messages):
    return call_model(current_messages, config)

def tools(call):
    return run_tool(call, search_client, counts)
```

这两个内部函数保留了外层的配置、搜索客户端和计数器。传入行动循环后，`model` 只需接收消息列表，`tools` 只需接收一条工具请求。不同轮次的工具调用共享同一个 `counts`，因此额度按整次任务累计。

### 4. 启动循环并保存答复

```python
answer = agent_loop(messages, model, tools)
(output / "answer.md").write_text(answer, encoding="utf-8")
```

程序先在 `runs/` 下创建时间戳目录，再调用循环。正常返回后写入 `answer.md`。消息记录的保存时机见[输出与日志](#输出与日志)。

## 运行框架

源码见 [`SYSTEM` 与 `TASK`](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py#L85-L95) · [工具定义 `TOOLS`](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py#L56-L83)

第一章的运行框架可以从三个层面理解。

| 层面 | 内容 | 生效方式 |
| --- | --- | --- |
| 任务与规则 | `TASK` 指定要读取的文件和预期产物，`SYSTEM` 规定搜索范围、资料使用和回答要求 | 进入模型输入，引导模型选择行动 |
| 工具定义 | `TOOLS` 列出 `read_document` 和 `search_web` 的用途与参数格式 | 随模型请求发送，提供可用工具的说明 |
| 执行约束 | 检查工具名、参数字段、文件路径和调用次数 | Python 在执行前检查条件，拒绝不符合要求的操作 |

例如，“先读资料再搜索”由提示词引导。`run_tool()` 检查搜索参数和次数时，没有检查两份文件是否已成功读取。因此即使资料读取失败，程序仍可能继续搜索并生成通用行程。

搜索次数上限则同时出现在系统提示和执行代码中。即使模型继续提出搜索请求，程序也会在额度用尽后拒绝调用搜索服务。

## 行动循环

源码见 [`agent_loop()`](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py#L156-L169)

一次模型调用记为一轮。外层循环控制模型调用轮数，内层循环逐个处理当前回复中的工具请求。

```python
def agent_loop(messages, model, run_tool, max_calls=6):
    for _ in range(max_calls):
        reply = model(messages)
        messages.append(reply)
        calls = reply.get("tool_calls") or []
        if not calls:
            return reply.get("content") or ""
        for call in calls:
            result = run_tool(call)
            # 工具结果通过调用 ID 对应到模型提出的请求。
            messages.append({
                "role": "tool", "tool_call_id": call["id"], "content": result,
            })
    raise RuntimeError("已达到模型调用上限")
```

### 单轮调用的处理步骤

#### 1. 提交上下文并保存回复

```python
reply = model(messages)
messages.append(reply)
```

`messages` 是按时间排列的消息列表，`reply` 是本轮返回的一条模型消息。即使模型同时提出两个工具请求，`messages.append(reply)` 也只增加一条 `assistant` 消息。两个请求都保存在这条消息的 `tool_calls` 列表中。

#### 2. 检查是否需要行动

```python
calls = reply.get("tool_calls") or []
if not calls:
    return reply.get("content") or ""
```

当 `tool_calls` 不存在、值为空或列表长度为零时，循环返回回复正文。若模型同时给出“先读取两份资料”这类说明文字和工具请求，程序会继续执行请求。

#### 3. 逐条执行工具请求

```python
for call in calls:
    result = run_tool(call)
```

这里的 `run_tool` 是 `agent_loop()` 的形参。`main()` 调用 `agent_loop(messages, model, tools)` 时，把内部函数 `tools` 传给了这个形参。以读取 A.md 为例，调用顺序可以简写为以下形式。

```text
agent_loop() 内的 run_tool(call)
    → main() 内定义的 tools(call)
    → 模块中的 run_tool(call, search_client, counts)
    → read_document("A.md")
```

两个读取请求可以出现在同一条模型回复中。此处的 Python 循环按照列表顺序逐一处理。

#### 4. 将结果加入消息列表

```python
messages.append({
    "role": "tool",
    "tool_call_id": call["id"],
    "content": result,
})
```

一条请求对应一条工具结果。当前轮次的请求全部处理完毕后，程序才会把扩充后的消息列表交给下一轮模型。若此时已用完模型调用轮数，程序就会抛出异常，本轮工具结果只能留在消息记录中。

## 工具调用与执行

源码见 [`run_tool()`](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py#L129-L153)

工具调用（Tool Calling）连接模型选择和程序执行。工具定义告诉模型可使用哪些函数，模型返回带参数的请求，程序负责解析、校验、执行并返回结果。

### 1. 从工具请求到函数参数

以下是第一轮读取 A.md 的简化示例。调用编号用 `call_read_a` 代替，便于与后面的结果对照。

```json
{
  "id": "call_read_a",
  "type": "function",
  "function": {
    "name": "read_document",
    "arguments": "{\"name\":\"A.md\"}"
  }
}
```

`function.name` 表示工具名 `read_document`。`arguments` 中的 `name` 是读取工具的参数，值为文件名 `A.md`。`arguments` 在消息中是经过 JSON 编码的字符串。

```python
function = call["function"]
name = function["name"]
args = json.loads(function["arguments"])
```

解析后，`name` 的值为 `"read_document"`，`args` 的值为 `{"name": "A.md"}`。执行器检查参数字段，随后调用 `read_document(args["name"])`。

### 2. `read_document` 读取旅行资料

源码见 [`read_document()`](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py#L24-L35)

```python
relative = Path(name)
base = (ROOT / "documents").resolve()
path = (base / relative).resolve()
```

函数以 `documents/` 为基准解析文件路径，拒绝绝对路径、带驱动器的路径、越过资料目录的路径以及不存在的文件。校验通过后，以 UTF-8 读取正文并返回文件名和内容。

程序将读取结果序列化，行动循环再把它写入以下形式的消息。示例中的正文只保留步行约束。

```json
{
  "role": "tool",
  "tool_call_id": "call_read_a",
  "content": "{\"ok\":true,\"name\":\"A.md\",\"text\":\"…每天步行不超过 8 公里，长距离移动优先使用公共交通。…\"}"
}
```

工具结果中的 `tool_call_id` 与请求的 `id` 相同。即使两份文件都通过 `read_document` 读取，也可以使用不同编号把每条结果关联到相应的请求。

### 3. `search_web` 检索网页

源码见 [`search_web()`](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py#L38-L53)

```python
response = client.search(
    query=query,
    search_depth="basic",
    max_results=3,
    include_answer=False,
    include_raw_content=False,
    timeout=30,
)
```

查询字符串去除首尾空白后的长度须为 1 至 200 个字符。每次检索最多请求 3 条结果，每条保留网页标题、链接和摘要。代码通过 `item["content"][:1500]` 将单条摘要截取到最多 1500 个字符。

一次查询返回 3 条结果，仍只占用 1 次搜索额度。摘要的字符上限也无法直接换算成整轮模型输入的 Token 数，输入还包含历史消息、工具定义和其他字段。

## 模型通信

源码见 [`call_model()`](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py#L104-L126)

模型通信函数把对话历史与工具定义组装成请求体，发送至配置地址下的 `/chat/completions`。教材版本的请求体如下。

```python
payload = {
    "model": config["BOOK_MODEL"],
    "messages": messages,
    "tools": TOOLS,
    "tool_choice": "auto",
    "stream": False,
}
```

| 字段 | 含义 |
| --- | --- |
| `model` | 本次请求使用的模型标识 |
| `messages` | 已经发生的对话、工具请求和工具反馈 |
| `tools` | 本轮模型可参考的工具定义 |
| `tool_choice` | 本例设为 `auto`，由模型选择是否提出工具请求 |
| `stream` | 本例设为 `False`，程序读取完整响应 |

程序先检查返回的 `finish_reason`，只接受 `stop` 和 `tool_calls`。随后，`agent_loop()` 根据回复中的 `tool_calls` 判断是否继续。前一步检查接口返回状态，后一步决定循环走向。

第一章每轮都发送同一份 `TOOLS`。即使搜索额度已经用尽，模型仍然可以看到 `search_web` 的说明。执行时能否通过检查，取决于程序维护的计数器。

## 上下文与反馈

下面以五轮实验中的前两次模型调用为例。图中合并展示两次读取操作。程序为每个文件分别追加一条结果。

```mermaid
sequenceDiagram
    participant P as 运行程序
    participant M as 模型服务
    participant T as 读取工具
    P->>M: 第 1 轮 · 2 条消息和工具定义
    M-->>P: 1 条回复，包含 2 个读取请求
    P->>T: 依次读取 A.md 和 B.md
    T-->>P: 分别返回偏好和约束
    P->>P: 追加 2 条工具结果
    P->>M: 第 2 轮 · 5 条消息和工具定义
    M-->>P: 提出景点搜索请求
```

### 第一轮结束时的消息列表

| 顺序 | 消息角色 | 主要内容 |
| --- | --- | --- |
| 1 | `system` | 先读取资料，最多搜索 4 次，区分资料、估算和待确认事项 |
| 2 | `user` | 指定 A.md 和 B.md，要求规划杭州两日游 |
| 3 | `assistant` | 同一条模型回复中提出两个读取请求 |
| 4 | `tool` | A.md 的正文，包含每天步行不超过 8 公里的限制 |
| 5 | `tool` | B.md 的正文，包含约 1500 元预算和取行李的截止时间 |

**第 4 条消息记录了步行限制，第 2 轮模型调用才第一次收到这条信息。** 如果工具只返回“读取成功”，模型可以知道读取操作完成，却无法从这条反馈中得知步行上限。

### 上下文、运行状态与记忆

| 概念 | 示例 | 作用范围 |
| --- | --- | --- |
| 上下文（Context） | 第 2 轮的 5 条消息和工具定义 | 本次模型调用可以使用的信息 |
| 运行状态（State） | `counts["searches"]` 记录的搜索计数 | 由程序在本次运行中维护，模型不能直接读取该变量 |
| 记忆（Memory） | 消息历史中保留的偏好与工具结果 | 支持本次任务内的多轮复用。跨任务复用还需保存、检索和重新提供信息 |

重新启动程序时，`main()` 会重新建立两条初始消息。上一次的 `messages.json` 即使仍保存在磁盘上，也不会自动进入新任务的输入。

## 杭州两日游运行复盘

### 教材版本与实验条件

[教材版本](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py)与[实验版本](https://github.com/BaoJunYao/HowAgentic-notes/blob/9a962cb223163f86e8b4ae06b394cf186d92125e/chapters/chapter01/travel_assistant/main.py)使用相同的行动循环和工具数量限制。五轮实验采用 Python 3.13，通过 AMD Token Factory 调用模型，通过 Tavily 搜索网页。

| 对照项 | 教材 V1.0.0 | 五轮实验使用的程序 |
| --- | --- | --- |
| 读取指令 | 指定 A.md、B.md 和规划目标 | 额外写明 `read_document` 及参数 `name` |
| 请求消息 | 将消息列表放入请求体 | 发送前将已有的 `reasoning_content: null` 转为空字符串，保留原始消息 |
| HTTP 错误处理 | 报告状态码并提示检查配置和额度 | 读取最多 2048 字节的错误响应，辅助定位具体字段 |
| 调用限制 | 模型 6 轮，工具 8 次，搜索 4 次 | 三项上限相同 |

下表对照两次运行中实际出现的操作。模型调用轮数包含返回最终答复的那一轮。

| 轮次 | 教材图 1-3 | 五轮实验 |
| --- | --- | --- |
| 第 1 轮 | 读取 A.md 和 B.md，获取旅行偏好和行程约束 | 请求读取两份文件，程序分别返回正文 |
| 第 2 轮 | 查询浙江省博物馆之江馆和西湖的参观、交通资料 | 查询杭州博物馆、西湖和灵隐寺，两次搜索各返回 3 条结果 |
| 第 3 轮 | 补查龙翔桥站交通和中国茶叶博物馆双峰馆的参观信息 | 查询雷峰塔、河坊街和南宋御街，累计用完 4 次搜索额度 |
| 第 4 轮 | 生成行程、交通和预算建议，列出待确认事项 | 请求查询环湖公交和中国丝绸博物馆，程序分别返回额度用尽的提示 |
| 第 5 轮 | 已结束 | 使用已有资料生成行程，说明尚未查到的交通信息 |

### 三种调用预算

| 计数对象 | 上限 | 实验记录 | 检查位置 |
| --- | ---: | ---: | --- |
| 模型调用轮数 | 6 | 5 | `agent_loop()` 的外层循环 |
| 工具请求总数 | 8 | 8 | `run_tool()` 入口，早于参数解析 |
| 搜索额度 | 4 | 4 | `run_tool()` 的搜索分支，在调用 `search_web()` 前计数 |

实验共出现 **2 次读取请求和 6 次搜索请求**。终端在检查搜索额度前打印工具名，因此出现了 6 行 `search_web`。前 4 次搜索获得结果，最后 2 次在程序中被拦截，仍计入工具请求总数。

若后续查询校验失败或服务请求发生异常，该次额度也已占用。因此，分析其他运行时还需检查每条工具结果的 `ok`、`error` 和 `results`，才能判断实际取得了哪些资料。

### 各轮消息数

| 模型轮次 | 输入消息数 | 工具请求数 | 新增工具结果数 | 轮末消息数 |
| --- | ---: | ---: | ---: | ---: |
| 第 1 轮 | 2 | 2 | 2 | 5 |
| 第 2 轮 | 5 | 2 | 2 | 8 |
| 第 3 轮 | 8 | 2 | 2 | 11 |
| 第 4 轮 | 11 | 2 | 2 | 14 |
| 第 5 轮 | 14 | 0 | 0 | 15 |

每轮增加一条模型回复，再按返回的工具结果数增加消息。完整记录包含 **2 条初始消息、5 条模型回复和 8 条工具结果，共 15 条消息**。独立传递的工具定义不计入消息条数。

第 4 轮结束时，工具请求额度也已用完。第 5 轮仍然可以调用模型，因为模型调用还有剩余额度。该轮直接生成了正文。若模型继续请求工具，第 9 个请求就会触发工具总次数上限。

## 输出与日志

源码见 [`main()` 的输出逻辑](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py#L184-L195)

初始化成功后，程序会在 `travel_assistant/runs/` 下为本次运行创建独立目录。复盘时应选取同一目录中的文件。

| 文件 | 生成时机 | 可核对的内容 |
| --- | --- | --- |
| `messages.json` | 在 `finally` 中尝试写入，循环中途报错时也可能保留 | 已追加的模型回复、工具请求及对应结果 |
| `answer.md` | `agent_loop()` 正常返回后写入 | 最终行程、预算、引用和待确认事项 |

`messages.json` 是交互历史，未单独保存每次发送的完整请求体。实验版本在发送前处理了个别字段，因此磁盘中的原始消息和实际发送的消息可能存在差异。

### 异常定位与处理

以下记录来自不同调试过程，不能与五轮实验合并计数。

| 现象 | 可观察到的证据 | 处理与判断 |
| --- | --- | --- |
| 第二次调用模型超时 | 两条读取结果均有正文，程序在等待模型响应时中断 | 可确认两份资料已读出。仅凭超时异常无法确定网络或服务端的具体原因 |
| 模型接口返回 HTTP 400 | 错误路径指向 `messages[2].reasoning_content`，接口期望字符串，收到 `null` | [实验代码](https://github.com/BaoJunYao/HowAgentic-notes/blob/9a962cb223163f86e8b4ae06b394cf186d92125e/chapters/chapter01/travel_assistant/main.py#L106-L119) 在用于发送的副本中转换该空值，保留原始记录 |
| 行程内容完整却未使用旅行偏好 | 模型四次请求未登记的 `read_file`，工具结果表明读取失败 | [调整任务提示](https://github.com/BaoJunYao/HowAgentic-notes/blob/9a962cb223163f86e8b4ae06b394cf186d92125e/chapters/chapter01/travel_assistant/main.py#L85-L89) 后，后续运行的两条读取结果均返回 `ok: true` 并包含正文 |

**可以反馈的失败和中断循环的异常有不同的后果。** 搜索额度耗尽时，程序仍会生成一条 `tool` 消息。模型接口超时时，程序未收到本轮回复，无法通过这次循环把异常交回模型处理。

## 行程核验

正常结束表示模型给出了无需继续请求工具的答复。判断方案能否使用，还需逐项比较原始资料、搜索证据和最终行程。

| 核验对象 | 五轮实验的输出 | 核验结论 |
| --- | --- | --- |
| 取行李时间 | 第 2 天计划 16:00 前回到龙翔桥 | 比 17:00 的截止时间提前 1 小时，尚需核对末站到龙翔桥的交通与换乘时间 |
| 旅行预算 | 住宿 250～400 元、餐饮 200～300 元、门票 115～135 元、交通 40～60 元 | 分项合计为 605～895 元，符合约 1500 元的预算目标。实际价格仍需确认 |
| 每日步行距离 | 行程概览写成“日均步行 ≤ 8 公里” | 未给出逐日步行总量，无法据此判定两天都满足上限 |
| 开放与预约 | 引用了 2024 年春节期间的活动通告 | 该资料只适用于相应时段。出行日期未定，无法确认届时的开放与预约情况 |

### 每日上限与平均值

设两天的步行距离分别为 `d₁` 和 `d₂`，单位为公里。下表使用假设数据说明两种条件的差别。

| 第 1 天 | 第 2 天 | 日均不超过 8 公里 | 每天不超过 8 公里 |
| ---: | ---: | --- | --- |
| 8 | 8 | 满足 | 满足 |
| 10 | 6 | 满足 | 第 1 天超出 2 公里 |

原始要求对应 `max(d₁, d₂) ≤ 8`。核算时应逐日汇总景点内部步行、车站接驳和换乘等路段。已知路段的距离之和可以作为当天总量的下界。已知距离超过 8 公里时可以判定超限，已知距离小于 8 公里但存在漏项时仍不能判定达标。

### 从信息获取到环境变更

在整理下载目录的任务中，列出文件属于感知，根据文件类别选择目标目录属于决策，移动文件属于行动。目标位置出现同名文件时，冲突提示就是下一次决策所需的反馈。

移动文件还会改变外部状态。如果文件已移走但程序没有收到回执，直接重试可能导致错误。先检查源目录和目标目录，再决定是否重试，可以区分操作失败和操作成功但回执丢失两种情况。第二章的行程保存与回读沿用了这一核验思路。

## 源码索引

第一章的主要逻辑集中在同一个文件中。下表按运行顺序列出教材源码位置，便于从入口追踪到具体工具。

| 源码位置 | 阅读重点 |
| --- | --- |
| [`main()`](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py#L172-L199) | 初始化消息和计数器，连接模型与工具，保存输出 |
| [`load_config()`](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py#L14-L21) | 确定配置位置，检查四个必要字段 |
| [`SYSTEM` 与 `TASK`](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py#L85-L95) | 区分通用运行规则和具体旅行任务 |
| [`agent_loop()`](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py#L156-L169) | 追踪模型回复和工具结果写入消息列表的先后顺序 |
| [`call_model()`](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py#L104-L126) | 对照消息、工具定义、请求参数和响应状态 |
| [`TOOLS`](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py#L56-L83) | 查看两种工具的参数名称与格式 |
| [`run_tool()`](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py#L129-L153) | 定位工具计数、参数解析、请求分发和错误反馈 |
| [`read_document()`](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py#L24-L35) | 核对可读目录和返回正文 |
| [`search_web()`](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py#L38-L53) | 核对搜索条件、结果数量和摘要长度 |

## 复习自测

下列练习对应第一章的六组核心概念。展开每项可以核对结论。

<details>
<summary>1. 感知、决策与行动 · 区分查看文件、选择目录和移动文件</summary>

查看目录获得当前状态，选择目标位置作出决策，执行移动改变文件位置。返回成功、冲突或其他错误后，助手才能据此决定核验、改名或停止。

</details>

<details>
<summary>2. 模型与程序 · 找到真正打开 A.md 的函数</summary>

模型通过 `tool_calls` 提出请求，`run_tool()` 校验并分发请求，`read_document()` 最终执行 `path.read_text()`。工具定义只提供调用说明。

</details>

<details>
<summary>3. 上下文与反馈 · 判断只返回“读取成功”会损失哪些信息</summary>

这种反馈缺失文件正文。若步行上限只存在于文件中，下一轮模型就无法从该结果获取 8 公里的限制。

</details>

<details>
<summary>4. 循环与结果 · 区分正常返回和任务达标</summary>

模型没有提出新工具请求时，循环可以正常返回。是否满足每日距离限制，还要按天核算完整路线。

</details>

<details>
<summary>5. 工作流与自主决策 · 识别程序规则和模型选择</summary>

程序限制搜索次数，模型可以根据已有信息选择检索对象、查询词和作答时机。固定搜索一次的流程则由程序预先决定检索次数。

</details>

<details>
<summary>6. 系统组成 · 说明行动循环与运行框架的分工</summary>

行动循环组织决策、执行和结果反馈。运行框架还负责准备模型输入、提供工具、维护执行限制和保存记录。

</details>

## 后续实验

### 1. 离线对照工具反馈

将[行动循环](#行动循环)中的完整 `agent_loop()` 函数复制到空白 Python 文件，在其后加入以下代码。练习只使用标准库，无需模型密钥、搜索服务或真实文件。

模拟模型在第一轮请求读取 A.md，第二轮直接返回工具结果中的 `text` 字段。两组输入只改变是否提供正文。

```python
import json

def mock_model(messages):
    if messages[-1]["role"] == "tool":
        data = json.loads(messages[-1]["content"])
        return {"role": "assistant", "content": data.get("text", "缺少正文")}

    return {
        "role": "assistant",
        "tool_calls": [{
            "id": "call_a",
            "type": "function",
            "function": {
                "name": "read_document",
                "arguments": json.dumps({"name": "A.md"}),
            },
        }],
    }

def run_case(data):
    messages = [
        {"role": "system", "content": "根据资料说明步行限制。"},
        {"role": "user", "content": "读取 A.md。"},
    ]

    def mock_tool(call):
        return json.dumps(data, ensure_ascii=False)

    answer = agent_loop(messages, mock_model, mock_tool)
    print(len(messages), answer)

run_case({"ok": True, "text": "每天步行不超过 8 公里"})
run_case({"ok": True})
```

预期输出如下。

```text
5 每天步行不超过 8 公里
5 缺少正文
```

两次运行的消息条数相同，反馈所包含的信息不同。这个练习可以验证程序传递了哪些数据，无法用于评估真实模型遵守约束的能力。

### 2. 对照调用上限与工具错误

沿用上面的模拟函数，每次使用新的消息列表。下表只调整一个条件，便于观察停止位置。

| 条件 | 可观察的结果 |
| --- | --- |
| 保留默认 `max_calls=6` | 第 1 轮处理读取请求，第 2 轮返回正文 |
| 将调用改为 `agent_loop(messages, mock_model, mock_tool, max_calls=1)` | 第 1 轮工具结果已经写入消息列表，循环随即抛出模型调用上限异常 |
| 让 `mock_tool` 返回 `json.dumps({"ok": False, "error": "文件不存在"})` | 仍有下一轮调用。示例模拟模型只检查 `text` 字段，因而输出“缺少正文” |

进一步的练习可以让模拟模型先检查 `ok`，再分别返回 `text` 或 `error`。这样可以区分“工具执行失败”和“工具执行成功但缺少正文”。

## 资料来源

- Datawhale《从零开始设计智能体》第 1 章，第 9–24 页。教材运行示例见图 1-3，配套代码见 [How-Agentic V1.0.0 第一章](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/README.md)。
- [旅行助手教材源码](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/main.py) · [运行指南](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter01/travel_assistant/README.md) · [实验版本源码](https://github.com/BaoJunYao/HowAgentic-notes/blob/9a962cb223163f86e8b4ae06b394cf186d92125e/chapters/chapter01/travel_assistant/main.py)。部分代码节选调整了缩进和换行，简化的调用编号、模拟输入及实验版本差异已在文中说明。
- [学习目录](https://github.com/BaoJunYao/HowAgentic-notes#章节目录) · [第二章工具与执行](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/code/chapter02/README.md) · [原项目许可协议（CC BY-NC-SA 4.0）](https://github.com/datawhalechina/how-agentic/blob/V1.0.0/LICENSE)。实验代码沿用[仓库所附许可](https://github.com/BaoJunYao/HowAgentic-notes/blob/9a962cb223163f86e8b4ae06b394cf186d92125e/chapters/LICENSE)。
