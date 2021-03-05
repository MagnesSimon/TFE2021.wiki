## Description:

La société AGS (All Glasses Solutions) rencontre actuellement des difficultés dans la gestion de la consommation en temps réel des différents matériaux présents dans le stock et dans la gestion de celui-ci. Lorsque des matériaux sont utilisés partiellement/totalement, et/ou déplacés vers un chantier, le bureau ne possède aucune solution fiable pour connaître les quantités de matériaux consommées et les quantités restantes. Ce qui engendre souvent des pénuries dans les stocks et créé des retards à l’atelier et sur les chantiers. Ce qui nuit à l'image d'AGS.

Ce projet à pour but principal de résoudre ces problèmes de gestion de stock grâce au développement d'un outils de gestion des mouvements de stock personnalisé avec les spécificités des pièces utilisées pas AGS. L'application permettra de suivre les mouvements de stocks en temps réel dans l'atelier et le bureau.

L'application sera utilisé par deux types d'utilisateurs dans deux lieux différents et sur deux plateformes différentes. <br>

L'utilisateur dit "bureau" désigne un utilisateur travaillant depuis le bureau de la société AGS sur un ordinateur portable ou fixe. Cet utilisateur a besoin de pouvoir accéder à la totalités des fonctionnalités permettant de gérer les mouvements de stocks et la gestions des commandes, fournisseurs.

L'utilisateur dit "atelier" désigne un utilisateur travaillant depuis l'atelier de la société AGS depuis une tablette tactile. Cet utilisateur a besoin d'accéder à moins de fonctionnalités que l'utilisateur "bureau". Il doit simplement pouvoir modifier la quantité d'une pièce dans le stock.

Ces deux types d'utilisateurs utiliseront chacun une partie de l'application contenant uniquement les fonctionnalités nécessaires à leurs besoins.<br>
L'atelier est un hangar aménagé pour la découpe et manipulation de verres et miroirs. Le bureau est situé dans un bâtiment collé à l'atelier.<br>

Dans l'atelier sera présent une tablette tactile permettant d'encodé les pièces du stock consommées. En accord avec le client, cette solution semble être la plus adaptée. Une tablette tactile permet plus de mobilité, ce qui est important pour les utilisateurs "atelier" qui doivent constamment se déplacer d'un poste de travail à l'autre. L'aspect écran tactile permet l'encodage simple et rapide de données, une utilisation facile pour les utilisateur qui n'ont pas l'habitude d'utiliser quotidiennement des ordinateur et qui ne sont pas familier avec les pads tactile des ordinateurs portables. L'utilisation d'une souris imposerait aux utilisateurs d'avoir accès à un support pour poser l'ordinateur, ce qui n'est pas possible sur tous les postes de travail de l'atelier. <br>
Les risques de bris, chutes, ou salissures sont minimes car dans l'atelier, les matériaux les plus lourds manipulés sont en verres, ce qui ne produit pas de poussière.

***

## *Besoin de _l'utilisateur bureau_*    

### *1. Choix Utilisateur*
- 1.1. Je dois pouvoir choisir le type d'utilisateur auquel je correspond.
- 1.2. Je dois pouvoir changer de type d'utilisateur.
### *2 Navigation*
- 2.1. Je dois pouvoir naviguer entre tous les onglets de l'application à tout moment.
### *3. Liste des éléments du stock*
- 3.1. Je dois pouvoir afficher la liste complète des éléments du stock.
- 3.2. Je dois pouvoir choisir d'afficher uniquement les éléments du stock repris dans un certains pôle.
- 3.3. Je dois pouvoir trier les éléments du stock sur base de leurs noms, catégorie, référence.
- 3.4. Je dois pouvoir effectuer une recherche basé sur le nom ou la référence d'un élément.
- 3.5. Je dois pouvoir afficher une photo d'un élément voulu.
- 3.6. Je dois pouvoir afficher la totalité des caractéristiques d'un élément.
### *4. Mouvements des stocks*
- 4.1. Je dois pouvoir modifier la quantité d'un élément voulu dans le stock.
- 4.2. Je dois pouvoir ajouter un nouvel élément dans le stock.
- 4.3. Je dois pouvoir enlever un élément dans le stock.
- 4.4. Je dois pouvoir définir et modifier une valeur minimale pour chacun des éléments du stock.
- 4.5. Je dois pouvoir modifier toutes les caractéristiques d'un élément du stock.
### *5. Historique*
- 5.1. Je dois pouvoir accéder à un historique des mouvements du stock.
- 5.2. Je dois pouvoir supprimer une entrée de l'historique.
### *6. Eléments en pénurie*
- 6.1. Je dois pouvoir afficher une liste des éléments du stock considéré en pénurie car leurs quantités sont en dessous de la valeur minimale.
- 6.2. Je dois pouvoir générer un document de commande pour les éléments en pénurie.
- 6.3. Je dois pouvoir marqué qu'un élément du stock en pénurie a été commandé.
- 6.4. Je dois pouvoir marqué que la commande d'un élément à été réceptionnée.
### *7. Gestion de catégorie*
- 7.1. Je dois pouvoir ajouter une nouvelle catégorie ainsi que ses caractéristiques dans le système.
- 7.2. Je dois pouvoir afficher une liste complète des catégories et de leurs caractéristiques
### *8. Gestion des fournisseur*
- 8.1. Je dois pouvoir ajouter un nouveau fournisseur ainsi que ses caractéristiques dans le système.
- 8.2. Je dois pouvoir afficher une liste complète des fournisseurs et de leurs caractéristiques.

## *Besoin de _l'utilisateur atelier* 
### *1. Choix Utilisateur*
- 1.1. Je dois pouvoir choisir le type d'utilisateur auquel je correspond.
- 1.2. Je dois pouvoir changer de type d'utilisateur.
### *2. Liste des éléments du stock*
- 2.1. Je dois pouvoir afficher la liste complète des éléments du stock.
- 2.2. Je dois pouvoir effectuer une recherche basé sur le nom ou la référence d'un élément.
- 2.3. Je dois pouvoir afficher une photo d'un élément voulu.
### *3. Mouvements des stocks*
- 3.1. Je dois pouvoir encoder un retrait de 1 unité pour un élément du stock voulu.
- 3.2. je dois pouvoir encoder un retrait de plusieurs unités pour un élément du stock voulu.
- 3.3. Je dois pouvoir encoder un ajout de plusieurs unités pour un élément du stock voulu.

***

Les différents besoins sont présent de manière plus détaillée et sous forme de users stories [ici](https://github.com/MagnesSimon/TFE2021/wiki/User-Stories)


