# Gateway

**多模型 AI API 统一接入、智能调度与企业级资产管理网关。**

Gateway 将 OpenAI、Claude、Gemini、DeepSeek、Azure、AWS Bedrock 等主流大模型接口聚合为统一的 OpenAI 兼容入口，提供 API Key 统一分发、精细化额度计费、渠道负载均衡与容灾、多维度限流审计以及可视化管理控制台，帮助个人开发者与团队以更低成本、更高可用性地集中管理与调用各类大模型服务。

---

## 系统架构

```mermaid
flowchart LR
    C["客户端 / SDK / AI 应用"] -->|"OpenAI 兼容接口 & Web 控制台"| M["Gateway 网关核心 (Go / Gin)"]
    subgraph M["Gateway 网关核心"]
        A["鉴权与 Casbin RBAC"]
        R["限流与合规审计"]
        S["渠道调度与协议转换 (relaykit)"]
        B["Token 估算与计费引擎 (tokenkit)"]
        P["JS 异步任务插件引擎 (pluginkit / moejs)"]
    end
    M -->|"模型推理转发"| U["上游大模型渠道 (OpenAI / Claude / Gemini / DeepSeek / 本地模型)"]
    M -->|"元数据 / 额度 / 日志"| DB[("PostgreSQL / MySQL / SQLite / ClickHouse")]
    M -->|"缓存 / 限流计数 / 亲和性"| RD[("Redis")]
```

---

## 核心请求链路

```mermaid
sequenceDiagram
    participant Client as 客户端应用
    participant Auth as 鉴权与限流中间件
    participant Router as 渠道调度与协议适配
    participant Upstream as 上游大模型服务
    participant Billing as 计费与日志引擎

    Client->>Auth: POST /v1/chat/completions (Bearer Token)
    Auth->>Auth: 校验 API Key、权限分组与 RPM/额度限流
    Auth->>Router: 放行请求并计算可用渠道权重
    Router->>Upstream: 协议转换并转发请求 (支持 SSE 流式)
    Upstream-->>Router: 返回流式 Chunk / 完整响应
    Router-->>Client: 实时透传响应流
    Router->>Billing: 异步结算 Token 消耗、扣减额度并写入审计日志
```

---

## 核心功能特性

- **多模型统一协议网关**
  - 统一兼容 OpenAI Chat Completions / Responses / Embeddings / Audio / Image 等接口规范，业务侧零改造成本切换底层大模型。
  - 基于独立的协议转换层（`relaykit`）与 Token 估算层（`tokenkit`），精准适配流式输出（SSE）与多模态计费。
- **智能渠道调度与高可用**
  - 支持渠道权重分配、多 Key 轮询、失败自动重试与降级策略，保障上游波动时的服务连续性。
  - 支持会话亲和性（Channel Affinity）与模型名称重定向映射。
- **精细化鉴权与多维限流**
  - 内置浏览器会话、API Token、OAuth/OIDC、WebAuthn/Passkey、TOTP 双因素认证与 Casbin RBAC 权限控制。
  - 支持用户级、令牌级与模型级的频率/并发/额度限流，并记录完整调用日志与操作审计。
- **插件化异步任务扩展**
  - 内置基于 `moejs` 沙箱的 JavaScript 任务插件系统（`pluginkit`），支持内容审核、请求脱敏、参数覆写及视频/图像/音频等异步生成任务轮询与结算。
- **现代化管理控制台与设计系统**
  - 基于 React 19 + TypeScript + Tailwind CSS 4 构建，提供数据看板、用量分析、在线 Playground、模型价格表与系统配置。
  - 内置多套主题预设，支持浅色/深色双模式、首屏零闪烁加载及 7 国语言国际化切换。

---

## 技术栈

| 模块 | 技术选型 |
| :--- | :--- |
| **后端服务** | Go · Gin · GORM v2 · Casbin · go-i18n |
| **数据与缓存** | PostgreSQL · MySQL · SQLite · ClickHouse（日志库）· Redis |
| **前端控制台** | React 19 · TypeScript · Rsbuild 2 · TanStack Router / Query / Table · Zustand · Tailwind CSS 4 |
| **工程与部署** | Bun · Vitest · Oxlint · Docker Compose |

---

## 快速开始

### 1. 启动后端与基础设施（Docker）

> 提示：`docker-compose.local.yml` 仅用于本地开发与演示；生产环境部署请务必修改默认数据库密码与 `SESSION_SECRET`。

```powershell
docker compose -f docker-compose.local.yml up -d
```

停止容器：

```powershell
docker compose -f docker-compose.local.yml down
```

### 2. 启动前端开发服务

```powershell
cd web
bun install --frozen-lockfile
bun run dev -- --host 0.0.0.0 --port 5173
```

启动后访问 `http://localhost:5173`（开发服务器会自动将 `/api` 请求代理至 `http://localhost:3000`）。

---

## 项目目录结构

```text
gateway/
├── common/                  # 通用配置、常量、JSON 安全封装与工具库
├── controller/              # 管理端与业务接口控制器
├── middleware/              # 鉴权、限流、审计与代理中间件
├── model/                   # GORM 数据模型与多数据库兼容层
├── relay/                   # 上游模型协议转发与渠道适配器
├── relaykit/                # 独立协议 DTO 与转换模块
├── tokenkit/                # 独立文本与图像 Token 估算模块
├── pluginkit/               # 插件契约与 moejs 运行时模块
├── plugins/                 # 内置 JavaScript 任务与拦截插件
├── router/                  # 路由注册
├── service/                 # 计费、渠道调度、权限与会话服务
├── web/                     # React 19 + Tailwind CSS 4 前端控制台
├── docker-compose.local.yml # 本地全栈开发编排
└── Dockerfile               # 多阶段生产镜像构建
```

---

## 开源协议

本项目遵循 [AGPL-3.0 License](LICENSE) 开源协议，相关版权与第三方许可声明请参阅 [NOTICE](NOTICE) 与 [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md)。
