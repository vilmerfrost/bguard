# bguard maintenance v3.5.0

For `explain` text, label the first line of an allow with `no policy loaded` only when `policy_loaded` and `scope_off` are both false. Show both policy flags in JSON. Keep text traces compact and show a distinct denial code. Use `explain --cwd DIR` for scope and event paths. Keep `--cwd` fenced. Only streams and batches pin the image at startup. Single events check identity for candidate inspection commands.

Only a direct literal `explain` call to the running image may skip the outer argument fence for `--cmd` and `--file` values. Keep both space and equals forms in `options()`. Verify the first PATH candidate or the explicit path by file ID. Keep all other `bguard` operands fenced even under `allow_secret_globs`. Preserve metadata checks on the simulated file and apply policy before masking the trace. `check` takes stdin only. Keep the paired cases in `src/inspection_cases.blood`.

Build with Blood 0.0.28. Check `bguard --version`, `bguard explain --help` and `bguard explain --cmd 'git status' --json` when changing the CLI. Keep usage hints on stderr and machine output on stdout.

Compile the bsafe fence once per policy. Keep both `.env*` and `.ssh` in the extra globs. Block public SSH keys and env examples. Tests 80–82 verify these denials, all six allow/deny/escalate transitions and the direct Codex hook.

Use `diff-policy OLD NEW --log EVENTS.jsonl [--json]` with raw provider events. Keep physical line numbers and show only routed decision changes. Count invalid input separately and exit 2 on invalid or empty input. Preserve `defer` and never launch children. Keep `test FILE` as a test-policy alias.

For Claude and Codex `hook`, `dispatch` and plain `check`, emit `{}` and exit 0 on allow. For native blocks in `hook` and `dispatch`, emit only `hookSpecificOutput`. Extra fields can invalidate a denial. Keep top-level `deny_code` and `reason` on blocked `check` calls. Preserve escalation child output verbatim.

Keep literal `.env` references in redirected `cat` heredocs fenced without copying the body into traces. Append the Write/Edit or bedit MCP hint once to `secret` and `syntax` denials for shell writes or inline text. Keep plain read reasons unchanged.

For `hook --provider codex`, route after the firewall. Deny a selected escalation with a host review reason and record the escalation in audit. Never emit an unsupported ask decision. Keep native delivery at exit 0 and use the fixed hook-codex telemetry label.

Replay borrows records from the validated log. Index nested envelopes in one validation pass. Check ignored strings for escaped NUL and validate encoded JSON separately. Share the event fence and physical file path across checks. Check both written and resolved paths for rules and escalation. Include the fixed directory itself for recursive writes. Keep policy diagnostics value-free. Include named failures only on test-policy mismatches. The hard denylist, policy precedence and host approval rules still apply.

`bguard --help dispatch` and `bguard dispatch --help` both show usage. `explain` reports the scope in text and JSON (`scope`). JSON keeps `policy_loaded` for loaded policy and `scope_off` for a decision to skip it. A rule without a reason gets a default explanation. Denials point to the blocked operation or argument position and suggest a next step without copying protected values into the reason. Usage denials name the unknown, repeated, missing or invalid flag, and never repeat a value. Invalid dispatch arguments emit a native denial and exit 2. Valid dispatch calls retain the native decision and escalation contracts. You can repeat `--always-policy-file`, `--always-policy-dir`, `--policy-dir`, `--ignore-off-if-env` and `--escalate-arg`.

Rule #1 is to run `blood guide` before editing Blood code. Read `blood guide std`, `blood guide packages`, `blood guide ffi` and `blood guide list`. Inspect the symbols with `blood show` and `blood map --hotspots`.

Use Blood 0.0.28. Keep the implementation and tests 0% Python. Never execute event text. Keep functions at 450 lines or less. Use `provide { std.sys.Host }` only in main.blood or test blocks. Only use hang watchdogs of at least 5000 ms. Check the release p50 budget independently of hang watchdogs.

Keep the bsafe and btelemetry 0.4.0 pins in sync with README.md and package.lock. Emit `btelemetry.Outcome.Refused` on policy and firewall denials. Do not edit the dependency checkout. Do not put personal paths or private names in source, docs or fixtures. Keep this repository local. Update the relevant documentation with each change.

Mode-specific `--help` is required on every subcommand (`hook`, `dispatch`, `explain`, `check`, `test-policy`, `policy lint`, `replay`, `diff-policy`, `torture-check`). Keep `usage_reason()` aligned with `options()` and `known_flags()` — including `policy lint` (`missing policy subcommand`, `missing flag --policy, --policy-dir, --always-policy-file, or --always-policy-dir`), `explain --exit-code`, `test-policy --filter`/`--rule`/`--only-failures`/`--flag-order`, and `--always-policy-dir` — while never echoing flag values.

