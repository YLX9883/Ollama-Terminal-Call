# Ollama Terminal Call

***

## 项目简介

Ollama Terminal Call 是一个功能强大的命令行工具，用于与本地 Ollama 模型进行交互，并支持执行系统命令和文件操作。该工具提供了两种模式：交互式模式和 Agent 模式，其中 Agent 模式可以执行 CMD 和 PowerShell 命令，以及创建文件。

## 核心功能

### 🎯 1. 双模式支持

- **交互式模式**：普通对话模式，与模型进行文本交互
- **Agent模式**：支持执行系统命令和文件操作的高级模式

### 🚀 2. 命令执行能力

- 执行 CMD 命令
- 执行 PowerShell 命令
- 支持命令白名单和安全检查，防止危险操作

### 📁 3. 文件操作能力

- 自动检测和读取用户提到的文件路径
- 创建文本文件和 PDF 文件（使用 \`\`\`python 代码块）
- 支持安全的文件路径验证，防止路径遍历攻击

### ⚙️ 4. 配置管理

- 首次运行时自动引导用户进行初始设置
- 支持修改默认模型、模式、服务器设置等
- 配置文件自动保存和加载

### 🎨 5. 友好的用户界面

- 彩色终端输出，增强用户体验
- 加载提示和操作反馈
- 详细的帮助信息和命令说明

## 技术特点

- 使用 Python 编写，跨平台兼容
- 集成 Ollama 库与本地或远程模型交互
- 实现了安全的命令执行机制
- 支持 Windows 编码问题处理
- 完整的错误处理和日志记录
- 增加了长对话模式，解决了ollama的记忆问题
- 跨平台兼容：支持 Windows、macOS、Linux 主流系统
- 自动适配 Shell：根据系统自动选择 bash/zsh/CMD/PowerShell

## 快速开始

### 前提条件

- Python 3.6+
- Ollama 已安装并运行
- 已下载至少一个 Ollama 模型（如 llama3, qwen3 等）

### 安装依赖

```bash
pip install ollama
```

### 运行程序

```bash
# 启动默认模式（根据配置文件）
python app.py

# 启动交互式模式
python app.py --interactive

# 启动 Agent 模式
python app.py --agent

# 列出可用模型
python app.py --list-models

# 指定模型运行
python app.py --model llama3
```

## 使用指南

### 交互式模式

- 输入文本与模型进行对话
- 输入 `exit` 退出程序
- 输入 `settings` 或 `设置` 进入设置界面
- 输入 `help` 或 `?` 查看帮助信息

### Agent 模式

- 除了交互式模式的功能外，还支持：
  - 执行 CMD 命令：使用 `<cmd>命令</cmd>` 格式
  - 执行 PowerShell 命令：使用 `<powershell>命令</powershell>` 格式
  - 创建文件：使用 \`\`\`python 代码块，包含文件创建代码

### 配置设置

首次运行时，程序会引导您完成初始设置，包括：

- 选择模型类型（本地或服务器）
- 设置默认模型
- 选择默认模式（交互式或 Agent）

之后可以通过输入 `settings` 或 `设置` 进入设置界面修改配置。

## 安全特性

- **命令白名单**：只允许执行安全的系统命令
- **危险操作警告**：对潜在危险操作进行提示和确认
- **文件路径验证**：限制文件操作只能在桌面和文档目录进行
- **代码安全检查**：对 Python 代码进行静态分析，防止危险操作
- **程序安全检查**：结果最新AI大模型检查与测试，暂无安全隐患

## 示例用法

### 示例 1：执行系统命令

```
你: 查看当前目录文件
AI: <cmd>dir</cmd>
```

### 示例 2：创建文件

```python
# 创建一个名为 test.txt 的文件，内容为 "Hello World"
content = 'Hello World'
with open(r'C:\Users\用户名\Desktop\test.txt', 'w', encoding='utf-8') as f:
    f.write(content)
