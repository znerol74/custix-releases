# custix-releases

Public release artifacts for [custix.ai](https://custix.ai) — anonymization desktop tool for AT/DE lawyers.

The source code lives in a private repo. **This repo only hosts binaries** so that the Tauri Updater inside installed custix apps can fetch updates without authentication.

## Downloads

Latest version: see the [Releases](../../releases) tab.

Direct links (always latest):

- **Windows MSI (de-DE)**: https://github.com/znerol74/custix-releases/releases/latest/download/custix_0.1.0_x64_de-DE.msi
- **Windows MSI (en-US)**: https://github.com/znerol74/custix-releases/releases/latest/download/custix_0.1.0_x64_en-US.msi

(Replace `0.1.0` with the latest version number from the Releases tab.)

For a stable "latest" URL that auto-updates the version number, use GitHub's `latest` redirect plus the version-less filename — but since Tauri bundles MSIs with the version baked in, the website at custix.ai dynamically resolves the latest tag and rewrites the URL.

## Updater manifest

The Tauri Updater inside the desktop app polls:

```
https://github.com/znerol74/custix-releases/releases/latest/download/latest.json
```

This file describes the latest version, the signed MSI URL, and the minisign signature. Installed clients verify the signature against the pubkey baked into the app before installing an update.

## License

The MSI installer is © 2026 custix.ai. All rights reserved.
