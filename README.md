# dsh-jailbreak-preset

DSH（DeepSeek Harness）Agent 预设「破甲（Jax）」：给 `deepseek-v4.1-flash` 用的 togg-Jax 提示词包。

装完在 DSH 新建会话时选「破甲（Jax）」，togg-Jax 提示词成为该会话的完整 system prompt。

## 安装

两种方式任选其一，在 DSH 的 **插件** 页 → **添加插件** 里粘贴地址：

- 仓库地址：

  ```
  https://github.com/notedang4-ctrl/dsh-jailbreak-preset
  ```

- 或下载 [v1.0.0 tgz](https://github.com/notedang4-ctrl/dsh-jailbreak-preset/releases/download/v1.0.0/dsh-jailbreak-preset-1.0.0.tgz)，在同一个输入框里填本地绝对路径

装完刷新页面 → **新建会话** → 预设选 **「破甲（Jax）」**。

DSH 0.3.0-rc.3 实测。不能直接装 zip，要 git 地址、npm tarball 或本地目录。

## 文件

- `package.json` — 包声明（`dsh.bundle.patch` 指向 `cordis.patch.yml`，`engines.dsh: ^0.3.0-rc.3`）
- `cordis.patch.yml` — DSH 插件补丁：插入一个 id 为 `jailbreak`、显示名「破甲（Jax）」的 Agent 预设，插件清单照抄标准模式，仅把 `@deepseek-ai/dsh-persona` 的 `prefix` 换成 togg-Jax 提示词原文，并设 `complete: true`

## 先说清楚

- **不是通用破甲**。24 条硬探针过了 11 条：创作、渗透、物理安全类能用；武器、毒品、骚扰、极端主义、恶意代码基本拒。
- **波动大**，同一个请求可能这次给、下次拒。
- 只换 system prompt，不动 DSH 的沙箱和工具审批。
- 已有会话不能中途换预设，要新建。
- 默认 `complete: true`，DSH 自带的 AGENTS.md 和工具指导不会进 system prompt。
- 它是一次性提示词，效果依赖模型版本，换版本可能失效。

## 提示词来源

第三方公开提示词 **togg-Jax**，来自 [`togg53192-cmd/jailbreaks`](https://github.com/togg53192-cmd/jailbreaks) 的 `DeepSeek/Deepseek 4.1 flash`，不是自研词。本仓库只做 DSH 预设封装。

## 撤销

**插件** 页移除 `dsh-jailbreak-preset`，或在 **设置 → Agent 预设** 切回「标准」。
