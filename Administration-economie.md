# Administration de l’économie

Les administrateurs disposent de plusieurs commandes pour configurer et gérer l’économie de leur serveur.

Cette page concerne uniquement les commandes d’administration.

## Voir la configuration économique

Utilise :

```text
/economyconfig
```

Sans paramètre, la commande affiche la configuration actuelle du serveur.

Elle indique notamment :

- le gain minimum et maximum de `/work` ;
- le délai entre deux utilisations de `/work` ;
- les gains par message ;
- les gains pour les messages longs ;
- le solde initial ;
- le plafond maximum d’un solde. 

## Modifier les gains de /work

Tu peux modifier le gain minimum et maximum.

Exemple :

```text
/economyconfig work_gain_min:100 work_gain_max:500
```

Le minimum ne peut pas être supérieur au maximum. 

## Modifier le délai de /work

Le délai est configuré en minutes.

Exemple :

```text
/economyconfig work_cooldown_minutes:10080
```

`10080` minutes correspondent à 7 jours.

La valeur doit être supérieure à zéro. 

## Gains par message

Minamix peut attribuer automatiquement des coins lorsqu’un membre envoie un message.

Les paramètres disponibles sont :

```text
message_gain_min
message_gain_max
```

Il existe aussi des valeurs spécifiques pour les messages d’au moins 1000 caractères :

```text
message_gain_long_min
message_gain_long_max
```

Ces valeurs peuvent être modifiées avec `/economyconfig`. 

## Solde initial

Le paramètre :

```text
starting_balance
```

définit le montant attribué initialement à un nouveau membre.

Exemple :

```text
/economyconfig starting_balance:1000
```

## Plafond des soldes

Le paramètre :

```text
balance_cap
```

permet de définir un montant maximum.

Exemple :

```text
/economyconfig balance_cap:100000
```

Utiliser `0` désactive le plafond. 

Le solde initial ne peut pas être supérieur au plafond configuré.

## Ajouter de l’argent

Commande :

```text
/addmoney @utilisateur montant
```

Exemple :

```text
/addmoney @Membre 500
```

Cette commande ajoute directement des coins au membre sélectionné.

## Retirer de l’argent

Commande :

```text
/removemoney @utilisateur montant
```

Exemple :

```text
/removemoney @Membre 250
```

Cette commande retire des coins du solde du membre.

## Ajouter un article à la boutique

Commande :

```text
/additem
```

La commande demande :

| Paramètre | Description |
|---|---|
| `role` | Rôle Discord associé |
| `prix` | Prix en coins |
| `nom` | Nom affiché dans la boutique |
| `exclusif` | Article standard ou exclusif |
| `description` | Description optionnelle |

Le prix doit être supérieur à zéro. 

Exemple :

```text
/additem role:@VIP prix:5000 nom:VIP
```

Un article exclusif est affiché séparément dans `/shop`. 

## Modifier un article

Utilise :

```text
/edititem numéro
```

Cette commande permet de modifier un article déjà présent dans la boutique.

Le numéro correspond à celui affiché avec `/shop`.

## Supprimer un article

Utilise :

```text
/removeitem numéro
```

Exemple :

```text
/removeitem 3
```

L’article correspondant est retiré de la boutique.

## Donner un article à un membre

Commande :

```text
/giveitem numéro @utilisateur
```

Cette commande permet d’attribuer directement un article à un membre.

Une option permet également de choisir si le prix doit être déduit de son solde.

## Gérer les Nax

Les Nax sont associés aux personnages RP.

Pour ajouter des Nax :

```text
/addnax @utilisateur montant
```

Pour en retirer :

```text
/removenax @utilisateur montant
```

Ces commandes concernent la partie RP de l’économie.

Voir aussi :

[Personnages RP](Personnages-RP)

## Statistiques économiques

Utilise :

```text
/economystats
```

Cette commande affiche des statistiques générales concernant l’économie du serveur.

## Réinitialiser les soldes

Commande :

```text
/resetbalances
```

Cette commande permet de remettre les soldes économiques du serveur à zéro.

Comme cette action affecte l’ensemble de l’économie, elle doit être utilisée avec précaution.

## Salons sans gains

Certains salons peuvent être exclus des gains automatiques.

Les commandes associées sont :

```text
/addecoignore
/removeecoignore
/listecoignore
```

La configuration est expliquée ici :

[Salons ignorés et exceptions](Exceptions)

## Résumé des commandes

| Commande | Fonction |
|---|---|
| `/economyconfig` | Voir ou modifier la configuration |
| `/addmoney` | Ajouter des coins |
| `/removemoney` | Retirer des coins |
| `/additem` | Ajouter un article |
| `/edititem` | Modifier un article |
| `/removeitem` | Supprimer un article |
| `/giveitem` | Donner un article |
| `/addnax` | Ajouter des Nax |
| `/removenax` | Retirer des Nax |
| `/economystats` | Voir les statistiques |
| `/resetbalances` | Réinitialiser les soldes |

Voir aussi :

[Économie](Economie)  
[Boutique et objets](Boutique-et-objets)  
[Salons ignorés et exceptions](Exceptions)