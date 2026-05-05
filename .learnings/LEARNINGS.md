## [LRN-20260504-001] correction

**Logged**: 2026-05-04T13:21:00+08:00
**Priority**: high
**Status**: pending
**Area**: docs

### Summary
用户要求把 sale agent 信息写入 `~/.openclaw/workspace-sale`，但误写到了 `~/.openclaw/workspace`。

### Details
在处理“把 README 里的 sale agent 内容写到相关文件中”时，没有先确认目标工作区，直接把内容写进了主 workspace 的 `IDENTITY.md`、`MEMORY.md`、`USER.md`。正确做法应先以用户明确给出的目录为准，并优先在目标仓库内检查现有文件结构后再写入。

### Suggested Action
涉及多个 workspace 时，写文件前先明确目标路径；若用户明确给出目录，只能写入该目录，不应默认落到当前主 workspace。

### Metadata
- Source: user_feedback
- Related Files: /Users/a1-6/.openclaw/workspace/.learnings/ERRORS.md, /Users/a1-6/.openclaw/workspace-sale/IDENTITY.md, /Users/a1-6/.openclaw/workspace-sale/MEMORY.md, /Users/a1-6/.openclaw/workspace-sale/USER.md
- Tags: workspace, correction, multi-repo, file-targeting
- Pattern-Key: writefiles.respect_explicit_workspace
- Recurrence-Count: 1
- First-Seen: 2026-05-04
- Last-Seen: 2026-05-04

---
