# Lab — Localisation Android : GPS, API PHP et affichage Google Maps (Java)

**Auteur :** DOSSAH Yao Landry  
**Filière :** Génie CyberDéfense et Systèmes de Télécommunications Embarquées (GCDSTE)  
**Établissement :** ENSA Marrakech

---

## Contexte pédagogique

Ce laboratoire couvre une chaîne complète de géolocalisation mobile : une application Android capte les coordonnées GPS en temps réel, les transmet via Volley (HTTP POST) à un backend PHP hébergé sur XAMPP, qui les persiste dans une base MySQL. Une deuxième activité Google Maps récupère l'ensemble des positions stockées et les affiche sous forme de marqueurs sur la carte. L'ensemble fonctionne en réseau local (même Wi-Fi ou hotspot).

---

## Environnement

| Composant | Détail |
|-----------|--------|
| IDE Android | Android Studio |
| Langage Android | Java |
| Min SDK | API 24 |
| Backend | PHP 8+ (XAMPP/WAMP) |
| Base de données | MySQL — base `localisation` |
| Réseau HTTP | Volley 1.2.1 |
| Affichage carte | Google Maps SDK for Android |
| Identifiant appareil | `ANDROID_ID` (fallback IMEI) |
| Protocole | HTTP cleartext (réseau local TP) |

---

## Architecture globale

```
┌─────────────────────────────────┐        Wi-Fi / Hotspot
│         Android (client)        │ ─────────────────────────────────┐
│                                 │                                   │
│  MainActivity                   │  POST lat/lon/date/imei           │
│  └── GPS (LocationManager)  ────┼──────────────────────────────►   │
│                                 │  createPosition.php               │
│  MapsActivity                   │                                   │
│  └── Google Maps            ◄───┼──────────────────────────────     │
│       └── markers               │  GET positions (JSON)             │
│                                 │  showPositions.php                │
└─────────────────────────────────┘                                   │
                                                                       │
                                          ┌────────────────────────┐  │
                                          │   Serveur PHP (XAMPP)  │◄─┘
                                          │                        │
                                          │  localisation/         │
                                          │  ├── createPosition.php│
                                          │  ├── showPositions.php │
                                          │  ├── classe/           │
                                          │  ├── connexion/        │
                                          │  ├── dao/              │
                                          │  └── service/          │
                                          │          │             │
                                          │          ▼             │
                                          │   MySQL: `position`    │
                                          └────────────────────────┘
```

---

## Architecture du backend PHP

```
localisation/
├── classe/
│   └── Position.php          ← modèle objet (id, latitude, longitude, date, imei)
├── connexion/
│   └── Connexion.php         ← connexion PDO MySQL (AES256, ERRMODE_EXCEPTION)
├── dao/
│   └── IDao.php              ← interface CRUD (create, update, delete, getById, getAll)
├── service/
│   └── PositionService.php   ← implémentation IDao (INSERT + SELECT via requêtes préparées)
├── createPosition.php        ← endpoint POST : reçoit Android, insère en base
└── showPositions.php         ← endpoint POST : retourne toutes les positions en JSON
```

---

## Architecture du projet Android

```
Localisation/
├── app/src/main/
│   ├── java/.../
│   │   ├── MainActivity.java     ← GPS + Volley POST vers createPosition.php
│   │   └── MapsActivity.java     ← Volley POST vers showPositions.php + markers
│   ├── res/
│   │   ├── layout/
│   │   │   ├── activity_main.xml     ← TextView lat/lon + bouton Map
│   │   │   └── activity_maps.xml     ← SupportMapFragment
│   │   └── values/
│   │       ├── strings.xml           ← messages provider/localisation
│   │       └── google_maps_api.xml   ← clé API Maps
│   └── AndroidManifest.xml
└── build.gradle
```

---

## Flux de données complet

