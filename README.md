# bguard v3.5.0

## Quick start for agents

If the first line of `bguard explain --cmd 'git status'` says `no policy loaded`, only the built-in Group A firewall checked the command. Pass `--policy FILE` or `--policy-dir DIR` to check local rules. In JSON, this case has `"policy_loaded":false` and `"scope_off":false`. A skipped scope still says `policy: skipped`.

Start with `bguard explain --cmd 'git status' --json`. Use `bguard --version` to check the installed build and `bguard explain --help` for syntax. In managed repositories follow the local runner and approval rules. In other repositories, run the CLI directly. A missing command exits 2.

`explain` inspects text without executing it. A blocked `check` returns 2. Claude `hook` and `dispatch` return 0 when they deliver a deny decision, so inspect the decision before acting.

Inside a guarded shell, `bguard explain --cmd='cat .env' --json` can now run and report the simulated denial. Only the values of `explain --cmd` and `--file` (space or `=` form) skip the outer argument fence. The invocation must be a single literal command. Use an explicit path to the running binary or a trusted PATH whose first `bguard` entry identifies that binary. The hook and shell must share PATH and working directory semantics. Shell aliases and functions are outside the hook's view.

Assignments, wrappers, substitutions, redirects and compound commands get no exception. A policy allow with `allow_secret_globs` cannot release other arguments to a program named `bguard`. Rules and escalations see the original arguments. The trace masks nested simulation values and returns an empty command list on secret denials. `--file` never reads the simulated file's contents. It can inspect metadata and reveal that a link points to a protected path. A fenced name alone does not prove that the file exists. `check` takes events on stdin and rejects both flags.

Replay borrows records from the validated log. Nested objects can be checked without an extra copy. The hard denylist, policy precedence and host approval rules still apply.

`bguard --help dispatch` and `bguard dispatch --help` both show usage. `explain` reports the scope in text and JSON (`scope`). JSON keeps `policy_loaded` for loaded policy and `scope_off` for a decision to skip it. A rule without a reason gets a default explanation. Denials point to the blocked operation or argument position and suggest a next step without copying protected values into the reason. Usage denials name the unknown, repeated, missing or invalid flag, and never repeat a value. Invalid dispatch arguments emit a native denial and exit 2. Valid dispatch calls retain the native decision and escalation contracts. You can repeat `--always-policy-file`, `--always-policy-dir`, `--policy-dir`, `--ignore-off-if-env` and `--escalate-arg`.

**Zero-Friction Hard-Denylist**. All adapters allow valid calls by default on every host and repository. Group A and explicit policy denials or deferrals still block calls. No command registration is required. Upgrading from v2 opens access to arbitrary tools, scripts, network requests and repository changes. Review host approvals and add any local restrictions before upgrading.

A local PreToolUse command and intent firewall for macOS and Linux. The CLI, parsers, rules, fixtures and tests use Blood 0.0.30, with 0% Python. bguard never executes an event.

**A hook cannot provide an OS kernel sandbox.** A file or link can change after the check. A permitted tool can read other files through its configuration, plugins, aliases, a recursive directory walk or the code it runs. Pair the hook with macOS Seatbelt or Linux Bubblewrap, a trusted executable search path, restricted credentials and an independent approval step. Treat the hook process, its working directory, its policy, the host adapter and the reported event as trusted inputs to the enforcement boundary. Block on a missing response, malformed output, timeout or abnormal termination.

## Local telemetry

