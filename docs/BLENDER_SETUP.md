# Blender MCP setup

This guide prepares the AI Command Center for a **local Blender connection**. The GitHub repository does not itself run Blender, and an Android phone cannot host the local Blender MCP server.

## What you can do from Android now

1. Keep this repository as the home for scripts, shot lists, scene plans and exported assets.
2. Do not paste API keys, passwords, or private tokens into GitHub.
3. When you have access to a Windows, macOS or Linux computer, install Blender 4.2+ and Node.js 24+.
4. Then install and register the local MCP server using the steps below.

## Computer setup (when available)

The supported local server package is `fnf-blender-mcp`. It runs on the computer that has Blender installed. Use the package's current published version from the npm registry configured on that computer; do not copy a server executable from this repository.

### Windows PowerShell

First locate the Blender executable. A typical path looks like:

```powershell
C:\Program Files\Blender Foundation\Blender 4.5\blender.exe
```

Then run (replace the example Blender path with the actual path):

```powershell
$blenderDir = Join-Path $env:LOCALAPPDATA 'Higgsfield/blender-mcp'
$registry = npm.cmd config get registry
$version = npm.cmd view fnf-blender-mcp@latest version --registry=$registry
if ($LASTEXITCODE -or !$version) { throw "Could not resolve the Blender MCP version" }
npm.cmd install --prefix $blenderDir --registry=$registry --no-audit --no-fund --ignore-scripts --save-exact "fnf-blender-mcp@$version"
$blenderCli = Join-Path $blenderDir 'node_modules/fnf-blender-mcp/dist/cli.js'
node $blenderCli doctor --blender 'C:/Program Files/Blender Foundation/Blender 4.5/blender.exe'
node $blenderCli config --blender 'C:/Program Files/Blender Foundation/Blender 4.5/blender.exe' --format json
```

The final command prints the local MCP configuration. Register that configuration in the local MCP client you actually use, then refresh/restart that client. Do not add a guessed configuration to this website or to GitHub Pages: the server must run on the computer alongside Blender.

### Visible Blender window (optional)

For live control of an existing Blender window, the local MCP package must be version 0.3.1 or newer. Install/enable its **FNF Live** add-on in Blender Preferences → Add-ons, then in the intended 3D Viewport open **N → FNF Live → Start Live**. Only attach to the window you intend to control. Setup does not authorize editing any existing project.

## Current limitations

- Android can edit this repository, but it cannot run desktop Blender or its local MCP server.
- GitHub Pages can host the web dashboard, but it cannot directly control a Blender process on your computer.
- Keep this workflow free-first. Check any third-party generation or rendering costs before approving them.
- The local Blender connection has not yet been installed or verified. Do not treat this guide as proof of a working connection.
