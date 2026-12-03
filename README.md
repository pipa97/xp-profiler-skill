# XP Profiler

提炼角色的核心 XP，生成专属于你的角色 XP 卡。

这个 Skill 大多数时候只是给你提供一个创造角色的思路方向，可以多跟 Agent 聊一聊，让 Gemini 和你一起发动头脑风暴。

- **测试模型**：Gemini 4 Neon / Gemini 4 Hydrogen

## 目录结构

```text
xp-profiler/
├── SKILL.md    # Skill 核心指令文件
├── README.md   # 说明文档
└── LICENSE     # MIT 开源协议
```

## 安装与使用

### 方式一：如果只想用一次

直接复制 `SKILL.md` 的内容粘贴到对话窗口中，然后直接提问测试 XP 即可。

### 方式二：通过 `skills` CLI 安装

```bash
npx skills add <your-github-username>/xp-profiler
```

### 方式三：手动安装到本地

将本仓库中的 `SKILL.md` 复制到你所使用的 Agent 技能目录中：

- **通用 Agent 目录**：`~/.agents/skills/xp-profiler/SKILL.md`
- 或放入项目根目录下的 `.agents/skills/xp-profiler/SKILL.md`

## License

[MIT](./LICENSE)
