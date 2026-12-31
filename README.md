# Spinelmere for Windows

[Download Spinelmere v1.1.2 for Windows x64](https://github.com/alphovant-in/spinelmere/releases/tag/v1.1.2) · [All releases](https://github.com/alphovant-in/spinelmere/releases)

Spinelmere reviews a project folder or ZIP before launch. Nine stages cover source code, dependencies, AI agent configuration, optional website checks, launch hygiene and web assets. Review findings by severity and folder, complete a manual checklist and export PDF or JSON reports. The score reflects the checks that ran. Review skipped stages before making a launch decision.

## Verify the download

Save both files from the same release to one folder. Open PowerShell in that folder and run the following commands.

```powershell
$file = 'Spinelmere-Setup-1.1.2-x64.exe'
$expected = ((Get-Content -LiteralPath "$file.sha256" -Raw).Trim() -split '\s+')[0]
$actual = (Get-FileHash -LiteralPath $file -Algorithm SHA256).Hash
if ($expected -notmatch '^[0-9a-fA-F]{64}$' -or $actual -ne $expected) {
    throw 'Checksum mismatch. Do not run this installer.'
}
"SHA-256 matched $actual"
```

The expected SHA-256 for v1.1.2 is `ffe20b17bee33e67a6447993d6a5cc3ee4faf89ff6ca4a2cdc107ea3c95fc133`.

This installer is **unsigned**. Windows SmartScreen may display **More info → Run anyway**. Only proceed if you trust the release source and the checksum matches. A matching checksum verifies file integrity, not publisher identity.

## Start a review

1. Open Spinelmere and select a project folder or ZIP.
2. Use the built-in checks or download missing engines from the dashboard. Use only trusted engine folders.
3. Leave web fields blank for local checks. Only check sites you are authorized to review.
4. Start the scan. Use **View report** to review the results and **Download PDF** to save them. Full reports may include internal paths.

## Network and updates

Scheduled app checks contact Alphovant and GitHub every ten days while the app is running. Manage them under **Settings → Spinelmere updates**. Engine updates are separate. Downloads, web checks, online rule sets, dependency audits and optional AI explanations use network access. For offline use, disable automatic and online options, skip downloads and use cached tools.

## License

This repository uses the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE) for attribution. The original v1.1.2 Windows installer retains its bundled MIT license. Its Electron application JavaScript is inspectable in app.asar.

[Apache License 2.0](LICENSE) · [Third-party notices](THIRD_PARTY_LICENSES.md)
