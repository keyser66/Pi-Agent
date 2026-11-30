# 实践课 4：Pi Agent 模型调用与运行流程 实验报告

本次实验在实践课 3 已构建的 Pi 项目中，在 Agent 循环里加入两处 `[P4]` 日志，重新编译后通过两次新会话对比“直接问答”和“读取文件”两种情况，观察模型何时被调用、工具结果如何进入下一轮上下文。

---

## 任务一　给 Agent 循环加两行日志

修改文件均为 `packages/agent/src/agent-loop.ts`。

### 1.1 模型调用前打印日志（截图要求 S1）

找到 `const response = await streamFunction(...)`，在它**上方**插入一行：

```ts
console.error("[P4] Agent 即将请求模型"); // 新增
const response = await streamFunction(config.model, llmContext, {
```

![S1 模型调用前新增日志](<assets/S (1).png>)

*图 S1：编辑器中 `agent-loop.ts` 的第 412 行新增 `[P4] Agent 即将请求模型`，紧接着第 413 行是 `await streamFunction(...)`。截图中的行号与当前源码可能因编辑略有差异，定位以语句相对位置为准。*

这行日志每次执行到模型调用位置就打印一次，用来记录“Agent 准备把当前上下文交给模型”的时刻。

### 1.2 工具结果加入上下文后打印日志（截图要求 S2）

找到 `currentContext.messages.push(result);`，在它**下方**插入一行。日志写在 `for` 循环内，每写入一条工具结果就打印一次：

```ts
for (const result of toolResults) {
    currentContext.messages.push(result);
    console.error("[P4] 工具结果已加入上下文"); // 新增
    newMessages.push(result);
}
```

![S2 工具结果加入上下文后新增日志](<assets/S (2).png>)

*图 S2：第 283 行开始 `for (const result of toolResults)`，第 284 行 `currentContext.messages.push(result);`，第 285 行是新增的 `[P4] 工具结果已加入上下文`，第 286 行是 `newMessages.push(result);`。*

两处日志都使用 `console.error` 写入 stderr。由于 Pi 的交互界面会持续重绘终端，`[P4]` 行可能与对话内容混在一起，或在屏幕上看起来出现在回复之后；判断轮次时应按代码中的实际触发点来理解。

---

## 任务二　重新编译并启动

### 2.1 重新编译（截图要求 S3）

在项目根目录 `C:\Users\1\pi-hunnu-2026` 执行：

```powershell
npm run build
```

构建输出较长，截图分成三张：

![S3a 构建开始](<assets/S (3).png>)

*图 S3a：根目录执行 `npm run build`，可见根脚本依次进入 telemetry、schema、chord、tui、codemode、mcp、ai 等子包，多数子包执行 `tsc -p tsconfig.build.json`。*

![S3b 构建结束](<assets/S (4).png>)

*图 S3b：`Generated model data is valid.`，随后 durable、env、agent、coding-agent 依次构建完成，最后输出 `Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)`，并返回命令提示符。*

![S3c 构建退出码](<assets/S (5).png>)

*图 S3c：构建结束后立即执行 `$LASTEXITCODE`，输出为 `0`，说明整条根构建链成功结束。*

说明：输出中大量 `Unknown project config "min-release-age-exclude"` 来自仓库 `.npmrc` 的 npm 版本兼容提示，不是构建失败原因；判断成功的依据是最终产物生成且 `$LASTEXITCODE` 为 `0`。

### 2.2 启动编译产物（截图要求 S4）

继续在根目录执行：

```powershell
node .\packages\coding-agent\dist\cli.js
```

![S4 Pi 交互界面启动](<assets/S (6).png>)

*图 S4：命令 `node .\packages\coding-agent\dist\cli.js` 成功启动 Pi v1.5.2 交互界面，显示 `[Context] AGENTS.md`、`[Skills]`、`[Prompts]`、`[Extensions]`，底部可见更新提示 1.7.0。*

更新提示是全局发布版的提醒，本次运行的是刚编译的本地产物 v1.5.2，不影响实验。启动界面证明编译产物可以独立运行。

---

## 任务三　对比两次运行

在根目录创建 `practice4.txt`，内容为一行：`实验代号666`。使用同一模型 `(deepseek) deepseek-v4-pro • high`，分别在两个新会话中输入指令。

### 3.1 会话 A：直接问答（截图要求 S5）

**输入指令：**

> 请直接用一句话解释什么是 Git 分支。

![S5 会话 A 直接问答](<assets/S (7).png>)

*图 S5：会话 A 的输入、Pi 的最终回复、TPS 行，以及屏幕底部实际出现的 `[P4] Agent 即将请求模型`。*

**实际记录：**

| 项目 | 内容 |
| --- | --- |
| 是否调用工具 | 否。没有 `read` 或其他工具调用记录。 |
| 可见 `[P4]` 日志（按屏幕出现顺序） | 1 条：`[P4] Agent 即将请求模型` |
| 模型调用轮次 | 1 轮。无工具结果，因此没有第二类日志。 |
| 最终回复 | Git 分支是一个指向某次提交的可移动指针，让你在不影响主线的情况下并行开发。 |

**我的理解**：会话 A 只有“用户问题 → 模型回答”这一条路径。Agent 到达 `streamFunction` 前打印一次“即将请求模型”，模型直接生成答案，没有产生 `toolResults`，所以不会出现“工具结果已加入上下文”。截图里该日志位于 TPS 行之后，是 stderr 输出被 TUI 重绘后的视觉位置；按代码语义，它对应本轮唯一的模型请求。

### 3.2 会话 B：读取文件（截图要求 S6）

**输入指令：**

> 请用 `read` 工具读取当前目录的 `practice4.txt`，并告诉我文件中的实验代号。

