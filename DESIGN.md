# jitij design notes

These design notes explain why jitij keeps its dist count report sorted, small and free of runtime dependencies.

Covers dist count for version strings. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Build metadata after + is ignored for precedence, so this case is handled explicitly.
