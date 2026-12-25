# Yawmak updates

Update files for the Yawmak Android app only: `update.json` and the APK
published as base64 parts (`yawmak-*.apk.b64.part1`, `.part2`).
The app downloads the parts, decodes them, verifies the SHA-256 in
`update.json`, and opens the Android installer. No source code here.
