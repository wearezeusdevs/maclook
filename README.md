# MacLook

Donne à ton Windows 11 l'apparence d'un Mac. Windows reste Windows, et tout s'enlève à tout moment.

*Makes your Windows 11 desktop look like a Mac. Windows stays Windows, and you can switch back at any time. In French only.*

## Télécharger

**[MacLook 0.2.0 pour Windows](https://github.com/wearezeusdevs/maclook/releases/tag/v0.2.0)**, préversion gratuite.

1. Télécharge `MacLook-windows-0.2.0.zip` et extrais-le dans un dossier que tu garderas.
2. Ouvre `MacLook.exe`.

Rien d'autre à installer. L'application n'est pas signée : Windows peut afficher un avertissement au premier lancement. Elle a été essayée sur Windows 11 seulement.

## Ce que ça ajoute

- **Barre du haut** : menus, heure, réseau, son. Elle s'efface sous les fenêtres et les jeux. Garde la souris contre le bord haut pour la revoir.
- **Dock** : applis épinglées et ouvertes, agrandissement au survol, Téléchargements et Corbeille.
- **Spotlight** (`Alt+Espace`) : applis, fichiers, calculs, recherche web.
- **Launchpad** : toutes tes applis, avec une recherche.
- **Centre de contrôle** : volume, mode sombre, réglage de l'effet de verre.
- **Boutons rouge, jaune, vert** dans la barre de titre de la fenêtre active. Les boutons Windows restent à droite.
- **Police** [Inter](https://github.com/rsms/inter), proche de celle du Mac, dans MacLook et dans les titres et menus des fenêtres classiques.
- **Widgets** : calendrier, météo, photo.
- **Bureau** : icônes à droite, sans leur nom, et dossiers bleus.

## Revenir à Windows

`Ctrl+Alt+M`, ou menu pomme puis « Passer à Windows ». La barre des tâches, le fond d'écran et la place des icônes reviennent comme avant, en 7 secondes environ.

Si MacLook s'est fermé brutalement, ouvre `Remettre-Windows-normal.cmd`.

Pour le supprimer : décoche « Lancer MacLook au démarrage » dans le menu pomme si tu l'avais coché, reviens à Windows, puis supprime le dossier. Si Windows dit que les polices sont utilisées, redémarre le PC avant de supprimer.

## Ce que MacLook modifie

- La barre des tâches est masquée, la transparence activée et le fond d'écran remplacé, tant que MacLook tourne.
- La police des titres et menus de Windows est changée, sans rien écrire dans le registre.
- Les icônes du bureau sont déplacées.
- Un petit fichier caché `desktop.ini` est ajouté dans chaque dossier du bureau, puis retiré au retour à Windows.

## Vie privée

Spotlight cherche dans les noms de tes fichiers, sur ton PC seulement. MacLook se connecte à Internet uniquement pour la météo, chez [Open-Meteo](https://open-meteo.com), avec les coordonnées écrites dans `meteo.txt` (Paris par défaut). Une recherche web lancée depuis Spotlight s'ouvre dans ton navigateur, sur Google.

## Limites de cette préversion

- `Alt+Espace` n'ouvre plus le menu de fenêtre de Windows tant que MacLook tourne.
- Dans un navigateur ou l'Explorateur, les boutons rouge, jaune, vert couvrent le début du premier onglet, et le rouge ferme toute la fenêtre. Pour les enlever : Centre de contrôle, « Boutons Mac ».
- Les applis qui imposent leur police ne changent pas.
- Les dossiers ailleurs que sur le bureau gardent leur couleur.
- Un fond d'écran animé (Wallpaper Engine, par exemple) reste affiché par-dessus celui de MacLook.

## Licence

Tous droits réservés, utilisation gratuite : voir [LICENSE](LICENSE). Le code source n'est pas publié. La police Inter garde [sa propre licence](Inter-LICENSE.txt) (SIL OFL 1.1).

MacLook n'a aucun lien avec Apple ni Microsoft. Mac et macOS sont des marques d'Apple Inc.
