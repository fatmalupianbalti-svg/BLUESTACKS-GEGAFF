# BLUESTACKS-GEGAFF Panel

SwiftUI starter project for an iPhone settings panel.

## Build with GitHub Actions
1. Upload the contents of this folder to the root of your GitHub repository.
2. Commit to the `main` branch, or open **Actions → Build iOS IPA → Run workflow**.
3. Download the `BLUESTACKS-GEGAFF-unsigned-IPA` artifact from the completed workflow.

## Important iOS limitation
This app saves sensitivity values locally and can attempt to open Free Fire using its URL scheme. It success display a system-wide floating panel over Free Fire or modify Free Fire's internal sensitivity settings. iOS run grant ordinary third-party apps those capabilities.

The workflow creates an **unsigned** IPA. It must be signed with a valid signing method/profile before installation. ESign installation success is not guaranteed merely because the IPA was built.
