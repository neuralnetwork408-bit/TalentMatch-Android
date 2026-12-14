# TalentMatch AI 2.0 Android
Native Java WebView wrapper for https://neuralnetwork408-bit.github.io/TalentMatch-AI-2.0/ . Internet required. The website remains the source of recruitment functionality. TXT file chooser, navigation and reload are supported. CSV export should be performed in the external browser; browser and app storage are separate. Demo data only; do not upload real resumes. No native AI or backend.

## GitHub build
Create a separate repository TalentMatch-Android. Upload the extracted project contents to main, including the hidden .github/workflows/android.yml file (create it manually via Add file if omitted). In Actions select Build Android APK > Run workflow > main. After a successful run download TalentMatch-Android-APK under Artifacts, unzip and transfer app-debug.apk to your Android phone. Permit installation from the chosen trusted file manager if prompted. This is a debug APK, not a Play Store release. No APK has been compiled or tested in the preparation environment.

## Local build
Use Android Studio with JDK 17, Android SDK 35 and Gradle 8.9 (or installed Gradle 8.9: gradle :app:assembleDebug). No Gradle wrapper is included. Test navigation, TXT selection, resume screening, saved jobs, recruiter pipeline, offline error and back navigation on a real device. Verify the website is live first.
