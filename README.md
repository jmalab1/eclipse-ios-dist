# Eclipse Client distribution (SideStore source)

This public repository only hosts the SideStore / AltStore source and the unsigned IPA for the unofficial Eclipse Client. The source code lives in the private repository `jmalab1/eclipse-ios`.

## Add to SideStore

1. Open SideStore → **Sources** → **+**
2. Paste this URL:

```
https://raw.githubusercontent.com/jmalab1/eclipse-ios-dist/main/source.json
```

3. Open the **Eclipse Client (unofficial)** source and tap **Get** next to **Eclipse Client**.
4. SideStore signs the IPA with your own Apple ID and installs it.

## Direct IPA download

`https://github.com/jmalab1/eclipse-ios-dist/releases/latest/download/EclipseClient-unsigned.ipa`

## Notes

- Builds are unsigned arm64 `iphoneos` Release builds produced by GitHub Actions in `jmalab1/eclipse-ios` (`.github/workflows/ios.yml`, job "Unsigned IPA (SideStore / AltStore)").
- iOS 17.0 or later. No special entitlements beyond background audio.
- Personal-use project. Not affiliated with or endorsed by Eclipse Music.
