# Power Tool Communication Standard

This standard describes how the owner, ChatGPT, Codex, and Google Antigravity propose, authorize, verify, and hand off Power Tool work. The [README](../../README.md) identifies the published browser manual, the proposed hardware platform, and the evidence needed for each milestone.

## Workspace entry point

[AGENTS.md](../../AGENTS.md) directs contributors to read and follow this standard at the start of each task. Label proposed documents and capabilities as planned until the corresponding work exists. Link to existing files.

## Responsibilities

| Participant | Responsibilities |
| --- | --- |
| Owner | Set priorities, decide significant design and scope questions, authorize actions, and explicitly accept or request revisions to a named result. |
| ChatGPT | Assess proposals, draft bounded tasks, review evidence, and identify decisions or missing checks. Attribute execution and verification to the person or agent who performed them. |
| Codex or Google Antigravity | Inspect the repository and workspace, carry out authorized changes, preserve existing work, and report evidence, findings, and limitations. |

Challenge unsupported claims and explain the tradeoffs that matter to the decision. Resolve routine implementation details within the authorized scope. Apply authorization already given to the action it covers.

## Working cycle

1. **Define the outcome.** State the intended result and what the owner can inspect to decide whether it meets the task.
2. **Assess.** Read project instructions, verify the baseline, inspect related files, and identify dependencies, assumptions, and material effects.
3. **Decide scope.** The owner resolves significant choices and authorizes the file, actions, and applicable publication effects. An explicit task can supply that decision directly.
4. **Implement.** Change the one approved file and preserve existing work. Read-only assessments proceed directly from assessment to evidence and review.
5. **Verify.** Inspect the full result, run proportionate checks, and record the file or revision, environment, results, and limits.
6. **Review and accept.** Compare the evidence with the criteria. Identify failures, open questions, and what the owner can inspect. Record acceptance only when the owner explicitly accepts the identified result.
7. **Identify the next task.** Propose a follow-up when the findings justify one. State its purpose, dependencies, and acceptance evidence, and label it proposed until authorized.

## Scope and authorization

**One file per implementation task.** Name the authorized path before writing. Inspect related files as needed and honor any limits on reading. Report which checks those limits prevent. Preserve existing local work, including unpublished drafts, and compare the saved result with the starting inventory. If an existing edit or editor buffer conflicts with a proposed write, inspect the conflict and preserve that work until the scope is clear.

For coupled changes, identify the dependency and what will be usable after each step. Propose the related changes as separately authorized tasks. If an intermediate state would be unusable or would invalidate a required check, pause the affected change and explain the decision the owner needs to make.

**Local editing.** Work in `C:\Users\saul.saavedra\power-tool` in VS Code. The current workflow runs without local Git. Use filesystem inspection and checksums for the local baseline. Before running checks, inspect relevant commands for file writes, network access, credential use, and effects on real data.

**GitHub publication.** Use authenticated GitHub access under the owner's publication authorization. Confirm the expected remote parent and exact one-file diff, then fast-forward `main`. Re-read the branch and verify the commit, its parent, changed path, and published bytes against the accepted checksum. If the remote baseline differs, report the difference before moving the branch.

**Pages deployment.** A publication can trigger Pages under the current source settings. Establish and report that effect before updating `main`, and confirm that authorization covers it. Pages settings and other publication effects need their own authorized scope. Verify the Pages run, revision, and public behavior separately from the commit.

## Evidence language

| Label | Meaning |
| --- | --- |
| **Proposed** | A design, capability, task, or test awaiting a decision or implementation. State its intended outcome and the evidence needed. |
| **Implemented** | The mechanism exists in the identified local file or published revision. State where it exists. Execution and acceptance have their own checks. |
| **Tested** | A named check was run. Record the environment, scope, result, and any failure or limitation. A passing claim requires a passing result for that scope. |
| **Reported** | A result came from the owner, another agent, or an earlier record. Identify the source and say whether the current task reproduced it. |
| **Assumed** | The claim rests on an unverified premise. State the reason for using it and what would confirm or invalidate it. |
| **Owner-accepted** | The owner explicitly accepted the identified outcome, file checksum, or revision. Record or reference the decision and its scope. |

Use the labels together when appropriate. Name the exact file and SHA-256 or the commit SHA when a claim depends on the artifact. For a test, record the command or interaction, environment, observed result, and its limits. For a carried-forward result, reference the earlier evidence and state the scope of any fresh check.

The [QDD-64 Actuator Web CAD Manual](../../apps/web/index.html) is a published browser artifact. Prior localhost Chrome checks verified rendering, orbit, exploded view, and axial cut against the published HTML bytes. Those results describe inspection behavior. The proposed Common-Core hardware targets require separate instrumented bench evidence and owner acceptance of the demonstrated range.

## Repository consistency checks

Check the repository and workspace at task start and after the authorized work. Include these checkpoints in read-only assessments as well.

1. **Identity and remote baseline.** Use the repository URL and stable ID `1479549698` for `Sas8037/power-tool`. Read the branch, commit, and relevant remote or deployment state through authenticated GitHub access. Pause the affected write if identity or the authorized baseline cannot be established.
2. **Local inventory.** Read applicable instructions and capture saved files and checksums, including known local drafts. Account for relevant source, documentation, interfaces, tests, and automation where present.
3. **Affected relationships.** Check the claims against actual entry points, links, dependencies, interfaces, and evidence. Note stale references and consequences for related files, and keep any repairs to their own authorized scope.
4. **Entire permitted diff.** Review the complete change or the entire new file. Compare before and after inventories and checksums and account for the authorized path. For a publication, inspect the parent and remote changed path and re-read the published bytes.
5. **Findings and limits.** Report the location, evidence, impact, and uncertainty of material findings. Identify checks omitted because of scope, available tools, or missing evidence. Include a separate proposed task for an unrelated fix when justified.

