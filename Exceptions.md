# Salons ignorés et exceptions

Minamix permet d’exclure certains salons du système de gains économiques.

Dans un salon exclu, les messages envoyés ne rapportent plus de coins.

## Exclure un salon

Commande :

```text
/addecoignore #salon
```

Exemple :

```text
/addecoignore #spam
```

Accès : Administrateur

Une fois ajouté, le salon ne rapporte plus d’argent par message. 

Si le salon est déjà exclu, Minamix l’indique sans l’ajouter une seconde fois.

## Réactiver les gains

Pour permettre à nouveau les gains dans un salon :

```text
/removeecoignore #salon
```

Exemple :

```text
/removeecoignore #spam
```

Le salon rapporte alors de nouveau des coins lors de l’envoi de messages. 

Si le salon n’était pas exclu, Minamix l’indique simplement.

## Voir les salons exclus

Commande :

```text
/listecoignore
```

Minamix affiche la liste des salons qui ne rapportent actuellement aucun gain par message. 

## Quand utiliser cette fonction ?

Il peut être utile d’exclure :

- les salons de spam ;
- les salons réservés aux commandes ;
- les salons de bots ;
- les salons dans lesquels les messages sont très fréquents ;
- certains salons techniques.

Cela permet d’éviter que l’économie soit exploitée simplement en envoyant de nombreux messages.

## Commandes

| Commande | Fonction |
|---|---|
| `/addecoignore` | Exclure un salon des gains |
| `/removeecoignore` | Réactiver les gains |
| `/listecoignore` | Voir les salons exclus |

Voir aussi :

[Administration de l’économie](Administration-economie)  
[Économie](Economie)