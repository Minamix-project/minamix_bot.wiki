# FAQ

Cette page répond aux questions les plus fréquentes concernant Minamix.

## Pourquoi certaines commandes n’apparaissent pas ?

Certaines commandes sont réservées aux administrateurs.

Pour être reconnu comme administrateur par Minamix, tu dois disposer de l’une de ces permissions Discord :

- **Administrateur** ;
- **Gérer le serveur**. 

Voir :

[Permissions](Permissions)

## Comment voir toutes les commandes ?

Tu peux utiliser :

```text
/help
```

ou consulter :

[Toutes les commandes](Commandes)

Les catégories administrateur de `/help` ne sont affichées que si tu possèdes les permissions nécessaires.

## Comment consulter mon argent ?

Utilise :

```text
/balance
```

Pour découvrir toutes les fonctions économiques :

[Économie](Economie)

## Comment gagner des coins ?

La commande principale est :

```text
/work
```

Des gains peuvent également être obtenus grâce aux messages selon la configuration économique du serveur.

Certains salons peuvent être exclus de ces gains.

Voir :

[Économie](Economie)  
[Salons ignorés et exceptions](Exceptions)

## Pourquoi mes messages ne rapportent rien ?

Plusieurs raisons sont possibles :

- le salon est exclu des gains ;
- les gains par message sont configurés à 0 ;
- une autre règle économique du serveur empêche le gain.

Un administrateur peut vérifier les salons exclus avec :

```text
/listecoignore
```

et la configuration avec :

```text
/economyconfig
```

## Comment acheter un rôle ?

Commence par afficher la boutique :

```text
/shop
```

Tu peux ensuite utiliser les boutons ou :

```text
/buy numéro
```

Voir :

[Boutique et objets](Boutique-et-objets)

## Pourquoi je ne peux pas acheter un article ?

Vérifie notamment :

- que tu as assez de coins ;
- que l’article existe toujours ;
- que Minamix peut attribuer le rôle correspondant.

Si le problème concerne l’attribution du rôle, un administrateur doit vérifier les permissions et la hiérarchie des rôles.

## Comment voir mes personnages RP ?

Utilise :

```text
/rplist
```

Pour consulter leur bourse :

```text
/rpbourse
```

Voir :

[Personnages RP](Personnages-RP)

## Puis-je créer moi-même un personnage RP ?

Non. La commande `/rpcreate` fait partie des commandes administrateur de Minamix. 

Un administrateur doit créer le personnage pour toi.

## Comment vérifier les personnages RP ?

Un administrateur peut utiliser :

```text
/rphealth
```

Cette commande vérifie les personnages RP et signale notamment les images qui doivent être renvoyées.

Voir :

[Diagnostic](Diagnostic)

## Comment lancer un dé ?

Exemple simple :

```text
/roll d20
```

Pour afficher directement l’aide :

```text
/roll help
```

Voir :

[Dés et outils RP](Des-et-outils-RP)

## Comment signaler mon absence ?

Utilise :

```text
/afk
```

Lorsque tu reviens :

```text
/back
```

## Où voir les nouveautés de Minamix ?

Utilise :

```text
/changelog
```

## Une commande ne fonctionne pas, que faire ?

Consulte d’abord :

[Problèmes fréquents](Problemes-frequents)

Si tu es administrateur, tu peux également utiliser :

```text
/health
```

et :

```text
/config
```