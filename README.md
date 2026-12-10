# MiniSérie+

Appli de séries courtes en français (épisodes verticaux, déblocage par pub AdMob avec récompense).

- `index.html` : l'appli (séries chargées depuis Firebase, collection `miniserie_series`)
- `admin.html` : page admin pour publier les séries (connexion Firebase)
- `confidentialite.html` : politique de confidentialité (lien à mettre dans le Play Store)
- `.github/workflows/apk.yml` : construit l'APK à chaque push → Releases « apk-latest »
- `app-ads.txt` : à placer à la racine du site du développeur (pour AdMob)

Pubs : dans `index.html`, `ADMOB.test` est sur `true` (pubs de test). Mettre `false` seulement pour la vraie publication.
