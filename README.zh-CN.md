# OpenCode Crew

[English](README.md) | 简体中文

OpenCode V2 插件：文件化角色、按需委派，Root 保持正常执行能力。简单事情直接做，复杂事情分工做，结果按风险核查。

## 角色设计与工作方式

![角色协作：Root 可直做；专家按需委派](docs/role-collaboration.png)

可编辑源文件：[`docs/role-collaboration.svg`](docs/role-collaboration.svg)。

简单明确的任务由 Root 直接完成并验证；复杂任务按需委派给专家，由 Root 核查结果后交付。四类专家不是固定流水线，也不要求每次全部参与。

任务包里写了 Approach，不等于要派 architect。architect 只在需要可引用的 plans/ 契约时上场；不要每条用户消息都先走规划阶段。问答/解释由 Root 直接回答，步骤已定的小后续用短 Approach 派 engineer。写入 plans/ 的方案须写明何时重规划，供 Root 判断，不自动开 architect。

长方案中途换会话（含 provider 中断后新开）时，从已有 plans/ 与证据续做，不要当新目标重开 architect；只有三门成立才重开 architect 或改计划。这不是空闲自动续跑，也不引入状态机或自动再注入。architect 被 Root 派出之后，先探索仓库，只通过 Root 问仓库答不了的不可逆主人决策；这不改变出场条件。

### 并行现状

Root 策略规定同一 cwd 同时只有一个写入者，Root 与 engineer 不同时修改；写入结束后再独立审查。仅不同目录的独立任务才考虑并行。

GPT 与 Claude 提示风格的轻量差异（角色可选附录 + 运行时短 hint，非整段双轨 preset）见 [`docs/model-family-prompts.md`](docs/model-family-prompts.md)。
Ticket/Session/Assignment 映射与结构化 `Report` 六态（对照 dsh、不引入 Source/Eval/Policy）见 [`docs/dsh-mapping.md`](docs/dsh-mapping.md)。
会话页只读 Crew 侧栏（Alerts / Delegations / Subagents）见 [`docs/sidebar-ui.md`](docs/sidebar-ui.md)。包导出 `opencode-crew/tui`（`dist/tui.js`）供宿主 TUI 加载；提醒区覆盖 crew_task 的权限请求以及 `waiting` / `blocked` / `failed`，按 failed → blocked → 权限 → waiting 排序。Crew claim 故障会被隔离：显示可见回退并有界自动重试，而不是整块槽位消失。
角色权限合并语义、`external_directory` 改为继承、以及仍开放的 `webfetch` 风险见 [`docs/role-permissions-review.md`](docs/role-permissions-review.md)；该文也写明当前产品决定：Root 仍是 `permissions: []`，「只派四类专家」目前靠提示而非父级 `subagent` 白名单。宿主升级后的复核清单见 [`docs/role-permissions-host-checks.md`](docs/role-permissions-host-checks.md)。

原生委派仍由宿主控制，不自动隔离。另有显式 `crew_task_*` 工具，将手工准备的 worktree 绑定到独立 engineer 会话，并使用受限本地 ledger 与锁；它不是调度器、DAG 或自动 worktree 管理器。私有宿主已运行两个真实 engineer 任务，但未验证执行时间重叠。

## 安装与配置

插件 SDK 依赖基线为 `@opencode/plugin` **2.3.0**。本机对照基线为 OpenCode **v2.4.2**（2026-11-27）；尚未按 [`docs/role-permissions-host-checks.md`](docs/role-permissions-host-checks.md) 在 2.4.2 上重跑。插件 SDK 依赖、实际运行宿主版本与历史验收版本的区别见 [`docs/host-versions.md`](docs/host-versions.md)。阶段 1 私有宿主验收使用 **2.2.5**；阶段 2 的 S1–S3 有本地测试，S4 已在私有 2.2.5 夹具完成周转并留有 CLI 证据，S5 已在私有夹具完成双行为任务与串行整合试运行；均未接触真实 ledger。无需手工复制角色或运行安装脚本。

### 从 GitHub 安装（推荐）

```sh
opencode plugin add github:bioShaun/opencode-crew
```

