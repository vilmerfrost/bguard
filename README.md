# bguard v2.2.2

A local PreToolUse command and intent firewall for macOS and Linux. The CLI, parsers, rules, fixtures and tests use Blood 0.0.26, with 0% Python. bguard never executes an event.

**A hook cannot provide an OS kernel sandbox.** A file or link can change after the check. A permitted tool can read other files through its configuration, plugins, aliases, a recursive directory walk or the code it runs. Pair the hook with macOS Seatbelt or Linux Bubblewrap, a trusted executable search path, restricted credentials and an independent approval step. Treat the hook process, its working directory, its policy, the host adapter and the reported event as trusted inputs to the enforcement boundary. Block on a missing response, malformed output, timeout or abnormal termination.

## Build

Install Blood 0.0.26. `package.lock` pins `bsafe` with only the `.Fs` capability and the compiler's `toml` package.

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

## Dispatch selected calls to a second hook

Use `dispatch` for Claude PreToolUse events when a second hook only needs to see some calls. Configure a trusted executable and policy outside the writable workspace.

```sh
printf '%s\n' '{"tool_name":"Bash","tool_input":{"command":"git status"}}' |
  ./bguard dispatch --provider claude --policy example.toml \
    --escalate-cmd /usr/local/bin/fallback-hook --escalate-arg --strict
./bguard explain --tool Edit --file config/settings.toml --policy example.toml --json
```

Dispatch reads at most 1,048,576 bytes, then loads policy and evaluates the normal firewall. An invalid event, policy error, audit failure, denial or deferral returns a Claude deny and exit 0. An allowed event with no matching escalation prints `{}` and exits 0. Both paths run entirely in Blood without starting a child.

Only the first matching `[[escalate]]` launches the fallback. Each `--escalate-arg` supplies one literal argument in order. The command runs directly with the inherited environment and the original stdin bytes. Its stdout, stderr and exit code pass through unchanged. The fallback must implement the host's decision contract. A match without a command returns a deny with `dispatch_no_escalate_cmd`. A launch failure returns a deny with `dispatch_escalate_failed`. Both exit 0. Use `--audit FILE.jsonl` for the local decision. An escalation records the selected rule before launch. A failed launch adds a denial.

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
| `match_path_globs` | A bsafe glob matches the file path as supplied or normalized relative to the event directory. |
| `match_commands` | A case-sensitive glob matches the raw command or one parsed command with its arguments joined by spaces. Tool and command globs support `*` and `?`. |
| `match_substrings` | A literal occurs in the command or file path. |
| `if_file_exists` | The path has an entry, including a symlink. |
| `if_dir_nonempty` | The directory contains at least one entry, including hidden files. |
| `if_env_set` | The variable exists and has a nonempty value. |
| `if_env_equals` | The two strings give an environment name and its exact expected value. Unset differs from empty. |

Both filesystem conditions expand `~/` using `HOME` and resolve relative names from the event's `cwd`. Missing markers do not match. Probe errors block dispatch. The existing `hook`, `check` and `replay` commands evaluate the firewall alone.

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
* `explain` accepts `--cmd`, `--file` or both. Add `--tool NAME` to select the tool. Text and JSON include `escalate` and `escalate_rule` alongside the firewall decision. Add `--json` for the command list with nesting depth, wrappers, assignments, redirections and operators. The trace can disclose arguments. Keep it local. Syntax errors return a deny with no partial parse.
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

For Claude Code and Cursor, a successful check prints `{}` and exits 0. This leaves approval to the host, including for `git push origin main` and edits to Git hooks or agent settings. Even a matching local `allow` rule emits no permission grant. Whether the host prompts depends on its own settings. With `check`, both `deny` and `defer` block the live call and exit 2. The direct Claude `hook` mode uses exit 0 for a delivered decision. A host may use stderr for exit 2. Firewall decisions remain visible in replay and `explain`. Dispatch audit records and policy tests also distinguish escalation.

These are local adapter contracts tested with fixtures. The build does not install hooks or verify a live client. MCP requires a host that enforces the decision before invoking a tool. For generic output, require an explicit `action` of `allow` and exit 0. A deferred live operation is blocked. The Codex and Droid adapters still emit explicit native permissions. Configure independent approvals for them.

The JSON parser checks the entire document, including nested metadata, and compares decoded keys. It rejects duplicates, ambiguous command or path fields, unknown tools, input over 1 MiB, nesting over 48 and more than 4096 keys per object. Malformed input never falls through to a default allow.

## Policy and limits

With neither policy flag the CLI uses `bguard.toml` in its process working directory when present. Otherwise it uses the built-ins. Prefer an explicit, trusted `--policy FILE` outside the agent's writable tree. Missing explicit files, symlinks, invalid TOML, unknown fields, duplicate rule IDs and files larger than 1 MiB fail closed.

