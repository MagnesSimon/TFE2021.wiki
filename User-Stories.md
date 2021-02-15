### Distinction entre les utilisateurs <br>
* "L'utilisateur bureau" désigne l'employé travaillant au bureau sur l'application PC.
* "L'utilisateur atelier" désigne les ouvriers travaillant dans l'atelier ayant accès à l'application mobile.

***

### _**US01: Liste des matériaux**_ <br>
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

### _**US02: Ajout d'éléments à la liste**_ <br>
En tant qu'utilisateur bureau, je souhaite pouvoir ajouter un éléments à la liste des matériaux afin d'élargir mon catalogue.

<details>
<summary>Détails</summary>

En haut de l'écran d'accueil de l'application se trouvent un bouton permettant d'accéder à un formulaire. Dans ce formulaire sont présents différents champs:
* Nom
* Quantité
* Quantité minimale
* Catégorie

Au bas du formulaire se trouve un bouton "Ajouter" qui permet de valider l'ajout de l'élément lors du clic. Lorsque l'ajout de l'élément est validé, les données du formulaire sont envoyées vers la base de données.

_Critères d'acceptation_ <br>
Chaque champs du formulaire doit être remplis avec des données valides. (chaîne de caractères pour le nom et la catégorie et nombre entier pour la quantité et quantité minimale. <br>
Le nom du matériau ne doit pas être déjà existant dans la base de données.<br>
</details>

***

### _**US03: Suppression d'un matériau de la liste**_ <br>
En tant qu'employé du bureau, je souhaite pouvoir supprimer un élément de la liste des matériaux  afin de le retirer de mon catalogue.
<details>
<summary>Détails</summary>

Dans la liste des matériaux présents dans le stock, à l'extrémité droite du tableau, se trouve un petit bouton (croix rouge) qui permet lors du clic de supprimer la ligne. Un pop-up apparait avec un message d'avertissement et un bouton pour confirmer la suppression afin de ne pas faire de suppression par erreur. <br>
Lorsqu'une ligne est supprimée, les données de cette ligne sont aussi supprimé de la base de données.
</details>

***

### _**US04: Changer la quantité d'un matériau**_ <br>
En tant qu'utilisateur du bureau, je souhaite pouvoir modifier la quantité d'un matériau affichée dans la liste afin de corriger les quantités dans mes stocks.

<details>
<summary>Détails</summary>
Sur le tableau de la liste des matériaux, lorsque l'on clic sur la case "quantité" d'une ligne, une fenêtre s'ouvre avec un champ contenant la quantité actuellement encodée dans le système. On peux alors encoder une nouvelle valeur et valider à l'aide d'un bouton.<br>
Lorsque la nouvelle valeur est enregistrée un message récapitulatif du changement est généré et sera disponible dans l'onglet "Historique".
</details>
