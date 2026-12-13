---
title: Formule personnalisée
sidebar_position: 7
---

Cette commande permet de créer une formule personnalisée [Mathjs](https://mathjs.org/), qui sert de "modèle". Ce modèle va automatiquement remplacer les valeurs entre crochet `[]`.

Les formules personnalisées se configurent sur le [dashboard](./index.md), à deux niveaux :
- Par un administrateur, pour tout le serveur : onglet **Jets**, section **Comportement des dés**.
- Par chaque joueur, pour lui-même : onglet **Personnel** d'un serveur, ou page [Mon compte](./user%20settings/account.md) pour une valeur par défaut partout.

:::info
La formule du serveur est prioritaire sur celle du joueur.
:::

## Syntaxe

La formule personnalisée doit être une formule valide Mathjs. Pour symboliser le remplacement d'une valeur, il faut utiliser le symbole `$` comme pour les dés types.

Une fois la formule créé, la valeur qui sera "remplacée" dans le `$` devra être entre crochet `[]`. Par exemple, si la formule est `$ + 2`, alors le dé lancé devra être écrit comme `1d6 + [2]`.

:::example
- <u>Formule personnalisée</u> : `$ + 2`
- <u>Dé lancé</u> : `1d6 + [2]`
- <u>Résultat</u> : Si le dé fait `4`, alors le résultat final sera `4 + 2 = 6`.
:::

:::example[Plus complexe]
- <u>Formule personnalisée</u> : `$>85?85{cs:>=5+($-85)}:$`
- <u>Dé lancé</u> : `1d100>=[$dextérité+$force+$pugilat]`
- <u>Résultat</u> : `1d100>={{$dextérité+$force+$pugilat>85?85{cs:>=5+($-85)}:$dextérité+$force+$pugilat}}` (*oui, ceci est une formule valide*)
:::

Les dés peuvent être utilisés à la fois dans la formule personnalisée que dans le dé lancé. Par exemple, si la formule est `$ + 2d6`, alors le dé lancé devra être écrit comme `1d6 + [2]`. Le résultat final sera donc la somme du dé lancé et de deux dés à six faces.

## Configuration

Saisissez la formule dans le champ **Formule personnalisée**, puis sauvegardez. Le champ est vérifié pendant la saisie : une formule invalide pour Mathjs est signalée et ne peut pas être enregistrée. Videz le champ pour supprimer la formule.
