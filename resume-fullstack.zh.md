# Saki

**求职意向:** Python 全栈开发

北京 · 000-000-0000 · demo@example.com · 到岗: 一周内

[GitHub](https://github.com/Christinaper)

## 个人概述

前端开发背景，现在用 Python 做后端，用 React + TypeScript 做前端，一个人把接口、数据和页面做通。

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
- **前端:** TypeScript、React、HTML / CSS / JavaScript
- **工具:** Linux / WSL2、Git / GitHub、AI 编程工具

## 工作经历

### 示例科技有限公司 · 前端开发 (2023.09 - 2024.09)

- 使用 React 开发产品页面与交互组件，完成 API 对接及业务功能实现。

### 兼职项目 / 内容团队 · 视频号内容运营协助 (待补充)

- 负责教师个人 IP 视频号的短视频内容发布，配合账号运营安排完成内容分发。
- 参与 AIGC / Code-driven 视频内容的发布运营，熟悉视频号内容发布流程。
- 根据既定推广方案执行直播加热操作，协助账号获取付费流量。

## 教育背景

**示例大学** · 通信工程 · 本科 (2019.09 - 2023.06)
