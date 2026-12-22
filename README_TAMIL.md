# Skywall AI Business Hub – Android APK Source

## தற்போதைய Build
- App: Skywall AI Business Hub
- Version: 1.0.0 (Debug build)
- Language: Tamil + English (existing V7 HTML interface)
- Platform: Android WebView wrapper
- Data: இந்த build-இல் data Android app-இன் local WebView storage-ல் இருக்கும்.
- Cloud sync / automatic WhatsApp sending / Make.com connection இன்னும் இணைக்கப்படவில்லை.

## Android APK உருவாக்குவது (Android mobile மட்டும்)
1. GitHub-ல் புதிய repository உருவாக்கவும்: `Skywall-AI-Business-Hub`.
2. இந்த ZIP-இன் உள்ளடக்கங்களை repository root-க்கு upload செய்யவும். `.github/workflows/build-apk.yml` உட்பட எல்லா files-ஐயும் upload செய்ய வேண்டும்.
3. Commit changes செய்யவும்.
4. Repository → Actions → `Build Skywall Android APK` திறக்கவும்.
5. `Run workflow` அழுத்தவும்.
6. Build முடிந்ததும் workflow run-இன் கீழே உள்ள Artifacts பகுதியில் `Skywall-AI-Business-Hub-debug-apk` பதிவிறக்கவும்.
7. ZIP-ஐ extract செய்து `app-debug.apk`-ஐ Android-ல் install செய்யவும்.

## முக்கியம்
- இது Debug APK; Play Store release signing செய்யப்படவில்லை.
- தற்போதைய HTML app localStorage-ஐப் பயன்படுத்துகிறது. App data clear/uninstall செய்தால் data இழக்கலாம். Backup வசதியைப் பயன்படுத்தவும்.
- இந்த project-ல் Google Services/Firebase plugin சேர்க்கப்படவில்லை; எனவே முன்பு ஏற்பட்ட `processDebugGoogleServices` build error-ஐத் தவிர்க்கிறது.
- APK build வெற்றி பெற்ற பிறகே install செய்யக்கூடிய APK கிடைக்கும்.
