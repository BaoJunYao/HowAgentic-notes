# Task01｜认识智能体

## 实验过程

我在 Windows 上用 Python 3.13 创建虚拟环境，接入 AMD Token Factory 和 Tavily，跑通了杭州两日游助手。实验中，模型先请求读取 `A.md` 和 `B.md`，程序把旅行偏好和行程约束的正文写回消息记录，模型再根据这些信息搜索景点与交通。

调试时，我遇到了第二轮模型请求超时、接口拒收 `reasoning_content` 空值，以及模型请求了未登记的 `read_file`。我在发送模型请求前把该字段的 `null` 转为空字符串，并在任务提示里明确使用 `read_document` 和 `name` 参数。调整后，助手顺利读取了两份资料并生成了行程。

## 学习收获

回看 `messages.json` 时，我用 `tool_call_id` 把读取请求与工具结果对应起来，看到了“每天步行不超过 8 公里”是在哪一步进入上下文的。搜索次数用完后，程序把限制反馈给模型，模型再根据已有结果完成回答。

最终行程把取行李安排在第二天 16:00 前，给 17:00 的截止时间留出了余量。每天的总步行距离还需要按路线分段核算。

## 实验截图

![Task01 旅行助手实验截图](./notes/task01-run.png)

## 运行方法

在 `chapters/chapter01` 目录中，把 `.env.example` 复制为 `.env`，填写模型接口地址、模型 ID、模型 API 密钥和 Tavily API 密钥。然后在 PowerShell 执行：

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -X utf8 .\travel_assistant\main.py
```

程序会在 `travel_assistant/runs/` 下记录每次运行。`messages.json` 保存模型请求和工具结果，`answer.md` 保存生成的行程。

## 来源与许可

配套代码改编自 [Datawhale How-Agentic 第 1 章](https://github.com/datawhalechina/how-agentic/tree/main/code/chapter01)，沿用 [CC BY-NC-SA 4.0](../LICENSE)。本次修改了模型请求中的空值处理，并明确了读取工具名和参数。