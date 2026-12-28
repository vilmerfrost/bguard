# bguard v2 maintenance

Rule #1 is to run `blood guide` before editing Blood code. Read `blood guide std`, `blood guide packages`, `blood guide ffi` and `blood guide list`. Inspect the symbols with `blood show` and `blood map --hotspots`.

Use Blood 0.0.25 only. Keep the implementation and tests 0% Python. Never execute event text. Keep functions at 450 lines or less. Use `provide { std.sys.Host }` only in main.blood or test blocks. Only use hang watchdogs of at least 5000 ms. Measure speed separately from pass criteria.

Preserve the pinned bsafe revision and the local dependency setup in README.md. Do not edit the dependency checkout. Do not put personal paths or private names in source, docs or fixtures. Keep this repository local. Update the relevant documentation with each change.

Run the following commands directly from this checkout.

```sh
blood check
blood lint
blood test
blood build --release -o ./bguard
./bguard torture-check --all
./bguard test-policy example.toml --json
bsynth scan --repo . --json
```

Require zero lint findings, 17/17 torture checks (including hook abstention, positional gh verbs, 60 developer commands, trusted extensions and external program flags), no policy regressions and zero scan hazards. Repeat the functional gates on macOS and Linux. Use synthetic data for tests and keep the distinction between fixture parity and live provider integration explicit.
