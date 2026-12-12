---
title: Attributs
sidebar_position: 3
---
Les <mark>attributs</mark> permettent à chaque utilisateur de définir et gérer des attributs numériques spécifiques à un serveur, sans la nécessité de configurer un modèle ou en accompagnement du modèle.

Les attributs supportent également la combinaison **uniquement** entre eux, mais pas avec les statistiques. Cela permet de créer des attributs plus complexes basés sur les attributs de base, sans avoir à créer un modèle pour cela.

:::example
- `force` = `12`
- `Agilité` = `10`
- `force+agilité` = `12+10` = `22`
:::

:::warning
Si une fiche a des statistiques, les attributs s’y ajoutent, **mais** les statistiques remplacent les attributs portant le même nom.
:::

:::tip
Les attributs ne permettent pas d'activer et d'utiliser les commandes `/dbroll`, `/macro`, `/calc` ou encore `/display` sans modèle configuré.
:::

## Usage

Contrairement aux [snippets](snippets.md), les attributs ne sont pas utilisables directement. Ils fonctionnent comme des raccourcis (au même titre que les statistiques) sous forme de clés. Concrètement, cela permet d’utiliser le **nom** d’un attribut dans un jet de dés, préfixé par le symbole `$`.

:::example[`1d$force`]
Lorsque `force` vaut `12`, le dé est automatiquement converti en `1d12`.
:::

Cette syntaxe est utilisable :
- Dans les commandes de jets `/roll`
- Dans la [notation directe](../../usage/message.md)
- Dans les commandes de jets liés aux fiches (`/dbroll`, `/macro`) ainsi que leur équivalent dans `/mj`.
- Dans les commandes `/calc` et `/math` (uniquement dans un serveur)

:::tip
Comme pour les snippets, chaque clé doit être unique. Il est recommandé d’utiliser :
- des noms courts ;
- sans espaces (si un espace est malgré tout utilisé, la valeur reste accessible en remplaçant les espaces par des `_` ou `.`).
- Sans `-` (tiret) car ils peuvent être confondu avec la négation (`$myStat-10`)
:::

:::warning
Les attributs sont stockés globalement au niveau du serveur et sont donc partagés entre tous les personnages d’un même joueur.
:::

![usage roll](../../assets/attributes/usage.png)

![](../../assets/attributes/usage_2.png)

:::danger
Pour être utilisé dans un snippet ou une macro, un attribut doit d’abord être enregistré.
:::

## Gérer ses attributs

Les attributs se gèrent dans la section **Attributs** de l'onglet **Personnel** du [dashboard](../index.md), sous **Attributs personnels** :
- **Ajouter** : saisissez un **Nom** et une **Valeur**, puis cliquez sur **+**. Si l'attribut existe déjà, sa valeur est mise à jour. La valeur peut être un nombre ou une formule combinant d'autres attributs : le résultat calculé est affiché à côté (`= 22`).
- **Modifier** ou **Supprimer** : directement dans la liste.
- **Export** : télécharge vos attributs au format JSON.
- **Import** : importe un fichier JSON. Les données sont **fusionnées** : un attribut de même nom est remplacé par celui du fichier. Seuls les attributs valides sont importés.

:::warning
Le nom d'un attribut ne doit pas contenir de tiret (`-`).
:::

N'oubliez pas de **Sauvegarder** une fois vos modifications terminées.

## Remplacer les valeurs inconnues

Le champ **Remplacer les valeurs inconnues** remplace les attributs inconnus d'un jet de dés par une valeur par défaut. Videz le champ pour désactiver le remplacement.

Il est possible d'utiliser des dés ou d'autres attributs, tant qu'ils sont reconnus lors des futurs jets.

:::info
Il n'y a pas de vérification de valeur lors de l'enregistrement.
:::

:::warning[Cette option ne fonctionne pas avec :]
- `/dbroll` : lorsque le jet est lié à une **fiche de personnage** (notamment dans les **expressions**).
- `/macro` : lorsque la macro est liée à une statistique.
- `/calc`
:::
