# dsh-sparrow-preset

**麻雀虽小，五脏俱全。**

## 功能

Windows 上挂载 11 个工具：

| 工具 | 作用 |
|---|---|
| `pwsh` / `bash` | 每次调用新起一个 shell 进程；支持后台任务，超时自动转后台；按平台只挂一个 |
| `job_output`、`job_list`、`job_kill` | 后台任务：取增量输出、列清单、取消；任务结束时会话会被唤醒 |
| `read`、`read_image` | 分段读文本、读取图片 |
| `write`、`edit` | 创建/覆写文件、精确替换局部内容 |
| `skill` | 按需加载 skill，官方项按黑名单过滤 |
| `web_search`、`web_fetch` | 标准联网搜索与抓取 |

同时保留：

- **persona**：`complete: true` 的短系统提示，包含回复语言、先读后改、验证、图片内联和文件链接约定。
- **项目指令**：`AGENTS.md` / `CLAUDE.md` 及本地 overlay，上限 16 KiB。
- **skills**：只用 dsh 标准发现根，不额外挂 `dsh-agent-preset` 自带 skills 目录——那里只有 `dsh-doc` 和 `dsh-upgrade-plugin`，本就在黑名单里；`excludedSkills` 排除 7 个官方项：`computer-use`、`office`、`personalized-pages`、`dsh-doc`、`dsh-upgrade-plugin`、`official-plugins`、`diagnose-windows-sandbox-acl`。
- **工具白名单**：`tool-registry-native.allow` 只放出上表 11 个名字，宿主全局工具不会混入。
- **上下文压缩**：自动压缩和 `/compact`。

不挂载：`apply_patch`、`grep`、`glob`、todo、goal、plan、subagent、workflow、schedule、MCP、present、`ask_user_question`、持久 shell（PTY）。

## 安装

需要 dsh `>=0.3.0-rc.4 <0.5.0`（写在 `engines.dsh` 里），在 `0.4.0-rc.2` 上验证。这个 preset 只引用 dsh 自带包，所以范围放宽到覆盖 0.3；但 shell 与后台任务那三层是按 0.4 web 层的行为挂的，0.3.x 上没实测过。仓库根目录执行：

```sh
dsh plugin --profile web add ./dsh-sparrow-preset
```

重启 `dsh web`，新建会话，在 preset 选择器里选 **Sparrow**。

## 使用

- 查文件、跑命令、运行测试：`pwsh` / `bash`，每次调用是全新进程，要换目录用 `workdir` 参数或绝对路径。
- 编译、跑测试、起服务这类长任务：带 `run_in_background: true` 启动，拿到 job id 后继续做别的；完成时宿主会往会话注入完成消息并唤醒空闲的 agent，再用 `job_output` 取输出。不带这个参数也可以，超过工具超时会自动转成后台任务。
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

- 内核是 `0.4.0-rc.2` 的 `minimal.patch.yml`：短 persona、`read_image`、上下文压缩。
- shell 与后台任务这一层取自 `standard`：`dsh-tool-bash` / `dsh-tool-pwsh`（非持久，`enableRunInBackground` 与 `promoteOnTimeout` 默认开）+ `dsh-tool-jobs`。Web 层在宿主平面禁用了这几行，preset 必须自己挂。
- 不用 `minimal` 的 `persistent-shell`（PTY 持久 shell）：它没有 `run_in_background`，长任务只能靠轮询同一个 shell。
- `tool-fs` 只写 `applyPatch: false`（其余开关默认就是全开），避免与 `edit` 重复。
- `skill-filesystem` 不传 `customSkillDirs`：自带 skills 目录只有那两个被排除的 skill。
- shell 用 `disabled: !!js` 按 `process.platform` 选择 `bash` 或 `pwsh`。
- 其余行都不写 config，直接用宿主默认值（`tool-web` 例外，只把 `searchTimeoutMs` 从 30 s 提到 60 s）。
- persona 的 `complete: true` 会压掉宿主共享系统提示，所以图片与文件链接约定直接写进 persona。

## 限制

- 只在 dsh `0.4.0-rc.2` 验证过；`engines.dsh` 放宽到 `>=0.3.0-rc.4 <0.5.0`，但 0.3.x 未实测：`tool-pwsh`/`tool-bash`/`tool-jobs` 这三行是 0.4 web 层禁用宿主行之后必须自挂的，若某个 0.3 版本没有 `@deepseek-ai/dsh-tool-jobs`，这一行会起不来。
- 没有持久 shell：cwd、环境变量不跨调用保留，换目录传 `workdir`。
- 后台任务是进程内的：重启 `dsh web` 后旧 job 不再可查。
- 定位是轻量编码 agent，不含子代理、计划、todo、goal、MCP 等。
- 没有 `grep`/`glob`，用 shell 搜索。
- skill 黑名单是精确名字，DSH 新增官方 skill 时需要手动补充。
- 图片内联依赖 Web 客户端 `/api/file` 路由，其他客户端只显示替代文字或路径。
- `web_fetch` 不请求工具级审批；搜索质量、代理和凭据由宿主 provider 决定。

## 自检

1. 工具列表为上述 11 个，没有 `bash`（Windows）、`apply_patch`、`grep`、`glob`。
2. `pwsh` 正常返回；`run_in_background: true` 返回 job id，`job_list` 能看到它，结束后会话收到完成消息，`job_output` 能取到输出，`job_kill` 能取消。
3. `read` / `edit` / `write` 正常。
4. `skill` 目录里看不到黑名单中的 7 个官方 skill，项目 skill 和用户自定义 skill 仍可见。
5. 回复中的本地 Markdown 图片和文件链接能在 Web 对话里显示；`/compact` 可见。

## 许可

MIT，见 [`LICENSE`](LICENSE)。
