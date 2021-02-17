### Distinction entre les utilisateurs <br>
* "L'utilisateur bureau" désigne l'employé travaillant au bureau sur l'application PC.
* "L'utilisateur atelier" désigne les ouvriers travaillant dans l'atelier ayant accès à l'application mobile.

***

### _**US01: Choix de l'utilisateur**_ <br>
En tant qu'utilisateur, je souhaite pouvoir indiquer si je suis  un "utilisateur bureau" ou un "utilisateur atelier" afin d'avoir accès aux fonctionnalités que j'ai besoin.

<details>
<summary>Détails</summary>
La première page du site comporte deux boutons( "Utilisateur bureau" et "Utilisateur atelier") permettant de choisir quel type d'utilisateur je suis.
Lorsque je clique sur un des deux boutons, je suis redirigé vers la partie du site correspondante.


<br>_Critères d'acceptation:_<br>
Après avoir sélectionner un type d'utilisateur, sur chaque page se trouvera un bouton permettant de revenir aux choix de l'utilisateur.
</details>

***

### _**US02: Liste des matériaux**_ <br>
En tant qu'utilisateur bureau, je souhaite, à l'ouverture de l'application, avoir une liste des matériaux disponibles dans mon stock afin de savoir ce qu'il y a dans mon stock.

<details>
<summary>Détails</summary>

Lorsque l'on ouvre l'application, on arrive sur un écran affichant la liste des matériaux dans le stock récupéré depuis la base de données.<br>
La liste se présente sous la forme d'un tableau contenant les colonnes suivantes:
* Nom
* Quantité
* Catégorie 
* Valeur minimale 

Chaque titre de colonne est cliquable et permet d'effectuer u tri croissant/décroissant ou alphabétique/alphabétique inverse.<br>
Sur le haut de l'écran se trouvent différents boutons permettant d'accéder à différentes fonctionnalités.
</details>

***

### _**US03: Champ de recherche (Bureau)**_ <br>
En tant qu'utilisateur bureau, je souhaite avoir une barre de recherche afin de gagner du temps.

<details>
<summary>Détails</summary>
En haut du tableau contenant tous les matériaux et du tableau contenant les matériaux en pénurie se trouve un champ de recherche. Dans ce champ de recherche, on encode le nom du matériaux et lorsque l'on clique sur le bouton "valider", cela adapte le tableau pour n'afficher que les matériaux correspondants à la recherche effectuée.<br>


<br>_Critères d'acceptation:_ <br>
Lorsque l'on commence à taper le nom d'un matériau, cela affiche une petite liste des possibilités en fonction de ce qui a été entré dans le champ.<br>
Lorsque l'on clique sur une des possibilité proposée, cela effectue la recherche avec cette donnée encodée.<br>
Si il n'y a pas de résultat avec les données encodée dans le champs de recherches, cela affiche un message indiquant qu'il n'y a aucun résultat.
</details>

***

### _**US04: Barre de navigation**_ <br>
En tant qu'utilisateur bureau, je souhaite avoir une barre de navigation afin de naviguer entre les différents menu de l'application.

<details>
<summary>Détails</summary>
Dans le haut de chaque page de l'application, une barre de navigation est présente. Dans cette barre de navigation se trouvent différents onglets permettant de naviguer vers chaque page du site. Lorsque l'on clique sur un onglet, l'utilisateur est redirigé vers la page correspondante. <br>
Les onglets présent sur la barre de navigation sont les suivants:

* Liste des matériaux
* Historique
* A recommander

<br>_Critères d'acceptation:_ <br>
Lorsque l'on se trouve sur une page du site, l'onglet correspondant est grisé pour montrer qu'on est dans celui-ci.
</details>

***

### _**US05: Ajout d'éléments à la liste**_ <br>
En tant qu'utilisateur bureau, je souhaite pouvoir ajouter un éléments à la liste des matériaux afin d'élargir mon catalogue.

<details>
<summary>Détails</summary>

En haut de l'écran d'accueil de l'application se trouvent un bouton permettant d'accéder à un formulaire. Dans ce formulaire sont présents différents champs:

