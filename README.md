# Hi, I'm Ethan 👋

Building AI tools and personal automation with Muse and Codex.
用 AI 工具（Muse、Codex）构建个人自动化项目。

下面是我开源项目的总目录。多数项目是脱敏后的公开复刻版（使用合成/示例数据），采用 MIT 许可证，下载即可运行或照着复刻。

Below is an index of my open-source projects. Most are sanitized public editions (synthetic/example data), MIT licensed, and runnable or reproducible from the repo alone.

---

## 🤖 与 Muse 一起做的项目 · Built with Muse

- [muse-gemini-connector](https://github.com/ethanShen1017/muse-gemini-connector) — Gemini API 独立调用脚本（环境变量读密钥）· Standalone Gemini API connector CLI
- [muse-glm-connector](https://github.com/ethanShen1017/muse-glm-connector) — GLM（智谱）API 独立调用脚本 · Standalone GLM (Zhipu) API connector CLI
- [muse-wechat-bridge-setup](https://github.com/ethanShen1017/muse-wechat-bridge-setup) — 微信 iLink 桥接部署指南与饮食/记账自动化工作流 · WeChat iLink bridge deployment guide and automation workflows
- [muse-nutrition-tracker](https://github.com/ethanShen1017/muse-nutrition-tracker) — 饮食营养记录空间设计规格（AI 估算卡路里与三大营养素）· Design spec for a nutrition tracking space
- [muse-duo-bookkeeping](https://github.com/ethanShen1017/muse-duo-bookkeeping) — 双人记账空间设计规格（微信/支付宝快速记账）· Design spec for a two-person bookkeeping space
- [muse-model-workbench](https://github.com/ethanShen1017/muse-model-workbench) — 多模型工作台设计规格（Muse / Gemini / GLM 分工协作）· Design spec for a multi-model workbench

## 💬 聊天与消息 · Chat & Messaging

- [chat-recall](https://github.com/ethanShen1017/chat-recall) — SQLite 群聊归档与双语检索，私密查询带实时成员校验 · SQLite group archive and bilingual retrieval
- [chat-reminders](https://github.com/ethanShen1017/chat-reminders) — 会话级提醒管理：幂等创建、版本校验、日历例外 · Conversation-scoped reminder management
- [chat-attachments](https://github.com/ethanShen1017/chat-attachments) — 附件收件箱与 Excel 往返处理，含本地音频/文档检查 · Scoped attachment inbox and Excel round trips
- [channel-onboarding](https://github.com/ethanShen1017/channel-onboarding) — 多账号消息接入演练：连接恢复与渠道隔离 · Multi-account messaging setup rehearsal
- [response-escalation](https://github.com/ethanShen1017/response-escalation) — 紧急消息升级回放：回复时限、安静时段、呼叫预算 · Urgent message escalation replay
- [session-alerts](https://github.com/ethanShen1017/session-alerts) — 会话监控：挑战通知、安静恢复、超时与投递退避 · Session monitoring with durable delivery backoff
- [session-policy](https://github.com/ethanShen1017/session-policy) — 所有者范围的会话恢复与手动验证边界模拟 · Owner-scoped session recovery simulation

## 📰 信息处理与研究 · Information & Research

- [article-reader](https://github.com/ethanShen1017/article-reader) — 本地文章/文档审阅准备：证据检查与离线文本提取 · Local article review with offline text extraction
- [digest-ingest](https://github.com/ethanShen1017/digest-ingest) — 增量摘要摄取、去重与共享证据匹配 · Incremental digest ingestion and deduplication
- [digest-ranker](https://github.com/ethanShen1017/digest-ranker) — 个性化摘要排序：延迟反馈与位置特征 · Personalized digest ranking
- [research-curation](https://github.com/ethanShen1017/research-curation) — 可审计的摘录审阅队列（本地笔记、引用回复、导出归档）· Auditable excerpt review queue
- [highlight-replay](https://github.com/ethanShen1017/highlight-replay) — 编辑器高亮选区回放与时间感知评分 · Highlight selection replay with time-aware scoring
- [transcript-pipeline](https://github.com/ethanShen1017/transcript-pipeline) — 可恢复的转写与翻译流水线（语音笔记、播客、视频字幕）· Resumable transcription and translation pipeline

## 🛠️ 工具与工作流 · Tools & Workflows

- [shopping-workflows](https://github.com/ethanShen1017/shopping-workflows) — 离线购物工作流：范围购物车、配送检查、金额确认 · Offline shopping workflows with simulated receipts
- [migration-audit](https://github.com/ethanShen1017/migration-audit) — 本地迁移清单比对：内容摘要、SQLite 检查、缺失文件证据 · Migration inventory audit with content digests
- [feedback-gates](https://github.com/ethanShen1017/feedback-gates) — 反馈证据审计与有界自适应策略评估 · Feedback evidence audit and policy gates
- [deal-evidence](https://github.com/ethanShen1017/deal-evidence) — 融资事件两阶段核查，区分报道金额与已验证证据 · Funding event claim review
- [model-ops](https://github.com/ethanShen1017/model-ops) — 离线模型路由、上下文预算、故障回退与事故报告 · Offline model routing and fallback decisions
- [usage-benchmark](https://github.com/ethanShen1017/usage-benchmark) — 工作负载级 token 用量、成本与延迟测量 · Token usage, cost and latency benchmark
- [trajectory-prediction](https://github.com/ethanShen1017/trajectory-prediction) — 合成轨迹上的 2D/3D 运动预测对比 · 2D/3D motion forecast comparison
- [operations-dashboard](https://github.com/ethanShen1017/operations-dashboard) — 本地服务健康报告，明确显示过期、不可用与降级状态 · Local service health report with stale/unavailable/degraded states
- [instance-control](https://github.com/ethanShen1017/instance-control) — 用模拟云后端演练实例生命周期请求与审计决策 · Scoped instance lifecycle rehearsal with a simulated cloud backend
- [hiring-signals](https://github.com/ethanShen1017/hiring-signals) — 从带日期快照追踪招聘帖生命周期、覆盖缺口与证据 · Job posting lifecycle and hiring evidence tracking
- [document-handoff](https://github.com/ethanShen1017/document-handoff) — 本地演练文档交接、回读、归档校验与读者索引 · Scoped document handoff and archive verification rehearsal
- [engineering-projects](https://github.com/ethanShen1017/engineering-projects) — 双语项目指南：独立仓库、开发笔记、测试命令与发布边界 · Bilingual project guide with development notes and test commands

---

每个仓库的 README 都写明了运行方式；代码项目基本只用标准库，下载即可运行。空间类项目为设计规格文档，可照着复刻。

Each repo's README documents how to run it. Code projects mostly use only the standard library; space projects are design specs you can rebuild from.
