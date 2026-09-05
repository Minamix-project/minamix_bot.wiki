# Modération

Minamix propose plusieurs commandes pour gérer les avertissements et consulter certaines informations utiles à la modération.

Les commandes de cette page sont réservées aux administrateurs.

## Avertir un membre

Utilise :

```text
/warn @utilisateur raison
```

Exemple :

```text
/warn @Membre Spam répété
```

Minamix enregistre l’avertissement et affiche le nombre total de warns du membre.

Il n’est pas possible d’avertir un bot. 

## Voir les avertissements

Pour consulter les warns d’un membre :

```text
/warnings @utilisateur
```

La liste affiche pour chaque avertissement :

- son numéro ;
- sa date ;
- le modérateur qui l’a donné ;
- la raison.

Les avertissements sont affichés du plus récent au plus ancien, avec 10 warns par page. 

Tu peux également préciser une page :

```text
/warnings @utilisateur 2
```

## Supprimer un avertissement

Commence par utiliser `/warnings` pour connaître le numéro du warn.

Ensuite :

```text
/delwarn @utilisateur numéro
```

Exemple :

```text
/delwarn @Membre 2
```

Minamix affiche une confirmation avant la suppression avec le membre, la raison, le modérateur et la date du warn. 

Attention : le numéro correspond à la position actuellement affichée dans `/warnings`.

## Voir les membres absents

La commande :

```text
/absents
```

permet de consulter les membres actuellement enregistrés comme absents.

Cette fonction est utile pour la gestion d’un serveur lorsque le système AFK de Minamix est utilisé.

## Consulter l’activité d’un membre

Utilise :

```text
/activity @utilisateur
```

Cette commande permet de consulter les informations d’activité enregistrées par Minamix pour le membre sélectionné.

## Anti-spam

Minamix possède également un système anti-spam configurable salon par salon.

Les commandes associées sont :

```text
/addantispam
/removeantispam
/listantispam
```

La configuration complète est expliquée ici :

[Anti-spam](Anti-spam)

## Logs de modération

Il est recommandé de configurer un salon dédié aux avertissements avec :

```text
/setwarnlogs #salon
```

Les autres salons de logs peuvent être configurés depuis :

[Configuration](Configuration)

## Résumé des commandes

| Commande | Fonction |
|---|---|
| `/warn` | Ajouter un avertissement |
| `/warnings` | Consulter les avertissements |
| `/delwarn` | Supprimer un avertissement |
| `/absents` | Voir les membres absents |
| `/activity` | Consulter l’activité d’un membre |
| `/addantispam` | Activer l’anti-spam dans un salon |
| `/removeantispam` | Désactiver l’anti-spam dans un salon |
| `/listantispam` | Voir les salons protégés |

Voir aussi :

[Anti-spam](Anti-spam)  
[Configuration](Configuration)  
[Logs et audit](Logs-et-audit)