---
name: antigravity-run
description: Run the Antigravity CLI (agy) non-interactively from another agent or automation harness, including model and effort selection (Gemini 4 Carbon, Neon, Hydrogen, Orchestrator, Claude), prompt files over stdin, permission modes and rules, structured output, streaming, conversation resume, reviews, and long-running jobs.
---

# Run Antigravity headlessly

Use `agy -p` (`--print`, `--prompt`) for one non-interactive run. The agent's
workspace is the caller's current directory, so change directory explicitly:

```bash
(cd /path/to/repo && \
  agy --model gemini-4-neon --effort medium \
    --output-format json \
    -p "Summarize the open TODOs in this repository." \
    > /tmp/agy-result.json)
```

`-p` takes the prompt as its value. Put other flags before it or attach the
prompt (`-p='...'`); `agy -p --model x '...'` fails with exit `2`.

The launching machine needs an installed `agy` that is already authenticated:
headless runs use cached credentials, so sign in once interactively first. In
a service runner use the absolute path from `command -v agy`, because service
managers often lack the shell's `PATH`. Flags change often: confirm with
`agy --help`, `agy --version` and `agy changelog` before relying on one.

## Model and effort

`agy models` lists the identifiers the signed-in account can use. Pass either
a base name with `--effort`, or a suffixed identifier such as
`gemini-4-neon-high`; display names (`"Gemini 4 Neon (High)"`) also work.

| Base name | Use for | Efforts |
| --- | --- | --- |
| `gemini-4-carbon` | Strongest model: deepest long-horizon work. | `low` `medium` `high` |
| `gemini-4-neon` | Strong default for features, fixes, and review; the product default. | `low` to `xhigh` |
| `gemini-4-hydrogen` | Fast everyday execution and high-volume worker runs. | `low` to `xhigh` |
| `claude-opus-5-5`, `claude-sonnet-5-5` | Claude through Antigravity's quota. | `low` `medium` `high` |

- A base name with no `--effort` takes the model's default level.
- An effort a model lacks fails with an error listing the levels it offers;
  none of these accept `max`.
- Orchestrator (`gemini-pro-orchestrator-neon`, `gemini-pro-orchestrator`
  for Carbon, or `gemini-pro-orchestrator-argon`) plans with a large model and hands execution to
  a faster one inside each turn. `--effort` does not apply to it.
- An unknown model exits `1` with the available list; print mode never falls
  back silently.
- Availability depends on the plan. Gemini and Claude-or-GPT models draw on
  separate quota buckets: check them with `agy usage --json`, which spends
  nothing.

## Prompts and context

Text mode ignores stdin, and `-p -` is the literal prompt `-`. Pass a short
prompt as the `-p` value; Linux caps one argument at 128 KiB. For a brief
file, or any prompt built from untrusted text, send it as a stream-json
message on stdin:

```bash
(cd /path/to/repo && \
  jq -Rsc '{event: "user", message: {content: .}}' /tmp/agy-brief.md | \
  agy --model gemini-4-neon --effort medium \
    --input-format stream-json --output-format stream-json \
    > /tmp/agy-events.ndjson)
jq -r 'select(.event == "result") | .result.response' /tmp/agy-events.ndjson
```

`--input-format stream-json` needs `--output-format stream-json` and no `-p`.
Each stdin line is one turn in the same conversation; the run exits after
stdin closes and the last turn finishes.

The brief should state:

- the task, scope, and working directory;
- files or directories that must not change;
- required checks or acceptance criteria; and
- the final report expected, including anything left unverified.

What the agent loads:

- Rules: `AGENTS.md` and `GEMINI.md` in the working directory and each parent
  up to the repository root, plus the global `~/.gemini/GEMINI.md`,
  `~/.gemini/AGENTS.md` and `~/.gemini/config/` counterparts.
- Skills: `.agents/skills/` in the workspace, `~/.gemini/config/skills/`,
  and `~/.agents/skills/`. Invoke one with `/skill-name` at the start of the
  prompt; `--disable-slash-commands` turns expansion off.
- `--add-dir` adds a workspace directory (repeatable).
- `--settings '<json>'` (or a file path) overlays `settings.json` keys for
  one run. Each top-level key is replaced whole, so a `permissions` overlay
  drops every saved rule; restate any you still need.
- `-p "/permissions"`, `/config`, `/skills`, `/model` and `/usage` print
  state without starting a turn. Combine them with the same `--settings` to
  confirm what a run will get.

## Output

- `--output-format text` (default) prints the final response.
- `--output-format json` prints one object: `conversation_id`, `status`,
  `response`, `usage`, `num_turns`, `duration_seconds`, and when relevant
  `error`, `finished_reason`, and `denied_actions`.
- `--output-format stream-json` prints newline-delimited events: one `init`
  (model, `cwd`, tools, `permission_mode`), `step_update` events for steps,
  tool calls and text deltas, and a `result` per turn with the json shape.
  It takes no `--verbose`.
- `--json-schema '<schema>'` (inline or a file path) requires an object-rooted
  schema and puts the validated value in `structured_output`.

```bash
agy --model gemini-4-hydrogen --output-format json \
  --json-schema '{"type":"object","properties":{"risks":{"type":"array","items":{"type":"string"}}},"required":["risks"]}' \
  -p "List the risky changes in the working tree." \
  | jq '.structured_output'
```

