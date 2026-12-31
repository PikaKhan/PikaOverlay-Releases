# PikaOverlay 1.2.00 pour Linux et SteamOS

> [!WARNING]
> **Linux et SteamOS · Version expérimentale**
>
> Aucun test manuel n’a pu être réalisé sous Linux ni sous SteamOS. Seuls des tests automatisés ont été exécutés sur un bureau Linux virtuel.
>
> **Experimental Linux and SteamOS release**
>
> No one has tested this version manually on Linux or SteamOS. Only automated tests have run on a virtual Linux desktop.

**[Bêta 1 pour x86_64](https://github.com/PikaKhan/PikaOverlay-Releases/releases/tag/v1.2.00-linux-beta.1)** · [Version stable Windows](https://github.com/PikaKhan/PikaOverlay-Releases/releases/latest)

[**Linux PC · AppImage**](https://github.com/PikaKhan/PikaOverlay-Releases/releases/download/v1.2.00-linux-beta.1/PikaOverlay-1.2.00-x86_64.AppImage) · [**SteamOS · Flatpak**](https://github.com/PikaKhan/PikaOverlay-Releases/releases/download/v1.2.00-linux-beta.1/PikaOverlay-1.2.00-SteamOS-x86_64.flatpak) · [**Guide PDF**](https://github.com/PikaKhan/PikaOverlay-Releases/releases/download/v1.2.00-linux-beta.1/PikaOverlay_Linux_SteamOS_1_2_00.pdf) · [SHA-256](https://github.com/PikaKhan/PikaOverlay-Releases/releases/download/v1.2.00-linux-beta.1/SHA256SUMS-linux-1.2.00.txt)

Sur Steam Deck, commence en **mode Bureau**. Lance AoE II DE en mode fenêtré sans bordure. Ouvre **Match** et renseigne ton profil, ou choisis un **BO** sans renseigner de compte. Le bouton **Deck** ou **F8** dans la fenêtre ouvre le panneau à grandes touches.

![Panneau Deck affichant la deuxième étape de l’Infinite Drush Huns](deck-linux-1-2-00.png)

## Fonctions incluses et limites connues

| État | Fonctions |
| --- | --- |
| Inclus dans la bêta | Match, Elo, favoris, alertes, AoE Dex, statistiques, arbre des technologies et 26 build orders avec lecture vocale. |
| Inclus dans la bêta | Lexique, calculateur économique, duels théoriques entre unités, notes, équilibrage des équipes et clans. |
| Partiel | Les raccourcis et les clics traversants utilisent X11 ou XWayland. Sous Flatpak, la détection du jeu et l’accès aux fichiers locaux peuvent être limités. Le texte et le fond partagent la même opacité. |
| Expérimental | En mode Jeu, Gamescope affiche le BO ou un résumé du match en lecture seule. Le BO est prioritaire. Un seul écran actif et une couche d’affichage libre sont nécessaires. |
| Encore à porter | Barre de contrôle Discord, lecteur de musique, vidéos et directs, tchat multicanal, commandes OBS, PikaCast pour CaptureAge et capture en direct. |
| Absents de cette bêta | Dessin, images en surimpression, roue et Firebot, tournois, échecs, Go, Shogi et modules dédiés aux autres jeux. |

Les tests automatisés ont vérifié le démarrage des deux paquets, l’ouverture et la fermeture du panneau Deck et la fermeture de l’application sur un bureau X11 virtuel en 1280 × 800. Ils ont aussi vérifié le lancement du Flatpak après installation. Le fonctionnement en partie réelle sur AoE II DE et sur un Steam Deck physique reste à confirmer.

## Installation

Télécharge un seul paquet. Les commandes suivantes s’exécutent depuis son dossier. Python et la synthèse vocale sont inclus.

### Steam Deck et SteamOS

Passe en mode Bureau et ouvre le Flatpak avec Discover. Si nécessaire, utilise Konsole. Le premier lancement peut nécessiter un téléchargement des composants Freedesktop 25.08.

```sh
flatpak install --user --bundle ./PikaOverlay-1.2.00-SteamOS-x86_64.flatpak
flatpak run --user io.github.PikaKhan.PikaOverlay --deck
```

Pour essayer le mode Jeu, ajoute PikaOverlay à Steam comme jeu non Steam. Ouvre le panneau **Deck** puis active **Gamescope** pour cette session. Si l’affichage ne fonctionne pas, reviens au mode Bureau. Dans Steam Input, tu peux associer les flèches, Entrée et Échap à des boutons pour parcourir le panneau.

### Linux sur PC

Utilise une session graphique X11 ou XWayland sur Ubuntu 24.04 x86_64 ou un système compatible avec glibc 2.39 ou plus récent.

```sh
chmod +x PikaOverlay-1.2.00-x86_64.AppImage
./PikaOverlay-1.2.00-x86_64.AppImage
```

Si le lancement échoue à cause de FUSE, essaie `./PikaOverlay-1.2.00-x86_64.AppImage --appimage-extract-and-run`.

## Raccourcis par défaut

| Action | Raccourci |
| --- | --- |
| Basculer entre Deck et les réglages quand la fenêtre est active | F8 |
| Parcourir les modes d’affichage | Ctrl + O |
| Masquer ou réafficher le bloc Match | Ctrl + Alt + O |
| Passer à la consigne suivante du BO affiché dans le jeu | Ctrl + Alt + N |
| Cliquer sur un élément de l’overlay sur le bureau | Ctrl + clic |

## Diagnostic

Ferme l’application et lance le test correspondant à ton paquet. Le test utilise un profil temporaire. Il ne valide ni une partie en ligne ni le son dans ton casque.

- Flatpak `flatpak run io.github.PikaKhan.PikaOverlay --self-test`
- AppImage `./PikaOverlay-1.2.00-x86_64.AppImage --self-test`

Pour [signaler un problème](https://github.com/PikaKhan/PikaOverlay-Releases/issues/new), indique la distribution, le paquet, le mode Bureau ou Jeu, X11 ou Wayland si tu le connais, et les étapes pour reproduire le souci. Retire les identifiants et chemins personnels avant de joindre une capture ou un journal.

## Distribution

Le dépôt de développement de PikaOverlay reste privé. Les archives « Source code » générées par GitHub correspondent au dépôt public de distribution. Elles ne contiennent pas les sources de l’application. Les modules Python de PikaOverlay sont distribués sous forme de bytecode, qui reste analysable. Les composants tiers conservent leurs licences respectives.

Pour vérifier le téléchargement, compare l’empreinte obtenue avec `sha256sum` au [fichier des empreintes de cette bêta](https://github.com/PikaKhan/PikaOverlay-Releases/releases/download/v1.2.00-linux-beta.1/SHA256SUMS-linux-1.2.00.txt). Les archives « Source code » ne servent pas à installer PikaOverlay.

## Composants tiers

Les notices et l’inventaire des versions Ubuntu se trouvent dans `usr/share/doc/` de l’AppImage extraite et dans `/app/libexec/pika/share/doc/` du Flatpak. Le fichier `manifest.txt` donne les versions exactes. Les notices du lecteur de replays sont dans `lib/pika/replay_tools/` sous chaque préfixe.

- [eSpeak NG 1.51+dfsg-12build1, sources Ubuntu](https://packages.ubuntu.com/noble/espeak-ng) et [archives](https://archive.ubuntu.com/ubuntu/pool/main/e/espeak-ng/)
- [GDBM 1.23-5.1build1, sources Ubuntu](https://packages.ubuntu.com/noble/libgdbm6t64)
- [Autres paquets Ubuntu 24.04](https://packages.ubuntu.com/noble/) et [runtime AppImage](https://github.com/AppImage/type2-runtime)
- [Droits et composants tiers](DROITS-PikaOverlay.txt) · [Conditions d’utilisation](CGU.md)
