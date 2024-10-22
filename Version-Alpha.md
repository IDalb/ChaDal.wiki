# Spécifications de l'application
- **SDK minimum :** 21 (Android 5.0)
- **SDK cible :** 34 (Android 14)

# Testé sur
## **Émulateur de Pixel 8a**
- API 35
- Taille de l'écran : 6.1" (1080*2400px)

# Modifications (par rapport au prototype)
## Toute l'application
- **Mineure -** Un titre a été mis dans chaque page pour des raisons de clarté
- **Mineure -** Les titres ont été mis dans une *topAppBar* pour des raison de consistance et de respect du guideline Material

## Accueil
- **Mineure -** Accueil - Le champ de budget et le bouton "Commencer" prennent toute la largeur de la carte pour faciliter leur accès
- **Mineure -** Accueil - Le bouton "Commencer la liste" a été changé en "Commencer" pour simplifier le bouton et supprimer la redondance avec le label "Nouvelle liste"

## Composition de la liste
- **Majeure -** Le bouton d'action flottant (FAB) a été déplacé en dehors de la *bottomAppBar* pour le faire ressortir et exploiter pleinement le potentiel du *Scaffold*
- **Majeure -** Le total et le budget ont été déplacés dans l'espace vide en bas à droite de l'écran pour gagner de la place et afficher plus d'articles en même temps
- **Mineure -** La barre de progression (pour le budget) a été un peu réduite pour gagner un peu de place
- **Mineure -** Un label "Ajouter un article" a été ajouté au bouton d'action flottant pour expliciter sa fonction et le rendre plus clair

## Scan
- **Mineure -** Le bouton "Pas de code-barres" prends désormais toute la largeur de l'écran pour faciliter son accès et le mettre plus en évidence

## Ajouter un article
- **Mineure -** Une séparation horizontale a été placée entre le code-barres et le premier champ (prix) pour séparer le code-barres (qui est une information) des champs avec lesquels l'utilisateur interagit
- **Mineure -** Le champ "Prix" prend toute la largeur de l'écran pour faciliter son accès
- **Mineure -** Le titre "Informations facultatives" est aligné au centre
- **Mineure -** Le bouton "Confirmer" affiche désormais "Terminer" par cohérence avec le reste de l'application

## Finalisation de la liste de courses
- **Majeure -** Les deux boutons "Annuler" et "Terminer" ont été placés côte-à-côte au lieu de l'un sur l'autre par cohérence avec le reste de l'application
- **Mineure -** Une séparation horizontale a été placée entre le nombre d'articles et le total pour mettre en valeur le nombre d'articles et le séparer du reste des informations

# Rapport d'avancement

## Tâches réalisées
> Comme il s'agit de la version Alpha, toutes les tâches mentionnées ici ne sont testées qu'on termes d'apparence et de navigation, et pas en termes de fonctionnalité (sauf mention contraire)

- **Écran d'accueil** *(Jerry)*
  - [x] Barre de navigation
  - [x] Zone "Nouvelle liste de courses"
  - [x] Bouton "Afficher plus"
- **Écran de composition de la liste de courses** *(Isaac)*
  - [x] Bouton "Ajouter un article"
  - [x] Cartes - Article de la liste
  - [x] Total
  - [x] Barre de progression (budget)
  - [x] Bouton "Finir la liste de courses"
- **Écran de scan** *(Isaac)*
  - [x] Demande de l'autorisation d'accès à la caméra
  - [x] Aperçu de la caméra
  - [x] Récupération du numéro du code-barres
  - [x] Bouton "Pas de code-barres"
  - [x] Bouton "Retour" ?
- **Écran d'ajout d'un article** *(Jerry)*
  - [x] Champ "Prix"
  - [x] Liste déroulante "Catégorie"
  - [x] Champ de texte "Nom"
  - [x] Champ "Ajouter une image"
- **Écran de finalisation de la liste de courses** *(Isaac)*
  - [x] Affichage du résumé des informations
  - [x] Champ "Nom de la liste"
  - [x] Retour au menu

## Tâches restantes
- **Écran d'accueil**
  - [ ] Navigation dans les menus
  - [ ] Cartes (éléments de la liste) - Dernières courses
- **Écran de composition de la liste de courses**
  - [ ] Bouton de retour au menu + confirmation
  - [ ] Modification d'un article
  - [ ] Suppression d'un article
- **Écran d'ajout d'un article**
  - [ ] Aperçu une fois l'image chargée
- **Écran "Anciennes listes"**
- **Écran "Produits enregistrés"**
- **À l'échelle de l'application**
  - [ ] Transfert des données entre les écrans
  - [ ] Adaptation des éléments d'interface (textes etc.) aux données (ex: nombre d'articles, prix)
  - [ ] Contraintes de validation dans les formulaires en fonction des données
  - [ ] Toutes les fonctionnalités de calcul de taxes, catégories...