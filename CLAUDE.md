# bguard maintenance v3.1.0

Build with Blood 0.0.26. Check `bguard --version`, `bguard explain --help` and `bguard explain --cmd 'git status' --json` when changing the CLI. Keep usage hints on stderr and machine output on stdout.

Replay borrows records from the validated log. Nested objects can be checked without an extra copy. The hard denylist, policy precedence and host approval rules still apply.

`bguard --help dispatch` and `bguard dispatch --help` both show usage. `explain` reports whether a policy was loaded (`policy_loaded` in JSON). A rule without a reason gets a default explanation. Denials point to the blocked operation or argument position and suggest a next step without copying protected values into the reason. Usage denials name the unknown flag or the flag without a value, and never repeat a value. Invalid dispatch arguments emit a native denial and exit 2. Valid dispatch calls retain the native decision and escalation contracts. Only `--policy-dir` and `--escalate-arg` are repeatable.

Rule #1 is to run `blood guide` before editing Blood code. Read `blood guide std`, `blood guide packages`, `blood guide ffi` and `blood guide list`. Inspect the symbols with `blood show` and `blood map --hotspots`.

Use Blood 0.0.26. Keep the implementation and tests 0% Python. Never execute event text. Keep functions at 450 lines or less. Use `provide { std.sys.Host }` only in main.blood or test blocks. Only use hang watchdogs of at least 5000 ms. Measure speed separately from pass criteria.

Preserve the pinned bsafe revision and the local dependency setup in README.md. Do not edit the dependency checkout. Do not put personal paths or private names in source, docs or fixtures. Keep this repository local. Update the relevant documentation with each change.

Keep the CLI exit contracts separate. `check` exits 2 on a block. `hook --provider claude` exits 0 after writing a native deny decision. Claude and Cursor allows must remain `{}`. Load the explicit policy file first. Append each repeatable `--policy-dir` in CLI order and sort fragments within it. Share ID checks and limits across all files. Reject malformed files, duplicate IDs and links. Keep marker and environment predicates free of subprocesses. Preserve the bsafe fence and hard command blocks before policy allows. Keep denial codes in diagnostic and audit JSON.

For `dispatch --provider claude`, read up to 1 MiB before loading policy. Run the firewall first. Emit a native deny on a block or error and `{}` on an unmatched allow. Neither may start a child. Only the first matching `[[escalate]]` can start the configured command. Use direct argv, forward the original stdin and both output streams unchanged, and preserve the exit code. Keep `explain --tool` and `test-policy` on the same routing logic without launching a hook.

Preserve the Zero-Friction Hard-Denylist on all seven providers, hosts and repositories. Allow valid events by default. Keep the bsafe secret fence, forced or deleting Git push checks, GitHub credential and admin-merge checks and catastrophic filesystem checks in front of policy. Explicit denies outrank defers, then allows. A regular gh pr merge passes here. Host approval or dispatch escalation controls user authorization.

Extract nested commands, wrappers, shell heredocs, redirects and literal assignments without running event text. Inspect each loop iteration and the original and resolved paths, including parent paths. Unknown variables remain symbolic. Keep arbitrary programs, everyday Git and GitHub API calls, normal removal and permission changes available. Add paired cases to src/dev_cases.blood or src/shell_cases.blood when changing these rules.

Keep `match_exec` anchored to the event directory or HOME. Only a matching, active allow rule for a trusted command can exempt a positional path or `--flag=path`. Reject symlinks and hardlinks in exempt paths. Never apply the exemption to the executable, wrapper arguments, assignments, file events or redirects. Keep the paired cases in `src/exempt_cases.blood`.

Run the following commands directly from this checkout.

```sh
blood check
blood lint
blood test
blood build --release -o ./bguard
./bguard --version
./bguard torture-check --all
./bguard test-policy example.toml --json
bsynth scan --repo . --json
```

Require zero lint findings, 69/69 unit tests, 44/44 torture checks, 20/20 example policy cases and zero scan hazards. Preserve all 188 hostile vectors, over 1,000 mutations and the original 60 everyday commands. Checks 37–42 cover key isolation and policy layering. Checks 43–44 cover everyday shell use and Group A denial codes. Repeat the gates and README's 50-run cold dispatch benchmark on macOS arm64 and Linux x86_64. Use synthetic data. Report fixture coverage separately from live provider integration.