也支持完整 Git 地址：

```sh
opencode plugin add git+https://github.com/bioShaun/opencode-crew.git
```

安装后，在已有 `opencode.json(c)` 中找到安装命令添加的 Crew 插件项，将它改成下方对象形式以配置模型。**替换该项，不要再追加第二份。** 仓库自带预构建入口，使用者无需手工创建角色或运行构建命令。`package.json` 刻意不使用 npm 生命周期脚本名（`build`、`prepare`、`prepack`、`install`、`postinstall`、`preinstall`），也不带 `workspaces` 字段：只要出现其中任意一个，npm 就会先执行 git 依赖准备步骤，而部分编译版 OpenCode 二进制在该步骤会重新拉起自己的 CLI，报 `git dep preparation failed`。`dist/` 已提交，安装时不需要构建。

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    {
      "package": "github:bioShaun/opencode-crew",
      "options": {
        "models": {
          "root": "provider/root-model#high",
          "architect": "provider/architect-model#high",
          "engineer": "provider/implementation-model#medium",
          "explorer": "provider/fast-model",
          "reviewer": "provider/review-model#high"
        },
        "steps": { "engineer": 80, "reviewer": 30 },
        "engineerInstructions": [
          "临时和中间文件放在项目内，禁止使用 /tmp；子进程同样遵守。",
          "重活先执行项目的资源预检，再按项目规定通过调度器提交。"
        ],
        "modelDisplay": "inline",
        "modelAliases": { "provider/model": "h4-lite" },
        "reviewGate": { "mode": "remind", "maxFiles": 5, "maxReminders": 2 }
      }
    }
  ],
  "default_agent": "root"
}
```

别名和 `modelDisplay` 只属于插件 options，不能写入配置档；档生效时这两项仍沿用 options 中的值。这两项由 server 部分读取后经 RPC（`opencode-crew-display`）推给侧栏——在 OpenCode v2.4.1 上观察到宿主不会把 `plugins[].options` 转发给插件的 TUI 部分；v2.4.2 发行说明未宣布改变，该 RPC 仍保留。宿主没有这条 RPC 时，侧栏回落到 `cli.json` 里同一个包的 options，因此在 `cli.json` 写 `modelAliases` / `modelDisplay` 同样有效。两种方式都要重开 TUI 才生效，不会热更新。`modelAliases` 最多 64 项，键为 `provider/model`（不含 variant），值为 1–12 字符。

`reviewGate` 默认 `{ "mode": "off" }`。`mode` 取 `off`、`remind`、`enforce`。它看 Root 所在目录和每个 active `crew_task` 的 worktree，命中条件是：改动文件数超过 `maxFiles`、删除或改名了测试、碰到敏感路径（默认 `**/AGENTS.md`）、任务引用了 `plans/*.md` 方案且改动多个文件、超出任务 scope，或清单无法完整采集。命中时插件往 Root 会话注入一条 `[crew-review-gate]` 消息；处理方式是派 reviewer，或在回复里写一行 `Review-Skip: <具体理由>`（至少 10 个字符），它会被记录并停止该条提醒。`remind` 每组改动只提醒一次（会话总量上限为 `maxReminders` 的 5 倍）；`enforce` 在每个 Root 回合结束时重发，直到同一组改动达到 `maxReminders` 次后放行。「已覆盖」指存在不早于最新改动文件的 reviewer 子会话，不证明审查通过。提醒不阻塞回合，也不改变 `crew_task` 的 stop → close 顺序。其余键：`planMinFiles`（设 0 关闭该规则）、`testGlobs`、`sensitiveGlobs`、`ignoreGlobs`。`mode` 不为 `off` 时还会注册只读工具 `crew_review_gate`，用于查看门禁当前的判断；它不推进基线，也不消耗提醒次数。当前 living 语义、限制、上线状态与 `enforce` 证据缺口见 [`docs/review-gate.md`](docs/review-gate.md)。

以上是待替换的占位模型，provider、凭证和模型可用性由目标机配置提供，包内不包含密钥或具体模型默认值。`models` 可省略部分角色；省略表示遵循 OpenCode 原生模型继承规则，不是字符串 `inherit`。子代理继承父会话模型；主会话保持其已选模型。`/crew` 会显式选择已配置的 Root 模型，未配置则保留当前会话模型。当 `models.engineer` 和调用方 Root 会话都拿不出模型时，`crew_task_start` 在写 ledger 或创建会话之前以 `MODEL_NOT_CONFIGURED` 拒派；同 key 重放已有记录不做该检查。

`engineerInstructions` 是可选配置。非空数组会作为 `## 项目补充规则` 小节追加一次到 **engineer 角色 system**，位于共享正文和适用的模型族附录之后。它刻意不注入 `crew_task_start` 任务包，因此原生 engineer 会话与 worktree engineer 获得同一组项目规则，且不会重复出现。默认值为 `[]`：未配置时，engineer system 和任务包都不出现 `slot`，也不包含“禁止使用 `/tmp`”。值必须是去除首尾空白后非空的单行字符串（最多 32 项，每项最多 2000 字符，总计最多 8000 字符）；含 `\r` 或 `\n` 的原始项在注册前被拒绝，避免多行内容破坏小节结构。插件只把配置文本当作受信任的项目提示：不解析、不执行其中的命令，不授予权限，也不安装依赖。配置者必须确保所称工具和权限在目标环境真实存在。特别是当前 engineer 角色默认 deny `execute`，仅配置 slot 文案不会赋予执行能力。

不要覆盖现有完整配置，保留 provider 和其他插件。不要再在 `agents` 配置或自动发现的 `agents/*.md` 中定义 Crew 的五个同名角色，否则宿主的合并规则可能覆盖模型/提示词或追加权限。旧 planner-only 用户先备份并移出旧角色文件，再删除其配置块，不能同时启用两个编排包。

支持固定分支、标签或完整 commit，例如 `github:bioShaun/opencode-crew#main`。生产使用可固定经过验证的完整 commit。检查或更新可使用 `opencode plugin check` / `opencode plugin update`；完整 commit 固定的插件不随分支更新。

### 本地目录 / 离线分发

也可将完整仓库放到任意固定位置，将 `package` 改为该目录的绝对路径（例如 `/home/you/opencode/opencode-crew`）。插件不依赖特定安装路径。

可分发 `npm pack` 生成的 tgz，目标机解压到固定目录后按本地路径加载。`plugin add` 不接受 tgz 目标。归档与 Git 仓库均自带 `dist/index.js`，YAML 解析器已经打包，不要求额外安装解析依赖。从源码修改后分发前执行 `bun install && bun run compile`。运行仍依赖宿主 OpenCode V2 的插件 SDK。当前没有发布 npm，不要用裸包名从 npm 安装。

### 运行副本与发布

不要把开发目录长期当作运行目录：宿主会在文件变化时重载，插件加载失败会让五个角色同时消失。当前运行安装跟踪 `github:bioShaun/opencode-crew#main`（2026-11-25 已验证：推送 main 后宿主先报告 update available，数分钟内自动切到新缓存入口，五角色仍在）。生产使用可改为固定经过验证的完整 commit；完整 commit 固定的插件不随分支更新。从本地路径改指 GitHub 包时，若未预热插件缓存，可能出现短暂的角色缺失空窗。原先的运行副本做法（`git clone` 到固定目录，本机曾用 `/project/glx/scripts/opencode-crew-live`，把 `package` 指向它，再 ff-only 合并 + `/reload`）仅保留为回滚/备用路径。完整手册与证据见 [`docs/run-copy-release.md`](docs/run-copy-release.md)、[`plans/evidence/github-install-switch-2026-11-25.md`](plans/evidence/github-install-switch-2026-11-25.md)。

## 使用

- `/crew`：切换到 Root 和已配置的 Root 模型，不发送空模型请求。
- `/crew <任务>`：切换并提交任务；保留附件、技能和投递方式。
- `default_agent: root` 用于未选角色的新会话，不强行改变已有会话；已有会话使用 `/crew`。
- 模型/步数/engineerInstructions 在插件 options 修改，按 OpenCode 配置热加载机制生效，无需重启服务。热更新作用于下一次 provider 请求：会话 system 并非创建时快照，运行中 engineer 的下一轮同样按新配置重组；若要求规则在任务期内稳定，等任务结束再改。
- 向已归档会话发消息（crew 侧会触发的是 `session.prompt` / `session.synthetic`，例如 `/crew`、审查门禁提醒、`crew_task` 跟进）可能被宿主自动解档。`session.interrupt` 是否也解档，未在 2.4.2 typings / 发行说明中确认，不要写成已证实。

### Crew 配置档（profiles）

配置档是一个小 JSON 文件，整体替换五个角色的 `models`、`steps` 和 `engineerInstructions`，因此无需改写 `opencode.json(c)` 就能切换模型组合。配置档完全可选：没有档目录、没有 `active` 指针时，插件行为与 options 配置逐字一致。

- 目录：设置了 `$OPENCODE_CREW_PROFILES_DIR` 时只用它（设为空字符串表示彻底关闭）；未设置时用 `${XDG_CONFIG_HOME:-~/.config}/opencode/crew-profiles`。
- 档文件：`<name>.json`，文件名主干即档名（`fast.json` → `/crew-profile fast`）。档名只允许小写 `a-z`、数字、`.`、`_`、`-`，不含路径分隔符。
- active 指针：同目录下的 `active` 文件，内容为一行的档名。可以手改或删除；插件从不改写档文件。

```json
{
  "models": {
    "root": "provider/model#high",
    "architect": "provider/model",
    "engineer": "provider/model#medium",
    "explorer": "provider/model",
    "reviewer": "provider/model#high"
  },
  "steps": { "engineer": 40 },
  "engineerInstructions": [
    "临时文件与中间产物留在项目内，禁止使用 /tmp，包括子进程。"
  ]
}
```

三个字段都可选，`{}` 是合法档。示例只用占位符：包内不提供任何档文件，也不含真实 provider 或模型默认值。档文件按与插件 options 相同的规则校验 `models` / `steps` / `engineerInstructions`，但不接受 `modelDisplay` 或 `modelAliases`。单个档损坏只按档名报错，不影响其他档，也不阻止插件加载。

命令（仅 TUI 侧注册；server 命令没有 UI 输出通道，无法回报成功或损坏原因）：

- `/crew-profile`：打开选择面板（`Enter` 切换，`Esc` 取消），末项为关闭档位。
- `/crew-profile <name>`：直接切换。
- `/crew-profile list`：列出档目录、可用档、当前档与逐档错误。
- `/crew-profile off`：回到 options 配置。

替换语义是**整档替换**，不是合并：档里没有的字段即被清空，不会从 `opencode.json` 继承。特别是档生效时，插件 options 里的 `engineerInstructions` **不会**叠加。缺 `models.<role>` 表示原生继承（子代理跟随父会话模型，Root 保留会话已选模型）；缺 `steps.<role>` 回落到角色 Markdown frontmatter。除这三个字段外一律不动：provider、权限、description、角色正文、其他 agent 与其他插件都保持原样。

生效时机：`/crew` 和 `crew_task_start` 每次调用都重新读指针，下一条命令立刻用上新档；角色 system、steps 与 model 跟随切换后的 `agent.reload()`，若宿主重载失败则切换仍成功但给出 warning，定义在宿主下次重载后对齐。手改档文件本身不会触发 `agent.reload()`；需要立即更新五个角色的 system/steps 时，请执行宿主 `/reload`，或切换到另一个档再切回。已在运行的 engineer 会话保持原模型。档生效时侧栏 footer 显示 `profile: <name>`，回退时显示 `profile: off ⚠` 与原因；无档且无错误时 footer 不渲染任何内容。

失败不影响加载：档缺失、不可读、内容损坏、指针非法或目录不可读，一律回退到 options 配置，并在 `list` 与 footer 给出可读原因，保证 `/crew-profile off` 始终可用。文件格式细节、错误码以及与 `opencode.json` 的边界见 `docs/crew-profiles.md`。

### 显式 worktree 任务

从**主工作区根目录**的 Root 会话调用 `crew_task_start`，参数为 `{key, directory, baseline, scope, goal, acceptance, check}`；`scope` 是精确相对文件路径或以 `/` 结尾的目录前缀数组，不是 glob。`crew_task_status` 接受 `{taskID?}`，`crew_task_stop` 接受 `{taskID}`。这是插件管理的独立会话，不是原生子代理隔离，也不会自动隔离所有委派。

手工准备 sibling detached worktree，主工作区与目标均须 clean 且处于同一完整 commit OID（主工作区脏时不要执行示例）：

```sh
git status --porcelain
baseline=$(git rev-parse HEAD)
git worktree add --detach ../crew-task "$baseline"
git -C ../crew-task status --porcelain
git -C ../crew-task rev-parse HEAD
# directory 使用 ../crew-task 的绝对路径，baseline 使用 $baseline。
```

最多保留两个未结案写任务预留；没有 release 或 cleanup 接口，idle、error 和 stop 都不释放。ledger 位于 `<git-common-dir>/opencode-crew-stage1`；崩溃遗留锁不会自动抢占，不应把手删 ledger 当正常操作。同 key、owner 和输入重放只返回原记录，不重投、不续跑，包括原记录已结案的情况。retry 是新的 Assignment，必须使用新 key；已结案的旧 key 不会重新投递。受管 retry 关闭不等于自动 resume。stop 最多请求一次中断，不能确保进程树停止，进程安全始终为 `unconfirmed`。worktree 和 scope 均不是 OS 沙箱；人工整合前须审查实际差异并独立确认安全，无法确认时保留现场及预留。结案后需要释放容量时，使用下文离线 `plan`/`apply` 维护流程；不得删除 registry 或锁。

普通工具拒绝返回稳定的 `error.code`、简短 `message` 和可执行的 `nextAction`；比较失败时还提供脱敏的 `details`。按该动作处理，不要盲目重试。`stop` 不会释放预留。完整调用契约见各工具 description。

### Registry v2 与离线维护（阶段 2 S1–S3）

v2 registry 将已结案任务保留为永久幂等墓碑，因此无需删除 key、owner、baseline 或 cwd 历史即可释放容量。三个在线工具输入不变：closed key 重放返回原 closed 记录，零 create/prompt/interrupt；不带 `taskID` 的 `crew_task_status` 仍只列 active，显式 `taskID` 可查该 owner 的 closed；`crew_task_stop` 命中 closed 不中断；retry hook 对历史绑定仍置 `retry:false`。closed 记录不能重新进入 transition。v1 从不隐式迁移：v1 继续按原语义工作，旧 reader 会拒绝 v2，而不是把它当空库。

离线维护是本地操作者入口，不是在线工具，也没有新增面向模型的 release/cleanup 工具：

```sh
bun src/maintenance-cli.ts plan  operation.json
bun src/maintenance-cli.ts apply plan.json
```

操作只有 `migrate`、`close`、`open-period`。`plan` 只读，并把请求绑定到当前 generation、registry 摘要、预期变更和证据闭包。`apply` 要求冻结的授权与证据包，重新核验计划与证据，写入备份和不可变归档，然后用一次原子替换提交 registry；响应丢失时从已存 operationID 重放，不会二次写入。**首次 `close` 要求权威 active 记录已处于 `stop_requested` 或 `stop_unconfirmed`**（`verifyClose` 对其它状态如 `submitted` 以证据不足拒绝）。须先 `crew_task_stop`，再准备证据包并离线 close；stop 仍最多一次 interrupt，不证明进程树已停，也不释放预留。`close` 只把预留移入历史：不证明进程已停止，不清理、不合并，worktree 字节保持不变。`open-period` 要求 active=0 且新 baseline 合法、主工作区 clean。证据、授权或排空依据缺失时保持 blocked，预留不释放。

CLI 的 stdout 只输出一个机器 JSON 对象，stderr 只输出简短中文摘要；退出码 `0` 成功、`1` 拒绝/blocked、`2` 用法或输入结构非法。有界只读清单（`src/tasks-review.ts`）作为结案证据使用，不注册在线清单工具。只有一次 registry 写入是提交点。备份和归档是审计资料，不是另一份权威；不得删除 registry 或锁来回收容量。

## 角色

| 角色 | 定位 | 权限边界 |
|---|---|---|
| root | 目标、决策、调度、验收；明确局部任务可直做并验证 | 不添加 planner-only 工具禁令，仍遵守宿主与会话策略 |
| architect | 按需制定复杂方案、接口和验证契约 | 仅可写当前工作目录的 `plans/`，无 shell/Code Mode |
| engineer | 按范围实现并自验证 | 不递归委派，默认 80 步 |
| explorer | 只读检索、日志与调用链摘要 | 不写入、不执行命令 |
| reviewer | 按风险独立核查 | 不写入；shell 仅五条固定只读 Git 命令 |

Root 的 Markdown 权限列表为空时，Crew 保留宿主提供的 Root 权限，不添加通配放行，也不绕过已有 ask/deny 规则；列表非空时则替换该权限列表。会话及其他宿主策略仍然生效。

原生 `engineer` 子代理仅限 Root 派发；其他调用者会被拒绝，并收到提示：`Crew：engineer 只能由 Root 派发（调用者：<agent>）。请用 /crew 切到 Root，或改派 explorer / architect / reviewer。` Root 仍遵守宿主原有裁决。`crew_task_*` 执行层的 Root 限制是既有行为。

Engineer 按原顺序保留宿主规则，并追加 Markdown 中对 `subagent`、`question`、`execute` 的 deny。Architect、explorer 和 reviewer 保留宿主前缀并追加过滤后的角色块，不再整档替换。Markdown 的 deny-all 仍是 guard 的局部策略；宿主块过滤会匹配 `external_directory` 的 action 模式，在角色白名单之前为已知动作显式 deny；完整连续块已存在时不重复追加。

`external_directory` 完全由宿主裁决：已测默认允许，并尊重用户全局 ask/deny。其他动作并非无条件继承所有全局规则：guard 对每个资源按局部策略最后匹配求值，再与宿主结果取更严；显式角色身份优先，缺失时回退会话身份，无法识别时非 external 动作 deny。三个角色允许 skill；局部策略对 `.env`、`.env.*` 读取为 ask，对 `.env.example` 为 allow，宿主仍可更严。architect 与 explorer 仍开放不加限制的 `webfetch`/`websearch`（已知风险）。Web fetch 的 Always allow 现在只对该站点生效（旧审批不变）：architect/explorer 已是 `webfetch: * allow`，通常走不到 Always allow；Root 权限为空、继承宿主，用户若在 Root 上点 Always allow，范围会变窄。这不改变「暂不给 webfetch 加白名单」的既有决定。权限 hook 必须注册成功；v2.3.0 受控测试中 hook 与 transform 注册后主动失败，二者未在后续装配和 reload 生效，但不证明已执行副作用的回滚或所有 setup 失败均安全（证据：`/project/tmp/opencode-crew-read-policy-s3/setup-cleanup/summary.md`）。后续插件可再次修改 effect，不经过 permission hook 的路径不在保证范围内；`plans/` 是词法匹配而非防符号链接沙箱，不应用于隔离不可信文件系统布局。

源码实现的自动权限求值与六格外部 read 工具端到端已通过，但 **R0 仍 blocked**：真实 write/shell 等 A1/A2 工具覆盖不足，TUI external 和敏感 read ask 确认未完成。当时验收用的是隔离构建，主仓库 `dist` 有意未随那次验证更新，也未重启共享服务。此后 main 的 `dist` 已从 `84a935c` 起更新（含审查门禁与 display RPC 等），这不表示 R0 已完成，也不表示共享服务已按当前 dist 重新部署或宿主清单已在当前 main 重跑。发布是独立流程，见[运行副本手册](docs/run-copy-release.md)。证据与后续步骤见[宿主清单](docs/role-permissions-host-checks.md)。

不是固定流水线。Root 已掌握上下文，剩余修改和必要验证明确、局部，且无需进一步调查、设计测试或独立复核时可直做；否则优先委派。长任务才按需使用 `plans/`。同一 cwd 一次只能有一个写入者；直做不免验收。

## 文件即角色

```text
opencode-crew/
├── package.json
├── src/index.ts             # 解析配置、加载角色、注册 /crew
├── src/config.ts            # options 与档的校验和错误标签
├── src/profiles.ts          # 档目录、档文件、active 指针
├── src/profile-state.ts     # 生效配置合成与切换编排
├── src/profile-rpc.ts       # 与 TUI 共享的配置档 RPC 契约
├── src/tasks-review.ts      # 有界只读成果清单
├── src/tasks-maintenance.ts # registry 离线 plan/apply
├── src/maintenance-cli.ts   # 本地维护入口
├── dist/index.js            # 分发入口，内含 YAML 解析器
├── dist/tui.js              # TUI 侧栏入口（`opencode-crew/tui`）
├── docs/                    # 角色协作图、dsh 映射、模型族、侧栏 UI、配置档、角色权限
└── agents/
    ├── root.md
    ├── architect.md
    ├── engineer.md
    ├── explorer.md
    └── reviewer.md
```

角色提示词、权限和默认步数只存在于 Markdown，插件源码不再保存第二份。Frontmatter 支持 `description`、`mode`、`steps`、`permissions`，正文为 system prompt。模型通过插件 options 设置，激活的 Crew 配置档可覆盖它们；非法字段/角色/模型格式直接报错，所有输入验证完才注册。

修改包内 Markdown 后使用 OpenCode `/reload` 强制完整重载以重新读取角色；不承诺宿主会自动监视包内所有嵌套文件。升级包可能覆盖自定义 Markdown，升级前保留自定义文件。当前不提供另一套自定义目录/别名机制，以免产生重复定义。

## 验证与限制

`bun install` 后运行 `bun test`，默认发现范围限定为 `test/`。测试覆盖角色配置、受限任务工具、v1/v2 兼容、closed 历史行为、只读清单、离线维护 plan/apply 的重放、证据限额和失败原子性，以及配置档（加载、切换、RPC 与 TUI 投影）。整套测试通过 `test/setup.ts` 与 `bunfig.toml` 的 `[test] preload` 与开发者本机真实档目录隔离。本地测试不等于完整宿主验收矩阵通过。

私有宿主已实际调用阶段 1 的 Root 工具并运行两个独立 engineer marker 任务，覆盖重放、容量和 stop 状态。阶段 2 的 S1–S3 有本地红绿与回归证据；S4 已在私有 2.2.5 夹具完成 v1→v2 迁移、三次带证据结案、closed 零写入重放、异 owner 冲突、新周期与新任务；S5 已在私有夹具从同一基线运行两个真实行为任务（engineer 子会话），由 Root 串行整合并逐步与全量回归，完成 integrated 结案、新周期周转、closed 重放与异 owner 冲突，其两个行为改动已移植回源码工作区。以上均未触碰真实 ledger。阶段 1 结果不证明执行重叠、真实权限拒绝审批或进程树停止。runner 与核验限制见源码工作区的 `plans/worktree-stage1-results.md`。结果仍受 provider、全局/会话权限及项目指令影响。路径权限不是操作系统沙盒，对不可信项目仍需额外隔离。

卸载：删除配置中的 Crew 插件项和 `default_agent: root`（或恢复之前的默认值）；本地包不再使用后自行移走。移除插件后已有会话不要继续选用 root，改选 build 或恢复的 planner。旧配置回滚应仅恢复迁移涉及项，避免覆盖后续无关修改。

审查门禁是提示型工具，以下是**已知限制而不是故障**：子会话列表不完整时本轮不提醒也不确认（`crew_review_gate` 的 `notes` 会给出 `REVIEWER_LIST_INCOMPLETE`）；crew_task 改动的覆盖时间取 worktree 现存文件的最大 mtime，纯删除或路径不可读时回落到首次观察时间，方向是宁可多提醒；原生改动按 Root 工作目录整体计算，你自己并发做的修改会被一并计入。遇到这些情况，回一行 `Review-Skip: <具体理由>`（例如「手工并发修改，未经过模型」）即可——理由是给人看的留痕，不需要为了消除提醒去改代码。