* Nom
* Quantité
* Quantité minimale
* Catégorie

Au bas du formulaire se trouve un bouton "Ajouter" qui permet de valider l'ajout de l'élément lors du clic. Lorsque l'ajout de l'élément est validé, les données du formulaire sont envoyées vers la base de données.<br>


<br>_Critères d'acceptation:_ <br>
Chaque champs du formulaire doit être remplis avec des données valides. (chaîne de caractères pour le nom et la catégorie et nombre entier pour la quantité et quantité minimale. <br>
Le nom du matériau ne doit pas être déjà existant dans la base de données.<br>
</details>

***

### _**US06: Suppression d'un matériau de la liste**_ <br>
En tant qu'employé du bureau, je souhaite pouvoir supprimer un élément de la liste des matériaux  afin de le retirer de mon catalogue.
<details>
<summary>Détails</summary>

Dans la liste des matériaux présents dans le stock, à l'extrémité droite du tableau, se trouve un petit bouton (croix rouge) qui permet lors du clic de supprimer la ligne. Un pop-up apparait avec un message d'avertissement et un bouton pour confirmer la suppression afin de ne pas faire de suppression par erreur. <br>
Lorsqu'une ligne est supprimée, les données de cette ligne sont aussi supprimé de la base de données.
</details>

***

### _**US07: Changer la quantité d'un matériau**_ <br>
En tant qu'utilisateur du bureau, je souhaite pouvoir modifier la quantité d'un matériau affichée dans la liste afin de corriger les quantités dans mes stocks.

<details>
<summary>Détails</summary>
Sur le tableau de la liste des matériaux, lorsque l'on clic sur la case "quantité" d'une ligne, une fenêtre s'ouvre avec un champ contenant la quantité actuellement encodée dans le système. On peux alors encoder une nouvelle valeur et valider à l'aide d'un bouton.<br>
Lorsque la nouvelle valeur est enregistrée un message récapitulatif du changement est généré et sera disponible dans l'onglet "Historique".<br>


<br>_Critère d'acceptation:_ <br>
La données rentrée doit obligatoirement être une donnée valide (nombre entier supérieur ou égal à 0) sinon un message d'erreur apparaît indiquant que la donnée est invalide.
</details>

***

### _**US08: Changer la quantité minimale d'un matériau**_ <br>
En tant qu'utilisateur bureau, je souhaite pouvoir modifier la quantité minimale d'un matériau de mon stock afin d'adapter ma gestion de stock.

<details>
<summary>Détails</summary>
Sur le tableau de la liste des matériaux, lorsque l'on clic sur la case "quantité minimale" d'une ligne, une fenêtre s'ouvre avec un champ contenant la quantité minimale actuellement encodée dans le système. On peux alors encoder une nouvelle valeur et valider à l'aide d'un bouton.<br>
Lorsque la nouvelle valeur est enregistrée un message récapitulatif du changement est généré et sera disponible dans l'onglet "Historique".<br>


<br>_Critère d'acceptation_ <br>
La données rentrée doit obligatoirement être une donnée valide (nombre entier supérieur ou égal à 0) sinon un message d'erreur apparaît indiquant que la donnée est invalide.
</details>

***

### _**US09: Historique**_ <br>
En tant qu'utilisateur bureau, je souhaite avoir accès à un historique afin d'être informé de mes mouvements de stock.

<details>
<summary>Détails</summary>
Dans la page "historique" se trouve une liste des matériaux qui ont subi une modification. La liste se présente sous forme de tableau avec les colonnes suivantes:

* Date de modification
* Heure de modification
* Nom du matériau
* Quantité ajustée (+2, -2, 0 dans le cas ou ce n'est pas la quantité qui a changé)
* Quantité minimale ajustée (+2, -2, 0 dans le cas ou ce n'est pas la quantité qui a changé)


<br>_Critères d'acceptation:_ <br>
La liste est triée de manière chronologique sur la date et l'heure (du plus récent au plus ancien)
</details>

***

### _**US10: Matériaux en pénurie**_ <br>
En tant qu'utilisateur bureau, je souhaite avoir accès à la liste des matériaux dont la quantité est inférieur au seuil minimal afin de préparer mes commande vers les fournisseur.

<details>
<summary>Détails</summary>
Dans la page "Matériaux en pénurie" se trouve une liste de tout les éléments du stock dont la quantité actuelle est en dessous de la quantité minimale.
La liste se présente sous forme de tableau avec les colonnes suivantes:

* Nom du matériaux
* Quantité actuelle
* Quantité minimale
* Déficit 
* Commande en cours (Oui si la commande de ce matériau a déjà été passée, sinon non)

</details>

***

### _**US12: Liste des matériaux (Atelier)**_ <br>
En tant qu'utilisateur atelier, je souhaite avoir une liste des matériaux dans le stock afin de manipuler cette liste.

<details>
<summary>Détails</summary>
Après avoir choisi le type d'utilisateur "atelier", on arrive sur une page affichant une liste des matériaux du stock sous forme de tableau comprenant les colonnes suivantes:

* Nom du matériau
* Catégorie
* Quantité disponible

Lorsque l'on clique sur le titre des colonnes "Nom du matériaux" et "Catégorie" cela permet d'effectuer un tri par ordre alphabétique / alphabétique inverse sur la colonne sélectionnée.
</details>

***

### _**US12: Barre de recherche (Atelier)**_ <br>
En tant qu'utilisateur atelier, je souhaite avoir une barre de recherche pour les matériaux afin de gagner du temps.

<details>
<summary>Détails</summary>
En haut du tableau listant les matériaux se trouve une barre de recherche. Dans ce champ de recherche, on encode le nom du matériaux et lorsque l'on clique sur le bouton "valider", cela adapte le tableau pour n'afficher que les matériaux correspondants à la recherche effectuée.<br>


<br>_Critères d'acceptation:_ <br>
Lorsque l'on commence à taper le nom d'un matériau, cela affiche une petite liste des possibilités en fonction de ce qui a été entré dans le champ.<br>
Lorsque l'on clique sur une des possibilité proposée, cela effectue la recherche avec cette donnée encodée.<br>
Si il n'y a pas de résultat avec les données encodée dans le champs de recherches, cela affiche un message indiquant qu'il n'y a aucun résultat.
</details>

***

### _**US13: Consommer un matériau**_ <br>
En tant qu'utilisateur atelier, je souhaite pouvoir encoder le nombre de matériaux que j'ai consommé afin d'adapter le stock.

<details>
<summary>Détails</summary>
Sur la tableau listant les matériaux, la case "Nom du matériau" est cliquable. Lorsque l'on clique dessus, une fenêtre apparaît avec différents boutons.

* Un bouton " -1 ". 
* Un bouton " - ".
* Un bouton " + ".

Si on clique sur le bouton " -1 ": la quantité de ce matériau dans le stock est diminué de 1. <br>
Si on clique sur le bouton " - ": un champ apparaît permettant d'encoder la quantité exacte que l'atelier consomme ainsi qu'un bouton valider.<br>
Si on clique sur le bouton " + ": un champ apparaît permettant d'encoder la quantité exacte que l'atelier consomme ainsi qu'un bouton valider.(Ce bouton existe pour permettre à un utilisateur atelier de corriger une erreur dans le stock). 

Lors de chaque changement dans le stock, un message est généré et il apparait dans l'onglet "historique" pour l'utilisateur bureau. Ce message indique le matériau consommé et en quelle quantité.

_Critères d'acceptation:_ <br>
Pour le bouton " - " et le bouton " + ", l'utilisateur ne peut encoder que des chiffres entier. <br>
L'utilisateur peut encoder une quantité qui entraine une valeur négative dans le stock. Dans ce cas un message est envoyé dans l'onglet "Historique" pour l'utilisateur bureau. Ce message indique qu'un élément du stock est passé en négatif et que par conséquent il y a une erreur dans ce stock.<br>
</details>