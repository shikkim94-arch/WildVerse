# Build WILDVERSE APK using only your phone

You can use GitHub Actions in your phone browser to build the APK in the cloud. You do not need Android Studio installed on your phone.

1. Create/sign in to a GitHub account at https://github.com.
2. In GitHub, create a new repository named `WILDVERSE` (a public repository is simplest for a first build).
3. On the repository page, choose **Add file → Upload files**.
4. Extract this ZIP on your phone, then upload the contents of the extracted `WILDVERSE_Android_Project` folder. Make sure `.github/workflows/build-apk.yml` is included. If your file manager hides dot-folders, enable showing hidden files or use GitHub's web editor to create the workflow file from this project.
5. Commit the files to the `main` branch.
6. Open the repository's **Actions** tab. Select **Build WILDVERSE APK**, then **Run workflow** if it has not started automatically.
7. Wait for the workflow to finish successfully. Open the completed run and download the **WILDVERSE-debug-apk** artifact.
8. Extract the downloaded artifact ZIP. It contains `app-debug.apk`. Tap it to install, allowing installs from your browser/file manager if Android asks.

Notes:
- GitHub may require account verification and its interface can be awkward on a phone.
- This creates a debug/test APK, not a Play Store release.
- The current game prototype downloads its Three.js engine from the internet, so gameplay requires an internet connection.
- The game is an early 3D prototype, not a complete Palworld-scale game.
