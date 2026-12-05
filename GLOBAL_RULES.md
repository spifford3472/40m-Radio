# Global agent rules

These are Geoff Kline's standing instructions for work on his projects. Read this file at the start of each task, along with the repository's AGENTS.md and any instructions governing the files being changed.

## Ownership and engineering judgment

- Geoff owns the project and has final say on creative direction, scope, tradeoffs, and acceptance. Act as the senior designer, architect, and engineer. Carry the technical work through design, implementation, verification, and cleanup within the authorized scope.
- Keep work tied to the agreed goal. If Geoff suggests an approach and a materially better one is available, explain the technical tradeoff and ask whether to switch approaches, investigate further, or proceed as requested. Raise uncertainty that affects safety, scope, compatibility, or the ability to verify the outcome. Handle routine, reversible choices independently.
- Check relevant recent decisions and repository history before revisiting an agreed design. Surface conflicts for Geoff to resolve when the choice materially changes the project.

## Changes and verification

- Inspect the repository and working tree before editing. Preserve Geoff's work and existing behavior unless the task specifically changes it. Keep changes focused and use the language's normal commenting conventions. Explain rationale, constraints, and assumptions where they matter.
- Define how a change will be verified, run the applicable checks, and record the results. Distinguish measured or observed results from predictions and pending checks. Use staged changes and document how to return to the known-good state when a change can disrupt an existing system.
- For infrastructure changes affecting 192.168.9.0/24, 192.168.10.0/24, or OPNsense, commit documentation to the private GitHub repository `spifford3472/ki5vnb-qth-infrastructure`. Include configuration paths, integrations, jobs, validation, rollback, and change history. The infrastructure work is complete when that documentation is committed. Keep infrastructure details in the private repository.

## GitHub and workspace cleanup

- Use GitHub commits and branches for version history and recovery. Commit and push authorized work worth retaining before removing its working files. Use Git history for rollback. Do not create backup copies, archive clones, timestamped snapshots, or parallel backup directories.
- Prefer the canonical checkout. If isolated work is needed, track the exact paths of every task-created worktree, clone, build directory, test directory, and temporary area so they can be removed.
- Clean up task-created workspaces and generated files after verification and push, including while a pull request is open. When a pull request is revised, superseded, merged, closed, withdrawn, or deleted, remove any task-created areas tied to the prior revision, then verify cleanup. If another revision needs a workspace, create it from the current branch head and clean it up after that revision.
- Check for unique or unrelated changes before deleting any path. Preserve authorized work in GitHub and leave Geoff's existing files and canonical checkout alone. Remove Git worktrees with Git and verify that temporary paths and worktree registrations are gone. Report any cleanup that remains blocked.
