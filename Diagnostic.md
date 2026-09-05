# Diagnostic

Minamix possède quelques commandes permettant aux administrateurs de vérifier son état et d’identifier certains problèmes.

## Vérifier l’état du bot

Utilise :

```text
/health
```

Accès : Administrateur

La commande affiche plusieurs informations :

- la latence avec Discord ;
- l’état de la base de données ;
- la version actuelle du bot ;
- le nombre de serveurs autorisés. 

## Voir les serveurs autorisés

Utilise :

```text
/servers
```

Accès : Administrateur

Cette commande affiche les serveurs autorisés à utiliser Minamix.

Pour chaque serveur, Minamix indique s’il est actuellement reconnu par le bot.

## Latence Discord

La latence est affichée en millisecondes.

Une valeur élevée peut indiquer un ralentissement de la connexion entre Minamix et Discord.

## État de la base de données

`/health` vérifie également que Minamix peut accéder correctement à ses données.

Si la connexion fonctionne, elle est indiquée comme disponible.

Dans le cas contraire, la commande signale qu’elle est indisponible. 

## Vérifier les sauvegardes

Utilise :

```text
/backupstatus
```

Accès : Administrateur

La commande affiche les informations concernant la dernière sauvegarde disponible :

- son nom ;
- sa date ;
- sa taille. 

## Test de restauration

Lorsque l’information est disponible, `/backupstatus` affiche également le résultat du dernier test de restauration.

Cela permet de vérifier qu’une sauvegarde peut réellement être utilisée si nécessaire. 

Si aucun test n’est disponible, Minamix l’indique.

## Vérifier la configuration

Si une fonction ne se comporte pas correctement, commence également par utiliser :

```text
/config
```

Cela permet de vérifier que les salons utilisés par Minamix existent toujours.

## Vérifier les personnages RP

Utilise :

```text
/rphealth
```

Accès : Administrateur

Cette commande vérifie l’état des personnages RP et de leurs références d’image.

Elle affiche notamment :

- le nombre total de personnages ;
- le nombre de références d’image valides ;
- les personnages dont l’image doit être renvoyée ;
- les anciens personnages dont la fiche n’est pas entièrement suivie par Minamix.

Si un personnage est signalé comme nécessitant une nouvelle image, utilise `/rpimage`.

## En cas de problème avec une commande

Tu peux vérifier dans cet ordre :

1. utilise `/health` ;
2. vérifie la configuration avec `/config` ;
3. vérifie que Minamix possède les permissions nécessaires dans le salon ;
4. consulte le salon d’erreurs si `/seterrorlogs` est configuré ;
5. réessaie la commande.

Si le problème continue, consulte :

[Problèmes fréquents](Problemes-frequents)

## Commandes

| Commande | Fonction |
|---|---|
| `/health` | Vérifier l’état général du bot |
| `/servers` | Voir les serveurs autorisés |
| `/backupstatus` | Vérifier la dernière sauvegarde |
| `/rphealth` | Vérifier les personnages et images RP |
| `/config` | Vérifier la configuration |
| `/seterrorlogs` | Définir le salon des erreurs |

Voir aussi :

[Configuration](Configuration)  
[Logs et audit](Logs-et-audit)  
[Problèmes fréquents](Problemes-frequents)