Repeat `--policy-dir DIR` with `hook`, `check`, `dispatch`, `explain`, `replay` or `test-policy`. For example, `bguard hook --provider claude --policy-dir /etc/bguard/global.d --policy-dir /etc/bguard/project.d` reads the global directory first. Each directory adds its top-level `*.toml` files in lexicographic filename order. A bad directory or fragment blocks the whole invocation. Later directories cannot replace earlier rules. If you also pass `--policy FILE`, its rules and tests come first, regardless of flag order. A directory alone skips automatic `bguard.toml` discovery. An empty directory adds no rules. `test-policy [FILE] --policy-dir DIR` runs the combined examples. A missing or unreadable directory, a symlink entry (even if internal), an invalid filename encoding, a nonregular TOML file or any invalid fragment blocks loading. Files in the directory use the pinned bsafe reader. The combined policy permits up to 1024 firewall rules, 1024 escalation rules and 1024 tests. Rule IDs and escalation names share a namespace.

The shell parser handles quoted fragments, escapes, ANSI-C hex and octal, assignments, lists, pipelines, groups, file redirection, descriptor duplication and closing (`2>&1`, `<&0`, `2>&-`), simple heredocs and common wrappers. It recursively parses inline shell code and eval arguments. Shell text is limited to 64 KiB, nesting to 16 and expanded words to 1 MiB in total. Shell functions, general control flow, glob expansion, comments and multiple heredocs remain unsupported.

* Unquoted `~` and `~/` use the hook's absolute `HOME`. Other users' home directories are unsupported. Arguments and redirect targets can use `HOME`, `TMPDIR`, `PWD` and `USER` in simple or braced dollar syntax. Missing and empty values block the event. Keep the hook environment consistent with the shell. The parser models `$?` as `0`. It rejects variable-built executable names.
* A single top-level loop such as `for name in one two; do echo "$name"; done` accepts 1–64 literal words. The parser checks each iteration with the loop variable bound to one word. It rejects nested loops and directory changes inside loops.
* Only `echo` and `printf` may consume checked command substitutions or backticks. Every inner command participates in policy evaluation. Substituted redirect targets and `xargs` remain blocked.
* Explicit project paths such as `./scripts/check.sh`, `.venv/bin/pytest` and home tools such as `~/.local/bin/tool` can name local executables. Standard executable paths under `/bin`, `/usr/bin`, `/usr/local/bin` and `/opt/homebrew/bin` retain the normal command vocabulary. Basename restrictions apply through paths and wrappers. The shells `sh`, `bash`, `dash`, `zsh` and `ksh` can take a relative script file after supported options such as `-eu` or `-euo pipefail`. The firewall checks the script path and arguments. Only run trusted files because their contents are outside the check.
* `gh api repos/org/repo/pulls/392 --jq .state` uses the default GET method. Explicit GET and HEAD are accepted with a single simple endpoint. Supported options include pagination, jq filters and Accept or API-version headers. Request bodies, field flags, other methods, secret, key and merge endpoints, encoded paths and unknown flags are blocked.

The built-ins check arguments, assignments, files and redirects against `bsafe.fence`. Existing link components go through `bsafe.pinned.resolve_safe`. Relative names start in the event working directory. Literal `cd dir && ...` chains and Git's `-C dir` change the base for subsequent path checks. Ambiguous changes such as a piped `cd` are rejected. Regex arguments may contain backslashes. Long text such as a commit message can exceed the filesystem name limit. Both still pass through secret-name checks. File events and redirections retain strict path checks.

The defaults in [src/policy.blood](src/policy.blood) recognize common Blood, pytest, Make, Cargo, npm, pnpm, Yarn and Bun workflows, plus Git operations such as `switch`, `status`, `diff` and `log`. They recognize `gh pr` after supported global options such as `-R`, `--repo` and `--hostname`. A later argument named `pr` cannot authorize a different command. Treat project scripts, build files and tool configuration as executable code.

The built-ins block untrusted environment changes, parent traversal, unresolved links, unsupported syntax, removal and permission commands such as `rm` and `chmod`, forced or deleting pushes, unrecognized push flags and admin merges. They also block external program options including Git grep's `-O` and `--open-files-in-pager`, Sort's `--compress-program` and ripgrep's `--hostname-bin` and `--pre*`. Some harmless invocations will still be denied.

See [example.toml](example.toml) for runnable rules and cases. Each `[[rules]]` needs a unique `id` and an `action`. Optional selectors are conjunctive. `match_tool` matches the normalized tool name, `match_cmd` the executable basename, `match_exec` the executable path and `match_arg` one complete argument. `match_path_glob` uses bsafe's case-insensitive segment rules on file paths, command words and redirects. A built-in secret denial does not count as a selector match. A single star stays in a segment and a double star crosses segments. Omitted selectors match everything. An optional `reason` is returned to the caller. Any hard denial wins. Across all commands a custom deny outranks defer, which outranks allow. Unknown bare executables and unsupported subcommands are denied by default.

