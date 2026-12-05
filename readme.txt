请基于以下上下文继续帮我落地一个本地 RAG 项目。先不要重复解释，等我贴出完整 mock data 项目结构后，按这份方案改字段映射并开始写脚本。

【目标】
在公司电脑上，用全本地、无 API、无 token 的方案，搭一个 RAG 知识库 + Chatbot，给领导查询“每个人每天做了什么”。数据来自 Microsoft 365 mock data：Teams chat、Calendar、Outlook、Teams meeting transcript。知识库还包括背景知识：project task、PPT、Teams folder。
项目设定：只有一个项目，4 个 milestone，10 个人；UI 前端已写完，当前重点是后端/集成/测试；需要按人按天总结工作内容。

【硬约束】
- 数据安全优先：所有解析、嵌入、生成都在本机完成，数据不出本机。
- 不使用任何云端 API / API key。
- 生成模型：Qwen2.5-1.5B-Instruct GGUF Q4_K_M，通过 llama.cpp 本地推理。
- 嵌入模型：Xenova/all-MiniLM-L6-v2（ONNX，约 22MB），由 RAGMill 默认使用。
- 向量库：RAGMill + SQLite，两个独立库：digest.db（事实层）、ontology.db（背景层）。
- 格式统一：采用方案 B，所有进入背景层的 pptx/docx/pdf 先用 rust-markdown-transformer 转成 Markdown，kb_ontology/ 只放 .md；PPT 每页标题映射为 ##。
- 不要直接 pip install ragmill[chat]；llama-cpp-python 用 CPU 预编译 wheel 安装。

【Pipeline 总览】
Stage 0 配置：person_master.json（10人身份主表）、milestones.json（4个milestone及关键词）、project_context.md（项目背景，注明UI前端已完成）。
Stage 1 原始加载与规范化：读取 mock JSON，统一 record schema；HTML 转纯文本；时间解析到 Asia/Shanghai，生成 work_date。
Stage 2 分来源清洗：
- Teams chat：丢系统消息、纯表情/“收到/谢谢”短消息；同 chat 连续同发送者短消息合并；保留 reply 标记；纯 URL 只留域名。
- Calendar：丢 isPrivate、OutOfOffice/Focus/Lunch、无参会人的全天事件；重复事件去重；参会人<2且不含 milestone 关键词的降权。
- Outlook：丢 no-reply/notification 发件人、自动回复/退信、订阅邮件；同 conversationId 保留首封完整正文+后续 bodyPreview；正文只有签名丢弃。
- Transcript：丢寒暄短句；同 speaker 连续发言合并；会议<5分钟且发言<3条整场丢弃；保留 meetingSubject 和参会人。
Stage 3 身份映射：email/displayName/alias → person_id；匹配失败进 unmapped.log；跨天记录按消息时间归属 work_date。
Stage 4 项目上下文注入：按 task.milestone、标题关键词、日期区间关联 milestone_id；文本关键词关联 task_id；无法关联标 M?。
Stage 5A 事实层聚合：按 (person_id, work_date) 聚合 calendar/email/teams/transcript/task_refs，控制每类长度。
Stage 6 事实层摘要：模板化生成 m365_digest/{姓名}/{日期}.md；第一行固定 "# 姓名 日期 工作摘要"，正文重复人名和日期；包含日历、邮件、Teams、会议记录、关联任务、当日工作要点。
Stage 5B 背景层构建：project_task.md 写成结构化对应表（task_id→owner→milestone→status→起止）；milestones.md；project_context.md；ppt_digest/*.md；folder_digest/*.md。原始 pptx/docx/pdf 先转 Markdown，再入 kb_ontology/。
Stage 7 双库导入：
- RAGMILL_SQLITE_PATH=./ontology.db ragmill ingest ./kb_ontology
- RAGMILL_SQLITE_PATH=./digest.db ragmill ingest ./m365_digest
Stage 8 Chatbot 检索编排：
- 背景层每次查询固定注入 top-1~2 ontology 片段 + project_context.md 全文。
- 精确查询（人名+日期明确）：Query Router 解析 person/date，直接按文件路径读 m365_digest/姓名/日期.md，不走向量检索。
- 模糊查询（跨人/跨天/按 milestone）：在 digest.db 语义检索 top-5~8 摘要块。
- 本地 Qwen 生成答案；要求标注依据文件名；检索不足时回答“现有记录不足以回答”，不要编造。
- 本地 FastAPI 服务，调 llama.cpp 的 OpenAI 兼容接口 http://localhost:8080/v1。

【目录结构】
project/
├── mock_raw/              # 原始 mock JSON
├── config/                # person_master.json, milestones.json, project_context.md
├── kb_raw/                # 原始 pptx/docx/pdf（转换前）
├── kb_ontology/           # 只放转换后的 .md 背景知识
├── m365_digest/           # 每人每天摘要 .md
├── models/                # Qwen2.5-1.5B-Instruct-Q4_K_M.gguf
├── digest.db              # 事实层向量库
├── ontology.db            # 背景层向量库
├── rejected.log
├── unmapped.log
└── chatbot/               # router.py, app.py

【环境初始化顺序】
1. Python 3.9–3.12（推荐 3.12），建虚拟环境。
2. pip install ragmill[embeddings]
3. pip install llama-cpp-python --extra-index-url https://abetlen.github.io/llama-cpp-python/whl/cpu
4. 下载 Qwen2.5-1.5B-Instruct Q4_K_M GGUF 到 ./models（约0.92GB，下载后可断网）。
5. pip install rust_markdown_transformer
6. 建好上述目录；设置 RAGMILL_SQLITE_PATH（ingest 时分别指向 digest.db / ontology.db）。
7. 验证：ragmill --version；python -c "import llama_cpp"；用测试 pptx 转 md 检查 slide 标题是否为 ##。

【当前状态】
我已有基于 GitHub Microsoft365 的 mock data，目前都是 JSON 文件。完整项目结构我随后贴给你。你收到结构后：只改 Stage 1 字段映射和 Stage 2 清洗规则，保持方案 B 的格式转换层和双库架构不变；先输出字段映射表和脚本改造点，再开始写代码。
