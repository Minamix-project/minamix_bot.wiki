# Signaler un bug

Si Minamix ne fonctionne pas comme prévu et que les solutions proposées dans le wiki ne corrigent pas le problème, tu peux signaler le bug sur GitHub.

## Avant de signaler un problème

Commence par consulter :

[Problèmes fréquents](Problemes-frequents)

Si tu es administrateur, vérifie également :

```text
/health
```

et :

```text
/config
```

Ces commandes permettent de vérifier l’état général de Minamix et sa configuration.

## Vérifier si le problème existe déjà

Avant de créer un nouveau signalement, consulte les issues du dépôt GitHub :

https://github.com/Minamix-project/minamix_bot/issues

Si quelqu’un a déjà signalé le même problème, évite de créer un doublon.

## Informations à fournir

Pour nous aider à comprendre le problème, indique si possible :

- la commande utilisée ;
- ce que tu essayais de faire ;
- ce qui s’est produit ;
- ce que tu pensais qu’il allait se produire ;
- le message d’erreur affiché ;
- si le problème se produit à chaque fois ;
- les étapes permettant de reproduire le problème.

Une capture d’écran peut également être utile si elle ne contient aucune information sensible.

## Référence d’erreur

Certaines erreurs de Minamix peuvent afficher une référence.

Exemple :

```text
Une erreur interne est survenue.
Référence : XXXXX
```

Si une référence est affichée, ajoute-la au signalement.

Elle peut aider à retrouver plus facilement l’erreur correspondante.

## Ne partage jamais d’informations sensibles

Ne publie jamais :

- de token Discord ;
- de mot de passe ;
- de clé privée ;
- de données personnelles ;
- d’informations confidentielles concernant ton serveur.

## Créer une issue

Tu peux signaler un bug ici :

https://github.com/Minamix-project/minamix_bot/issues/new

Utilise un titre court et précis.

Exemple :

```text
/shop ne charge pas la boutique
```

Dans la description, explique ensuite comment reproduire le problème.

## Le bot semble complètement indisponible

Si plusieurs commandes ne fonctionnent plus, vérifie d’abord :

```text
/status
```

Si tu es administrateur :

```text
/health
```

Consulte également :

[Diagnostic](Diagnostic)  
[Permissions](Permissions)  
[Problèmes fréquents](Problemes-frequents)