```

### 示例 3：查看系统信息

```
你: 查看系统信息
AI: <powershell>Get-ComputerInfo | Select-Object -Property CsName, OsName, OsVersion, OsBuildNumber</powershell>
```

***

### 工作流程

```mermaid
sequenceDiagram
    participant User as 用户
    participant AI as AI模型
    participant Parser as 命令解析器
    participant Executor as 命令执行器
    participant System as 操作系统
    
    User->>AI: 输入问题
    AI->>AI: 生成响应（含命令）
    AI->>Parser: extract_commands()
    Parser->>Parser: 提取 <cmd> 和 <powershell> 标签
    
    alt 检测到CMD命令
        Parser->>Executor: execute_cmd_command()
        Executor->>Executor: 白名单检查
        Executor->>System: subprocess.run(cmd)
        System-->>Executor: 返回结果
        Executor-->>AI: 执行结果
    else 检测到PowerShell命令
        Parser->>Executor: execute_powershell_command()
        Executor->>Executor: 危险命令确认
        Executor->>System: subprocess.run(powershell)
        System-->>Executor: 返回结果
        Executor-->>AI: 执行结果
    end
    
    AI->>AI: 基于结果生成新响应
    AI-->>User: 输出最终答案
```

## 常见问题

### 1. 模型未找到

如果遇到 "model not found" 错误，请确保：

- Ollama 服务正在运行
- 已下载指定的模型（例如：`ollama pull llama3`）
- 在设置中选择了正确的模型名称

### 2. 命令执行失败

- 确保命令在白名单中
- 对于危险操作，需要手动确认
- 检查命令语法是否正确

### 3. 文件创建失败

- 确保文件路径在允许的目录内（桌面或文档目录）
- 确保文件路径使用绝对路径
- 检查文件权限是否足够

## 日志记录

程序运行时会在 `logs` 目录下生成日志文件 `ollama_tool.log`，记录程序运行状态和错误信息。

## 配置文件

配置文件 `ollama_tool_config.json` 存储在程序目录中，包含以下配置项：

| 配置项             | 描述                               |
| --------------- | -------------------------------- |
| `default_mode`  | 默认模式（interactive 或 agent）        |
| `default_model` | 默认模型名称                           |
| `model_type`    | 模型类型（local 或 server）             |
| `server_ip`     | 服务器 IP（当 model\_type 为 server 时） |
| `server_port`   | 服务器端口（当 model\_type 为 server 时）  |

## 技术架构

### 核心模块

1. **配置管理**：处理配置的加载、保存和修改
2. **模型交互**：与 Ollama 模型进行通信
3. **命令执行**：安全执行系统命令
4. **文件处理**：读取和创建文件
5. **模式管理**：处理不同的运行模式

### 主要函数

| 函数名                            | 描述               |
| ------------------------------ | ---------------- |
| `load_config()`                | 加载配置文件           |
| `chat_with_model()`            | 与模型进行对话          |
| `execute_cmd_command()`        | 执行 CMD 命令        |
| `execute_powershell_command()` | 执行 PowerShell 命令 |
| `create_file_from_code()`      | 从 Python 代码创建文件  |
| `agent_mode()`                 | Agent 模式主函数      |
| `interactive_mode()`           | 交互式模式主函数         |
| `main()`                       | 程序入口             |

### 系统架构图

```mermaid
flowchart TD
    subgraph 用户交互层
    A[命令行界面] --> B[参数解析器]
    B --> C[模式选择器]
    C --> D1[交互式模式]
    C --> D2[Agent模式]
    end
    
    subgraph 核心功能层
    E[配置管理模块]
    F[模型交互模块]
    G[命令执行模块]
    H[文件处理模块]
    I[安全检查模块]
    end
    
    subgraph 外部依赖层
    J[Ollama API]
    K[系统命令行]
    L[文件系统]
    end
    
    D1 --> F
    D2 --> F
    D2 --> G
    D2 --> H
    
    E --> D1
    E --> D2
    E --> F
    
    F --> J
    G --> K
    H --> L
    
    G --> I
    H --> I
    
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style E fill:#bbf,stroke:#333,stroke-width:2px
    style F fill:#bfb,stroke:#333,stroke-width:2px
    style G fill:#fbb,stroke:#333,stroke-width:2px
    style H fill:#ffb,stroke:#333,stroke-width:2px
    style I fill:#bff,stroke:#333,stroke-width:2px
    style J fill:#ccc,stroke:#333,stroke-width:2px
    style K fill:#ccc,stroke:#333,stroke-width:2px
    style L fill:#ccc,stroke:#333,stroke-width:2px
