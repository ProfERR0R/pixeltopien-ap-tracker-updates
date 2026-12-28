# Pixeltopien AP Tracker – Updates

Dieses Repo enthält nur die signierte Update-Datei `update.bin` für den eingebauten Updater des Pixeltopien AP Tracker (Android).

- `update.bin` liegt im Branch `main` und wird von der App von `https://raw.githubusercontent.com/ProfERR0R/pixeltopien-ap-tracker-updates/main/update.bin` geladen.
- Die App prüft die RSA-SHA256-Signatur mit dem eingebauten Zertifikat (gleicher Schlüssel wie die APK) und übernimmt die enthaltenen Web-Dateien (Oberfläche, Laufzeit-Bundle, Logik-Fixes), ohne die APK neu zu installieren.
- Die Signatur wird mit dem privaten Schlüssel der App erzeugt: `node android-app/build/build_update.mjs --version <Version> --notes "<Text>" --files <Dateien aus android-app/web/>`.
- Bei gleicher Version meldet die App „Alles aktuell“; nur eine höhere Version wird installiert.
