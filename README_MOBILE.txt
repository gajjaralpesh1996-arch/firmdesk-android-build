FIRMDESK — BUILD APK USING ONLY AN ANDROID PHONE

This kit does not contain a compiled APK. It contains the source ZIP and a GitHub Actions workflow that can compile it in the cloud.

YOU NEED
- A GitHub account (free account is sufficient for this workflow on a public repository).
- Chrome or another browser on your Android phone.
- Internet connection.

STEPS
1. Download and extract this kit on your phone.
2. In Chrome, open https://github.com and sign in.
3. Create a NEW PUBLIC repository named firmdesk-android-build. Do not add a README, license, or gitignore during creation.
4. Open the new repository. Choose Add file > Upload files.
5. Upload FirmDesk_Android_APK_Source.zip from the extracted kit and commit the upload to the main branch.
6. In the repository, choose Add file > Create new file.
7. In the filename box, enter exactly: .github/workflows/build-apk.yml
8. Open the build-apk.yml file from this kit in a text editor, copy all its contents, paste into GitHub's editor, then commit to main.
9. Open the repository's Actions tab. If GitHub asks to enable Actions, enable them.
10. Choose "Build FirmDesk Android APK" from the workflows list, tap Run workflow, select main, and tap the green Run workflow button.
11. Wait for the run to finish successfully. Open that completed run and find Artifacts.
12. Download the artifact named FirmDesk-debug-APK. It downloads as a ZIP; extract it on your phone to get app-debug.apk.
13. Tap app-debug.apk and follow Android's installation prompts. Only install APKs built from source you trust.

IMPORTANT
- GitHub Actions may take several minutes. If the run fails, open the run and read the first red error; share a screenshot for help.
- Keep the repository private if you do not want your app source visible, but check your GitHub Actions free-minute limits. Public repositories can expose the source to everyone.
- This is a debug APK, not a Play Store release APK.
- The app remains a prototype. Its source documentation says cloud login/database sync and automated WhatsApp/SMS/email delivery are not fully integrated or production-tested. Do not put real client tax, bank, identity, or other confidential documents into it until security is professionally tested.
- Never upload Supabase service-role keys, signing keystores, or passwords to GitHub.
