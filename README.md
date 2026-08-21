# Bookworm releases

Public home for [Bookworm](https://github.com/nickdacuite/Bookworm) (private source) release artifacts:

- **Releases** → signed APKs. Install the latest from the Releases page.
- **version.json** → the manifest the installed app polls to offer in-app updates.

## Publishing a new version

1. Bump `versionCode` / `versionName` in the app, build `assembleRelease`, verify the signature with `apksigner`.
2. Create a release here (`vX.Y.Z`) and attach `app-release.apk`.
3. Update `version.json` (`versionCode`, `versionName`, `notes`) and push — installed apps show the update banner on their next check.