The CLI uses [btelemetry 0.4.0](https://github.com/vilmerfrost/btelemetry/tree/a799c5ae9b9c2e89adea758faba76786eba658ba).
Source builds need a C11 compiler for its peak RSS shim. The dependency has
`.Clock`, `.Env`, `.Fs` and FFI access. Each invocation logs a timestamp,
the tool and a known command name, the project basename, elapsed time, peak RSS,
stdout bytes, estimated tokens, exit code and structured outcome (`refused` on
policy or firewall denials). It omits arguments, full paths and
output content. An escalated child inherits stdout. Its writes are excluded from the guard’s byte count.

Run `bloodtools stats --tool bguard` to read the local log. It defaults to
`$XDG_CACHE_HOME/bloodtools/telemetry.jsonl` or `~/.cache/bloodtools/telemetry.jsonl`.
Set `BLOODTOOLS_TELEMETRY_FILE` to a dedicated file in a trusted directory.
Project names can be sensitive. Set `BLOODTOOLS_TELEMETRY=0` or
`BLOODTOOLS_NO_TELEMETRY=1` to skip recording.

## Build

Install Blood 0.0.30 and a C11 compiler. `package.lock` pins [bsafe 0.4.0](https://github.com/vilmerfrost/bsafe/tree/3fdf67b81db1f736e43bbb25644c440523136567) with only the `.Fs` capability and the compiler's `toml` and `regex` packages.

```sh
blood pkg fetch
blood build --release -o ./bguard
```

The built binary is standalone and needs no external runtime or checkout.

## Direct Codex hook

Use a [Codex PreToolUse hook](https://developers.openai.com/codex/hooks/) with a Bash matcher and an absolute path to the release binary. The hook reads one JSON event from stdin. Test the same path locally with

```sh
printf '%s\n' '{"hook_event_name":"PreToolUse","turn_id":"turn","tool_name":"Bash","tool_input":{"command":"git status"}}' | ./bguard hook --provider codex --policy example.toml
```

The adapter accepts shell commands as strings or argument arrays, including `exec_command` with `cmd`, `shell_command`, `shell`, `local_shell` and `command`. A delivered PreToolUse allow or deny exits 0. Invalid events, deferrals and policy failures deny. Bad CLI arguments or output failures exit 2.

With `--provider codex`, `hook`, `dispatch` and plain `check` print `{}` and exit 0 on allow. When `hook` or `dispatch` blocks a call, the response has only `hookSpecificOutput` at the top level. It contains `hookEventName` set to `PreToolUse`, `permissionDecision` set to `deny` and `permissionDecisionReason` with the code and explanation. Codex can ignore a denial if the response includes extra fields. Use `check --provider codex` for top-level `deny_code` and `reason` on blocks.

An escalation needs host review. Codex does not enforce an `ask` decision, so the hook denies with reason `escalate - host review required` and records `action: "escalate"` and the rule in `--audit`. Use `dispatch --provider codex` with a trusted escalation command to forward the event. Direct hooks never launch a process. Telemetry uses the fixed label `hook-codex`.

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

`hook --provider claude` reads one event. It returns exit 0 with `{}` on allow. A denial, deferral, invalid event, policy error or `--audit` failure returns exit 0 with a [PreToolUse decision](https://code.claude.com/docs/en/hooks#pretooluse-decision-control). Check the JSON to determine the outcome. Bad arguments and output failures exit 2. No dispatcher or interpreter is required.

```json
{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"protected-path - Changes to automation and lock files need review."}}
```

The native reason starts with the denial code. For a separate `deny_code` field, use `--audit FILE.jsonl`, `check` or `explain --json`. Keep audit files outside the policy directory and workspace. The hook never grants permission on behalf of the host.

## Dispatch selected calls to a second hook

Use `dispatch` for supported tool events when a second hook only needs to see some calls. Configure a trusted executable and policy outside the writable workspace.

```sh
printf '%s\n' '{"tool_name":"Bash","tool_input":{"command":"git status"}}' |
  ./bguard dispatch --provider claude --policy example.toml \
    --escalate-cmd /usr/local/bin/fallback-hook --escalate-arg --strict
./bguard explain --tool Edit --file config/settings.toml --policy example.toml --json
```

Dispatch reads at most 1,048,576 bytes, normalizes the event and resolves its scope before loading policy. An invalid event, policy error, `--audit` failure, denial or deferral returns a provider denial and exit 0. An allowed event with no matching escalation prints the provider's allow response and exits 0. Both paths run entirely in Blood without starting a child.

A selected `action = "escalate"` rule launches the fallback. Otherwise the first matching `[[escalate]]` can route a permitted event. Each `--escalate-arg` supplies one literal argument in order. The command runs directly with the original stdin bytes and inherits the environment with `BGUARD_DISPATCHED=1` and `BGUARD_VERSION=3.5.0` set for the child. These replace stale values. The child environment must be valid UTF-8. Its stdout, stderr and exit code pass through unchanged. The fallback must implement the host's decision contract. A match without a command returns a deny with `dispatch_no_escalate_cmd`. A launch failure returns a deny with `dispatch_escalate_failed`. Both exit 0. Use `--audit FILE.jsonl` for the local decision. An escalation records the selected rule before launch. A failed launch adds a denial.

```toml
[[escalate]]
name = "strict-publish"
match_tools = ["Bash"]
match_commands = ["git push*", "gh *"]
if_env_equals = ["GUARD_MODE", "strict"]
```

Each table needs a nonempty unique `name` and at least one condition. All specified conditions must match. Within each matcher array, any entry can match. Use separate tables for alternatives. Setting `always = true` makes a rule unconditional after the firewall allows the event. Unknown or duplicate keys invalidate the policy.

| Condition | When it matches |
| --- | --- |
| `match_tools` | Exact name or case-sensitive glob, including qualified names such as `mcp__*` for supported tools. An empty array matches any tool. |
| `match_path_globs` | A case-insensitive glob checks the supplied path, its normalized relative spelling and the physical path relative to the resolved event directory. This includes directory links and missing leaves. |
| `match_write_targets` | Uses the same write destinations as firewall rules. A read of the same file does not match. |
| `match_commands` | A case-sensitive glob matches the raw command or one parsed command with its arguments joined by spaces. Tool and command globs support `*` and `?`. |
| `match_substrings` | A literal occurs in the command or file path. |
| `if_file_exists` | The path has an entry, including a symlink. |
| `if_dir_nonempty` | The directory contains at least one entry, including hidden files. |
| `if_env_set` | The variable exists and has a nonempty value. |
| `if_env_equals` | The two strings give an environment name and its exact expected value. Unset differs from empty. |

Both filesystem conditions expand `~`, `$HOME` and `${HOME}` using `HOME` and resolve relative names from the event's `cwd`. Missing markers do not match. Probe errors block dispatch. `check`, `replay` and hooks other than Codex evaluate the firewall alone.

## Run

```sh
./bguard --version
printf '%s\n' '{"tool_name":"Bash","tool_input":{"command":"git status"}}' |
  ./bguard check --provider claude --json
./bguard explain --exit-code --cmd "timeout 5 git status" --json
./bguard explain --file README.md
./bguard policy lint example.toml --json
./bguard test-policy example.toml --flag-order --json
printf '%s\n' '{"command":"git status","expected":"allow"}' > events.jsonl
./bguard replay --policy example.toml --log events.jsonl --json
./bguard diff-policy old.toml new.toml --log events.jsonl --json
./bguard check --stream --json < events.jsonl
```

* `check` reads one UTF-8 JSON object from stdin. It always emits JSON. `allow` and `warn` exit 0. For Claude Code, Codex and Cursor this means passthrough. A deny, defer, bad option, invalid policy, unreadable input or unsafe audit destination exits 2. `--json` includes mandatory policy metadata even on allows. Input errors distinguish malformed JSON, invalid encoding, the 1 MiB limit, conflicting aliases and unknown or incompatible tools without quoting the input.
* `check --stream` keeps one process open. Send exactly one JSON object per line, terminated by LF. Read one decision before dispatching that event. A truncated final line is denied. Exit 2 at EOF indicates at least one blocked record. The process loads policy once. Restart it after editing policy. A stream client must enforce every response independently.
* `hook` and `dispatch` accept `--audit-log PATH` for best-effort JSONL on native denials, deferrals and direct Codex hook escalations. Each record contains `ts` (Unix nanoseconds), `hook`, `code`, `decision`, `tool`, `target`, `cwd`, `reason`, `rule_id`, `policy_file`, `policy_line`, `scope`, `cause`, `replacement` and a redacted `explain_cmd`. The target is a file path, a known program name or `command`. No raw arguments or file contents are recorded. Use a private, trusted directory and public policy reasons. Each record uses one append write to a single-link regular file with mode 0600. Logging errors leave the decision unchanged.
* `check --audit FILE.jsonl` appends the action, rule, denial code, reason and diagnostic fields (`rule_id`, `policy_file`, `policy_line`, `scope`, `cause`, `replacement`, `explain_cmd`) under a nonblocking lock. It refuses final symlinks, nonregular files, multiple hard links and redirected parent directories. Use a private, canonical, trusted directory. File creation requests mode 0600. Reasons come from policy, so keep them public. Receipts omit raw event data and cannot serve as replay input.
* `explain` accepts `--cmd`, `--file` or both, plus `--exit-code` for explicit preflight checks without execution. Add `--tool NAME` to select the tool. Use `bguard explain --cwd ./worktree --cmd 'git status'` to simulate another checkout. Text shows compact argument lists, policy layers (`always`, `global`, `project`, including `empty` and `skipped` layers) and denial diagnostics (`rule_id`, `policy_file:policy_line`, `scope`, `cause`, `replacement`, `explain_cmd`). JSON adds `always_policy_loaded` and `policy_layers` alongside `policy_loaded`, `scope_off`, `scope`, `escalate` and `escalate_rule`. Missing configured policy files or directories are explicitly disclosed. Explain text and JSON traces scrub recognized secrets, URL credentials and query tokens, authorization headers, secret environment assignments and secret flag values via `bsafe.redact` while preserving command structure and rule diagnostics. Passing another known `bguard` flag immediately after `--cmd` or `--file` without `--` (such as `bguard explain --cmd --json`) exits 2 with a JSON usage error instead of treating the flag name as a command; use `--cmd -- VALUE` or `--cmd=VALUE` for literal flag-like strings. Syntax errors return a deny with no partial parse.
* `policy lint [FILE | --policy FILE] [--policy-dir DIR] [--always-policy-file FILE] [--always-policy-dir DIR] [--json]` statically flags rule shadowing (`rule_shadowed`), untested rules (`untested_rule`), cross-flag leak risks (`cross_flag_leak`, e.g., `unless_args_any` value leaks or broad interior-wildcard raw globs), and wildcard boundary traps (`wildcard_boundary`, e.g., `match_write_targets = ["**"]` without `"/**"`). Exit 0 clean, 1 findings reported, 2 invalid arguments or unreadable policy.
* `test-policy` accepts `--filter PATTERN`, `--rule ID`, `--only-failures` and `--flag-order` (which automatically tests argument-order permutations for multi-flag commands). `test FILE` is an alias for `test-policy FILE`. Every subcommand provides mode-specific `--help`.
* `diff-policy OLD NEW --log EVENTS.jsonl [--json]` compares two policy files using the same routing as dispatch. It never forwards an event. Supply trusted original provider events, one per line. Neither redacted receipt format contains enough data to reconstruct events. Run in the intended environment because paths, markers and environment predicates use current state.
* Only changes in the routed action appear. Text and JSON identify the one-based log line and old and new decisions. A rule or reason change alone produces no entry. JSON includes `flips`, `total`, `changed`, `unchanged`, `invalid` and `elapsed_ns`. Blank lines keep their line numbers and do not count as events. Exit 0 includes changed verdicts. Invalid records, empty input and load errors exit 2.
* `replay` reads a trusted JSONL file into memory. Each line contains a provider event with optional `expected` set to a rule action. Blank lines are ignored. Invalid records count as invalid and denied. The output includes counts, mismatches and elapsed nanoseconds including log I/O. Use bounded files. Both replay and `test-policy` exit 0 on success, 1 on mismatches and 2 for invalid input or an empty run.

## Hook formats

`hook` and `dispatch` require `--provider` with one of the first seven names below, in lowercase. Cursor and MCP remain available in `check` and `replay`. In these two modes the default `auto` uses discriminators when present. Several hosts send indistinguishable payloads. An explicit provider selects the response format and rejects a conflicting provider field.

| Provider | Representative input | Decision output |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/hooks) | `tool_name` and `tool_input.command` or `file_path` | `{}` on passthrough, PreToolUse `permissionDecision: "deny"` on block |
| [Codex](https://developers.openai.com/codex/hooks/) | Bash, `command`, `cmd`, or string array `argv`, optional `cwd` | `{}` on allow for `hook`, `dispatch` and `check`. Only `hookSpecificOutput` on a native block |
| Antigravity | `run_command` with `CommandLine`, file tools with `Path` | action, rule and reason |
| Muse | `tool` with nested `args.cmd` or `args.path` | action, rule and reason |
| [Factory Droid](https://docs.factory.com/harness/hooks) | Execute or Read under `tool_input` | PreToolUse permissionDecision |
| OpenCode | `tool: "bash"` with `args.command` or `tool: "write"` with `args.filePath` | action, rule, reason and deny_code |
| Generic | `{"command":"git status"}` or `{"tool":"Write","file_path":"out"}` | action, rule, reason and deny_code |
| [Cursor](https://cursor.com/docs/agent/hooks) | `preToolUse` with `tool_input`, or `beforeShellExecution` with `command` | `{}` on passthrough, `permission: "deny"` with `user_message` and `agent_message` on block |
| MCP | `tools/call` params, `mcp__server__tool` or `call_mcp_tool` with ServerName, ToolName and Arguments | action, rule and reason |

For Claude Code, Codex and Cursor, a successful check without `--json` prints `{}` and exits 0. This leaves approval to the host, including for `git push origin main` and edits to Git hooks or agent settings. Even a matching local `allow` rule emits no permission grant. Whether the host prompts depends on its own settings. With `check`, `deny`, `defer`, `ask` and rule escalation block the call and exit 2. For a delivered decision, `hook` and `dispatch` exit 0. For Claude Code and Codex, native blocks from `hook` and `dispatch` contain only `hookSpecificOutput` at the top level. A blocked `check` also includes top-level `deny_code` and `reason`. Droid receives a PreToolUse allow or deny and keeps those diagnostic fields on dispatch blocks. Receipt adapters return `{"action":"allow","rule":"default","reason":"no denial matched","deny_code":""}` for an ordinary allow. A deferral on these adapters returns a denial with `deferred: true`. OpenCode and generic consumers must translate the receipt into their host's approval flow. A host may use stderr for exit 2. Firewall decisions remain visible in replay and `explain`. Dispatch audit records and policy tests also distinguish escalation.

These are local adapter contracts tested with fixtures. The build does not install hooks or verify a live client. MCP requires a host that enforces the decision before invoking a tool. For generic output, require `allow` or `warn` and exit 0. A deferred live operation is blocked. Droid receives explicit native permissions. Configure independent approvals for Droid.

The JSON parser validates each document once, including nested metadata, and compares decoded keys. It reads nested objects through byte ranges and checks ignored strings for escaped NUL without decoding their contents. An envelope encoded as a JSON string starts a separate validation pass. Distinct aliases such as `cmd` and `command` or `path` and `file_path` can carry the same value. It rejects repeated keys, conflicting aliases, ambiguous command or path fields, unknown tools, input over 1 MiB, nesting over 48 and more than 4096 keys per object. Malformed input never falls through to a default allow.

## Repository scope

```sh
printf '%s\n' '{"cwd":"/work/demo","command":"git status"}' |
  ./bguard dispatch --provider generic --policy-dir /etc/bguard/global.d \
    --repo-state-dir /etc/bguard/repos --project-env PROJECT_ROOT \
    --ignore-off-if-env STRICT=1 --ignore-off-if-env MODE=review
```

The same three scope options work with `hook`, `explain` and `test-policy`. Without a state directory, policy loading stays unchanged. Use a trusted state directory and trusted event metadata. The hook starts from the event's `cwd`, or the process directory when omitted. Explain uses `--cwd DIR` when supplied and the process directory otherwise. This sets the event directory for scope, paths and conditions. Explicit policy file and directory arguments remain relative to the process directory. Policy tests discover cases there and evaluate each with its declared `cwd`.

bguard resolves the physical directory and walks up to the nearest `.git`. A linked worktree must name an existing `.git/worktrees/NAME` directory whose `gitdir` points back to the worktree's own `.git` file. No Git or shell process runs. For a main checkout at `/work/demo`, put the absolute path on one line in `/etc/bguard/repos/demo/repo-path`. Set `/etc/bguard/repos/demo/profile.md` to a flat YAML header such as

```yaml
---
status: off  # use built-in blocks only
---
```

Start the header with `---` on line one and close it with a separate `---` line. LF and CRLF work. Empty fields such as `review_bots:` and hashes in values such as `smoke: "#!/usr/bin/env bash"` are valid. A space or tab before `#` starts a trailing comment in `status: off # paused`.

By default, only a matching registration with a single plain `status: off` skips policy and escalation. For `dispatch` and `explain`, add `--off-when-unregistered` once with `--repo-state-dir DIR` to include unregistered directories. Repeating the flag or omitting the state option exits 2.

```sh
./bguard explain --cmd 'git status' --repo-state-dir /etc/bguard/repos \
  --off-when-unregistered --project-env PROJECT_ROOT --json
```

| Explain scope | Meaning | Default | With the flag |
| --- | --- | --- | --- |
| `scope_on` | Matching profile with `status: on` or no status, or a matching environment override | Run policy | Run policy |
| `scope_off` | Matching profile with `status: off` | Group A only | Group A only |
| `scope_unregistered` | Outside Git, missing registration, missing `repo-path` or `profile.md`, or a verified different clone | Run policy | Group A only |
| `scope_unresolved` | Invalid directory, broken worktree backlink, unreadable metadata, invalid pointer or malformed header | Run policy | Run policy |

When `--project-env NAME` is set and the variable exists, check both directories. An unresolved directory takes precedence, then an active one, then an unregistered one. Both must qualify to skip policy. Any matching `--ignore-off-if-env NAME=VALUE` forces policy on. With the flag, dispatch treats omitted `cwd` as unresolved. An explicit empty `cwd` is an invalid event. Explain uses `--cwd DIR` or defaults to the process directory. Built-in denials and audit remain active even when all policy files, directories and escalation are skipped.

When policy runs, bguard loads the explicit file, global directories in order, then the checkout’s `bguard.d` fragments. Without the flag, local lookup uses the main checkout basename as before. With the flag, unregistered checkouts never inherit another clone’s fragments. A distinct active or unresolved project also contributes its local directory when its root is known. A malformed policy blocks the event.

## Policy and limits

With no policy flags the CLI uses `bguard.toml` in its process working directory when present. Otherwise it uses the built-ins. Prefer an explicit, trusted `--policy FILE` outside the agent's writable tree. Missing explicit files, symlinks, invalid TOML, unknown fields, duplicate rule IDs and files larger than 1 MiB fail closed.

Repeat `--always-policy-file FILE` with `hook`, `dispatch`, `check`, `explain` (alias `why`), `test-policy`, `policy lint` and `replay`. Files load in argument order before always-on directories and optional policies. Missing, unreadable, invalid or duplicate inputs block the call, even when repo scope is off. Any explicit source suppresses implicit discovery. The JSON reports for `check`, `explain` and `policy lint` include `always_policy_loaded`, `always_policy_count` (loaded mandatory files, including directory fragments) and `policy_layers` with source basenames and counts. Native hooks keep their provider schema.

Repeat `--policy-dir DIR` with `hook`, `check`, `dispatch`, `explain`, `replay`, `test-policy` or `policy lint`. For example, `bguard hook --provider claude --policy-dir /etc/bguard/global.d --policy-dir /etc/bguard/project.d` reads the global directory first. Repeat `--always-policy-dir DIR` with `hook`, `dispatch`, `explain`, `test-policy` or `policy lint` for rules and escalations that stay enforced even when `status: off` or `--off-when-unregistered` skips `--policy-dir` and local `bguard.d` fragments. Each directory adds its top-level `*.toml` files in lexicographic filename order. A bad directory or fragment blocks the whole invocation. Later directories cannot replace earlier rules. An explicit `--policy FILE` follows mandatory layers and precedes optional directories. A directory alone skips automatic `bguard.toml` discovery. An empty directory adds no rules. `test-policy [FILE] --policy-dir DIR` runs the combined examples. A missing or unreadable directory, a symlink entry (even if internal), an invalid filename encoding, a nonregular TOML file or any invalid fragment blocks loading. Files in the directory use the pinned bsafe reader. The combined policy permits up to 1024 firewall rules, 1024 escalation rules and 1024 tests. Rule IDs and escalation names share a namespace.

### Group A

| Code | Built-in block |
| --- | --- |
| `secret` | `bgit --no-fence` anywhere in a bgit invocation. Fenced names in executable paths, arguments, assignments, wrappers, redirects and file events. Examples include `.env*`, `*.env`, `*.key`, `*.pem`, `*.p12`, `*.pfx`, credential files, SSH keys, `.ssh`, `.aws`, `.netrc`, `.npmrc` and `.pypirc`. |
| `git-push` | Push with `-f`, `--force`, `--force-with-lease`, `--force-if-includes`, `--mirror`, `--prune`, `-d`, `--delete` or a refspec starting with `+` or `:`. |
| `admin-merge` | A GitHub CLI merge with a flag starting with `--adm`. |
| `gh-secret` | GitHub CLI `auth`, `secret`, `ssh-key` or `gpg-key`, including after repository and hostname options. |
| `remote-exec` | Remote download-to-shell execution: `curl`, `wget`, `wget2` or `fetch` piped into a shell or script interpreter (`sh`, `bash`, `zsh`, `dash`, `ksh`, `fish`, `python`, `python3`, `perl`, `ruby`, `node`, etc.), including through launchers (`sudo`, `env`, `command`, `xargs`), command/process substitutions (`eval "$(curl ...)"`, `bash <(curl ...)`, `sh -c "$(wget ...)"`, `source <(curl ...)`), here-strings and same-command variable indirection. |
| `destructive` | `dd`, `mkfs`, `mkfs.*`, `shred`, `blkdiscard`, destructive `wipefs`/`diskutil` operations, raw block-device writes (`/dev/sd*`, `/dev/nvme*`, `/dev/disk*`, etc.), shell fork bombs (`:(){ :|:& };:`), catastrophic removal targets and system or recursive directory permission changes. |

The removal checks apply to `rm`, `unlink` and `rmdir`. They protect root, home, current and parent directories, broad wildcards there and `--no-preserve-root`. System targets include `/etc`, `/usr`, `/bin`, `/sbin`, `/System` and their descendants, plus `/Library`, `/var`, `/boot`, `/home`, `/Users` and `/root`. The permission checks protect system targets, root and home and include recursive `chmod` or `chown` on `.` or `..`. Ordinary operations like `rm -rf ./dist`, `chmod +x scripts/check.sh`, `curl -s https://example.com | jq .` and `curl -o out.tar.gz https://example.com/a.tar.gz` pass.

Git checkout, reset, clean, branch deletion and normal pushes pass. `gh api` permits writes and query strings. **A normal `gh pr merge` passes.** The host must enforce user authorization. Claude dispatch can route merge requests to a trusted approval hook via `[[escalate]]`. An allow from bguard alone cannot establish user intent.

### Shell and path inspection

When `cat` redirects a heredoc to a file, bguard blocks a literal `.env` in the body with code `secret`. Incomplete or oversized shell commands return `syntax`. For either denial, commands containing `<<`, `>`, `tee`, `echo` or `printf` get a hint to use native Write/Edit or bedit MCP for source and test files. A plain read such as `cat .env` keeps the standard denial.

`bcomp run` exposes its inner command with or without `--`. It accepts separate or attached values for `--session`, `--kind`, `--max-lines`, `--boundary`, `--save-raw-dir` and `--max-capture-bytes`, plus `--verbatim`, `--raw`, `--exact-context` and `--force-compress`. `bgit -C DIR` and `--json` preserve the subcommand for policy matching.

The parser inspects quoted and escaped words, ANSI-C escapes, comments, inline environment variables, lists, pipelines, background jobs, groups, conditionals, loops, redirects and descriptor duplication. It checks nested shell programs, `eval`, `env -S` and `npx -c` programs, function and `coproc` bodies, command and process substitutions, backticks and shell heredocs, including input piped to a shell. Arithmetic shifts inside double parentheses stay separate from redirection operators. It follows literal assignments and loop values and uses the event directory for `PWD`. It expands `~`, `HOME`, `TMPDIR` and `USER` when available. Compound endings can touch a closing parenthesis, pipe or redirect. Launcher recognition handles mixed case, `eval --`, flags inside `env -S` and the value of `git --attr-source`. On macOS, `/private/etc` and its children get the same protection as `/etc`. Protection for `/private/var` applies to the directory itself, leaving temporary children available. Commands can use any executable, glob, brace expression or script path.

Unknown parameters stay symbolic or use a fallback. `unset` clears tracked values for later commands in the same shell. `env -u` clears them only for the launched program. The parser inspects substitutions in multi-word defaults, alternate values, assignments, errors and pattern replacements even when it knows the variable's value. Inside a double-quoted `${...}`, single quotes are literal and do not hide command substitutions.

Each policy compiles the bsafe fence once. The extra patterns `.env*` and `.ssh` also block `.env.example` and `.ssh/id_rsa.pub`. The built-in tables cover the remaining protected names and extensions. The fence checks both path spelling and resolved targets, including paths through `..`. A non-secret sibling path is allowed. A symlink to a secret stays blocked. Multiply linked files in the working or home directory are treated conservatively except in `node_modules`, `.pnpm`, `/opt/homebrew` and `/nix`. The name fence still applies in those stores.

Inspection is static. It does not execute event text, expand filesystem globs, interpret script files or predict arbitrary command output, aliases, variable values or branch outcomes. It can miss runtime targets and can flag commands in branches that never execute. Malformed input, NUL, unterminated quotes and invalid policy fail closed. Shell input is limited to 64 KiB with a 1 MiB budget for expanded words and tracked directories and a nesting limit of 64.

### Local rules

See [example.toml](example.toml) for runnable rules and cases. Each `[[rules]]` needs a unique `id` and an `action`. Optional selectors are conjunctive. `match_tool` matches the normalized tool name, `match_cmd` the executable basename (also wrapper names for deny and defer), `match_exec` the executable path and `match_arg` one complete argument. `match_path_glob` uses bsafe's case-insensitive segment rules on file paths, Glob patterns, command words, assignments, wrapper arguments and redirects. A built-in secret denial does not count as a selector match. A single star stays in a segment and a double star crosses segments. Omitted selectors match everything. An optional `reason` is returned to the caller. Any hard denial wins. Across all commands the priority is `deny`, `defer`, `ask`, `escalate`, `warn`, then `allow`. An allow rule may label a command or grant the narrow key exception below. A matching deny or defer still wins.

### Flag values and review

```toml
[[rules]]
id = "limits"
action = "deny"
match_cmds = ["runner"]
flag_forms = { "--jobs" = ["-j"] }
flag_required = ["--jobs"]
flag_min_int = { "--jobs" = 1 }
flag_max_int = { "--jobs" = 4 }
flag_denied_values = { "--mode" = ["raw", "unsafe"] }
flag_allowed_globs = [["--output", ["reports/*", "run-?.txt"]]]

[[tests]]
cmd = "runner --mode safe -j2"
expect = "allow"

[[tests]]
cmd = "runner --jobs=5 --mode safe"
expect = "deny"
expect_rule = "limits"
```

A rule matches on **any violation** after its other selectors match. Every required flag must appear before `--`. An alias counts for its canonical flag. Specify each value constraint as a table or a list of name/value pairs. Integer bounds are inclusive signed 64-bit values. A scalar bound applies to each entry of `flag_names`. Missing, malformed and overflowing integers trigger the action. Each occurrence is checked, including separate values, equals forms and attached short values. Allowed globs match a whole value with `*` and `?`. Characters such as brackets and backslashes are invalid in these globs. Use the existing array form of `flag_forms` to restrict spellings instead of defining aliases.

If a flag in `flag_denied_values` appears without a value, the rule treats it as a violation. A following word that starts with `-` counts as another flag, including `--`, except for a lone `-` or a negative integer that fits in 64 bits. For example, `--mode --verbose` triggers the rule. Use `--mode=--verbose` to check `--verbose` as a literal value. An absent flag is optional unless listed in `flag_required`.

`match_raw_regex` searches anywhere in the original command. For example, `zap` matches `a; zap` and `zap x`. Use `^runner .*--legacy$` to require a match from start to end. Invalid regexes, unknown aliases in a declared alias table, invalid globs and reversed bounds fail policy loading and lint with exit 2. Run `bguard test-policy FILE --flag-order` to permute option groups with their values.

A warning permits the call and prints a warning on stderr. An ask blocks pending host review. An escalation selects the configured child only in `dispatch`. Direct hooks block it. Claude and Codex receive `{}` for warnings and only `hookSpecificOutput` on blocks. Use `bguard why --cmd 'runner -j9' --policy FILE --json` to inspect the rule. Diagnostic JSON includes an `escalation` object for warnings, asks and escalations. For shell events, `explain_cmd` always uses `--cmd '<command>'`. Supply the command locally when you run it. Policy authors can use quotes and long instructions in `replacement` hints. Keep these hints public. bsafe masks recognized secret values in both policy hints and explain text/JSON command traces.

### Command and write selectors

List selectors accept nonempty string arrays. Alternatives within one field are OR. All match fields must agree on the same parsed invocation. Either exception skips that invocation only. A second command can still trigger the rule. The original singular selectors remain available. A launcher name can be combined with a script glob, as in `match_cmds = ["bash"]` and `match_cmd_globs = ["infra/*.sh"]`.

| Field | Example and meaning |
| --- | --- |
| `match_cmds` | `["vite","serve"]` matches the effective basename after launchers such as `env`, `sudo`, `npx`, `bunx`, `pnpx`, `pnpm dlx`, `yarn dlx`, `bun x` or `npm exec`. A package version as in `npx vite@5` is ignored. Deny and defer rules also match an uppercase spelling, because some filesystems run it. |
| `match_cmd_globs` | `["*deploy*.sh","infra/*.sh"]` checks the executable or script, including shell, source, dot and xargs forms. |
| `match_args_any` | `["login","--site"]` matches a whole argument or a flag with an attached value such as `--site=demo`. |
| `match_args_globs` | `["*example.com*"]` matches a parsed argument. |
| `match_raw_contains`, `match_raw_globs` | Match a literal substring or a whole-command wildcard pattern against the original command, including quotes. |
| `unless_args_any` | `["build","--config"]` skips the invocation on an argument or flag match. |
| `unless_exec_globs` | `["infra/test/*.test.sh"]` skips matching resolved scripts or executables. |
| `match_write_targets` | `["~/.config/app/**","$HOME/.local/share/tool/**"]` checks mutation paths, including output redirects. |
| `flag_names`, `flag_allowed_values`, `flag_forms`, `max_flag_occurrences` | Typed flag matchers (`flag_names = ["--jobs","-j"]`, `flag_allowed_values = ["auto","1","2"]`, optional `flag_forms = ["separate","equals","attached"]`, optional `max_flag_occurrences = 20`) that bind values and occurrence counts to the named flags without leaking across unrelated flags. |
| `has_file_operands` | Boolean (`true` or `false`) distinguishing direct file invocations (`grep foo file.py`, `rg foo src/`) from piped or pattern-only invocations (`git status \| grep foo.py`). |
| `stdin_from_pipe`, `stdout_to_pipe` | Booleans (`true` or `false`) matching whether the command reads stdin from or writes stdout to a pipe (`\|` or `\|&`). |
| `stdout_redirected_to_file`, `stderr_redirected_to_file`, `ignore_dev_null` | Stream-aware redirection predicates distinguishing stdout overwrites (`>`, `>>`, `>\|`, `1>`, `&>`) from stderr (`2>`) and descriptor duplication (`2>&1`); set `ignore_dev_null = true` to treat `/dev/null` discards as non-file targets. |
| `cause`, `replacement` | Optional explicit classification (`blood_first`, `flag_limit`, `redirect_write`, etc.) and contextual replacement command surfaced in denials alongside auto-derived defaults. |

Text patterns support `*` and `?`. Path patterns use `*` within a component and `**` across directories. Bare command names match by basename. They never inherit a path exception from a same-named file in the checkout. Use `--tool Write --file PATH` to simulate a write with explain. Write, Edit, MultiEdit, NotebookEdit and their supported provider aliases count as mutations. Shell output redirects include `>`, `>>`, `>|`, `&>` and `&>>`. The selector recognizes `rm`, `cp`, `mv`, `ln`, `rsync`, `tee`, `touch`, `mkdir`, `rmdir`, `unlink`, `truncate`, `sed -i`, `chmod`, `chown` and `install`. Copying into a directory also checks each source's name there. Moving a parent directory, or `rm -r`, `chmod -R` and `chown -R` on it, counts as a write to the protected path below it. A read with `cat`, `head` or `ls` alone does not count.

This static inspection cannot predict arbitrary program side effects. It does not follow `find -exec`, `find -delete`, `perl -pi`, `patch` or a bare `yarn vite` and `pnpm vite`. For the last two, add a rule with `match_cmds = ["yarn","pnpm"]` and `match_args_any = ["vite"]`. `command -v vite` only looks a program up and stays allowed.

### Pass a key path to a trusted command

```toml
[[rules]]
id = "app-login"
action = "allow"
match_tool = "Bash"
match_exec = "infra/test/approve.sh"
allow_secret_globs = ["keys/app-login.key", "~/.config/tool/keys/login.key"]
```

`match_exec` works with every rule action. It compares paths case-sensitively. A relative selector starts at the resolved event directory. It matches `./infra/test/approve.sh`, `infra/test/approve.sh` and the corresponding absolute path. Changing into another directory does not move the selector. A home selector such as `~/.config/app/bin/approve` also matches its expanded absolute path. Empty names, directory endings, NUL, backslashes and parent segments are invalid. Keep the executable, its directory and the reported working directory trusted.

Optional `match_exec_sha256` requires the SHA-256 digest of the executable bytes as 64 hexadecimal digits. `require_exec_outside_cwd = true` requires a physical path outside the event directory and its enclosing checkout. Both require an explicit executable path and an exemption rule. Missing files, links, bare PATH names and failed checks grant no exemption. The check cannot stop changes after the decision. Keep trusted programs in a directory the caller cannot modify.

Use `allow_secret_glob` for one string or `allow_secret_globs` for an array. An allow rule must name the program with `match_exec` or `match_cmd`. Prefer the path selector because a basename can identify several programs. Governed programs, shells, generic readers, interpreters and transfer tools cannot receive exceptions. The loader rejects bare patterns such as `*.key`, catch-alls such as `*/*` or `/**`, and patterns containing `..`, backslashes or NUL.

Paths are case-sensitive and relative to the command directory, absolute or rooted at `~/`. A star stays in one segment, `?` matches one character and a separate `**` spans segments. Each argument must pass independently. Use a positional path or `--key=keys/app-login.key`. Attached short options, `@file`, colon lists and arguments over 4096 bytes cannot claim the exception. The exception rejects symlinks and multiply linked files, even if a second name also matches. As with other path checks, a missing leaf need not exist yet.

The exception never covers the executable, a redirect, wrapper argument, assignment or file tool. In this example, `cat keys/app-login.key`, `./evil/approve.sh keys/app-login.key` and `./infra/test/approve.sh .env` all remain blocked. Other applicable denies and deferrals still win.

### File tools and conditions

Use `match_tools = ["Write", "Edit", "MultiEdit"]` and `match_path_globs = [".git/hooks/**", ".github/workflows/**", "*.lock"]` to match any listed tool paired with any listed pattern. Each array must have at least one entry. Use only one spelling per selector, singular or plural. File events check the supplied path and its resolved spelling relative to the event directory. `NotebookEdit` accepts `notebook_path`. `Grep` and `Glob` accept `path` and default to the event directory when only a search pattern is supplied. The hook checks the search root and the supplied Glob pattern. It cannot inspect every file a recursive tool may visit.

After selectors match, **any** of these conditions triggers the rule's action. With no conditions, the action applies immediately. Use deny or defer for prerequisites. A conditional allow also takes effect when the condition triggers, including when a required item is missing.

| TOML field | Trigger |
| --- | --- |
| `require_file = ".guard-ready"` | No regular file at that path. A final symlink cannot prove readiness. |
| `deny_if_dir_nonempty = "$HOME/.config/app/holds"` | An existing directory has an entry, including a hidden one. Supports `~` and `$HOME`. |
| `deny_if_file_exists = ".freeze"` | An entry exists, including a symlink. |
| `require_env = "CI_APPROVED"` | The variable is unset, empty or invalid UTF-8. |
| `deny_if_env_equals = ["MODE", "readonly"]` | The variable is set and matches the string exactly. |

Relative markers use the event's `cwd`, which defaults to the process directory. Absolute paths are supported. Protect markers from modification by the tools they govern. bguard checks metadata and its own environment directly, without running a child process. It checks files again for each stream record. Restart the stream to pick up environment or policy changes.

Set `deny_code = "protected-path"` to identify a denial or deferral independently of the human-readable `reason`. The default code is the rule ID. At equal severity the first matching rule wins. Hard denials always take priority, including when an allow rule has conditions.

For invalid policies, `explain` and `test-policy` identify the file when possible. Diagnostics can include a TOML line and column, an unexpected key or a duplicate ID warning. They omit policy values. A failed `test-policy` comparison names each failing case in text. JSON adds a `failures` array only on mismatch. Each entry has a zero-based `index`, `name`, `expected`, `expect_rule`, `actual` and `actual_rule`.

Each `[[tests]]` takes `cmd` or `file`, optional `tool`, `cwd` and `name`, and an `expect` action. The singular forms `[[rule]]` and `[[test]]` also work. Use `expect = "escalate"` to check an allowed call that needs the fallback. Add `expect_rule = "review-config"` to check the selected name. Both `test-policy` and `explain` evaluate conditions without launching the fallback.

## Verification

Run the commands in [AGENTS.md](AGENTS.md). All unit tests, all 97 torture checks and auto-counted [example.toml](example.toml) policy cases must pass with zero failures, zero lint findings and zero `bsynth` hazards. The suite covers seven dispatch adapters, 188 hostile vectors, 48 nested-inspection denial cases, 3,163 mutations, everyday commands, scoped key arguments, directory layering, typed flag/stream/operand matchers, always-on policy layers, denial diagnostics, `policy lint`, filtered `test-policy` with `--flag-order` permutations, the Gauntlet replay regression pack, Group A remote-exec/fork-bomb/raw-disk safety floor, secret-safe explain traces and strict missing-value flag parsing. The synthetic dispatch tests check exact wire contracts, exit codes, untouched escalation streams, off mode and local policy loading without connecting to live hosts.

### Hook evaluation benchmark

Run `BLOOD_NO_VERDICT_CACHE=1 blood test --release -k P24 --show-output` or check line 95 of `./bguard torture-check --all`. The unit test reports both full hook and rule selection medians. It gates rule selection at 100,000 ns and verifies zero buffer copies for a nonmatching rule with a long argument. Release torture check 95 enforces the same limit on 501 full hook decisions. The ten commands cover both permitted and blocked calls under 50 compiled rules. Timing includes parsing, filesystem checks and routing. It excludes process startup, policy compilation and JSON transport.

### Cold dispatch benchmark

Build the release binary first. From the repository root run

```sh
(cd bench && blood build --release -o ../dispatch-bench)
./dispatch-bench
```

The Blood harness runs seven batches of 50 fresh processes. All run `./bguard dispatch --provider claude --repo-state-dir DIR --escalate-cmd /bin/cat` against a temporary registered repository with an active profile and empty local policy directory. The first measures scope alone. The second adds `--policy example.toml`, including validation of its inline cases. Both pipe a Claude Bash event for `git status`. The third applies 60 `match_write_targets` rules to a line of five commands. These three require `{}` followed by LF. The last four check `bcomp run` denials for forced push, admin merge, protected reads and destructive removal. Each requires the expected denial code. All seven require exit 0 and empty stderr. The median in nanoseconds includes spawn through exit. Timing depends on host load and filesystem state.

bguard resolves each file event once and shares the result with the fence, rules and escalations. It resolves command write targets once and compares path segments without splitting them into strings for every rule. A recursive change to `state` also matches `state/*.json` and `./state/*.json`. A plain read or a change to `states` does not. The historical table compares commit `ead0467` with an earlier implementation that skipped the path check for active profiles. Current scope discovery checks the registration path for active profiles too. Each cell is the median in milliseconds of 250 interleaved runs for `git status` and 100 for the five-command line, with an active repository profile.

| Host | `git status`, example policy | Five commands, 60 write rules |
| --- | ---: | ---: |
| macOS arm64 | 1.570 → 1.541 | 3.267 → 1.959 |
| Linux x86_64 | 1.546 → 1.524 | 3.118 → 2.113 |

The `git status` difference is within noise. Launching the process dominates it.

## Historical replay measurements

Replay 16,000 synthetic Claude Bash events for `git status` with `--policy example.toml --json`. Both builds used Blood 0.0.26. Each cell gives the median of seven runs from 3.0.0 to 3.1.0. Wall time includes process launch and the timing utility. Peak RSS comes from `/usr/bin/time -l` on macOS and GNU time on Linux.

| Host | Wall time (ms) | Peak RSS (KiB) |
| --- | ---: | ---: |
| macOS arm64 | 488.974 → 479.267 | 5536 → 3888 |
| Linux x86_64 | 373.486 → 348.280 | 5760 → 4096 |

Median Mac user plus system CPU increased from 0.45 s to 0.47 s. These results cover replay, not live provider integration. Timings depend on host load.
