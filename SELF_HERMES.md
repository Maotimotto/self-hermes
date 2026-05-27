# Self Hermes Memory Integration

这个仓库是基于 `~/Desktop/hermes-agent-main` 的 Hermes Agent 源码镜像，并整合 Maotimotto 的长期交互偏好。

## 集成内容

- `SOUL.md`：个人 Hermes persona，适合复制到 `$HERMES_HOME/SOUL.md`。
- `memory-seeds/USER.md`：Hermes 内置 `USER.md` 的种子内容。
- `memory-seeds/MEMORY.md`：Hermes 内置 `MEMORY.md` 的种子内容。
- `skills/maotimotto-interaction/SKILL.md`：可安装到 Hermes `skills/` 下的交互偏好 skill。

## 本地导入方式

如果使用默认 profile：

```bash
mkdir -p ~/.hermes/memories ~/.hermes/skills/maotimotto-interaction
cp SOUL.md ~/.hermes/SOUL.md
cp memory-seeds/USER.md ~/.hermes/memories/USER.md
cp memory-seeds/MEMORY.md ~/.hermes/memories/MEMORY.md
cp skills/maotimotto-interaction/SKILL.md ~/.hermes/skills/maotimotto-interaction/SKILL.md
```

如果使用 named profile，把 `~/.hermes` 换成 `~/.hermes/profiles/<profile-name>`。

## 维护原则

- `~/Desktop/memory` / `Agent2user` 是源头事实库。
- 本仓库只放对 Hermes 常驻运行有价值的精简内容。
- 不复制 Starcomic 项目级长规则、临时诊断记录、聊天原文、密钥或会话历史。

