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

Nom: Sarah Thompson

Age : 22 

Occupation : Etudiant

Revenu : Boursier

Ville : Chicoutimi

Sarah Thompson, 22 ans, étudiante à Chicoutimi, maîtrise bien la technologie et cherche à respecter un budget serré tout en évitant les coûts imprévus dus aux taxes. Avec des revenus limités et de fortes dépenses, elle oublie souvent de considérer les taxes lors de ses achats. Elle veut économiser pour ses études et préfère préparer ses repas pour éviter de manger à l’extérieur.

Citation : « il est dur de prévoir ses dépenses lorsque l’on a aucune idée du prix réel d’un article»

Besoins:

* Respecter un budget strict : Elle a besoin de gérer efficacement ses finances pour éviter de dépasser son budget mensuel.

* Prendre en compte les taxes : Elle doit mieux anticiper les taxes lors de ses achats pour éviter les coûts imprévus.

* Économiser pour ses études : Elle doit mettre de l'argent de côté pour ses frais de scolarité et d'autres besoins essentiels.

Frustration:

* Oubli des taxes lors des achats : Elle se sent frustrée de ne pas toujours prendre en compte les taxes, surtout qu’il lui est impossible de savoir quels aliments sont taxés, et à quel prix.

* Taxes élevées au Québec : La taxe de vente élevée au Québec ajoute une pression supplémentaire à son budget serré.

* Difficulté à économiser : Elle a du mal à épargner pour ses frais de scolarité et autres dépenses importantes malgré ses efforts.



Nom: Taylor Kal

Age : 30 

Occupation : Développeur

Revenu : $30K – $40K 

Ville : Montréal

Taylor Kal, 30 ans, est développeuse de logiciels récemment installée à Montréal. Elle cherche à comprendre les prix et taxes alimentaires au Québec pour mieux gérer son budget tout en s’adaptant à sa nouvelle vie. Malgré des compétences technologiques modérées, elle a du mal avec les taxes locales et aimerait une application simple pour l’aider à naviguer ces coûts. Son objectif est de bâtir une stabilité financière tout en découvrant les pratiques locales de consommation.

citation: « Je ne parviens pas à prévoir mes dépenses du mois à cause de toute ces taxes ! »

Besoins:

* Comprendre les prix et taxes : Taylor a besoin de connaître les prix des produits alimentaires et les taxes spécifiques au Québec pour mieux planifier ses dépenses.

* Utiliser une application conviviale : Elle souhaite une application simple qui l'aide à gérer son budget et à clarifier les coûts, y compris les taxes.

* Garder un suivi des dépenses:  Taylor a besoin d’une application pour garder un suivi de ses courses pour prévoir les suivantes.

Frustration:

* Incompréhension des taxes locales : Taylor est frustrée de ne pas comprendre les taux de taxes et comment ils s'appliquent aux produits qu'elle achète.

* Manque d'outils pratiques : Elle a du mal à trouver des outils ou applications qui facilitent la gestion des prix et des taxes et en a marre de sortir sa calculatrice à chaque fois.

* Difficulté à s’organiser: Elle a du mal à faire ses comptes  et est incapable de prévoir le prix de ses prochaines courses à cause de son manque d’organisation.


## Flux d'utilisation
Le flux d'utilisation est représenté ci-dessous.
> Notez qu'il s'agit du flux d'utilisation des fonctionnalités principales de notre projet. Si nous avons le temps de développer plus de fonctionnalités, elles se grefferont à ce flux initial.

<kbd><img src="https://github.com/user-attachments/assets/c6b0736b-2e45-45d8-aa6e-6ab3167cac0b" alt="Flux d'utilisation" /></kbd>

Légende :
* Trait fléché : transition à sens unique
* Trait sans flèche : transition aller-retour
* Rectangle arrondi (vert et bleu) : État correspondant à un écran de l'application
* Rectangle gris : État ne correspondant _pas_ à un écran de l'application
* **Traits oranges / Rectangles arrondis bleus : Chemin idéal *(Happy path)***

## Croquis
> À écrire !

## Prototype fil de fer

Nouvel article