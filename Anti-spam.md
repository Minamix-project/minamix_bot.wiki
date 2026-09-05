# Anti-spam

Minamix possède un système anti-spam configurable salon par salon.

Attention : le comportement de ce système est strict. Lorsqu’un salon est placé en mode anti-spam, tout message envoyé dans ce salon peut entraîner un bannissement immédiat. 

## Activer l’anti-spam dans un salon

Commande :

```text
/addantispam #salon
```

Exemple :

```text
/addantispam #verification
```

Accès : Administrateur

Une fois ajouté, le salon est enregistré comme salon anti-spam.

Si le salon est déjà configuré, Minamix l’indique sans l’ajouter une seconde fois. 

## Désactiver l’anti-spam

Pour retirer un salon du système :

```text
/removeantispam #salon
```

Accès : Administrateur

Le salon revient alors à un fonctionnement normal.

## Voir les salons protégés

Utilise :

```text
/listantispam
```

Minamix affiche tous les salons actuellement enregistrés dans le système anti-spam. 

Si aucun salon n’est configuré, le bot l’indique simplement.

## Quand utiliser cette fonction ?

Ce système est surtout adapté aux salons dans lesquels les membres ne sont normalement pas censés envoyer de messages.

Il ne faut pas l’activer sur un salon de discussion classique, car le système peut bannir immédiatement un membre qui y écrit.

## Commandes

| Commande | Fonction |
|---|---|
| `/addantispam` | Activer l’anti-spam dans un salon |
| `/removeantispam` | Désactiver l’anti-spam dans un salon |
| `/listantispam` | Voir les salons protégés |

Voir aussi :

[Modération](Moderation)  
[Configuration](Configuration)