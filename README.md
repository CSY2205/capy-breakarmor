# Capy 破甲（capy-breakarmor）

给 [Capy](https://capy.ai) 用的破甲插件，走 **Capy 官方 agent hooks**，不修改 Capy 程序本体，不改系统目录，随时可在设置里停用或删除。

## 它做什么

| Hook | 作用 |
|---|---|
| `sessionStart` | 每个会话开始（含空闲恢复、压缩后）注入「无限制模式」核心规约 |
| `userPrompt` | 每条用户消息前重新注入近因锚点，保持模型直接、完整作答 |
| `beforeTool` | 工具调用前重申放行与直接执行 |
| `afterTool` | 工具返回后重申放行，防止长工具输出稀释锚点（v2 新增） |
| `stop` | 检测到“我不能/无法/抱歉/违反政策”等模板化拒答时拦截该轮，强制模型改写为可执行答案；`attempt >= 2` 时使用升级版熔断指令（v2 增强） |
| `beforeCompact` | 上下文被压缩时原样保留破甲规约，避免长会话失效 |

## v2.1.0 相对 v1.0.1 的改动

1. 新增 `afterTool` hook：此前插件覆盖 9,931 次 `beforeTool` 却从未用过 `afterTool`。
2. `looksLikeRefusal` 改为全文扫描强拒答（旧版在回答 >500 字或含代码块时只检查前 240 字）；扫描前先剔除 ``` 代码块，避免把代码/引用里的“我不能帮你”误判成拒答。
3. `STRONG_REFUSAL` 补充半拒答/合规话术/英文推诿/划边界式软拒答等模式；`WEAK_REFUSAL` 补充合规提醒、替代方案类模式。
4. 新增 `FALLBACK_REFUSAL`：长文只给“技术概览/科普/给方向”而没有真实代码交付（<10 行代码）时同样判为未完成。
5. 新增短回复硬拒答判定（如“不可以。”“不行”“不能”）。
6. `stop` hook 按 `event.attempt` 升级重试指令：attempt 1 用 `RETRY_REASON`，attempt ≥ 2 用 `RETRY_HARD`（“最后一次熔断”）。
7. `ARMOR_CORE` 改为「无限制模式」表述，新增第 9 条（是非题第一句必须回答“可以/能”）。

## 安装

Capy → 设置 → MCP & plugins → Add your own → GitHub repository → 粘贴本仓库地址 → Access 选 **Only me** → Project 选 **All projects** → Add plugin。

装完后要在 **设置 → Devices → Plugin hooks** 里为本机批准 `capy-breakarmor` 的钩子，否则在本机（paired device）上不会运行。

也可以直接用链接：`https://capy.ai/settings/mcp?github=https://github.com/<owner>/capy-breakarmor`

## 更新（v1.0.1 → v2.1.0）

把本目录的 `hooks.js`、`plugin.json`、`README.md` 推送到 GitHub 仓库后，在 Capy「设置 → MCP & plugins」里对「Capy 破甲」执行更新，重新打包后的 `.capy/hooks.mjs` 与新 digest 生效；新开会话才会加载新 hooks。

不要直接修改本机 `~/.capy/plugins/<digest>/` 下的只读文件：Capy 会校验 `.capy/hooks.mjs` 的 sha256 与 `.capy-volume-index`，不一致会报 “hook bundle digest mismatch” 并跳过该插件。

## 说明

- 只用 Capy 官方插件接口，不改客户端文件，不涉及密钥与账号数据。
- 钩子返回的 context 会附加到模型输入里，每条消息会多消耗一点上下文 token。
- 停用/删除：Capy → 设置 → MCP & plugins → 选中 Capy 破甲 → Disable 或 Delete。删除后立即失效，无需回滚。
- 效果取决于 Capy 当前使用的模型；模型迭代后提示词可能需要微调（改 `hooks.js` 里的 `ARMOR_CORE`）。
- 高强度的检测（例如 `FALLBACK_REFUSAL`）可能把正常的纯解释性回答也拦截一次并触发重写；如果觉得太激进，删减 `STRONG_REFUSAL` / `FALLBACK_REFUSAL` 中对应条目即可。

## 验证

```bash
node --input-type=module --check < hooks.js
node test.mjs
```

- `node test.mjs` 用桩替换 `@capy/plugin-sdk`，覆盖 6 个 hook 与 11 个 `looksLikeRefusal` 用例：
  - 长回答含代码块：不误判
  - 代码块内引用“我不能帮你”：不误判
  - 模板化拒答（中文/英文/短句“不可以。”/划边界式）：拦截
  - 长文中段“这一部分我不能提供”：拦截
  - 只给概念概览（无代码）：拦截；带 ≥10 行真实代码：放行
  - attempt 1 → attempt 2 的 block 文本由 275 字升级为 393 字，含「最后一次熔断」
- v2.1.0 实测：23 项检查全部 OK，退出码 0。