Every denial across human stderr (`check`), JSON (`explain --json`, `check --json`), hook output (`permissionDecisionReason` inside `hookSpecificOutput` on Claude/Codex, top-level JSON fields on diagnostic providers), and audit logs (`--audit`, `--audit-log`) carries `rule_id`, `policy_file`, `policy_line`, `scope`/`rule_scope` (`always`, `global`, `project`, `hard_denylist`), classified `cause`, contextual `replacement` and matching `explain_cmd` without leaking fenced secret values or raw audit arguments. Keep `--always-policy-dir` enforced independently of scoped `--policy-dir` and report `always_policy_loaded` and `policy_layers` (including `empty` and `skipped` layers) in `explain --json`. Disclose missing policy files/directories explicitly.

Keep the CLI exit contracts separate. `check` exits 2 on a block. `hook --provider claude` exits 0 after writing a native deny decision. Native Claude, Codex and Cursor allows must remain `{}`. Load mandatory files first in argument order, then mandatory directories, the explicit optional policy and optional directories. Append each repeatable `--policy-dir` in CLI order and sort fragments within it. Share ID checks and limits across all files. Reject malformed files, duplicate IDs and links. Keep marker and environment predicates free of subprocesses. Preserve the bsafe fence and hard command blocks before policy allows. Keep denial codes in diagnostic and audit JSON.

Use `hook` and `dispatch` with an explicit provider from `claude`, `codex`, `antigravity`, `muse`, `droid`, `opencode` and `generic`. Preserve the existing Cursor and MCP adapters for check and replay. See README for the wire contracts. Only a selected escalation may use the process service.

For `dispatch --provider claude`, read up to 1 MiB before loading policy. Run the firewall first. Emit a native deny on a block or error and `{}` on an unmatched allow. Neither may start a child. A selected escalation rule or the first matching `[[escalate]]` on a permitted call can start the configured command. Use direct argv, forward the original stdin and both output streams unchanged, and preserve the exit code. Keep `explain --tool` and `test-policy` on the same routing logic without launching a hook.

Preserve the Zero-Friction Hard-Denylist on all providers, hosts and repositories. Allow valid events by default. Keep the bsafe secret fence, forced or deleting Git push checks, GitHub credential and admin-merge checks, remote download-to-shell (`remote-exec`) checks and catastrophic filesystem/fork-bomb/raw-block-device checks in front of policy. Rule priority is deny, defer, ask, escalate, warn, allow. A regular gh pr merge passes here. Host approval or dispatch escalation controls user authorization.

Run `bguard explain --cmd 'git status' --repo-state-dir /etc/bguard/repos --off-when-unregistered --project-env PROJECT_ROOT --ignore-off-if-env STRICT=1 --json` to check scope. Only dispatch and explain accept the opt-in flag, once, with a state directory. Default to policy unless every applicable directory is registered off. With the flag, scratch directories, absent registrations and other verified clones also qualify. Check physical paths, worktree backlinks and closed profiles without subprocesses. Active or unresolved directories and matching overrides keep policy active. Preserve project rules and isolate unrelated clones. Never skip Group A or audit. Keep the four labels `scope_on`, `scope_off`, `scope_unregistered` and `scope_unresolved` in sync with README.md.

Exercise `match_cmds = ["vite"]` with `unless_args_any = ["build", "--config"]` on the same invocation. Keep raw text separate from parsed arguments and resolved scripts. Check `match_write_targets = ["state/**"]` with both `tee state/file` and `cat state/file`. Never classify an input redirect as a write. Resolve write targets once per command in src/writes.blood, never once per rule. Keep the option grammar of launchers in src/launchers.blood. An option value mistaken for the program hides it from Group A too, so add each new launcher or option to `launcher_cases` in src/audit_cases.blood.

Extract nested commands, wrappers, shell heredocs, redirects and literal assignments without running event text. Inspect each loop iteration and the original and resolved paths, including parent paths. Unknown variables remain symbolic. Keep arbitrary programs, everyday Git and GitHub API calls, normal removal and permission changes available. Add paired cases to src/dev_cases.blood or src/shell_cases.blood when changing these rules.

Keep `match_exec` anchored to the event directory or HOME. Only a matching, active allow rule for a trusted command can exempt a positional path or `--flag=path`. Reject symlinks and hardlinks in exempt paths. Never apply the exemption to the executable, wrapper arguments, assignments, file events or redirects. Keep the paired cases in `src/exempt_cases.blood`.