```
[Appareil Android]
      |
      | GPS fix (latitude, longitude, altitude, accuracy)
      ↓
onLocationChanged(location)
      |
      ├── Affichage dans tvLat / tvLon
      ├── Toast message (lat, lon, alt, précision)
      └── addPosition(lat, lon)
              |
              | Volley StringRequest POST
              | params: latitude, longitude, date, imei
              ↓
[createPosition.php]
      |
      ├── Validation des paramètres POST
      ├── new PositionService() → create(new Position(...))
      │       └── INSERT INTO position(latitude, longitude, date, imei)
      └── Réponse JSON : {"ok": true, "ip": "192.168.x.x"}

[Bouton "Afficher Map"]
      |
      ↓
MapsActivity → onMapReady() → setUpMap()
      |
      | Volley JsonObjectRequest POST
      ↓
[showPositions.php]
      |
      └── SELECT * FROM position → JSON {"positions": [...]}
              |
              ↓
      Parcours du tableau JSON
      └── mMap.addMarker(LatLng(lat, lon)) pour chaque position
```

---

## Partie 1 — Base de données MySQL

La base `localisation` est créée dans phpMyAdmin (XAMPP). La table `position` stocke chaque coordonnée envoyée par un appareil Android :

```sql
CREATE TABLE `position` (
  `id`        int(11)      NOT NULL PRIMARY KEY AUTO_INCREMENT,
  `latitude`  double       NOT NULL,
  `longitude` double       NOT NULL,
  `date`      datetime     NOT NULL,
  `imei`      varchar(20)  NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;
```

**Résultat observé :** `SELECT * FROM position;` retourne zéro ligne avant tout envoi Android. Après le premier fix GPS transmis, une ligne apparaît avec les coordonnées, la date au format `YYYY-MM-DD HH:mm:ss` et l'`ANDROID_ID` de l'appareil.

---

## Partie 2 — Backend PHP

### Modèle et couche d'accès

`Position.php` encapsule les cinq champs de la table (id, latitude, longitude, date, imei) avec getters/setters. `Connexion.php` ouvre une connexion PDO avec `ERRMODE_EXCEPTION` activé — sans cette option, les erreurs SQL passent silencieusement.

`IDao.php` définit le contrat CRUD (create, update, delete, getById, getAll). `PositionService` l'implémente avec des requêtes préparées (placeholders `?`) pour éviter toute injection SQL.

### Endpoints

**`createPosition.php`** — vérifie que la méthode est POST, lit les quatre paramètres (`latitude`, `longitude`, `date`, `imei`), appelle `PositionService::create()` et renvoie :

```json
{"ok": true, "ip": "192.168.43.xxx"}
```

Le champ `ip` correspond à `$_SERVER['REMOTE_ADDR']` — utile pour le debug réseau. En cas de paramètre manquant, la réponse est `400` avec le détail de l'erreur.

**`showPositions.php`** — appelle `PositionService::getAll()` et sérialise le résultat :

```json
{
  "positions": [
    {"id":"1","latitude":"33.589","longitude":"-7.603","date":"2025-06-01 14:23:11","imei":"a1b2c3d4"},
    {"id":"2","latitude":"33.591","longitude":"-7.601","date":"2025-06-01 14:25:33","imei":"a1b2c3d4"}
  ]
}
```

**Résultat observé :** un test Postman en POST sur `showPositions.php` retourne le tableau JSON complet des positions insérées. L'ajout de `header('Content-Type: application/json')` est indispensable pour que Volley interprète la réponse correctement.

---

## Partie 3 — Android : MainActivity (GPS + Volley)

### Permissions

Quatre permissions sont déclarées dans le manifest :

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
```

Le trafic HTTP cleartext est autorisé via `android:usesCleartextTraffic="true"` dans le nœud `<application>` — nécessaire pour joindre le serveur XAMPP en `http://`.

### Localisation GPS

`LocationManager` est configuré avec `GPS_PROVIDER`, un intervalle de 60 secondes et une distance minimale de 150 mètres. À chaque `onLocationChanged`, les coordonnées sont affichées dans les `TextView` et transmises au serveur.

### Identifiant appareil

Sur Android récent, `TelephonyManager.getDeviceId()` est restreint. La stratégie retenue : utiliser `Settings.Secure.ANDROID_ID` en priorité (stable, pas de permission supplémentaire), avec fallback sur l'IMEI si la permission `READ_PHONE_STATE` est accordée.

