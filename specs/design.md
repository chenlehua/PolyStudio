# PolyStudio 系统设计文档

## 目录

1. [项目概述](#1-项目概述)
2. [技术栈](#2-技术栈)
3. [系统架构](#3-系统架构)
4. [前端架构](#4-前端架构)
5. [后端架构](#5-后端架构)
6. [业务场景](#6-业务场景)
7. [业务流程](#7-业务流程)
8. [时序图](#8-时序图)
9. [数据模型](#9-数据模型)
10. [API设计](#10-api设计)
11. [设计模式](#11-设计模式)

---

## 1. 项目概述

**PolyStudio** 是一个创新的多模态AI创作平台，融合了对话式图片生成/编辑、3D模型生成和可视化画板功能。采用现代化的前后端分离架构，集成了先进的LLM Agent技术和流式处理能力。

### 1.1 核心特性

- **对话式AI创作**：通过自然语言与AI交互，实现图片和3D模型生成
- **多模态支持**：文本、图片、3D模型的无缝集成
- **可视化画板**：基于Excalidraw的交互式编辑体验
- **流式响应**：SSE实时推送，即时反馈用户
- **项目管理**：完整的画布生命周期管理

---

## 2. 技术栈

### 2.1 技术栈总览图

```mermaid
graph TB
    subgraph Frontend["前端技术栈"]
        React["React 18"]
        Vite["Vite 5"]
        TS["TypeScript 5"]
        Excalidraw["Excalidraw 0.18"]
        ThreeJS["Three.js 0.160"]
        R3F["React Three Fiber"]
    end

    subgraph Backend["后端技术栈"]
        FastAPI["FastAPI 0.104"]
        Python["Python 3.11"]
        LangChain["LangChain 1.0"]
        LangGraph["LangGraph 1.0+"]
        Pydantic["Pydantic 2.7+"]
    end

    subgraph External["外部服务"]
        Volcano["火山引擎 API"]
        Tencent["腾讯云 AI3D"]
        SiliconFlow["SiliconFlow API"]
    end

    subgraph Storage["存储"]
        JSON["JSON 文件"]
        FileSystem["本地文件系统"]
    end

    Frontend --> Backend
    Backend --> External
    Backend --> Storage
```

### 2.2 前端依赖

| 框架/库 | 版本 | 用途 |
|--------|------|------|
| React | ^18.2.0 | UI框架 |
| Vite | ^5.0.8 | 构建工具 |
| TypeScript | ^5.2.2 | 类型系统 |
| Excalidraw | ^0.18.0 | 画板编辑 |
| Three.js | ^0.160.0 | 3D渲染 |
| @react-three/fiber | ^8.15.0 | React与Three集成 |
| @react-three/drei | ^9.92.0 | 3D工具库 |
| Lucide React | ^0.294.0 | 图标库 |
| React Markdown | ^9.0.1 | Markdown渲染 |

### 2.3 后端依赖

| 框架/库 | 版本 | 用途 |
|--------|------|------|
| FastAPI | 0.104.1 | Web框架 |
| Uvicorn | 0.24.0 | ASGI服务器 |
| LangChain | 1.0.0 | AI/LLM框架 |
| LangGraph | >=1.0.0 | Agent编程图 |
| langchain-openai | 1.0.0 | OpenAI兼容接口 |
| Pydantic | >=2.7.4 | 数据验证 |
| sse-starlette | 1.8.2 | SSE支持 |
| Pillow | 10.4.0 | 图像处理 |

---

## 3. 系统架构

### 3.1 整体架构图

```mermaid
graph TB
    subgraph Client["客户端层"]
        Browser["浏览器"]
    end

    subgraph Frontend["前端应用 (React + Vite)"]
        App["App.tsx<br/>路由管理"]
        HomePage["HomePage<br/>项目列表"]
        ChatInterface["ChatInterface<br/>聊天界面"]
        ExcalidrawCanvas["ExcalidrawCanvas<br/>画板组件"]
        Model3DViewer["Model3DViewer<br/>3D查看器"]
    end

    subgraph Backend["后端服务 (FastAPI)"]
        Router["路由层<br/>chat.py"]
        AgentService["Agent服务<br/>agent_service.py"]
        StreamProcessor["流处理器<br/>stream_processor.py"]
        HistoryService["历史服务<br/>history_service.py"]

        subgraph Tools["工具层"]
            ImageTool["图片生成工具"]
            EditTool["图片编辑工具"]
            Model3DTool["3D模型工具"]
        end

        subgraph LLM["LLM层"]
            Factory["LLM工厂"]
            VolcanoProvider["火山引擎"]
            SiliconProvider["SiliconFlow"]
        end
    end

    subgraph External["外部API"]
        VolcanoAPI["火山引擎 Seedream"]
        TencentAPI["腾讯云 AI3D"]
    end

    subgraph Storage["存储层"]
        Images["images/<br/>图片存储"]
        Models["models/<br/>3D模型"]
        History["chat_history.json<br/>对话历史"]
    end

    Browser --> App
    App --> HomePage
    App --> ChatInterface
    ChatInterface --> ExcalidrawCanvas
    ChatInterface --> Model3DViewer

    ChatInterface -->|"HTTP/SSE"| Router
    Router --> AgentService
    AgentService --> StreamProcessor
    AgentService --> Tools
    AgentService --> LLM
    Router --> HistoryService

    ImageTool --> VolcanoAPI
    EditTool --> VolcanoAPI
    Model3DTool --> TencentAPI

    Factory --> VolcanoProvider
    Factory --> SiliconProvider

    HistoryService --> History
    ImageTool --> Images
    Model3DTool --> Models
```

### 3.2 项目目录结构

```
PolyStudio/
├── backend/                      # FastAPI 后端
│   ├── app/
│   │   ├── main.py               # 应用入口
│   │   ├── routers/
│   │   │   └── chat.py           # 聊天API路由
│   │   ├── services/
│   │   │   ├── agent_service.py  # Agent管理
│   │   │   ├── stream_processor.py # SSE流处理
│   │   │   └── history_service.py # 画布持久化
│   │   ├── tools/
│   │   │   ├── volcano_image_generation.py
│   │   │   ├── model_3d_generation.py
│   │   │   └── image_generation.py
│   │   ├── llm/
│   │   │   ├── factory.py
│   │   │   ├── base.py
│   │   │   ├── volcano.py
│   │   │   └── siliconflow.py
│   │   └── utils/
│   │       └── logger.py
│   ├── storage/
│   │   ├── images/
│   │   ├── models/
│   │   └── chat_history.json
│   ├── requirements.txt
│   └── env.example
│
├── frontend/                     # React 前端
│   ├── src/
│   │   ├── components/
│   │   │   ├── ChatInterface.tsx
│   │   │   ├── ExcalidrawCanvas.tsx
│   │   │   ├── Model3DViewer.tsx
│   │   │   └── HomePage.tsx
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── vite.config.ts
│   └── package.json
│
└── README.md
```

---

## 4. 前端架构

### 4.1 组件架构图

```mermaid
graph TB
    subgraph App["App.tsx"]
        Router["路由逻辑"]
        ThemeManager["主题管理"]
    end

    subgraph Pages["页面组件"]
        HomePage["HomePage<br/>项目列表页"]
        EditorPage["ChatInterface<br/>编辑器页"]
    end

    subgraph HomeComponents["首页组件"]
        ProjectList["项目列表"]
        ProjectCard["项目卡片"]
        SearchBar["搜索栏"]
        QuickStart["快速开始"]
    end

    subgraph EditorComponents["编辑器组件"]
        ChatPanel["聊天面板"]
        MessageList["消息列表"]
        InputArea["输入区域"]
        ToolCallDisplay["工具调用显示"]
    end

    subgraph CanvasComponents["画板组件"]
        ExcalidrawWrapper["ExcalidrawCanvas"]
        Excalidraw["Excalidraw编辑器"]
        ImageManager["图片管理"]
    end

    subgraph ViewerComponents["查看器组件"]
        Model3DViewer["Model3DViewer"]
        ThreeCanvas["Three.js Canvas"]
        OBJLoader["OBJ加载器"]
        GLBLoader["GLB加载器"]
    end

    App --> HomePage
    App --> EditorPage

    HomePage --> HomeComponents
    EditorPage --> ChatPanel
    EditorPage --> ExcalidrawWrapper

    ChatPanel --> MessageList
    ChatPanel --> InputArea
    MessageList --> ToolCallDisplay
    ToolCallDisplay --> Model3DViewer

    ExcalidrawWrapper --> Excalidraw
    ExcalidrawWrapper --> ImageManager

    Model3DViewer --> ThreeCanvas
    ThreeCanvas --> OBJLoader
    ThreeCanvas --> GLBLoader
```

### 4.2 状态管理流程

```mermaid
stateDiagram-v2
    [*] --> Idle: 初始化

    Idle --> Typing: 用户输入
    Typing --> Sending: 发送消息

    Sending --> Streaming: SSE连接建立

    state Streaming {
        [*] --> ReceivingDelta
        ReceivingDelta --> ReceivingToolCall: tool_call事件
        ReceivingToolCall --> ReceivingToolResult: tool_result事件
        ReceivingToolResult --> ReceivingDelta: 继续文本
        ReceivingDelta --> [*]: [DONE]事件
    }

    Streaming --> UpdateCanvas: 收到图片/3D模型
    UpdateCanvas --> Streaming

    Streaming --> Idle: 完成
    Streaming --> Error: 错误
    Error --> Idle: 重试
```

### 4.3 前端数据流

```mermaid
flowchart LR
    subgraph UserInput["用户输入"]
        Text["文本消息"]
        Image["上传图片"]
    end

    subgraph ChatInterface["ChatInterface状态"]
        Messages["messages[]"]
        CurrentMessage["当前消息"]
        ToolCalls["toolCalls[]"]
    end

    subgraph SSEHandler["SSE处理"]
        Delta["delta事件"]
        ToolCall["tool_call事件"]
        ToolResult["tool_result事件"]
    end

    subgraph Canvas["Excalidraw"]
        Elements["elements[]"]
        Files["files{}"]
    end

    subgraph API["后端API"]
        Chat["/api/chat"]
        Upload["/api/upload-image"]
        Save["/api/canvases"]
    end

    Text --> Chat
    Image --> Upload
    Upload --> Files

    Chat --> SSEHandler
    Delta --> CurrentMessage
    ToolCall --> ToolCalls
    ToolResult --> ToolCalls

    ToolResult -->|"图片URL"| Files
    ToolResult -->|"3D模型"| Model3DViewer

    Messages --> Save
    Elements --> Save
    Files --> Save
```

---

## 5. 后端架构

### 5.1 分层架构图

```mermaid
graph TB
    subgraph Presentation["表现层"]
        FastAPI["FastAPI Application"]
        CORS["CORS中间件"]
        Static["静态文件服务"]
    end

    subgraph Router["路由层"]
        ChatRouter["ChatRouter"]
        GetCanvases["GET /canvases"]
        PostCanvases["POST /canvases"]
        DeleteCanvas["DELETE /canvases/{id}"]
        UploadImage["POST /upload-image"]
        ChatEndpoint["POST /chat"]
    end

    subgraph Service["服务层"]
        AgentService["AgentService<br/>Agent创建与执行"]
        StreamProcessor["StreamProcessor<br/>SSE事件转换"]
        HistoryService["HistoryService<br/>数据持久化"]
    end

    subgraph Tool["工具层"]
        VolcanoImageTool["火山引擎图片生成"]
        VolcanoEditTool["火山引擎图片编辑"]
        Model3DTool["腾讯云3D生成"]
    end

    subgraph LLMLayer["LLM层"]
        LLMFactory["LLMFactory"]
        VolcanoLLM["VolcanoLLMProvider"]
        SiliconLLM["SiliconFlowLLMProvider"]
    end

    subgraph Infrastructure["基础设施层"]
        Logger["日志系统"]
        FileStorage["文件存储"]
        JSONStorage["JSON持久化"]
    end

    FastAPI --> Router
    Router --> Service
    Service --> Tool
    Service --> LLMLayer
    Service --> Infrastructure
    Tool --> Infrastructure
```

### 5.2 Agent架构

```mermaid
graph TB
    subgraph LangGraph["LangGraph Agent"]
        ReAct["ReAct架构"]

        subgraph Nodes["节点"]
            Think["思考节点<br/>LLM推理"]
            Act["行动节点<br/>工具调用"]
            Observe["观察节点<br/>结果处理"]
        end

        subgraph Tools["注册工具"]
            GenImage["generate_volcano_image_tool"]
            EditImage["edit_volcano_image_tool"]
            Gen3D["generate_3d_model_tool"]
        end
    end

    subgraph Flow["执行流程"]
        Input["用户输入"]
        Output["流式输出"]
    end

    Input --> Think
    Think -->|"需要工具"| Act
    Act --> Tools
    Tools --> Observe
    Observe --> Think
    Think -->|"完成"| Output
```

### 5.3 LLM工厂模式

```mermaid
classDiagram
    class BaseLLMProvider {
        <<abstract>>
        +api_key: str
        +model_name: str
        +create_model() BaseChatModel
    }

    class VolcanoLLMProvider {
        +base_url: str
        +thinking_enabled: bool
        +create_model() ChatOpenAI
    }

    class SiliconFlowLLMProvider {
        +base_url: str
        +create_model() ChatOpenAI
    }

    class LLMFactory {
        +create_llm(provider: str) BaseChatModel
    }

    class ChatOpenAI {
        +model: str
        +api_key: str
        +streaming: bool
    }

    BaseLLMProvider <|-- VolcanoLLMProvider
    BaseLLMProvider <|-- SiliconFlowLLMProvider
    LLMFactory ..> BaseLLMProvider : creates
    VolcanoLLMProvider ..> ChatOpenAI : returns
    SiliconFlowLLMProvider ..> ChatOpenAI : returns
```

---

## 6. 业务场景

### 6.1 用户使用场景

```mermaid
graph LR
    subgraph Users["用户类型"]
        Designer["设计师"]
        Developer["开发者"]
        Creator["内容创作者"]
    end

    subgraph Scenarios["使用场景"]
        ImageGen["AI图片生成"]
        ImageEdit["图片编辑"]
        Model3D["3D模型创建"]
        Whiteboard["白板协作"]
    end

    subgraph Outputs["输出成果"]
        Images["高清图片"]
        Models["3D模型文件"]
        Projects["项目文档"]
    end

    Designer --> ImageGen
    Designer --> ImageEdit
    Designer --> Model3D

    Developer --> Model3D
    Developer --> Whiteboard

    Creator --> ImageGen
    Creator --> Whiteboard

    ImageGen --> Images
    ImageEdit --> Images
    Model3D --> Models
    Whiteboard --> Projects
```

### 6.2 核心业务能力

```mermaid
mindmap
    root((PolyStudio))
        AI对话
            自然语言交互
            上下文理解
            意图识别
            流式响应
        图片生成
            文生图
            图生图
            图片编辑
            多尺寸支持
        3D模型
            文生3D
            图生3D
            OBJ格式
            GLB格式
        画板功能
            可视化编辑
            图片管理
            3D预览
            项目保存
        项目管理
            多项目支持
            历史记录
            搜索过滤
            缩略图预览
```

---

## 7. 业务流程

### 7.1 主业务流程

```mermaid
flowchart TB
    Start([开始]) --> OpenApp[打开应用]
    OpenApp --> HomePage{首页}

    HomePage -->|新建项目| CreateProject[创建新画布]
    HomePage -->|选择项目| OpenProject[打开已有项目]

    CreateProject --> Editor[进入编辑器]
    OpenProject --> Editor

    Editor --> UserAction{用户操作}

    UserAction -->|输入文字| SendMessage[发送消息]
    UserAction -->|上传图片| UploadImage[上传图片]
    UserAction -->|编辑画板| EditCanvas[编辑Excalidraw]
    UserAction -->|查看3D| View3D[打开3D查看器]

    SendMessage --> AIProcess[AI处理]
    UploadImage --> AIProcess

    AIProcess --> ToolDecision{需要工具?}

    ToolDecision -->|是| SelectTool{选择工具}
    ToolDecision -->|否| TextResponse[文本响应]

    SelectTool -->|图片生成| GenImage[生成图片]
    SelectTool -->|图片编辑| EditImage[编辑图片]
    SelectTool -->|3D生成| Gen3D[生成3D模型]

    GenImage --> InsertCanvas[插入画板]
    EditImage --> InsertCanvas
    Gen3D --> Show3D[显示3D预览]

    InsertCanvas --> SaveProject[保存项目]
    Show3D --> SaveProject
    TextResponse --> SaveProject
    EditCanvas --> SaveProject

    SaveProject --> UserAction

    UserAction -->|退出| End([结束])
```

### 7.2 图片生成流程

```mermaid
flowchart TB
    Start([用户请求生成图片]) --> ParseIntent[解析用户意图]
    ParseIntent --> ExtractParams[提取参数]

    ExtractParams --> HasImage{包含参考图?}

    HasImage -->|是| EditMode[编辑模式]
    HasImage -->|否| GenMode[生成模式]

    GenMode --> BuildPrompt[构建提示词]
    EditMode --> PrepareImage[准备源图片]
    PrepareImage --> BuildPrompt

    BuildPrompt --> ParseSize[解析尺寸]
    ParseSize --> CallAPI[调用火山引擎API]

    CallAPI --> Success{成功?}

    Success -->|是| DownloadImage[下载图片]
    Success -->|否| ReturnError[返回错误]

    DownloadImage --> NormalizeColor[sRGB归一化]
    NormalizeColor --> SaveLocal[保存到本地]
    SaveLocal --> ReturnResult[返回结果JSON]

    ReturnResult --> InsertCanvas[插入Excalidraw]
    InsertCanvas --> End([完成])

    ReturnError --> End
```

### 7.3 3D模型生成流程

```mermaid
flowchart TB
    Start([用户请求生成3D模型]) --> ParseMode{输入类型}

    ParseMode -->|仅文本| Text3D[文生3D]
    ParseMode -->|仅图片| Image3D[图生3D]
    ParseMode -->|文本+图片| Mixed3D[混合模式]

    Text3D --> PrepareRequest[准备API请求]
    Image3D --> PrepareImage[准备图片Base64]
    Mixed3D --> PrepareImage
    PrepareImage --> PrepareRequest

    PrepareRequest --> SubmitJob[提交任务]
    SubmitJob --> GetJobId[获取JobId]

    GetJobId --> PollStatus[轮询状态]

    PollStatus --> CheckStatus{任务状态}

    CheckStatus -->|处理中| Wait[等待5秒]
    Wait --> PollStatus

    CheckStatus -->|成功| DownloadModel[下载模型]
    CheckStatus -->|失败| ReturnError[返回错误]
    CheckStatus -->|超时| ReturnError

    DownloadModel --> CheckFormat{模型格式}

    CheckFormat -->|OBJ| ProcessOBJ[处理OBJ]
    CheckFormat -->|GLB| ProcessGLB[处理GLB]

    ProcessOBJ --> Unzip[解压ZIP]
    Unzip --> FixMTL[修复MTL路径]
    FixMTL --> SaveFiles[保存文件]

    ProcessGLB --> SaveFiles

    SaveFiles --> ReturnResult[返回结果JSON]
    ReturnResult --> Show3D[显示3D预览]
    Show3D --> End([完成])

    ReturnError --> End
```

---

## 8. 时序图

### 8.1 聊天请求完整时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant FE as 前端(React)
    participant BE as 后端(FastAPI)
    participant Agent as LangGraph Agent
    participant LLM as LLM服务
    participant Tool as 工具服务
    participant Storage as 存储

    U->>FE: 输入消息
    FE->>BE: POST /api/chat (SSE)

    BE->>Agent: 创建Agent
    Agent->>LLM: 发送消息

    loop 流式响应
        LLM-->>Agent: 文本chunk
        Agent-->>BE: delta事件
        BE-->>FE: SSE: {"type":"delta"}
        FE-->>U: 显示文本
    end

    alt 需要工具调用
        LLM-->>Agent: tool_call
        Agent-->>BE: tool_call事件
        BE-->>FE: SSE: {"type":"tool_call"}
        FE-->>U: 显示工具调用中

        Agent->>Tool: 执行工具
        Tool->>Storage: 保存结果
        Tool-->>Agent: 返回结果

        Agent-->>BE: tool_result事件
        BE-->>FE: SSE: {"type":"tool_result"}
        FE->>FE: 更新画板
        FE-->>U: 显示结果

        Agent->>LLM: 继续推理
    end

    BE-->>FE: SSE: [DONE]
    FE->>Storage: 保存项目
    FE-->>U: 完成
```

### 8.2 图片生成时序

```mermaid
sequenceDiagram
    autonumber
    participant Agent as LangGraph Agent
    participant Tool as ImageGenerationTool
    participant API as 火山引擎API
    participant FS as 文件系统

    Agent->>Tool: 调用generate_volcano_image_tool
    Note over Tool: 参数: prompt, size, num_images

    Tool->>Tool: 解析尺寸格式
    Tool->>API: POST /images/generations

    API-->>Tool: 返回图片URL

    Tool->>API: GET 图片URL
    API-->>Tool: 图片数据

    Tool->>Tool: sRGB颜色归一化
    Tool->>Tool: 格式转换(JPEG/PNG)
    Tool->>FS: 保存到 storage/images/

    Tool-->>Agent: 返回JSON结果
    Note over Agent: {image_url, local_path, ...}
```

### 8.3 3D模型生成时序

```mermaid
sequenceDiagram
    autonumber
    participant Agent as LangGraph Agent
    participant Tool as Model3DGenerationTool
    participant API as 腾讯云AI3D API
    participant FS as 文件系统

    Agent->>Tool: 调用generate_3d_model_tool
    Note over Tool: 参数: prompt/image_url, format

    alt 有图片输入
        Tool->>Tool: 图片转Base64
    end

    Tool->>API: POST /submit_job
    API-->>Tool: 返回JobId

    loop 轮询状态 (最长300秒)
        Tool->>API: GET /job_status/{job_id}
        API-->>Tool: 返回状态

        alt 处理中
            Tool->>Tool: 等待5秒
        else 成功
            Note over Tool: 跳出循环
        else 失败/超时
            Tool-->>Agent: 返回错误
        end
    end

    Tool->>API: GET 模型下载URL
    API-->>Tool: 模型文件数据

    alt OBJ格式
        Tool->>Tool: 解压ZIP
        Tool->>Tool: 修复MTL路径
    end

    Tool->>FS: 保存到 storage/models/
    Tool-->>Agent: 返回JSON结果
    Note over Agent: {model_url, format, mtl_url, ...}
```

### 8.4 项目保存时序

```mermaid
sequenceDiagram
    autonumber
    participant FE as 前端
    participant BE as 后端
    participant HS as HistoryService
    participant FS as 文件系统

    FE->>FE: 收集画布数据
    Note over FE: elements, files, messages

    FE->>BE: POST /api/canvases
    Note over BE: Canvas对象

    BE->>HS: save_canvas(canvas_data)

    HS->>FS: 读取 chat_history.json

    alt 文件损坏
        HS->>FS: 备份损坏文件
        HS->>HS: 初始化空数组
    end

    alt 已存在项目
        HS->>HS: 更新现有记录
    else 新项目
        HS->>HS: 插入到数组开头
    end

    HS->>FS: 写入 chat_history.json
    HS-->>BE: 返回保存的画布
    BE-->>FE: 返回响应
```

---

## 9. 数据模型

### 9.1 数据模型ER图

```mermaid
erDiagram
    Canvas {
        string id PK "UUID"
        string name "项目名称"
        float createdAt "创建时间戳"
        json data "Excalidraw数据"
        array images "旧版图片(兼容)"
    }

    Message {
        string role "user/assistant"
        string content "文本内容"
        string postToolContent "工具后文本"
        array imageUrls "用户上传图片"
    }

    ToolCall {
        string id PK "工具调用ID"
        string name "工具名称"
        json arguments "工具参数"
        string status "executing/done"
        json result "执行结果"
        string imageUrl "生成的图片"
        string modelUrl "生成的3D模型"
        string modelFormat "obj/glb"
    }

    ExcalidrawData {
        array elements "画板元素"
        json appState "编辑器状态"
        json files "图片文件映射"
    }

    ExcalidrawFile {
        string id PK "文件ID"
        string dataURL "Base64数据"
        string mimeType "MIME类型"
        number created "创建时间"
    }

    Canvas ||--o{ Message : contains
    Message ||--o{ ToolCall : includes
    Canvas ||--o| ExcalidrawData : has
    ExcalidrawData ||--o{ ExcalidrawFile : contains
```

### 9.2 Canvas数据模型

```typescript
interface Canvas {
    id: string;                    // UUID，项目唯一标识
    name: string;                  // 项目名称
    createdAt: number;             // Unix时间戳
    images?: LegacyImage[];        // 旧版图片列表（向后兼容）
    data?: ExcalidrawCanvasData;   // Excalidraw数据
    messages: Message[];           // 对话消息历史
}
```

### 9.3 Message数据模型

```typescript
interface Message {
    role: 'user' | 'assistant';
    content: string;               // 主文本内容
    postToolContent?: string;      // 工具调用后的追加文本
    toolCalls?: ToolCall[];        // 包含的工具调用
    imageUrls?: string[];          // 用户上传的图片URL列表
}

interface ToolCall {
    id: string;                    // tool_call_id
    name: string;                  // 工具名称
    arguments: Record<string, any>;// 工具参数
    status: 'executing' | 'done';  // 执行状态
    result?: any;                  // 执行结果
    imageUrl?: string;             // 生成的图片URL
    modelUrl?: string;             // 生成的3D模型URL
    modelFormat?: 'obj' | 'glb';   // 模型格式
}
```

### 9.4 3D模型输出结构

```json
{
    "model_url": "/storage/models/20250122_abc123/model.obj",
    "local_path": "/path/to/model.obj",
    "format": "obj",
    "mtl_url": "/storage/models/20250122_abc123/model.mtl",
    "texture_url": "/storage/models/20250122_abc123/texture.png",
    "preview_url": "/storage/models/20250122_abc123/preview.png",
    "job_id": "xxx-job-id",
    "source_image": "/storage/images/upload_xxx.jpg",
    "message": "已为您生成3D模型"
}
```

---

## 10. API设计

### 10.1 API接口总览

```mermaid
graph LR
    subgraph REST["REST API"]
        GET1["GET /api/canvases"]
        POST1["POST /api/canvases"]
        DELETE1["DELETE /api/canvases/{id}"]
        POST2["POST /api/upload-image"]
    end

    subgraph SSE["SSE API"]
        POST3["POST /api/chat"]
    end

    subgraph Static["静态资源"]
        Images["/storage/images/*"]
        Models["/storage/models/*"]
    end
```

### 10.2 API接口详情

| 方法 | 端点 | 请求体 | 响应 | 说明 |
|------|------|--------|------|------|
| GET | `/api/canvases` | - | `Canvas[]` | 获取所有项目 |
| POST | `/api/canvases` | `Canvas` | `Canvas` | 创建/更新项目 |
| DELETE | `/api/canvases/{id}` | - | `{success: true}` | 删除项目 |
| POST | `/api/upload-image` | `FormData` | `{url, filename}` | 上传图片 |
| POST | `/api/chat` | `ChatRequest` | `SSE Stream` | 聊天（流式） |

### 10.3 ChatRequest Schema

```typescript
interface ChatRequest {
    message: string;               // 用户新消息
    messages: Array<{              // 历史消息
        role: 'user' | 'assistant';
        content: string;
        toolCalls?: ToolCall[];
        postToolContent?: string;
        imageUrls?: string[];
    }>;
    session_id?: string;           // 可选会话ID
}
```

### 10.4 SSE事件格式

```mermaid
graph TB
    subgraph Events["SSE事件类型"]
        Delta["delta<br/>文本增量"]
        ToolCall["tool_call<br/>工具调用"]
        ToolResult["tool_result<br/>工具结果"]
        Error["error<br/>错误"]
        Done["[DONE]<br/>完成"]
    end
```

**事件示例**：

```javascript
// 文本增量
data: {"type":"delta","content":"正在生成..."}

// 工具调用
data: {"type":"tool_call","id":"call_xxx","name":"generate_volcano_image_tool","arguments":{"prompt":"...","size":"1:1"}}

// 工具结果
data: {"type":"tool_result","tool_call_id":"call_xxx","content":"{\"image_url\":\"/storage/images/xxx.jpg\"}"}

// 错误
data: {"type":"error","error":"API调用失败"}

// 完成
data: [DONE]
```

---

## 11. 设计模式

### 11.1 使用的设计模式

```mermaid
graph TB
    subgraph Patterns["设计模式"]
        Factory["工厂模式<br/>LLM Factory"]
        Strategy["策略模式<br/>LLM Providers"]
        Adapter["适配器模式<br/>Stream Processor"]
        Repository["仓储模式<br/>History Service"]
        Singleton["单例模式<br/>Service Instances"]
    end

    subgraph Usage["应用位置"]
        F1["llm/factory.py"]
        F2["llm/base.py + 实现类"]
        F3["stream_processor.py"]
        F4["history_service.py"]
        F5["全局服务实例"]
    end

    Factory --> F1
    Strategy --> F2
    Adapter --> F3
    Repository --> F4
    Singleton --> F5
```

### 11.2 工厂模式类图

```mermaid
classDiagram
    class LLMFactory {
        <<factory>>
        +create_llm(provider: str): BaseChatModel
    }

    class BaseLLMProvider {
        <<interface>>
        +api_key: str
        +model_name: str
        +create_model(): BaseChatModel
    }

    class VolcanoLLMProvider {
        +base_url: str
        +thinking_enabled: bool
        +create_model(): ChatOpenAI
    }

    class SiliconFlowLLMProvider {
        +base_url: str
        +create_model(): ChatOpenAI
    }

    LLMFactory ..> BaseLLMProvider: creates
    BaseLLMProvider <|.. VolcanoLLMProvider
    BaseLLMProvider <|.. SiliconFlowLLMProvider
```

### 11.3 适配器模式 - StreamProcessor

```mermaid
classDiagram
    class LangGraphOutput {
        <<interface>>
        +chunks: AsyncIterator
    }

    class StreamProcessor {
        +session_id: str
        +process_stream(agent, messages): AsyncGenerator
        -_convert_messages(messages): List
        -_process_chunk(chunk): SSEEvent
    }

    class SSEEvent {
        +type: string
        +content: any
        +to_json(): string
    }

    LangGraphOutput <.. StreamProcessor: adapts
    StreamProcessor ..> SSEEvent: produces
```

---

## 附录

### A. 环境变量配置

```bash
# LLM配置
LLM_PROVIDER=volcano|siliconflow
VOLCANO_API_KEY=xxx
VOLCANO_MODEL_NAME=doubao-seed-1-6-251015
VOLCANO_THINKING_ENABLED=true|false

# 图片生成
VOLCANO_IMAGE_MODEL=seedream-4.5
VOLCANO_EDIT_MODEL=seedream-4.5

# 3D生成
TENCENT_AI3D_API_KEY=xxx
TENCENT_AI3D_BASE_URL=https://api.ai3d.cloud.tencent.com

# 其他
BASE_URL=http://localhost:8000
RECURSION_LIMIT=200
LOG_LEVEL=INFO
MOCK_MODE=false
```

### B. 启动命令

**后端**:
```bash
cd backend
pip install -r requirements.txt
./start.sh
# 或: python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

**前端**:
```bash
cd frontend
npm install
npm run dev
```

### C. 技术亮点总结

| 特性 | 说明 |
|------|------|
| 真正的流式输出 | SSE协议，立即发送，不缓冲 |
| 多模态支持 | 文本、图片、3D模型无缝集成 |
| 灵活的LLM支持 | 工厂模式支持多种LLM提供商 |
| Agent自主决策 | ReAct架构，自动选择合适工具 |
| 本地持久化 | 图片和模型保存到本地，避免URL过期 |
| 颜色一致性 | sRGB归一化处理 |
| 错误恢复 | 自动备份损坏文件 |

---

*文档生成时间: 2025年1月22日*