Scale the checks to the risk and change. Documentation work usually needs the full file review, a link and claim check, and the preservation check. Browser, interface, or hardware changes need checks of the affected behavior and relevant failure cases.

## Quality expectations

Apply the relevant dimensions to the task and report the evidence obtained. Choose checks that observe the user workflow, component contract, or failure and recovery behavior being claimed.

| Dimension | Evidence to seek |
| --- | --- |
| Functionality | Exercise the full intended workflow and meaningful failure cases. Observe the manual opening and rendering in a browser. For hardware behavior, measure the specified response under the stated load and operating conditions. |
| Visual design | Inspect the rendered manual at the intended sizes for clear hierarchy, readable labels, and unobstructed model inspection. Check that engineering drawings and figures are readable at their intended scale where relevant. |
| Interaction | Exercise the affected controls and verify predictable state changes and useful feedback. For the manual, check orbit, exploded view, and axial cut directly when they are in scope. |
| Accessibility | Check semantic labels, keyboard operation, visible focus, readable contrast, and status feedback on affected controls. Identify the scope of manual and automated checks. |
| Reliability | Exercise relevant failure and recovery paths such as an unavailable browser dependency or a failed operation. For the bench rig, repeat runs under documented conditions and record failures and variation. |
| Security and privacy | Identify the data and authority exposed by the change. Review external dependencies, credentials, and data destined for publication. For a protection claim, verify the mechanism that enforces the limit and the conditions tested. |
| Performance | Measure the affected workload in a representative environment. Record browser, device, and workload for responsiveness claims. Record speed, load, supply, cooling, and temperature for hardware measurements. |
| Maintainability | Review ownership, interfaces, and dependencies against the README blueprint. Check that the authorized change is understandable and its verification can be reproduced from the recorded setup and evidence. |

For a QDD-64 browser claim, identify the HTML revision or checksum and the preview URL, browser, and rendering environment. Verify the affected workflow from the entry point through the observed model or control behavior. For a Pages change, verify the run for the published SHA and open the live homepage. State which controls and environments were exercised.

For future hardware claims, record the motor, reducer, controller and firmware, fixture, and calibrated reference instruments. Specify supply limits, speed, load, direction, duty cycle, ambient temperature, and cooling. Keep time-aligned commands and measurements, uncertainty, and repeat-run spread. Compare torque estimates with the calibrated external reference, record drivetrain reversal and back-drive behavior, and report kickback detection, braking response, and actual spindle stop as separate measurements when tested. Set acceptance thresholds and repeatability criteria for the agreed conditions before calling a milestone accepted.

## Task handoff

```text
Objective [user outcome and observable acceptance criteria]
Baseline [repository URL, ID, branch, expected commit, and known local work]
Scope [read-only or one authorized file, approved actions, and external effects]
Decisions and dependencies [owner decisions, assumptions, and coupled changes]
Checks [before and after verification, environment, and inspection limits]
Report [results, findings, limitations, owner review, and justified follow-ups]
```

Keep the handoff proportional to the task. Identify the owner's authorization separately from an agent's recommendation or drafted prompt.

## Conversation templates

Use the relevant template for substantive work. Keep brief progress replies focused on the current result, blocker, or decision.

### ChatGPT planning

```text
Objective [current outcome and acceptance criteria]
Assessment [baseline, evidence, assumptions, and dependencies]
Proposal [scope, verification plan, and material tradeoffs]
Owner decision [authorization or acceptance still needed]
Follow-up [justified action and proposed task handoff]
```

### Codex or Antigravity assessment

```text
Baseline and scope [repository ID, branch, SHA, local inventory, and inspection scope]
Findings [observations, evidence, impact, and confidence]
Limitations [omitted checks, assumptions, and open questions]
Options and follow-ups [justification, dependencies, and evidence needed]
Owner decision [scope, tradeoff, or acceptance to resolve]
```

### Completion report

```text
Outcome [completed, partial, or blocked and criteria met or outstanding]
Baseline and result [repository ID, branch, starting SHA, and resulting file or commit]
Change [authorized path, full diff, and preservation check]
Verification [checks, environment, results, checksum, and limitations]
Publication [local, GitHub commit, Pages run, and live result as applicable]
Findings and follow-ups [evidence, impact, and any justified separate task]
Owner review [what to inspect and whether acceptance is pending or recorded]
```

### ChatGPT review

```text
Result [what changed and what the evidence establishes]
Findings and limitations [gaps, risks, and acceptance criteria still open]
Acceptance recommendation [assessment and owner's recorded or pending decision]
Follow-ups [justification, dependencies, and proposed single-file handoff]
```

### New-conversation handoff

```text
Objective [project purpose and current task]
Baseline [repository, branch, verified SHA, and local work to preserve]
Owner decisions [accepted outcomes, exact files or revisions, and authorization]
Evidence [results, source reports, and verification still needed]
Findings and limits [blockers, assumptions, and dependencies]
Next action [authorized work or a proposed follow-up]
```

## Continuity and tracking

Recheck repository identity, `main`, and local work when resuming. Carry forward owner decisions with the scope, file, checksum or revision they cover. Attribute prior results to their source and label current checks separately. Summarize the evidence and remaining work in the handoff so the next session can confirm the baseline.

Until Power Tool has a published tracker, capture justified follow-ups in the completion report and handoff. State the finding, evidence, benefit, dependency, and acceptance criterion when useful. Keep proposed work distinct from active work and accepted outcomes.

If a tracker is published, read the relevant entries and cite their existing IDs and recorded statuses. Report suggested updates with evidence and the owner's acceptance status. Applying tracker changes requires its own authorized file scope. Keep the tracker as the status record and reference it from reports.
