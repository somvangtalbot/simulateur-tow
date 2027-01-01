# Guide d'installation et d'utilisation

[English version](GUIDE.en.md) · [Retour à la présentation](README.md) · [Ouvrir l'application](https://somvangtalbot.github.io/simulateur-tow/)

- [Installer](#installer)
- [Premiers pas en cinq minutes](#premiers-pas-en-cinq-minutes)
- [Les six onglets](#les-six-onglets)
- [Souris, doigts et clavier](#souris-doigts-et-clavier)
- [Questions fréquentes](#questions-fréquentes)

## Installer

### Sans rien installer (conseillé)

Ouvrez https://somvangtalbot.github.io/simulateur-tow/ dans votre navigateur, sur ordinateur, tablette ou téléphone. Aucun compte n'est demandé. Pour y revenir vite, ajoutez la page à vos favoris ou à l'écran d'accueil depuis le menu du navigateur.

### Sur votre ordinateur

1. Ouvrez [la page du dépôt](https://github.com/somvangtalbot/simulateur-tow), appuyez sur **Code**, puis sur **Download ZIP**.
2. Décompressez le fichier dans un dossier. Gardez tous les fichiers ensemble.
3. Double-cliquez sur `index.html`.

Ouverte ainsi, l'application fonctionne, sauf la bibliothèque des effets à distance (onglet 3), que le navigateur refuse de lire depuis un simple fichier. Pour l'avoir aussi :

1. Installez [Python](https://www.python.org/downloads/) si vous ne l'avez pas.
2. Ouvrez un terminal dans le dossier décompressé.
3. Tapez `python -m http.server 8000` (sous Windows, `py -m http.server 8000` si la première commande ne répond pas).
4. Ouvrez http://localhost:8000 dans votre navigateur. Laissez le terminal ouvert pendant que vous utilisez l'application.

### Votre propre copie en ligne

1. Connectez-vous à GitHub et appuyez sur **Fork** sur [la page du dépôt](https://github.com/somvangtalbot/simulateur-tow).
2. Dans votre copie, ouvrez **Settings**, puis **Pages**.
3. Sous **Source**, choisissez **Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`. Appuyez sur **Save**.
4. Attendez quelques minutes : l'adresse de votre site s'affiche sur cette même page.

### Mettre à jour

En ligne, appuyez sur F5 : la date de la version est écrite en haut de la page. Sur votre ordinateur, téléchargez à nouveau le ZIP. Exportez d'abord vos sauvegardes (onglet 6).

## Premiers pas en cinq minutes

1. Choisissez la langue avec les drapeaux, en haut à droite.
2. Onglet **1. La table** : choisissez la taille de la table et les zones de déploiement.
3. Onglet **2. Les décors** : appuyez sur **Tirer au hasard**, ou posez vos décors un par un.
4. Onglet **3. Les armées** : appuyez sur **Charger une liste**, choisissez **Mon armée**, puis **Choisir un fichier**. Recommencez avec **Armée ennemie**.
5. Sur la carte, glissez vos unités à leur place.
6. Onglet **6. Sauvegardes** : donnez un nom, puis appuyez sur **Enregistrer ici**.

La table contient un exemple au premier lancement. **Vider la table**, dans l'onglet 3, l'enlève.

## Les six onglets

### 1. La table

![Onglet La table](captures/table-fr.jpg)

- **Taille de la table :** tailles réglementaires selon les points, Battle March, ou taille personnalisée.
- **Zones de déploiement :** celles des scénarios, avec leur profondeur en pouces.
- **Déploiement : garder chaque unité dans sa zone** empêche d'en sortir. **Placer dans les zones** y ramène les unités.
- **Zones affichées** permet de masquer ou de montrer des familles d'auras et de portées.

### 2. Les décors

![Onglet Les décors](captures/decors-fr.jpg)

- Choisissez un type et appuyez sur **Poser**, ou sur **Choisir en photo** pour partir de décors réels avec leurs dimensions.
- **Tirage** propose un tirage équilibré ou les deux tableaux de 2D6. **Tirer au hasard** pose les décors.
- Un décor choisi peut être tourné, agrandi et changé de forme.
- **Verrouiller les décors** évite de les déplacer par erreur.

### 3. Les armées

![Onglet Les armées](captures/armees-fr.jpg)

- **Fichiers acceptés :** JSON d'Old World Builder, de New Recruit et de Battle Builder, BattleScribe (`.ros`, `.rosz`), PDF et texte. Le JSON est le plus fiable. Vous pouvez aussi coller le texte de la liste, puis appuyer sur **Placer sur la table**.
- **Plusieurs joueurs par camp :** **Ajouter un joueur**. Une nouvelle liste ne remplace que celle du joueur choisi.
- **Fiche d'une unité :** touchez une unité pour régler ses rangs, sa formation, son état-major et son équipement. Les caractéristiques affichent la valeur de base, la valeur actuelle et la raison de chaque changement.
- **Sorts :** touchez un magicien et cochez les sorts qu'il a obtenus. Leurs portées apparaissent sur la carte et ils deviennent utilisables dans le simulateur de combat.
- **Bibliothèque des effets à distance :** cherchez un sort, un objet ou une arme pour afficher sa portée.

Les unités et les objets viennent uniquement des listes chargées : on ne peut pas en ajouter à la main.

### 4. Déploiement et partie

![Onglet Déploiement et partie](captures/deploiement-fr.jpg)

- **Commencer le déploiement** vous guide en quatre étapes : présentation des troupes et annonces, tirage, pose des unités à tour de rôle, puis premier tour. Les unités embusquées ou en réserve se mettent de côté à la première étape.
- **Commencer la partie** suit la manche, le camp qui joue, la phase et les sorts tentés par chaque magicien.

### 5. Simulateur de combat

![Onglet Simulateur de combat](captures/combat-fr.jpg)

1. Choisissez les deux unités, puis la situation : vous chargez, vous êtes chargé, ou round suivant.
2. Précisez le côté touché, les pouces chargés, l'arme et le défi éventuel.
3. Lisez vos chances de victoire, d'égalité et de défaite, calculées sur 10 000 rounds simulés.

Les volets sous le résultat donnent le détail :

- **Sorts des magiciens des deux camps :** cochez les sorts réussis, le combat est recalculé.
- **Résolution et jets de moral :** d'où vient chaque point du résultat, et ce qui arrive au perdant.
- **Détail des attaques :** chaque groupe d'attaques, les objets et règles comptés, et les règles à appliquer à la main.
- **Ce qui est compté :** les limites du calcul.

La dissipation, les pertes subies avant le combat et les règles qui demandent un choix du joueur restent à gérer à la main.

### 6. Sauvegardes

![Onglet Sauvegardes](captures/sauvegardes-fr.jpg)

- Cochez ce que vous voulez garder : votre armée, celle de l'ennemi, la table, les décors.
- **Enregistrer ici** garde la simulation dans ce navigateur, sur cet appareil.
- **Exporter un fichier** sert à la garder ailleurs, à l'ouvrir sur un autre appareil ou à la donner à un ami, qui l'ouvre avec **Choisir un fichier exporté**.

## Souris, doigts et clavier

| Action | Comment faire |
| --- | --- |
| Déplacer une unité | Glissez-la. Avec le clavier, les flèches la déplacent d'un demi-pouce |
| Faire pivoter | Tirez la poignée ronde devant l'unité, ou touche R |
| Changer le front ou les rangs | Tirez une poignée de côté ou celle de l'arrière |
| Faire rejoindre un personnage | Déposez-le sur l'unité, à la place voulue |
| Échanger deux personnages | Glissez l'un sur l'autre au premier rang |
| Poser un gabarit | Choisissez l'ennemi, puis bouton **Gabarit** : la fiche compte les touches et lance la déviation |
| Connaître ses chances de charge | Choisissez votre unité, puis **Chances de charge** dans sa fiche |
| Mesurer une distance | Bouton **Règle**, puis tracez sur la carte |
| Orienter un rayon | Tirez le bout du rayon |
| Tout désélectionner | Cliquez dans un espace vide |
| Retirer la sélection | Touche Suppr |
| Revenir en arrière | **Annuler**, jusqu'à 3 fois |

Deux unités ne se chevauchent jamais, et une unité reste à plus de 1″ de l'ennemi, sauf si vous cochez **Au combat (après une charge)** dans sa fiche.

## Questions fréquentes

**Où sont mes données ?** Dans votre navigateur, sur votre appareil. Si vous effacez les données du navigateur, elles disparaissent : exportez un fichier pour les garder.

**Je ne vois pas la dernière version.** Appuyez sur F5 et regardez la date en haut de la page.

**Ma liste est mal lue.** Essayez l'export JSON de votre créateur de listes. Vérifiez ensuite les effectifs dans l'onglet 3.

**Un chiffre semble faux.** Les profils et les effets sont résumés à partir de sources de fans. En cas de doute, vos livres et la FAQ officielle font foi. Vous pouvez signaler l'erreur dans [Issues](https://github.com/somvangtalbot/simulateur-tow/issues).
