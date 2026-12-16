# kajit design notes

These design notes explain why kajit keeps its case fold scan report sorted, small and free of runtime dependencies.

Goal: case fold scan for INI and config files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Section names may or may not be case-sensitive, so this case is handled explicitly.
