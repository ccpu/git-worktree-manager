# Fork changes

What this fork (`ccpu/git-worktree-manager`) changes compared with upstream
(`jackiotyu/git-worktree-manager`), and why. **Read this before merging upstream, keep every item
below, and update this file when a fork change is added or removed.**

Last upstream merge: v3.34.1 (`13d01a6`), 2026-12-26.

| Change | Files | Why |
| --- | --- | --- |
| `postCreateCmd` and `preRemoveCmd` have `"scope": "application"`, so only your own VS Code user settings count. Upstream also accepts them from an opened repo's `.vscode/settings.json`. | `package.json`; notes in `src/core/hooks/postCreateWorktree.ts` and `preRemoveWorktree.ts` | Safety: these settings run shell commands, so a trusted repo could run anything on this machine when a worktree is created or removed. |
| The GitHub release workflow has no tag trigger and its job has `if: false`. | `.github/workflows/release.yml` | This fork is only installed locally and must never build or publish from GitHub. |
| `pnpm run install:local` builds and installs the extension under the separate publisher `jackiotyu-local`. | `scripts/`, `package.json` (script), `.vscodeignore` | Marketplace updates cannot replace the reviewed local build. |
| Settings and walkthrough commands use the installed extension's ID instead of a fixed one. | `src/core/command/openSettingCmd.ts`, `openWalkthroughsCmd.ts` | They must work with the local publisher. |
| "Remove worktree" is directly in the right-click menu of a worktree (not the main one). | `package.json` (`view/item/context`, group `worktree-delete`) | Convenience. |

## When merging upstream

1. Review the incoming code for network calls, new commands that run programs, and new dependencies.
2. Merge, keeping the changes above. `package.json` is where conflicts are most likely.
3. Check any **new** setting that runs a command: give it `"scope": "application"` too.
4. Run `pnpm run test:unit`. `forkManifest.test.ts` fails if a merge undoes the command-setting scope,
   the disabled workflow, the menu entry or the install script.
5. Update "Last upstream merge" above.
