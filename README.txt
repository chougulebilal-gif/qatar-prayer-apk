QATAR PRAYER TIMES - APK BUILD (no installs needed on your PC)

1. Create a free account at github.com and make a new repository (any name).
2. Upload ALL files and folders from this zip to it (including the hidden
   .github folder). On the repo page: Add file > Upload files. If the web
   uploader skips .github, create the file .github/workflows/build-apk.yml
   by hand (Add file > Create new file) and paste the contents of it.
3. Open the Actions tab. "Build APK" runs by itself (about 5 minutes).
4. Open the finished run, download "qatar-prayer-times-apk", unzip it.
5. Send app-debug.apk to your Android phone, open it, and allow
   "install unknown apps" when asked.

Notes: this is a debug APK for personal use (not for Play Store). The app
needs internet to load its font; the prayer times are calculated on the phone.
To change the app, edit www/index.html and push again.
