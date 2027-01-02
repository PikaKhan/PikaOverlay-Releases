# Ta première partie avec PikaOverlay

[Accueil](README.md) · [Guide PDF 1.1.15](https://github.com/PikaKhan/PikaOverlay-Releases/releases/download/v1.1.15/PikaOverlay_Guide_1_1_15.pdf) · [Téléchargement Windows x64](https://github.com/PikaKhan/PikaOverlay-Releases/releases/latest) · [Catalogue PikaHorde](https://pikahorde.netlify.app/outils/pikaoverlay/bo/) · [Fiches de BO sur GitHub](BO.md)

[Vérifier le téléchargement](#verification) · [Session et objectif Elo](#session) · [Hall of Shame](#hall) · [Alertes Lame et AoE Dex](#alertes) · [Crédits](#credits)

[Site officiel en 12 langues](https://pikakhan.github.io/pikaoverlay/) · [Nouveautés](https://pikakhan.github.io/pikaoverlay/nouveautes.html)

> [!IMPORTANT]
> À partir de la 1.1.15, la mise à jour retire les anciennes versions reconnues après vérification de la nouvelle. Sauvegarde tes réglages et conserve une copie de tes fichiers personnalisés hors du dossier d’installation.

<a id="installation"></a>

## Installer ou mettre à jour

1. Si tu utilises déjà PikaOverlay, ouvre **Réglages → Général → Mises à jour de PikaOverlay** et clique sur **Sauvegarder maintenant**. Détache l’ancienne icône de la barre des tâches. Quitte complètement PikaOverlay près de l’horloge, puis ferme les lecteurs associés. Minimiser laisse le programme actif.
2. Télécharge [PikaOverlay_Installation_1_1_15.exe](https://github.com/PikaKhan/PikaOverlay-Releases/releases/download/v1.1.15/PikaOverlay_Installation_1_1_15.exe) sous **Assets**. Les archives « Source code » créées par GitHub contiennent la documentation du dépôt.
3. Vérifie le fichier, puis ouvre-le avec ton compte Windows habituel. L’installation des dépendances nécessite Internet. Cette édition compilée utilise **CPython 3.14 x64** avec Tcl/Tk. Si tu as seulement une version plus ancienne, l’installeur te propose Python 3.14 via WinGet. Choisis ta langue, consulte les conditions et sélectionne les outils qui t’intéressent. Pour commencer, choisis **Match** et **BO**. Ajoute **Stats** pour préparer des fiches et **AoE Dex** pour suivre ta collection de pays. Garde tes réglages si tu fais une mise à jour.
4. Attends la fin du nettoyage. Depuis le nouveau raccourci du Bureau, vérifie que le titre des Réglages indique **PikaOverlay v1.1.15**. Épingle ensuite ce lanceur une fois dans la barre des tâches.
5. Choisis le profil AoE II à suivre dans **Match**. Pour essayer les raccourcis, commence par une partie contre l’IA.

Dans **Mises à jour de PikaOverlay**, coche **Rechercher les mises à jour au démarrage** pour être averti dans les réglages quand une nouvelle version stable est disponible sur GitHub. Tu peux aussi cliquer sur **Vérifier maintenant**. L’installation reste manuelle.

### Si une ancienne version se lance

Le raccourci du Bureau utilise maintenant `%LOCALAPPDATA%\Programs\PikaMatchOverlay\PikaOverlay.exe`. Une ancienne icône épinglée peut encore viser un dossier numéroté. Quitte complètement l’application, détache cette icône puis épingle le nouveau lanceur. Relance PikaOverlay depuis l’icône et vérifie le numéro dans les Réglages. Si tu utilises le démarrage automatique, vérifie aussi le titre à la prochaine ouverture d’AoE II.

### Où vont les fichiers des anciennes versions ?

L’installateur retire les anciennes installations reconnues et leurs archives vérifiées. Il garde l’archive de la version courante pour ajouter des outils. Les réglages, favoris et bases de données restent dans ton profil. Les fichiers ajoutés ou modifiés qui ne correspondent pas aux références du programme sont mis à part dans `%LOCALAPPDATA%\PikaMatchOverlay\Fichiers-conserves`. Les programmes et scripts inconnus conservés reçoivent le suffixe `.inactif`.

Si un fichier est verrouillé, ferme le programme qui l’utilise et clique sur **Réessayer**. Annuler interrompt le nettoyage. La nouvelle version reste installée et les versions déjà retirées ne sont pas restaurées.

Les vérifications automatisées ont été réalisées sous Linux avec les appels Windows simulés. L’installation et le fonctionnement en partie restent à confirmer sur un PC Windows.

<a id="verification"></a>

### Vérifier le fichier avant de l’ouvrir

L’installeur ne porte pas de signature Authenticode. Dans le dossier de téléchargement, ouvre PowerShell et exécute cette commande.

```powershell
Get-FileHash .\PikaOverlay_Installation_1_1_15.exe -Algorithm SHA256
```

Compare le résultat à [l’empreinte de la version 1.1.15](https://github.com/PikaKhan/PikaOverlay-Releases/blob/v1.1.15/SHA256SUMS.txt). La casse des lettres est sans importance. Si les valeurs diffèrent, n’ouvre pas le fichier. Cette comparaison contrôle l’intégrité du téléchargement. Elle n’authentifie pas l’éditeur.

<a id="session"></a>

## Suivre une session et fixer un objectif Elo

Dans **Match → Progression personnelle → Objectif Elo**, choisis le favori, sélectionne **RM 1v1** ou **RM TG**, saisis ta cible et clique sur **Enregistrer l’objectif**. **Ctrl+J** passe au favori suivant et affiche sa progression. Changer la cible conserve l’Elo de départ.

Le bilan repart à zéro après **4 heures sans jouer**, même en laissant PikaOverlay ouvert. Si ta dernière partie finit à 14 h, une nouvelle partie commencée à 17 h 59 continue la session. À 18 h, la pause atteint quatre heures et une nouvelle session commence. Ton objectif et ton historique sont conservés.

- Les comptes regroupés dans un favori partagent la session. Une partie commune ne compte qu’une fois.
- Une partie en équipe prolonge la session. La variation d’Elo du bilan porte sur les duels classés RM.
- Une partie en cours attend son résultat. Le lancement de l’application et le bouton **Nouvelle session** restent des points de départ.

<a id="hall"></a>

## Préparer le Hall of Shame

Ouvre **Match → Alertes adverses → Hall of Shame · local → Ouvrir le Hall**. Garde **Suivi local** coché. Le Hall conserve sur ce PC jusqu’à **200 fiches** et se remplit à chaque rencontre. Il ne télécharge pas de classement mondial.

| Pour… | Procédure |
| --- | --- |
| Préparer un profil avant la partie | Dans **Stats**, sélectionne le profil puis clique sur **Analyser / actualiser**. |
| Préparer plusieurs profils | Dans le Hall, clique sur **Importer des ID** et choisis un fichier JSON du Hall de 1 à 32 profils. PikaOverlay interroge Companion et recalcule les indices. |
| Actualiser un adversaire connu | Sélectionne sa ligne puis clique sur **Actualiser la fiche**. |

### Si le tableau est vide et les boutons sont grisés

Le message **Suivi suspendu** énumère les causes actives. Une pause masque les fiches enregistrées. Elles réapparaissent à la reprise.

1. Vérifie que le jeu sélectionné est **Age of Empires II** et que **Suivi local** est coché.
2. Décoche **Faible conso** en haut à droite du Hall. Le réglage est commun à toute l’application.
3. Dans **Match → Joueurs et Elo → Afficher l’Elo**, choisis **Toujours** pour consulter le Hall pendant la partie. **À la fin** suspend le suivi tant que l’Elo est masqué en jeu. **Jamais** maintient la pause.

### À quelle fréquence les fiches sont-elles mises à jour ?

Dans **Match → Alertes adverses → Alerte smurf → Mise à jour de la base locale**, choisis **À chaque lancement** ou un intervalle allant jusqu’à **30 jours**. Le délai par défaut est de **7 jours**. Si la liste est grisée, vérifie que l’alerte smurf est activée.

Hors partie, le suivi vérifie au lancement puis toutes les heures quelles fiches, parmi les **32 plus récentes**, ont atteint le délai choisi. Une nouvelle rencontre déclenche sa propre vérification, même pour un adversaire connu. Les **30 derniers jours** du bilan désignent la période analysée, indépendamment de cette fréquence.

<a id="alertes"></a>

## Comprendre les alertes Lame et AoE Dex

- **Lame**. Dans **Match → Alertes adverses → Lame**, active la détection automatique si tu souhaites utiliser les replays. En duel RM classé, l’alerte vérifie les indices récents de l’adversaire rencontré, sur cinq replays au maximum en 90 jours. Un vol de gibier probable ou deux tentatives dans des parties différentes peuvent suffire. Les nouvelles recherches automatiques concernent **Arabie** et **Désert d’Arabie**. Une alerte signale un indice historique ou un repère que tu as ajouté. Elle ne confirme aucune action en direct. Utilise **Tester le son** pour contrôler la sortie audio.
- **AoE Dex**. Clique sur **Charger ma collection** et termine l’analyse de tous les comptes du favori suivi. Les alertes automatiques de pays attendent la fin de cette analyse. Les mentions manuelles **Vu** et **Capturé** s’appliquent au mode joué, 1v1 ou équipe. Épingler une autre collection dans AoE Dex conserve le profil suivi dans Match.

## Choisir les pays suivis dans AoE Dex

Dans **Suivre des pays**, **Tout cocher** sélectionne les 250 pays et territoires, même si tu as appliqué un filtre. Pour ajouter uniquement les pays visibles, utilise **Suivre les résultats**. **Cocher uniquement** remplace ta sélection par un groupe de ta collection. **Tout décocher** vide la sélection.

Ouvre le **Laboratoire du Prof** près d’**À propos** dans l’AoE Dex. Mira peut suivre les pays et les salons disponibles. Selene gère la minuterie des fiches de civilisation.

## Choisir une ouverture

Pour jouer l’[Infinite Drush Huns](BO.md#infinite-drush-huns), ouvre **En partie → BO** et sélectionne le groupe **Huns**. La fiche de cinq pages est fournie dès l’installation. La variante générique reste disponible dans son propre groupe.

Pour apprendre les archers, dans **En partie → BO**, choisis **Génériques** et sélectionne **Archer Rush · 18 pop · 2 archeries**. Coche **Afficher le build order sous l’overlay**. Déplie **Raccourcis BO** pour connaître les touches affectées aux étapes.

![Onglet BO avec le catalogue local, le lien PikaHorde et le choix d’ouverture](bo.png)

- **Catalogue des BO** donne accès aux fiches supplémentaires depuis ton PC. Sélectionne une fiche puis clique sur **Ajouter**.
- **Trouver des BO sur PikaHorde ↗** ouvre [le site du clan](https://pikahorde.netlify.app/outils/pikaoverlay/bo/) dans ton navigateur.
- **Importer un BO JSON…** te permet de charger une fiche compatible que tu possèdes déjà.

Si le site est en maintenance, tu peux aussi lire [quatre ouvertures détaillées](BO.md#infinite-drush-huns) ici. Certains timings dépendent de la civilisation et de la version du jeu.

<a id="lecture-vocale"></a>

### Écouter un BO ligne par ligne

1. Dans **En partie → BO**, affiche ta fiche et coche **Lire le BO à voix haute**.
2. Dans **Voix**, laisse **Automatique** pour suivre la langue de l’interface ou choisis une voix installée sur ton PC. Si la langue souhaitée manque, installe une voix dans les paramètres vocaux de Windows puis clique sur **Actualiser**. Tes fiches personnelles gardent leur langue d’origine.
3. En jeu, appuie sur **Ctrl+Alt+N** pour entendre la ligne suivante. Le repère doré suit la consigne et change de page avec elle. Pour revenir en arrière, réécouter ou interrompre la lecture, utilise **◀**, **Répéter** ou **Arrêter** dans l’onglet BO.

Pour changer la touche, ouvre **Raccourcis BO → Ligne suivante**, saisis ta combinaison et clique sur **Appliquer**. Vérifie ce champ après une mise à jour si tu avais désactivé les raccourcis BO ou réservé **Ctrl+Alt+N** pour une autre action. Le raccourci fonctionne quand AoE II DE est au premier plan et que la fiche est affichée.

<a id="affichage"></a>

## Régler les overlays

Si tu affiches Match avec **Ctrl+O** pendant le chargement, l’overlay regroupe les mises à jour. Quand le jeu repasse au premier plan, PikaOverlay relance l’affichage et les commandes sans ouvrir de fenêtre. Si l’affichage se fige encore, relève la version dans les Réglages et note si ouvrir le menu de fermeture rétablit les commandes.

Pour ne conserver que la barre de contrôle, masque d’abord le bloc Match à l’aide de son bouton. **Ctrl+O** masque puis réaffiche les éléments que tu avais laissés visibles.

| Raccourci par défaut | Action |
| --- | --- |
| Ctrl+O | Masquer ou réafficher les overlays |
| Ctrl+J | Passer au favori suivant |
| Ctrl+Alt+N | Avancer d’une ligne dans le BO affiché en jeu |
| Ctrl+F dans les réglages | Rechercher une option |
| Ctrl+K dans les réglages | Accéder à tous les onglets |

Clique sur l’étoile à droite des sous-onglets pour épingler l’outil actif ou le retirer. Pour lire un pseudo tronqué, maintiens la touche choisie dans **Interaction avec les overlays** en survolant son nom. Relâche la touche pour rétablir l’affichage initial.

Pour déplacer un bloc Match, BO ou Lecteur, maintiens ta touche d’interaction et fais glisser les six points. Avec la même touche, un clic sur les points décroche le bloc ou le raccroche à sa colonne.

Pour garder les lettres nettes sur un fond discret, coche **Séparer fond et texte**. Règle **Fond** et **Texte et icônes** séparément. Les boutons Œil, Arbre des technologies et Actualiser n’ont plus de fond opaque. Tu peux toujours cliquer dans toute la zone de chaque bouton. La sortie audio se choisit sous le menu de langue.

<a id="blasons"></a>

## Lire les blasons dans Match

Dans **Match**, choisis la **Taille de l’overlay**. Pour retrouver l’option en passant par la recherche des réglages, saisis « blasons », « écussons » ou « emblèmes ».

Ces exemples utilisent deux joueurs fictifs. Nord joue les Huns et Brume joue les Francs. Les captures montrent les blasons avec l’ancien affichage des boutons.

![Mode Standard avec les drapeaux, les blasons, les noms de civilisation et les Elo](match-standard.png)

| Taille | Blason de chaque joueur | Nom de la civilisation |
| --- | --- | --- |
| Ultra simpliste | En option | Non |
| Ultra compact | Oui | Non |
| Simplifiée, Standard et Étendue | Oui | Oui, selon la place disponible |

En **Ultra simpliste**, coche **Blasons des civilisations en mode Ultra simpliste** sous le choix de taille. Le réglage est conservé après redémarrage. Voici ce que donne la même partie une fois l’option activée.

![Mode Ultra simpliste avec l’option des blasons activée](match-ultra.png)

Si la partie masque les civilisations, le nom et le blason restent masqués. Si la civilisation est inconnue, le blason reste vide.

<a id="credits"></a>

## Retrouver les crédits

Le lien **Crédits** reste en bas des réglages dans les vues simple et avancée, à côté des **CGU** et de l’**Historique**. Le bouton **À propos** déplie les autres commandes sur place. Tu peux aussi utiliser **Ctrl+F** et chercher « crédits ».

## Contenu de l’édition compilée

Le programme est distribué sous forme de bytecode CPython 3.14. L’installeur ne contient aucun fichier source Python de PikaOverlay. Les bibliothèques tierces installées séparément peuvent avoir leurs propres fichiers Python. L’outil expérimental de capture d’état du jeu est exclu de cette édition. La lecture classique des replays reste disponible.

## Si l’installation s’interrompt

Garde le numéro de l’étape et le code d’erreur. Le bouton **Enregistrer les journaux** crée une archive locale. Vérifie son contenu avant de la partager. Pour un problème courant, indique la version de Windows, la version de PikaOverlay et les étapes dans [un ticket](https://github.com/PikaKhan/PikaOverlay-Releases/issues/new). Pour une faille ou des données privées, suis les [instructions de signalement privé](SECURITY.md).

## Désinstaller PikaOverlay

Le bouton **Désinstaller** se trouve en haut de **Réglages → Général**. Si PikaOverlay ne s’ouvre plus, relance l’installeur et clique sur **Désinstaller** dès le premier écran. L’outil de secours demande confirmation avant de retirer toutes les versions reconnues. Pour garder tes historiques, laisse la case de suppression correspondante décochée.

## Conditions d’utilisation

[Français](CGU.md#fr) · [English](CGU.md#en) · [简体中文](CGU.md#zh-CN) · [Español](CGU.md#es) · [Русский](CGU.md#ru) · [हिन्दी](CGU.md#hi) · [Türkçe](CGU.md#tr) · [Deutsch](CGU.md#de) · [Italiano](CGU.md#it) · [Tiếng Việt](CGU.md#vi) · [日本語](CGU.md#ja) · [Čeština](CGU.md#cs)
