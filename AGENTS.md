# AGENTS.md

- Ray Markdown Reader is an Android app for working with one local `.md`, `.markdown`, or `.txt` file at a time. Use [README.md](README.md) for the current product scope.
- `src/app.ts` owns the UI flow, `src/domain/Document.ts` owns document state, and `src/services/` owns file I/O, rendering, theme, and external links. The native app lives in `src-tauri/`.
- Keep file access scoped to files selected with the Android system picker. Closing the picker or hitting a failed read/write must preserve an unsaved document. Keep external links restricted to HTTP(S).
- With Node.js 24, run `npm test -- --run`, `npm run test:e2e`, and `npm run build`. Run `cargo check` inside `src-tauri` for native changes. Android picker, Back, and TalkBack behavior need the device checks in [the release handoff](docs/GOOGLE_PLAY_RELEASE_HANDOFF.md).

[Architecture guide](agents/architecture/README.md) · [Tooling manifest](project.json) · [Task list](TODO.md).
