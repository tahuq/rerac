# rerac design notes

These design notes explain why rerac keeps its multipart split report sorted, small and free of runtime dependencies.

Goal: multipart split for media types. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Multipart boundaries must not appear inside any part body, so this case is handled explicitly.
