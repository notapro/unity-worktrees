# Changelog

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [SemVer](https://semver.org/).

## [1.2.0] - 2026-12-08

### Fixed
- `remove-worktree.sh` ignores a seeded file only while its content matches the hash recorded at seed time, so a later edit to it is no longer deleted without `--force`. Lists seeded by 1.1.0 have no hashes, so their files count as uncommitted.
- `remove-worktree.sh` checks a detached HEAD for commits on no other branch.
- `remove-worktree.sh` reads `git status -z -uall`, so untracked directories, paths with spaces and non-ASCII paths match the seeded list; `seed-worktree.sh` no longer skips non-ASCII paths.
- `new-worktree.sh` removes the worktree, branch and Hub entry when seeding fails.
- The seeding hook rewrites `~/.claude/unity-worktrees` only when its target changes, and warns instead of linking inside a real directory there.
- `ExitWorktree` is blocked when the editor close fails or times out (`onFailure: block`, 240 s); the save in `close-editor.sh` times out after 60 s.
- `SessionEnd` quits editors left running on `.claude/worktrees/` folders that Claude removed on an interactive exit, and deletes what is left of those folders.

### Added
- `seed-worktree.sh` runs `git lfs checkout` in the worktree, since Claude Code leaves LFS pointers when LFS is set up per repo, and warns when objects are missing.

## [1.1.0] - 2026-11-14

### Added
- Worktree seeding hooks: `seed-if-needed.sh` on SessionStart, `EnterWorktree`, SubagentStart and a Bash backstop, with a lock so concurrent seeders produce one complete Library.
- Agent editor closing: `close-agent-editor.sh` saves and closes a Unity editor on a Claude-created worktree when a subagent finishes there, `ExitWorktree` removes it, or the session ends. When saving fails, `ExitWorktree` is refused and subagent or session ends force-quit the editor.
- `close-editor.sh`: save each dirty scene (an untitled one as `Assets/Untitled.unity`, so no Save dialog blocks), then close the editor on a worktree; `--discard` skips the save and force-quits.
- Tests: `bash tests/run.sh`.

### Changed
- `new-worktree.sh` and `remove-worktree.sh` use `unity vcs git worktree add/remove` when the Unity CLI is installed (Hub registration and removal); `remove-worktree.sh` unlocks Claude's worktrees once the locking process has exited, and refuses other locks and ambiguous names without `--force`.
- `seed-worktree.sh` no longer copies the source editor's session files (`ilpp.pid`, `*-lock`).
- `hooks/session-start.sh` renamed to `hooks/seed-if-needed.sh`.
- `remove-worktree.sh` deletes the branch with `-D` once its commits are known to be on another branch.

### Fixed
- Re-seeding a worktree (for example after deleting its `Library/`) no longer overwrites its `Packages/`/`ProjectSettings/` edits.
- A seeding lock left by a killed seeder is reclaimed at once instead of stalling each Bash call.
- `new-worktree.sh` removes the half-made worktree and branch when the Unity CLI fails, drops the copied `Library/Pipeline` and `Library/Temp`, and keeps `Library/LastSceneManagerSetup.txt` so the worktree opens on the source's scene.

## [1.0.0] - 2026-11-05

### Added
- SessionStart hook that seeds unseeded linked Unity worktrees.
- `new-unity-worktree` and `remove-unity-worktree` skills.
- `seed-worktree.sh`: APFS-clones `Library/` and copies uncommitted `Packages/`/`ProjectSettings/` edits.
- Optional Orca integration (`setup-orca-integration` skill, `docs/orca.md`).
