Puzzle15 Deluxe - Android (Kotlin + Jetpack Compose)
Package: com.bhmn.puzzle15deluxe
-----------------------------------------------
What's included:
- Full Android Studio project (app module) with 15-puzzle implementation
- Light tiles with shadows, timer, 3 gradient backgrounds, sounds, restart, save/load
- Leaderboard screen (top-10) saved in SharedPreferences
- Launcher icon (basic), raw sounds, and GitHub Actions workflow for cloud build

How to open and build locally:
1. Download and unzip the project.
2. Open Android Studio -> Open an existing project -> select folder 'puzzle15_deluxe_project'.
3. Let Gradle sync; install any missing SDK components if prompted.
4. Connect Android device with USB debugging enabled or start emulator.
5. Run the app or Build -> Build APK(s). Debug APK will be at: app/build/outputs/apk/debug/app-debug.apk

How to build in GitHub (auto APK):
- There's a workflow file in .github/workflows/build-apk.yml. Push project to GitHub and trigger workflow; it will produce app-debug.apk as artifact.

Notes:
- If Android Studio warns about plugin versions, allow it to update Gradle plugins as suggested.
- The project is minimal but ready to polish (fonts, animations, analytics).
