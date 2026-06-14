---
name: vscode-copilot-keybinding
description: 'Setup custom keyboard shortcuts for VS Code Copilot Chat modes (Ask/Edit/Agent/Plan). Use when: binding shortcut keys to switch between copilot chat modes, troubleshooting when clause context keys, recovering from removed commands like workbench.action.chat.openPlan, or debugging keybinding issues with Developer: Inspect Context Keys.'
argument-hint: '[mode name or shortcut key]'
user-invocable: true
---

# VS Code Copilot Chat 自定义快捷键

为 VS Code Copilot Chat 的各种模式（Ask / Edit / Agent / Plan）绑定自定义键盘快捷键，以及排查快捷键失效问题。

## 背景

- VS Code 1.121.0 移除了独立的模式命令（如 `workbench.action.chat.openPlan`），统一为 `workbench.action.chat.open` + `args: { "mode": "..." }`
- 参考：GitHub Issue [#318168](https://github.com/microsoft/vscode/issues/318168)
- Plan 模式没有默认快捷键

## When to Use

- 为 Copilot Chat 的 Plan / Agent / Ask / Edit 模式绑定自定义快捷键
- 排查快捷键不生效的问题
- 发现正确的 `when` 条件上下文 key
- 解决快捷键与编辑器操作（如缩进、切换标签页）的冲突

## Procedure

### 1. 确定正确的 when 上下文 key

**关键步骤**：不同的上下文 key 决定快捷键在什么场景下触发。

1. `Ctrl+Shift+P` → 执行 **`Developer: Inspect Context Keys`**
2. 点击目标 UI 区域（如 Chat 输入框）
3. 在 Console 中搜索相关 key，记录值为 `true` 的 key 名称

常用 Chat 相关上下文 key：
- `inChat` — Chat 面板打开时
- `chatInputFocus` — Chat 输入框聚焦时（可能不可用）
- `chatAgentKind` — 当前模式（在快捷键 `when` 中可能不可用）

### 2. 编写 keybindings.json

`Ctrl+K Ctrl+S` → 右上角 📄 → `Open Keyboard Shortcuts (JSON)`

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

### 3. 可用的 mode 参数

| mode 值 | 对应模式 |
|----------|---------|
| `"Ask"` | 问答模式 |
| `"Edit"` | 编辑模式 |
| `"Agent"` | 智能体模式 |
| `"Plan"` | 计划模式 |

### 4. 验证与调试

- **快捷键冲突检查**：在快捷键编辑器中右键 → `Show Same Keybindings`
- **调试日志**：`Developer: Toggle Keyboard Shortcuts Troubleshooting`
- **常见冲突**：`Ctrl+Tab`（切换标签页）、`Ctrl+N`（新文件）、`Shift+Tab`（反向缩进）

## Common Pitfalls

1. **`chatAgentKind` 在快捷键 when 中不可用**：它只在菜单等场景有效，不能用于检测当前 Chat 模式来实现 toggle
2. **避免占用系统快捷键**：`Ctrl+Tab`、`Ctrl+N`、`Ctrl+W` 等都有默认功能
3. **when 条件的 key 必须精确匹配**：用 `Inspect Context Keys` 确认 key 名称，不要猜测
4. **JSON 语法严格**：数组用 `[]`，对象用 `{}`，最后一项不加逗号

## Related Resources

- [技术博客：本次实践记录](./references/blog.md)
- [VS Code Keybindings 官方文档](https://code.visualstudio.com/docs/getstarted/keybindings)
- [when clause contexts 参考](https://code.visualstudio.com/api/references/when-clause-contexts)
