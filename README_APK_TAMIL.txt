BATTING AH BOLLWING AH - Android APK Build Project

இந்த ZIP-ல் உள்ளவை:
- Cricket Scorer web app source
- Capacitor Android configuration
- GitHub Actions cloud APK build workflow

முக்கியம்:
இந்த ZIP மட்டும் APK கோப்பு அல்ல. இந்த சூழலில் Android SDK/Gradle build environment இல்லை; எனவே APK-ஐ இங்கே compile செய்து சோதிக்க முடியவில்லை.

Vivo மொபைலில் இருந்து APK உருவாக்கும் வழி:
1. GitHub account-ல் புதிய repository உருவாக்கவும்.
2. இந்த ZIP-ஐ extract செய்து உள்ளே உள்ள files-ஐ repository-க்கு upload செய்யவும்.
3. Repository-ல் Actions tab திறக்கவும்.
4. Build Android APK workflow தேர்வு செய்து Run workflow அழுத்தவும்.
5. Build முடிந்ததும் workflow run-ல் Artifacts பகுதியில் BATTING-AH-BOLLWING-AH-debug-apk download செய்யவும்.
6. ZIP-ஐ extract செய்து app-debug.apk-ஐ Vivo-வில் install செய்யவும்.

குறிப்பு: GitHub-ல் repository upload மற்றும் Actions இயக்கம் தேவை. Build வெற்றியடைந்தால் மட்டுமே APK கிடைக்கும். இது debug APK; Play Store release signing அல்ல.
