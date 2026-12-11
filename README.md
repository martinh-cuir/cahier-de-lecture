# Cahier de lecture

Application de lecture pour téléphone, **Android comme iPhone**, installable depuis le navigateur et utilisable hors ligne.
Pour chaque livre : citations et notes (dictées ou recopiées), sources, signet de lecture, couverture,
et une **idée maîtresse** que vous écrivez vous-même, ou collez depuis un autre document.
Les livres qui partagent un thème se retrouvent ensemble, avec votre propre synthèse du thème.

L'interface s'inspire d'une salle de lecture de bibliothèque universitaire (noyer, cuir, laiton),
avec deux vues de l'accueil, **Fiches** et **Rayonnage**, et une page de garde pour chaque livre.

Ce dépôt ne contient que le code de l'application. Vos fiches restent
dans votre téléphone : elles ne sont jamais envoyées sur GitHub.

Adresse de l'application : <https://martinh-cuir.github.io/cahier-de-lecture/>

## Installer sur Android

1. Ouvrez l'adresse de l'application dans **Chrome**.
2. Touchez le menu **⋮**, puis **Installer l'application** (ou **Ajouter à l'écran d'accueil**).
3. L'icône du Cahier apparaît sur l'écran d'accueil. L'application s'ouvre en plein écran, même sans réseau.

## Installer sur iPhone

1. Ouvrez l'adresse de l'application dans **Safari**.
2. Touchez le bouton **Partager** (le carré avec une flèche), puis **Sur l'écran d'accueil**.
3. Ouvrez ensuite le Cahier **depuis son icône** : sur iPhone, Safari et l'application installée
   ne gardent pas les mêmes fiches. Importez vos sauvegardes dans l'application installée.

## Partager avec des amis

Envoyez simplement l'adresse, ou utilisez le menu **⋯**, **Partager l'application**.
Chaque personne qui l'installe a son propre cahier, vide et privé, dans son téléphone.
Rien de votre cahier n'est transmis.
Pour donner une copie de vos fiches à quelqu'un, envoyez-lui une sauvegarde ou un export Word.

## Reprendre vos fiches depuis Claude

1. Dans le Cahier de lecture de Claude : menu **⋯**, puis **Sauvegarder le cahier**. Un fichier `.json` est enregistré.
2. Dans l'application : menu **⋯**, puis **Importer une sauvegarde**, et choisissez ce fichier.

L'import ajoute les fiches nouvelles et remplace seulement les fiches plus anciennes que la sauvegarde. Il n'efface rien.

## Idée maîtresse et thèmes

Sur la fiche d'un livre, touchez **Écrire l'idée maîtresse** (ou **Modifier**), écrivez ou collez votre texte,
puis **Enregistrer**. Le premier paragraphe s'affiche en grande citation et sur la carte de l'accueil.
Ce que vous tapez est gardé en brouillon : rien n'est perdu si l'application se ferme.
De même, chaque thème a un champ **Ce que vos lectures en disent**.

Les idées maîtresses et thèmes croisés générés dans les versions précédentes sont conservés
et deviennent du texte modifiable.

## Couvertures

Sur la fiche d'un livre, **Ajouter une couverture** (ou menu **⋯**, **Couverture**) propose trois façons :

- **Photographier le livre** : la photo est cadrée toute seule au format couverture.
- **Choisir une image** : dans vos photos ou vos fichiers, par exemple une image téléchargée sur internet.
- **Chercher en ligne** sur **Google Livres** et **Open Library** : la recherche part du titre et de l'auteur
  (ou de l'ISBN), et vous pouvez taper autre chose dans le champ de recherche. Touchez la bonne couverture.
- **Chercher sur tout internet** (dans la même fenêtre) : ouvrez la recherche d'images, faites un appui long
  sur la bonne image, **Copier l'adresse de l'image**, revenez dans le Cahier, collez l'adresse et touchez **Ajouter**.
  Quand le site le permet, l'image est cadrée et gardée dans le téléphone comme une photo.
- Ces recherches envoient seulement ce que vous cherchez (titre, auteur, ISBN) à Google Livres, Open Library ou Google Images.

Sans couverture, le livre garde sa reliure dessinée. Les couvertures restent visibles hors ligne,
et les photos et images ajoutées partent dans la sauvegarde du cahier (environ 50 Ko chacune).

## Dicter ses citations et ses notes

Chaque champ d'écriture (citation, commentaire, note, source, idée maîtresse, synthèse d'un thème)
porte un **micro** dans son coin. Touchez-le, lisez à voix haute : le texte s'ajoute à la fin du champ,
avec un aperçu sous le champ pendant que vous parlez. Touchez à nouveau pour arrêter.

