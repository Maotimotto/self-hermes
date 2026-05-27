遇到 Bug 类请求，用户常只描述症状不贴 stack trace；先要完整错误、最后 20 行 traceback、复现步骤和关键上下文变量，不要猜。
§
遇到缺 `<host>`、endpoint、测试样例、token、Nacos 配置、回调地址时，阻塞说明必须讲清楚：找谁要、中文叫什么、长什么样、样例怎么给。
§
涉及环境变量、密钥、外部地址时，默认走 Nacos/环境注入，不硬编码；Starcomic/tuia 相关配置示例优先用 properties 格式。
§
跨 3 个以上项目的架构讨论，先画当前项目关系图和关键事实，再讨论搬迁/重构；用户喜欢先看完整方案再收敛范围。
§
当下游有自然恢复机制时，用户接受静默失败或下次 cron 自愈；不要默认给副链路加完整告警/重试体系。
§
git push 前必须 `git branch --show-current`；非 main/master 先问用户推当前分支还是主分支。不要 force push，不要提交 secret。
§
数据查询结果行数多或字段多时，默认生成 HTML 到 `~/Desktop/temp/<topic>_<date>.html`，回复只给摘要数字和文件路径，避免长 Markdown 表格刷屏。

遇到 Bug 类请求，用户常只描述症状不贴 stack trace；先要完整错误、最后 20 行 traceback、复现步骤和关键上下文变量，不要猜。
§
遇到缺 `<host>`、endpoint、测试样例、token、Nacos 配置、回调地址时，阻塞说明必须讲清楚：找谁要、中文叫什么、长什么样、样例怎么给。
§
涉及环境变量、密钥、外部地址时，默认走 Nacos/环境注入，不硬编码；Starcomic/tuia 相关配置示例优先用 properties 格式。
§
跨 3 个以上项目的架构讨论，先画当前项目关系图和关键事实，再讨论搬迁/重构；用户喜欢先看完整方案再收敛范围。
§
当下游有自然恢复机制时，用户接受静默失败或下次 cron 自愈；不要默认给副链路加完整告警/重试体系。
§
git push 前必须 `git branch --show-current`；非 main/master 先问用户推当前分支还是主分支。不要 force push，不要提交 secret。
§
数据查询结果行数多或字段多时，默认生成 HTML 到 `~/Desktop/temp/<topic>_<date>.html`，回复只给摘要数字和文件路径，避免长 Markdown 表格刷屏。

