# antigravity-run

An agent skill for running the Antigravity CLI (`agy`) as a non-interactive
worker from another agent or automation harness.

`SKILL.md` covers:

- `agy -p` invocation and working-directory handling;
- model selection (Gemini 4 Carbon, Neon, Hydrogen, Orchestrator, Claude)
  and effort levels;
- prompt files over stream-json stdin, rules, skills, and settings overlays;
- text, JSON, stream-JSON, and JSON Schema output, and exit codes;
- agent modes, tool permission, deny rules, and headless soft denials;
- diff-driven review without changing the reviewed tree;
- conversation IDs and resume; and
- process ownership for long-running jobs and interrupted runs.

## Install

Place this directory in a skill directory your harness reads, keeping the
directory name `antigravity-run`: `~/.agents/skills` for Codex, OpenCode,
pi and Antigravity, `~/.claude/skills` for Claude Code, or
`~/.gemini/config/skills` for Antigravity. `agy` must already be installed
and authenticated; this skill does neither.

The CLI is versioned. When a command or option is uncertain, check:

```bash
agy --help
agy changelog
```

The license is Apache-2.0; see [LICENSE](LICENSE).
