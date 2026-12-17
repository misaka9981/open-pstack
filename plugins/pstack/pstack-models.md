# pstack model configuration

Provider-qualified per-role choices. Read the installed pstack provider-dispatch reference before dispatching a configured role. Every documented role remains present. `inherit-parent` and `auto` use the parent model natively and still count as one panel lane.

This sheet ships with the plugin. The Claude Code SessionStart hook injects it, and it replaces `~/.claude/pstack-models.md`. Change it in the repository and update the plugin. `/setup-pstack` does not write it.

<!-- budget: medium (high) -->
feature, refactoring: claude:opus@medium
bug-fix: claude:opus@medium
perf-issue: claude:opus@medium
hillclimb: claude:opus@medium
judgment and prose: claude:opus@high
arena runners: claude:sonnet@medium, codex:gpt-6.3-astra@medium, opencode:opencode/deepseek-v4.1-flash@high, opencode:opencode/glm-5.3-flash@high
arena cross-judge pool: claude:opus@high, codex:gpt-6.3-astra@medium
swarm workers: claude:sonnet@medium
interrogate reviewers: claude:opus@high, codex:gpt-6.3-astra@medium
