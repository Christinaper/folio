# Saki

**求职意向:** Python 全栈开发

北京 · 000-000-0000 · demo@example.com · 到岗: 一周内

[GitHub](https://github.com/Christinaper)

## 个人概述

具备 Web 应用开发与独立项目交付经验，拥有 React、JavaScript、TypeScript 前端开发背景，同时具备 Python 应用开发、数据库存储、API 集成和 Linux 部署实践。能够理解业务需求并将其转化为可运行的软件功能，具备跨前后端协作和独立排查问题的能力。

- 用 FastAPI + sqlite3 写接口，配 10 个 pytest 用例，覆盖校验、幂等写入和重启后数据仍在
- 遇到问题先复现再改：复现并记录了一次改字段后旧库不迁移、连接泄漏锁死数据库的故障
- 前端用 React + TypeScript + MDX，能读英文技术文档，中英双语

## 项目

### Engineering Notes：个人工程手册 (个人项目)

- 前端：React + TypeScript + MDX，内容用 frontmatter 管理，时序图可以点到对应代码行
- 后端：FastAPI + Pydantic + sqlite3，接口有 10 个 pytest 用例，覆盖校验、幂等写入和重启后数据仍在
- 复现并记录了一次“改字段后旧库不迁移”的故障：连接泄漏导致数据库被锁，之后抽出统一的连接和事务管理

Stack: React 19, TypeScript, MDX, Vite, FastAPI, SQLite, pytest

### harness-lab：Agent 运行框架 (个人项目)

- 实现工具调用循环：模型提出调用，代码执行，结果作为观察回到下一轮
- 权限判断写在代码里，不交给提示词；先把动作写进 JSONL 日志再执行
- 工具出错或参数不合法时转成观察返回给模型，不让循环崩掉；超时按进程组整体终止
- 输出超长时保留头尾截断；统计每轮用量；命令放进 bubblewrap 沙箱，沙箱自检失败就拒绝运行

Stack: Python, DeepSeek API, bubblewrap, JSONL

### Confettia：Discord AI 机器人 (个人项目)

- 开发并部署私有 Discord AI 助手，包含对话记忆与知识库检索
- 熟悉 Discord 的服务器、权限与机器人交互方式，理解 LLM 产品的能力与限制

Stack: Python, Discord, LLM

## 技能

- **后端:** Python、FastAPI、Pydantic、sqlite3、pytest
- **前端:** React、JavaScript、TypeScript、Vue、TailwindCSS
- **:** Linux、WSL2、systemd、Git

## 工作经历

### 示例科技有限公司 · 前端开发 (2023.09 - 2024.09)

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
