# Dés et outils RP

Minamix possède un système de jets de dés utilisable avec la commande `/roll`.

La commande accepte des lancers simples, des modificateurs et plusieurs syntaxes adaptées à différents systèmes de jeu.

## Lancer des dés

Syntaxe de base :

```text id="3h6ptx"
/roll XdY
```

`X` correspond au nombre de dés et `Y` au nombre de faces.

Exemple :

```text id="gb8v1m"
/roll 2d6
```

Pour lancer un seul dé, tu peux simplement utiliser :

```text id="bjj9p6"
/roll d20
```

## Ajouter un modificateur

Tu peux ajouter ou retirer une valeur au résultat.

```text id="h5slt7"
/roll 1d20+5
```

```text id="vg3cgc"
/roll 2d6-2
```

La multiplication et la division sont également acceptées. 

## Garder les meilleurs dés

`k` permet de garder les meilleurs résultats.

Exemple :

```text id="b3q32a"
/roll 4d6 k3
```

Minamix lance 4 dés et conserve les 3 meilleurs résultats. 

Pour garder les résultats les plus faibles, utilise `kl`.

```text id="4x4ocj"
/roll 2d20 kl1
```

## Retirer les dés les plus faibles

Tu peux utiliser `d` pour retirer les résultats les plus faibles.

Exemple :

```text id="cvfu8p"
/roll 4d6 d1
```

Le dé avec le résultat le plus faible est retiré du total. 

## Dés explosifs

Les dés explosifs permettent de lancer un dé supplémentaire lorsqu’une certaine valeur est atteinte.

Exemple :

```text id="nf7zgx"
/roll 5d6 e6
```

`ie` permet d’utiliser une explosion répétée : un nouveau résultat suffisamment élevé peut à nouveau faire exploser le dé. 

## Relancer certains résultats

`r` permet de relancer certains résultats.

Exemple :

```text id="nm79v9"
/roll 5d6 r1
```

`ir` permet de continuer les relances tant que la condition correspond. 

## Compter les succès

Tu peux définir un seuil avec `t`.

Exemple :

```text id="522pqf"
/roll 6d10 t8
```

Chaque résultat supérieur ou égal à 8 est compté comme un succès. 

## Plusieurs séries

Tu peux demander plusieurs séries du même lancer.

Exemple :

```text id="svu6yz"
/roll 6 4d6
```

Minamix effectue ici 6 séries de `4d6`.

Le nombre de séries est limité à 20. 

## Plusieurs lancers en une commande

Il est possible de séparer plusieurs expressions avec `;`.

Exemple :

```text id="8wir7z"
/roll 1d20+5 ; 2d6 ; 1d100
```

Minamix accepte jusqu’à 4 expressions dans la même commande. 

## Ajouter un commentaire

Tu peux ajouter un texte après `!`.

Exemple :

```text id="6uzq95"
/roll 1d20+5 ! Jet de perception
```

Le commentaire est affiché avec le résultat. 

## Jet privé

Ajoute `p` au début de l’expression pour rendre le résultat privé.

```text id="bbnmet"
/roll p 1d20
```

Le résultat n’est alors visible que par la personne ayant lancé la commande. 

## Générer des caractéristiques D&D

Minamix possède une syntaxe dédiée :

```text id="uo6ca7"
/roll dndstats
```

Le bot génère 6 caractéristiques avec la méthode `4d6`, en retirant le résultat le plus faible pour chaque caractéristique. 

## Avantage et désavantage

Pour effectuer un jet de d20 avec avantage :

```text id="6yvupp"
/roll +d20
```

Minamix lance deux d20 et garde le meilleur.

Pour le désavantage :

```text id="aov8v0"
/roll -d20
```

Minamix garde cette fois le résultat le plus faible. 

## Systèmes de jeu pris en charge

`/roll` possède également plusieurs raccourcis pour certains systèmes de jeu, notamment :

| Syntaxe | Système |
|---|---|
| `dndstats` | Dungeons & Dragons |
| `NdF` | Fate / Fudge |
| `age` | AGE System |
| `wng N` | Wrath & Glory |
| `dh N` | Dark Heresy |
| `gb N` | Godbound |
| `srN` | Shadowrun |
| `edN` | Earthdawn |
| `Ncod` | Chronicles of Darkness |
| `NwodX` | World of Darkness |
| `NwhX` | Warhammer Fantasy |

Par exemple :

```text id="u9ef7c"
/roll wng 6
```

effectue un jet Wrath & Glory avec 6 dés. 

## Afficher l’aide

Pour obtenir directement les syntaxes disponibles dans Discord :

```text id="rlk3pr"
/roll help
```

ou :

```text id="c6irvd"
/roll aide
```

## Limites

Un lancer standard est limité à 200 dés. 

Pour les fonctions générales du RP :

[Roleplay](Roleplay)

Pour gérer les personnages :

[Personnages RP](Personnages-RP)