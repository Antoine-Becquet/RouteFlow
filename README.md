# RouteFlow Pro

Application Android en Kotlin / Jetpack Compose d'optimisation et de planification de tournées, pensée pour le téléphone **et** **Android Auto**, avec contraintes horaires, priorités, favoris et guidage vers une application de navigation externe.

## Fonctionnalités principales

- **Gestion de tournée** : ajout, édition et suivi des arrêts (`À faire` / `Terminé`) avec Room Database.
- **Optimisation de l'itinéraire** : réorganisation des arrêts selon les priorités et créneaux horaires (`OptimizationService`, API Gemini `gemini-2.5-flash`).
- **Calcul de tracé routier** : récupération de l'itinéraire réel via l'API publique [OSRM](https://router.project-osrm.org/) (`router.project-osrm.org`).
- **Intégration Android Auto** :
  - Liste des arrêts à faire / terminés (`TourListScreen`)
  - Carte des arrêts restants (`TourMapScreen`, template `MAP_TEMPLATES`)
  - Fiche détaillée d'arrêt avec lecture vocale TTS (`StopDetailScreen`)
  - Adresses favorites et recherche d'adresse par saisie ou dictée (`FavoritesAndSearchCarScreens`)
  - Outils de réoptimisation (`CarToolsScreen`)
  - Lancement de la navigation GPS externe via intent `geo:` (`CarNavigationHelper`)

## Stack technique

- **Langage** : Kotlin `2.2.10` / AGP `9.1.1` (compileSdk `36`, minSdk `24`)
- **UI** : Jetpack Compose, Material 3, Navigation Compose
- **Android Auto** : `androidx.car.app` (`MyCarAppService`, catégorie `POI`)
- **Persistance** : Room `2.7.0` (KSP) & DataStore Preferences
- **Réseau** : OkHttp, Retrofit `2.12.0`, Moshi `1.15.2`
- **Autres** : CameraX, Play Services Location, Coroutines, Robolectric & Roborazzi

## Configuration

1. Copier `.env.example` et renseigner la clé API requise (`GEMINI_API_KEY`) via votre configuration locale / plugin Secrets Gradle.
2. Ouvrir le projet dans Android Studio.
3. Lancer une synchronisation Gradle puis compiler (`debug` ou `release`).

> [!NOTE]
> Pour un build `release`, les variables d'environnement `KEYSTORE_PATH`, `STORE_PASSWORD` et `KEY_PASSWORD` doivent être définies.

## Licence

Distribué sous licence [MIT](LICENSE).
