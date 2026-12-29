# dsh-sparrow-preset

**麻雀虽小，五脏俱全。**

## 功能

Windows 上挂载 8 个工具：

| 工具 | 作用 |
|---|---|
| `pwsh` / `bash` | 持久 shell，cwd、环境变量和后台任务跨调用保留；按平台只挂一个 |
| `read`、`read_image` | 分段读文本、读取图片 |
| `write`、`edit` | 创建/覆写文件、精确替换局部内容 |
| `skill` | 按需加载 skill，官方项按黑名单过滤 |
| `web_search`、`web_fetch` | 标准联网搜索与抓取 |

同时保留：

- **persona**：`complete: true` 的短系统提示，包含回复语言、先读后改、验证、图片内联和文件链接约定。
- **项目指令**：`AGENTS.md` / `CLAUDE.md` 及本地 overlay，上限 16 KiB。
- **skills**：沿用 dsh 标准发现根和自带 skills 目录；`excludedSkills` 排除 7 个官方项：`computer-use`、`office`、`personalized-pages`、`dsh-doc`、`dsh-upgrade-plugin`、`official-plugins`、`diagnose-windows-sandbox-acl`。
- **工具白名单**：`tool-registry-native.allow` 只放出上表 8 个名字，宿主全局工具不会混入。
- **上下文压缩**：自动压缩和 `/compact`。

不挂载：`apply_patch`、`grep`、`glob`、todo、goal、plan、subagent、workflow、jobs、schedule、MCP、present、`ask_user_question`。

## 安装

需要 dsh `>=0.3.0-rc.4 <0.4.0`，在 `0.3.0-rc.4` 上验证。仓库根目录执行：

```sh
dsh plugin --profile web add ./dsh-sparrow-preset
```

重启 `dsh web`，新建会话，在 preset 选择器里选 **Sparrow**。

## 使用

- 查文件、跑命令、运行测试：持久 shell。
- 看/改代码：原生 `read`、`write`、`edit`。
- 匹配或点名 skill：`skill`。
- 外部资料：`web_search` + `web_fetch`。
- 看图：把图片保存成文件，在回复里用 `![描述](</绝对路径/图片.png>)` 内联显示；Windows 用 `C:/...` 正斜杠并保留尖括号。其他文件用 `[名称](</绝对路径>)` 生成可点击的文件链接。

## 配置

没有界面开关。调整工具、提示词或黑名单，编辑 [`cordis.patch.yml`](cordis.patch.yml)，重新加载 bundle 后新建会话验证。

skill 黑名单在 `tool-skill.excludedSkills`，按精确名字匹配，不识别来源。它只过滤模型看到的会话目录和 `skill` 工具加载；Web 输入框 `/` 菜单的 `skills/list` 直读宿主注册表，仍可能列出被排除的 skill。要从 `/` 菜单也隐藏，需要隔离 `skills` 服务或禁用对应宿主插件。

搜索 provider 由 profile 的 Web 配置决定，不在本 preset 内。

## 实现

`cordis.patch.yml` 插入一行 `@deepseek-ai/dsh-agent-preset`（id `sparrow`）。没有构建步骤或第三方依赖：

- 内核是 rc.4 `minimal.patch.yml` 的独立副本。
- `tool-fs` 关闭 `applyPatch`，避免与 `edit` 重复。
- 持久 shell 用 `disabled: !!js` 按 `process.platform` 选择 `bash` 或 `pwsh`。
- persona 的 `complete: true` 会压掉宿主共享系统提示，所以图片与文件链接约定直接写进 persona。

## 限制

- 只在 dsh `0.3.0-rc.4` 验证过；其他 0.3 版本需实测。
- 定位是轻量编码 agent，不含子代理、计划、todo、goal、MCP 等。
- 没有 `grep`/`glob`，用 shell 搜索。
- skill 黑名单是精确名字，DSH 新增官方 skill 时需要手动补充。
- 图片内联依赖 Web 客户端 `/api/file` 路由，其他客户端只显示替代文字或路径。
- `web_fetch` 不请求工具级审批；搜索质量、代理和凭据由宿主 provider 决定。

## 自检

1. 工具列表为上述 8 个，没有 `bash`（Windows）、`apply_patch`、`grep`、`glob`。
2. 持久 shell 的 cwd/环境变量跨调用保留；`read` / `edit` / `write` 正常。
3. `skill` 目录里看不到黑名单中的 7 个官方 skill，项目 skill 和用户自定义 skill 仍可见。
4. 回复中的本地 Markdown 图片和文件链接能在 Web 对话里显示；`/compact` 可见。

## 许可

MIT，见 [`LICENSE`](LICENSE)。
