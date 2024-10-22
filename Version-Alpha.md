# Spécifications de l'application
- **SDK minimum :** 21 (Android 5.0)
- **SDK cible :** 34 (Android 14)

# Testé sur
## **Émulateur de Pixel 8a**
- API 35
- Taille de l'écran : 6.1" (1080*2400px)

# Modifications (par rapport au prototype)
- 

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