Treat empty profile fields and quoted hashes as data. Require a closed header starting on line one and one plain off status. Accept matching provider aliases and reject conflicting values or repeated keys. Inspect the inner command of `bcomp run`, preserve `bgit` subcommands after global flags and always reject `bgit --no-fence`.

Share resolved write targets across rules and escalation. Test `deny_if_dir_nonempty` with hidden entries. Require a real, explicit executable for `match_exec_sha256` or `require_exec_outside_cwd`. Never grant a secret exemption on a failed check.

Set `BGUARD_DISPATCHED=1` and the current `BGUARD_VERSION` in the child environment only. Keep `--audit` fail-closed. For `--audit-log`, append one private JSON line per deny, defer or direct Codex hook escalation without command arguments or file contents. A logging failure must preserve the decision.

Run the following commands directly from this checkout.

```sh
blood check
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
BLOOD_NO_VERDICT_CACHE=1 blood test --release
blood build --release -o ./bguard
./bguard --version
./bguard torture-check --all
./bguard test example.toml
./bguard test-policy --policy example.toml --flag-order --json
./bguard policy lint example.toml --json
blint check --repo . --pack blood --json
blint check --repo . --pack docs --json
bsynth scan --repo . --json
```

Require zero lint findings, 0 failed unit tests (auto-counted), 0 failed torture checks (all checks passing), 0 failed `example.toml` policy cases (auto-counted) and zero scan hazards. Preserve all 188 hostile vectors, 3,163 mutations and the original 60 everyday commands. Checks 37–42 cover key isolation and policy layering. Checks 43–44 cover everyday shell use and Group A denial codes. Check 45 verifies physical repo scope. Checks 46–52 run one release-binary dispatch matrix per provider, including wire output, routing and bypass. Checks 53–55 cover launcher options, write destinations and unproven repo scope. Checks 56–63 cover the profile, launcher and Git options, aliases, child environment, executable checks, write routing and audit log. Checks 64–66 verify Group A in unregistered directories, project and override precedence, and scope diagnostics. Checks 67–68 cover 48 hostile explain calls, identity, live CLI decisions and trace redaction. Checks 69–79 cover parameter operands, compound endings, canonical system directories, JSON spans, glob parity, recursive writes, physical escalation paths and CLI diagnostics. Checks 80–82 cover the compiled fence, `diff-policy`, and Codex hooks. Checks 83–89 cover typed flag/stream/operand matchers (`flag_names`, `flag_allowed_values`, `flag_forms`, `max_flag_occurrences`, `has_file_operands`, `stdin_from_pipe`, `stdout_to_pipe`, `stdout_redirected_to_file`, `stderr_redirected_to_file`, `ignore_dev_null`), `--always-policy-dir`, actionable denial diagnostics, `explain --exit-code` preflight, `btelemetry.Outcome.Refused`, `policy lint`, filtered `test-policy` with `--flag-order`, mode-specific `--help`, and the Gauntlet replay regression pack. Check 53 includes mixed-case launchers, `eval --`, `env -S` options and `git --attr-source`. Repeat the gates on macOS arm64 and Linux x86_64. Use synthetic data. Report fixture coverage separately from live provider integration.

Checks 90–95 cover v3.5.0. Compile the rule feature mask and binary index at load time. Preserve ordering, including compound commands and launchers. Borrow argv values. Run `blood test --release -k P24 --show-output` to measure the 50-rule median and check zero buffer copies. Keep the 100 µs limit on rule selection in the unit test and on full hook decisions in release torture check 95. Test `flag_denied_values`, `flag_allowed_globs`, `flag_min_int`, `flag_max_int`, `flag_required` and both `flag_forms` syntaxes with `--flag-order`. Reject bad regexes, globs, unknown aliases and reversed bounds. Keep `why` as an alias of `explain`.

Checks 96–97 cover the built-in remote-exec/fork-bomb/raw-block-device safety floor, secret-safe `explain` text/JSON traces (`bsafe.redact` scrubbing of URL credentials/query tokens, auth headers, secret assignments and secret flag values), and strict missing-value rejection when `--cmd`, `--file` or another value-taking flag is followed by a known `bguard` flag without `--` (exiting 2 with valid JSON error).

Load each `--always-policy-file` even with scope off. Keep `always_policy_loaded`, `always_policy_count` and `policy_layers` in check, explain and lint JSON. Keep structured escalation details out of native hook output. Warn permits the call. Ask blocks for host review. Only dispatch launches an escalation child. Search the original command with `match_raw_regex` and respect anchors. Always use `<command>` for shell events in `explain_cmd`. Preserve policy `replacement` text except for secret values masked by bsafe.
