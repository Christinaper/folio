# 作品集 · Saki

四个个人项目，每个只写做过、能核对的事。

## harness-lab：Agent 运行框架 (个人项目)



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

- model: deepseek-v4-flash
- size: 约 350 行
- log: 先写 JSONL 再执行
- sandbox: bubblewrap，自检失败即拒绝

## Engineering Notes：个人工程手册 (个人项目)

一个给自己学习和追踪进度的站点，也是练习后端的载体：每个技术点先在项目里做出来，再用站点里的时序图和代码走读拆一遍。

- 前端：React + TypeScript + MDX，内容用 frontmatter 管理，时序图可以点到对应代码行
- 后端：FastAPI + Pydantic + sqlite3，接口有 10 个 pytest 用例，覆盖校验、幂等写入和重启后数据仍在
- 复现并记录了一次“改字段后旧库不迁移”的故障：连接泄漏导致数据库被锁，之后抽出统一的连接和事务管理

Stack: React 19, TypeScript, MDX, Vite, FastAPI, SQLite, pytest

- tests: 10 个 pytest 用例
- api: PUT /progress · POST /checkins · GET /status
- storage: SQLite 单文件

## EnClub：AI 英语口语短视频账号 (个人项目 · 小红书)

一个情景英语口语的竖屏短视频账号。选题、脚本、视频制作到发布都由我一个人完成，视频用代码驱动生成，AI 生成的素材作补充。

- 独立负责账号定位、选题、脚本、视频制作与发布
- 用代码驱动制作视频，AI 生成素材作为补充

Stack: HTML, SVG, AI 素材

- platform: 小红书
- format: 竖屏情景口语

## Confettia：Discord AI 机器人 (个人项目)

借助 AI 编程工具开发并部署的私有 Discord AI 助手，带对话记忆和知识库检索。

- 开发并部署私有 Discord AI 助手，包含对话记忆与知识库检索
- 熟悉 Discord 的服务器、权限与机器人交互方式，理解 LLM 产品的能力与限制

Stack: Python, Discord, LLM

- platform: Discord

## EnClub 视频

- venom: https://christinaper.github.io/folio/videos/venom.mp4 (9:16, 2026-11, 1:14) venom
- Spotify Wrapped: https://christinaper.github.io/folio/videos/listen.mp4 (9:16, 2026-11, 2:17) Spotify Wrapped
