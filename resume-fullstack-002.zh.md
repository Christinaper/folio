# Saki

**求职意向:** 全栈开发

北京 · 000-000-0000 · demo@example.com · 到岗: 一周内

[GitHub](https://github.com/Christinaper)

## 个人概述

具备 Web 应用开发与独立项目交付经验，拥有 React, TypeScript 前端开发背景，同时具备 Python 应用开发、数据库存储、API 集成和 Linux 部署实践。能够理解业务需求并将其转化为可运行的软件功能，具备跨前后端协作和独立排查问题的能力。


## 项目

### harness-lab：Agent 运行框架 (个人项目)

- 从零实现 Agent Loop，构建模型请求、工具调用、结果反馈及下一轮执行的基本闭环。
- 实现 Shell 工具调用及人工审批机制，对工具执行设置明确的权限边界。
- 通过子进程隔离 API Key，避免模型调用凭证暴露在工具执行环境。
- 设计 JSONL 执行日志，采用执行前记录策略，保留工具调用和执行过程。
- 实现命令超时处理，并在超时后终止整个进程组。
- 将工具错误和非法参数转换为模型可观察的执行结果，避免单次工具失败导致整个 Agent 崩溃。
- 基于 bubblewrap 构建命令沙箱，限制文件系统写入、网络访问和环境变量。
- 使用 12 项确定性探针验证沙箱隔离边界，并记录实际行为与预期之间的差异。
- 开展上下文截断和沙箱信息披露实验，分析执行框架设计对模型行为的影响。

Stack: Python, DeepSeek API, bubblewrap, JSONL

## 技能

- **后端:** Python、FastAPI、Pydantic、sqlite3、pytest
- **前端:** React、JavaScript、TypeScript、Vue、TailwindCSS
- **部署:** Linux、WSL2、systemd、Git

## 工作经历

### 科润数据 · 前端开发 (2023.09 - 2024.08)

- 使用 React 开发产品页面与交互组件，完成 API 对接及业务功能实现。

### Galavani Capital · Python (2024.08 - 2025.06)

- 使用 Python、FastAPI 开发业务服务，按照分层架构组织 API 路由、业务逻辑及数据访问代码，提升模块可维护性。
- 基于 PostgreSQL 和 SQLAlchemy 实现数据模型、关联查询及事务处理，优化常用业务查询。
- 使用 Redis 缓存高频访问数据，减少数据库重复查询，改善接口响应性能。
- 使用 Celery 实现异步任务处理，将耗时操作从 HTTP 请求中分离，支持任务调度及失败重试。
- 使用 Docker 容器化应用，通过 Linux 环境部署和日志排查维护服务运行。
- 使用 Pytest、HTTPX 编写接口测试，覆盖核心业务逻辑、请求校验及异常场景。

## 教育背景

**示例大学** · 通信工程 · 本科 (2019.09 - 2023.06)
