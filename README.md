# Castle Story — Mods (AntiFreeze & QoL)

Téléchargements officiels des mods **CastleStory ModAntiFreeze** (réduction des freezes)
et **CastleStory QoL** (confort de jeu) pour Castle Story (Steam), ainsi que du
**CastleStoryLauncher**, le gestionnaire de mods qui installe et met à jour tout seul.

> Ce dépôt ne contient que les téléchargements (onglet **Releases**). Il ne contient
> aucun fichier du jeu : les mods se chargent via BepInEx sans modifier les DLL originales.

## Installation (testeurs / joueurs)

1. **Prérequis — BepInEx 5 (x64)** : télécharge `BepInEx_win_x64_5.x.zip` depuis
   [les releases officielles BepInEx](https://github.com/BepInEx/BepInEx/releases),
   décompresse-le **à la racine du dossier du jeu**
   (ex. `C:\Program Files (x86)\Steam\steamapps\common\Castle Story`), puis lance le jeu
   une fois et quitte (BepInEx crée ses dossiers).
2. **Launcher** : télécharge `CastleStory-Launcher-Bundle.zip` dans la dernière
   [Release](../../releases), décompresse-le où tu veux, lance `CastleStoryLauncher.exe`.
3. C'est tout : au démarrage, le launcher télécharge/met à jour les mods automatiquement
   (empreinte SHA-256 vérifiée), puis « ▶ Lancer le jeu ».

Installation manuelle sans launcher : décompresse chaque zip de mod à la racine du dossier
du jeu (les fichiers se rangent dans `BepInEx\plugins\`).

## Canaux

- **Stable** (joueurs) : releases normales — par défaut.
- **Test** (testeurs invités) : pre-releases incluses — le bundle testeur est livré avec
  `launcher.settings.json` réglé sur `"channel": "test"`.

## Transparence testeurs

Certains builds de **test** peuvent proposer une option de télémétrie de performance
(désactivée par défaut) : si elle est activée dans le profil de test, seuls des rapports
de performance (FPS, hitches) et des specs machine grossières (CPU/GPU/RAM/OS) sont
envoyés — aucune donnée personnelle. Détails annoncés avec chaque build concerné.

## Signaler un problème / feedback

Passe par le serveur Discord de test, ou ouvre une issue ici avec ta version de mod
(affichée dans le launcher) et ce que tu faisais en jeu.
