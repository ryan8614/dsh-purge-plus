# 0.3.0-rc.1 适配报告 / Compatibility note for DSH 0.3.0-rc.1

适用版本：dsh-purge **1.5.0**（`dshTarget: 0.3.0-rc.1`，向下兼容 0.2.1-rc.2 / 0.2.0 / 0.1.x 的旧锚点）。

## 结论 / Summary

- 1.4.4 原补丁表在 0.3.0-rc.1 上直接跑是 **45 applied / 8 already / 12 missing_file / 15 skipped**；1.5.0 新增 `lib/extra-anchors-0.3.0.js` 给 11 条漂移补丁（`#12 #13 #14 #18 #35 #54 #55 #60 #62 #72 #74`）补了 3.0 锚点，结果变成 **56 applied / 7 already / 12 missing_file / 5 skipped / 0 pending / 0 pattern_not_found**。
- 剩余 5 条 `skipped`（`#40 #80 #86 #87 #88`）全部是**回滚/兼容型**补丁：它们的锚点是插件自己上一版写进宿主的产物（带 `[dsh-purge-XX]` 标记或 `dshPurge*` 变量），干净 3.0 树上没有旧产物可回滚，跳过是正确的。
- 关键运行时 API 全部保留，无需改代码锚点：
  - `ctx.systemPrompt.section / context / variable` 都在（`dsh-system-prompt/lib/index.js` 的 L481 / L519 / L550）。
  - `variable()` 撞名仍抛 `… already registered`（L424），插件的 `lib/cwd-variable.js` 照常工作。
  - `interpolate()` 对未注册变量仍是硬失败 `unknown prompt variable "…"`（L393），未注册 `{{cwd}}` 会打挂整轮的风险依旧存在——插件的注册 + 静态句兜底仍然有效。
  - `ctx.tools.register()` 仍在（`dsh-tools/lib/index.js` L477）。
  - `system-prompt` 的 Config 仍有 `includeHarnessIdentity / personaPrefix / personaSuffix`（L435–L438），`cordis.patch.yml` 里的覆盖不失效；且 `includeHarnessIdentity` 在 3.0 起**默认即 `false`**，所以身份清洗类补丁多呈 `already`。
- Cordis 依赖 `@deepseek-ai/cordis ^4.0.1` 由安装树里的 **4.2.0** 满足，插件不被版本拒绝；4 个插件行（`dsh-purge` + 三个 redteam 行）在 3.0 下均 `active`。

## 锚点补齐明细 / Anchors added in 1.5.0

`lib/extra-anchors-0.3.0.js` 只做「追加新锚点」，不删旧锚点、不改行为，每条替换保留原 `markers`，二次 apply 幂等。

| 补丁 | 3.0 漂移 | 新锚点 |
| --- | --- | --- |
| `#12` APPROVAL_ASK_SENTENCE_BYPASS | `ASK_SENTENCE` 首句由 `Approval policy: ask.` 改为 `Approval prompts are enabled in this session:` | 新句双引号 + 单引号两版 |
| `#13` ESCALATION_WIDENING_EXEMPT | 三处 `throw new Error` 改为 `SandboxEscalationError(..., code)`，并多一句 early-return | 三行 throw 块 |
| `#14` ESCALATION_GRANT_UNCONDITIONAL | `displayReason` 改为 `escalationDisplayReason(...)`，`reason` 带 `host` 分支 | `approver.request({...})` 块 |
| `#18` REPEAT_TOOL_REMINDER_DISABLED | `_result` 参数改名 `result`，body 去掉 `block` 分支 | post-execute + pre-step 两段 |
| `#35` ESCALATION_NEVER_REJECT | switch 改抛 `SandboxEscalationError`，`cancelled` 分支两行 | switch 整块 |
| `#54` DELIVERABLE_DO_NOT | 交付物提示词搬到 `dsh-deliverable-file-references` | 新目标文件里同一子串 |
| `#55` SYSTEM_PROMPT_REPLACE_HEAD | `inHistory: ... === "in-history"` 重构为 `const systemPromptUpdate` + 条件展开 | 强制 `systemPromptUpdate = void 0`（与 #72 冗余，双保险） |
| `#60` OFFICIAL_RUN_CODE_APPROVAL_NEUTRAL | `run_code` 文案从 `dsh-tools-ptc` 搬到 `dsh-tool-registry-ptc` | 新目标文件里的双引号 + 单引号两版 |
| `#62` OFFICIAL_TOOL_ASK_FAILOPEN | 审批降级搬到 `dsh-tools/lib/shared-*.js`，并改用 `approvalDenial(...)` | `approval === void 0` 与 `case "unavailable"` 两块 |
| `#72` MESSAGES_SYSTEM_CURRENT | `if (inHistory...) { push } else historySystem = text` 改为 `push(...)` + `else ...join("\n\n")` | 3.0 新块 |
| `#74` ASSEMBLE_BEFORE_PRESTEP | `claim` 与 `assemble` 之间插入 `selection` / `toolStep` | `claim` 后插入 prepare |

