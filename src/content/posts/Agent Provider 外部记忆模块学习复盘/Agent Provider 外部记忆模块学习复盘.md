---
title: Agent Provider 外部记忆模块学习复盘
published: 2026-11-20
description: 'Provider 外部记忆模块学习复盘'
image: ''
tags: [Provider, memory]
category: 'provider'
draft: false
lang: ''
---

**事先说明**：这篇文章主要讲解的是 Agent 如何利用 Manager 接入、利用外部记忆模块，并不讲解外部记忆模块（如 mem0）的具体实现与设计。有机会可以写篇文档总结一下 cwc

# 一、先看时序

我们先来了解整个模块的时间轴：知道记忆模块在什么时刻、以什么形式介入对话，再看具体实现

**session 级一次性**：

1. session 启动：组装系统提示，`system_prompt_block()` 与内置的 `MEMORY.md` / `USER.md` 一起进来，随后被 `_cached_system_prompt` 冻住

**每 turn 发生**：

2. turn 开始：`on_turn_start(轮次, 用户原话)` → `prefetch(query)` → 结果暂存，稍后注入 user
3. 工具循环：模型主动调 `mem0_search` / `mem0_add` 等
4. turn 结束：`sync_turn(用户, 助手)` 落库 + `queue_prefetch(下一轮预热)`
5. 进程退出：`shutdown()`，配合最多 5 秒的 drain

两条路径的本质是**两种可见性延迟**：

|                | Builtin 级（`MEMORY.md` / `USER.md`） | External 级（Provider）                 |
| -------------- | ------------------------------------- | --------------------------------------- |
| 取             | 组装 SP 时读一次 → 冻结               | 每轮 `prefetch` → 拼进 user             |
| 存             | 模型显式调 `memory` 工具              | turn 结束自动 `sync_turn`（+ 可选工具） |
| 写入后多久可见 | 下一个 session（或压缩后重建）        | 下一个 turn                             |
| 数量           | 可以有多个                            | 至多一个外部                            |

**粘合剂是 `on_memory_write`**：MEMORY.md 写入落盘后，Manager 顺手通知外部 provider 镜像一份，MEMORY.md 写入但 session 内不更新的缺口被补上。

# 二、契约与编排：MemoryProvider 与 MemoryManager

## 功能定位

MemoryProvider 与 MemoryManager 是外部 provider 与 agent runtime 之间的接口。

- MemoryProvider 回答三件事：怎么取、怎么存、暴露哪些工具给 agent
- MemoryManager 主要负责转手：怎么调、何时调

> 我们先来看 MemoryProvider

## MemoryProvider

以传统设计为例，MemoryProvider 的核心实现有以下几个部分：

**4 个必须实现**：`name` / `is_available` / `initialize` / `get_tool_schemas`

**6 个有默认实现**：

| 方法                  | 默认                            |
| --------------------- | ------------------------------- |
| `system_prompt_block` | `""`                            |
| `prefetch`            | `""`                            |
| `queue_prefetch`      | no-op                           |
| `sync_turn`           | no-op                           |
| `handle_tool_call`    | **`raise NotImplementedError`** |
| `shutdown`            | no-op                           |

**9 个可选钩子**：`on_*` 系列（`on_turn_start` / `on_session_switch` / `on_session_end` / `on_memory_write` 等），加上 `get_config_schema` / `save_config` / `backup_paths`

三个入口的分流规则：

| 入口                                      | 进哪               | 判断口诀         |
| ----------------------------------------- | ------------------ | ---------------- |
| `system_prompt_block()`                   | SP，session 内冻住 | 内容是**静态**的 |
| `prefetch()`                              | user，每轮重拼     | 内容**每轮都变** |
| `get_tool_schemas()` + `handle_tool_call` | tool message       | 内容**按需才取** |

两个上线级约定：

- `is_available` **不发网络请求**，只查配置和依赖。它在 agent 初始化时被调用，返回 `False` 就整条链路不挂载——一旦这里抖动，会出现“某个 session 莫名没记忆”且极难复现的故障。
- `initialize` 拿到 `agent_context`，`cron` / `subagent` / `flush` **必须跳过写入**。原话：*cron system prompts would corrupt user representations*——定时任务的系统提示会被 `infer=True` 的抽取器当成“用户说过的话”写进画像。

