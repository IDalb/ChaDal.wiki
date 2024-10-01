# Projet ChaDal

## Concept général
Le projet *ChaDal* est une application mobile utilitaire visant à aider l'utilisateur à gérer son budget lorsqu'il fait ses courses au Québec.
Lorsque l'on fait des courses conséquentes, il peut être difficile de garder un budget, surtout quand les taxes ne sont pas indiquées comme au Québec.

En gardant note des produits achetés et de leur catégorie (pâtes, légumes, boissons...), *ChaDal* calcule automatiquement les taxes pour avoir une meilleure estimation de la somme totale et éviter les mauvaises surprises à la caisse.

## Caractéristiques principales (fonctionnalités)
* *Application entièrement locale (pas d'authentification)*
* Création et composition d'une liste de course :
  * Ajouter des produits :
    * Utilisation de la caméra pour scanner le code-barres d'un produit
    * Renseignement du prix, de la catégorie, du nom *(facultatif)* et d'une photo *(facultative)* du produit
    * Enregistrement des produits dans une base de données locale pour éviter de réécrire les données lors des courses ultérieures
  * Gérer les produits de la liste :
    * Modifier les informations d'un produit (prix, catégorie) en cas d'erreur
    * Changer la quantité achetée d'un produit
    * Supprimer un produit de la liste
  * Affectation d'un budget pour la liste de courses : l'utilisateur sera averti par une notification s'il s'approche de son budget maximum
* Sauvegarde et accès aux anciennes listes de courses pour suivre ses dépenses
* Accès à la base de données d'articles sauvegardés pour en modifier les informations

## Existants, concurrence, compétition
Nous désirons développer une solution au problème de gestion du budget lors des courses, mais il existait évidemment d'autres façons de contourner ce problème avant nous. Voici quelques exemples d'alternatives à notre projet qui existent déjà, sous différentes formes :
* [**Calcul Taxes Québec | TPS TVQ**](https://play.google.com/store/apps/details?id=com.McCoolGame.TauxQuebecIcitte) / [**Calcul Taxes Canada | TPS TVH**](https://play.google.com/store/apps/details?id=com.Intuitions.CanadaSalesTaxCalculator) *(développés par [Intuitions](https://play.google.com/store/apps/dev?id=6740862961051702553) / [Joseph Pellerin](https://apps.apple.com/ca/developer/joseph-pellerin/id1603155217?l=fr-CA))* : Ces deux applications mobiles, disponibles pour Android et iOS, permettent de calculer les taxes et les pourboires à partir d'une somme donnée. Une de ces applications se restreint aux taxes québecoises, alors que l'autre s'étend à tous les types de taxes au Canada. Ces applications ont l'avantage d'être simples à utiliser, mais elles ne sont pas spécifiquement faites pour les courses. Ainsi, elles prennent en entrée une somme totale (et ne permettent donc pas de lister des achats ou de choisir le type des produits achetés pour ajuster les taxes sur certains d'entre eux). En somme, elles sont là pour appliquer le pourcentage de taxe automatiquement.
* [**Calcul de TPS et TVQ**](https://wise.com/fr-ca/vat/calcul-taxes-tps-tvq) *(par [Wise](https://wise.com/))* : L'entreprise de transfert d'argent *Wise* a une page web dédiée à l'application des taxes québecoises à partir d'une somme totale, comme pour les deux applications précédentes. Comme ces dernières, la page web de Wise est assez directe et limitée en fonctionnalités ; elle se limite à une automatisation de l'application du pourcentage de taxe sur un nombre.
* [**Microsoft Excel**](https://www.microsoft.com/en-ca/microsoft-365/excel) / [**LibreOffice Calc**](https://www.libreoffice.org/discover/calc/) / [**Google Sheets**](https://workspace.google.com/products/sheets/) / [**ONLYOFFICE**](https://www.onlyoffice.com/)... : Ces logiciels de bureautique sont bien plus complexes que les précédentes options, car elles ne sont pas faites que pour les taxes. On peut y préparer des listes de courses complètes, complexes et flexibles, mais cela demande des compétences en programmation, une préparation et un temps conséquents. Certaines de ces logiciels ne sont disponibles que pour les ordinateurs de bureau, et même si d'autres sont aussi disponibles pour mobile, leurs interfaces à base de cases, dérivées de leurs variantes pour PC, ne sont pas toujours très adaptées et intuitives.
* **Calculatrice** *(physique ou numérique)* : Cette solution est peut-être la plus évidente lorsqu'il s'agit de faire les courses. Elle a l'avantage d'être très simple, portable et accessible (que ce soit l'objet ou l'application, intégrée par défaut dans Android et iOS). Elle permet aussi de faire des conversions de devises (CAD à Euros et inversement). Cependant, parfois, la somme se réinitialise et il faut la retaper. Aussi, il faut entrer les opérateurs ("+", "*") à chaque article, ce qui peut être fastidieux (surtout quand on veut calculer les taxes). Enfin, on n'a aucun historique des courses effectuées.
* **Bloc-notes** *(physique ou application)* : Comme la calculatrice, cette option est évidente et simple à mettre en place, aussi bien en format physique que numérique. Cependant, contrairement à la calculatrice, il faut faire tous les calculs de tête, ce qui peut être long et compliqué.

## Public cible (proto-personas)

### Sarah Thompson
22 ans  
Résidence : Chicoutimi  
Étudiante  
Revenu : Boursier

*« Il est dur de prévoir ses dépenses lorsque l’on a aucune idée du prix réel d’un article. »*

Sarah Thompson, 22 ans, étudiante à Chicoutimi, maîtrise bien la technologie et cherche à respecter un budget serré tout en évitant les coûts imprévus dus aux taxes. Avec des revenus limités et de fortes dépenses, elle oublie souvent de considérer les taxes lors de ses achats. Elle veut économiser pour ses études et préfère préparer ses repas pour éviter de manger à l’extérieur.

**Besoins**

* Respecter un budget strict : Elle a besoin de gérer efficacement ses finances pour éviter de dépasser son budget mensuel.
* Prendre en compte les taxes : Elle doit mieux anticiper les taxes lors de ses achats pour éviter les coûts imprévus.
* Économiser pour ses études : Elle doit mettre de l'argent de côté pour ses frais de scolarité et d'autres besoins essentiels.

**Frustrations**

* Oubli des taxes lors des achats : Elle se sent frustrée de ne pas toujours prendre en compte les taxes, surtout qu’il lui est impossible de savoir quels aliments sont taxés, et à quel prix.
* Taxes élevées au Québec : La taxe de vente élevée au Québec ajoute une pression supplémentaire à son budget serré.
* Difficulté à économiser : Elle a du mal à épargner pour ses frais de scolarité et autres dépenses importantes malgré ses efforts.


### Taylor Kal
30 ans  
Résidence : Montréal  
Développeuse  
Revenu : $30K–$40K

*« Je ne parviens pas à prévoir mes dépenses du mois à cause de toutes ces taxes ! »*

Taylor Kal, 30 ans, est développeuse de logiciels récemment installée à Montréal. Elle cherche à comprendre les prix et taxes alimentaires au Québec pour mieux gérer son budget tout en s’adaptant à sa nouvelle vie. Malgré des compétences technologiques modérées, elle a du mal avec les taxes locales et aimerait une application simple pour l’aider à naviguer ces coûts. Son objectif est de bâtir une stabilité financière tout en découvrant les pratiques locales de consommation.

**Besoins**

* Comprendre les prix et taxes : Taylor a besoin de connaître les prix des produits alimentaires et les taxes spécifiques au Québec pour mieux planifier ses dépenses.
* Utiliser une application conviviale : Elle souhaite une application simple qui l'aide à gérer son budget et à clarifier les coûts, y compris les taxes.
* Garder un suivi des dépenses : Taylor a besoin d’une application pour garder un suivi de ses courses pour prévoir les suivantes.

**Frustrations**

* Incompréhension des taxes locales : Taylor est frustrée de ne pas comprendre les taux de taxes et comment ils s'appliquent aux produits qu'elle achète.
* Manque d'outils pratiques : Elle a du mal à trouver des outils ou applications qui facilitent la gestion des prix et des taxes et en a marre de sortir sa calculatrice à chaque fois.
* Difficulté à s’organiser : Elle a du mal à faire ses comptes  et est incapable de prévoir le prix de ses prochaines courses à cause de son manque d’organisation.

### Harold Evans
67 ans  
Résidence : Gatineau  
Retraité  
Revenu : 90k

*« Je veux gérer mon budget sans me retrouver avec des frais inattendus à cause des taxes. Avec un revenu fixe, et il me faut des outils simples pour m'en sortir. »*

Harold Evans, 67 ans, est un ingénieur à la retraite vivant à Gatineau, QC. Avec un niveau de compétence technologique faible à modéré, il cherche à gérer son revenu fixe de retraite tout en évitant les surprises liées aux taxes spécifiques du Québec lorsqu'il fait ses courses. Il a parfois du mal à naviguer dans les applications ou à comprendre les outils financiers complexes, et a besoin de solutions simples et claires pour maintenir son indépendance financière et trouver les meilleures offres lors de ses achats.

**Besoins**

* Gérer un revenu fixe : Harold a besoin de surveiller attentivement ses dépenses pour rester dans les limites de son revenu de retraite.
* Éviter les surprises fiscales : Il veut comprendre les taxes spécifiques au Québec pour ne pas être pris au dépourvu à la caisse.
* Fonctionnalités claires : Il a besoin d'une application simple, avec des fonctionnalités claires, pour gérer son budget et les taxes.

**Frustrations**

* Difficulté avec la technologie : Harold trouve difficile de naviguer dans les applications ou d'utiliser des technologies complexes.
* Compréhension des taxes : Il se sent souvent confus par la structure fiscale du Québec, ce qui rend difficile la prévision des coûts.
* Recherche de bonnes affaires : Il est frustré lorsqu'il ne parvient pas à obtenir les meilleurs prix ou à bien gérer ses achats avec son revenu limité.



## Flux d'utilisation
Le flux d'utilisation est représenté ci-dessous.
> Notez qu'il s'agit du flux d'utilisation des fonctionnalités principales de notre projet. Si nous avons le temps de développer plus de fonctionnalités, elles se grefferont à ce flux initial.

<div align="center" width="80%"><kbd>
<img src="https://github.com/user-attachments/assets/c6b0736b-2e45-45d8-aa6e-6ab3167cac0b" alt="Flux d'utilisation"/>
</kbd></div>

Légende :
* Trait fléché : transition à sens unique
* Trait sans flèche : transition aller-retour
* Rectangle arrondi (vert et bleu) : État correspondant à un écran de l'application
* Rectangle gris : État ne correspondant _pas_ à un écran de l'application
* **Traits oranges / Rectangles arrondis bleus : Chemin idéal *(Happy path)***

## Croquis
Voici des croquis que nous avons dessiné pour différents écrans et aspects de notre application. Nous avons commencé par dessiner des croquis sur papier, chacun de son côté, puis nous avons rassemblé nos idées lors d'une visioconférence, ce qui explique que les croquis les plus récents (et les plus ressemblants au [prototype fil de fer](#prototype-fil-de-fer)) soient réalisés sous *Paint*.

### Écran d'accueil - Tableau de bord
<div align="center"><kbd>
<img src="https://github.com/user-attachments/assets/2a09c96c-06bc-4318-ae62-f7c8cf05e00e" alt="Croquis de l'écran d'accueil" height="200"/>
<img src="https://github.com/user-attachments/assets/932ee5a6-e67b-4dde-8366-f56fe98f1f13" alt="Croquis de l'écran d'accueil" height="200"/>
<img src="https://github.com/user-attachments/assets/2ead3b46-6386-46ec-969b-3a312dd4ca21" alt="Croquis de l'écran d'accueil" height="200"/>
<img src="https://github.com/user-attachments/assets/4233dd71-0e36-45c8-a43a-c5148c1bc250" alt="Croquis de l'écran d'accueil" height="200"/>
</kbd></div>

Nous avons fait des croquis de la page d'accueil car il s'agit du premier écran que l'utilisateur verra en lançant l'application. Vous voulions donc nous assurer qu'il soit le plus efficace possible. Parmi les idées qui ont émergé de nos croquis, celles que nous avons trouvées particulièrement intéressantes sont :
* Une barre de navigation avec des onglets en bas de l'écran, pour accéder à la liste des précédentes courses ou à celle des produits enregistrés
* L'affichage des dernières courses effectuées (environ 2) si l'utilisateur veut rapidement re-vérifier ses précédents achats sans avoir à aller dans un autre onglet pour fouiller dans la liste complète des précédentes courses
* Un espace clair et important (au moins 40% de l'écran) pour commencer une nouvelle liste de courses dès l'écran d'accueil (au lieu de cacher cette fonctionnalité derrière un bouton) afin d'accélérer cette tâche basique.

### Écran de composition de la liste de courses
<div align="center"><kbd>
<img src="https://github.com/user-attachments/assets/7aeb0b7d-5686-4b5e-8064-807909e2ce8e" alt="Croquis de l'écran de composition de la liste de courses" height="200"/>
<img src="https://github.com/user-attachments/assets/7e136151-57de-424d-8385-ed4d1857c067" alt="Croquis de l'écran de composition de la liste de courses" height="200"/>
<img src="https://github.com/user-attachments/assets/252caa28-f158-4794-a7ce-66b9afecf2c9" alt="Croquis de l'écran de composition de la liste de courses" height="200"/>
<img src="https://github.com/user-attachments/assets/c75dbe79-5d68-4562-8f2c-39ff40f6ee4a" alt="Croquis de l'écran de composition de la liste de courses" height="200"/>
<img src="https://github.com/user-attachments/assets/148b9630-2d4f-4a25-aaf0-750df6f428d6" alt="Croquis de l'écran de composition de la liste de courses" height="200"/>
<img src="https://github.com/user-attachments/assets/b2f53ef3-599d-4abf-83de-ea1a6fcddcd4" alt="Croquis de l'écran de composition de la liste de courses" height="200"/>
<img src="https://github.com/user-attachments/assets/6a8c3493-a5e1-495d-b754-039107e64c93" alt="Croquis de l'écran de composition de la liste de courses" height="200"/>
<img src="https://github.com/user-attachments/assets/948d09f9-27b3-4d5b-a7df-9b7bac3ed002" alt="Croquis de l'écran de composition de la liste de courses" height="200"/>
<img src="https://github.com/user-attachments/assets/037caa3c-5da9-4b8a-9935-fa128c2b5f23" alt="Croquis de l'écran de composition de la liste de courses" height="200"/>
</kbd></div>

Cet écran est celui sur lequel l'utilisateur passera sans doute le plus de temps. C'est pour cela que c'est l'écran pour lequel nous avons dessiné le plus de croquis. Parmi toutes nos idées, voici celles que nous avons trouvées les plus intéressantes :
* Des cartes (avec une image et du texte) pour représenter les articles dans le panier afin que cela soit plus visuel et aéré
* Une barre de progression horizontale du budget en bas de l'écran pour pouvoir clairement visualiser l'information
* Un bouton flottant pour ajouter un nouvel article, localisé en bas à droite, à la base du pouce, pour des raisons de praticité

### Carte représentant un produit dans la page de composition de la liste de courses
<div align="center"><kbd>
<img src="https://github.com/user-attachments/assets/5503af1d-d99b-4fe3-bb9c-8e37b664d6c3" alt="Croquis de la carte représentant un produit dans la page de composition de la liste de courses" height="200"/>
<img src="https://github.com/user-attachments/assets/857230f2-3d62-41ec-8f30-e701a8c9b26e" alt="Croquis de la carte représentant un produit dans la page de composition de la liste de courses" height="200"/>
</kbd></div>

Voici quelques croquis pour la carte représentant un article. Nous avions une idée plutôt claire de ce que nous voulions (une image en haut, avec le nom du produit et son prix en-dessous), donc les différences entre les croquis sont assez mineures.

### Écran d'ajout d'un article
<div align="center"><kbd>
<img src="https://github.com/user-attachments/assets/51565f28-0ad7-4f22-ad35-95949567537b" alt="Écran de la page d'ajout d'un article" height="200"/>
<img src="https://github.com/user-attachments/assets/1b59cc32-e7cc-43d2-a02b-83f30cda771c" alt="Écran de la page d'ajout d'un article" height="200"/>
<img src="https://github.com/user-attachments/assets/c0aaeeee-ba78-4c8e-a434-dedf3ae4249a" alt="Écran de la page d'ajout d'un article" height="200"/>
</kbd></div>

Voici quelques croquis pour l'écran d'ajout d'un nouveau produit. Dans cet écran, les utilisateurs renseignent des données. Certaines sont obligatoires (prix, catégorie), mais d'autres sont facultatives (nom, image). Le challenge était donc de mettre en évidence la différence entre les informations obligatoires et facultatives, afin que les utilisateurs pressés qui n'ont pas le temps de renseigner tous les détails ne se sentent pas obligés d'entrer toutes les informations et qu'ils ne se sentent ni perdus ni submergés.

### Écran de modification d'un article
<div align="center"><kbd>
<img src="https://github.com/user-attachments/assets/117c92f9-a29b-435c-a0c4-63d5be8fa017" alt="Croquis de l'écran de modification d'un article" height="200"/>
</kbd></div>

Cette page est essentiellement un formulaire dont les informations sont identiques à celles de la page d'ajout d'un article (prix, catégorie, nom et image). Nous n'avons donc pas fait beaucoup de croquis pour cette page car son architecture est assez simple.

## Prototype fil de fer
Voici les différents écrans du prototype fil de fer. Ils suivent le chemin idéal établi dans le [flux d'utilisation](#flux-dutilisation).

<div align="center"><kbd>
<img src="https://github.com/user-attachments/assets/5a67f7b1-20ee-474c-99fa-5c6cd9c03a1e" alt="Écran d'accueil" width="200"/>
<img src="https://github.com/user-attachments/assets/20575201-c99a-4b09-9aa8-7baccf5dd619" alt="Écran de composition des courses" width="200"/>
</kbd></div>


L'utilisateur est accueilli sur l'écran d'accueil, dans l'onglet "Tableau de bord". Il peut y consulter les deux dernières courses achevées ou même toutes les courses passées s'il appuie sur l'onglet "Anciennes listes". En appuyant sur "Produits", il peut voir et modifier les produits enregistrés au fur et à mesure de ses courses.

Le plus important néanmoins est la section "Nouvelle liste", depuis laquelle l'utilisateur peut commencer une nouvelle liste de course. Il peut au préalable sélectionner un budget ou pas.

Il arrive ensuite sur le second écran, l'écran de composition de la liste de courses. Sur cet écran, il peut voir les articles qu'il a déjà mis dans son panier ainsi que son total actuel. Une barre de progression indique la part du budget initial dépensée.

<div align="center"><kbd>
<img src="https://github.com/user-attachments/assets/964852e8-d246-4f85-a18c-2e2a517b2cbd" alt="Écran de scan" width="200"/>
<img src="https://github.com/user-attachments/assets/06da63ab-8d7d-4b14-9691-5dad45e671aa" alt="Écran d'ajout d'un nouvel article" width="200"/>
</kbd></div>


Dans l'écran de composition de la liste, en appuyant sur le bouton flottant "+", l'utilisateur arrive sur un troisième écran, depuis lequel il peut scanner le code-barres d'un produit. Une fois le code-barres scanné, il y a 2 situations : 
* Le code-barres n'a jamais été scanné auparavant : l'utilisateur est alors invité à renseigner un prix et une catégorie pour le produit sur un quatrième écran. Il peut également renseigner un nom et une image, bien que ce ne soit pas obligatoire. Une fois renseigné, le produit part dans le panier et l'utilisateur revient sur l'écran de composition de la liste de courses.
* Le code-barres a déjà été scanné auparavant : comme le prix et la catégorie ont déjà été renseignés l'article va directement dans le panier et l'utilisateur revient sur l'écran de composition de la liste de courses.
Si le produit n'a pas de code-barres (fruits/légumes, vrac...), l'utilisateur peut appuyer sur le bouton "Pas de code-barres" et entrer un prix et une catégorie pour le produit. Cependant, ces données ne seront pas sauvegardées, car il n'y a pas de code-barres associé.

<div align="center"><kbd>
<img src="https://github.com/user-attachments/assets/70ed3b75-a73c-480e-8d03-4c5b82d8d6f3" alt="Écran de fin des courses" width="200"/>
<img src="https://github.com/user-attachments/assets/6e8d2327-fc93-4001-a869-adc4db6718e6" alt="Écran de modification d'un article" width="200"/>
</kbd></div>

Dans l'écran de composition de la liste, si l'utilisateur appuie sur "Finir les courses", il arrive sur un dernier écran depuis lequel il peut renseigner un nom pour la liste de courses afin de la retrouver plus tard. En cliquant sur "Terminer", il revient sur le tableau de bord.

A tout moment lors de ses courses, l'utilisateur peut modifier les informations liées à un produit en appuyant dessus. Ce dernier écran n'est à priori pas dans le chemin idéal puisque dans le cas d'une utilisation parfaite, l'utilisateur renseignerait toutes les données correctement et n'aurait pas besoin de les modifier. Cependant, en pratique, l'utilisateur utilisera beaucoup cet écran. C'est pour ça que nous en avons quand même fait un prototype fil de fer.