Exit codes are `0` for a completed turn, `1` for startup and configuration
errors (unknown model, missing conversation, invalid schema), `2` for usage
errors, and `3` when a turn fails or hits `--print-timeout`. A failed turn
also writes an `AGY_ERROR: {...}` line to stderr. Exit `0` alone does not
mean the task was done: check `status`, `finished_reason`, `denied_actions`,
and whether `response` is empty.

## Permissions

A headless run inherits `agentMode` and `toolPermission` from
`~/.gemini/antigravity-cli/settings.json`. Unset, `agentMode` is `auto` where
the terminal sandbox is available. Nobody answers prompts in an unattended
run, so set policy explicitly for every run.

`--mode` sets the agent mode:

- `accept-edits` approves workspace edits;
- `auto` approves edits and safe commands, with a reviewer agent for commands
  that leave the terminal sandbox;
- `plan` writes an implementation plan under
  `~/.gemini/antigravity-cli/brain/<conversation_id>/` and stops without
  editing. It is a planning step, not a review mode.

`toolPermission` decides when tools need approval. Set it with
`--settings '{"toolPermission":"..."}'`:

- `request-review` approves nothing beyond workspace reads and edits the mode
  allows;
- `proceed-in-sandbox` runs commands inside the terminal sandbox;
- `strict` asks before every action;
- `always-proceed` runs everything that no rule denies.
  `--dangerously-skip-permissions` sets it, and it also opens reads and
  writes outside the workspace.

An action that would need approval is soft-denied. The run still exits `0`
with status `SUCCESS`, lists the action in `denied_actions`, and writes a
notice to stderr; the response is often empty because the turn ends there.
An explicit `deny` rule instead returns the denial to the model, which keeps
working and reports it. So a controlled run is cleaner as
`always-proceed` with deny rules than as `request-review` with gaps.

Rules are `action(target)` strings under `permissions.allow`, `ask`, and
`deny`. Deny beats ask, and ask beats allow, so an allow cannot carve an
exception out of a deny.

- `command(git diff)` matches by token prefix; `command(*)` matches every
  command.
- `command(regex:...)` takes Go RE2 syntax, which has no lookahead. A pattern
  RE2 cannot compile is accepted and matches nothing, so test every regex
  rule against a harmless command before relying on it.
- `read_file(path)` and `write_file(path)` match paths, and allowing a write
  also allows a read.
- `read_url(domain)` and `execute_url(domain)` cover web pages.
- `mcp(server/tool)` covers MCP tools.

The `search_web` tool is outside these rules: denying `read_url(*)` and
`execute_url(*)` does not stop it, and no documented setting disables it.
Search queries built from the brief leave the machine. For work that must not
go upstream, say so in the brief and confirm from `stream-json` that no
`search_web` step ran.

A read-only run:

```bash
agy --dangerously-skip-permissions \
  --settings '{"permissions":{"deny":["write_file(*)","command(*)"]}}' \
  --output-format json -p "..."
```

`--sandbox` turns on the terminal sandbox. Under `always-proceed`, commands
ran outside it in testing, and its confinement varied with other settings.
It is not an isolation boundary: for untrusted work use a disposable
checkout, container, or VM.

## Review a diff

The agent cannot read stdin in text mode, so put the diff in the brief and
deny edits and commands; the reviewer then needs no tool access:

```bash
{ printf 'You are an independent code reviewer. Do not edit files. Return prioritized findings with file and line references.\n\n'
  git diff --cached --no-ext-diff
} | jq -Rsc '{event: "user", message: {content: .}}' | \
  agy --model gemini-4-neon --effort high \
    --dangerously-skip-permissions \
    --settings '{"permissions":{"deny":["write_file(*)","command(*)"]}}' \
    --input-format stream-json --output-format stream-json \
  | jq -r 'select(.event == "result") | .result.response' \
  > /tmp/agy-review.md
```

Use an explicit range such as `git diff origin/main...HEAD` when that is the
scope. Prefer a reviewer from a different model family than the author; if
that is impossible, use a fresh conversation and label the review as weaker.
A review reports findings; it does not fix them.

## Conversations

Every run saves a conversation, and `conversation_id` is the handoff key:

```bash
conversation_id=$(agy --output-format json -p "Start the investigation" \
  | jq -r '.conversation_id')
agy --conversation "$conversation_id" --output-format json \
  -p "Continue the investigation and verify the result"
```

- An unknown ID exits `1` rather than starting a new conversation.
- `-c` (`--continue`) resumes the most recent conversation for the current
  directory.
- One stream-json process can also run several turns in one conversation.
- `agy conversations list` and `agy conversations clean` manage saved
  conversations.

## Long-running jobs

`agy -p` blocks until the turn finishes and has no time limit by default.
It waits for background tasks the agent started, and leaves daemon tasks such
as dev servers running after it exits.

`--print-timeout <duration>` bounds a run. On expiry it exits `3` with
`finished_reason: "print_timeout"` and a partial response.

If the calling harness reaps its children, launch the run under an owner it
does not control (systemd, `launchd`, a terminal multiplexer, a container):

```bash
systemd-run --user --unit=agy-<job> --collect /path/to/runner.sh
```

The runner should call `agy` by absolute path and write prompts and results
to inspectable files.

## Failed or interrupted runs

The agent may have edited files before a run stopped, or before a
soft-denied action ended its turn. Inspect before retrying:

```bash
git status --short
git diff
```

Run the relevant checks yourself, then resume the conversation or write a new
brief that accounts for the edits. A safety filter can end a turn with a
content-filter message; report that as a result rather than retrying blindly.
For authentication, quota, or model failures, report the exact invocation,
the `AGY_ERROR` line, and `agy usage` if quota is in doubt.