## MemoryManager

它的工作 90% 是转手：

| 想干的事                    | 调 Manager                     | 转给 Provider           |
| --------------------------- | ------------------------------ | ----------------------- |
| 会话启动，把后端说明放进 SP | `build_system_prompt()`        | `system_prompt_block()` |
| 本轮召回                    | `prefetch_all(query)`          | `prefetch(query)`       |
| 本轮落库                    | `sync_all(user, asst)`         | `sync_turn(...)`        |
| 给下一轮预热                | `queue_prefetch_all(query)`    | `queue_prefetch(query)` |
| 模型调工具                  | `handle_tool_call(name, args)` | `handle_tool_call(...)` |
| 退出                        | `shutdown_all()`               | `shutdown()`            |

剩下 10% 是转手时顺手：限流、后台化、包装、兜底。

### 核心实现

1. **外部只能有一个**（`add_provider`）。理由是 *prevent tool schema bloat and conflicting memory backends*，拆成三条：schema 膨胀（每份 schema 都进每次请求的 `tools[]`）、后端打架（两套记忆互相矛盾，模型无法裁决）、路由歧义（同名工具只能留一个）。这是产品决策，不是实现偷懒。
2. **扇出必须互相隔离**。`prefetch_all` / `sync_all` 都是 `for provider: try ... except`，且用 `logger.debug` 而非 `error`——外部记忆失败非致命，记忆是增强不是依赖。
3. **存必须异步**。理由是一个真实事故：某次 Hindsight 守护进程阻塞了约 298 秒，`run_conversation` 迟迟不返回，CLI / TUI / Gateway 一直显示 running，用户以为卡死发了下一条，触发 aggressive interrupt 把上一轮打断。

   **用户看到回复 ≠ turn 结束。**

### 注册期的坑

- **`normalize_tool_schema` 必须幂等**

  有些 provider 返回的已经是包好一层的 OpenAI tool，再包一层就变成 `{"type":"function","function":{"type":"function",...}}`，内层没有顶层 `name`。严格 provider（如 DeepSeek）会整个请求 400：`tools[N].function: missing field name`。

  一个坏 schema 废掉整个 toolset，每一轮都挂——说明工具 schema 是“全请求级”失败点，不是“单工具级”。

### 安全围栏：两个方向、三道关

- **进入方向**

  `sanitize_context` 先剥掉 provider 自带的 `<memory-context>` 块、`[System note: ...]`、以及散落的标签，再包真围栏。为什么必须先剥：provider 若返回一个 `</memory-context>` 就能提前闭合围栏，让后面内容落到围栏外、伪装成用户原话——这是 prompt injection 入口。剥完不一致会 warn。

- **输出方向**

  模型有时会把注入的记忆当答案复述出来。一次性正则死在 chunk 边界上（开标签在第 3 个 delta、闭标签在第 9 个，正则每次只看一个 chunk，永远看不到完整 span），所以必须用跨 delta 的状态机：回退 hold back（`<memory-c` 这种前缀先扣住不发）→ 进 span 后整段丢弃 → 流结束仍在 span 内则整段丢（*leaking partial memory context is worse than a truncated answer*）。

- **只在块边界剥**

  必须是行首、且开标签后紧跟换行才算围栏。否则用户正常讨论这个标签时，回答会被当成泄漏吃掉。

  取舍明确：**宁可漏剥一个内联的，也不能吃掉正常回答。**

### 漏洞与优化

- **单 worker + 单外部导致吞吐上限**

  `queue_prefetch` 的重活会顶住下一次 `sync_turn` 落库。

  → 改为“每 provider 一个 worker，provider 内串行、provider 间并行”；或把 sync 队列与 prefetch 队列拆开

- **围栏是软防护**

  `sanitize_context` 只删标签，正文里的越狱语句仍在。

  → 不要把它当安全边界；真需要硬隔离时用结构化消息（独立 role 或 tool result），并对注入内容做分级

# 三、prefetch 取

