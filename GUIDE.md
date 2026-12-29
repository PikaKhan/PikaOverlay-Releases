# Ta première partie avec PikaOverlay

[Accueil](README.md) · [Téléchargement Windows x64](https://github.com/PikaKhan/PikaOverlay-Releases/releases/latest) · [Catalogue PikaHorde](https://pikahorde.netlify.app/outils/pikaoverlay/bo/) · [Fiches de BO sur GitHub](BO.md)

<a id="installation"></a>

## Installer ou mettre à jour

1. Si tu utilises déjà PikaOverlay, ouvre **Réglages → Général → Mises à jour de PikaOverlay** et clique sur **Sauvegarder maintenant**. Quitte ensuite l’application, y compris son icône près de l’horloge.
2. Télécharge [PikaOverlay_Installation_1_0_01.exe](https://github.com/PikaKhan/PikaOverlay-Releases/releases/download/v1.0.01/PikaOverlay_Installation_1_0_01.exe) sous **Assets**. Les archives « Source code » créées par GitHub contiennent la documentation du dépôt.
3. Vérifie le fichier, puis ouvre-le avec ton compte Windows habituel. L’installation des dépendances nécessite Internet. Choisis ta langue, consulte les conditions et sélectionne les outils qui t’intéressent. Pour suivre ce guide, choisis **Match** et **BO**. Garde tes réglages si tu fais une mise à jour.
4. Ouvre PikaOverlay et choisis le profil AoE II à suivre dans **Match**. Pour essayer les raccourcis, commence par une partie contre l’IA.

<a id="verification"></a>

### Vérifier le fichier avant de l’ouvrir

L’installeur ne porte pas de signature Authenticode. Dans le dossier de téléchargement, ouvre PowerShell et exécute cette commande.

```powershell
Get-FileHash .\PikaOverlay_Installation_1_0_01.exe -Algorithm SHA256
```

Compare le résultat à [l’empreinte de la version 1.0.01](SHA256SUMS.txt). La casse des lettres est sans importance. Si les valeurs diffèrent, n’ouvre pas le fichier. Cette comparaison contrôle l’intégrité du téléchargement. Elle n’authentifie pas l’éditeur.

## Choisir une ouverture

Pour jouer l’[Infinite Drush Huns](BO.md#infinite-drush-huns), ouvre **En partie → BO** et sélectionne le groupe **Huns**. La fiche de cinq pages est fournie dès l’installation. La variante générique reste disponible dans son propre groupe.

Pour apprendre les archers, dans **En partie → BO**, choisis **Génériques** et sélectionne **Archer Rush · 18 pop · 2 archeries**. Coche **Afficher le build order sous l’overlay**. Déplie **Raccourcis BO** pour connaître les touches affectées aux étapes.

![Onglet BO avec le catalogue local, le lien PikaHorde et le choix d’ouverture](bo.png)

- **Catalogue des BO** donne accès aux fiches supplémentaires depuis ton PC. Sélectionne une fiche puis clique sur **Ajouter**.
- **Trouver des BO sur PikaHorde ↗** ouvre [le site du clan](https://pikahorde.netlify.app/outils/pikaoverlay/bo/) dans ton navigateur.
- **Importer un BO JSON…** te permet de charger une fiche compatible que tu possèdes déjà.

Si le site est en maintenance, tu peux aussi lire [quatre ouvertures détaillées](BO.md#infinite-drush-huns) ici. Certains timings dépendent de la civilisation et de la version du jeu.

<a id="affichage"></a>

## Régler les overlays

Pour ne conserver que la barre de contrôle, masque d’abord le bloc Match à l’aide de son bouton. **Ctrl+O** masque puis réaffiche les éléments que tu avais laissés visibles.

| Raccourci par défaut | Action |
| --- | --- |
| Ctrl+O | Masquer ou réafficher les overlays |
| Ctrl+J | Passer au favori suivant |
| Ctrl+F dans les réglages | Rechercher une option |
| Ctrl+K dans les réglages | Accéder à tous les onglets |

Clique sur l’étoile à droite des sous-onglets pour épingler l’outil actif ou le retirer. Pour lire un pseudo tronqué, maintiens la touche choisie dans **Interaction avec les overlays** en survolant son nom. Relâche la touche pour rétablir l’affichage initial.

Pour garder les lettres nettes sur un fond discret, coche **Séparer fond et texte** et ajuste chaque curseur. La sortie audio se choisit sous le menu de langue.

## Si l’installation s’interrompt

Garde le numéro de l’étape et le code d’erreur. Le bouton **Enregistrer les journaux** crée une archive locale. Vérifie son contenu avant de la partager. Pour un problème courant, indique la version de Windows, la version de PikaOverlay et les étapes dans [un ticket](https://github.com/PikaKhan/PikaOverlay-Releases/issues/new). Pour une faille ou des données privées, suis les [instructions de signalement privé](SECURITY.md).

## Conditions d’utilisation

[Français](CGU.md#fr) · [English](CGU.md#en) · [简体中文](CGU.md#zh-CN) · [Español](CGU.md#es) · [Русский](CGU.md#ru) · [हिन्दी](CGU.md#hi) · [Türkçe](CGU.md#tr) · [Deutsch](CGU.md#de) · [Italiano](CGU.md#it) · [Tiếng Việt](CGU.md#vi) · [日本語](CGU.md#ja) · [Čeština](CGU.md#cs)
