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

# Rapport d'avancement

## Tâches réalisées
> Bien qu'il s'agisse de la version finale pour ce cours, de nombreuses fonctionnalités (dont certaines sont des fonctionnalités clés) restent à implémenter. Elles seront décrites plus bas.

- **Écran "Ajout d'un article"**
  - [x] Enregistrement des produits dans la base de données locale
- **Écran "Tous les articles enregistrés"**
  - [X] Récupération des informations des produits depuis la base de données

## Tâches restantes
> Ces fonctionnalités ne pourront pas être implémentées dans le cadre du projet scolaire par manque de temps
- **Écran d'accueil**
  - [ ] Cartes des 2-3 dernières listes
- **Écran de composition de la liste de courses**
  - [ ] Bouton de retour au menu + confirmation
  - [ ] Modification d'un article
- **À l'échelle de l'application**
  - [ ] Contraintes de validation dans les formulaires en fonction des données
- **Écran "Produits enregistrés"**
  - [ ] Récupération des informations d'un produit en cas de code-barres connu
- **Écran de scan**
  - [ ] Reconnaissance de texte pour compléter automatiquement le prix et le nom d'un nouvel article rien qu'en scannant son étiquette
- **Apparence de l'application**
  - [ ] Actualiser le style (couleurs, police, formes)
  - [ ] Ajouter un retour haptique lors de certaines actions (comme l'appui de bouton) ou évènements (jauge de budget remplie à 80% par exemple)
  - [ ] Réécriture mineure du code (pour terminer les traductions etc.)
  - [ ] Animations et transitions
  - [ ] Ajouter une icône personnalisée à l'application

## Bugs connus
- Général
  - [ ] Quand le téléphone passe en mode veille, la session actuelle (composition de la liste) est perdue et il faut recommencer.
- **Écran "Ajout d'un produit"**
  - [ ] Appuyer sur le bouton retour pour retourner au scan de l'article n'affiche pas la caméra
  - [ ] Quand on prend une photo, si on décide de la modifier, puis qu'on annule, une image vide est insérée

# Tests d'utilisabilité
## Rappel du scénario
Lors des tests, nous viendrons avec 3 à 5 articles à scanner. Leur catégorie peut varier, et un des articles n'a volontairement pas de code-barres. Nous fournirons une étiquette pour chaque produit (comme en magasin) à partir de laquelle le testeur pourra renseigner le prix dans l'application.
Nous accueillerons les testeurs et leur proposerons les 2 scénarios suivants :

> Vous entrez dans un magasin pour faire de petites courses. Vous avez un budget de 30 CAD. Avant de scanner un premier article, vous lancez l'application et paramétrez ce budget. Puis, scannez chaque article à votre rythme. Vous pouvez remplir des informations facultatives pour mieux vous y retrouver plus tard. Une fois terminé, n'oubliez pas de sauvegarder la liste pour garder une trace de ces achats à l'avenir.

> Vous revenez faire des courses. Vous savez ce que vous voulez et vous êtes pressés. Refaites les mêmes courses (en scannant tous les articles puis en sauvegardant la liste) le plus vite possible.

Pendant les tests, nous prendrons garde au temps mis par le testeur pour finir ses courses ainsi qu'au nombre de fois où le testeur se serait senti perdu, hésitant, ou aurait commis des détours inutiles dans le chemin d'utilisation de l'application.

## Résultats des tests d'utilisabilité
**Temps moyen pour accomplir la tâche : 4min25 (max: 5min)**
> Cela correspond environ à **53s / (nouvel) article**

### SUS
#### Résultats sous forme de graphiques

<div align="center"><kbd>
<img src="https://github.com/user-attachments/assets/ac1f5233-632f-4615-9020-3b5a24b8e640" alt="Besoin d'un technicien" height="200"/>
<img src="https://github.com/user-attachments/assets/c3e99d0d-5ab2-4e23-8d00-8396bb4156bb" alt="Facile à utiliser" height="200"/>
<img src="https://github.com/user-attachments/assets/c47ef372-f976-40ba-95f1-0fef25442399" alt="Fonctionnalités intégrées" height="200"/>
<img src="https://github.com/user-attachments/assets/9f7bb06c-1545-4c77-b2da-0928f45f1060" alt="Inutilement complexe" height="200"/>
<img src="https://github.com/user-attachments/assets/c7a64c4f-e2f5-45a0-b86a-fa00e45cebb6" alt="Lourd à utiliser" height="200"/>
<img src="https://github.com/user-attachments/assets/47a2ef29-4bb5-41ce-9ed0-a528d9fb313a" alt="Senti en confiance" height="200"/>
<img src="https://github.com/user-attachments/assets/f1527c3c-c91a-44d3-bff8-3f015b29a5f0" alt="Trop d'incohérence" height="200"/>
<img src="https://github.com/user-attachments/assets/6437b463-1f22-4b5b-8afa-0db6bd2f61fc" alt="Utiliser fréquemment" height="200"/>
<img src="https://github.com/user-attachments/assets/4aa3faf0-6315-42dd-a494-64ea065e62df" alt="Apprendront à utiliser" height="200"/>
<img src="https://github.com/user-attachments/assets/cba76b37-1929-4eda-89cd-ee2e631d23ca" alt="Beaucoup apprendre" height="200"/>
<img src="https://github.com/user-attachments/assets/febb87d4-ea6c-412a-bcc2-4c48469332a7" alt="Navigation dans l'app" height="200"/>
</kbd></div>

#### Interprétation et retours

Le constat le plus important est que selon les testeurs, l'application semble **simple à utiliser mais très laborieuse**.  
En effet, selon les diagrammes, ils ne semblent pas avoir besoin d'aide pour utiliser l'application, la navigation dans l'application semble bonne et le système est relativement facile à utiliser. En plus, le nombre "d'erreurs" (distractions etc.) relevé est faible.  
Cependant, certains testeurs pensent qu'il y a beaucoup d'incohérences dans le système, que l'application est trop lourde à utiliser, qu'elle est inutilement complexe et que les fonctionnalités ne sont pas forcément bien intégrées.

Pour être plus précis, ce qui leur semblait le plus fastidieux était de devoir entrer les prix et autres informations manuellement. C'est ce qui a créé la plus grande frustration, ainsi que l'impossibilité de consulter les anciennes courses.  
Certains testeurs ne sont pas allés jusqu'au bout de la tâche (scanner tous les articles) car cela nécessitait trop de temps ; un testeur n'a volontairement pas été jusqu'au bout de la tâche car elle était trop redondante.


La plupart ne se voient pas utiliser l'application car trop chronophage (flemme) par rapport a ce que cela leur rapporte, L'application ne donne en effet pas de gain de temps dans l'immédiat, surtout en ce qui concerne le fait de faire les courses. Il y a aussi la confusion concernant le fait que l'application ne se définit pas clairement comme une application de gestion de budget ou une application de gestion de courses.

Certains testeurs ont déclaré :
> "J'utiliserai pas parce que j'ai la flemme."

> "J'ai pas compris le but de l'application."

### SEQ
<div align="center"><kbd>
<img src="https://github.com/user-attachments/assets/c59ff85d-c132-409f-81df-e67ae9e7b639" alt="Difficulté de la tâche" height="200"/>
</kbd></div>

#### Interprétation
Cela confirme l'hypothèse qu'on a émise avant : la difficulté de la tâche à réaliser est considérée comme moyenne car c'est le mélange entre la simplicité d'utilisation de l'application et la complexité du processus d'ajout des articles.

### "Erreurs" courantes
On a constaté deux comportements chez les utilisateurs :
- Tous les utilisateurs, même les plus pressés ont tenu à entrer toutes les données d'un article lors de son inscription (prix, catégorie, nom, photo) alors que seuls le prix et la catégorie sont obligatoires. Ils ont ignorés les indications "facultatif".
- Certains testeurs ne comprenaient pas la façon dont le budget fonctionne dans l'application. Lors du lancement de l'application, un participant ne savait pas quoi faire pour commencer (entrer un budget)

### Actions réalisées et prévues pour corriger ces problèmes
Depuis la version Beta, la consultation des anciennes listes de courses a été implémentée, répondant à cette frustration.

Pour la frustration principale liée à l'ajout manuel des informations d'un produit, nous n'avons pas eu le temps d'implémenter quoi que ce soit, mais nous avons réfléchi à plusieurs solutions :
- Relier l'application à une base de données collaborative en ligne (pas privilégié car on préfèrerait que l'application reste locale)
- Implémenter de la reconnaissance automatique de texte : après avoir scanné le code-barres, l'utilisateur scannerait l'étiquette du produit et l'application récupérerait automatiquement le prix et le nom du produit si elle le trouve
- Implémenter une reconnaissance d'image avec un grand réseau de neurones : l'utilisateur prendrait le produit en photo et le réseau de neurones pourrait prédire la catégorie du produit. L'utilisateur pourrait ensuite l'ajuster si elle est incorrecte.