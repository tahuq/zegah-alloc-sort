# zegah-alloc-sort design notes

These design notes explain why zegah-alloc-sort keeps its alloc sort report sorted, small and free of runtime dependencies.

Goal: alloc sort for monetary amounts. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- ISO 4217 codes change when currencies are redenominated, so this case is handled explicitly.
