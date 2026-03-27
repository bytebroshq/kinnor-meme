# Anthropic Research Notes — 2026-03-27

## Latest Model
- **Claude Opus 4.6** (Feb 5, 2026) — strongest on agentic coding, computer use, tool use, search, finance

## Claude Code Skills (agentskills.io)
Open standard for extending Claude Code capabilities:
- `SKILL.md` files with YAML frontmatter + markdown instructions
- Claude auto-discovers and uses skills when relevant, or invoke with `/skill-name`
- **Bundled skills**: `/batch` (parallel agents in git worktrees), `/simplify`, `/loop`, `/debug`, `/claude-api`
- Personal skills: `~/.claude/skills/<name>/SKILL.md`
- Project skills: `.claude/skills/<name>/SKILL.md`
- Supports nested discovery for monorepos

## Claude Code Sub-agents
- Spawn multiple Claude Code agents working simultaneously on different parts of a task
- Lead agent coordinates, assigns subtasks, merges results
- Parallel execution with git worktree isolation

## Scheduled Tasks
- `/loop [interval] <prompt>` — recurring prompts on a cron schedule
- One-shot reminders via natural language
- Cloud scheduled tasks (persistent, no machine needed)
- Desktop scheduled tasks (local files, 1min minimum interval)
- `/batch` skill uses sub-agents + worktrees for large-scale changes

## Agent SDK
- Build custom agents powered by Claude Code's tools
- Full control over orchestration, tool access, permissions
- <https://platform.claude.com/docs/en/agent-sdk/overview>

## Key Links
- Docs: <https://code.claude.com/docs>
- Skills: <https://code.claude.com/docs/en/skills>
- Scheduled tasks: <https://code.claude.com/docs/en/scheduled-tasks>
- Sub-agents: <https://code.claude.com/docs/en/sub-agents>
- Agent Skills standard: <https://agentskills.io>
- Anthropic news: <https://www.anthropic.com/news>

## TODO
- [ ] Investigate "dream" feature — couldn't find specific reference, may need web search with Brave API key
- [ ] Compare Agent Skills standard with OpenClaw skills
- [ ] Explore implementing Agent Skills compatibility layer
