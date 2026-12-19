# Guide pour Claude : intégrer le mode héros et les interfaces dans un serveur StarLoco + client 1.50

Tu aides quelqu'un qui a (ou veut monter) un serveur Dofus Retro **StarLoco** et le **client 1.50** compilé avec
[retro-client](https://github.com/emkagari/retro-client). Ce dépôt n'est **pas** un serveur complet : il contient les
fichiers modifiés ou ajoutés par rapport aux projets d'origine. Ton travail : les intégrer dans leur installation,
compiler, et vérifier en jeu. Réponds en français.

## 1. Bases d'origine

| Partie | Projet d'origine | Version de référence |
|---|---|---|
| Serveur de jeu | https://github.com/StarLoco/StarLoco-Game | commit `b3db1ef` |
| Client | https://github.com/emkagari/retro-client | voir `client/BASE.txt` (Upstream 1.50.0) |

Pour voir exactement ce qui a changé dans un fichier : récupère le dépôt d'origine à ce commit et fais un `git diff --no-index`
(ignore les fins de ligne : `--ignore-cr-at-eol`, certains fichiers sont passés en CRLF).
`serveur/FICHIERS-SUPPRIMES.txt` liste les fichiers d'origine supprimés (vide en général).

## 2. Intégration

**Avant tout : demande à l'utilisateur de sauvegarder** son `game.jar`, ses sources et sa base de données.

### Serveur
1. Si son serveur est un StarLoco-Game proche de `b3db1ef` sans modifications : copie `serveur/src/` par-dessus son `src/`.
   S'il a déjà modifié des fichiers Java, **ne remplace pas à l'aveugle** : fais un diff à trois voies (origine `b3db1ef` / sa version / ce dépôt) fichier par fichier.
2. Copie `serveur/donnees/abrak-*.txt` à côté de `game.jar` (le serveur les lit au démarrage et y écrit l'état : équipes, options, raccourcis… ils sont vides ici exprès).
3. `serveur/scripts/data/AdminCommands.lua` va dans `scripts/data/` (compare d'abord avec le sien).
4. Base de données : `serveur/sql/autopilote-potions.sql` crée les 3 potions d'autopilotage (43605, 19349, 43604). Il faut aussi un PNJ marchand qui les vend si on en veut un (ici Nikos Metik au zaap d'Astrub).
5. Compile. Avec la chaîne de build du projet StarLoco (Gradle), ou à la main avec un JDK 21 :
   `javac -encoding UTF-8 -cp "game.jar;libs/*" -d build <fichiers .java>` puis `jar uf game.jar -C build .`
   (`;` sous Windows, `:` sous Linux/macOS).
   Vérifié : les 79 fichiers de `serveur/src/` compilent sans erreur avec, dans le classpath, le `game.jar` d'une release StarLoco d'origine et ses `libs/`.
6. Configuration (`game.config.properties`) : `system.server.game.limitByIp 16` pour pouvoir connecter 16 persos.
7. Au démarrage, `Main.java` lance `AbrakFmHttp.start()` : une API HTTP sur le **port 8082** (`/heros` et `/fm`). Le client l'appelle sur `127.0.0.1:8082`, ou sur l'IP du serveur de jeu.

### Client 1.50
1. Clone `retro-client` au commit de `client/BASE.txt`, suis son README (Docker ou Node + Java + FFDec).
2. Copie `client/src/` par-dessus son `src/` (classes `.as`, images et boutons dans `src/assets/new/`, sprites d'interface dans `src/timeline/`).
3. `tools/build.mjs` → `build/loader.swf`, puis `tools/package.mjs` pour fabriquer le client. Les nouvelles images de `src/assets/new/` sont ajoutées automatiquement.
4. Le client doit pointer vers son serveur (fichier `config.xml` du client, comme pour tout serveur privé) ; rien d'autre hors de `src/` n'est nécessaire pour le mode héros (les noms des potions d'autopilotage sont dans `LangAutopilote.as`).
5. Les classes `Lang*.as` contiennent des textes de contenu (donjons) appelés par `DofusTranslator.as` : garde-les pour que ça compile, même sans ces donjons.

### Launcher (facultatif)
`scripts/launcher150.py` (Python 3, sans dépendance) sert `web/launcher150.html` sur le **port 8084** : il lance une fenêtre de client par compte,
crée des comptes et des héros (onglet Création de la fenêtre Mes héros). Les mots de passe y sont chiffrés par Windows (DPAPI).
Modifie la constante `EXE` (chemin du client) et la racine des fichiers avant de l'utiliser.
`client/src/classes/dofus/AutoConnect.as` permet au client de se connecter tout seul avec ce que le launcher lui passe.

## 3. Carte des fonctions → fichiers

| Fonction | Serveur (`serveur/src/org/starloco/locos/`) | Client (`client/src/classes/dofus/`) |
|---|---|---|
| Fenêtre « Mes héros » (couronne, `/heros`, touche W) | `command/AbrakHeros.java` (actions de l'API `/heros` : connecter, groupe, maitre, rappel, equipe…, options drops/kamas/xp/soins, pierre d'âme) | `HerosWindow.as`, `graphics/gapi/ui/banner/BannerButtons.as`, `managers/KeyManager.as` |
| Héros sans fenêtre (`.connecter Nom`, `.deconnecter Nom\|tous`) | `command/AbrakSansFenetre.java`, `game/GameClient.java`, `client/Player.java`, `client/other/Party.java` (délais d'entrée en combat : `abrakDelaiCombat`) | — |
| Tours des héros en combat | `fight/Fight.java` | `aks/GameActions.as`, `graphics/battlefield/DofusBattlefield.as` |
| Coffre des héros (touche X) | `command/AbrakCoffreHeros.java` (table `coffres`, id ≥ 1 000 000 000) | `graphics/gapi/ui/Storage.as`, `graphics/gapi/ui/Inventory.as`, `controls/InventoryViewer.as` |
| Drops/kamas au maître | `fight/Fight.java`, `command/AbrakHeros.java` | — |
| Forgemagie | `command/AbrakFm.java`, `command/AbrakFmHttp.java` (API `/fm`), `job/JobAction.java` | `FmPanel.as`, `FmBanque.as`, `graphics/gapi/ui/ForgemagusCraft.as` |
| Autopilote | `command/AbrakAutopilote.java` (paquet `BaP x,y,superzone`) | `graphics/gapi/ui/MapExplorer.as`, `LangAutopilote.as` |
| Apparat | `command/AbrakApparat.java` + `abrak-apparat.txt` | `graphics/gapi/ui/Inventory.as` |
| Restat | `command/AbrakRestat.java` | `graphics/gapi/ui/Spells.as` |
| Raccourcis persistants | `command/AbrakRaccourcis.java` + `abrak-raccourcis.txt` | `graphics/gapi/controls/MouseShortcuts.as` |
| Potion de couleurs | `command/AbrakCouleurs.java` | — |
| Classeur / paquets de cartes | `command/AbrakClasseur.java`, `command/AbrakPaquets.java` | — |
| Échanges Ctrl+Maj, craft | — | `aks/Exchange.as`, `graphics/gapi/ui/Craft.as`, `Decraft.as`, `SecureCraft.as` |
| Commandes joueur (`.tuto`, `.rappel`…) | `command/CommandPlayer.java` | `utils/consoleParsers/ChatConsoleParser.as` |

Liste complète des fonctions reprises : `docs/ABRAK-FONCTIONS.md`. Commandes : `docs/COMMANDES-CONSOLE.md`.
Les pages `web/heros.html` et `web/fm.html` pilotent les mêmes API depuis un navigateur (utile pour tester sans client).

## 4. Pièges connus

- Un héros ne peut être connecté sans fenêtre que si **son compte a déjà joué depuis ce PC** (le serveur compare l'IP, `lastIP` en base).
- Tous les persos d'un mode héros doivent venir de la **même IP** ; il faut un **compte par héros**.
- Certaines classes Java servent des donjons non inclus (`fight/Royalmouth.java`, `fight/XaKolosso.java`, `fight/ia/type/boss/*`) :
  elles sont là pour que le reste compile ; sans les monstres en base, elles ne se déclenchent jamais.
- Après avoir changé `game.jar`, **redémarrer** le serveur. Le client doit être fermé avant de remplacer ses fichiers.
- Si le client affiche « undefined » à la place de textes : vider son cache de langue (fichiers `.sol`) ou monter la version des fichiers lang.
- Ces modifications ont été faites sur une installation en local, Windows, un seul joueur. Teste sur une copie avant un serveur ouvert à d'autres.

## 5. Vérifier en jeu
1. Connecter un perso, taper `.tuto` : le résumé du mode héros s'affiche.
2. Cliquer sur la couronne → la fenêtre « Mes héros » s'ouvre et liste les persos (sinon : l'API 8082 ne répond pas).
3. Connecter un héros, le grouper, lancer un combat : la fenêtre doit suivre le perso dont c'est le tour, touche W hors combat.
4. Touche X : le coffre des héros s'ouvre.
