# MediaFTP (ancien nom : MediaCenter) — Version 1.0.0

> 📢 **Version historique (archive).** Ceci est la toute première version, publiée sous l'ancien nom **MediaCenter**.
> Le logiciel s'appelle désormais **MediaFTP** et a beaucoup évolué depuis : réveil avec avertissement, installeur `.msi`,
> paramètres en onglets, import/export, nouveaux thèmes…
> 👉 Consultez la [dernière version](https://github.com/dewebner/MediaFTP/releases/latest) pour profiter de tout ça.

Médiacenter pour Windows 10/11 (64 bits) : connectez votre serveur FTP ou FTPS et lisez vos médias en streaming, sans les télécharger en entier.

## Fonctions (1.0.0)
- Plusieurs serveurs, connexion automatique, mots de passe chiffrés par Windows
- Vignettes, recherche, tri, favoris, titres lisibles (fichiers jamais renommés)
- Vidéos, musiques et images ; pistes audio et sous-titres
- Reprise de lecture, historique, liste de lecture, « Média suivant »
- Plein écran, mode cinéma, interface Big Picture, thèmes animés

## Installation (1.0.0)
1. Ouvrez la page [Releases](https://github.com/dewebner/MediaCenter/releases/latest).
2. Téléchargez `MediaFTP.exe` et placez-le dans un dossier à vous (pas `Program Files`).
3. Lancez-le. Le premier démarrage est plus long.

Le programme n'est pas signé : si Windows SmartScreen apparaît, vérifiez que le fichier vient bien de cette page, puis « Informations complémentaires » > « Exécuter quand même ».

✅ **Depuis, MediaFTP est disponible sur le [Microsoft Store](https://apps.microsoft.com)** : installation et mises à jour automatiques prises en charge par le Store.

## Mise à jour
Sur l'accueil, en bas à droite : « Rechercher une mise à jour », ou « Installer » dès qu'il apparaît. Vos réglages sont conservés.

## Vidéo d'introduction
Désactivée par défaut. Dans « Paramètres », choisissez une vidéo proposée ou ajoutez la vôtre (`.mp4`).

## Commandes
| Action | Commande |
|---|---|
| Pause | Clic sur la vidéo ou Espace |
| Plein écran | Double-clic ou F |
| Volume | Molette ou flèches haut/bas |
| Reculer / avancer | Flèches gauche/droite |
| Suivant / précédent | N / B |

## Données et confidentialité
Tout est enregistré dans le dossier `donnees`, à côté du `.exe`. Ne le partagez pas : il contient vos serveurs et votre historique. Le FTP simple n'est pas chiffré : préférez FTPS.

## Crédits
[VLC / LibVLC](https://www.videolan.org/), [LibVLCSharp](https://github.com/videolan/libvlcsharp), [FluentFTP](https://github.com/robinrodricks/FluentFTP), chacun sous sa propre licence.