To extend the defaults, use a trusted `allow` rule with an exact `match_cmd`. Add `match_arg` to restrict the extension to the first argument of a new executable. For an unsupported Git, gh or package manager verb, `match_arg` is required and must match the verb in position. For `npm run docs`, use `match_cmd = "npm"` and `match_arg = "docs"`. An allow with no command selector cannot extend the defaults. Each command in a chain must pass separately. Arguments stay fenced unless a scoped exception below applies. Only authorize tools and scripts whose behavior you trust.

### Pass a key path to a trusted command

```toml
[[rules]]
id = "app-login"
action = "allow"
match_tool = "Bash"
match_exec = "infra/test/approve.sh"
allow_secret_globs = ["keys/app-login.key", "~/.config/tool/keys/login.key"]
```

`match_exec` works with allow, deny and defer. It compares paths case-sensitively. A relative selector starts at the resolved event directory. It matches `./infra/test/approve.sh`, `infra/test/approve.sh` and the corresponding absolute path. Changing into another directory does not move the selector. A home selector such as `~/.config/app/bin/approve` also matches its expanded absolute path. Empty names, directory endings, NUL, backslashes and parent segments are invalid. Keep the executable, its directory and the reported working directory trusted.

Use `allow_secret_glob` for one string or `allow_secret_globs` for an array. An allow rule must name the program with `match_exec` or `match_cmd`. Prefer the path selector because a basename can identify several programs. Governed programs, shells, generic readers, interpreters and transfer tools cannot receive exceptions. The loader rejects bare patterns such as `*.key`, catch-alls such as `*/*` or `/**`, and patterns containing `..`, backslashes or NUL.

Paths are case-sensitive and relative to the command directory, absolute or rooted at `~/`. A star stays in one segment, `?` matches one character and a separate `**` spans segments. Each argument must pass independently. Use a positional path or `--key=keys/app-login.key`. Attached short options, `@file`, colon lists and arguments over 4096 bytes cannot claim the exception. Both the supplied path and any symlink destination must match the same rule. Dangling links and multiply linked files are blocked. As with other path checks, a missing leaf need not exist yet.

The exception never covers the executable, a redirect, wrapper argument, assignment or file tool. In this example, `cat keys/app-login.key`, `./evil/approve.sh keys/app-login.key` and `./infra/test/approve.sh .env` all remain blocked. Other applicable denies and deferrals still win.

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

Each `[[tests]]` takes `cmd` or `file`, optional `tool`, `cwd` and `name`, and an `expect` action. The singular forms `[[rule]]` and `[[test]]` also work. Use `expect = "escalate"` to check an allowed call that needs the fallback. Add `expect_rule = "review-config"` to check the selected name. Both `test-policy` and `explain` evaluate conditions without launching the fallback.

## Verification

Run the commands in [AGENTS.md](AGENTS.md). The 60 unit tests and 42 torture checks cover the shell and policy rules, file and link checks, seven provider envelopes and dispatch. The original 28 checks include 188 hostile cases, over 1000 one-byte mutations and 60 everyday commands. Checks 29–36 exercise 13 reported commands and paired denial cases for paths, executable names, scripts, variables, loops, substitutions and API requests. Checks 37–42 exercise scoped key paths, independent denials, filesystem links, policy validation and directory layering in all six modes. Passing these finite tests cannot prove universal coverage.

### Example release measurements

For v2.2.2, 50 fresh `dispatch --provider claude --policy example.toml --escalate-cmd /bin/cat` processes measured **1.472 ms median on macOS arm64** and **0.769 ms on Linux x86_64**. A Blood harness timed each process from spawn through exit with a piped Claude Bash event for `git status`. Each run returned exactly `{}` followed by LF, exit 0 and empty stderr.

### Earlier hook and stream measurements

Each run sent a Claude Bash event for `git status` in the package checkout. The policy directory contained one matching rule with all four predicates. The cold column measures 101 separate `hook` processes, including startup and exit. The stream column measures 1001 sequential pipe round trips through `check --stream`. Both columns show medians. The last column shows average time per event for 10,000 pipelined records in batches of 100.

| Platform | Cold | Stream round trip | Pipelined |
| --- | ---: | ---: | ---: |
| macOS arm64 | 1.455 ms | 28.00 µs | 23.08 µs |
| Linux x86_64 | 0.852 ms | 24.56 µs | 18.28 µs |

Process scheduling, filesystem load, event shape and policy size affect latency. These are sample measurements. A direct Claude command hook starts a fresh process for each event.
