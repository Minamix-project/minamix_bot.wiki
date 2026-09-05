# Configuration RP

Cette page présente la configuration du système roleplay de Minamix.

Les commandes de configuration et de gestion des personnages sont réservées aux administrateurs.

## Définir le salon RP

Utilise :

```text
/setrpchannel #salon
```

Exemple :

```text
/setrpchannel #fiches-rp
```

Ce salon sera utilisé pour publier les fiches de personnages créées avec Minamix. 

## À quoi sert le salon RP ?

Lorsqu’un personnage est créé avec `/rpcreate`, Minamix publie sa fiche dans le salon RP configuré.

La fiche contient notamment :

- le nom du personnage ;
- son propriétaire ;
- son préfixe ;
- son image ;
- son identifiant de personnage.

Si aucun salon RP n’est configuré, Minamix utilise le salon dans lequel la commande est exécutée. 

## Vérifier la configuration

Tu peux utiliser :

```text
/config
```

Le salon RP apparaît dans la configuration générale du serveur.

Si le salon enregistré n’existe plus, Minamix l’indique comme introuvable. 

## Créer un personnage

Commande :

```text
/rpcreate
```

Elle permet de définir :

- le propriétaire ;
- le nom ;
- le préfixe ;
- l’image.

Une fois créé, le personnage est enregistré sur le serveur et sa fiche est publiée dans le salon RP.

La gestion complète est détaillée ici :

[Personnages RP](Personnages-RP)

## Modifier un personnage

Utilise :

```text
/rpedit @utilisateur
```

Tu peux ensuite choisir le personnage à modifier.

Il est possible de changer :

- son nom ;
- son préfixe.

## Modifier l’image

Commande :

```text
/rpimage @utilisateur image
```

Minamix demande ensuite quel personnage doit recevoir la nouvelle image.

La mise à jour est publiée dans le salon RP configuré. 

## Supprimer un personnage

Commande :

```text
/rpdelete @utilisateur
```

Minamix demande quel personnage supprimer puis affiche une confirmation avant d’effectuer l’action.

## Vérifier l’état des personnages

Les administrateurs peuvent utiliser :

```text
/rphealth
```

Cette commande permet de repérer les personnages dont l’image n’est plus correctement référencée ou qui utilisent encore une ancienne fiche.

Pour plus de détails :

[Diagnostic](Diagnostic)

## Nax

Chaque personnage possède son propre solde Nax.

Les utilisateurs peuvent le consulter avec :

```text
/rpbourse
```

Les administrateurs peuvent modifier ces soldes avec :

```text
/addnax
/removenax
```

Voir :

[Administration de l’économie](Administration-economie)

## Commandes

| Commande | Fonction |
|---|---|
| `/setrpchannel` | Définir le salon RP |
| `/config` | Vérifier le salon configuré |
| `/rpcreate` | Créer un personnage |
| `/rpedit` | Modifier un personnage |
| `/rpimage` | Changer son image |
| `/rpdelete` | Supprimer un personnage |
| `/rphealth` | Vérifier l’état des personnages RP |
| `/addnax` | Ajouter des Nax |
| `/removenax` | Retirer des Nax |

Voir aussi :

[Roleplay](Roleplay)  
[Personnages RP](Personnages-RP)  
[Dés et outils RP](Des-et-outils-RP)