### Envoi Volley

`addPosition()` construit un `StringRequest` POST avec quatre paramètres : `latitude`, `longitude`, `date` (formatée `yyyy-MM-dd HH:mm:ss` via `SimpleDateFormat`) et `imei`. La réponse JSON `{"ok": true}` confirme l'insertion.

**Résultat observé :** au premier lancement, le dialogue système de permission s'affiche. Après accord, le GPS commence à émettre des fixes. Sur émulateur, la position est injectée via *Extended Controls → Location*. Chaque fix déclenche un Toast et une insertion visible dans phpMyAdmin.

---

## Partie 4 — Android : MapsActivity (affichage des positions)

`MapsActivity` est créée depuis le template **Google Maps Activity**. La clé API est placée dans `google_maps_api.xml`. Dès que la carte est prête (`onMapReady`), `setUpMap()` envoie un `JsonObjectRequest` POST vers `showPositions.php`.

La réponse JSON est parsée : chaque objet du tableau `positions` donne lieu à un `MarkerOptions` positionné sur `LatLng(latitude, longitude)` et ajouté à la carte.

```
Réponse showPositions.php
        |
        ↓
JSONArray positions (N éléments)
        |
        └── pour chaque élément :
              lat = position.getDouble("latitude")
              lon = position.getDouble("longitude")
              mMap.addMarker(new MarkerOptions().position(new LatLng(lat, lon)))
```

**Résultat observé :** au lancement de `MapsActivity` avec deux positions en base, deux marqueurs apparaissent sur la carte aux coordonnées exactes enregistrées. La carte se charge correctement dès que la clé API est valide et que Maps SDK for Android est activé dans la Google Cloud Console.

---

## Erreurs fréquentes rencontrées

| Erreur | Cause | Solution |
|--------|-------|----------|
| `Connection refused` côté Volley | IP du serveur incorrecte ou PC/Android pas sur le même réseau | Vérifier l'IP locale du PC (`ipconfig`/`ip a`) et le hotspot commun |
| Carte blanche *"For development purposes only"* | Clé API invalide ou Maps SDK non activé | Vérifier la clé et activer Maps SDK for Android dans la Cloud Console |
| Aucune insertion en base | Paramètre POST manquant ou nom de champ incorrect | Tester `createPosition.php` avec Postman avant Android |
| Réponse Volley non parsée | `Content-Type` absent dans la réponse PHP | Ajouter `header('Content-Type: application/json')` en début de script |
| `SecurityException` sur GPS | Permission non vérifiée au runtime | Toujours appeler `checkSelfPermission` avant `requestLocationUpdates` |
| IMEI retourne `null` | API Android 10+ bloque `getDeviceId()` | Utiliser `ANDROID_ID` comme identifiant principal |
| Trafic HTTP bloqué | `usesCleartextTraffic` absent | Ajouter l'attribut dans `<application>` du manifest |

---

## Points clés retenus

- La séparation en couches (modèle / connexion / DAO / service / endpoint) rend le backend extensible : ajouter un endpoint `deletePosition.php` ne touche que la couche service.
- Les requêtes préparées PDO (placeholders `?`) sont indispensables dès qu'une valeur externe est injectée dans une requête SQL — la concaténation directe est une faille d'injection.
- `ANDROID_ID` est l'identifiant appareil recommandé sur Android 10+ ; l'IMEI est progressivement restreint par les politiques de confidentialité Google.
- `android:usesCleartextTraffic="true"` est acceptable en TP local mais doit être supprimé en production — toute API exposée sur Internet doit fonctionner en HTTPS.
- Le champ `ip` renvoyé par `createPosition.php` est utile en debug pour confirmer que la requête Volley atteint bien le serveur et identifier d'éventuels problèmes de NAT.
- La clé `google_maps_key` ne doit jamais être versionnée — ajouter `google_maps_api.xml` au `.gitignore` avant le premier commit.

---

*Lab réalisé dans le cadre du cours Développement Mobile — ENSA Marrakech, Filière GCDSTE*
