# Économie

Minamix possède un système d’économie propre à chaque serveur.

Les membres peuvent gagner des coins, consulter leur solde, acheter des articles dans la boutique et suivre leur classement. 

## Consulter son solde

La commande `/balance` affiche ton solde actuel.

```text
/balance
```

Accès : Utilisateur

## Gagner des coins

La commande `/work` permet de gagner des coins.

```text
/work
```

Le délai entre deux utilisations de `/work` dépend de la configuration économique du serveur.

Accès : Utilisateur

## Boutique

La commande `/shop` affiche la boutique configurée sur le serveur.

```text
/shop
```

Les articles disponibles et leurs prix dépendent de la configuration du serveur.

Accès : Utilisateur

## Acheter un article

La commande `/buy` permet d’acheter un article de la boutique.

```text
/buy numéro
```

Exemple :

```text
/buy 2
```

Le numéro correspond à l’article affiché dans `/shop`.

Les articles de la boutique peuvent notamment correspondre à des rôles Discord. 

Accès : Utilisateur

## Classement

La commande `/leaderboard` affiche le classement économique du serveur.

```text
/leaderboard
```

Le classement dispose d’un système de navigation pour parcourir les résultats. 

Accès : Utilisateur

## Découvertes

La commande `/discoveries` permet de consulter tes découvertes secrètes.

```text
/discoveries
```

Accès : Utilisateur

## Historique des transactions

La commande `/transactions` permet de consulter ton historique économique.

```text
/transactions
```

Les administrateurs peuvent également consulter l’historique d’un autre membre :

```text
/transactions @utilisateur
```

Accès : Utilisateur pour son propre historique. Administrateur pour consulter un autre membre.

## Administration de l’économie

Les administrateurs disposent de commandes supplémentaires pour gérer les soldes, les articles, les gains et les paramètres économiques du serveur.

Ces commandes sont détaillées dans la page :

[Administration de l’économie](Administration-economie)

## Commandes disponibles

| Commande | Fonction |
|---|---|
| `/balance` | Consulter son solde |
| `/work` | Gagner des coins |
| `/shop` | Afficher la boutique |
| `/buy` | Acheter un article |
| `/leaderboard` | Voir le classement |
| `/discoveries` | Voir ses découvertes |
| `/transactions` | Consulter l’historique économique |