# 实践 05：Pi Agent 源码泛读与功能定位

## A. 单轮交互与工具调用（复用实验4）

- 在工作目录 `C:\Users\1\pi-hunnu-2026` 创建了 `practice4.txt`，内容为：

```
实验代号666
```

- 新会话输入：

```
请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。
```

- **观察记录**：工具 `read` 被调用 **1 次**，其 `toolResult` 为上述两行原文，随后 assistant 以文本回复复述了待办与命令。
  ```
  [user]       请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。
  [assistant]  read            ← 一次 toolCall
  [toolResult] 实验代号666
  [assistant]  实验代号是 666。  ← 最终文本
  ```

### 图 1：

五条生命线按职责合并：用户、交互与会话层（`interactive-mode.ts` + `agent-session.ts`）、Agent 执行层（`agent.ts` + `agent-loop.ts`）、模型请求层（`sdk.ts` 的 `streamFn` → `modelRuntime.streamSimple` → 远端模型）、`read` 工具（`core/tools/read.ts`）。

```mermaid
sequenceDiagram
    autonumber
    actor U as 用户
    participant UI as 交互与会话层<br/>interactive-mode / agent-session
    participant AG as Agent 执行层<br/>agent / agent-loop
    participant RM as 模型请求层<br/>sdk → pi-ai → 远端大模型
    participant RD as Read 文件工具<br/>core/tools/read.ts

    U->>UI: 输入提示并回车
    Note over UI: 提交消息，进入会话处理流程

    UI->>UI: AgentSession.prompt() 预处理消息
    UI->>AG: 调用 Agent.prompt(messages)

    AG->>AG: 启动 Agent 主循环，准备流式请求
    AG->>RM: streamFunction 发起模型调用
    Note over AG: [P4] 埋点：Agent 发起模型请求

    RM-->>AG: 返回流式事件：文本增量 / 工具调用
    AG-->>UI: 推送 message_start / update / end 事件

    AG->>AG: 解析返回内容，提取工具调用
    AG->>RD: executeToolCalls 执行 read 文件工具
    Note over RD: 流式读取本地文件、截取目标行

    RD-->>AG: 返回文件读取结果
    AG->>AG: 将工具结果追加到对话上下文
    Note over AG: [P4] 埋点：工具结果入上下文，进入第二轮

    AG->>RM: 携带工具结果再次请求模型
    RM-->>AG: 返回最终回答文本流

    AG-->>UI: 持续推送流式更新、结束事件
    Note over UI: 前端订阅事件，增量渲染内容
    UI-->>U: 展示最终回复给用户
```

---

## B. 恢复上次会话，继续写 README

### A 阶段已经让 Pi 读到了启动命令。现在退出 Pi，再启动它，比较“接着原会话问”和“另开新会话问”这两种情况。

1. 恢复原会话。 退出 Pi，在同一个项目目录用原来的本地启动命令加上 -c (--continue 的简写) 重新打开(`node .\packages\coding-agent\dist\cli.js -c` ) 确认终端里能看到 A 阶段的聊天记录。然后输入：“接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。”
2. 新建会话。 用 /new 开始新会话，在同一个项目目录、用同一个模型输入完全相同的话。记录两次各自的答案和有没有调用工具。恢复后的回答如果包含 A 的完整命令且没有重新读文件，就有证据支持它使用了已恢复的会话历史。若实际又读了文件或回答不符合预期，照实记录。
3. 对应到源码。 画图2（如下）

### 图 2：恢复旧会话与新建会话的对照图

```mermaid
flowchart TD
    S(["A 阶段结束：Pi 已读到 practice4.txt 并回答了实验代号 666<br/>会话已落盘为 .jsonl"]) --> Q{"下一次启动方式?"}

    subgraph LEFT["左：恢复旧会话 -c"]
        direction TD
        L1["退出 Pi，在项目目录执行<br/>node packages/coding-agent/dist/cli.js -c"] --> L2["main.ts:479-481<br/>if parsed.continue 则 SessionManager.continueRecent"]
        L2 --> L3["session-manager.ts:1811 continueRecent<br/>findMostRecentSession 找到 A 阶段实验4会话 .jsonl"]
        L3 --> L4["new SessionManager 构造函数<br/>_setSessionFile 1023-1040<br/>loadEntriesFromFile 1040 到 _loadEntries 1056"]
        L4 --> L5["sdk.ts:210 buildSessionContext<br/>buildSessionProjection 544 到 buildContextEntries 551<br/>沿 leaf 路径取回实验4会话消息"]
        L5 --> L6["sdk.ts:403-410 new Agent<br/>initialState.messages 设为 existingSession.messages<br/>实验4的 user 提问 / read toolCall / toolResult 实验代号666 / assistant 回答全部进入 Agent 状态"]
        L6 --> L7["用户输入：接着上次的待办，起草 README 启动说明…不要调用工具"]
        L7 --> L8["AgentSession.prompt 到 agent.prompt 到 runAgentLoop<br/>streamAssistantResponse 中 convertToLlm messages 405<br/>streamFunction 414"]
        L8 --> L9(["发给模型 = 系统提示 + 实验4恢复出的历史消息 + 本次提问<br/>历史里有 practice4.txt 的读取记录和实验代号 666，没有启动命令"])
    end

    subgraph RIGHT["右：新建会话 /new"]
        direction TD
        R1["在同一 TUI 输入 /new"] --> R2["interactive-mode.ts:3429-3432<br/>handleClearCommand 7117 到 runtimeHost.newSession 7120"]
        R2 --> R3["agent-session-runtime.ts:226-260 newSession<br/>SessionManager.create 239 得到新空会话"]
        R3 --> R4["sdk.ts:210 buildSessionContext 返回空 messages<br/>hasExistingSession 为 false 211<br/>new Agent 的 initialState.messages 为空 409"]
        R4 --> R5["用户输入完全相同的提问"]
        R5 --> R6["prompt 到 runAgentLoop 到 convertToLlm 405<br/>streamFunction 414"]
        R6 --> R7(["发给模型 = 系统提示 + 本次提问<br/>新会话历史里没有实验4读到的实验代号 666"])
    end

    Q -->|"-c 重启"| L1
    Q -->|"输入 /new"| R1
```

---
