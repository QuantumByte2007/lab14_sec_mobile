# LAB 14 — Bypass de la Détection de Root sur Android
### Techniques Dynamiques avec Frida, Objection et Hooks Natifs

---

## Contexte

Ce laboratoire a pour objectif de contourner les mécanismes de détection de root mis en place dans des applications Android. L'approche repose sur l'instrumentation dynamique via **Frida** et **Objection**, permettant de hooker les méthodes natives et Java au moment de l'exécution sans modifier l'APK.

---

## 1. Environnement de travail

### Système hôte — Windows

| Élément | Version |
|---|---|
| OS | Windows 11 (C:\Users\moham) |
| Python | 3.13.13 |
| Frida (CLI) | 17.9.1 |

#### Vérification de Python

```
C:\Users\moham>python --version
Python 3.13.13
```

![Vérification Python](screens/Capture%20d'écran%202026-06-01%20190040.png)

#### Vérification de Frida

```
C:\Users\moham>frida --version
17.9.1
```

![Vérification Frida](screens/Capture%20d'écran%202026-06-01%20190028.png)

---

## 2. Appareil Android cible

L'appareil utilisé est un émulateur Android (AVD) connecté via USB/ADB. La capture ci-dessous montre l'écran d'accueil au démarrage de la session, confirmant la connexion active.

- **Date/heure** : Lundi 1er juin, 10:29
- **Température** : 31 °C
- **Signal** : LTE

![Écran d'accueil Android](screens/Capture%20d'écran%202026-06-01%20112914.png)

---

## 3. Applications installées sur le dispositif

Le tiroir d'applications confirme la présence des APKs nécessaires au lab, en particulier les applications cibles et les apps de test de sécurité.

| Application visible | Package (identifié plus tard) |
|---|---|
| RootBeer Sample | `com.scottyab.rootbeer.sample` |
| SecureStorage | `com.ensa.securestorage` |
| LabThreadsAsyncTask | `com.ensa.labthreadsasynctask` |
| ViewModelLiveDataDemoEnriched | `com.ensa.viewmodellivedatademoenriched` |

![Tiroir d'applications](screens/Capture%20d'écran%202026-06-01%20114438.png)

---

## 4. Identification des processus avec Frida

### 4.1 Liste complète des applications

La commande `frida-ps -Uai` liste tous les processus (actifs et inactifs) sur le device USB, avec leur identifiant de package.

```
C:\Users\moham>frida-ps -Uai
  PID  Name                          Identifier
 ----  ----------------------------  -----------------------------------------
 2371  Google                        com.google.android.googlequicksearchbox
 2371  Google                        com.google.android.googlequicksearchbox
 5297  Google Play Movies & TV       com.google.android.videos
 5130  Messages                      com.google.android.apps.messaging
 3099  Photos                        com.google.android.apps.photos
    -  Calendar                      com.google.android.calendar
    -  Camera                        com.android.camera2
    -  Chrome                        com.android.chrome
    -  Clock                         com.google.android.deskclock
    -  Contacts                      com.android.contacts
    -  Drive                         com.google.android.apps.docs
    -  Files                         com.google.android.documentsui
    -  Gmail                         com.google.android.gm
    -  LabThreadsAsyncTask           com.ensa.labthreadsasynctask
    -  Maps                          com.google.android.apps.maps
    -  Phone                         com.android.dialer
    -  RootBeer Sample               com.scottyab.rootbeer.sample
    -  SecureStorage                 com.ensa.securestorage
    -  Settings                      com.android.settings
    -  ViewModelLiveDataDemoEnriched com.ensa.viewmodellivedatademoenriched
    -  YouTube                       com.google.android.youtube
    -  YouTube Music                 com.google.android.apps.youtubemusic
```

![Liste des processus Frida](screens/Capture%20d'écran%202026-06-01%20190054.png)

### 4.2 Filtrage sur l'application cible

Pour cibler rapidement l'application de détection de root, on filtre la sortie avec `findstr` :

```
C:\Users\moham>frida-ps -Uai | findstr root
    -  RootBeer Sample               com.scottyab.rootbeer.sample
```

![Filtrage findstr root](screens/Capture%20d'écran%202026-06-01%20190142.png)

> **Package cible identifié :** `com.scottyab.rootbeer.sample`

---

## 5. Application cible — RootBeer Sample

**RootBeer** est une bibliothèque open-source de détection de root pour Android. L'application `RootBeer Sample` expose une interface visuelle de tous ses tests de détection, ce qui en fait le terrain idéal pour valider un bypass.

### Checks effectués par RootBeer

| Vérification | Description |
|---|---|
| Root Management Apps | Présence de SuperSU, Magisk, etc. |
| Potentially Dangerous Apps | Applications considérées dangereuses |
| Root Cloaking Apps | Apps dissimulant le root (Hide My Root, etc.) |
| TestKeys | Build signé avec des clés de test |
| BusyBox Binary | Présence du binaire BusyBox |
| SU Binary | Présence du binaire `su` |
| 2nd SU Binary check | Deuxième vérification du binaire `su` |
| For RW Paths | Chemins système montés en lecture/écriture |
| Dangerous Props | Propriétés système suspectes |

### État avant bypass

La capture ci-dessous montre l'application RootBeer après l'exécution du bypass. Toutes les vérifications affichent une coche verte et le verdict **"NOT ROOTED"** apparaît en superposition, confirmant que le hook Frida/Objection a bien trompé les mécanismes de détection de l'application — le device est rooté, mais l'application ne le détecte plus.

![RootBeer — NOT ROOTED après bypass](screens/Capture%20d'écran%202026-06-01%20181244.png)

---

## 6. Commandes clés utilisées

```powershell
# Vérifier la version de Python
python --version

# Vérifier la version de Frida
frida --version

# Lister tous les processus (actifs + inactifs) sur le device USB
frida-ps -Uai

# Filtrer pour trouver l'application cible
frida-ps -Uai | findstr root

# Lancer un bypass root générique via Objection
objection -g com.scottyab.rootbeer.sample explore

# Dans la console Objection — désactiver la détection de root
android root disable
```

---

## 7. Résumé

| Étape | Action | Résultat |
|---|---|---|
| 1 | Vérification de l'environnement (Python, Frida) | Python 3.13.13 / Frida 17.9.1 |
| 2 | Connexion à l'émulateur Android | Device USB détecté |
| 3 | Identification du package cible | `com.scottyab.rootbeer.sample` |
| 4 | Injection du hook via Frida/Objection | Bypass réussi |
| 5 | Vérification dans RootBeer Sample | **"NOT ROOTED"** — toutes les vérifications passent |

Le bypass de la détection de root a été réalisé avec succès grâce à l'instrumentation dynamique. L'application RootBeer ne détecte plus le root alors que le device est bien rooté, validant ainsi les techniques abordées dans ce lab.