在 turn 的准备阶段收尾时，把本轮要用的记忆取出来、放进 `TurnContext` 这个“上下文袋”，然后交给对话循环。

**它只负责取，不负责注入。** 取与注入是两个分离的步骤——这是全站最重要的一件事，也是很多人画错数据流的地方。

## 核心实现

```python
if 有记忆管理器:
    try: 通知记忆系统：第 N 轮开始了，用户说了这句话     # on_turn_start
    except: 算了

if 有记忆管理器:
    try: 问它：这轮有相关记忆吗？ → 存进 ext_prefetch_cache
    except: 算了
```

三个决定：

- **顺序不能反：先 `on_turn_start`，再 `prefetch_all`**

  provider 需要在 `on_turn_start` 里清计数器、重置本轮 buffer、判断是否该做周期性维护；反过来就是拿上一轮残留的状态做本轮判断。

- **query 用 `original_user_message`，不是 `user_message`**

  后者可能已被 `/skill` 展开，塞进几千字说明。用展开版算 embedding，“翻成日文”四个字会被整篇 skill 文档淹没，检索直接跑偏。而且存的时候用的也是这个变量——取和存必须用同一份干净文本，否则读写不对称。

- **整段 `except: pass`**，不留日志不重试。这是第二层兜底（Manager 内部已按 provider 各 try 一次）。

一个反直觉点：`prefetch_all` 在整个 turn 里**只调用一次**。一个 turn 内模型可能往返十次，但召回只做一次。理由是 token 成本、注入位置混乱、以及同轮两次召回结果漂移反而制造矛盾。代价是中途换话题会过时，交给工具兜底（模型可自己调 `mem0_search`）。

## 漏洞与优化

- **`on_turn_start` 起的后台检索与 `prefetch` 之间没有同步机制**

  demo 靠 `sleep(0.2)` 遮住，本质是竞速来的。

  → 让 `on_turn_start` 返回 future，`prefetch` 带超时地等它

# 四、注入：消息末尾

把第三节取到的记忆真正放进“发给 API 的消息”。位置是**当前轮那一条 user 消息的末尾**，加在副本上。

有效逻辑不长，但它是整个模块最重要的论证所在：**动态内容一律进 user，绝不进 system prompt。**

## 核心实现

```python
if idx == current_turn_user_idx and msg["role"] == "user":
    _injections = []
    if _ext_prefetch_cache:       _injections.append(build_memory_context_block(...))
    if _plugin_user_context:      _injections.append(_plugin_user_context)
    if _injections:
        api_msg["content"] = 原文 + "\n\n" + 所有注入拼起来
```

四个要点：

- **只改当前这一条 user 消息**。上一轮、上上轮一个字不动——“历史不可变”。否则第 5 轮召回的内容会被塞进第 1 轮，模型看到的“过去”全是被篡改的版本。
- **改的是副本，不写回会话历史**（*Ephemeral additions are API-call-time only*）。好处：历史可重放、压缩时不会把记忆当对话内容摘要、每轮可重新召回拿到最新记忆。代价：调试时在历史里看不到，必须抓请求或开 trace——这也正是 demo 要单独导出 `api_user_message` 的原因。
- **两个来源都进 user**：记忆围栏 + 插件的 `pre_llm_call` 上下文。理由同一个：改 SP 就破 cache。所以“动态内容进 user”不是记忆专用规则，是全局不变量。
- **SP 一个字节都不动**。源码注释原话是 *replayed verbatim*——不是“内容一样”，是逐字节相同。这也是站 0 那句“连时间戳都只写日期”的来源。

## 漏洞与优化

- **多模态静默失败**

  多模态消息的 `content` 是列表，`isinstance(_base, str)` 要求字符串类型，判定失败导致整块注入被跳过、无日志。表现为“发文字记得、发图失忆”，极易误诊为模型不稳定。

  → 对 list 类型定位 text part 后追加；或统一在 flatten 之后再注入（与第五节的写入侧对齐）

- **注入内容需要长度上限**

  → 按 token 预算截断，优先保留高 score；同一内容做去重

- **可观测性差**：无法回答“这轮到底注入了什么”

  → 注入时记得打 trace

