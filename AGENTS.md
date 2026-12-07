# Repository instructions

- Finish each task with a clean Git worktree in this repository and every submodule changed by the task. Check each repository with `git status --short --branch` before reporting completion.
- Commit and push the requested source changes and any corresponding submodule pointer updates. Do not leave task-generated whitespace edits, build artifacts, or other incidental files in the worktree.
- Inspect diffs before staging. Do not use whitespace cleanup that rewrites unrelated files; if a Git helper changes working files while staging, stop and fix or bypass that behavior before continuing.
- Preserve unrelated user changes and untracked files. Do not discard them merely to make `git status` clean; checkpoint or relocate generated artifacts without deleting user data, and report any remaining state that cannot safely be cleaned.
