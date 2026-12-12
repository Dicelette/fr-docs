---
title: Modèle
sidebar_position: 1
---

Le modèle se crée directement depuis l'onglet **Modèle** du [dashboard](../../config/index.md). Vous pouvez aussi préparer un fichier JSON avec le [formulaire](../form.mdx) et l'importer.

Consultez les exemples de modèle dans les fichiers `template` [ici](https://github.com/Dicelette/discord-dicelette/tree/f9c9706b1652be7b206005950ed8c3fce708bc15/template).

:::info Remarque
Les statistiques et les dés sont facultatifs :
- <mark>`/dbroll`</mark> ne sera disponible que si vous **ne** spécifiez pas de dé type avec `$`. Dans le cas contraire, vous devrez enregistrer des statistiques pour pouvoir l'utiliser.
- Sans dés, vous ne pourrez pas utiliser <mark>`/macro`</mark>. 
:::

## Prochaines étapes

Une fois le modèle prêt, enregistrez-le depuis le dashboard : voir [Gérer le modèle](./ref.md#créer-le-modèle).

## TLDR
1. Ouvrez l'onglet **Modèle** du [dashboard](https://dashboard.dicelette.app/) et cliquez sur **Créer un modèle** (ou importez un JSON créé avec le [formulaire](../form.mdx)).
2. Choisissez le salon du modèle et sauvegardez : le bot y envoie le message d'enregistrement ([détails](./ref.md#créer-le-modèle)).
3. Créez une fiche joueur en cliquant sur le bouton "Enregistrer un personnage".
4. Remplissez les informations du personnage et cliquez sur "Valider".
5. Modifiez les droits d'accès aux commandes si nécessaire.

---
<small>Pour plus d’informations sur la syntaxe des champs : [consultez la page dédiée](../../introduction/format.mdx).</small>

[^1]: Il est possible d'utiliser un forum, qui créera automatiquement un post pour le personnage. Le joueur (ainsi que les administrateurs) seront mentionnés dans le post.
