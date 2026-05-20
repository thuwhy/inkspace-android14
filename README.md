# Inkspace Android 14/15 Compatibility

Modified Inkspace APK for Android 14/15 compatibility, specifically for 澎湃OS (PengPai OS).

## Changes Made

1. **Updated SDK Version**
   - `compileSdkVersion`: 33 → 34
   - `targetSdkVersion`: 33 → 34
   - `platformBuildVersionCode`: 33 → 34

2. **Added Android 13+ Permissions**
   - `READ_MEDIA_IMAGES`
   - `READ_MEDIA_VIDEO`
   - `POST_NOTIFICATIONS`

3. **Deprecated Old Permissions**
   - Added `maxSdkVersion="32"` to `WRITE_EXTERNAL_STORAGE` and `READ_EXTERNAL_STORAGE`
   - Added `maxSdkVersion="30"` to `BLUETOOTH` and `BLUETOOTH_ADMIN`
   - Added `BLUETOOTH_SCAN` and `BLUETOOTH_CONNECT` for Android 12+

## Files

- `Inkspace-modified-signed.apk` - Modified APK signed with debug key
- `AndroidManifest.xml` - Updated manifest with new permissions
- `apktool.yml` - APKTool configuration with updated targetSdkVersion

## Version

- Original: Inkspace 4.5.2.2
- Modified: 4.5.2.3 (Android 14/15 compatible)

## Build Instructions

```bash
# Decompile
apktool d Inkspace-4.5.2.2.apk -o apk-decompiled

# Modify files (AndroidManifest.xml, apktool.yml)

# Recompile
apktool b apk-decompiled -o Inkspace-modified-unsigned.apk

# Sign
keytool -genkeypair -alias inkspace-key -keyalg RSA -keysize 2048 -validity 10000 -keystore inkspace-release-key.jks
jarsigner -verbose -sigalg SHA256withRSA -digestalg SHA256 -keystore inkspace-release-key.jks Inkspace-modified-unsigned.apk inkspace-key
```

## License

This is a modified version of Wacom's Inkspace application for personal use only.

**Note:** This is for educational purposes. Please respect Wacom's copyright and terms of service.