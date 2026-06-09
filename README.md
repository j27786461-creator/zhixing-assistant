# 知行助手

知行助手是一个支持知识库问答、工具调用和智能对话的 AI 助手项目。它可以把本地 Markdown/TXT 文档导入向量数据库，让大模型在回答时参考你的资料；也可以通过 MCP 接入外部工具，例如日志查询、监控查询、时间查询等。

这个项目最初以运维问答和故障排查为示例场景，但整体能力并不局限于运维。你可以把它替换成课程资料助手、企业制度助手、客服知识库助手、实验报告助手或个人资料问答系统。

## 功能特点

- **智能对话**：基于通义千问模型完成多轮问答。
- **知识库检索**：支持上传 `.md`、`.txt` 文档，自动切分并写入 Milvus 向量数据库。
- **RAG 问答**：回答问题时会先检索相关知识，再交给大模型组织答案。
- **来源展示**：页面会显示当前知识库状态，并在回答下方展示参考文档来源。
- **工具调用**：通过 MCP 接入外部工具，支持扩展日志、监控、时间、地区等工具能力。
- **Web 页面**：提供一个类 ChatGPT 的本地聊天界面。

## 技术栈

- 后端：FastAPI
- 智能体框架：LangChain / LangGraph
- 大模型：阿里云 DashScope / 通义千问
- 向量数据库：Milvus
- 工具协议：MCP
- 前端：HTML / CSS / JavaScript
- 容器：Docker Compose

## 项目结构

```text
.
├── app/                    # FastAPI 后端、智能体、工具和服务代码
├── static/                 # 前端页面
├── mcp_servers/            # 本地 MCP 工具服务
├── aiops-docs/             # 示例知识库文档，可替换为任意领域资料
├── vector-database.yml     # Milvus Docker Compose 配置
├── .env.example            # 项目环境变量示例
├── cls-mcp.env.example     # 腾讯云 CLS MCP 配置示例
├── pyproject.toml          # Python 项目配置
└── README.md
```

## 运行前准备

你需要先安装：

- Python 3.11+
- Docker Desktop
- 阿里云 DashScope API Key

如果需要使用腾讯云日志检索工具，还需要：

- 腾讯云 SecretId
- 腾讯云 SecretKey
- Node.js 或项目本地的 Node/npx 环境

## 配置环境变量

复制环境变量示例文件：

```powershell
copy .env.example .env
```

然后打开 `.env`，把下面这一项改成你自己的 DashScope API Key：

```env
DASHSCOPE_API_KEY=your_dashscope_api_key_here
```

如果要接入腾讯云 CLS MCP，可以参考 `cls-mcp.env.example` 创建对应的 `cls-mcp/.env` 文件，并填入自己的腾讯云密钥。

注意：不要把 `.env` 或任何真实密钥上传到 GitHub。

## 安装依赖

推荐使用虚拟环境：

```powershell
python -m venv .venv
.\.venv\Scripts\activate
pip install -e .
```

## 启动 Milvus

```powershell
docker compose -f vector-database.yml up -d
```

## 启动本地监控 MCP

```powershell
.\.venv\Scripts\python.exe mcp_servers/monitor_server.py
```

默认地址：

```text
http://localhost:8004/mcp
```

## 启动腾讯云 CLS MCP（可选）

如果你已经准备好腾讯云密钥，可以在单独目录创建 `.env`，内容参考 `cls-mcp.env.example`，然后运行：

```powershell
npx -y cls-mcp-server@latest
```

默认地址：

```text
http://localhost:3000/sse
```

如果暂时不需要腾讯云日志检索，也可以先不启动这个服务。

## 启动后端和页面

```powershell
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 0.0.0.0 --port 9900
```

打开浏览器访问：

```text
http://localhost:9900
```

API 文档地址：

```text
http://localhost:9900/docs
```

## 使用知识库

页面左下角可以上传 `.md` 或 `.txt` 文件。上传成功后，文档会被切分、向量化并写入 Milvus。

你可以问类似问题：

```text
CPU 使用率过高怎么排查？
机器学习和深度学习分别是什么？
根据我上传的文档，总结一下核心内容
```

如果你替换了 `aiops-docs/` 里的示例文档，这个项目就可以变成其他领域的知识库助手。

## 常见问题

### 页面提示 Failed to fetch

通常是后端 `localhost:9900` 没有启动。重新启动后端即可：

```powershell
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 0.0.0.0 --port 9900
```

### 知识库没有内容

确认 Milvus 已启动，并重新上传文档：

```powershell
docker compose -f vector-database.yml up -d
```

### 真实密钥会不会上传到 GitHub？

不会，只要不要手动把 `.env` 加入 Git。项目的 `.gitignore` 已经忽略了 `.env`、日志、虚拟环境、Milvus 数据目录和上传文件。

## 适合扩展的方向

- 增加更多 MCP 工具，例如天气、网页搜索、数据库查询。
- 支持更多文档格式，例如 PDF、Word、Excel。
- 增加用户登录和多用户知识库。
- 增加对话导出和历史搜索。
- 增加更清晰的工具调用过程展示。

## License

本项目目前未指定开源协议。公开使用前可以根据需要补充 MIT、Apache-2.0 等协议。
