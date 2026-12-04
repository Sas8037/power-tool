# Power Tool

Power Tool is a design and R&D project for a next-generation modular cordless power-tool platform. The proposed Common-Core Powertrain pairs a shared drive and control unit with interchangeable, task-specific tool heads.

The **QDD-64 Actuator Web CAD Manual** is the platform's first published engineering artifact. It lets readers inspect a 3D model of the proposed modular hollow-shaft actuator.

[Open the live QDD-64 manual](https://sas8037.github.io/power-tool/)

## Current capabilities

The published manual is a browser-based inspection tool. Prior localhost checks in headless Chrome verified 3D rendering and the controls below against the published HTML bytes. A separate Chrome check verified that the live Pages version rendered the model.

- Drag the 3D model to orbit the assembly.
- In **Pro CAD Inspection**, move the **Exploded View** slider to separate the subassemblies.
- Adjust **Axial Section Plane (Z)** to reveal the interior. Move the slider all the way to the right to turn the cut off.

The actuator, coupler, inverter, frame, and battery interface are proposed hardware. Hardware acceptance starts with the bench-rig evidence described below.

## Common-Core Powertrain

The Common-Core puts the motor, reduction stage, and control electronics in a shared unit. Task-specific heads connect through a common interface. Reducing hardware duplication across dedicated cordless tools and improving service access are design motivations. Comparisons with conventional tools require measurements under matched loads and duty cycles.

### Engineering principles

- **Serviceability.** Make wear parts and modules accessible for inspection and replacement. Design the service sequence to preserve locating surfaces and make reassembly alignment checkable.
- **Shared hardware.** Size the common drive and control unit around the loads shared by the initial heads. Keep task-specific geometry and mechanisms in the heads, and use the shared load envelope to decide which heads the core can support.
- **Interchangeable heads.** Define how the coupler locates and retains a head, how its identity is read, and how repeatable seating is measured. Qualify each head against its own load and speed limits.
- **Precision control.** Use feedback for speed and torque control. Measure tracking and torque-estimation error under disturbances and changing temperatures before using those estimates to set control limits.
- **Thermal endurance.** Treat the monocoque and grip as separate parts of the thermal design. Validate the winding, power stage, and grip temperatures at documented loads, cooling conditions, and duty cycles.
- **Battery compatibility.** Qualify each candidate pack and shoe as a pair. Verify fit, expected voltage and current, and protection behavior under load before listing a pack as supported.

## Proposed architecture

### Concentric hollow-shaft actuator

The quasi-direct-drive (QDD) actuator would combine a concentric hollow shaft, a Halbach-array outrunner, and a 6:1–8:1 dual-disc cycloidal reducer. A central drawbar would run through the bore to retain and release tool heads.

### Mini-HSK head coupler

A Mini-HSK dual-contact quick-release coupler would locate and retain interchangeable heads. Automatic head identification would let the controller select head-specific limits. 1-Wire, CAN, and NFC remain candidate interfaces.

### Inverter and control

The proposed six-layer GaN inverter would run closed-loop field-oriented control (FOC) with a PWM target of 40–60 kHz. A 14-bit magnetic encoder would measure rotor position, and a six-axis inertial measurement unit (IMU) would supply motion data. The electronic clutch, kickback arrest, and adaptation to vibration and material changes are proposed control functions.

### Monocoque and thermal path

A CNC-machined aluminum monocoque would serve as the structural frame and heat path for the powertrain and inverter. A thermally decoupled grip is intended to limit heat transfer to the user's hand during sustained use.

### Battery shoes

Replaceable battery shoes would support evaluation of candidate third-party battery ecosystems and high-rate 21700 packs. Each pack and shoe combination needs validation of electrical and mechanical fit, operating voltage and current ranges, and voltage and current protection.

## Design targets and validation

All values below are proposed targets. Hardware validation is pending. The test conditions and measurement definitions in the last column still need to be set and recorded with each result.

| Parameter | Proposed target | Conditions and measurements to define |
| --- | --- | --- |
| Head diameter | ≤65 mm | Define the head configuration, reference points, and features included in the envelope. |
| Peak stall torque | 120–140 Nm | Specify the output measurement point, pack voltage, starting temperature, and stall duration at zero speed. |
| Continuous torque | 30–40 Nm | Specify speed, duty cycle, ambient temperature, and cooling. Define the thermal equilibrium criterion. |
| Base speed | 400–600 RPM | Specify output load, pack voltage, and reduction ratio before field weakening. |
| Upper speed | 2,000–2,500 RPM with field weakening | Specify output load and supply voltage. Record current and winding temperature during the run. |
| Backlash | <0.15° | Measure output lost motion on reversal at a specified test torque with the head seated. |
| Mechanical efficiency | >85% | Define the drivetrain boundary and measure input and output mechanical power at stated speed, load, and temperature. |
| Virtual torque accuracy | Within ±5% | Compare the estimate with a calibrated external torque sensor across defined speeds, loads, and temperatures. State the error calculation. |
| Stator winding limit | 110–120 °C | Define how winding temperature will be measured and validate the proposed limit against insulation and duty requirements. |

Measure kickback detection, braking response, and actual spindle stop separately. Time detection from a defined event onset to detection, braking response from detection to measured onset of braking, and spindle stop from event onset to a defined stopped-speed threshold. Record starting speed, head inertia, and load so the results can be compared.

## Engineering challenges

- **Backlash versus back-drivability** Determine how clearances and preload affect reversal error, drag, and the torque required to back-drive the reducer.
- **Field-weakening ceiling** Find the speed and load range that can be sustained within supply voltage, inverter current, and winding temperature limits.
- **Ferrous debris ingress** Evaluate how well the enclosure and coupler protect the magnet gap, encoder, and locating surfaces from ferrous dust.
- **Alignment after impacts** Measure coupler runout, head seating, and drivetrain alignment before and after representative impacts.

## First proposed hardware milestone

Build a modular bench rig that can demonstrate repeatable closed-loop operation under load, compare virtual torque with a calibrated external reference, and characterize a representative cycloidal drivetrain. Acceptance applies to a documented rig configuration and test range.

### Conditions and repeatability

Record the motor, reducer ratio, controller and firmware revision, fixture, and sensor configuration. Define supply voltage and current limits, speed and load points, direction, duty cycle, cooling, and ambient and starting temperatures. Log time-aligned commands, sensor readings, and controller outputs. Record the external torque sensor's calibration and the measurement uncertainty relevant to the result.

Repeat the same test points with the same setup and report the spread across runs. Record any setup changes, limiting events, or unusable runs so another operator can reproduce the conditions and assess the result.

| Question | Evidence required | Acceptance criteria still to set |
| --- | --- | --- |
| Can the loop track commands under load? | Compare commanded and measured speed, torque where measured, and current at steady load and during load steps. Report tracking error, overshoot, settling, and any loss of regulation or current limiting. | Speed and torque tracking bands, allowable transients, settling time, and the validated operating envelope. |
| Is the virtual torque estimate credible? | Compare time-aligned estimates with a calibrated external torque sensor referenced to the same output, across the specified speeds, loads, and temperature range. Report bias, spread, and error by condition. | The comparison range, error calculation and treatment near zero torque, and how the proposed ±5% target applies to the bench test. |
| How does the cycloidal drivetrain behave under load? | Measure output lost motion on reversal, torque needed to back-drive, and temperature rise. Record input and output mechanical power where measured, with preload, load, speed, and cooling conditions. | Allowable reversal error, back-drive torque, and temperature rise at defined points. Define an efficiency acceptance criterion when power measurements support one. |

Set the number of repeats, permitted run-to-run spread, and pass thresholds for the agreed test conditions before declaring acceptance. Use the control and torque data to decide whether to proceed with custom motor laminations and integrated GaN electronics. Use drivetrain results to decide whether to commission hardened discs or revise the reducer and repeat the tests.

## Repository blueprint

The workspace tree contains the five files on `main` and the local Git workflow draft pending publication.

```text
power-tool/
├── AGENTS.md
├── README.md
├── apps/
│   └── web/
│       └── index.html
├── docs/
│   └── development/
│       ├── COMMUNICATION-STANDARD.md
│       └── GIT-WORKFLOW.md  (local draft, pending publication)
└── index.html
```

### Ownership and interfaces

The planned paths below describe ownership. Create them when the corresponding work is authorized and needs a home.

| Area | Destination and status | Ownership and interfaces |
| --- | --- | --- |
| Mechanical design | `hardware/mechanical/` (proposed) | Owns actuator, reducer, drawbar, coupler, frame, and grip drawings and revisions. Defines locating, retention, and mechanical head limits for firmware and test planning. |
| Electrical design | `hardware/electrical/` (proposed) | Owns inverter, pack shoe, power protection, and feedback interfaces. Supplies verified voltage, current, sensing, and thermal constraints to firmware and validation. |
| Firmware and control | `firmware/` (proposed) | Owns the control loop, head identification, and versioned head-limit profiles. Derives each profile from approved mechanical head limits and electrical and thermal bounds, then applies it at runtime. |
| Browser inspection | [apps/web/](apps/web/index.html) (published) | Owns the inspection UI, WebGL model, and assembly presentation. Uses identified design revisions, dimensions, and part names from mechanical design. Measurement summaries can be displayed with their source test and configuration. |
| Test evidence | `validation/` (proposed) | Owns bench protocols, setup and calibration records, instrument logs, controller traces, and reports. The rig and its instruments produce the measurements. Reports tie them to the hardware and firmware revisions and conditions tested. |

Mechanical and electrical interface records supply the constraints for head profiles. Firmware applies those limits, and bench tests verify the resulting behavior. The browser manual presents geometry and inspection views, with any measured result traceable to a validation record.

## Capability roadmap

The digital inspection baseline is published. Hardware outcomes are proposed and depend on the evidence below.

| Outcome | Status | Dependencies | Evidence required |
| --- | --- | --- | --- |
| Digital inspection baseline | Published | The single-file QDD-64 manual and the Pages entry point. | The homepage opens the manual. Chrome checks verified 3D rendering, orbit, exploded view, and axial cut in the documented environments. |
| Bench-rig validation | Proposed | Representative motor and reducer, controller, calibrated external torque reference, load fixture, and agreed acceptance criteria. | Repeatable closed-loop behavior under load, torque error versus the reference, and measured drivetrain behavior for the recorded setup and conditions. |
| Coupler and head integration | Proposed | Bench output-load and drivetrain evidence, plus a defined mechanical and identification interface for the head. | Repeatable seating and release, retention under representative load, alignment after impacts, head identification, and correct application of the approved head limits. |
| Battery-interface validation | Proposed | Bench current and thermal data, candidate pack limits, and a representative shoe. | Fit, loaded voltage and current, thermal behavior, and voltage and current protection verified for each candidate pack and shoe pair. |
| Integrated prototype checks | Proposed | Accepted bench, coupler and head, and battery-interface evidence for the selected configuration. | Repeatable system behavior under representative duty cycles. Check torque, speed, and temperatures and record kickback detection, braking response, and actual spindle stop separately when evaluating those functions. |

## Delivery

GitHub Pages serves the current static manual from `main` at `/(root)`. The [root entry file](index.html) opens the manual under the `/power-tool/` project path and provides a fallback link. The live homepage link above is the visitor entry point.

## Contributing

Read [AGENTS.md](AGENTS.md) at the start of each task and follow the [communication standard](docs/development/COMMUNICATION-STANDARD.md) for scope, verification, and owner review. The Git workflow is pending publication. Planned destinations in this blueprint describe future ownership.

## Run a local preview

From the repository root, run this in Windows PowerShell.

```powershell
$html = [IO.File]::ReadAllBytes((Resolve-Path -LiteralPath 'apps\web\index.html').Path)
$listener = [Net.HttpListener]::new()
$listener.Prefixes.Add('http://127.0.0.1:8000/')
try {
    $listener.Start()
    while ($listener.IsListening) {
        $pending = $listener.GetContextAsync()
        while (-not $pending.Wait(200)) {}
        $context = $pending.Result
        if ($context.Request.Url.AbsolutePath -eq '/apps/web/index.html') {
            $context.Response.ContentType = 'text/html; charset=utf-8'
            $context.Response.Close($html, $true)
        } else {
            $context.Response.StatusCode = 404
            $context.Response.Close()
        }
    }
} finally {
    $listener.Close()
}
```

Open [the localhost preview](http://127.0.0.1:8000/apps/web/index.html) in a WebGL-capable browser. Press `Ctrl+C` in PowerShell to stop the preview.

The browser needs internet access to load Three.js `0.160.0` and its addons from `unpkg.com`, Tailwind CSS from `cdn.tailwindcss.com`, and Inter and JetBrains Mono from Google Fonts.

The localhost preview serves the manual from your working folder. The live GitHub Pages site serves the published manual.
