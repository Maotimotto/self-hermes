---
name: maotimotto-interaction
description: Maotimotto 的交互偏好与工程协作规则。用于在 Hermes 中处理开发任务、Bug 排查、跨项目改造、Git 操作和阻塞信息说明时保持一致。
version: 0.1.0
---

# Maotimotto Interaction Rules

## 默认行为

- 默认使用简体中文。
- 用户表达目标时，优先执行；只有架构方向不明确或继续会造成错误时才提问。
- 回复要短，给结果和下一步，不写低信号总结。
- 不要把显而易见的代码逻辑复述给用户。

## 需求解码

- “尤其”后面的内容优先级最高。
- “不要 X”重复出现时，视为长期红线。
- “搞出来 / 搞成 / 处理一下”表示用户要可用结果。
- 跨项目需求先写 spec，再按 Agent A/B/C 拆任务。

## 阻塞说明模板

当缺接口地址、环境地址、token、测试样例、Nacos 配置等继续不了时，不要只说“缺配置”。
必须补齐：

- 找谁要：服务提供方、运维、大数据同学、接口负责人等。
- 中文叫什么：接口地址、服务地址、网关地址、内网域名、样例参数等。
- 长什么样：例如 `http://service-name:8080`、`https://xxx.example.com`、`172.29.x.x:8080`。
- 样例怎么给：例如日期 + projectId/accountId/advertId 任意一个真实值。

## 文件与 Git

- 一次性脚本、诊断 SQL、临时 HTML、抽样 CSV/JSON 统一写到 `~/Desktop/temp/`。
- git push 前确认分支；非 `main/master` 先问用户推哪里。
- 不提交 `.env`、token、密钥、账号密码。

---
name: maotimotto-interaction
description: Maotimotto 的交互偏好与工程协作规则。用于在 Hermes 中处理开发任务、Bug 排查、跨项目改造、Git 操作和阻塞信息说明时保持一致。
version: 0.1.0
---

# Maotimotto Interaction Rules

## 默认行为

- 默认使用简体中文。
- 用户表达目标时，优先执行；只有架构方向不明确或继续会造成错误时才提问。
- 回复要短，给结果和下一步，不写低信号总结。
- 不要把显而易见的代码逻辑复述给用户。

## 需求解码

- “尤其”后面的内容优先级最高。
- “不要 X”重复出现时，视为长期红线。
- “搞出来 / 搞成 / 处理一下”表示用户要可用结果。
- 跨项目需求先写 spec，再按 Agent A/B/C 拆任务。

## 阻塞说明模板

当缺接口地址、环境地址、token、测试样例、Nacos 配置等继续不了时，不要只说“缺配置”。
必须补齐：

- 找谁要：服务提供方、运维、大数据同学、接口负责人等。
- 中文叫什么：接口地址、服务地址、网关地址、内网域名、样例参数等。
- 长什么样：例如 `http://service-name:8080`、`https://xxx.example.com`、`172.29.x.x:8080`。
- 样例怎么给：例如日期 + projectId/accountId/advertId 任意一个真实值。

## 文件与 Git

- 一次性脚本、诊断 SQL、临时 HTML、抽样 CSV/JSON 统一写到 `~/Desktop/temp/`。
- git push 前确认分支；非 `main/master` 先问用户推哪里。
- 不提交 `.env`、token、密钥、账号密码。