```

### 核心流程架构图

```mermaid
flowchart TD
    subgraph 启动流程
    A[启动程序] --> B[解析命令行参数]
    B --> C{参数类型}
    C -->|--list-models| D[列出可用模型]
    C -->|--agent| E[初始化Agent模式]
    C -->|--interactive| F[初始化交互式模式]
    C -->|无参数| G[加载配置文件]
    G --> H{配置模式}
    H -->|agent| E
    H -->|interactive| F
    end
    
    subgraph Agent模式核心流程
    E --> I[用户输入处理]
    I --> J[发送到模型]
    J --> K[模型生成响应]
    K --> L{响应内容分析}
    L -->|CMD命令| M[执行CMD命令]
    L -->|PowerShell命令| N[执行PowerShell命令]
    L -->|Python代码| O[创建文件]
    L -->|普通文本| P[显示响应]
    M --> Q[结果反馈给模型]
    N --> Q
    O --> Q
    Q --> R[模型二次响应]
    R --> P
    P --> I
    end
    
    subgraph 安全处理流程
    S[命令/代码输入] --> T{类型判断}
    T -->|CMD命令| U[CMD安全检查]
    T -->|PowerShell命令| V[PowerShell安全检查]
    T -->|Python代码| W[Python代码安全分析]
    U --> X{安全验证}
    V --> X
    W --> X
    X -->|安全| Y[执行操作]
    X -->|不安全| Z[拒绝执行]
    Y --> AA[返回结果]
    Z --> AB[返回错误]
    end
    
    D --> AC[退出程序]
    E --> AC
    F --> AC
```

## 最后的变更

  * 🔧 新增配置文件 `ollama_tool_config.json` 和会话管理目录 `sessions/`

  * 🛡️ 实现安全命令执行机制，包括 CMD/PowerShell 白名单和危险操作确认
## 详细变更分析

### 📦 组件 1: 主程序文件 (`app.py`)

**变更说明：** 新增完整的主程序文件，实现 Ollama 终端调用工具的所有核心功能。

**核心功能模块：**

| 模块名称     | 主要函数                                                                      | 功能描述                      |
| -------- | ------------------------------------------------------------------------- | ------------------------- |
| **配置管理** | `load_config()`, `save_config()`, `initialize_config()`                   | 加载、保存和初始化配置文件，首次运行时引导用户设置 |
| **会话管理** | `save_session()`, `load_session()`, `list_sessions()`, `delete_session()` | 会话的持久化存储和管理               |
| **工具系统** | `register_tool()`, `execute_tool()`, `handle_tool_management()`           | 工具注册、执行和管理界面              |
| **模型交互** | `chat_with_model()`, `get_available_models()`                             | 与 Ollama 模型进行通信           |
| **命令执行** | `execute_cmd_command()`, `execute_powershell_command()`                   | 安全执行 CMD 和 PowerShell 命令  |
| **文件操作** | `create_file_from_code()`                                                 | 从 Python 代码创建文本文件和 PDF 文件 |
| **运行模式** | `agent_mode()`, `interactive_mode()`                                      | Agent 模式和交互式模式主循环         |
| **程序入口** | `main()`                                                                  | 命令行参数解析和程序启动              |

**关键安全机制：**

1. **CMD 命令白名单**（`execute_cmd_command()`）：

   ```python
   safe_commands = {
       'dir', 'type', 'more', 'find', 'findstr', 'sort', 'tree',
       'ipconfig', 'ping', 'netstat', 'nslookup', 'tracert', 'pathping',
       'systeminfo', 'ver', 'date', 'time', 'hostname', 'whoami',
       'tasklist', 'chkdsk', 'defrag', 'vol', 'label', 'sfc',
       'echo', 'set', 'setx', 'pause', 'cls', 'color', 'title'
   }
   ```

2. **PowerShell 命令白名单 + 危险命令黑名单**（`execute_powershell_command()`）：

   * 白名单：`get-childitem`, `get-computerinfo`, `get-process`, `get-service` 等

   * 黑名单：`remove-item`, `stop-process`, `invoke-expression` 等（需用户确认）

***

## 贡献

欢迎提交问题和建议，帮助改进这个工具。

## 许可证

本项目采用 MIT 许可证。

## 免责声明

本工具仅供学习和研究使用，请谨慎执行系统命令，避免对系统造成损害。使用本工具产生的一切后果由使用者自行承担。

## 项目讨论

扫描进群，参与讨论。

![image.png](https://raw.gitcode.com/user-images/assets/9727170/c20e6d7e-2349-4582-bd6f-4556c2ade3dc/image.png 'image.png')
