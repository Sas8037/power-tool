# Power Tool Git Workflow

Power Tool edits files in the local VS Code workspace and publishes them through authenticated GitHub access. The workflow runs without local Git. Follow the [communication standard](COMMUNICATION-STANDARD.md) for owner authorization, verification, and reporting.

## Before publication

1. **Confirm authorization.** Identify the one approved file, its accepted SHA-256, the expected starting commit, and the authorized update to `main`. Confirm that any automatic Pages redeployment is covered by the owner's authorization.
2. **Verify the baseline.** Fetch `Sas8037/power-tool` and confirm repository ID `1479549698`. Read the current `main` SHA through authenticated GitHub access and compare it with the expected starting commit. Inventory the local workspace to account for unrelated work.
3. **Review the exact file.** Compare the local file with its counterpart at the verified commit, or inspect the complete content of a new file. Check the relevant links and behavior, and record the SHA-256 of the reviewed local bytes. For the README example, run `Get-FileHash -LiteralPath 'README.md' -Algorithm SHA256` from the workspace root.
4. **Check publication effects.** Verify the current Pages source and applicable automation. With Pages configured to publish from `main` and `/(root)`, updating `main` can redeploy the site. Report identified or unresolved effects before moving the branch and resolve any gap in authorization with the owner.

If `main` has moved, report the expected and actual SHAs, summarize the intervening changes, and identify any change to the authorized path. Pause publication until the owner confirms the revised baseline and scope.

## Create and publish one commit

1. **Create the blob and tree.** Send the reviewed file bytes to GitHub, using base64 when needed to preserve encoding and line endings. Build a tree from the verified parent tree with only the authorized path added or replaced.
2. **Create and inspect the commit.** Use the expected `main` SHA as the sole parent and a message that describes the change. Read back the commit and inspect the full diff to confirm that it contains only the authorized file and content.
3. **Fast-forward `main`.** Fetch `main` again immediately before changing its ref. If it still matches the expected parent, update `refs/heads/main` to the single commit with force disabled. Use an expected-head guard when the authenticated tool supports it. If the response is rejected or uncertain, read the remote ref before attempting any retry.

## Verify the remote result

Fetch `main` through authenticated GitHub access. Confirm the new commit SHA, its sole parent, and the single changed path. Fetch the published file at that exact commit, decode any base64 response to bytes, and compare its SHA-256 with the reviewed local digest. Check the local inventory and checksums again to confirm that publication preserved the workspace files.

## Verify GitHub Pages

Find the Pages build and deployment run for the new commit SHA on `main`. Confirm that the deploy job succeeded, then open the [live homepage](https://sas8037.github.io/power-tool/) in a browser and check that it leads to the QDD-64 manual. Record the commit link, deployment run link, and live check result in the completion report.

If deployment fails, report the published commit, the failing run and job, the observed error, and the live homepage behavior if checked. Preserve the existing Pages settings. Report a queued or running deploy as pending until it completes.

## Worked example

The expanded [README.md](../../README.md) documented the Common-Core Powertrain, proposed architecture, design targets, and bench-rig milestone. The owner accepted the local SHA-256 and authorized one README-only commit and its automatic Pages redeployment.

| Check | Verified result |
| --- | --- |
| Starting `main` | `660b7b149510d27bc4718e76e8223098e1a912ed` |
| Published commit | [14772eb](https://github.com/Sas8037/power-tool/commit/14772ebf6df1331fd23aefb0ad965900a0ea024b), with the starting SHA as its sole parent |
| Changed path | `README.md` only |
| Local and published SHA-256 | `c50af4d1309567ec501ac11fab789413d0d44a64867fa8bd72207d1d17a9f644` |
| Pages | [Run 47156353456](https://github.com/Sas8037/power-tool/actions/runs/47156353456) deployed the same revision successfully from `main` at `/(root)`. |
| Live homepage | Chrome followed the homepage redirect to the QDD-64 manual. Both requests returned HTTP 200. |
