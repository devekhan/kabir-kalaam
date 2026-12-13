HOW TO GET YOUR APK (no coding)
1. Make a free account at github.com and create a new repository (Private is fine).
2. Click "uploading an existing file" and drag in everything from this unzipped folder (www, package.json, capacitor.config.json, README.txt).
3. The build file must live at .github/workflows/build.yml. If the .github folder did not upload, click Add file > Create new file, type .github/workflows/build.yml as the name, and paste the text of build.yml from this zip. Then commit.
4. Open the Actions tab. Wait about 5 minutes for "Build Android APK" to finish (green tick).
5. Open that run, scroll to Artifacts, download kabir-kalaam-apk, unzip it, and copy app-debug.apk to your phone.
6. Install it (allow "install unknown apps" when asked).
