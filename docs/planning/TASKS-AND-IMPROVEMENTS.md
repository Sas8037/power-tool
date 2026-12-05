# Power Tool Tasks and Improvements

This register records Power Tool outcomes, proposed tasks, and the evidence needed for acceptance. It follows the [communication standard](../development/COMMUNICATION-STANDARD.md) and uses the [README roadmap](../../README.md#capability-roadmap) as the starting scope.

## Current objective and next proposed task

**PT-006** defines the scope and acceptance criteria for the first bench rig. Use the [proposed hardware milestone](../../README.md#first-proposed-hardware-milestone) to identify the rig configuration, test conditions, thresholds, and repeatability evidence. Owner review of the plan is the next decision before bench-rig validation under PT-002.

## Register conventions

- Keep each `PT-###` ID stable. Reference its ID when defining a separately authorized task for part of a broader outcome.
- **Published** records a verified public artifact. **Proposed** marks an outcome or task awaiting a decision or implementation. Record owner acceptance separately with the explicit decision and the outcome or revision it covers.
- Propose changes to this register in task reports and apply them through a separately authorized edit. Use the existing entry for new evidence about the same outcome.

## Initial entries

| ID | Type | Status | Intended outcome | Dependencies | Acceptance evidence |
| --- | --- | --- | --- | --- | --- |
| PT-001 | Outcome | Published | Make the QDD-64 digital inspection baseline available through GitHub Pages. | Published manual HTML and the root entry point. | Verify the published revision and deployment. Open the homepage and exercise rendering, orbit, exploded view, and axial cut. Record the owner's decision for this outcome. |
| PT-002 | Outcome | Proposed | Validate the control loop, torque estimate, and cycloidal drivetrain on a modular bench rig. | PT-006 criteria, a representative motor and reducer, controller, calibrated external torque reference, and load fixture. | Repeat loaded control tests, compare estimates with the reference, and record reversal lost motion, back-drive behavior, and temperature under the agreed conditions. |
| PT-003 | Outcome | Proposed | Integrate the coupler and a representative interchangeable head. | PT-002 output-load and drivetrain evidence, plus a defined locating, retention, and head identification interface. | Demonstrate repeatable seating and release, retention under representative load, alignment after impacts, correct identification, and application of the approved head limits. |
| PT-004 | Outcome | Proposed | Validate the battery interface for candidate pack and shoe pairs. | PT-002 current and thermal evidence, candidate pack limits, and a representative shoe. | Verify fit, loaded voltage and current, thermal behavior, and voltage and current protection for each evaluated pair. |
| PT-005 | Outcome | Proposed | Check an integrated prototype under representative operation. | Accepted PT-002, PT-003, and PT-004 evidence for the selected configuration. | Repeat intended duty cycles and record torque, speed, and temperatures. When evaluating kickback functions, measure detection, braking response, and actual spindle stop separately. |
| PT-006 | Planning task | Proposed | Define the first bench rig scope and the criteria for accepting its results. | The proposed hardware milestone and owner decisions on the rig scope, comparison ranges, and criteria. | A reviewed plan identifies rig and sensor configuration, calibration, supply and load conditions, thermal conditions, control and torque-error limits, drivetrain measures, repeat counts, and allowable variation. Record the owner's decision on the identified plan. |

## Evidence and open decisions

**PT-001 publication.** The [manual](../../apps/web/index.html) was published in [commit 59b716e](https://github.com/Sas8037/power-tool/commit/59b716e8f27bd17ea2251f89750f82f0a3500d1c). At the register baseline `6ffa05d8cdcda8e134d1db8b02c04aa228c48ca9`, [Pages run 47541182420](https://github.com/Sas8037/power-tool/actions/runs/47541182420) succeeded and Chrome followed the [live homepage](https://sas8037.github.io/power-tool/) redirect to the manual. Both pages returned HTTP 200.

**PT-001 test scope.** Earlier localhost Chrome checks on the same HTML bytes verified rendering, orbit, exploded view, and axial cut. The current check reproduced the live navigation. Owner acceptance of the digital inspection outcome remains unrecorded.

**PT-002 through PT-006.** The README describes the intended hardware and test conditions. Bench scope, calibrated measurements, pass thresholds, repeatability criteria, and the owner's decisions remain open. PT-006 is the proposed work to define those criteria before implementation and testing.