- La ponctuation se dit : « virgule », « point », « point d'interrogation », « deux points »,
  « ouvrez les guillemets », « fermez les guillemets », « à la ligne », « nouveau paragraphe ».
- La première fois, Chrome demande l'autorisation d'utiliser le micro.
- La dictée passe par la reconnaissance vocale du navigateur : elle demande en général du réseau,
  et le texte reste tel qu'il a été reconnu. Relisez avant d'enregistrer.
- Le micro se coupe seul après 40 secondes de silence, quand la fenêtre se ferme ou quand l'application passe en arrière-plan.
- Sans micro affiché (navigateur sans dictée), le micro du clavier du téléphone fonctionne aussi.
- La dictée remplace l'ancienne lecture des photos de pages par une IA, retirée en version 2.2.0.

## Journal et étiquettes

L'onglet **Journal**, dans la barre du bas, réunit toutes vos citations et notes, tous livres confondus,
de la plus récente à la plus ancienne et par mois, comme les pages d'un carnet.

- Cherchez un mot, un titre ou une étiquette dans le champ de recherche.
- Filtrez par **Citations** ou **Notes**, ou touchez une étiquette pour ne voir qu'elle.
- Touchez le titre d'un livre pour ouvrir sa fiche, ou le crayon pour modifier l'entrée.

Chaque citation et chaque note peut recevoir des **étiquettes** (« à citer », « mémoire », « à creuser »…),
séparées par des virgules. Les étiquettes déjà utilisées s'affichent sous le champ : un toucher les ajoute.

## Apparence

Dans **Réglages**, rubrique **Apparence** : **Noyer** (sombre, pour le soir), **Papier** (clair, crème et encre,
pour lire de jour ou dehors), ou **Selon le téléphone**.

## Sauvegarde

Menu **⋯** ou **Réglages** : **Sauvegarder le cahier** enregistre un petit fichier `.json` dans vos téléchargements.
Gardez-le ailleurs (Drive, mail). Les Réglages indiquent la date de la dernière sauvegarde.
Si vous avez écrit depuis plus de sept jours sans sauvegarder, l'accueil vous le rappelle,
avec un bouton **Sauvegarder maintenant** (ou **Plus tard**, qui le remet à trois jours).

## Hors ligne

- Tout ce que vous écrivez est enregistré dans le téléphone, avec ou sans réseau.
- La dictée et la recherche de couvertures demandent du réseau ; tout le reste fonctionne sans.

## Vos données

- Les fiches sont stockées dans le téléphone (IndexedDB). Installez l'application :
  le téléphone protège alors ce stockage contre l'effacement automatique.
- Chaque téléphone a son propre cahier. Pour passer d'un téléphone à un autre (Android ou iPhone) :
  **Sauvegarder le cahier** sur l'ancien, **Importer une sauvegarde** sur le nouveau.
- Sauvegardez régulièrement (menu **⋯**, **Sauvegarder le cahier**) : désinstaller l'application
  ou effacer les données du navigateur supprime aussi les fiches.
- Les pages publiées sous la même adresse `VOTRE-COMPTE.github.io` partagent le même espace de stockage.
  Ne publiez à cette adresse que du code en qui vous avez confiance.

## Mettre à jour l'application

1. Modifiez les fichiers du dépôt.
2. Dans `sw.js`, changez la valeur de `VERSION` (par exemple `cahier-1.0.1`).
3. Publiez la modification. Le téléphone reçoit la nouvelle version à la prochaine ouverture avec du réseau.

## Publication sur GitHub Pages

Dans le dépôt : **Settings**, **Pages**, **Build and deployment**, source **Deploy from a branch**,
branche `main`, dossier `/ (root)`. L'adresse apparaît en haut de la page au bout d'une minute ou deux.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | L'application entière : interface, stockage, dictée, couvertures, exports Word et Markdown |
| `sw.js` | Garde l'application dans le téléphone pour l'ouvrir sans réseau |
| `manifest.webmanifest` | Nom, couleurs et icônes de l'application installée |
| `icons/` | Icônes de l'écran d'accueil |