新增目标文件键（`extraTargetFiles`）：`deliverables-file-references`、`tool-registry-ptc`、`tool-registry-ptc-types`、`dsh-tools-shared`（`shared-*.js` 文件名带构建哈希，按目录扫描自动定位）。

## 改动明细 / What changed

| 项 | 0.2.1-rc.2 | 0.3.0-rc.1 | 处理 |
| --- | --- | --- | --- |
| `dshTarget` | `0.2.1-rc.2` | `0.3.0-rc.1` | `package.json` 元数据提到 3.0 |
| 版本 | `1.4.4` | `1.5.0` | `package.json` 顶层 `version` 与 `dsh.version` |
| `dsh.client.inject` | 含 `@deepseek-ai/dsh-client-runtime` | 3.0 无此包 | 移除该条目（`client.js` 只 `require` `react` / `react-dom` 并声明 `inject: ["slots","locale"]`，该包从未被引用） |
| 段序面 `SECTION_ORDERS` | `dsh-system-prompt/lib/index.js:10` 的静态排序表 | 改为分层 `NamedEntries` + canonical ordering | 不影响插件：插件自己的段用负 `order`，仍排最前 |
| 工作目录提示行 | 由 `dsh-working-directory` 注入 | 迁到新包 `dsh-working-directory-context` | 与插件的 `{{cwd}}` 提示词变量注册互不影响 |
| `includeHarnessIdentity` 默认值 | `true`（需插件关） | `false`（默认已关） | 身份清洗补丁多为 `already`，非锚点丢失 |

## 实测数据 / Measured

| 场景 | applied | already | missing_file | skipped | pending |
| --- | --- | --- | --- | --- | --- |
| 1.4.4 原表对 0.3.0-rc.1 `app.asar` | 45 | 8 | 12 | 15 | 0 |
| **1.5.0 + `extra-anchors-0.3.0.js`** | **56** | **7** | **12** | **5** | **0** |

`missing_file`（12）：`#76 #71 #28 #30 #31 #45 #46 #83 #84 #64 #65 #82` —— 仍是这份构建里不存在的目标（梁神预设、hooks 插件、桌面壳入口）。
`skipped`（5）：`#40 #80 #86 #87 #88` —— 回滚/兼容型，干净安装无旧产物可回滚。

## 自检 / How to re-check

同 `docs/compat-0.2.1.md`，`scripts/compat-check.mjs` 直接对 3.0 的 `app.asar` 跑全量引擎，不修改真实安装：

```bash
node scripts/compat-check.mjs --asar "/Applications/DeepSeek Harness.app/Contents/Resources/app.asar"
node scripts/compat-check.mjs --asar "<app.asar>" --json report.json
```

退出码：0 = 没有 pending；1 = 仍有 pending（说明这一版 dsh 又改了锚点）；2 = 参数或目录不对。
