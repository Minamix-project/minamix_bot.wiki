# Permissions des commandes

Les commandes Minamix ne sont pas toutes accessibles aux mêmes utilisateurs.

## Utilisateur

Les commandes utilisateur ne demandent pas de permission d’administration particulière.

Exemples :

```text id="9r6zmr"
/balance
/work
/shop
/roll
/rplist
```

Elles peuvent toutefois dépendre des permissions de Minamix dans le salon.

## Administrateur

Les commandes d’administration sont réservées aux membres reconnus comme administrateurs par Minamix.

Cela concerne notamment :

```text id="bsysv8"
/warn
/config
/economyconfig
/rpcreate
/rphealth
/audit
/health
/servers
```

Si tu n’as pas les permissions nécessaires, ces commandes peuvent ne pas être disponibles ou être refusées.

## Permissions nécessaires au bot

Pour fonctionner correctement, Minamix doit pouvoir effectuer les actions nécessaires dans les salons où il est utilisé.

Selon les fonctions activées, il peut notamment avoir besoin de pouvoir :

- voir les salons ;
- envoyer des messages ;
- intégrer des liens ;
- joindre des fichiers ;
- gérer certains rôles ;
- consulter l’historique des messages ;
- gérer les membres pour certaines fonctions de modération.

Les permissions nécessaires dépendent des fonctions utilisées sur le serveur.

## Boutique et rôles

Pour attribuer un rôle acheté dans la boutique, le rôle de Minamix doit être placé suffisamment haut dans la hiérarchie des rôles Discord.

Si Minamix ne peut pas gérer le rôle concerné, l’achat peut échouer.

## Roleplay

Pour publier les fiches et images RP, Minamix doit pouvoir envoyer des messages et des fichiers dans le salon RP configuré.

## Logs

Dans les salons utilisés pour les logs, Minamix doit au minimum pouvoir voir le salon et y envoyer des messages.

## Anti-spam et modération

Les fonctions qui appliquent des actions de modération nécessitent les permissions Discord correspondantes.

Vérifie toujours les permissions du rôle Minamix si une action administrative échoue.

## En cas de problème

Consulte :

[Configuration](Configuration)  
[Diagnostic](Diagnostic)  
[Problèmes fréquents](Problemes-frequents)