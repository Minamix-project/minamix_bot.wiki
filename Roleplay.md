# Roleplay

Minamix propose plusieurs fonctions destinées aux serveurs roleplay.

Le système permet notamment de gérer des personnages, consulter leur bourse et utiliser des jets de dés.

## Voir ses personnages

Utilise :

```text id="yww09p"
/rplist
```

Cette commande affiche les personnages RP qui te sont associés.

Chaque personnage affiche notamment :

- son nom ;
- son préfixe ;
- son image ;
- sa date de création.

La liste peut contenir plusieurs pages lorsque tu possèdes beaucoup de personnages. 

## Voir les personnages d’un autre membre

Tu peux également préciser un utilisateur :

```text id="625sa0"
/rplist @utilisateur
```

Cela permet de consulter les personnages RP associés à ce membre. 

## Préfixes RP

Chaque personnage possède un préfixe.

Le préfixe sert à identifier le personnage utilisé dans le système RP.

Par exemple, un personnage peut avoir comme préfixe :

```text id="lghu87"
Aria:
```

Les préfixes sont définis lors de la création du personnage et doivent être uniques ou suffisamment différents des autres préfixes du serveur. 

## Bourse Nax

Chaque personnage RP peut disposer d’une bourse en Nax.

Pour consulter celle d’un de tes personnages :

```text id="9xzxyd"
/rpbourse
```

Si tu possèdes plusieurs personnages, Minamix te demande lequel tu veux consulter. 

Tu peux également consulter la bourse d’un personnage appartenant à un autre membre :

```text id="omwdiv"
/rpbourse @utilisateur
```

## Jets de dés

La commande `/roll` permet d’effectuer des jets de dés.

Exemple :

```text id="g0uc2o"
/roll 2d6+3
```

Minamix accepte plusieurs types d’expressions de dés. 

Pour afficher l’aide complète :

```text id="4v163w"
/roll help
```

Tu peux aussi utiliser :

```text id="9fj0ll"
/roll aide
```

## Création des personnages

La création d’un personnage est effectuée avec :

```text id="y7zdus"
/rpcreate
```

Cette commande est réservée aux administrateurs.

Lors de la création, plusieurs informations sont définies :

- le propriétaire du personnage ;
- son nom ;
- son préfixe ;
- son image.

L’image envoyée doit être un fichier image et sa taille est limitée à 8 Mo. 

La gestion complète des personnages est expliquée ici :

[Personnages RP](Personnages-RP)

## Commandes principales

| Commande | Fonction | Accès |
|---|---|---|
| `/rplist` | Voir ses personnages | Utilisateur |
| `/rplist @utilisateur` | Voir les personnages d’un membre | Utilisateur |
| `/rpbourse` | Voir la bourse Nax | Utilisateur |
| `/roll` | Lancer des dés | Utilisateur |
| `/rpcreate` | Créer un personnage | Administrateur |
| `/rpedit` | Modifier un personnage | Administrateur |
| `/rpimage` | Changer son image | Administrateur |
| `/rpdelete` | Supprimer un personnage | Administrateur |

Pour les fonctions de gestion :

[Personnages RP](Personnages-RP)

Pour configurer le système sur un serveur :

[Configuration RP](Configuration-RP)