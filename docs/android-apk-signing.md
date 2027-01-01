# Android APK release signing

The APK workflow builds a **release-signed** APK. The keystore is deliberately not stored in Git.

Required GitHub Actions repository secrets:
- `ANDROID_KEYSTORE_B64` — Base64 content of the JKS file (single line).
- `ANDROID_KEYSTORE_PASSWORD` — keystore password.
- `ANDROID_KEY_ALIAS` — key alias.
- `ANDROID_KEY_PASSWORD` — private-key password.

For the generated Flade test keystore:
- Alias: `flade-upload`
- File: `flade-upload.jks`

To create the Base64 value locally:
- Linux: `base64 -w 0 flade-upload.jks`
- macOS: `base64 < flade-upload.jks | tr -d '\\n'`
- PowerShell: `[Convert]::ToBase64String([IO.File]::ReadAllBytes("flade-upload.jks"))`

Add the four values in GitHub → Settings → Secrets and variables → Actions → New repository secret.
Never commit the JKS file, its password, or its Base64 contents.

This is a self-managed signing key. It proves APK integrity and keeps the signer consistent across updates, but does not guarantee a Play Protect reputation or remove Play Protect warnings.
