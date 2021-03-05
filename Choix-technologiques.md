## Backend - NodeJs

Pour le backend, j'ai décidé d'utiliser le framework NodeJs pour les raisons suivantes :
* NodeJs est une technologie simple à prendre en main de base, utilisation le langage Javascript. Ayant déjà développer en javascript par le passé, cela nous permet de ne pas devoir réapprendre tout un nouveau langage et nous offre un gain de temps de développement.

* Le fait d'utiliser pour le frontend et le backend deux technologies Javascript nous permet la réutilisation de code et une division des tâches plus simple au sein du groupe.

* NodeJs est apprécié pour sa rapidité. Il utilise la version 8 du moteur développé par google qui permet de compiler très rapidement le javascript en code machine natif. Les tâches interagissant avec une base de données, les lectures/écritures dans les fichiers et les connexions réseaux sont plus rapide avec NodeJs plutôt qu'avec leurs concurrents.

* NodeJs possède une communauté très active, ce qui permet de trouver facilement et rapidement des solutions lorsque nous nous heurtons à un obstacle. De plus, NodeJs possède un gestionnaire de Node package (NPM) comprenant plus de 50 000 modules ce qui permet aux développeurs de construire les solutions les plus efficace possible. Le NPM maintint les modules isolés des autres projets, ce qui permet d'éviter les conflits de version.

* NodeJs permet d'avoir des performances optimales. Le fonctionnement de NodeJs est basé sur une boucle événementielle lui permettant de supporter de fortes montées en charge. L'utilisation de NodeJs en tant que serveur web permet de traiter un gros volume de requêtes simultanément de manière efficace.

* NodeJs est une technologie stable qui est utilisé et éprouvée par des géants du web tel que Netflix, Trello, PayPal, LinkedIn, Walmart, ... Une politique stricte concernant les mises à jour et le suivi de version en font une technologie stable et solide.


***

## Frontend - ReactJs

Pour le frontend, j'ai décidé d'utiliser la librairie ReactJs pour les raisons suivantes :

* ReactJs est doté d'une grande flexibilité et de bonne performances grâce à l'utilisation d'un DOM virtuel permettant au navigateur de ne se mettre à jour qu'en cas de besoin. React a l'avantage de limiter les interactions avec celui-ci.

* ReactJs n'impose pas de bibliothèque spécifique pour la data, il n'est que la partie "Vue" de l'interface. Cela permet une plus grande liberté dans les choix concernant la structure de l'interface.

* La communauté autour de ReactJs est bien plus grande que celle de ses concurrents, donc en cas de problème, trouver une solution en ligne, ou trouver un autre aide sera très rapide et facile. La grande communauté apporte aussi beaucoup de librairies compatibles, et de conseils de développement.

* React utilise une syntaxe spéciale appelée JSX qui permet de mixer l'HTML et le javascript. Cette syntaxe permet d'écrire facilement d'écrire nos composants.

* ReactJs permet de produire du code simple à lire et donc à comprendre. Cela permet de déterminer facilement quelles sont les fonctionnalités de notre application et donc aide à simplifier la maintenance de l'application. Cela rend également plus facile l'expansion des projets en React dans le temps.

***

## Base de données - MySQL

Pour la base de données, j'ai choisi d'utiliser MySQL pour les raisons suivantes :

* MySQL est le système de gestion de base de données le plus connu au monde. Il est maintenu par Oracle

* Les serveurs MySQL sont très rapides et performant.

* Malgré l'augmentation de plusieurs systèmes de base de données destinés à des fins modernes, MySQL reste populaire, même parmi les entreprises technologiques les plus évoluées. Netflix, Twitter, Slack et autres grandes marques ne sont que quelques-unes des millions d'entreprises qui utilisent MySQL sous une forme ou une autre.

* MySQL est très simple d'utilisation

* MySQL présente un moyen sans effort de communication dos à dos entre le client et le serveur. Cela facilite la mise à l'échelle des applications MySQL via de nombreux serveurs, réseaux ou systèmes cloud différents.

* MySQL dispose d'un système de sécurité permettant de gérer les personnes et machines pouvant accéder aux différentes bases

* Étant donné que MySQL existe depuis plus longtemps que la plupart des autres systèmes de base de données, vous avez accès à un plus grand nombre de besoins d'assistance. Ceci comprend la documentation réelle, sites de questions-réponses et, bien sûr, tutoriels en ligne.

Tous ces éléments font de MySQL un choix solide pour à peu près tout type de projet. Mais, bien sûr, il y a aussi quelques inconvénients. L'une d'elles est que MySQL stocke les données dans des tables, des lignes et des colonnes. En d'autres termes, à mesure que la taille de votre base de données augmente, il en va de même pour les ressources nécessaires pour accéder, analyser et utiliser ces données. Ce qui dans le cas de ce projet n'est pas très handicapant étant donné que la base de données sera constituée de quelques centaines de lignes par tables maximum. Ce qui n'est rien comparé aux grosses bases de données d'entreprise internationale.