![S6 会话 B 读取文件](<assets/S (8).png>)

*图 S6：会话 B 的输入、Pi 的推理文字、`read practice4.txt:1` 工具调用、最终回复，以及屏幕底部连续出现的两类 `[P4]` 日志。*

**实际记录：**

| 项目 | 内容 |
| --- | --- |
| 是否调用工具 | 是。界面显示 `read practice4.txt:1`。 |
| 可见 `[P4]` 日志（按屏幕出现顺序） | 1. `[P4] 工具结果已加入上下文`<br>2. `[P4] Agent 即将请求模型` |
| 模型调用轮次 | 2 轮：第 1 轮决定调用 `read`，第 2 轮拿到工具结果后回答。 |
| 最终回复 | 文件中的实验代号是：666 |

关于日志条数需要特别说明：截图这一屏**实际可见 2 条**。第 1 轮的 `[P4] Agent 即将请求模型` 发生在工具调用之前，位置更早，未落入这一屏；讲义也说明 S6 截图展示的是循环的后半段。因此，完整循环中三类事件依次是：

```text
[P4] Agent 即将请求模型        （第 1 轮，决定调用 read；未在本屏出现）
[P4] 工具结果已加入上下文      （read 结果写回 currentContext）
[P4] Agent 即将请求模型        （第 2 轮，带工具结果再次请求模型）
```

报告按截图如实记录可见的 2 条，同时结合代码位置和工具调用事实说明第 1 轮必然发生过。

**我的理解**：会话 B 里真正读文件的是 **`read` 工具**，不是模型凭空猜出代号。第 1 轮模型根据指令决定调用 `read`；工具从 `practice4.txt` 读到 `实验代号666` 后，结果通过 `currentContext.messages.push(result)` 写回上下文，并打印 `[P4] 工具结果已加入上下文`。第 2 轮模型请求时，上下文比第 1 轮**多带了这条工具结果消息**（即文件内容/读取结果），所以模型才能回答出“666”。

---

## 运行流程对比与简图

### 4.1 A / B 对比

| 会话 | 输入 | 是否调用工具 | 可见 `[P4]` 日志顺序 | 模型轮次 | 最终回复 |
| --- | --- | --- | --- | --- | --- |
| A 直接问答 | 请直接用一句话解释什么是 Git 分支。 | 否 | `[P4] Agent 即将请求模型` | 1 | Git 分支是一个指向某次提交的可移动指针，让你在不影响主线的情况下并行开发。 |
| B 读取文件 | 请用 `read` 工具读取当前目录的 `practice4.txt`，并告诉我文件中的实验代号。 | 是，`read practice4.txt:1` | `[P4] 工具结果已加入上下文` → `[P4] Agent 即将请求模型`（第 1 轮“即将请求模型”未在本屏出现） | 2 | 文件中的实验代号是：666 |

对比可以得出：是否调用工具决定了是否进入“工具结果回写上下文 → 再次请求模型”的后半段循环。A 没有工具结果，循环在一轮模型调用后结束；B 因为 `read` 产生了工具结果，Agent 把它追加进 `currentContext.messages`，再发起第二轮模型请求，模型才拿到文件内容并作答。

### 4.2 组件与调用关系简图

```mermaid
flowchart LR
    U[用户] --> CA["coding-agent<br/>dist/cli.js 交互界面"]
    CA --> AG["agent<br/>agent-loop.ts 循环"]
    AG -->|"日志1：Agent 即将请求模型"| AI["ai<br/>统一 LLM API / 模型目录"]
    AI --> MS[("远程模型服务<br/>deepseek-v4-pro")]
    MS --> AI
    AI --> AG
    AG -->|"决定读文件"| RT["read 工具"]
    RT --> F[("practice4.txt")]
    F -->|"工具结果"| AG
    AG -->|"日志2：工具结果已加入上下文<br/>写入 currentContext.messages"| CT["currentContext"]
    CT --> AG
    AG --> CA
    CA --> U
```

图中，`coding-agent` 负责交互界面和命令入口；`agent` 负责维护 `currentContext`、调用模型、把工具结果写回上下文；`ai` 负责统一封装不同 provider 的 API 与模型目录；远程模型服务返回文本或工具调用决策。会话 B 中，`read` 工具读取本地 `practice4.txt`，工具结果经 `agent` 写回上下文后，再次经由 `ai` 发给远程模型服务，于是第二轮回复中出现了“666”。

---

## 截图索引

| 编号 | 文件 | 内容 |
| --- | --- | --- |
| S1 | `assets/S (1).png` | 模型调用前新增 `[P4]` 日志 |
| S2 | `assets/S (2).png` | 工具结果入上下文后新增 `[P4]` 日志 |
| S3a | `assets/S (3).png` | `npm run build` 命令与构建前半段 |
| S3b | `assets/S (4).png` | 构建结束与产物生成 |
| S3c | `assets/S (5).png` | `$LASTEXITCODE` 为 `0` |
| S4 | `assets/S (6).png` | `node .\packages\coding-agent\dist\cli.js` 启动成功 |
| S5 | `assets/S (7).png` | 会话 A 输入、回复与 `[P4]` 日志 |
| S6 | `assets/S (8).png` | 会话 B 输入、`read` 调用、回复与两类 `[P4]` 日志 |

---

## 提交说明

在课程作业仓库提交 Issue 时，标题使用：

```text
实践课4：Pi Agent模型调用与运行流程 [姓名拼音]
```

正文附本报告链接与小组代码仓库链接。报告中的截图已隐去授权信息；`[P4]` 日志按终端实际可见内容抄录，未把未出现在截图中的第 1 轮日志冒充为“本次截图观察到”。
