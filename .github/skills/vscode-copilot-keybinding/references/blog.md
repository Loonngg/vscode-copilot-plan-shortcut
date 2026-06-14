# VS Code Copilot Chat Plan 模式快捷键配置完全指南

> 一次从踩坑到填坑的实践记录

---

## 背景

GitHub Copilot Chat 在 VS Code 中提供了四种交互模式：

| 模式 | 功能 | 默认快捷键 |
|------|------|-----------|
| Ask | 问答 | `Ctrl+Shift+I` |
| Edit | 代码编辑 | `Ctrl+Shift+I`（同入口切换） |
| Agent | 智能体自动执行 | `Ctrl+Shift+A` |
| **Plan** | 先出计划再执行 | **无默认快捷键** ❌ |

Plan 模式非常适合需要先审查方案再执行的复杂任务，但它没有默认快捷键。于是有了这篇踩坑指南。

---

## 第一坑：专属命令已被移除

直觉告诉我，搜索 `Open Chat (Plan)` 命令，绑定一个键就行。但在 VS Code 1.121.0+ 的快捷键编辑器中，你**找不到**这个命令。

原因：`workbench.action.chat.openPlan` 在 VS Code 1.121.0 被移除（[GitHub Issue #318168](https://github.com/microsoft/vscode/issues/318168)），取而代之的是一个统一的 `workbench.action.chat.open` 命令，通过 `args` 参数指定模式。

**解决方法**：

```json
{
    "key": "shift+tab",
    "command": "workbench.action.chat.open",
    "args": { "mode": "Plan" },
    "when": "inChat"
}
```

---

## 第二坑：when 条件上下文 key 怎么找？

`when` 条件控制快捷键在什么场景下生效。比如 `Shift+Tab` 在编辑器中是**反向缩进**，我只想在 Chat 面板中覆盖它。

但 Chat 相关的上下文 key 没有在官方文档中列出。如何找到？

**方法：`Developer: Inspect Context Keys`**

1. `Ctrl+Shift+P` → 选择 `Developer: Inspect Context Keys`
2. 鼠标点击 Chat 输入框
3. 在 Console 中搜索 `chat`，找到值为 `true` 的 key

经过实测，Chat 面板打开时 `inChat: true` 是最可靠的 key。其他如 `chatInputFocus` 可能不存在或不可用。

---

## 第三坑：模式间 toggle 不可行

理想情况：`Shift+Tab` 在 Agent 和 Plan 之间来回切换（toggle）。比如：

```
当 chatAgentKind == "agent" → 切到 Plan
当 chatAgentKind == "plan"  → 切到 Agent
```

但实际测试发现：**`chatAgentKind` 上下文 key 在快捷键的 `when` 条件中不可用**。它在 `Inspect Context Keys` 中能看到，却不能在 keybindings 的 when 子句中使用。

这意味着无法通过纯快捷键配置实现智能 toggle，只能绑定单向切换。

---

## 第四坑：快捷键冲突

| 候选快捷键 | 默认功能 | 是否冲突 |
|-----------|---------|:--:|
| `Ctrl+Tab` | 切换编辑器标签页 | ❌ |
| `Ctrl+Shift+Tab` | 上一个编辑器标签页 | ❌ |
| `Ctrl+N` | 新建文件 | ❌ |
| `Ctrl+Shift+N` | 新建窗口 | ❌ |
| `Shift+Tab` | 反向缩进（需加 when 限定） | ✅ 可解决 |

结论：`Shift+Tab` 配合 `"when": "inChat"` 是少数可用的组合——只在 Chat 中生效，不影响编辑器缩进行为。

---

## 最终方案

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

### 效果

```
编辑器    Shift+Tab  →  反向缩进 ✅（不受影响）
Chat 中   Shift+Tab  →  Plan 模式 ✅
全局      Ctrl+Shift+A → Agent 模式 ✅
```

---

## 核心教训

1. **VS Code 1.121.0+ 用 `workbench.action.chat.open` + `mode` 参数替代了独立模式命令**
2. **`Inspect Context Keys` 是发现 when 条件 key 的唯一可靠方法**，不要猜测 key 名称
3. **不是所有上下文 key 都能在快捷键中使用** — `chatAgentKind` 就是例子
4. **先检查冲突，再绑定快捷键** — `Show Same Keybindings` 功能很有用
5. **Keep it simple** — 单键单向比双向 toggle 更可靠

---

## 参考

- [VS Code Keybindings 文档](https://code.visualstudio.com/docs/getstarted/keybindings)
- [when clause contexts 参考](https://code.visualstudio.com/api/references/when-clause-contexts)
- [GitHub Issue #318168](https://github.com/microsoft/vscode/issues/318168)
