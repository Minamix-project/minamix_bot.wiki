# Problèmes fréquents

Cette page regroupe les vérifications à effectuer lorsqu’une fonction de Minamix ne fonctionne pas comme prévu.

## Une commande n’apparaît pas

Vérifie d’abord si la commande est réservée aux administrateurs.

Minamix autorise ses commandes administrateur aux membres possédant :

- la permission **Administrateur** ;
- ou la permission **Gérer le serveur**. 

Voir :

[Permissions des commandes](Permissions-commandes)

## Minamix ne répond pas

Vérifie :

- que le bot est en ligne ;
- qu’il peut voir le salon ;
- qu’il peut envoyer des messages dans le salon ;
- que les commandes d’application Discord sont autorisées.

Un administrateur peut également essayer :

```text
/health
```

## Une commande administrateur est refusée

Vérifie que ton rôle possède bien **Administrateur** ou **Gérer le serveur**.

Avoir simplement un rôle nommé « Admin » ou « Modérateur » ne suffit pas si la permission Discord correspondante n’est pas activée. 

## Un salon de logs ne reçoit rien

Vérifie la configuration avec :

```text
/config
```

Puis vérifie que Minamix peut :

- voir le salon ;
- envoyer des messages ;
- intégrer des liens si nécessaire.

Si le salon a été supprimé, `/config` peut l’indiquer comme introuvable.

## La boutique est vide

Si `/shop` affiche une boutique vide, aucun article n’est actuellement configuré.

Un administrateur peut ajouter un article avec :

```text
/additem
```

Voir :

[Administration de l’économie](Administration-economie)

## Un achat ne donne pas le rôle

Vérifie la hiérarchie des rôles Discord.

Le rôle de Minamix doit être placé au-dessus du rôle qu’il doit attribuer.

Vérifie également que le bot possède les permissions nécessaires pour gérer les rôles.

## Je ne gagne pas de coins en envoyant des messages

Le salon peut être exclu des gains.

Un administrateur peut vérifier avec :

```text
/listecoignore
```

Il peut également consulter les gains configurés avec :

```text
/economyconfig
```

## /work ne peut pas encore être utilisé

La commande `/work` possède un délai entre deux utilisations.

Ce délai est configurable par les administrateurs avec `/economyconfig`.

Il faut attendre que ce délai soit terminé avant de pouvoir recevoir un nouveau gain.

## Une fiche RP apparaît dans le mauvais salon

Vérifie le salon RP configuré :

```text
/config
```

Pour le modifier :

```text
/setrpchannel #salon
```

Si aucun salon RP n’est configuré, certaines commandes RP utilisent le salon dans lequel elles sont exécutées.

## Une image RP ne fonctionne pas

Vérifie que le fichier envoyé est bien une image.

Lors de la création d’un personnage avec `/rpcreate`, l’image ne peut pas dépasser 8 Mo.

Un administrateur peut également utiliser :

```text
/rphealth
```

pour vérifier les personnages dont l’image doit être mise à jour.

## Un préfixe RP est refusé

Le préfixe peut être :

- déjà utilisé ;
- trop proche d’un autre préfixe ;
- trop long.

Les préfixes doivent faire entre 1 et 20 caractères.

## /roll refuse mon expression

Commence par afficher l’aide :

```text
/roll help
```

Vérifie ensuite la syntaxe utilisée.

Un lancer standard ne peut pas dépasser 200 dés.

Voir :

[Dés et outils RP](Des-et-outils-RP)

## L’anti-spam a banni quelqu’un

Le système anti-spam est volontairement strict.

Dans un salon configuré avec `/addantispam`, l’envoi d’un message peut entraîner un bannissement immédiat.

Vérifie les salons concernés avec :

```text
/listantispam
```

Voir :

[Anti-spam](Anti-spam)

## Vérifier l’état général

Un administrateur peut utiliser :

```text
/health
```

Cette commande permet notamment de vérifier la connexion de Minamix à Discord et l’accès à ses données.

Voir :

[Diagnostic](Diagnostic)

## Le problème continue

Avant de signaler le problème, note si possible :

- la commande utilisée ;
- le message d’erreur affiché ;
- le salon concerné ;
- ce que tu essayais de faire ;
- si le problème se reproduit.

Voir :

[Signaler un bug](Signaler-un-bug)