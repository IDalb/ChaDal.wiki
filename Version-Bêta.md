# Spécifications de l'application
- **SDK minimum :** 21 (Android 5.0)
- **SDK cible :** 34 (Android 14)

# Testé sur
## **Émulateur de Pixel 8a**
- API 35
- Taille de l'écran : 6.1" (1080*2400px)
## **Redmi Note 10S**
- API 33 (Android 13) ; MIUI 14
- Taille de l'écran : 6.43" (1080*2400px)

# Modifications (par rapport au prototype)
## Accueil
- **Majeure -** Un popup apparaît si on tente de créer une liste de courses sans entrer de budget ; il propose de créer une liste avec un budget illimité (sans barre de progression)

## Composition de la liste
- **Majeure -** Un appui long sur un article permet de faire apparaître un bouton flottant "Supprimer l'article"

## Scan
- **Majeure -** Un bouton "Entrer le code manuellement" a été ajouté. Il permet de rentrer le code-barres à la main, pour bénéficier de la base de données des produits enregistrés même si on n'arrive pas à scanner le code-barres

## Ajouter un article
- **Mineure -** L'icône du bouton "Ajouter une image" fait figurer un appareil photo (contrairement à un simple "+" dans le fil de fer) pour une meilleure affordance

## Écran "Anciennes listes"
- **Majeure -** Un bouton "Clear" a été ajouté pour retirer toutes les listes enregistrées dans la base de données. Pour l'instant, c'est surtout là pour nous aider lors de la démo

# Rapport d'avancement

## Tâches réalisées
> Il s'agit de la version Bêta. L'application est donc encore grandement sujette aux changements

- **Écran d'accueil**
  - [x] Navigation dans les menus
  - [x] Cartes (éléments de la liste) - Dernières courses
- **Écran de composition de la liste de courses**
  - [x] Suppression d'un article
- **Écran de scan du code-barres**
  - [x] Reconnaissance d'image pour le scan des codes-barres
  - [x] Bouton "Entrer le code manuellement"
- **Écran d'ajout d'un article**
  - [x] Enregistrement d'une image pour le produit
  - [x] Aperçu une fois l'image chargée
- **À l'échelle de l'application**
  - [x] Transfert des données entre les écrans
  - [x] Adaptation des éléments d'interface (textes etc.) aux données (ex: nombre d'articles, prix)
  - [x] Toutes les fonctionnalités de calcul de taxes, catégories...
- **Écran "Anciennes listes"**
  - [x] Enregistrement des listes dans la base de données locale

## Tâches restantes
- **Écran d'accueil**
  - [ ] Cartes des 2-3 dernières listes
- **Écran de composition de la liste de courses**
  - [ ] Bouton de retour au menu + confirmation
  - [ ] Modification d'un article
- **À l'échelle de l'application**
  - [ ] Contraintes de validation dans les formulaires en fonction des données
- **Écran "Produits enregistrés"**
  - [ ] Enregistrement des produits dans la base de données locale
  - [ ] Récupération des informations d'un produit en cas de code-barres connu

## Scénario et questions
### Scénario
Notre application est à but utilitaire. Nous souhaitons donc principalement tester la facilité et la rapidité d'utilisation de l'application lors des courses (succession d'ajouts d'articles).

Lors des tests, nous viendrons avec 3 à 5 articles à scanner. Leur catégorie peut varier, et un des articles n'a volontairement pas de code-barres. Nous fournirons une étiquette pour chaque produit (comme en magasin) à partir de laquelle le testeur pourra renseigner le prix dans l'application.  
Nous accueillerons les testeurs et leur proposerons les 2 scénarios suivants :

> Vous entrez dans un magasin pour faire de petites courses. Vous avez un budget de 30 CAD. Avant de scanner un premier article, vous lancez l'application et paramétrez ce budget. Puis, scannez chaque article à votre rythme. Vous pouvez remplir des informations facultatives pour mieux vous y retrouver plus tard. Une fois terminé, n'oubliez pas de sauvegarder la liste pour garder une trace de ces achats à l'avenir.

> Vous revenez faire des courses. Vous savez ce que vous voulez et vous êtes pressés. Refaites les mêmes courses (en scannant tous les articles puis en sauvegardant la liste) le plus vite possible.

Pendant les tests, nous prendrons garde au temps mis par le testeur pour finir ses courses ainsi qu'au nombre de fois où le testeur se serait senti perdu, hésitant, ou aurait commis des détours inutiles dans le chemin d'utilisation de l'application.

### Questions
Dans le même esprit que celui du scénario, nos questions s'axent essentiellement sur la facilité d'utilisation et l'utilité de notre application.

- Votre expérience avec l'application (les courses en général) était-elle agréable ? Pourquoi ?
- Sur une échelle de 1 (très mauvaise) à 5 (très bonne), comment jugez-vous la navigation dans l'application ?
- Sur une échelle de 1 (inutile) à 5 (très utile), comment évaluez-vous l'utilité de l'application (pour comprendre les taxes gérer son budget...) ?
- Y a-t-il une fonctionnalité qui vous a manqué / que vous auriez trouvé intéressant d'avoir lors de votre utilisation ?
- Une fois le développement terminé, seriez-vous prêts à utiliser l'application lors de vos courses ? Pourquoi ?