![PikaOverlay, la bannière de la PikaHorde](banniere.png)

# PikaOverlay

[Site officiel en 12 langues](https://pikakhan.github.io/pikaoverlay/) · [Essayer l’AoE Dex](https://pikakhan.github.io/pikaoverlay/aoe-dex.html#essai) · [Nouveautés](https://pikakhan.github.io/pikaoverlay/nouveautes.html)

**[Télécharger la 1.1.15 pour Windows x64](https://github.com/PikaKhan/PikaOverlay-Releases/releases/download/v1.1.15/PikaOverlay_Installation_1_1_15.exe)** · [Guide PDF](https://github.com/PikaKhan/PikaOverlay-Releases/releases/download/v1.1.15/PikaOverlay_Guide_1_1_15.pdf) · [Installation](GUIDE.md) · **[Trouver des BO sur PikaHorde ↗](https://pikahorde.netlify.app/outils/pikaoverlay/bo/)** · [Lire les fiches ici](BO.md)

> [!WARNING]
> **Linux et SteamOS · Version expérimentale**
>
> Aucun test manuel n’a pu être réalisé sous Linux ni sous SteamOS. Seuls des tests automatisés ont été exécutés sur un bureau Linux virtuel.
>
> **Experimental Linux and SteamOS release**
>
> No one has tested this version manually on Linux or SteamOS. Only automated tests have run on a virtual Linux desktop.

**[Linux et SteamOS · Bêta expérimentale 1.2.00](https://github.com/PikaKhan/PikaOverlay-Releases/releases/tag/v1.2.00-linux-beta.1)** · [Installation et fonctions encore à porter](LINUX.md) · [Guide PDF](https://github.com/PikaKhan/PikaOverlay-Releases/releases/download/v1.2.00-linux-beta.1/PikaOverlay_Linux_SteamOS_1_2_00.pdf)

Sur Steam Deck, commence en mode Bureau. Cette bêta est indépendante de la version stable Windows. Le dépôt de développement reste privé.

Combien de villageois faut-il au bois pour sortir tes premiers archers ? Choisis ton ouverture avant la partie et suis les étapes à l’écran ou écoute chaque consigne dans **Age of Empires II: Definitive Edition**. PikaOverlay peut aussi afficher les Elo, tes statistiques de session et tes raccourcis.

| Tu veux… | Ouvre… |
| --- | --- |
| Harceler aux miliciens avec les Huns | [Infinite Drush, fiche complète et JSON](BO.md#infinite-drush-huns) |
| Jouer ta première ouverture | [Archers sur deux archeries, 18 pop](BO.md#archers) |
| Écouter les consignes en jeu | [Activer la lecture vocale et régler la touche de ligne suivante](GUIDE.md#lecture-vocale) |
| Travailler une autre stratégie | [Les 26 BO de départ](BO.md) ou le [catalogue PikaHorde](https://pikahorde.netlify.app/outils/pikaoverlay/bo/) |
| N’afficher que la barre de contrôle | [Régler les overlays](GUIDE.md#affichage) |
| Mettre à jour PikaOverlay | [Sauvegarder et mettre à jour](GUIDE.md#installation) |

## Windows 1.1.15 · Une seule version à lancer

Si tu retrouvais une ancienne version en cliquant sur l’icône épinglée, cette mise à jour corrige le problème pour les prochaines installations. Le raccourci du Bureau pointe désormais vers un chemin fixe.

1. Sauvegarde tes réglages, détache l’ancienne icône de la barre des tâches et quitte complètement PikaOverlay près de l’horloge.
2. Installe la 1.1.15. Après vérification, l’installateur retire les anciennes versions reconnues et leurs archives vérifiées. Tes favoris, tes statistiques et ta collection restent dans ton profil.
3. Ouvre le nouveau raccourci du Bureau, vérifie que le titre des Réglages affiche **PikaOverlay v1.1.15**, puis épingle ce lanceur une fois.

**En début de partie**, l’affichage et les commandes reprennent automatiquement quand le jeu repasse au premier plan. Le retour par **Ctrl+O** pendant le chargement demande moins de mises à jour de l’écran.

Dans **AoE Dex**, **Tout cocher** sélectionne les 250 pays et territoires suivis par Mira, même avec un filtre. **Suivre les résultats** ajoute seulement les pays visibles. [Découvrir le laboratoire du Prof PikAoE](https://pikakhan.github.io/pikaoverlay/aoe-dex.html).

[Lire les notes de la 1.1.15](https://github.com/PikaKhan/PikaOverlay-Releases/releases/tag/v1.1.15) · [Mettre à jour et vérifier le lancement](GUIDE.md#installation) · [Empreintes SHA-256](SHA256SUMS.txt)

Tests automatisés sous Linux avec appels Windows simulés. L’installation et le comportement en partie restent à confirmer sur Windows.

## Autres fonctions utiles

Le **bilan de session** repart à zéro après quatre heures sans jouer. Tu peux aussi choisir un **objectif Elo par favori** et retrouver sa progression quand tu changes de joueur.

- **Hall of Shame** indique pourquoi le suivi est en pause. Si la liste est vide, [vérifie les réglages et prépare tes fiches avant la partie](GUIDE.md#hall).
- **Faible conso** permet de limiter le trafic réseau. Coche la case dans le Hall ou dans **Réglages → Général**. Ton choix sera conservé.
- **AoE Dex** attend la fin de l’analyse des comptes du joueur suivi avant d’annoncer un nouveau pays. En duel RM classé, l’alerte **Lame** tient compte des indices récents déjà enregistrés pour l’adversaire.
- **Crédits**, **CGU** et **Historique** restent en bas de la fenêtre des réglages. Le bouton **À propos** déplie les autres liens.

[Activer les notifications de mise à jour](GUIDE.md#installation)

![Mode Ultra compact de la 1.0.04 avec deux joueurs fictifs et les trois icônes sans fond](match-compact-1-0-04.png)

## Reconnaître la civilisation de chaque joueur

![Aperçu en mode Standard. Nord joue les Huns et Brume joue les Francs.](match-standard.png)

Le drapeau indique le pays et le blason indique la civilisation jouée. Les modes **Simplifiée**, **Standard** et **Étendue** affichent aussi son nom. En mode **Ultra simpliste**, tu peux [activer les blasons](GUIDE.md#blasons) si tu le souhaites.

*Cet aperçu montre les anciens boutons. Dans la 1.0.04, leurs icônes apparaissent directement sur le fond du panneau.*

## Repérer tes outils

Les étoiles indiquent tes trois raccourcis. Le bandeau bleu regroupe les rubriques principales. Le soulignement doré suit l’outil ouvert.

![Navigation entre Match, Favoris, AoE Dex, Lecteur et Réglages](navigation.gif)

## Installer la version stable Windows

Dans [Releases](https://github.com/PikaKhan/PikaOverlay-Releases/releases/latest), choisis **PikaOverlay_Installation_1_1_15.exe**. L’édition compilée utilise Python 3.14 x64. L’installeur peut le proposer via WinGet. L’installation est manuelle. L’installeur est gratuit et non signé. Tu peux [contrôler son empreinte](GUIDE.md#verification) avant de l’ouvrir.

Le bouton **Trouver des BO sur PikaHorde ↗** se trouve sous **En partie → BO**. Pendant la maintenance du site, les [fiches sur GitHub](BO.md) et le catalogue intégré restent accessibles.

## Une question ou une idée ?

[Proposer une amélioration](https://github.com/PikaKhan/PikaOverlay-Releases/issues/new) · [Signaler un problème de sécurité en privé](SECURITY.md) · [Conditions d’utilisation](CGU.md#fr) · [Droits et composants tiers](DROITS-PikaOverlay.txt)

PikaOverlay est un outil communautaire de PikaKhan, indépendant de Microsoft et de World’s Edge.
