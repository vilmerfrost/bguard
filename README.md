# bguard v2.1.0

A local PreToolUse command and intent firewall for macOS and Linux. The CLI, parsers, rules, fixtures and tests use Blood 0.0.25, with 0% Python. bguard never executes an event.

**A hook cannot provide an OS kernel sandbox.** A file or link can change after the check. A permitted tool can read other files through its configuration, plugins, aliases, a recursive directory walk or the code it runs. Pair the hook with macOS Seatbelt or Linux Bubblewrap, a trusted executable search path, restricted credentials and an independent approval step. Treat the hook process, its working directory, its policy, the host adapter and the reported event as trusted inputs to the enforcement boundary. Block on a missing response, malformed output, timeout or abnormal termination.

## Build

Install Blood 0.0.25. `package.lock` pins [`bsafe`](https://github.com/vilmerfrost/bsafe) with only the `.Fs` capability and the compiler's `toml` package:

```sh
blood pkg fetch
blood build --release -o ./bguard
```

The built binary is standalone and needs no external runtime or checkout.

## Direct Claude Code hook

Point a command hook in `settings.json` at the release binary. This example uses a trusted policy directory outside the workspace. Replace both absolute paths with your installation paths. The matcher limits dispatch to supported tools.

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "^(Bash|Read|Write|Edit|MultiEdit|NotebookEdit|Grep|Glob)$",
      "hooks": [{
        "type": "command",
        "command": "/usr/local/bin/bguard hook --provider claude --policy-dir /etc/bguard/rules.d"
      }]
    }]
  }
}
```

`hook --provider claude` reads one event. It returns exit 0 with `{}` on allow. A denial, deferral, invalid event, policy error or audit failure returns exit 0 with a [PreToolUse decision](https://code.claude.com/docs/en/hooks#pretooluse-decision-control). Check the JSON to determine the outcome. Bad arguments and output failures exit 2. No dispatcher or interpreter is required.

```json
{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"protected-path - Changes to automation and lock files need review."}}
```

The native reason starts with the denial code. For a separate `deny_code` field, use `--audit FILE.jsonl`, `check` or `explain --json`. Keep audit files outside the policy directory and workspace. The hook never grants permission on behalf of the host.

## Run

```sh
./bguard --version
printf '%s\n' '{"tool_name":"Bash","tool_input":{"command":"git status"}}' |
  ./bguard check --provider claude --json
