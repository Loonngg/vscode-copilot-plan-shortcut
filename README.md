# VS Code Copilot Chat: Plan 模式快捷键

> 一键为 Copilot Chat 的 **Plan 模式**绑定快捷键（`Shift+Tab`），仅 Chat 中生效，不影响编辑器缩进。

## 问题

VS Code 1.121.0 移除了 `workbench.action.chat.openPlan` 命令，Plan 模式失去默认快捷键。

## 解决方案

在 `keybindings.json` 中添加：

```json
[
    {
        "key": "shift+tab",
        "command": "workbench.action.chat.open",
        "args": { "mode": "Plan" },
        "when": "inChat"
    }
]
```

## Skills

| Skill | 说明 |
|-------|------|
| [vscode-copilot-keybinding](.github/skills/vscode-copilot-keybinding/SKILL.md) | 快捷键配置 + 排错指南 |

## 安装

### 手动

`Ctrl+K Ctrl+S` → 右上角 📄 → `Open Keyboard Shortcuts (JSON)`，粘贴上述 JSON。

### 复制 Skill

```bash
cp -r .github/skills/vscode-copilot-keybinding /your-project/.github/skills/
```

## 踩坑记录

| 坑 | 说明 |
|----|------|
| 独立命令被移除 | 1.121.0 起用统一命令 + args |
| when key 隐藏 | 需 Inspect Context Keys 发现 |
| toggle 不可行 | chatAgentKind 在 when 中不可用 |
| 快捷键冲突 | Ctrl+Tab 等被占用 |

详见 [博客](.github/skills/vscode-copilot-keybinding/references/blog.md)

## 许可

MIT
