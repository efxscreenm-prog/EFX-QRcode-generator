EFX QR — PROJET ANDROID À COMPILER AUTOMATIQUEMENT SUR GITHUB

Ce projet crée une application Android installable qui ouvre le site EFX QR dans une WebView.
Adresse intégrée : https://efxscreenm-prog.github.io/EFX-QRcode-generator/

FONCTIONS PRÉVUES
- Icône Android utilisant le logo officiel EFX QR fourni.
- Écran de démarrage clair aux couleurs EFX QR.
- Ouverture du site dans l'application.
- Prise en charge des sélecteurs de fichiers pour les téléversements.
- Prise en charge des téléchargements via le gestionnaire Android.
- Bouton Retour Android pour revenir dans les pages du site.

COMMENT OBTENIR L'APK SANS ANDROID STUDIO
1. Crée un dépôt GitHub vide nommé EFX-QR-Android (ou utilise un dépôt existant dédié).
2. Décompresse ce ZIP sur ton ordinateur.
3. Téléverse TOUS les fichiers et dossiers de ce projet à la racine du dépôt GitHub.
4. Dans le dépôt, ouvre l'onglet Actions.
5. Sélectionne « Build EFX QR APK » puis « Run workflow » si le workflow ne s'est pas lancé automatiquement.
6. Attends que le travail passe au vert.
7. Ouvre le travail terminé, puis télécharge l'artefact « EFX-QR-APK ».
8. Décompresse l'artefact : app-debug.apk est le fichier à installer sur Android.

À SAVOIR
- L'APK généré est un APK debug signé automatiquement par Gradle : il est installable pour les tests et l'usage direct, mais ce n'est pas une version de publication Play Store signée avec une clé de production.
- Le site et ses données Supabase restent hébergés comme avant. Cette application ne modifie ni la base Supabase ni le site.
- Le logo officiel est utilisé pour l'icône et l'écran de démarrage. Le logo affiché dans les pages du site dépend également de la version HTML publiée sur GitHub Pages.
