# ZARA AI Android starter

This is a starter native Android project, not a finished production assistant.

## Build
Open with Android Studio or push to GitHub and run the `Build ZARA APK` workflow.
The workflow uploads `app-debug.apk` as a downloadable artifact.

## Current starter capabilities
- Android speech-recognition prompt (requires device speech service and microphone permission)
- Launch YouTube, WhatsApp and Facebook using Android package launch intents
- Google web search and YouTube search URL
- WhatsApp message draft handoff; user must review and press Send
- One Android TextToSpeech output path in this starter, avoiding simultaneous browser + native playback

## Important limitations
- No Gemini API integration is included yet. Never put API keys in source code.
- WhatsApp sending is intentionally not automatic.
- Voice recognition depends on Android's installed speech-recognition service.
- App package names can vary by device/region; browser fallback is used when the app is not installed.
- This starter does not have always-listening/background microphone access.
- Test on the target Realme device before relying on it.
