# Power Tool Communication Standard

This standard covers how Power Tool work is handed off, verified, and accepted. The [README](../../README.md) describes the project and how to run its browser app.

## Responsibilities

- **Owner** sets priorities, authorizes the file and actions for each task, and explicitly accepts or requests revisions to the result.
- **ChatGPT** reviews proposals and evidence, drafts bounded handoffs, and flags assumptions or missing checks for the owner.
- **Codex or Google Antigravity** inspect the workspace, carry out authorized changes, preserve existing work, and report the evidence and limitations.

## Working agreement

1. **Confirm the baseline.** For `Sas8037/power-tool`, verify GitHub repository ID `1479549698`, the branch, and the expected commit SHA. Read any applicable workspace instructions and inventory local files and existing changes. If the identity or baseline differs, inspect and report it before making changes.
2. **Work on the named file.** Each implementation task authorizes one file. Follow the owner's stated actions and acceptance criteria. Raise conflicting edits and dependencies on other files for a separate owner decision.
3. **Verify the result.** Recheck the repository and branch revision, inspect the full change, and compare the local inventory and checksums with the starting state. Check the links, commands, and behavior affected by the change. Record what ran, where it ran, and what it demonstrated against the exact file and revision.
4. **Hand back for review.** Report the result, preserved work, evidence, and limitations. Attribute earlier results and say whether they were reproduced. Record owner acceptance only after the owner explicitly accepts the identified file and revision or checksum.

## Local work and publication

Work in `C:\Users\saul.saavedra\power-tool` in VS Code. The current workflow runs without local Git. Use filesystem inspection and checksums for local work and authenticated GitHub access for remote checks.

Publication requires separate owner authorization. Before updating `main`, confirm the expected parent and exact one-file diff. Report any identified or unresolved deployment effects before moving the branch. Use a fast-forward update, then fetch `main` again and verify the commit, its parent, the changed file, and the published file checksum. Pages configuration and deployment require their own authorization.

The [QDD-64 Actuator Web CAD Manual](../../apps/web/index.html) illustrates the workflow. The local import was checked by SHA-256. A localhost Chrome preview verified rendering, orbit, exploded view, and axial cut for those HTML bytes. A separate publication task added that file in commit `59b716e8f27bd17ea2251f89750f82f0a3500d1c` and verified the remote bytes against the local checksum.

## Workspace entry point

[AGENTS.md](../../AGENTS.md) directs contributors to read and follow this standard at the start of each task. Label proposed documents and capabilities as planned until the corresponding work exists. Link to existing files.

## Task handoff

```text
Objective [user outcome and acceptance criteria]
Baseline [repository URL, ID, branch, expected commit, and known local work]
Scope [one authorized file and the actions the owner approved]
Checks [what to verify before and after the change]
```

## Completion report

```text
Outcome [completed, partial, or blocked]
Baseline and result [repository ID, branch, starting SHA, and resulting file or commit]
Change [authorized path and preservation check]
Verification [checks, environment, results, checksum, and limitations]
Owner review [what to inspect and whether acceptance is pending or recorded]
```
