# Development workflow
- Keep the existing Kotlin/Jetpack Compose app and screen flow unless a change is explicitly agreed with the product owner.
- Start from the latest main and work on a focused branch. Make small, descriptive commits. Open a pull request and review automated checks before merging.
- Before delivery run the Android build, unit tests and lint. Verify the affected UI/behavior; automated tests do not replace a physical device check.
- Do not commit APKs, signing keys, local user data, credentials, build outputs or dependency caches. Preserve existing app data and package/signature compatibility; never recommend uninstalling the original to fix an update without a backup.
- The CI debug APK is a disposable test artifact. Stable releases need a separately managed signing key and verified update compatibility.
