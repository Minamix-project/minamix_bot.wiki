# Personnages RP

Minamix permet de créer et gérer plusieurs personnages RP pour les membres d’un serveur.

Les commandes de création, modification et suppression sont réservées aux administrateurs.

## Voir ses personnages

Pour consulter tes personnages :

```text
/rplist
```

Pour consulter les personnages d’un autre membre :

```text
/rplist @utilisateur
```

La liste affiche notamment le nom, le préfixe, l’image et la date de création de chaque personnage.

## Créer un personnage

Commande :

```text
/rpcreate
```

Accès : Administrateur

La commande demande :

| Paramètre | Description |
|---|---|
| `user` | Propriétaire du personnage |
| `name` | Nom du personnage |
| `prefix` | Préfixe utilisé pour le personnage |
| `image` | Image du personnage |

Exemple de préfixe :

```text
Aria:
```

Le nom doit faire entre 1 et 100 caractères.

Le préfixe doit faire entre 1 et 20 caractères et ne peut pas être trop proche d’un préfixe déjà utilisé sur le serveur.

L’image doit être un fichier image et ne peut pas dépasser 8 Mo. 

Lors de la création, Minamix publie également une fiche du personnage dans le salon RP configuré. Si aucun salon RP n’est configuré, le salon dans lequel la commande est utilisée est utilisé à la place. 

## Modifier un personnage

Commande :

```text
/rpedit @utilisateur
```

Accès : Administrateur

Minamix affiche les personnages appartenant au membre sélectionné.

Après avoir choisi le personnage, il est possible de modifier :

- son nom ;
- son préfixe.

Les mêmes limites s’appliquent :

- nom : 1 à 100 caractères ;
- préfixe : 1 à 20 caractères ;
- le préfixe ne doit pas être trop proche de celui d’un autre personnage. 

Si aucune modification n’est effectuée, Minamix l’indique sans modifier le personnage.

## Changer l’image d’un personnage

Commande :

```text
/rpimage @utilisateur image
```

Accès : Administrateur

Après avoir lancé la commande, sélectionne le personnage concerné.

La nouvelle image doit être envoyée directement sous forme de fichier image. 

Minamix enregistre ensuite la nouvelle image et publie sa mise à jour dans le salon RP configuré, ou dans le salon actuel si aucun salon RP n’a été défini. 

## Supprimer un personnage

Commande :

```text
/rpdelete @utilisateur
```

Accès : Administrateur

Minamix affiche les personnages appartenant au membre sélectionné.

Après avoir choisi le personnage à supprimer, une confirmation est demandée avec plusieurs informations :

- nom du personnage ;
- préfixe ;
- propriétaire ;
- solde Nax ;
- date de création. 

La suppression n’est effectuée qu’après confirmation.

La fiche liée au personnage est également supprimée lorsque Minamix peut encore accéder au message correspondant. 

## Préfixes

Chaque personnage possède un préfixe.

Il permet à Minamix d’identifier le personnage utilisé dans le système RP.

Exemples :

```text
Aria:
John:
Mina:
```

Deux personnages ne peuvent pas utiliser des préfixes identiques ou trop similaires sur le même serveur.

## Bourse Nax

Chaque personnage possède également son propre solde Nax.

Pour le consulter :

```text
/rpbourse
```

ou pour un autre utilisateur :

```text
/rpbourse @utilisateur
```

La gestion des Nax par les administrateurs est détaillée dans la documentation d’administration.

## Résumé des commandes

| Commande | Fonction | Accès |
|---|---|---|
| `/rplist` | Voir les personnages | Utilisateur |
| `/rpbourse` | Voir la bourse Nax | Utilisateur |
| `/rpcreate` | Créer un personnage | Administrateur |
| `/rpedit` | Modifier le nom ou le préfixe | Administrateur |
| `/rpimage` | Modifier l’image | Administrateur |
| `/rpdelete` | Supprimer un personnage | Administrateur |

Voir aussi :

[Roleplay](Roleplay)  
[Configuration RP](Configuration-RP)