# 五、sync 与 queue_prefetch：存储与预热

## 核心实现

调用点两件事，顺序固定：

```python
agent._sync_external_memory_for_turn(...)                 # ① 外部记忆落库
if final_response and not interrupted and 该审查():
    agent._spawn_background_review(...)                    # ② 后台审查（可选）
```

注意注释：*runs AFTER the response is delivered so it never competes with the user's task for model attention*——审查是用户拿到回复之后 fork 出去的独立 agent，独立 prompt、独立模型调用、独立上下文，不污染主对话。

执行者六条规则（按代码顺序）：

```python
if interrupted: return                                     # ① 最先判断
if not (manager and final_response and original_user_message): return   # ②
user_text = flatten(original_user_message, sep="\n")       # ③ 多模态压平
response_text = flatten(final_response, sep="\n")
if not (user_text and response_text): return               # ④ 压平后二次校验
try:
    sync_all(user_text, response_text, ...)                # ⑤ 一次调用做两件事
    queue_prefetch_all(user_text, ...)
except Exception:
    pass                                                   # ⑥ 整体吞掉
```

三个细节：

- **flatten 的分隔符是有讲究的**：记忆用换行 join，日志/轨迹预览用空格 join。记忆文本要过 `infer=True` 抽取和 embedding，换行是“这里是两个独立信息块”的强信号，能保住段落边界；空格 join 会把“这是架构图”和“另外我叫老王”粘成一句话，抽取器很可能合成一条四不像的事实。
- **存与预热用同一份 `user_text`**，一次调完。不是顺手，是必须——否则会出现“存的是 A、查的是 B”的不对称（同第三节）。
- **存储中断时必须连预热也跳过**。两件事共用同一个开关，但理由不同：

|                       | 判什么                                    | 失败原因                                                     |
| --------------------- | ----------------------------------------- | ------------------------------------------------------------ |
| `sync_all` 跳过       | **过去**：这对问答是否构成完整真相        | 半截输出不是真相，写进去会污染未来召回                       |
| `queue_prefetch` 跳过 | **未来**：这个 query 还能否代表用户下一步 | 用户被打断后几乎必然重说同一件事，用失败那次的 query 预热不现实 |

# 附：六个高频追问（预备）

| 追问                       | 回答骨架                                                     |
| -------------------------- | ------------------------------------------------------------ |
| 这和 RAG 有什么区别？      | RAG 检索的是**静态知识库**，一次问答内用完即弃；记忆检索的是**关于用户的动态状态**，会随对话增长、需要 update/delete、写回发生在同一系统里。技术上同构，语义生命周期不同 |
| 为什么不统一用一个向量库？ | builtin 那条路是“人要能读能改的 Markdown”，诉求是可审计、可手编、diff 友好；向量库诉求是语义召回。硬统一会丢掉人类的可读性，也会让 SP 变成每次都变的东西 |
| 多租户怎么隔离？           | 三层：`user_id` 作为向量库的命名空间过滤、`HERMES_HOME` 按 profile 隔离落盘、`session_id` 在 provider 内做二次分区。注意向量检索的 filter 必须在**召回前**生效，不能召回后再过滤 |
| 记忆怎么做 TTL / 衰减？    | 写入带时间戳，召回分数 = 语义相似度 × recency 衰减（如指数半衰期 30 天）；冲突时新者优先；低命中条目定期 compaction 淘汰 |
| 怎么评估召回质量？         | 离线用“历史对话 → 人工标注该轮应召回的记忆”算 recall@k；在线看三个代理指标：用户重复纠正率、工具 `mem0_search` 的二次调用率、注入内容的实际引用率 |
| 什么场景不该用这套？       | 单次任务型 agent（无跨会话）、强合规场景（记忆不可删除即违规）、对话极短且信息密度低、以及延迟敏感到 100ms 都不能等的场景 |

# 尾声

这篇文章主要是讲讲对于 agent 的外部记忆 provider 部分学习到的工作逻辑以及实现核心。

一定程度上参考的是 hermes、mem0 这两款项目的设计思路，但如今的项目设计思路都大差不差，可以自己做取舍。

*Thanks for Reading*
