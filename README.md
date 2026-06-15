# restore-codex-sessions

一个用于找回 Codex Desktop 本地会话记录的 Codex skill。

当左侧会话列表里看不到历史 thread，但本机 `~/.codex/sessions` 或 `~/.codex/archived_sessions` 里还保留 JSONL 原始记录时，可以使用这个 skill 重新定位、验证并恢复这些会话。

## 能解决什么问题

- 找回某个项目对应的历史会话记录。
- 判断会话是真的丢了，还是只是没有被左侧列表加载出来。
- 从原始 JSONL 里按 `session_meta.payload.cwd` 精确匹配项目会话。
- 对照 `~/.codex/sqlite/state_5.sqlite` 里的 sidebar/thread 索引。
- 安全取消归档：把已确认的 thread 从 `archived=1` 恢复到 `archived=0`。
- 使用 Codex 线程工具读取、置顶旧 thread，让重要会话更容易回到左侧可见区域。
- 在明确需要时，把旧 thread 的 `model_provider` 统一迁移到 `chatgpt_http`。

## 使用方式

把本仓库放到 Codex skill 目录：

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/howtimeschange/restore-codex-sessions.git ~/.codex/skills/restore-codex-sessions
```

之后在 Codex 中可以这样触发：

```text
用 $restore-codex-sessions 找回这个项目的会话记录
```

也可以指定项目路径或 thread id：

```text
用 $restore-codex-sessions 找回 /Users/me/Documents/example-project 的历史会话
```

```text
用 $restore-codex-sessions 恢复 thread 019ec65e-3921-7d51-a62e-0bf4614020d4
```

## 工作原理

这个 skill 会指导 Codex 按顺序检查三类本地数据：

1. `~/.codex/session_index.jsonl`
   名称和更新时间索引。它不是完整会话记录，只能作为线索。

2. `~/.codex/sessions/**/*.jsonl` 和 `~/.codex/archived_sessions/*.jsonl`
   原始会话转录。这里才是会话内容的主要来源。

3. `~/.codex/sqlite/state_5.sqlite`
   Codex Desktop 当前使用的 thread/sidebar 索引。左侧是否可见、是否归档、使用哪个 provider，通常都要查这里。

匹配项目时，skill 要求优先解析 JSONL 里的结构化字段：

```text
session_meta.payload.cwd
```

这样可以避免只用 `rg 项目名` 导致误匹配，因为当前提示词、系统上下文或 memory 内容里也可能出现同一个项目路径。

## 安全策略

这个 skill 处理的是 Codex 本地状态，所以默认非常保守：

- 不删除任何 JSONL 会话文件。
- 不为了强行显示而改写 `updated_at`。
- 修改 SQLite 前必须先做带时间戳的 `.backup`。
- 只更新已经确认的 thread id。
- 如果 Codex 工具和 SQLite 状态不一致，要先用 `read_thread` 或原始 JSONL 验证。
- 对旧会话优先使用 `set_thread_pinned` 置顶，而不是伪造最近更新时间。

## 典型恢复流程

1. 确认目标项目 cwd 或 thread id。
2. 结构化扫描 JSONL，找出真实属于该项目的会话。
3. 查询 `~/.codex/sqlite/state_5.sqlite` 中对应 thread 的 `archived` 状态。
4. 备份 SQLite。
5. 对确认需要恢复的 thread 执行取消归档。
6. 用 `read_thread` 确认内容可读。
7. 对重要 thread 执行置顶。
8. 提醒用户刷新或重启 Codex Desktop，让左侧列表重新读取状态。

## 文件结构

```text
restore-codex-sessions/
├── SKILL.md
├── README.md
└── agents/
    └── openai.yaml
```

## 适用场景

这个 skill 适合本地 Codex Desktop 使用者，尤其适合以下情况：

- 切换 provider 或升级 Codex 后，旧会话在左侧列表里消失。
- 项目下历史会话很多，但 UI 搜索只能搜到当前或最近几条。
- 会话在 `archived_sessions` 中，但用户希望恢复到可见列表。
- 多个项目同时执行过“找回会话”任务，需要区分每个项目自己的 thread。

## 注意

本 skill 面向本机 Codex 状态恢复，不会把会话同步到云端，也不会修复已经被删除的 JSONL 原始记录。
