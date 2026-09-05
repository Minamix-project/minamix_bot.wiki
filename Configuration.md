# Configuration

Cette page présente les principales commandes utilisées pour configurer Minamix sur un serveur.

Ces commandes sont réservées aux administrateurs.

## Voir la configuration actuelle

La commande `/config` affiche les salons actuellement configurés.

```text
/config
```

Minamix peut notamment afficher :

- le salon des logs généraux ;
- le salon des avertissements ;
- le salon des absences ;
- le salon RP ;
- le salon des erreurs techniques. 

Si un salon configuré a été supprimé ou n’est plus accessible, Minamix l’indique comme introuvable. 

## Logs généraux

Pour définir le salon utilisé pour les logs généraux :

```text
/setlogs #salon
```

Exemple :

```text
/setlogs #logs
```

Les événements concernés seront ensuite envoyés dans le salon sélectionné. 

## Logs des avertissements

Pour choisir le salon dans lequel les avertissements seront enregistrés :

```text
/setwarnlogs #salon
```

Exemple :

```text
/setwarnlogs #moderation
```

Les actions liées aux avertissements seront ensuite enregistrées dans ce salon. 

## Logs des absences

Pour configurer le salon utilisé pour les événements liés aux absences :

```text
/setafklogs #salon
```

Ce salon peut être utilisé pour suivre les changements liés au système AFK.

## Salon RP

Pour définir le salon principal utilisé par certaines fonctions roleplay :

```text
/setrpchannel #salon
```

Ce salon est notamment utilisé lors de la création ou de la mise à jour de personnages RP.

Si aucun salon RP n’est configuré, certaines commandes utilisent le salon dans lequel elles ont été exécutées.

Voir aussi :

[Configuration RP](Configuration-RP)

## Logs des erreurs

Pour définir le salon dans lequel Minamix envoie les erreurs techniques :

```text
/seterrorlogs #salon
```

Ce salon est surtout utile pour suivre les problèmes rencontrés par le bot.

## Autres configurations

Minamix possède plusieurs systèmes avec leur propre configuration.

### Économie

Les gains, délais, plafonds et autres paramètres économiques peuvent être modifiés avec :

```text
/economyconfig
```

Documentation :

[Administration de l’économie](Administration-economie)

### Anti-spam

Les administrateurs peuvent choisir les salons dans lesquels le système anti-spam est actif.

Documentation :

[Anti-spam](Anti-spam)

### Exceptions économiques

Certains salons peuvent être exclus du système de gains économiques.

Documentation :

[Salons ignorés et exceptions](Exceptions)

## Commandes principales

| Commande | Fonction |
|---|---|
| `/config` | Voir la configuration actuelle |
| `/setlogs` | Définir les logs généraux |
| `/setwarnlogs` | Définir les logs des avertissements |
| `/setafklogs` | Définir les logs des absences |
| `/setrpchannel` | Définir le salon RP |
| `/seterrorlogs` | Définir les logs techniques |
| `/economyconfig` | Configurer l’économie |

## Conseil de configuration

Pour un serveur qui commence avec Minamix, il est recommandé de configurer au minimum :

1. un salon de logs ;
2. un salon pour les avertissements ;
3. un salon RP si les fonctions roleplay sont utilisées ;
4. les paramètres économiques si l’économie est activée.

Tu peux ensuite vérifier l’ensemble avec :

```text
/config
```

Voir aussi :

[Modération](Moderation)  
[Anti-spam](Anti-spam)  
[Administration de l’économie](Administration-economie)  
[Configuration RP](Configuration-RP)