# Permissions

Minamix utilise les permissions Discord pour déterminer qui peut utiliser certaines commandes et quelles actions le bot peut effectuer.

## Permissions utilisateur

La majorité des commandes classiques ne demandent pas de permission administrative.

Exemples :

```text
/balance
/work
/shop
/buy
/roll
/rplist
/rpbourse
```

## Permissions administrateur

Les commandes administrateur de Minamix sont accessibles aux membres possédant au moins l’une de ces permissions Discord :

- **Administrateur** ;
- **Gérer le serveur**. 

Exemples de commandes concernées :

```text
/warn
/config
/economyconfig
/addantispam
/rpcreate
/rphealth
/audit
/health
/servers
```

## Un rôle nommé Admin suffit-il ?

Non.

Minamix vérifie les permissions Discord du membre, pas simplement le nom de son rôle.

Un rôle appelé `Admin`, `Staff` ou `Modérateur` doit donc posséder **Administrateur** ou **Gérer le serveur** pour accéder aux commandes administrateur. 

## Permissions de Minamix

Le bot doit également disposer des permissions nécessaires aux fonctions que tu souhaites utiliser.

### Utilisation normale

Minamix doit pouvoir au minimum accéder aux salons dans lesquels il est utilisé et y envoyer ses réponses.

### Boutique

Pour attribuer les rôles achetés, Minamix doit pouvoir gérer les rôles concernés.

Le rôle Discord de Minamix doit également être placé au-dessus des rôles qu’il doit attribuer.

### Roleplay

Dans le salon RP, Minamix doit pouvoir notamment envoyer les fiches et les images des personnages.

### Logs

Dans les salons configurés avec les commandes comme :

```text
/setlogs
/setwarnlogs
/setafklogs
/seterrorlogs
```

Minamix doit pouvoir voir le salon et y envoyer des messages.

### Modération

Les fonctionnalités effectuant une action Discord nécessitent que Minamix possède les permissions correspondantes.

C’est particulièrement important pour les systèmes pouvant gérer des membres ou des rôles.

## Permissions par salon

Discord permet de modifier les permissions individuellement pour chaque salon.

Une permission accordée au bot au niveau du serveur peut donc être bloquée dans un salon précis.

Si Minamix fonctionne dans un salon mais pas dans un autre, vérifie les permissions du salon concerné.

## Hiérarchie des rôles

Discord impose une hiérarchie entre les rôles.

Même avec les bonnes permissions, Minamix ne peut pas gérer un rôle placé au-dessus de son propre rôle.

Pour les articles de boutique, place donc le rôle de Minamix au-dessus des rôles qu’il doit attribuer.

## Vérifier un problème

Si tu es administrateur :

```text
/health
```

permet de vérifier l’état général du bot.

Tu peux également utiliser :

```text
/config
```

pour vérifier les salons actuellement configurés.

Voir aussi :

[Permissions des commandes](Permissions-commandes)  
[Configuration](Configuration)  
[Diagnostic](Diagnostic)  
[Problèmes fréquents](Problemes-frequents)