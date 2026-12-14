# FDE Lab

## 01 · 智能客服工单

使用 Python 3.11+（SQLite 支持 JSON），在仓库根目录执行

    python3 01-ticket-triage/server.py

打开 http://127.0.0.1:8765/ 。仅供本机模拟，使用虚构数据，无账号隔离。Ctrl+C 停止。记录保存在本期目录 tickets.sqlite3。

输入“特别紧急！已开课，一个学生进不去”后派给一线客服。再输入“已开课，全班进不去”，派给值班程序员并刷新查看站内通知。输入“进不去”可通过补充信息更新同一工单。派单写入本地队列，不发送外部消息。

默认本地正则规则，仅覆盖常见中文表达，否定、复杂语境可能误判。

### DeepSeek 配置

在 01-ticket-triage/.env 中单独写一行 `DEEPSEEK_API_KEY=你的密钥`，保存后刷新页面。也可设置同名环境变量，环境变量优先。不要把密钥输入网页。服务每次分析前读取配置，默认使用 deepseek-flash，调用 https://api.deepseek.com/chat/completions 。页面顶部显示当前配置，每条工单保留实际分析模式和后端提取耗时。配置成功后请用虚构反馈验证调用。模型仅提取事实、说明依据和生成追问，后端定级并由用户确认派单。

未配置 DeepSeek 时，兼容模式在启动前通过环境变量同时提供 OPENAI_API_KEY 和 OPENAI_MODEL，可选 OPENAI_BASE_URL（默认 https://api.openai.com/v1）。需支持 Chat Completions 和 JSON 对象输出。工单原文会发送给配置的服务，可能产生费用。模型提取事实，后端按相同策略定级，调用失败会提示错误。不要提交凭据。
