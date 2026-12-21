# AI 视觉对话助手 — Vision Buddy

> 摄像头 + 麦克风 + 通义千问 VL 多模态大模型 = 能看能听、可控成本的实时 AI 对话伙伴

## 系统架构

```mermaid
flowchart LR
    U[用户: 摄像头 / 麦克风 / 文本] --> MD[前端运动检测 + 分辨率压缩]
    MD -->|仅在画面变化时上传| API[Express 代理服务 /api/chat]
    API --> SEC[Origin/Referer 精确校验 + IP 限流]
    SEC --> LLM[DashScope 通义千问 VL]
    LLM -->|OpenAI 兼容 SSE 流式| API
    API --> UI[流式渲染 + 动态表情 + 可选 Web Speech TTS]
    UI <--> LS[(localStorage 多会话管理)]
```

## 核心特性

- **实时多模态视觉对话**：支持实时摄像头抽帧、图文混合输入与口语化场景交互。
- **运动检测与成本控制**：前端先做像素变化检测并缩放压缩 JPEG（≤512px / 60% 质量），静态画面不上传；默认 `qwen-vl-plus`，支持按需切换模型。
- **语音识别与可选播报**：基于浏览器原生 Web Speech API 实现免费语音输入与可选 TTS 播报。
- **流式交互与防并发**：服务端转发 SSE 流式响应，前端处理中自动锁定输入防止重复调用浪费 Token。
- **安全加固**：API Key 仅保留在服务端环境变量中；`CORS` 与 `Origin/Referer` 使用 `URL.host` 精确校验；基于 IP 实行 60 秒 30 次速率限制；内置模型白名单、消息长度与图像 MIME/体积校验。
- **移动端适配与多会话管理**：支持新建/切换/删除会话、桌面侧栏折叠与移动端抽屉手势。

## 技术栈

| 层级 | 技术 |
|------|------|
| 前端 | HTML5 + CSS3 + ES Modules + Web Speech API |
| 后端 | Node.js + Express (SSE Proxy) |
| 模型 | 通义千问 VL (`qwen-vl-plus` / `qwen-vl-max` / `qwen2.5-vl-72b-instruct`) |
| 部署 | Docker / Node.js |

## 快速开始

### 方式一：本地运行

```bash
# 1. 安装依赖
npm install

# 2. 配置环境变量
cp .env.example .env
# 编辑 .env，填入你的 DashScope API Key（可从阿里云百炼获取）

# 3. 启动服务
npm start
```

访问：`http://localhost:3000`

### 方式二：Docker 运行

```bash
docker build -t vision-buddy .
docker run -p 3000:3000 -e DASHSCOPE_API_KEY=your_dashscope_api_key_here vision-buddy
```

## 环境变量

| 变量名 | 必填 | 默认值 | 说明 |
|--------|------|--------|------|
| `DASHSCOPE_API_KEY` | 是 | - | 阿里云百炼 DashScope API Key |
| `PORT` | 否 | `3000` | 服务监听端口 |
| `DEFAULT_MODEL` | 否 | `qwen-vl-plus` | 默认视觉模型 |
| `MAX_HISTORY` | 否 | `20` | 最大保留历史消息条数 |
| `ALLOWED_ORIGIN` | 否 | 同源 | 额外允许跨域访问的完整 Origin（如 `https://example.com`） |

## 许可证

[MIT](LICENSE)
