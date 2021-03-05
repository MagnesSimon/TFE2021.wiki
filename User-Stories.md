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

[Maquette choix utilisateur](https://github.com/MagnesSimon/TFE2021/blob/main/Maquettes/Choix%20utilisateur.PNG)

***

### _**US02: Liste des matériaux**_ <br>
En tant qu'utilisateur bureau, je souhaite, à l'ouverture de l'application, avoir une liste des matériaux disponibles dans mon stock afin de savoir ce qu'il y a dans mon stock.

<details>
<summary>Détails</summary>

Lorsque l'on ouvre l'application, on arrive sur un écran affichant la liste des matériaux dans le stock récupéré depuis la base de données.<br>
La liste se présente sous la forme d'un tableau contenant les colonnes suivantes:

* Nom de l'élément
* Catégorie
* Référence
* Finition
* Quantité minimale
* Quantité en stock

Chaque titre de colonne est cliquable et permet d'effectuer u tri croissant/décroissant ou alphabétique/alphabétique inverse.<br>
Sur le haut de l'écran se trouvent différents boutons permettant d'accéder à différentes fonctionnalités.

En haut à gauche de la liste se trouve un menu déroulant permettant de sélectionner le pôle:

* Tous
* Petits accessoires
* Profils
* Silicone

En haut à droite de la liste se trouve un champ de recherche. (Voir US: champ de recherche)

A coté de la liste se trouve un bouton "Détails" lorsque l'on clique dessus, cala affiche plus de détails concernant l'élément. (voir US détails d'un élément)

</details>

[Maquette Liste éléments](https://github.com/MagnesSimon/TFE2021/blob/main/Maquettes/Liste%20%C3%A9l%C3%A9ments.PNG)

***

### _**US03: Barre de navigation**_ <br>
En tant qu'utilisateur bureau, je souhaite avoir une barre de navigation afin de naviguer entre les différents menu de l'application.

<details>
<summary>Détails</summary>
Dans le haut de chaque page de l'application coté "Bureau", une barre de navigation est présente. Dans cette barre de navigation se trouvent différents onglets permettant de naviguer vers chaque page du site. Lorsque l'on clique sur un onglet, l'utilisateur est redirigé vers la page correspondante. <br>
Les onglets présent sur la barre de navigation sont les suivants:

* Liste des matériaux
* Matériaux à recommander
* Historique
* Ajouter un élément
* Choix type d'utilisateur

<br>_Critères d'acceptation:_ <br>
Lorsque l'on se trouve sur une page du site, l'onglet correspondant est grisé pour montrer qu'on est dans celui-ci.
</details>

[Maquette barre de navigation](https://github.com/MagnesSimon/TFE2021/blob/main/Maquettes/barre%20de%20navigation.PNG)

***

### _**US04: Champ de recherche (Bureau)**_ <br>
En tant qu'utilisateur bureau, je souhaite avoir une barre de recherche afin de gagner du temps.

<details>
<summary>Détails</summary>
En haut du tableau contenant tous les matériaux et du tableau contenant les matériaux en pénurie dans l'onglet "Matériaux en pénurie" et dans l'onglet "Historique" se trouve un champ de recherche.

Dans ce champ de recherche, on encode le nom du matériaux et lorsque l'on clique sur le bouton "valider", cela adapte le tableau pour n'afficher que les matériaux correspondants à la recherche effectuée.<br>


<br>_Critères d'acceptation:_ <br>
Lorsque l'on commence à taper le nom d'un matériau, cela affiche une petite liste des possibilités en fonction de ce qui a été entré dans le champ.<br>
Lorsque l'on clique sur une des possibilité proposée, cela effectue la recherche avec cette donnée encodée.<br>
Si il n'y a pas de résultat avec les données encodée dans le champs de recherches, cela affiche un message indiquant qu'il n'y a aucun résultat.

</details>

***

### _**US05: Ajout d'éléments à la liste**_ <br>
En tant qu'utilisateur bureau, je souhaite pouvoir ajouter un éléments à la liste des matériaux afin d'élargir mon catalogue.

<details>
<summary>Détails</summary>

Lorsque l'on accède à l'onglet "Ajouter un élément" depuis la barre de navigation, on arrive sur une nouvelle page. Sur cette page se trouve deux boutons: ajouter une catégorie (Voir US: ajout de catégorie) et ajouter un fournisseur (Voir US: Ajouter fournisseur).

En dessous de ces deux boutons, se trouve un formulaire permettant d'ajouter un élément. Le formulaire contient les champs suivants:

* Nom élément
* Catégorie
* Matériau
* Référence
* Finition
* Effet finition
* Fournisseur
* Quantité minimale
* Quantité en stock
* Dimensions avec les sous-champs suivants: Longueur, Largeur, Hauteur, Diamètre, entre-axe
* Description

Au bas du formulaire se trouve un bouton "Valider" qui permet de valider l'ajout de l'élément lors du clic. Lorsque l'ajout de l'élément est validé, les données du formulaire sont envoyées vers la base de données.<br>


<br>_Critères d'acceptation:_ <br>
Le champ "Nom élément" doit être non null.<br>
La référence encodée ne peux pas être déjà existante dans la base de données. <br>
Le champ catégorie est un menu déroulant contenant toutes les catégorie existante dans la base de données.<br>
Le champ "Finition" doit être non null. Le champ "Effet Finition" peut être null<br>
Le champ "Matériaux peut être null"
Le champ "Fournisseur" est une liste déroulante contenant le nom de tous les fournisseur présent dans la base de données.<br>

Le champ quantité minimale est un nombre entier positif. Si ce champ n'est pas rempli, il est marqué avec la valeur 0.<br>
Le champ quantité en stock est un nombre entier positif. Si ce champ n'est pas rempli, il est marqué avec la valeur 0.<br>
Pour les dimensions, les champs peuvent être null et peuvent être des chaîne de caractères.<br>
Le champ "description" peut être null.<br>

Chaque champ obligatoire est marqué avec un caractère étoile. <br>
Si un ou plusieurs champs ne sont pas remplis correctement, lorsque l'on clique sur le boutons valider, un pop-up affiche un message indiquant que certaines données sont invalides. et en dessous de chaque champs contenant des données invalides, un message en rouge est affiché et indique la nature du problème. Exemple: "Veuillez saisir un nombre entier positif".

</details>

[Maquette ajout d'élément](https://github.com/MagnesSimon/TFE2021/blob/main/Maquettes/Ajouter%20%C3%A9l%C3%A9ment.PNG)

***

### _**US06: Suppression d'un matériau de la liste**_ <br>
En tant qu'employé du bureau, je souhaite pouvoir supprimer un élément de la liste des matériaux  afin de le retirer de mon catalogue.
<details>
<summary>Détails</summary>

Dans la liste des matériaux présents dans le stock, à l'extrémité droite du tableau, se trouve un petit bouton (croix rouge) qui permet lors du clic de supprimer la ligne. Un pop-up apparait avec un message d'avertissement et un bouton pour confirmer la suppression afin de ne pas faire de suppression par erreur. <br>
Lorsqu'une ligne est supprimée, les données de cette ligne sont aussi supprimé de la base de données. Un message indiquant la suppression est envoyer vers l'historique.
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

### _**US09: Image de l'élément**_ <br>
En tant qu'utilisateur "bureau", je souhaite pouvoir voir la photo des éléments de mon stock afin de mieux les différencier.

<details>
<summary>Détails</summary>
Sur chacune des listes du bureau (liste de tout les éléments, historique, matériaux à recommander), lorsque l'on survole avec la souris la case "Nom élément", une photo de l'élément s'affiche par dessus la liste.
</details>

***

### _**US10: Historique**_ <br>
En tant qu'utilisateur bureau, je souhaite avoir accès à un historique afin d'être informé de mes mouvements de stock.

<details>
<summary>Détails</summary>
Dans la page "historique" se trouve une liste des matériaux qui ont subi une modification. La liste se présente sous forme de tableau avec les colonnes suivantes:

* Date de modification
* Heure de modification
* Nom de l'élément
* Référence
* Finition
* Quantité minimale ajustée (+2, -2, 0 dans le cas ou ce n'est pas la quantité min qui a changé)
* Quantité ajustée (+2, -2, 0 dans le cas ou ce n'est pas la quantité qui a changé)


<br>_Critères d'acceptation:_ <br>
La barre de navigation est présente en haut de la page<br>
En haut à gauchede la liste de l'historique se trouve un menu déroulant permettant de choisir un pôle: Tous, Petits accessoires, Profils, Silicone.<br>
En haut à droite de la liste de l'historique se trouve un champ de recherche.<br>
La liste est triée de manière chronologique sur la date et l'heure. (du plus récent au plus ancien)<br>
Lorsque une quantité modifiée (en stock ou minimale) est négative, la case est dans une couleur rouge.<br>
Lorsque une quantité modifiée (en stock ou minimale) est positive, la case est dans une couleur verte.

</details>

[Maquette Historique](https://github.com/MagnesSimon/TFE2021/blob/main/Maquettes/Historique.PNG)

***

### _**US11: Matériaux en pénurie**_ <br>
En tant qu'utilisateur bureau, je souhaite avoir accès à la liste des matériaux dont la quantité est inférieur au seuil minimal afin de préparer mes commande vers les fournisseur.

<details>
<summary>Détails</summary>
Dans la page "Matériaux en pénurie" se trouve une liste de tout les éléments du stock dont la quantité actuelle est en dessous de la quantité minimale.
La liste se présente sous forme de tableau avec les colonnes suivantes:

* Nom du matériaux
* Référence
* Quantité minimale
* Quantité actuelle
* Déficit 
* Fournisseur
* Commande en cours 

A droite du chaque ligne du tableau, se trouve un bouton permettant de marqué le matériau comme "Commander" et "Reçu".

_Critères d'acceptation:_ <br>
En haut de la page se trouve la barre de navigation.<br>
En haut à gauche du tableau se trouve un menu déroulant permettant de sélectionner un pôle spécifique: Tous, Petits accessoires, Profils, Silicone.<br>
En haut à droite se trouve un champ de recherche.<br>

Le déficit est une valeur calculée: Quantité minimale - Quantité en stock. <br>
La case commande en cours accepte deux valeur: "Oui" et "Non". Par défaut la valeur est "Non". Lorsque cette valeur est "Non" La case est de couleur rouge, si la valeur est "Oui" la case est de couleur verte.<br>
Lorsque la valeur de la case "Commande en cours" est "Non", un bouton avec marqué "Commande lancée" est présent. Au clic de ce bouton, la valeur de "Commande en cours" passe à "Oui".<br>
Lorsque la valeur de la case "Commande en cours" est "Oui", un bouton avec marqué "Commande reçue" est présent. Au clic de ce bouton, un champ apparait permettant d'encodé le nombre de pièce reçu. Cette valeur encodée doit être un entier positif et est additionné avec la valeur de quantité en stock. Si la valeur du stock repasse au dessus de la valeur minimale, la ligne est retirée du tableau. 
</details>

[Maquette Pénurie](https://github.com/MagnesSimon/TFE2021/blob/main/Maquettes/En%20p%C3%A9nurie.PNG)

***

### _**US12: Fiche de commande**_ <br>
En tant qu'utilisateur "bureau", je souhaite pouvoir générer une fiche de commande afin de facilité la commande de matériaux.

<details>
<summary>Détails</summary>


</details>

***

### _**US12: Liste éléments (Atelier)**_ <br>
En tant qu'utilisateur atelier, je souhaite avoir une liste des matériaux dans le stock afin de manipuler cette liste.

<details>
<summary>Détails</summary>
Après avoir choisi le type d'utilisateur "atelier", on arrive sur une page affichant une liste des matériaux du stock sous forme de tableau comprenant les colonnes suivantes:

* Nom élément
* Référence
* Finition
* Quantité disponible

En plus de ces champs, se trouvent les boutons suivants
* Enlever 1. 
* Enlever plusieurs. 
* Ajouter

Au clic sur le bouton "enlever 1": cela soustrait 1 à la quantité en stock et envoie la nouvelle donnée à la base de données.(Voir US 13)<br>
Au clic sur le bouton "enlever plusieurs", cela ouvre un champs dans lequel on encode un nombre entier positif non nul. Cette données est soustraite à la valeur du stock et la nouvelle valeur du stock est envoyer ers la DB.(Voir US 13) <br>
Au clic sur le bouton "Ajouter", cela ouvre un champs dans lequel on encode un nombre entier positif non nul. Cette données est additionnéeà la valeur du stock et la nouvelle valeur du stock est envoyer ers la DB.(Voir US 13) <br>

Lorsque l'on clique sur le titre des colonnes "Nom du matériaux" et "Référence" cela permet d'effectuer un tri par ordre alphabétique / alphabétique inverse sur la colonne sélectionnée.

_Critères d'acceptation:_ <br>
Dans les champs ouvert suite au clic avec les boutons "enlever plusieurs" et "ajouter", un bouton pour fermer cet onglet est présent. Et un bouton valider est présent.
Dans les champs ouvert suite au clic avec les boutons "enlever plusieurs" et "ajouter", la valeur encodée doit être de type Integer non nulle et de valeur positive. Si ce n'est pas respecter, le bouton validé affiche un pop up indiquant que la valeur encodée est incorrect. <br>
</details>

[Maquette liste élément atelier](https://github.com/MagnesSimon/TFE2021/blob/main/Maquettes/liste%20atelier.PNG)

***

### _**US13: Barre de recherche (Atelier)**_ <br>
En tant qu'utilisateur atelier, je souhaite avoir une barre de recherche pour les matériaux afin de gagner du temps.

<details>
<summary>Détails</summary>
En haut du tableau listant les matériaux se trouve une barre de recherche. Dans ce champ de recherche, on encode le nom du matériaux et lorsque l'on clique sur le bouton "valider", cela adapte le tableau pour n'afficher que les matériaux correspondants à la recherche effectuée.<br> 
A droite du champ de recherche se trouve un bouton croix permettant de revenir à la liste complète.<br>

<br>_Critères d'acceptation:_ <br>
Lorsque l'on commence à taper le nom d'un matériau, cela affiche une petite liste des possibilités en fonction de ce qui a été entré dans le champ.<br>
Lorsque l'on clique sur une des possibilité proposée, cela effectue la recherche avec cette donnée encodée.<br>
Si il n'y a pas de résultat avec les données encodée dans le champs de recherches, cela affiche un message indiquant qu'il n'y a aucun résultat.
</details>

***

### _**US14: Consommer un matériau (Atelier)**_ <br>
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
Pour le bouton " - " et le bouton " + ", l'utilisateur ne peut encoder que des chiffres entier positifs. <br>
L'utilisateur peut encoder une quantité qui entraine une valeur négative dans le stock. Dans ce cas un message est envoyé dans l'onglet "Historique" pour l'utilisateur bureau. Ce message indique qu'un élément du stock est passé en négatif et que par conséquent il y a une erreur dans ce stock.<br>
</details>

***

### _**US15: Détails d'un élément**_ <br>
En tant qu'utilisateur "bureau", je souhaite pouvoir voir les détails d'un élément afin de mieux me renseigner sur ceux-ci.

<details>
<summary>Détails</summary>

Dans l'onglet "Liste des éléments", à coté de chaque éléments (groupé par référence) se trouve un bouton "détails". Lorsque l'on clique sur ce bouton, un formulaire s'affiche par dessus la liste. Ce formulaire contient les champs suivants:

* Matériau
* Description
* Dimensions (Avec les sous-champs: Longueur, largeur, hauteur, diamètre, Entre-Axe)
* Fournisseur (avec les sous-champs suivants: Nom, mail, téléphone, code postal, localité, adresse)

En dessous, se trouve un bouton "Modifier" (Voir US: Modifier détails éléments)

_Critères d'acceptations:_ <br>
Si un champ ne contient pas de données correspondante en base de données, il sera marqué null<br>
Un bouton croix est présent pour fermer cette fenêtre.

</details>

[Maquette  Détails éléments](https://github.com/MagnesSimon/TFE2021/blob/main/Maquettes/d%C3%A9tails%20%C3%A9l%C3%A9ment.PNG)

***

### _**US16: Nouvelle catégorie**_ <br>
En tant qu'utilisateur "bureau", je souhaite pouvoir ajouter une catégorie afin d'adapter mes stocks.

<details>
<summary>Détails</summary>

Dans l'onglet "Ajouter un élément" se trouve un bouton "Ajouter catégorie/fournisseur", lorsque l'on clique sur celui-ci, on est redirigé vers une nouvelle fenêtre. <br>
Cette fenêtre contient la barre de navigation, un message indiquant que les champs en dessous permettent d'ajouter une catégorie. Les champs sont les suivants:

* Nom élément (champ texte éditable)
* Pôle (Menu déroulant avec les choix suivants: Petits accessoires, Profils, Silicone)

en bas de ces champs se trouve un bouton valider qui permet d'envoyer cette nouvelle catégorie dans la base de données.

_Critères d'acceptation:_ <br>
Les deux champs doivent être non null.<br>
Si les données sont invalides, lorsque l'on clique sur le bouton "valider", un message s'affiche indiquant que les données sont invalides. <br>
Si les données sont valides, au clic sur le bouton "valider", un message s'affiche indiquant le bon ajout de la nouvelle catégorie et un récapitulatif est envoyé vers l'historique.<br>
</details>

[Maquette ajout catégorie (et fournisseur)](https://github.com/MagnesSimon/TFE2021/blob/main/Maquettes/Ajout%20cat%C3%A9gorie%20ou%20fournisseur.PNG)

***

### _**US17: Nouveau fournisseur**_ <br>
En tant qu'utilisateur "bureau", je souhaite pouvoir ajouter un fournisseur afin d'adapter mes stocks.

<details>
<summary>Détails</summary>

Dans l'onglet "Ajouter un élément" se trouve un bouton "Ajouter catégorie/fournisseur", lorsque l'on clique sur celui-ci, on est redirigé vers une nouvelle fenêtre. <br>
En plus de la partie ajout de catégorie, cette fenêtre contient la barre de navigation, un message indiquant que les champs en dessous permettent d'ajouter un fournisseur. Les champs sont les suivants:

* Nom fournisseur (champ texte éditable)
* Mail fournisseur (champ texte éditable)
* Téléphone fournisseur (champ texte éditable)
* Adresse fournisseur (champ texte éditable)
* Localité (champ texte éditable)

en bas de ces champs se trouve un bouton valider qui permet d'envoyer cette nouvelle catégorie dans la base de données.

_Critères d'acceptation:_ <br>
Les champs "nom fournisseur" et "mail fournisseur" doivent être non null.<br>
Le champs "Localité doit être encodé avec une valeur existante dans la base de données. <br>
Si les données sont invalides, lorsque l'on clique sur le bouton "valider", un message s'affiche indiquant que les données sont invalides. <br>
Si les données sont valides, au clic sur le bouton "valider", un message s'affiche indiquant le bon ajout de la nouvelle catégorie et un récapitulatif est envoyé vers l'historique.<br>
</details>

[Maquette ajout fournisseur (et catégorie)](https://github.com/MagnesSimon/TFE2021/blob/main/Maquettes/Ajout%20cat%C3%A9gorie%20ou%20fournisseur.PNG)
