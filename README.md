# self-hermes

Maotimotto 的个人 Hermes profile distribution。

内容从 `~/Desktop/memory` / `Agent2user` 中提炼，只迁移对 Hermes 长期运行有价值的交互偏好、工程协作规则和红线约束；不迁移项目细节、临时诊断记录、聊天原文、密钥或会话历史。

## 包含内容

- `SOUL.md`：Hermes 每次会话都会加载的长期身份与协作风格。
- `skills/maotimotto-interaction/SKILL.md`：可复用的交互偏好 skill。
- `memory-seeds/USER.md`：适合导入 Hermes `USER.md` 的精简用户画像种子。
- `memory-seeds/MEMORY.md`：适合导入 Hermes `MEMORY.md` 的精简工作流记忆种子。
- `distribution.yaml`：Hermes profile distribution manifest。

## 安装

```bash
hermes profile install git@github.com:Maotimotto/self-hermes.git --alias
```

Hermes profile distribution 默认同步 `SOUL.md`、skills 等分发内容；`memories/` 属于用户数据，不会在 profile update 时被覆盖。

## 记忆种子

首次安装后，如需把种子写入当前 Hermes profile：

```bash
mkdir -p ~/.hermes/profiles/self-hermes/memories
cp memory-seeds/USER.md ~/.hermes/profiles/self-hermes/memories/USER.md
cp memory-seeds/MEMORY.md ~/.hermes/profiles/self-hermes/memories/MEMORY.md
```

如果安装时使用了 `--name <profile>`，把路径里的 `self-hermes` 换成实际 profile 名。

## 内容原则

- `SOUL.md` 放长期稳定、每轮都值得加载的规则。
- `memory-seeds/` 放 Hermes 内置记忆容量允许的短条目，使用 `§` 分隔。
- 不把 Starcomic 项目级长规则整包塞进 Hermes 个人记忆；项目规则仍应留在项目自己的 `AGENTS.md`、`.cursor/rules` 或 `CLAUDE.md`。
- 不提交 `.env`、token、密钥、session、logs、state database。

