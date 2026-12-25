# dsh-sparrow-preset

**麻雀虽小，五脏俱全。**

## 功能

Windows 上挂载 8 个工具：

| 工具 | 来源 | 作用 |
|---|---|---|
| `pwsh` / `bash` | `@deepseek-ai/dsh-tool-pwsh-persistent` / `@deepseek-ai/dsh-tool-bash-persistent` | 持久 shell：cwd、环境变量、函数和后台任务在调用间保留；按平台只挂一个 |
| `read`、`read_image` | `@deepseek-ai/dsh-tool-fs` | 带行号分段读文本；读支持的图片 |
| `write`、`edit` | `@deepseek-ai/dsh-tool-fs` | 创建或完整写文件；按精确文本替换局部内容 |
| `skill` | `@deepseek-ai/dsh-tool-skill` | 按名称加载适用 skill 的正文；平时只提供名称和摘要目录 |
| `web_search`、`web_fetch` | `@deepseek-ai/dsh-tool-web` | 标准联网搜索与抓取；后端由 profile 的 Web 服务配置决定 |

另外保留：

- **短系统提示（persona）**：直接沿用 minimal 的 `complete: true`、`includeRuntimeContext: false` 和一句英文提示。DSH 的其他系统提示片段不再叠加，减少每轮固定开销。
- **项目指令**：`AGENTS.md` / `CLAUDE.md` 及 DSH 支持的本地 overlay；用户全局链和项目链分别限制在 16 KiB。
- **skills**：使用 dsh 标准 skills 发现根和自带 skills 目录，正文按需加载。不需要额外安装第三方 skill 包才能启用该能力。
- **工具白名单**：preset 内挂载一个原生工具注册表，只放出上表八个名字。这样 Web 宿主全局挂载的 `cua_run_code` 等工具不会混进 Sparrow 的请求，也不影响其他 preset。skill 目录首批排除了三个与精简工具面不匹配的内置项：`computer-use`、`office`、`personalized-pages`；其余已发现技能照常显示。
- **上下文压缩**：保留自动压缩和 `/compact`。

明确没有挂载：`apply_patch`、`grep`、`glob`、todo、goal、plan、subagent、workflow、jobs、schedule、MCP、present、`ask_user_question`。代码查找和命令执行走 shell；文件读取和修改优先用原生 `read` / `write` / `edit`。

## 安装

需要 dsh `>=0.3.0-rc.4 <0.4.0`，由 `package.json` 的 `engines.dsh` 声明。只在 `0.3.0-rc.4` 上验证过。profile 已有 `dsh-base` 和 `dsh-web-app` 即可，所有被引用的包都随 dsh 安装，不需要安装额外依赖。

在仓库根目录执行：

```sh
dsh plugin --profile web add ./dsh-sparrow-preset
```

也可以在 Web 界面的插件页添加本地目录，或由 agent 调用 `plugin_manager` 的 `install_bundle`。安装完重启 `dsh web`，新建会话，在 preset 选择器里选 **Sparrow**。

## 使用

选中 Sparrow 后直接用自然语言提任务。它会用小而完整的工具面工作：

- 查文件、跑命令、运行测试：持久 shell。
- 看代码或文档：`read`；改代码：`edit`，创建/整文件替换：`write`。
- 匹配到 skill 或你点名某个 skill：`skill`。
- 需要外部资料：`web_search`，需要原文时再 `web_fetch`。

想换回其他组合，在 preset 选择器里切回 `standard` 或内置 `minimal` 即可；已有会话不会被改写。

## 配置

preset 自身没有界面开关。要调整工具、提示词或预算，编辑 [`cordis.patch.yml`](cordis.patch.yml) 后让 dsh 重新加载该 bundle，并新建会话验证。

搜索使用哪个 provider 是宿主级设置，不在 preset 里配置。内置 `dsh-tool-web` 会根据当前模型路由和 provider 的就绪状态决定是否向模型提供 `web_search`；官方搜索缺凭据时可能只显示 `web_fetch`。若 profile 把 `searchProvider` 指向 `search-bird`，不需要修改本 preset。

## 实现

仓库只有清单、声明式 patch、本地化和图标，没有构建步骤或第三方依赖：

```text
dsh-sparrow-preset/
├── cordis.patch.yml
├── package.json
├── icon.svg
└── locale/{en,zh}.json
```

`cordis.patch.yml` 插入一行 `@deepseek-ai/dsh-agent-preset`，id 为 `sparrow`。内核部分来自 rc.4 的 `@deepseek-ai/dsh-web-app/presets/minimal.patch.yml`，是独立副本而非运行时继承，所以 dsh 升级不会静默改动 Sparrow 的行为。

`tool-fs` 设置 `applyPatch: false`，因为 `edit` 开启时它默认还会注册 `apply_patch`。持久 shell 的 `bash`、`pwsh` 相关行用 Loader 的 `disabled: !!js …` 表达式按 `process.platform` 选择：Windows 只启用 `pwsh`，其他平台只启用 `bash`。

`tool-registry-native` 的 `allow` 列表作用域只在 Sparrow 内：它确保宿主全局注册的其他工具（例如 Web 的 `cua_run_code`）不会突破上述工具面。allow 同时保留 `bash` 和 `pwsh`，实际只会出现当前平台挂载的那一个。

## 限制

- **兼容性是声明范围，不是验证结论。** `>=0.3.0-rc.4 <0.4.0` 覆盖 dsh 0.3 系列，方便在后续小版本上先跑；目前只在 `0.3.0-rc.4` 验证。升级 dsh 后先开新会话检查工具列表再长期使用。
- **它仍是一个编码 agent，不是通用大而全 harness。** 没有子代理、计划模式、todo、goal、定时任务、文档工具或 MCP。需要这些时换 preset。
- **没有 `grep`/`glob`。** 用 shell 自带的搜索工具（如 `rg`、`git grep`、`Select-String`）；dsh 内置的 `dsh-tool-fs-search` 以后可按需加入。
- **skills 不是内置知识包。** `skill` 只提供发现与加载能力；可用内容来自项目、用户目录和 dsh 自带技能。依赖缺失工具的 skill 即使出现在目录里也可能无法完整执行。
- **目录经过轻度筛选。** `computer-use`、`office`、`personalized-pages` 已从 Sparrow 的会话目录和按名加载中排除；需要它们时换回标准 preset。
- **`web_fetch` 不请求工具级审批。** 它受宿主 HTTP provider 约束，默认输出上限较大；不要让它抓取不可信或敏感的私有地址。
- **搜索质量、代理和凭据不在 preset 里。** 这些由宿主 provider 决定。若用 search-bird，它依赖的系统提示前缀说明会被 `complete: true` 压掉；前缀路由仍能用，但模型不会自动看到那份说明。

## 自检

新建会话选择 Sparrow，确认：

1. Windows 工具列表是 `pwsh`、`read`、`read_image`、`write`、`edit`、`skill`、`web_search`、`web_fetch`，没有 `bash`、`apply_patch`、`grep`、`glob`。
2. `pwsh` 的 cwd/环境变量可跨调用保留；`read` 返回带行号内容，`edit` 能改文件，`write` 能创建文件。
3. 项目里的 `AGENTS.md` 在首轮进入上下文；`skill` 能列出并加载当前可用的 skill。
4. `web_search` 能返回来源且 `web_fetch` 能抓取公开页面（或确认宿主当前只提供抓取的原因）。
5. 输入 `/compact` 可见。

## 许可

MIT，见 [`LICENSE`](LICENSE)。内核工具选择与持久 shell 配置取自同一安装中的 DSH 内置 Web preset。
