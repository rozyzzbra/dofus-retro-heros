# Mode héros et interfaces « façon Abrak » pour Dofus Retro (StarLoco + client 1.50)

Ce dépôt rassemble ce qui a été ajouté à un serveur **StarLoco** et au **client Dofus Retro 1.50** pour retrouver le confort d'Abrak :
mode héros dans une seule fenêtre, coffre partagé, fenêtre de forgemagie, autopilote, etc.

Il ne contient **que les fichiers modifiés ou ajoutés**, pas un serveur ni un client complet.
Les donjons, cartes et PNJ de contenu ne sont pas inclus.

> **Vous utilisez Claude ?** Ouvrez ce dossier avec Claude Code : il lira [CLAUDE.md](CLAUDE.md),
> qui lui explique comment tout intégrer dans votre propre serveur et votre client.

## Ce qu'il y a dedans

| Fonction | En jeu |
|---|---|
| **Mode héros** | Couronne au-dessus du chat (ou `/heros`) → fenêtre « Mes héros » : créer, connecter, grouper jusqu'à 16 persos (8 par combat). Touche **W** pour changer de perso ; en combat la fenêtre suit le perso dont c'est le tour. Héros connectés **sans fenêtre** (`.connecter Nom`). |
| Options des héros | Drops et kamas envoyés au maître, XP, tours automatiques, pierre d'âme auto, soins partagés |
| **Coffre des héros** | Coffre commun à tous les persos du même PC (icône dans l'inventaire ou touche **X**) |
| Équipes | Enregistrer des équipes de héros et les relancer d'un clic |
| **Forgemagie** | Fenêtre de forgemagie améliorée (banque de runes, jets), commandes `.runes`, `.jets`, `.rune` |
| **Autopilote** | Potions 2 / 7 / 30 jours ; Maj + clic sur la carte du monde → le perso traverse les cartes tout seul |
| Apparat | Objets d'apparat du client 1.50 |
| Restat | Remise à zéro gratuite des caractéristiques et sorts |
| Raccourcis | Raccourcis d'objets gardés après un redémarrage |
| Divers | Potion de couleurs, classeur de cartes, paquets à ouvrir, sélection multiple Ctrl+Maj dans les échanges, connexion automatique depuis le launcher |

## Organisation

| Dossier | Contenu |
|---|---|
| `serveur/src/` | Fichiers Java modifiés ou ajoutés, par rapport à [StarLoco-Game](https://github.com/StarLoco/StarLoco-Game) commit `b3db1ef` |
| `serveur/donnees/` | Fichiers `abrak-*.txt` à poser à côté de `game.jar` |
| `serveur/scripts/` | Script Lua des commandes admin |
| `serveur/sql/` | Lignes à ajouter en base (potions d'autopilotage) |
| `client/src/` | Sources ActionScript modifiées ou ajoutées, par rapport à [retro-client](https://github.com/emkagari/retro-client) (voir `client/BASE.txt`) |
| `web/` | `heros.html` et `fm.html` (pages web de pilotage), `launcher150.html` |
| `scripts/launcher150.py` | Launcher local (port 8084) : lance les fenêtres, crée comptes et héros |
| `docs/` | Liste des fonctions reprises d'Abrak et commandes console |

Ports utilisés : jeu 5555, connexion 450, **API héros/forgemagie 8082**, launcher 8084.
