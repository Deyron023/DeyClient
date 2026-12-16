[![DeyClient pour Minecraft 1.21.1, aperçu du menu Baritone](Apercu.png)](https://deyron023.github.io/DeyClient/)

# DeyClient

**Pilotez Baritone dans Minecraft sans mémoriser les commandes.** Choisissez les blocs à miner, fixez une quantité ou indiquez une destination depuis le menu du jeu.

**[Télécharger DeyClient pour Minecraft 1.21.1](https://github.com/Deyron023/DeyClient/releases/download/v1.0.31/DeyClient-1.0.31-mc1.21.1.jar)** · [Site et guide](https://deyron023.github.io/DeyClient/) · [Notes de version et empreinte SHA-256](https://github.com/Deyron023/DeyClient/releases/tag/v1.0.31)

Mod JAR 1.0.31 · Minecraft 1.21.1 · NeoForge · Java 21 · Baritone 1.11.2 pour NeoForge

**En multijoueur**, certains serveurs interdisent les automatisations, les aides au combat ou les fonctions d’affichage de DeyClient. Vérifiez le règlement de votre serveur et utilisez uniquement les fonctions autorisées.

## Ouvrir le menu en jeu

1. Vérifiez que votre profil Minecraft 1.21.1 utilise NeoForge et Java 21.
2. Placez `DeyClient-1.0.31-mc1.21.1.jar` et le JAR de Baritone 1.11.2 pour NeoForge dans le dossier `mods` de ce profil. Le chemin par défaut est `.minecraft/mods/`.
3. Lancez une partie en solo et appuyez sur **Maj droite** pour ouvrir le menu de DeyClient.

[![Menu Baritone de DeyClient avec le choix des blocs, la quantité et les coordonnées de destination](Interface.png)](Interface.png)

Pour un premier essai, sélectionnez **Choisir blocs**, précisez une petite quantité puis cliquez sur **Mine**. Utilisez **Pause** pour suspendre la tâche, **Resume** pour la reprendre et **Stop** pour l’arrêter.

**STOP ALL** arrête Baritone, les tâches du Job Manager et les autres actions et automatisations en cours pilotées par DeyClient.

## Fonctions du mod

<details>
<summary><strong>Baritone · Miner, se déplacer, construire et récolter</strong></summary>

| Menu | Utilisation |
| --- | --- |
| Mine | Sélectionnez un ou plusieurs types de blocs à miner et la quantité voulue. La valeur `0` lance le minage sans limite de quantité. |
| Goto | Saisissez les coordonnées X, Y et Z. Baritone calcule le chemin et déplace votre personnage. |
| Follow Player | Choisissez un joueur connecté dans la liste pour le suivre sans saisir son pseudo. |
| Build | Lancez les fonctions de construction de Baritone depuis le menu. |
| AutoWood V2 | Sélectionnez les essences de bois et la quantité à récolter. La valeur `0` permet une récolte sans limite de quantité. |
| Farm V2 | Définissez un rayon autour de votre position ou d’un point enregistré. Baritone rejoint la ferme et replante les cultures, y compris les verrues du Nether. Utilisez **Start** et **Stop** pour contrôler la tâche. |

**Locate** recherche des structures avec la commande Minecraft `/locate`. Si cette commande est indisponible ou que vous n’y avez pas accès, le mod peut explorer le monde avec Baritone, examiner les chunks chargés et se diriger vers une structure probable. Cette détection peut produire de faux positifs.

Les structures recherchées comprennent les villages, les forts, les anciennes cités, les chambres des épreuves, les vestiges de bastion, les forteresses du Nether, les villes de l’End, les monuments sous-marins, les manoirs, les avant-postes de pillards, les pyramides du désert, les mines abandonnées et les épaves.

</details>

<details>
<summary><strong>Waypoints et Job Manager · Revenir à un coffre et reprendre une tâche</strong></summary>

Dans **Waypoints**, enregistrez votre position actuelle et donnez-lui un nom. Vous pouvez rejoindre ce point avec Baritone, en faire une destination de secours pour AutoEscape, le prendre comme centre de votre ferme ou l’utiliser dans le Job Manager. Les points sont conservés dans la configuration et vous pouvez les supprimer.

Le **Job Manager** gère trois tâches en boucle, **WOOD** pour le bois, **MINE** pour le minage et **FARM** pour les cultures.

Avec **AutoDeposit**, vous pouvez enregistrer un coffre ou un autre conteneur. Quand l’inventaire est plein, Baritone interrompt le travail. DeyClient rejoint le point de retour, ouvre le conteneur, dépose les ressources puis reprend la tâche. Pour **FARM**, vous pouvez utiliser deux points distincts, l’un au champ et l’autre près du coffre.

Certains objets restent dans l’inventaire, notamment les outils, armures, totems, torches, aliments, boucliers, arcs, arbalètes, élytres, cannes à pêche, cisailles et briquets.

| Mode de déplacement | Effet sur les blocs |
| --- | --- |
| NORMAL | Baritone peut casser et poser des blocs. |
| SAFE | Baritone peut poser des blocs et évite d’en casser. |
| CLEAN | Baritone ne casse ni ne pose de blocs pendant le trajet. |

</details>

<details>
<summary><strong>Automation · Gérer les outils, les ressources et les tâches répétitives</strong></summary>

| Module | Fonction |
| --- | --- |
| AutoFish | Automatise la pêche. |
| AutoEat | Mange quand c’est nécessaire en laissant le clic droit disponible autant que possible. |
| AutoTool | Sélectionne l’outil adapté. |
| ToolSaver | Évite d’user davantage les outils très endommagés. |
| AutoTorch V2 | Pose des torches selon le seuil de luminosité et le délai choisis. |
| AutoMine | Mine le bloc situé devant votre personnage. |
| AutoBridge | Aide à construire des ponts. |
| AutoRefill | Complète les piles d’objets depuis l’inventaire selon un seuil réglable. |
| AutoReconnect | Rétablit la connexion après un délai réglable. |
| Anti-AFK | Effectue à intervalles réglables une petite rotation ou une animation de la main, sans déplacement permanent. Consultez les règles du serveur sur l’inactivité. |

</details>

<details>
<summary><strong>Safety · Protéger votre personnage et entretenir son équipement</strong></summary>

- **AutoEscape** se déclenche sous le seuil de vie choisi. Le mode **FLEE** tente de vous éloigner d’une menace proche. Le mode **WAYPOINT** interrompt la tâche de Baritone et rejoint le point de secours enregistré.
- **AutoTotem** équipe un totem d’immortalité lorsque la main secondaire est vide. Il préserve ce que vous y tenez déjà, y compris un bouclier ou de la nourriture.
- **AutoMending** détecte les orbes d’expérience à proximité et recherche les objets endommagés dotés de l’enchantement Raccommodage dans la barre d’accès rapide. Il sélectionne temporairement celui qui a le plus besoin de réparations, puis rétablit l’emplacement précédent.

</details>

<details>
<summary><strong>Render · Personnaliser les informations à l’écran</strong></summary>

| Module | Affichage |
| --- | --- |
| HUD | Coordonnées XYZ, direction, images par seconde et modules actifs. |
| FullBright | Visibilité accrue dans les zones sombres. |
| ESP V2 | Entités filtrées par catégorie (joueurs, ennemis, alliés) et par distance. |
| ESP Info HUD | Créatures identiques regroupées par type, nombre et distance. Chaque joueur apparaît séparément avec son pseudo, sa distance et sa vie. |
| Container ESP | Conteneurs dans les chunks chargés, avec distance réglable. |
| X-Ray | Blocs visibles à travers le terrain. |
| Cave Finder | Repérage des cavités et des zones souterraines. |
| Arrow Trajectory | Estimation de la trajectoire des flèches dans le jeu. |

</details>

<details>
<summary><strong>Combat · Aides au combat dans Minecraft</strong></summary>

Les filtres distinguent les joueurs, les créatures hostiles et les alliés. **KillAura** automatise les attaques selon ces filtres. **Aimbot** et **Bow Aimbot** assistent la visée au corps à corps et à l’arc, avec une estimation de la trajectoire pour l’arc. **AutoBlock** automatise l’usage du bouclier.

</details>

<details>
<summary><strong>Interface · Choisir un profil et personnaliser les raccourcis</strong></summary>

Le menu **ClickGUI** s’ouvre avec **Maj droite**. Sa fenêtre sombre aux accents bleus et violets se déplace librement. Le jeu reste visible sans flou derrière le menu. Le HUD fonctionne indépendamment.

- **Profiles** propose cinq configurations, **MINING**, **EXPLORE**, **COMBAT**, **SAFE** et **CUSTOM**.
- **Keybinds** permet d’attribuer des touches aux fonctions des catégories Baritone, Automation, Combat et Render. Plusieurs modules peuvent partager une touche. Sélectionnez une fonction puis **UNBIND** pour retirer son raccourci.
- DeyClient conserve les modules actifs, leurs paramètres, les raccourcis, les points de passage, les profils, la position de la fenêtre et le dernier menu utilisé. Les réglages de Job Manager, Farm et Render sont aussi enregistrés.

</details>

## État du projet

La version 1.0.31 s’installe manuellement. Un installateur Windows pour DeyClient et la version correspondante de Baritone est en développement.

<details>
<summary><strong>Évolutions envisagées</strong></summary>

- Prendre en charge plusieurs versions de Minecraft, détecter les versions installées et gérer les mises à jour.
- Améliorer le Job Manager, Farm V2, la détection de structures sans la commande `/locate` et l’affichage ESP.
- Ajouter des modules d’automatisation et des options de personnalisation de l’interface.

</details>

DeyClient est un projet indépendant de Deyron, sans affiliation avec Mojang, Microsoft, NeoForge ou Baritone.
