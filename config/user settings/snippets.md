---
title: Snippets
sidebar_position: 2
---
Les ==snippets== sont des dés réutilisables qui ne sont liés ni à un personnage ni à un modèle. Ils simplifient les jets fréquents, sans configuration de modèle.

:::important
Les statistiques ne sont pas prises en charge dans les snippets, car ils ne sont pas liés à un personnage. Les [attributs](attributes.md), eux, le sont, à condition d'être enregistrés.
:::

## Gérer ses snippets

Les snippets se gèrent dans la section **Snippets** de l'onglet **Personnel** du [dashboard](../index.md) :
- **Ajouter** : saisissez un **Nom** et un **Dé** (par exemple `1d20+5`), puis cliquez sur **+**. Si le nom existe déjà, le dé est mis à jour.
- **Modifier** ou **Supprimer** : directement dans la liste.
- **Export** : télécharge vos snippets au format JSON, pour les sauvegarder ou les partager.
- **Import** : importe un fichier JSON. Les données sont **fusionnées** avec l'existant : un snippet de même nom est remplacé par celui du fichier.

Chaque dé est vérifié : un snippet invalide est signalé et n'est pas enregistré.

N'oubliez pas de **Sauvegarder** une fois vos modifications terminées.

## Utilisation

Un snippet se lance avec la commande [`/snippets`](../../usage/model/dice.mdx#snippets-snippets).
