# Agent Backend Demo

这是后端服务，负责执行网络搜索、信息聚合、报告生成等核心逻辑，并提供 API 供前端调用。

## �️ 技术栈

本项目基于 **Python 3.10+** 开发，集成了前沿的 AI 和 Web 技术。

- **Web 框架**: [FastAPI](https://fastapi.tiangolo.com/) (高性能异步 Web 框架), [Uvicorn](https://www.uvicorn.org/) (ASGI 服务器)
- **AI 与大模型**: [LangChain](https://langchain.com/) (大模型应用框架), [OpenAI API](https://openai.com/) (核心 LLM), Ollama (本地模型支持)
- **搜索引擎**: [Tavily](https://tavily.com/) (AI 专用搜索), DuckDuckGo, Arxiv, Google Serper
- **爬虫与解析**: [BeautifulSoup4](https://www.crummy.com/software/BeautifulSoup/) (网页解析), PyMuPDF (PDF 解析)
- **文档处理**: python-docx (Word 生成), md2pdf (PDF 生成), Mistune (Markdown 解析)
- **异步处理**: asyncio, aiofiles
- **容器化**: Docker

## �📁 项目结构

```bash
.
├── backend/            # 后端核心代码
│   ├── server/         # FastAPI 服务器配置
│   ├── chat/           # 聊天代理逻辑
│   └── report_type/    # 报告生成逻辑
├── gpt_researcher/     # 研究代理核心库
├── Dockerfile          # Docker 构建文件
├── Jenkinsfile         # Jenkins 流水线配置
└── requirements.txt    # Python 依赖
```

## ⚙️ Jenkins 自动化部署

本项目包含标准的 `Jenkinsfile`，支持声明式流水线自动化部署。

### 1. Jenkins 配置要求

在 Jenkins 项目中，请配置以下环境变量（Credentials 或 Environment Variables）：

- `CORS_ALLOW_ORIGINS`: 允许跨域的前端域名（如 `https://your-frontend.vercel.app`）

### 2. 流水线流程

流水线 (`Jenkinsfile`) 包含以下阶段：

1. **Checkout**: 拉取最新代码。
2. **Build Docker Image**: 构建 Docker 镜像 `gpt-researcher-backend:latest`。
3. **Stop & Remove Old Container**: 停止并删除名为 `gpt-researcher-backend` 的旧容器。
4. **Deploy**: 启动新容器，映射 8000 端口并注入环境变量。

## 🚀 手动部署流程

如果不使用 Jenkins，也可以手动使用 Docker 部署。

### 1. 环境准备

确保服务器已安装 Docker。

### 2. Docker 启动

使用以下命令构建并启动服务：

```bash
# 构建镜像
docker build -t gpt-researcher-backend .

# 启动容器
docker run -d -p 8000:8000 \
  -e CORS_ALLOW_ORIGINS="https://your-frontend.vercel.app" \
  --name gpt-researcher-backend \
  gpt-researcher-backend
```

## 🔌 API 说明

后端服务默认监听 **8000** 端口。

- **GET /**: 健康检查。
- **WS /ws**: WebSocket 端点，用于实时通信和任务流。
- **POST /start**: (通过 WebSocket) 启动研究任务。

## 🔄 业务流程

1. **接收请求**：通过 WebSocket 接收前端的研究任务。
2. **任务规划**：生成子问题和搜索查询。
3. **信息检索**：调用搜索引擎（如 Tavily, Serper）获取数据。
4. **内容处理**：抓取网页内容，提取关键信息。
5. **报告生成**：基于聚合的信息生成 Markdown 报告。
6. **文件导出**：将报告转换为 PDF/Word 并返回下载链接。
