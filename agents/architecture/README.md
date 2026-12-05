# Ray Markdown Reader architecture

The app works on one user-selected document at a time. The [webview bootstrap](../../src/main.ts) constructs [App](../../src/app.ts), which coordinates the editor, preview, file selection and unsaved-change dialog.

| Flow | Source path | What to preserve |
| --- | --- | --- |
| Open or replace a file | `App.openFile` → [FileService](../../src/services/FileService.ts) → [document state](../../src/domain/Document.ts) | A cancelled picker or failed read keeps the existing draft. When the draft is dirty, resolve the user's save or discard decision before replacing it. |
| Render a preview | `App` → [MarkdownService.render](../../src/services/MarkdownService.ts) | Rendered Markdown passes through the service's HTML sanitizer before reaching the preview. |
| Save on Android | `App.saveFile` → `FileService.saveDocument` → [Android content plugin](../../src-tauri/plugins/android-content/src/commands.rs) | The picker supplies a content URI. Android access uses the selected URI and native commands. Plugin registration is in [src-tauri/src/lib.rs](../../src-tauri/src/lib.rs). |
| Open an external link | [ExternalLinkService](../../src/services/ExternalLinkService.ts) | Keep the URL scheme restriction for links opened outside the webview. |

## Change and verify

For a file-lifecycle change, check the [FileService unit tests](../../tests/unit/FileService.test.ts), then [document workflow E2E](../../tests/e2e/document-workflow.spec.ts). Use [testing guidance](../../docs/TESTING.md) for the automation boundary. The [release handoff](../../docs/GOOGLE_PLAY_RELEASE_HANDOFF.md) covers Android behavior that needs a physical device.

With RepoTrail enabled, run `codegraph init --yes --local-only .` on a new checkout and `codegraph sync` after source changes. Commit the refreshed [workflow](../../.repotrail/workflow.json). The [manifest](../../project.json) lists the entry points and verification commands.
