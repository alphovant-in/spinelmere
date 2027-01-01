# Spinelmere for Windows | Gitleaks, Trivy, Semgrep and mcp-audit in one GUI

Scan a project folder or ZIP before you ship. Spinelmere is a free, local-first Windows desktop app that combines four open-source security scanners and native launch checks in one antivirus-style interface. Choose your project, install missing engines from the dashboard and review one report without configuring each CLI separately.

[Download Spinelmere v1.1.5 for Windows x64](https://github.com/alphovant-in/spinelmere/releases/tag/v1.1.5) · [All releases](https://github.com/alphovant-in/spinelmere/releases)

## All-in-One Checks Included

| Tool or feature | What you can check or create |
| --- | --- |
| Gitleaks | Secret scanning for exposed credentials and API keys |
| Trivy | Dependency and vulnerability scanning, plus deployment misconfiguration checks |
| Semgrep | Static code analysis (SAST) with local rules and optional online rule packs |
| mcp-audit | MCP security checks for supported AI agent configurations |
| Launch Hygiene | Localhost links, debug statements, placeholder text and your own list of words |
| Asset and Web Readiness | Large assets, missing site metadata and optional authorized header, cookie and DNS checks |
| Safe configuration generators | A blank-value `.env.example` from detected key names and security header templates for review |
| Offline PDF Audit Certificates | A shareable score summary, plus separate detailed PDF and JSON reports |

**One installer, on-demand engines.** Spinelmere does not bundle external scanner binaries. Use the dashboard to download official open-source engines into `%LOCALAPPDATA%\Spinelmere\engines\` or select a trusted tools folder. Python-based tools require Python. Optional npm audit requires Node.js. Native checks work without those tools.

Built-in project checks and report exports run locally. Windows Security may send samples to Microsoft according to your Windows settings. The nine-stage report shows which checks ran. Review skipped checks, compare findings by folder and complete the manual launch checklist before sharing results.

Version 1.1.5 flags explicit demo titles and sample contact links in HTML. It withholds a perfect score for these launch reminders and names incomplete checks separately. Review the grouped report before deploying. You can also check Windows installers and APK files for hashes and available signature information. Informational and uncertain matches do not reduce the score. Detailed PDFs group repeated findings and list coverage gaps. A score cannot guarantee that a project is safe to launch.

## Verify the download

Save both files from the same release to one folder. Open PowerShell in that folder and run the following commands.

```powershell
$file = 'Spinelmere-Setup-1.1.5-x64.exe'
$expected = ((Get-Content -LiteralPath "$file.sha256" -Raw).Trim() -split '\s+')[0]
$actual = (Get-FileHash -LiteralPath $file -Algorithm SHA256).Hash
if ($expected -notmatch '^[0-9a-fA-F]{64}$' -or $actual -ne $expected) {
    throw 'Checksum mismatch. Do not run this installer.'
}
"SHA-256 matched $actual"
```

The expected SHA-256 for v1.1.5 is `e2715ca69fcd6f98261935364c0b7e6d67fb46deaf12e6a0695091625e309c20`.

This installer is **unsigned**. Windows SmartScreen may display **More info → Run anyway**. Only proceed if you trust the release source and the checksum matches. A matching checksum verifies file integrity, not publisher identity.

## Start a review

1. Open Spinelmere and select a project folder or ZIP.
2. Use the built-in checks or download missing engines from the dashboard. Use only trusted engine folders.
3. Leave web fields blank for local checks. Only check sites you are authorized to review.
4. Start the scan. Use **View report** to review the results and **Download PDF** to save them. Full reports may include internal paths.

## Network and updates

Scheduled app checks contact Alphovant and GitHub every ten days while the app is running. Manage them under **Settings > General > Spinelmere updates**. Engine updates are separate. Downloads, web checks, online rule sets, dependency audits and optional AI explanations use network access. For offline use, disable automatic and online options, skip downloads and use cached tools.

## License

This repository uses the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE) for attribution. Spinelmere v1.1.5 includes LICENSE, NOTICE and THIRD_PARTY_LICENSES.md beside Spinelmere.exe and in About. The Electron application JavaScript is inspectable in app.asar.

[Apache License 2.0](LICENSE) · [Third-party notices](THIRD_PARTY_LICENSES.md)
