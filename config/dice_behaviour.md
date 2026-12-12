---
title: Comportement des dés
sidebar_position: 2
---

La section **Comportement des dés** de l'onglet **Jets** regroupe les réglages qui changent le calcul des jets sur tout le serveur.

## Formule personnalisée

Une formule [Mathjs](https://mathjs.org/) appliquée à l'ensemble des jets du serveur, où `[expr]` remplace `$`. Voir [Formule personnalisée](./custom_formula.md).

## Désactiver la comparaison

Lorsque cette option est cochée, le bot n'affiche plus de verdict (succès, échec, critique) : un signe de comparaison est laissé à la bibliothèque de dés, qui **compte** les dés qui le passent (*target success/failure*). Cela évite d'avoir à placer les dés entre accolades pour compter des réussites.

:::roll[`5d10>=8` ⟶ `[3, 9✓, 8✓, 1, 10✓]` = `[3]`]
:::

:::warning
Cette option désactive aussi les [jets d'opposition](../introduction/expression.mdx#comparaison-dopposition) et le décompte du [karma](./karma.md).
:::

[Plus d'informations sur les comparaisons](../introduction/expression.mdx#les-comparateurs).

## Seuil de pitié

Après un certain nombre d'échecs consécutifs, le bot garantit un succès automatique au jet suivant. Le champ indique ce nombre (minimum 2) ; laissez-le vide pour désactiver la pitié.

Plus on se rapproche du seuil, plus la probabilité d'activation augmente, à partir de 75 % du seuil. Une fois le seuil atteint, la pitié se déclenche à coup sûr.

:::tip
La « pitié » est en réalité une relance du dé (jusqu'à 100 fois) jusqu'à obtenir un succès. Elle ne s'applique qu'aux jets contenant une comparaison (`1d20+3>=15`).
:::

:::warning
Pour éviter la triche, les comparaisons dites « triviales » (toujours réussies ou toujours ratées, comme `1d20>100`) sont mises en cache avec un horodatage, afin de repérer les échecs consécutifs volontaires. Il reste possible qu'une comparaison triviale soit comptée si le message n'est pas détecté dans le délai imparti (une minute). Il est donc conseillé de ne pas abuser des comparaisons triviales, et de garder un seuil assez haut.
:::
