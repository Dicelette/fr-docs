---
title: Mon compte
sidebar_position: 5
---

La page **Mon compte** du [dashboard](https://dashboard.dicelette.app/account) (menu de votre profil, en haut à droite) regroupe les paramètres liés à votre compte Discord, indépendamment d'un serveur. Elle comporte trois onglets.

## Affichage des jets

![Mon compte](../../assets/v6/compte-affichage.png)

Votre propre [affichage des jets](../display.md) (mode simple ou modèle avancé, mots du verdict, symboles des dés…).

:::important
Il ne s'applique **que** lorsque vous lancez des dés en dehors d'un serveur qui a le bot : en messages privés, en groupe, ou sur un serveur où le bot n'est pas installé mais ajouté à votre compte. Sur un serveur qui a le bot, c'est toujours l'affichage du serveur qui s'applique, pour que tous les joueurs voient la même chose.
:::

## Joueur

Les mêmes champs que l'onglet [Personnel](./index.md) d'un serveur :
- Les options (formule personnalisée, préfixe des commentaires…) servent de **valeurs par défaut partout**, y compris sur les serveurs où vous ne les avez pas définies. La valeur définie sur un serveur reste prioritaire.
- Les [snippets](./snippets.md) et les [attributs](./attributes.md) ne s'appliquent qu'**en dehors** des serveurs qui ont le bot.

:::info
La [modification des commentaires par réponse](./comment_prefix.md) ne fonctionne que sur les serveurs qui ont le bot : ailleurs, Discord ne transmet pas les messages au bot.
:::

## Mes données

- **Exporter mes données** : télécharge tout ce que le bot conserve sur vous (paramètres du compte, paramètres et statistiques de critiques par serveur).
- **Supprimer mes données** : supprime définitivement ces données, après confirmation.

Les fiches de personnage appartiennent aux serveurs et ne sont pas concernées : voir [Suppression](../../sheet/edits/deletion.md).
