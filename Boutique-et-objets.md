# Boutique et objets

La boutique de Minamix permet d’acheter des articles configurés par les administrateurs du serveur.

Les articles correspondent principalement à des rôles Discord et peuvent avoir des prix différents selon le serveur. 

## Voir la boutique

Utilise :

```text id="8ubkuv"
/shop
```

La boutique affiche les articles disponibles avec :

- leur numéro ;
- leur prix ;
- le rôle correspondant.

Les articles peuvent être répartis sur plusieurs pages. 

## Acheter un article

Tu peux acheter directement depuis la boutique avec le bouton correspondant à l’article.

Tu peux aussi utiliser :

```text id="po6xs8"
/buy numéro
```

Exemple :

```text id="n7do4b"
/buy 3
```

Le numéro correspond à celui affiché dans `/shop`.

Une confirmation est affichée avant l’achat. 

## Acheter sans connaître le numéro

Tu peux également lancer simplement :

```text id="hjta9x"
/buy
```

Minamix affiche alors une liste permettant de sélectionner l’article que tu veux acheter. 

## Prix des articles

Chaque article possède un prix défini par les administrateurs du serveur.

Ton solde doit être suffisant pour effectuer l’achat.

Tu peux consulter ton argent avec :

```text id="ez5a2m"
/balance
```

## Rôles exclusifs

Certains articles peuvent être définis comme exclusifs.

Ils sont affichés séparément des articles classiques dans la boutique. 

## Boutique vide

Si aucun article n’a encore été ajouté par les administrateurs, `/shop` indique simplement que la boutique est vide.

## Commandes

| Commande | Fonction |
|---|---|
| `/shop` | Voir la boutique |
| `/buy` | Sélectionner un article |
| `/buy numéro` | Acheter un article précis |
| `/balance` | Vérifier son solde |

Pour en savoir plus sur le fonctionnement général de l’économie :

[Économie](Economie)

Pour la gestion des articles côté administrateur :

[Administration de l’économie](Administration-economie)