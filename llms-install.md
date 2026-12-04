# Install 3ds Max MCP (instructions for AI agents)

3ds Max MCP is a free MCP server that lets AI assistants work with Autodesk 3ds Max 2022–2027 on a Windows PC. Website: https://aecomcps.com/max.
Made by AECO MCPs (SHMH-MCPs), not affiliated with the software's maker.

You are an AI agent with a terminal on the person's Windows 10 or 11 PC (Claude Code, Codex, Cursor, Gemini CLI, Cline …).
Install it for them like this. No administrator rights are needed; do not run it elevated or as another Windows account.

## 1. Install (PowerShell)

```powershell
$ProgressPreference = "SilentlyContinue"
$setup = "$env:TEMP\MaxMcp-Setup.exe"
Invoke-WebRequest "https://github.com/SHMH-MCPs/max-mcp-releases/releases/latest/download/MaxMcp-Setup.exe" -OutFile $setup
$p = Start-Process $setup -ArgumentList "/quiet" -NoNewWindow -PassThru -RedirectStandardOutput "$env:TEMP\MaxMcp-Setup.out.txt"
$null = $p.Handle; $p.WaitForExit(); "Exit code: $($p.ExitCode)"   # 0 = installed
# What setup did (UTF-8, or the PC's ANSI code page; shared read: a helper may still hold the file)
$s = [IO.File]::Open("$env:TEMP\MaxMcp-Setup.out.txt", "Open", "Read", "ReadWrite"); $b = [byte[]]::new($s.Length); $null = $s.Read($b, 0, $b.Length); $s.Close()
$t = try { [Text.UTF8Encoding]::new($false, $true).GetString($b) } catch { [Text.Encoding]::GetEncoding((Get-Culture).TextInfo.ANSICodePage).GetString($b) }
$t -split "`r?`n" | Select-Object -Last 30

# Only if setup said this PC is not signed in: the person signs in once (Microsoft, Google or GitHub)
Start-Process "$env:APPDATA\MCPs\MaxMcp\bin\max-mcp.exe" -ArgumentList "--login --gui"
```

- The download is the official setup from GitHub (https://github.com/SHMH-MCPs/max-mcp-releases/releases/latest/download/MaxMcp-Setup.exe); it verifies what it downloads against the release's SHA256SUMS.txt.
- Run the lines as they are: setup leaves helper programs running, so `Start-Process -Wait` would never return.
- Exit code 0: installed. Anything else: show the person the output and stop.
- Setup connects the AI assistants it finds on this PC (Claude Code, Claude Desktop, Cline, Cursor, VS Code, Windsurf, Gemini CLI, Codex) to 3ds Max MCP.
- 3ds Max loads the plug-in at its next start: restart 3ds Max if it is open.

## 2. Sign in

If setup says the PC is already signed in, skip this. Otherwise the sign-in command opens a window: the person signs in
once with Microsoft, Google or GitHub. Until then the tools answer that the PC is not signed in. Do not type credentials
for them.

## 3. Restart

- The Claude app: quit it from its icon by the clock and open it again (closing the window is not enough).
- Claude Code, Cursor, VS Code and the others: start a new session or reload the window.
- Then ask the assistant, for example: "What can you do with 3ds Max MCP?"

## ChatGPT and claude.ai in the browser

They cannot install anything on a PC. After the install and sign-in, the person can switch Cloud AI access on (`max-mcp.exe --cloud on`)
and add the connector `https://aecomcps.com/mcp/max` once: claude.ai › Settings › Connectors › Add custom connector; ChatGPT ›
Settings › Apps & Connectors › Advanced settings › Developer mode › Create. The program must stay open on the PC.

## Uninstall

Windows Settings › Apps › 3ds Max MCP › Uninstall.
