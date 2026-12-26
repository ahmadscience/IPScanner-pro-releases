# IPScanner.Pro releases

Downloads of [IPScanner.Pro](https://ipscanner.pro), a local-first IP scanner for
Windows x64 and Macs with Apple silicon. The source is not in this repository.

**[Download the newest release](https://github.com/ahmadscience/ipscanner-pro-releases/releases/latest)**,
or use [ipscanner.pro/download](https://ipscanner.pro/download), which lists the
same files. If there is no release here, none has been published yet.

## Before you open a file

The current builds are not signed by a certificate authority or notarized by
Apple, so your computer warns you. Check the file first: its SHA-256 must match
the line in `SHA256SUMS.txt` on the same release.

```
certutil -hashfile <file> SHA256     (Windows)
shasum -a 256 <file>                 (macOS)
```

If it does not match, do not open it. Tell security@ipscanner.pro.

- **Windows**: choose *More info*, then *Run anyway*. The `.exe` is one file that
  unpacks itself for your user; the `.zip` runs from any folder. Neither needs
  administrator rights.
- **macOS**: after the first open is blocked, go to System Settings → Privacy &
  Security and choose *Open Anyway*, once.

Scan only networks you own or are authorized to scan. Problems and questions go
to support@ipscanner.pro.

## `release.json`

Every release carries `release.json`, which ipscanner.pro reads to list it:

```json
{
  "schemaVersion": 1,
  "version": "1.0.0",
  "stage": "rc.1",
  "tag": "v1.0.0-rc.1",
  "builtOn": "2026-12-26",
  "files": [
    {
      "name": "IPScanner.Pro-1.0.0-windows-x64-portable-rc.1-UNSIGNED.exe",
      "platform": "windows-x64",
      "kind": "portable-exe",
      "signing": "unsigned",
      "minimumOs": "Windows 10 version 2004 (x64)",
      "sizeBytes": 57671680,
      "sha256": "64 lowercase hex characters"
    }
  ]
}
```

| Field | Values |
| --- | --- |
| `stage` | `beta`, or `rc.1`, `rc.2`, … |
| `platform` | `windows-x64`, `macos-arm64` |
| `kind` | `portable-exe`, `portable-zip`, `dmg` |
| `signing` | `unsigned`, `ad-hoc`; later `authenticode-signed`, `developer-id-notarized` |

The newest one is always at
`https://github.com/ahmadscience/ipscanner-pro-releases/releases/latest/download/release.json`.
A changed meaning gets a new `schemaVersion`.
