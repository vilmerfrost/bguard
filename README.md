# bguard v2

A local PreToolUse command and intent firewall for macOS and Linux. The CLI, parsers, rules, fixtures and tests use Blood 0.0.25, with 0% Python. bguard never executes an event.

**A hook cannot provide an OS kernel sandbox.** A file or link can change after the check. A permitted tool can read other files through its configuration, plugins, aliases, a recursive directory walk or the code it runs. Pair the hook with macOS Seatbelt or Linux Bubblewrap, a trusted executable search path, restricted credentials and an independent approval step. Treat the hook process, its working directory, its policy, the host adapter and the reported event as trusted inputs to the enforcement boundary. Block on a missing response, malformed output, timeout or abnormal termination.

## Build

Install Blood 0.0.25. `package.lock` pins [`bsafe`](https://github.com/vilmerfrost/bsafe) with only the `.Fs` capability and the compiler's `toml` package:

```sh
blood pkg fetch
blood build --release -o ./bguard
```

The built binary is standalone and needs no external runtime or checkout.

## Run

```sh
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
* `check --audit FILE.jsonl` appends the action, rule and reason under a nonblocking lock. It refuses final symlinks, nonregular files, multiple hard links and redirected parent directories. Use a private, canonical, trusted directory. File creation requests mode 0600. Reasons come from policy, so keep them public. Receipts omit raw event data and cannot serve as replay input.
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

For Claude Code and Cursor, a successful check prints `{}` and exits 0. This leaves approval to the host, including for `git push origin main` and edits to Git hooks or agent settings. Even a matching local `allow` rule emits no permission grant. Whether the host prompts depends on its own settings. Both `deny` and `defer` block the live call and exit 2. A host may use stderr for exit 2. The internal actions in audit records, replay, policy tests and `explain` stay unchanged.

These are local adapter contracts tested with fixtures. The build does not install hooks or verify a live client. MCP requires a host that enforces the decision before invoking a tool. For generic output, require an explicit `action` of `allow` and exit 0. A deferred live operation is blocked. The Codex and Droid adapters still emit explicit native permissions. Configure independent approvals for them.

The JSON parser checks the entire document, including nested metadata, and compares decoded keys. It rejects duplicates, ambiguous command or path fields, unknown tools, input over 1 MiB, nesting over 48 and more than 4096 keys per object. Malformed input never falls through to a default allow.

## Policy and limits

With no flag the CLI uses `bguard.toml` in its process working directory when present. Otherwise it uses the built-ins. Prefer an explicit, trusted `--policy FILE` outside the agent's writable tree. Missing explicit files, symlinks, invalid TOML, unknown fields, duplicate rule IDs and files larger than 1 MiB fail closed.

The shell parser supports a conservative subset of POSIX, Bash and zsh. It handles quoted word fragments, escapes, ANSI-C hex and octal, assignments, lists, pipelines, groups, file redirections, descriptor duplication and closing (`2>&1`, `<&0`, `2>&-`), simple heredocs, command substitutions and common wrapper options. It recursively parses literal shell scripts and eval arguments. Runtime substitutions and xargs have unknown output, so the consuming command is blocked. Unsupported forms include shell functions, control flow, parameter expansion, glob expansion, comments, multiple heredocs and some flag combinations. The parser caps shell text at 64 KiB and nesting at 16. A complete shell interpreter would accept more inputs.

The built-ins check arguments, assignments, files and redirects against `bsafe.fence`. Existing link components go through `bsafe.pinned.resolve_safe`. Relative names start in the event working directory. Literal `cd dir && ...` chains and Git's `-C dir` change the base for subsequent path checks. Ambiguous changes such as a piped `cd` are rejected. Regex arguments may contain backslashes. Long text such as a commit message can exceed the filesystem name limit. Both still pass through secret-name checks. File events and redirections retain strict path checks.

The defaults in [src/policy.blood](src/policy.blood) recognize common Blood, pytest, Make, Cargo, npm, pnpm, Yarn and Bun workflows, plus Git operations such as `switch`, `status`, `diff` and `log`. They recognize `gh pr` after supported global options such as `-R`, `--repo` and `--hostname`. A later argument named `pr` cannot authorize a different command. Treat project scripts, build files and tool configuration as executable code.

The built-ins block untrusted environment changes, parent traversal, unresolved links, unsupported syntax, removal and permission commands such as `rm` and `chmod`, forced or deleting pushes, unrecognized push flags and admin merges. They also block external program options including Git grep's `-O` and `--open-files-in-pager`, Sort's `--compress-program` and ripgrep's `--hostname-bin` and `--pre*`. Some harmless invocations will still be denied.

See [example.toml](example.toml) for runnable rules and cases. Each `[[rules]]` needs a unique `id` and an `action`. Optional selectors are conjunctive. `match_tool` matches the normalized tool name, `match_cmd` the executable basename and `match_arg` one complete argument. `match_path_glob` uses bsafe's case-insensitive segment rules on file paths, command words and redirects. A single star stays in a segment and a double star crosses segments. Omitted selectors match everything. An optional `reason` is returned to the caller. Any hard denial wins. Across all commands a custom deny outranks defer, which outranks allow. Unknown executables and subcommands are denied by default.

To extend the defaults, use a trusted `allow` rule with an exact `match_cmd`. Add `match_arg` to restrict the extension to the first argument of a new executable. For an unsupported Git, gh or package manager verb, `match_arg` is required and must match the verb in position. For `npm run docs`, use `match_cmd = "npm"` and `match_arg = "docs"`. An allow with no command selector cannot extend the defaults. Each command in a chain must pass separately. Hard restrictions still apply to every argument, including in custom commands. Only authorize tools and scripts whose behavior you trust.

Each `[[tests]]` takes `cmd` or `file`, optional `tool`, `cwd` and `name`, and an `expect` action. Tests use the same evaluator as live checks.

## Verification

Run the commands in [AGENTS.md](AGENTS.md). The 17/17 torture gate includes 188 denial cases, mixed quoting, compound commands, strict JSON, invalid policies, unknown syntax, disposable symlink fixtures, audit-file integrity, over 1000 one-byte mutations, benign cases, seven provider envelopes, Claude Code and Cursor passthrough, positional gh parsing, 60 everyday commands, policy extensions and external program flags. Mutation seeds retain an independent sensitive operand so a changed filename alone cannot invalidate the expected denial. Passing these finite tests cannot prove universal coverage.

On one macOS ARM64 release run, 101 separate `check` launches had a median of 2.064 ms. A warm `check --stream` process had a median of 0.047 ms and p95 of 0.082 ms for 1001 sequential pipe round trips. Both checks used the same git status event with built-ins. Replay with example.toml took 193.15 ms for 10,000 copies of that event. Process startup, filesystem load, event shape and policy size affect latency. The sub-millisecond result applies to the warm stream only.
