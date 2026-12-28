# bguard v2.2.1 maintenance

Rule #1 is to run `blood guide` before editing Blood code. Read `blood guide std`, `blood guide packages`, `blood guide ffi` and `blood guide list`. Inspect the symbols with `blood show` and `blood map --hotspots`.

Use Blood 0.0.26. Keep the implementation and tests 0% Python. Never execute event text. Keep functions at 450 lines or less. Use `provide { std.sys.Host }` only in main.blood or test blocks. Only use hang watchdogs of at least 5000 ms. Measure speed separately from pass criteria.

Preserve the pinned bsafe revision and the local dependency setup in README.md. Do not edit the dependency checkout. Do not put personal paths or private names in source, docs or fixtures. Keep this repository local. Update the relevant documentation with each change.

Keep the CLI exit contracts separate. `check` exits 2 on a block. `hook --provider claude` exits 0 after writing a native deny decision. Claude and Cursor allows must remain `{}`. Test policy files before sorted directory fragments. Reject malformed files, duplicate IDs and links. Keep marker and environment predicates free of subprocesses. Preserve the bsafe fence and hard command blocks before policy allows. Keep denial codes in diagnostic and audit JSON.

For `dispatch --provider claude`, read up to 1 MiB before loading policy. Run the firewall first. Emit a native deny on a block or error and `{}` on an unmatched allow. Neither may start a child. Only the first matching `[[escalate]]` can start the configured command. Use direct argv, forward the original stdin and both output streams unchanged, and preserve the exit code. Keep `explain --tool` and `test-policy` on the same routing logic without launching a hook.

Keep shell expansion in the parser. Check expanded operands and links before granting access. Restrict explicit programs to project paths, home bin directories and standard bin directories. Keep basename rules active. Check script files and arguments, every literal loop iteration and every inner command. Only echo and printf may consume checked substitutions. Keep xargs blocked. Accept only read-only `gh api` requests. Add paired allow and deny fixtures in `src/shell_cases.blood` when changing these rules.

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

Require zero lint findings, 49/49 unit tests, 36/36 torture checks, no policy regressions and zero scan hazards. Preserve the 188 hostile cases, mutation checks, 60 everyday commands and hook and dispatch contracts. Checks 29–36 cover the 13 reported commands, home paths and links, executables, scripts, variables, loops, substitutions and API reads. Repeat the functional gates on macOS and Linux. Use synthetic data for tests and keep the distinction between fixture parity and live provider integration explicit.
