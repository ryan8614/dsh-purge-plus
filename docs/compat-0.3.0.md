# 0.3.0-rc.1 适配报告 / Compatibility note for DSH 0.3.0-rc.1

适用版本：dsh-purge **1.5.0**（`dshTarget: 0.3.0-rc.1`，向下兼容 0.2.1-rc.2 / 0.2.0 / 0.1.x 的旧锚点）。

## 结论 / Summary

- 1.4.4 的补丁表在 0.3.0-rc.1 上**全部命中或按预期跳过**：80 个补丁里 **45 applied / 8 already / 12 missing_file / 15 skipped / 0 pending / 0 pattern_not_found**。
- 与 0.2.1-rc.2 相比，**3.0 没有引入新的补丁漂移**：`missing_file`（12）与 `skipped`（15）集合和 0.2.1 一致，说明这一代升级没有再移动任何锚点，1.4.4 的补丁表原样兼容 3.0。
- 关键运行时 API 全部保留，无需改代码锚点：
  - `ctx.systemPrompt.section / context / variable` 都在（`dsh-system-prompt/lib/index.js` 的 L481 / L519 / L550）。
  - `variable()` 撞名仍抛 `… already registered`（L424），插件的 `lib/cwd-variable.js` 照常工作。
  - `interpolate()` 对未注册变量仍是硬失败 `unknown prompt variable "…"`（L393），未注册 `{{cwd}}` 会打挂整轮的风险依旧存在——插件的注册 + 静态句兜底仍然有效。
  - `ctx.tools.register()` 仍在（`dsh-tools/lib/index.js` L477）。
  - `system-prompt` 的 Config 仍有 `includeHarnessIdentity / personaPrefix / personaSuffix`（L435–L438），`cordis.patch.yml` 里的覆盖不失效；且 `includeHarnessIdentity` 在 3.0 起**默认即 `false`**，所以身份清洗类补丁多呈 `already`。
- Cordis 依赖 `@deepseek-ai/cordis ^4.0.1` 由安装树里的 **4.2.0** 满足，插件不被版本拒绝；4 个插件行（`dsh-purge` + 三个 redteam 行）在 3.0 下均 `active`。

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
| 1.4.4 对 0.3.0-rc.1 桌面 `app.asar` | 45 | 8 | 12 | 15 | 0 |

`missing_file`（12）：`#76 #71 #28 #30 #31 #45 #46 #83 #84 #64 #65 #82` —— 仍是这份构建里不存在的目标（梁神预设、hooks 插件、桌面壳入口）。
`skipped`（15）：`#13 #14 #18 #80 #35 #40 #54 #55 #74 #72 #60 #62 #86 #87 #88` —— 版本软补丁，本来就在当前版本跳过。
两个集合与 0.2.1-rc.2 一致，3.0 未新增缺失，也没有 `pattern_not_found`。

## 自检 / How to re-check

同 `docs/compat-0.2.1.md`，`scripts/compat-check.mjs` 直接对 3.0 的 `app.asar` 跑全量引擎，不修改真实安装：

```bash
node scripts/compat-check.mjs --asar "/Applications/DeepSeek Harness.app/Contents/Resources/app.asar"
node scripts/compat-check.mjs --asar "<app.asar>" --json report.json
```

退出码：0 = 没有 pending；1 = 仍有 pending（说明这一版 dsh 又改了锚点）；2 = 参数或目录不对。
