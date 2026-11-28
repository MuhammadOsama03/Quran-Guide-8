# Quran Guide 8
Personal offline Android reader. Keep the repository private because the included book carries copyright restrictions.

Upload all files (including hidden .github directory) to a private GitHub repository. Open Actions > Build Android APK > Run workflow. After a successful build, download the QuranGuide8 artifact, unzip it and install app-release.apk on Android. The workflow uses Flutter's default debug signing for the release build; it is intended for personal sideloading, not Play Store publication.

Local alternative: run `flutter create --platforms=android --org org.personal --project-name quran_guide_8 .`, `flutter pub get`, then `flutter build apk --release`.

Build and device testing are pending. Default Flutter launcher icon is used.
