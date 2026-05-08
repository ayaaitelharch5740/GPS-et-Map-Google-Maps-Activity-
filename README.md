# Lab Android – Google Maps & Géolocalisation

## Objectif

- Afficher une Google Map dans une application Android
- Demander la permission de localisation à l'exécution
- Écouter les changements de position (Network / GPS)
- Ajouter un marker à chaque nouvelle position
- Afficher une boîte de dialogue si le GPS est désactivé
- Zoomer automatiquement sur la position actuelle

---

## Prérequis

- Android Studio (dernière version)
- Un compte Google Cloud Platform
- Un appareil physique ou un émulateur avec Google Play Services

---

## Structure du projet

```
app/
├── src/main/
│   ├── java/.../MapsActivity.java
│   ├── res/
│   │   ├── layout/activity_maps.xml
│   │   └── values/google_maps_api.xml
│   └── AndroidManifest.xml
└── build.gradle
```

---

## Partie 1 — Création du projet

### Étape 1 — Nouveau projet Android Studio
- Ouvrir Android Studio → **New Project**
- Choisir le template **Google Maps Activity**
- Cliquer **Next** puis **Finish**

### Étape 2 — Structure générée
Après génération, le projet contient :
- `MapsActivity.java` — activité principale
- `activity_maps.xml` — layout avec le fragment carte
- `google_maps_api.xml` — emplacement de la clé API
- Dépendances Gradle Maps déjà incluses

>  **Checkpoint** : le projet compile (la carte ne s'affiche pas encore sans clé API).

---

## Partie 2 — Clé Google Maps API

### Étape 3 — Générer la clé
1. Ouvrir `res/values/google_maps_api.xml`
2. Copier le lien de génération présent dans le commentaire
3. Ouvrir ce lien dans un navigateur
4. Créer ou sélectionner un projet **Google Cloud**
5. Activer **Maps SDK for Android**
6. Créer une **API Key**

### Étape 4 — Placer la clé dans le projet
Dans `google_maps_api.xml`, remplacer la valeur placeholder par votre clé :

```xml
<string name="google_maps_key" ...>VOTRE_CLE_ICI</string>
```

>  **Checkpoint** : lancer l'app → la carte s'affiche correctement.

---

## Partie 3 — Permissions

### Étape 5 — Permissions dans `AndroidManifest.xml`
Ajouter les deux permissions suivantes :

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.INTERNET" />
```

### Pourquoi une permission runtime est aussi nécessaire ?
Depuis Android 6+, les permissions déclarées dans le Manifest ne suffisent pas.  
Il faut également les demander à l'exécution, sinon `requestLocationUpdates()` lève une `SecurityException`.

---

## Partie 4 — Boîte de dialogue GPS (`buildAlertMessageNoGps`)

### Étape 6 — Ajouter la méthode dans `MapsActivity`
Créer la méthode `buildAlertMessageNoGps()` qui :
- Affiche un `AlertDialog` non annulable
- Bouton **Yes** → ouvre les paramètres de localisation (`ACTION_LOCATION_SOURCE_SETTINGS`)
- Bouton **No** → ferme la boîte

> Cette méthode est appelée depuis `onProviderDisabled()` du `LocationListener`.

---

## Partie 5 — Implémentation de `onMapReady()`

### Étape 7 — Logique principale
Dans `onMapReady()`, implémenter les actions suivantes dans l'ordre :

1. Récupérer le `LocationManager` via `getSystemService()`
2. Vérifier la permission runtime avec `ActivityCompat.checkSelfPermission()`
3. **Si accordée** → appeler `requestLocationUpdates()` avec `NETWORK_PROVIDER`
4. Dans le callback `onLocationChanged()` :
   - Créer un `LatLng` avec latitude/longitude
   - Ajouter un marker sur la carte
   - Zoomer et centrer la caméra sur la position (`moveCamera` ou `animateCamera`)
5. Dans `onProviderDisabled()` → appeler `buildAlertMessageNoGps()`
6. **Si refusée** → appeler `requestPermissions()` avec le code `200`

### Différence `NETWORK_PROVIDER` vs `GPS_PROVIDER`

| Provider | Précision | Disponibilité |
|---|---|---|
| `NETWORK_PROVIDER` | Moyenne | Intérieur, rapide |
| `GPS_PROVIDER` | Haute | Extérieur, plus lent |

### Niveaux de zoom recommandés

| Zoom | Vue |
|---|---|
| 10 – 12 | Ville |
| 15 | Quartier / rue |
| 18 – 20 | Bâtiments |

---

## Partie 6 — Gestion du résultat de permission

### Étape 8 — `onRequestPermissionsResult()`
Surcharger cette méthode pour :
- Vérifier `requestCode == 200`
- Si accordée → rappeler `onMapReady(mMap)` pour démarrer le tracking
- Si refusée → afficher un `Toast` d'information

---

## Partie 7 — Optimisation (marker unique)

### Étape 9 — Un seul marker qui se déplace
Pour éviter l'accumulation de markers sur la carte :
- Déclarer une variable `private Marker currentMarker;`
- Dans `onLocationChanged()` : si `currentMarker == null`, créer le marker ; sinon appeler `currentMarker.setPosition(pos)`
- Utiliser `animateCamera()` pour une transition fluide

---

## Problèmes fréquents

| Problème | Cause probable | Solution |
|---|---|---|
| Carte blanche / "For development purposes only" | Clé API incorrecte ou Maps SDK non activé | Vérifier la clé et les restrictions dans Google Cloud |
| Aucun marker affiché | Permission refusée ou provider désactivé | Vérifier les logs et l'état de la localisation |
| Position ne change jamais en test | `minDistance` trop grande | Passer `minDistance` à `0` pour les tests |
| Dialog GPS ne s'affiche pas | `onProviderDisabled` non déclenché | Vérifier manuellement l'état du GPS au démarrage |

---

## Résumé des fichiers modifiés

| Fichier | Modifications |
|---|---|
| `AndroidManifest.xml` | Ajout des permissions localisation et internet |
| `google_maps_api.xml` | Insertion de la clé API Google Maps |
| `MapsActivity.java` | Implémentation complète : permissions, LocationListener, markers, zoom, dialog GPS |
