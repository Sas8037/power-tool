# Power Tool

Power Tool is a design and R&D project for a next-generation modular cordless power-tool platform. The proposed Common-Core Powertrain pairs a shared drive and control unit with interchangeable, task-specific tool heads.

The **QDD-64 Actuator Web CAD Manual** is the platform's first published engineering artifact. It lets readers inspect a 3D model of the proposed modular hollow-shaft actuator.

[Open the live QDD-64 manual](https://sas8037.github.io/power-tool/)

## Common-Core Powertrain

The Common-Core puts the motor, reduction stage, and control electronics in a shared unit. The intent is to reuse those assemblies across heads while leaving each head free to suit its task. Reducing hardware duplication across dedicated cordless tools and improving service access are design motivations. Comparisons with conventional tools require measurements under matched loads and duty cycles.

- **Serviceability** Make wear parts and assemblies accessible for inspection and replacement.
- **Shared hardware** Reuse the drive and control unit across interchangeable tool heads.
- **Battery compatibility** Evaluate replaceable shoes for existing battery-pack ecosystems.
- **Precision control** Use feedback to regulate speed and torque, then quantify control and estimation error.
- **Thermal endurance** Carry heat out of the drive and inverter to support sustained operation while limiting heat transfer to the grip.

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

Use a modular bench rig to validate the control loop, virtual torque estimate, and cycloidal drivetrain before committing to custom laminations, hardened discs, or integrated GaN electronics.

1. Run the closed-loop controller at defined speeds and loads. Record commanded and measured behavior during steady operation and load changes.
2. Compare estimated torque with a calibrated external sensor across the test range and report the error under each condition.
3. Evaluate the cycloidal drivetrain under load and record backlash, back-drive torque, and thermal behavior.

## Current software baseline

The published manual is a browser-based inspection tool. Prior localhost checks in headless Chrome verified 3D rendering and the controls below against the published HTML bytes. A separate Chrome check verified that the live Pages version rendered the model.

- Drag the 3D model to orbit the assembly.
- In **Pro CAD Inspection**, move the **Exploded View** slider to separate the subassemblies.
- Adjust **Axial Section Plane (Z)** to reveal the interior. Move the slider all the way to the right to turn the cut off.

## Repository layout

- [index.html](index.html) redirects the GitHub Pages homepage to the manual and provides a fallback link.
- [apps/web/index.html](apps/web/index.html) contains the QDD-64 manual and its 3D viewer.
- [AGENTS.md](AGENTS.md) directs contributors to the communication standard at the start of each task.
- [Communication standard](docs/development/COMMUNICATION-STANDARD.md) defines how work is handed off, verified, and accepted.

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
