# bguard 3.5.0

Blood 0.0.28 uses bsafe 0.4.0, btelemetry 0.4.0 and the compiler's TOML and regex packages. See [README.md](README.md) for rule syntax and action priority.

Mandatory policy files load before optional sources and remain active with repo scope off. Diagnostic JSON reports the loaded sources. Claude and Codex hooks keep the native response format.

Run the [release checks](AGENTS.md) on macOS arm64 and Linux x86_64. Torture checks 90–97 cover typed flags, review actions, stream destinations, mandatory files, invalid policies, redaction, timing, the built-in remote-exec/fork-bomb/raw-disk safety floor, secret-safe explain traces and strict missing-value flag parsing. Check 95 times 501 normalized hook decisions over 50 rules. Its median must stay below 100 µs. The P24 unit test times rule selection separately and checks for buffer copies on a long flag value. The provider cases use fixtures. They do not install or exercise a live host hook.