./bguard explain --cmd "timeout 5 git status" --json
./bguard explain --file README.md
./bguard test-policy example.toml --json
printf '%s\n' '{"command":"git status","expected":"allow"}' > events.jsonl
./bguard replay --policy example.toml --log events.jsonl --json
./bguard check --stream --json < events.jsonl
```

* `check` reads one UTF-8 JSON object from stdin. It always emits JSON. Only an internal `allow` exits 0. For Claude Code and Cursor this means passthrough. A deny, defer, bad option, invalid policy, unreadable input or unsafe audit destination exits 2. `--json` is optional here.
* `check --stream` keeps one process open. Send exactly one JSON object per line, terminated by LF. Read one decision before dispatching that event. A truncated final line is denied. Exit 2 at EOF indicates at least one blocked record. The process loads policy once. Restart it after editing policy. A stream client must enforce every response independently.
* `check --audit FILE.jsonl` appends the action, rule, denial code and reason under a nonblocking lock. It refuses final symlinks, nonregular files, multiple hard links and redirected parent directories. Use a private, canonical, trusted directory. File creation requests mode 0600. Reasons come from policy, so keep them public. Receipts omit raw event data and cannot serve as replay input.
* `explain` accepts `--cmd`, `--file` or both. Add `--json` for the command list with nesting depth, wrappers, assignments, redirections and operators. The trace can disclose arguments. Keep it local. Syntax errors return a deny with no partial parse.
* `replay` reads a trusted JSONL file into memory. Each line contains a provider event with optional `expected` set to `allow`, `deny` or `defer`. Blank lines are ignored. Invalid records count as invalid and denied. The output includes counts, mismatches and elapsed nanoseconds including log I/O. Use bounded files. Both replay and `test-policy` exit 0 on success, 1 on mismatches and 2 for invalid input or an empty run.

## Hook formats

Prefer an explicit `--provider` when the host is known. The default `auto` uses discriminators when present. Several hosts send indistinguishable payloads. An explicit provider selects the response format and rejects a conflicting provider field.

| Provider | Representative input | Decision output |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/hooks) | `tool_name` and `tool_input.command` or `file_path` | `{}` on passthrough, PreToolUse `permissionDecision: "deny"` on block |
| [Codex](https://developers.openai.com/codex/hooks/) | Bash, `command`, `cmd`, or string array `argv`, optional `cwd` | PreToolUse permissionDecision |
| Antigravity | `run_command` with `CommandLine`, file tools with `Path` | action, rule and reason |
| Muse | `tool` with nested `args.cmd` or `args.path` | action, rule and reason |
| [Factory Droid](https://docs.factory.com/harness/hooks) | Execute or Read under `tool_input` | PreToolUse permissionDecision |
| [Cursor](https://cursor.com/docs/agent/hooks) | `preToolUse` with `tool_input`, or `beforeShellExecution` with `command` | `{}` on passthrough, `permission: "deny"` with `user_message` and `agent_message` on block |
| MCP | `tools/call` params, `mcp__server__tool` or `call_mcp_tool` with ServerName, ToolName and Arguments | action, rule and reason |

For Claude Code and Cursor, a successful check prints `{}` and exits 0. This leaves approval to the host, including for `git push origin main` and edits to Git hooks or agent settings. Even a matching local `allow` rule emits no permission grant. Whether the host prompts depends on its own settings. With `check`, both `deny` and `defer` block the live call and exit 2. The direct Claude `hook` mode uses exit 0 for a delivered decision. A host may use stderr for exit 2. The internal actions in audit records, replay, policy tests and `explain` stay unchanged.

These are local adapter contracts tested with fixtures. The build does not install hooks or verify a live client. MCP requires a host that enforces the decision before invoking a tool. For generic output, require an explicit `action` of `allow` and exit 0. A deferred live operation is blocked. The Codex and Droid adapters still emit explicit native permissions. Configure independent approvals for them.

The JSON parser checks the entire document, including nested metadata, and compares decoded keys. It rejects duplicates, ambiguous command or path fields, unknown tools, input over 1 MiB, nesting over 48 and more than 4096 keys per object. Malformed input never falls through to a default allow.

## Policy and limits

With neither policy flag the CLI uses `bguard.toml` in its process working directory when present. Otherwise it uses the built-ins. Prefer an explicit, trusted `--policy FILE` outside the agent's writable tree. Missing explicit files, symlinks, invalid TOML, unknown fields, duplicate rule IDs and files larger than 1 MiB fail closed.

Use `--policy-dir DIR` to read top-level `*.toml` files in lexicographic filename order. If you also pass `--policy FILE`, its rules and tests come first, regardless of flag order. A directory alone skips automatic `bguard.toml` discovery. An empty directory adds no rules. `test-policy [FILE] --policy-dir DIR` runs the combined examples. A missing or unreadable directory, a symlink entry (even if internal), an invalid filename encoding, a nonregular TOML file or any invalid fragment blocks loading. Files in the directory use the pinned bsafe reader. The combined policy permits up to 1024 rules and 1024 tests.

The shell parser supports a conservative subset of POSIX, Bash and zsh. It handles quoted word fragments, escapes, ANSI-C hex and octal, assignments, lists, pipelines, groups, file redirections, descriptor duplication and closing (`2>&1`, `<&0`, `2>&-`), simple heredocs, command substitutions and common wrapper options. It recursively parses literal shell scripts and eval arguments. Runtime substitutions and xargs have unknown output, so the consuming command is blocked. Unsupported forms include shell functions, control flow, parameter expansion, glob expansion, comments, multiple heredocs and some flag combinations. The parser caps shell text at 64 KiB and nesting at 16. A complete shell interpreter would accept more inputs.

The built-ins check arguments, assignments, files and redirects against `bsafe.fence`. Existing link components go through `bsafe.pinned.resolve_safe`. Relative names start in the event working directory. Literal `cd dir && ...` chains and Git's `-C dir` change the base for subsequent path checks. Ambiguous changes such as a piped `cd` are rejected. Regex arguments may contain backslashes. Long text such as a commit message can exceed the filesystem name limit. Both still pass through secret-name checks. File events and redirections retain strict path checks.

The defaults in [src/policy.blood](src/policy.blood) recognize common Blood, pytest, Make, Cargo, npm, pnpm, Yarn and Bun workflows, plus Git operations such as `switch`, `status`, `diff` and `log`. They recognize `gh pr` after supported global options such as `-R`, `--repo` and `--hostname`. A later argument named `pr` cannot authorize a different command. Treat project scripts, build files and tool configuration as executable code.

The built-ins block untrusted environment changes, parent traversal, unresolved links, unsupported syntax, removal and permission commands such as `rm` and `chmod`, forced or deleting pushes, unrecognized push flags and admin merges. They also block external program options including Git grep's `-O` and `--open-files-in-pager`, Sort's `--compress-program` and ripgrep's `--hostname-bin` and `--pre*`. Some harmless invocations will still be denied.

See [example.toml](example.toml) for runnable rules and cases. Each `[[rules]]` needs a unique `id` and an `action`. Optional selectors are conjunctive. `match_tool` matches the normalized tool name, `match_cmd` the executable basename and `match_arg` one complete argument. `match_path_glob` uses bsafe's case-insensitive segment rules on file paths, command words and redirects. A single star stays in a segment and a double star crosses segments. Omitted selectors match everything. An optional `reason` is returned to the caller. Any hard denial wins. Across all commands a custom deny outranks defer, which outranks allow. Unknown executables and subcommands are denied by default.

To extend the defaults, use a trusted `allow` rule with an exact `match_cmd`. Add `match_arg` to restrict the extension to the first argument of a new executable. For an unsupported Git, gh or package manager verb, `match_arg` is required and must match the verb in position. For `npm run docs`, use `match_cmd = "npm"` and `match_arg = "docs"`. An allow with no command selector cannot extend the defaults. Each command in a chain must pass separately. Hard restrictions still apply to every argument, including in custom commands. Only authorize tools and scripts whose behavior you trust.

### File tools and conditions

Use `match_tools = ["Write", "Edit", "MultiEdit"]` and `match_path_globs = [".git/hooks/**", ".github/workflows/**", "*.lock"]` to match any listed tool paired with any listed pattern. Each array must have at least one entry. Use only one spelling per selector, singular or plural. File events check the supplied path and its resolved spelling relative to the event directory. `NotebookEdit` accepts `notebook_path`. `Grep` and `Glob` accept `path` and default to the event directory when only a search pattern is supplied. The hook checks the search root. It cannot inspect every file a recursive tool may visit.

After selectors match, **any** of these conditions triggers the rule's action. With no conditions, the action applies immediately. Use deny or defer for prerequisites. A conditional allow also takes effect when the condition triggers, including when a required item is missing.

| TOML field | Trigger |
| --- | --- |
| `require_file = ".guard-ready"` | No regular file at that path. A final symlink cannot prove readiness. |
| `deny_if_file_exists = ".freeze"` | An entry exists, including a symlink. |
| `require_env = "CI_APPROVED"` | The variable is unset, empty or invalid UTF-8. |
| `deny_if_env_equals = ["MODE", "readonly"]` | The variable is set and matches the string exactly. |

Relative markers use the event's `cwd`, which defaults to the process directory. Absolute paths are supported. Protect markers from modification by the tools they govern. bguard checks metadata and its own environment directly, without running a child process. It checks files again for each stream record. Restart the stream to pick up environment or policy changes.

Set `deny_code = "protected-path"` to identify a denial or deferral independently of the human-readable `reason`. The default code is the rule ID. At equal severity the first matching rule wins. Hard denials always take priority, including when an allow rule has conditions.

Each `[[tests]]` takes `cmd` or `file`, optional `tool`, `cwd` and `name`, and an `expect` action. Tests use the same evaluator as live checks.

## Verification

Run the commands in [AGENTS.md](AGENTS.md). The 23/23 torture gate includes 188 denial cases, mixed quoting, compound commands, strict JSON, invalid policies, unknown syntax, disposable symlink fixtures, audit-file integrity, over 1000 one-byte mutations, benign cases, seven provider envelopes, Claude Code and Cursor passthrough, positional gh parsing, 60 everyday commands, policy extensions, external program flags, sorted policy loading, tool and path selectors, marker files, environment conditions, denial codes and the direct Claude hook contract. Mutation seeds retain an independent sensitive operand so a changed filename alone cannot invalidate the expected denial. Passing these finite tests cannot prove universal coverage.

### Example release measurements

Each run sent a Claude Bash event for `git status` in the package checkout. The policy directory contained one matching rule with all four predicates. The cold column measures 101 separate `hook` processes, including startup and exit. The stream column measures 1001 sequential pipe round trips through `check --stream`. Both columns show medians. The last column shows average time per event for 10,000 pipelined records in batches of 100.

| Platform | Cold | Stream round trip | Pipelined |
| --- | ---: | ---: | ---: |
| macOS arm64 | 1.455 ms | 28.00 µs | 23.08 µs |
| Linux x86_64 | 0.852 ms | 24.56 µs | 18.28 µs |

Process scheduling, filesystem load, event shape and policy size affect latency. These are sample measurements. A direct Claude command hook starts a fresh process for each event.
