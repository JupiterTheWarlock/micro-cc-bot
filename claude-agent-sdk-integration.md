# Claude Agent SDK 集成研究文档

## 📋 目录

- [项目背景](#项目背景)
- [Claude Agent SDK 介绍](#claude-agent-sdk-介绍)
- [架构对比分析](#架构对比分析)
- [集成方案设计](#集成方案设计)
- [使用外部 API 的配置](#使用外部-api-的配置)
- [实现计划](#实现计划)
- [参考资源](#参考资源)

---

## 项目背景

### 目标

将 nanobot 的核心 LLM 驱动引擎从 LiteLLM 替换为 **Claude Agent SDK**，同时保留所有现有功能：
- ✅ 记忆系统 (`agent/memory.py`)
- ✅ 技能系统 (`agent/skills.py`)
- ✅ 定时任务 (`cron/`)
- ✅ 渠道系统 (`channels/` - Discord, Telegram, WhatsApp, Feishu, DingTalk)

### 当前架构

```
nanobot Channels (Discord/Telegram)
    ↓
MessageBus
    ↓
AgentLoop
    ↓
LiteLLM Provider
    ↓
Anthropic/OpenAI/etc. API
```

### 目标架构

```
nanobot Channels
    ↓
MessageBus
    ↓
AgentLoop (适配层)
    ↓
Claude Agent SDK
    ↓
Claude Code CLI (bundled or custom)
    ↓
API (官方 or 自定义)
```

---

## Claude Agent SDK 介绍

### 基本信息

- **官方仓库**: [anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python)
- **安装方式**: `pip install claude-agent-sdk`
- **要求**: Python 3.10+
- **版本**: 2025年10月从 "Claude Code SDK" 重命名为 "Claude Agent SDK"

### 核心特性

1. **内置 Claude Code CLI**
   - SDK 自动绑定完整的 Claude Code CLI
   - 无需单独安装 CLI

2. **异步 API**
   - `query()` - 简单的异步查询函数
   - `ClaudeSDKClient` - 支持双向交互式对话

3. **自定义工具**
   - 通过 MCP 服务器支持自定义工具
   - 使用 `@tool` 装饰器定义工具

4. **Hooks 系统**
   - 在 agent loop 的特定点执行自定义逻辑
   - 支持权限控制、命令过滤等

5. **错误处理**
   - `CLINotFoundError` - Claude Code 未安装
   - `CLIConnectionError` - 连接问题
   - `ProcessError` - 进程失败
   - `CLIJSONDecodeError` - JSON 解析错误

### 快速开始

```python
import anyio
from claude_agent_sdk import query

async def main():
    async for message in query(prompt="What is 2 + 2?"):
        print(message)

anyio.run(main)
```

### 使用选项

```python
from claude_agent_sdk import query, ClaudeAgentOptions

options = ClaudeAgentOptions(
    system_prompt="You are a helpful assistant",
    max_turns=1,
    allowed_tools=["Read", "Write", "Bash"],
    permission_mode='acceptEdits',
    cwd="/path/to/project"
)

async for message in query(prompt="Hello", options=options):
    print(message)
```

---

## 架构对比分析

### discord-claude-bridge 架构

**仓库**: [OstrichHermit/discord-claude-bridge](https://github.com/OstrichHermit/discord-claude-bridge)

```
Discord Bot
    ↓
SQLite 消息队列
    ↓
Claude 桥接服务
    ↓
Claude Code CLI (子进程)
    ↓
API
```

**关键实现**:
1. 使用 `claude -p "prompt"` 进行非交互式调用
2. 会话持久化：为每个会话创建独立工作目录
3. 支持 4 种会话模式：`channel`, `user`, `global`, `none`
4. 工作目录结构：`{working_directory}/sessions/{session_key}/`

### nanobot 当前架构优势

```
Channels (Discord/Telegram/WhatsApp/Feishu/DingTalk)
    ↓
MessageBus (内存队列)
    ↓
AgentLoop (agent 循环)
    ↓
Tools (文件系统、Shell、Web、消息、Spawn、Cron)
    ↓
Provider (LiteLLM - 支持多提供商)
```

**优势**:
- 统一的消息总线
- 更丰富的工具系统
- 多渠道支持
- 更灵活的 Provider 架构

---

## 集成方案设计

### 方案 A: Claude Agent SDK（推荐）

#### 架构图

```
nanobot Channels
    ↓
MessageBus
    ↓
AgentLoop (保持不变)
    ↓
ClaudeAgentProvider (新建)
    ↓
Claude Agent SDK
    ↓
Claude Code CLI
    ↓
API (官方 or 自定义)
```

#### 实现步骤

1. **创建 ClaudeAgentProvider**

   ```python
   # nanobot/providers/claude_agent_provider.py
   import os
   import asyncio
   from typing import Optional
   from claude_agent_sdk import query, ClaudeAgentOptions
   from .base import LLMProvider, ChatResponse, ToolCall

   class ClaudeAgentProvider(LLMProvider):
       def __init__(
           self,
           api_key: str | None = None,
           base_url: str | None = None,
           default_model: str = "claude-sonnet-4-5",
       ):
           self.api_key = api_key or os.environ.get("ANTHROPIC_API_KEY")
           self.base_url = base_url or os.environ.get("ANTHROPIC_BASE_URL")
           self.default_model = default_model

           # 设置环境变量（Claude Agent SDK 会读取）
           if self.api_key:
               os.environ["ANTHROPIC_API_KEY"] = self.api_key
           if self.base_url:
               os.environ["ANTHROPIC_BASE_URL"] = self.base_url

       async def chat(
           self,
           messages: list[dict],
           tools: list[dict] | None = None,
           model: str | None = None,
       ) -> ChatResponse:
           """使用 Claude Agent SDK 进行聊天"""

           # 构建提示词
           prompt = self._build_prompt(messages)

           # 配置选项
           options = ClaudeAgentOptions(
               system_prompt=self._extract_system(messages),
               max_turns=10,
           )

           # 调用 Claude Agent SDK
           content = ""
           tool_calls = []

           async for message in query(prompt=prompt, options=options):
               # 解析响应
               if hasattr(message, 'content'):
                   for block in message.content:
                       if hasattr(block, 'text'):
                           content += block.text
                       # 处理工具调用...

           return ChatResponse(
               content=content,
               tool_calls=tool_calls,
               has_tool_calls=len(tool_calls) > 0,
           )

       def _build_prompt(self, messages: list[dict]) -> str:
           """从消息列表构建提示词"""
           # 实现...
           pass

       def _extract_system(self, messages: list[dict]) -> str:
           """提取系统提示"""
           # 实现...
           pass
   ```

2. **更新 Provider Registry**

   ```python
   # nanobot/providers/registry.py
   PROVIDERS = [
       # ... 现有 providers ...

       ProviderSpec(
           name="claude_agent",
           keywords=("claude-agent", "claude-sdk"),
           env_key="ANTHROPIC_API_KEY",
           display_name="Claude Agent SDK",
       ),
   ]
   ```

3. **更新配置 Schema**

   ```python
   # nanobot/config/schema.py
   class ProvidersConfig(BaseModel):
       # ... 现有 fields ...

       claude_agent: ProviderConfig = ProviderConfig()
   ```

4. **适配工具系统**

   将 nanobot 的工具映射到 Claude Agent SDK 的工具格式：

   ```python
   def nanobot_tool_to_sdk_tool(tool) -> dict:
       """将 nanobot 工具转换为 SDK 格式"""
       return {
           "name": tool.name,
           "description": tool.description,
           "input_schema": tool.parameters,
       }
   ```

#### 优势

- ✅ 官方 SDK，稳定可靠
- ✅ 内置异步支持
- ✅ 自动管理 Claude Code CLI
- ✅ 保留 nanobot 所有功能
- ✅ 支持自定义 API endpoint

#### 挑战

- ⚠️ 需要适配消息格式
- ⚠️ 需要映射工具系统
- ⚠️ 需要处理流式响应

### 方案 B: 直接调用 Claude Code CLI

#### 实现方式

```python
import subprocess
import json

async def call_claude_cli(prompt: str, session_dir: str) -> str:
    """直接调用 Claude Code CLI"""

    cmd = [
        "claude",
        "-p", prompt,
        "--cwd", session_dir,
    ]

    process = await asyncio.create_subprocess_exec(
        *cmd,
        stdout=asyncio.subprocess.PIPE,
        stderr=asyncio.subprocess.PIPE,
    )

    stdout, stderr = await process.communicate()

    if process.returncode != 0:
        raise Exception(f"Claude CLI error: {stderr.decode()}")

    return stdout.decode()
```

#### 优势

- ✅ 实现简单
- ✅ 与 discord-claude-bridge 类似

#### 劣势

- ❌ 需要单独管理 CLI 进程
- ❌ 错误处理复杂
- ❌ 性能不如 SDK

---

## 使用外部 API 的配置

### Claude Agent SDK 的工作原理

```
Claude Agent SDK (Python)
    ↓
ProcessTransport (子进程通信)
    ↓
Bundled Claude Code CLI (claude 可执行文件)
    ↓
API 调用
```

### 配置方式

#### 方式 1: 环境变量（推荐）

```python
import os
from claude_agent_sdk import query

# 配置外部 API
os.environ['ANTHROPIC_BASE_URL'] = 'https://your-custom-api.com/v1'
os.environ['ANTHROPIC_API_KEY'] = 'your-api-key'

async for message in query(prompt="Hello"):
    print(message)
```

#### 方式 2: 指定本地 CLI 路径

```python
from claude_agent_sdk import query, ClaudeAgentOptions

# 使用本地配置好的 Claude Code
options = ClaudeAgentOptions(
    cli_path="/usr/local/bin/claude"  # 或 Windows: "C:\\path\\to\\claude.exe"
)

async for message in query(prompt="Hello", options=options):
    print(message)
```

### 支持的外部 API

1. **OpenRouter**
   ```bash
   export ANTHROPIC_BASE_URL=https://openrouter.ai/api/v1
   export ANTHROPIC_API_KEY=sk-or-v1-xxx
   ```

2. **自定义网关**
   ```bash
   export ANTHROPIC_BASE_URL=https://your-gateway.com/v1
   export ANTHROPIC_API_KEY=your-key
   ```

3. **本地 LLM (vLLM)**
   ```bash
   export ANTHROPIC_BASE_URL=http://localhost:8000/v1
   export ANTHROPIC_API_KEY=dummy
   ```

### 注意事项

⚠️ **配置隔离**
- SDK 不会读取你的 `~/.claude/config.json`
- 必须通过环境变量传递配置
- 环境变量会被传递给 SDK 调用的 CLI 子进程

⚠️ **绑定的 CLI vs 本地 CLI**
- SDK 默认使用绑定的 CLI
- 如需使用本地配置的 CLI，必须显式指定 `cli_path`

⚠️ **API Key 格式**
- 确保你的外部 API 支持 Anthropic 格式的请求
- 某些网关可能需要特殊配置

### 验证配置

```python
import os
os.environ['ANTHROPIC_BASE_URL'] = 'https://your-api.com'
os.environ['ANTHROPIC_API_KEY'] = 'test-key'

from claude_agent_sdk import query

async def test():
    async for message in query(prompt="Say 'API test successful'"):
        print(message)
        # 检查你的 API 日志，确认请求到达

asyncio.run(test())
```

---

## 实现计划

### Phase 1: 准备工作

- [x] 研究 Claude Agent SDK
- [x] 研究discord-claude-bridge实现
- [x] 分析 nanobot 当前架构
- [ ] 创建开发分支

### Phase 2: 核心 Provider 实现

- [ ] 创建 `ClaudeAgentProvider` 类
- [ ] 实现消息格式转换
- [ ] 实现工具映射
- [ ] 添加单元测试

### Phase 3: 集成到 nanobot

- [ ] 更新 Provider Registry
- [ ] 更新配置 Schema
- [ ] 更新 CLI 命令
- [ ] 添加文档

### Phase 4: 测试与优化

- [ ] 测试所有渠道 (Discord, Telegram, etc.)
- [ ] 测试工具系统
- [ ] 测试记忆系统
- [ ] 性能优化
- [ ] 错误处理完善

### Phase 5: 部署

- [ ] 更新 README
- [ ] 发布新版本
- [ ] 收集用户反馈

---

## 参考资源

### 官方文档

- [Claude Agent SDK (Python) - GitHub](https://github.com/anthropics/claude-agent-sdk-python)
- [Agent SDK overview - Claude API Docs](https://platform.claude.com/docs/en/agent-sdk/overview)
- [Agent Skills Documentation](https://platform.claude.com/docs/en/agent-sdk/skills)
- [Subagents in the SDK](https://platform.claude.com/docs/en/agent-sdk/subagents)
- [Hosting the Agent SDK](https://platform.claude.com/docs/en/agent-sdk/hosting)

### 配置指南

- [Claude Code settings - Claude Code Docs](https://code.claude.com/docs/en/settings)
- [Enterprise network configuration - Claude Code Docs](https://code.claude.com/docs/en/network-config)

### 教程与指南

- [Claude Agent SDK (Python) Learning Guide - Jimmy Song](https://jimmysong.io/ai/claude-agent-sdk-python/)
- [Building Autonomous AI Agents with the Claude Agent SDK](https://medium.com/@abhinav.dobhal/building-autonomous-ai-agents-with-the-claude-agent-sdk-a-complete-guide-feb1a3962387)
- [Claude Agent SDK 深度解析](https://xairouter.com/blog/claude-agent-sdk-overview/)
- [Common Pitfalls with the Claude Agent SDK](https://liruifeng.com/posts/claude-agent-sdk-pitfalls-en/)

### 参考实现

- [discord-claude-bridge - GitHub](https://github.com/OstrichHermit/discord-claude-bridge) - Discord 与 Claude Code 的桥接实现

### 外部 API 集成

- [OpenRouter Claude Code Integration Guide](https://openrouter.ai/docs/guides/guides/claude-code-integration)
- [claude-code-proxy - GitHub](https://github.com/fuergaosi233/claude-code-proxy) - Claude API to OpenAI API Proxy

### 社区资源

- [Request: Custom Claude API Endpoint Support · Issue #216](https://github.com/anthropics/claude-code/issues/216)
- [How to set custom Base URL in Claude code like Cline/Roo? - Reddit](https://www.reddit.com/r/ClaudeAI/comments/1l88015/how_to_set_custom_base_url_in_claude_code_like/)

---

## 附录

### A. 环境变量参考

| 变量名 | 说明 | 示例 |
|--------|------|------|
| `ANTHROPIC_API_KEY` | API 密钥 | `sk-ant-xxx` |
| `ANTHROPIC_BASE_URL` | 自定义 API endpoint | `https://api.example.com/v1` |

### B. ClaudeAgentOptions 参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `system_prompt` | str | - | 系统提示词 |
| `max_turns` | int | - | 最大对话轮数 |
| `allowed_tools` | list[str] | - | 允许使用的工具 |
| `permission_mode` | str | - | 权限模式 |
| `cwd` | str/Path | - | 工作目录 |
| `cli_path` | str | - | 自定义 CLI 路径 |

### C. 错误类型

| 错误类型 | 说明 |
|----------|------|
| `ClaudeSDKError` | 基础错误类 |
| `CLINotFoundError` | Claude Code 未安装 |
| `CLIConnectionError` | 连接问题 |
| `ProcessError` | 进程失败 |
| `CLIJSONDecodeError` | JSON 解析错误 |

---

**文档版本**: 1.0
**最后更新**: 2025-02-09
**维护者**: nanobot contributors
