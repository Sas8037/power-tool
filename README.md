# Power Tool

Power Tool is a project for browser-based mechanical design inspection. Its first app, the **QDD-64 Actuator Web CAD Manual**, lets you explore a modular hollow-shaft actuator in 3D.

## Current capabilities

- Drag the 3D model to orbit the assembly.
- In **Pro CAD Inspection**, move the **Exploded View** slider to separate the subassemblies.
- Adjust **Axial Section Plane (Z)** to reveal the interior. Move the slider all the way to the right to turn the cut off.

## Repository layout

The repository contains this README and [apps/web/index.html](apps/web/index.html), the single HTML file for the manual and its viewer.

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

The preview is served only on your machine. The GitHub repository publishes the source, and public site hosting requires a separate deployment.
