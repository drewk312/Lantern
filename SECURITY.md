# Security

## Only install official releases

Download Lantern only from this repository's [Releases page](https://github.com/drewk312/Lantern/releases). Mirrors, re-uploads and "modded" copies are not Lantern and may be unsafe: a KOReader plugin runs with full access to your e-reader.

## Verify your download

Each release lists the SHA-256 checksum of `lantern.koplugin.zip`, and attaches it as `lantern.koplugin.zip.sha256`. To check a download on a computer:

- **Windows (PowerShell):** `Get-FileHash .\lantern.koplugin.zip -Algorithm SHA256`
- **macOS / Linux:** `shasum -a 256 lantern.koplugin.zip`

The result must match the checksum in the release notes exactly. If it doesn't, delete the file and download it again from the Releases page.

## Keep your keys private

Your TorBox key (`extensions/lantern/torbox.key`) and your search server address (`server.txt`) belong to you. Never post them in issues, screenshots or attachments.

## Reporting a problem

If you think you've found a security issue, don't open a public issue with the details. Open an issue that only says you have a security report, and I'll get in touch.
