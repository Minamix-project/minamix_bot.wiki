# Logs et audit

Minamix peut enregistrer différents événements dans des salons dédiés et conserve également un journal des actions administratives.

Cette page concerne les administrateurs.

## Logs généraux

Pour définir le salon principal des logs :

```text
/setlogs #salon
```

Exemple :

```text
/setlogs #logs
```

Ce salon est utilisé pour les événements généraux configurés par Minamix.

## Logs des avertissements

Pour enregistrer les actions liées aux warns :

```text
/setwarnlogs #salon
```

Exemple :

```text
/setwarnlogs #moderation
```

## Logs des absences

Pour définir le salon utilisé pour le système AFK :

```text
/setafklogs #salon
```

Exemple :

```text
/setafklogs #absences
```

## Logs des erreurs

Minamix peut également envoyer les erreurs techniques dans un salon dédié :

```text
/seterrorlogs #salon
```

Exemple :

```text
/seterrorlogs #erreurs-bot
```

Ce salon est surtout utile pour aider à identifier un problème lorsqu’une commande échoue.

## Vérifier les salons configurés

Utilise :

```text
/config
```

La commande affiche notamment les salons de logs actuellement enregistrés.

Si un salon configuré a été supprimé, Minamix peut l’indiquer comme introuvable.

## Journal d’audit

La commande `/audit` permet de consulter les dernières actions administratives effectuées avec Minamix.

```text
/audit
```

Accès : Administrateur

Le journal affiche notamment :

- la date de l’action ;
- l’administrateur qui l’a effectuée ;
- la commande utilisée.

Les actions les plus récentes sont affichées en premier, par pages de 10. 

## Filtrer le journal

Plusieurs filtres sont disponibles.

### Par administrateur

```text
/audit auteur:@utilisateur
```

### Par commande

```text
/audit commande:warn
```

### Par période

Pour afficher uniquement les actions des 7 derniers jours :

```text
/audit depuis_jours:7
```

Il est possible de combiner plusieurs filtres. 

## Exemple

```text
/audit auteur:@Admin commande:warn depuis_jours:30
```

Cette commande recherche les utilisations de `/warn` effectuées par cet administrateur pendant les 30 derniers jours.

## Commandes

| Commande | Fonction |
|---|---|
| `/setlogs` | Définir les logs généraux |
| `/setwarnlogs` | Définir les logs des avertissements |
| `/setafklogs` | Définir les logs des absences |
| `/seterrorlogs` | Définir les logs d’erreurs |
| `/config` | Voir les salons configurés |
| `/audit` | Consulter les actions administratives |

Voir aussi :

[Configuration](Configuration)  
[Modération](Moderation)  
[Diagnostic](Diagnostic)