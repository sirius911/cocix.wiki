Introduction & Généralités
==========================

Concept
-------

Nous allons créer un *Objet-CoCiX* *simulant* un organisme vivant :

Le **C**o**C**i**X**

Cet *Objet-CoCiX* aura des *paramètres* représentés dans le programme par des *attributs* de cet *Objet*. (génome, santé, identité, age etc…) et des *actions*, représentés par des *Méthodes* (Manger, Dormir, se Déplacer, se Reproduire etc…)

Elle aura des besoins vitaux et devra les satisfaire. (Manger, Dormir, se reproduire etc...).

Le logiciel devra faire “vivre” chaque Objet-CoCiX d’une façon autonome, tout en reproduisant les interactions entre les différents individus.

L’utilisateur pourra étudier et voir vivre ses **C**o**C**i**X**, il pourra voir l’évolution des générations de **C**o**C**i**X** et de leur patrimoine génétique. Il aura la possibilité de connaître à n’importe quelle moment, leur santé et leurs fonctions vitales et ce qu’elles font. Il pourra en outre, rajouter ou enlever des **C**o**C**i**X** et modifier leurs environnements.

Logiciel et langages
--------------------

### Les modules

Le logiciel sera composé de plusieurs modules indépendants :

-   Un module de l’utilisateur.

-   Un module contrôlant les .

-   Un module gérant l’environnement.

-   Un module de statistiques.

#### Module Utilisateur

Ce module doit permettre à l’utilisateur de gérer sa ’colonie’ de **C**o**C**i**X**. Il doit permettre de voir l’évolution des générations sur la carte Monde, mais aussi pouvoir modifier son environnement, ainsi que les états des **C**o**C**i**X**.

C’est dans ce module que l’utilisateur pourra modifier la vitesse du serveur, permettant ainsi de faire évoluer sa colonie plus ou moins vite.

#### Module 

Module Central du projet, ce module est autonome. Il gère l’ensemble de la base de données des **C**o**C**i**X**. Le module va prendre, une part une, les **C**o**C**i**X** vivants, et leur faire vivre une durée déterminée par l’utilisateur.

#### Module Environnement

Ce module s’occupe de la base de donnée **Monde**. Il doit mettre à jour les informations météorologiques. L’utilisateur pourra l’utiliser pour changer certaines caractéristiques comme *la température*, *l’hydrométrie*, *la radiation* etc …d’une région de la carte.

#### Module Statistiques

Ce module doit permettre à l’utilisateur, d’étudier les évolutions statistiques de sa colonie, tant du point de vue *systémique* (Évolution des états généraux des ) que *génétique* (Évolution du Génome et des maladies liées)

### Les langages

Les programmes et modules faisant vivre les ainsi que les différents cycles, seront écrit en **Programmation Objet**. La Base de Données sera gérée en ?TODO?.

Plusieurs modules pour les statistiques, les arbres généalogiques etc... sont écrit en SWI-PROLOG.

Les programmes seront hébergés sur un serveur personnel, ce serveur fonctionnant en permanence 24h/24, les utilisateurs devront se connecter sur un compte pour accéder à la gestion de leurs **C**o**C**i**X**. La gestion et la consultation se fera par l’intermédiaire de page en html/php sur un serveur **APACHE**.
