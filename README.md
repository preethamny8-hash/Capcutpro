# FireCut Pro (starter native Android project)

This is a Kotlin Android starter project using AndroidX Media3 Transformer.
It is intentionally a starter, not a full CapCut clone.

## Build from an Android phone for free

1. Download and extract this ZIP.
2. Create a GitHub account or sign in.
3. Create a new public repository named `FireCutPro`.
4. Upload the extracted project files and folders to the repository (keep the folder structure).
5. Open the repository's **Actions** tab.
6. Select **Build FireCut Pro APK** and tap **Run workflow**. Alternatively, pushing files to `main` starts the workflow.
7. When the run finishes, open it and download the `FireCutPro-debug-apk` artifact.
8. Extract the artifact ZIP, then open `app-debug.apk` on your Android phone and install it. If Android asks, allow installation for the browser/file manager you used.

## Build limitations

- The project imports a video using Android's document picker.
- It exports MP4 using Media3 Transformer.
- Rotation is included as an export effect.
- Grayscale and sepia are currently UI selections only; they are not yet applied during export.
- Preview playback, exact trim/split, audio tracks, text overlays, transitions, and multi-track editing are not implemented in this starter.
- The GitHub Actions workflow creates a debug APK for testing, not a Play Store release.

## Technical notes

- Requires JDK 17 and Android SDK 35 to build.
- Gradle plugin 8.7.3, Kotlin 2.0.21, Media3 1.5.1.
- If Gradle reports an SDK/license issue, use the Actions build workflow rather than trying to compile locally on the phone.
