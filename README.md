# JPS DÉCOUVERTE MANIEMA — Projet Android

Ce projet contient la version web intégrée de l’application et sa configuration Capacitor pour générer une application Android.

## État
- Application web autonome intégrée dans `www/index.html`.
- Configuration Capacitor Android.
- La compilation APK doit encore être exécutée dans GitHub Actions ou dans un environnement Android.
- Le mécanisme réel de mise à jour APK doit être relié à une publication GitHub Releases et testé après la première compilation.

## Identifiants
- Nom : JPS DÉCOUVERTE MANIEMA
- App ID : `cd.lugozi.jpsdecouvertemaniema`
- Version initiale du projet : 1.0.0

## Compilation locale (si environnement configuré)
```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

L’APK debug se trouvera normalement dans `android/app/build/outputs/apk/debug/app-debug.apk`.

## Important
Ce ZIP est un projet source, pas un APK installable. Le fichier APK n’existe qu’après une compilation réussie.
