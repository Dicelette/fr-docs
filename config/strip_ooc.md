---
title: Suppression des messages HRP
description: Configuration de la suppression automatique des messages HRP dans des salons spécifiques.
sidebar_position: 10
---

La section **Suppression des messages HRP** de l'onglet **Serveur** du dashboard configure la suppression automatique des messages hors roleplay (HRP) dans des salons choisis.

:::info
Cette fonctionnalité aide à garder l'immersion dans les salons de roleplay en supprimant les messages HRP après un délai.
:::

## Configuration

- **Activer** : active la suppression.
- **Préfixe** et **Suffixe** : caractères qui encadrent un message HRP. Par exemple `((` et `))` pour `((message hrp))`. La regex générée est affichée sous les champs.
- **Mode avancé (regex directe)** : remplace le préfixe et le suffixe par une **Regex de détection HRP** écrite à la main (par exemple `^\(\(.*\)\)$`). Elle doit commencer par `^` et finir par `$`.
- **Délai avant suppression** : durée, en secondes, avant la suppression du message.
- **Channels/catégories surveillés** : salons, catégories, forums ou fils où la suppression est active (au moins un, 25 au maximum).
- **Channel de renvoi HRP** (optionnel) : salon où les messages sont copiés avant leur suppression. Sans salon, ils sont simplement supprimés.
- **Mode fil** : les messages sont copiés dans un fil créé dans le salon d'origine (comme les [fils de résultats](./threads.md)), au lieu du salon de renvoi.

:::warning
Les expressions régulières peuvent entraîner des suppressions non souhaitées. Préférez le préfixe et le suffixe si vous n'êtes pas à l'aise avec les regex.
:::

## Exemples

:::example
- **Préfixe** `(((`, **suffixe** `)))`, délai `120` : supprime les messages encadrés par `(((` et `)))` après 2 minutes, sans copie.
- **Préfixe** `-`, **suffixe** `-`, délai `180`, renvoi vers `#hrp` : copie `-message hrp-` dans `#hrp` puis le supprime après 3 minutes.
- **Regex** `^\(hrp::(.*)\)$`, délai `60` : supprime les messages du type `(hrp:: message)` après une minute.
:::

Pour désactiver la fonctionnalité, décochez **Activer** et sauvegardez.

Cette fonctionnalité peut être combinée avec les [salons des résultats](./threads.md) et la [suppression automatique des résultats](./threads.md#fils-et-canal-de-résultats).
