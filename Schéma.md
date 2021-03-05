# Schéma relationnel

![schema relationnel](https://github.com/MagnesSimon/TFE2021/blob/main/Schema/schema%20relationnel_V6.PNG)

## Explication:
Un élément présent dans le stock est une entité appelée ici accessoire et est défini par:

* Sa référence _exemple: MN25300_
* La quantité minimale
* La quantité en stock

Un accessoire est décrit par ses *dimensions* qui se définissent par:
* Une Longueur
* Une largeur
* Une hauteur
* Un diamètre
* Une valeur entre-axe (Distance entre les deux attaches d'une poignée par exemple)

Un accessoire est également décrit par une *finition* qui se définit par:
* Le nom de la finition _exemple: chromé_
* L'effet de la finition _exemple: brossé, brillant, ..._

Un accessoire fait partie d'une *catégorie* qui est définie par:
* Le nom de la catégorie

Chaque catégorie fait partie d'un *pôle* qui est défini par:
* Le nom du pôle: _petits accessoires, profil, silicone_
* Le type de quantité: _unité, longueur_

Les accessoires sont caractérisés par des *caractéristiques* qui sont définies par:
* Le nom de l'accessoire _exemple: poignée de tirage ronde_
* Le matériau dans lequel est fait l'accessoire _exemple: inox AISI, zarmak_
* La quantité lors de la commande (1 pièces, 1 paires, lot de 5,...)
* Le détails (indication supplémentaires variée et optionnelle)
* Une image de l'accessoire

Lié aux caractéristiques, se trouve également une entité *fournisseur* qui est définie par:
* Son nom
* Son adresse mail
* Son numéro de téléphone
* Son adresse

Chaque fournisseur se situe dans une *localité* définie par:
* Son code postal
* Le nom de la localité

Pour les accessoires et ses caractéristiques, il existe également un *historique* qui permet d'avoir une traçabilité des mouvements des stocks et est défini par:
* La date et l'heure de la modification
* La quantité minimale ajustée (+2, -5, 0)
* La quantité en stock ajustée (+2, -5, 0)

***

# Schéma base de données

![Schéma base de données](https://github.com/MagnesSimon/TFE2021/blob/main/Schema/schemaBDD_V5.PNG)