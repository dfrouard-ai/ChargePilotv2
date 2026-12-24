# ChargePilot Android 2.0

Application Android native légère basée sur une WebView, avec l'interface ChargePilot intégrée dans `app/src/main/assets/index.html`.

## Fonctionnement
- Géolocalisation uniquement lorsque l'application est ouverte (aucune permission de localisation en arrière-plan).
- Autorisations Android de localisation demandées au premier usage.
- Interface HTML embarquée : l'application ne dépend pas de GitHub Pages pour afficher ChargePilot.
- Les données de bornes et les fonds de carte nécessitent une connexion Internet.

## Générer l'APK avec GitHub Actions
1. Décompresser ce dossier et envoyer **tout son contenu** à la racine du dépôt GitHub `ChargePilotv2` (en conservant le dossier caché `.github`).
2. Ouvrir l'onglet **Actions** du dépôt.
3. Lancer **Build ChargePilot APK** avec **Run workflow**, ou attendre la compilation déclenchée par un push sur `main`.
4. Ouvrir l'exécution terminée avec une coche verte.
5. Dans **Artifacts**, télécharger `ChargePilot-APK-debug`, puis extraire `app-debug.apk`.
6. Ouvrir l'APK sur le téléphone Android et autoriser l'installation si Android le demande.

Le workflow installe explicitement `platform-tools`, `platforms;android-35` et `build-tools;35.0.0` via l'action officielle de configuration Android. Il ne lance pas `sdkmanager` manuellement.

## Compilation locale
Projet Gradle Kotlin DSL, Android Gradle Plugin 8.7.3, Gradle 8.9, Java 17, compileSdk 35.
