### MCPFlexServe

项目是一个统一管理MCP Server的平台。在实际开发中，我们往往需要多个MCP Server，比如面向github、面向搜索等等。
启动多个MCP服务通常在client端需要根据情况连接不同的Server。本项目通过FastAPI统一挂载多个MCP服务，实现MCP服务的集中式管理。
同时为了职责分明、分层解耦和扩展性方面的要求。整体架构设计如下：

| 架构分层         | 核心职责                                                     | 技术选型（示例）                            |
| ---------------- | ------------------------------------------------------------ | ------------------------------------------- |
| **网关层**       | 统一入口：路由转发、认证授权、限流熔断、日志追踪、协议转换（HTTP/MCP） | FastAPI + Uvicorn + Redis（限流）           |
| **服务注册中心** | 服务治理核心：服务注册、心跳检测、元数据管理、服务发现（给网关 / 客户端） | FastAPI + SQLAlchemy（存储） + 定时任务     |
| **业务服务层**   | 具体业务实现：MCP 协议的业务服务（数学、天气等），独立部署、可横向扩容 | FastAPI + MCP SDK + 业务逻辑模块            |
| **数据层**       | 数据存储：配置数据、业务数据、日志数据，区分 “配置存储” 和 “业务存储” | PostgreSQL（结构化） + Redis（缓存 / 状态） |
| **基础设施层**   | 运维支撑：监控告警、日志收集、链路追踪、配置中心、容器编排   | Prometheus + Grafana + ELK + Docker         |

### 项目结构
```textmcp-middleware-project/
├── base/                  # 基础模块（MCP服务基类、通用工具）
│   ├── mcp_service_base.py
│   └── utils/             # 通用工具（日志、ID生成、配置）
├── service-registry/      # 服务注册中心
│   ├── api/               # 接口
│   ├── models/            # 数据模型
│   ├── db/                # 数据库连接
│   ├── tasks/             # 定时任务（健康检查）
│   ├── Dockerfile
│   └── main.py
├── gateway/               # 网关层
│   ├── api/               # 网关接口
│   ├── utils/             # 网关工具（认证、限流）
│   ├── Dockerfile
│   └── main.py
├── services/              # 业务服务目录
│   ├── math_service/      # 数学服务
│   │   ├── Dockerfile
│   │   └── main.py
│   └── weather_service/   # 天气服务
│       ├── Dockerfile
│       └── main.py
├── client/                # 通用客户端
│   └── mcp_client.py
├── docker-compose.yml     # 部署配置
└── README.md              # 项目文档
```