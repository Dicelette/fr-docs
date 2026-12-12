---
title: Salons des résultats
description: Copie des résultats dans des fils ou un salon dédié, liens contextuels, suppression automatique et jets cachés.
sidebar_position: 4
---

Ces réglages se trouvent dans l'onglet **Jets** du dashboard, sections **Fils et canal de résultats** et **Résultats cachés (MJ)**.

Par défaut, le bot copie (« logue ») les résultats des dés dans un fil nommé `🎲`, créé dans le salon où le jet a été effectué.

:::info
Si le jet est effectué dans un fil commençant par `🎲`, le résultat n'est pas copié ailleurs.
:::

## Fils et canal de résultats

- **Désactiver les fils de résultats** : aucune copie n'est faite. Les options ci-dessous disparaissent, et la suppression automatique est désactivée.
- **Channel de résultats** : les résultats sont copiés dans ce salon au lieu d'un fil automatique.
- **Conserver la commande** : en [notation directe](../usage/message.md), votre message est normalement remplacé par le résultat. Avec cette option, il est conservé et le bot y répond.
- **Ajouter un lien de contexte dans les logs** : ajoute à la copie un lien vers le message qui précède le jet (ou vers le jet lui-même s'il n'est pas supprimé), pour retrouver la scène.
- **Lier les résultats aux logs** : ajoute au résultat un lien vers sa copie.
- **Suppression automatique** : délai (en secondes, de 0 à 3600, 180 par défaut) avant la suppression du résultat dans le salon d'origine. `0` le garde indéfiniment ; la copie, elle, est toujours conservée.

![Lien vers le contexte](/assets/rolls/config/context.png)

:::warning
Si le message de contexte est supprimé, le lien ne fonctionne plus.
:::

## Jets cachés

La section **Résultats cachés (MJ)** active l'option `caché` des commandes `/roll` et `/mj`, qui permet de cacher un résultat aux autres joueurs.

Une fois l'option **Activer** cochée, le résultat d'un jet caché est toujours envoyé en [message éphémère](https://support.discord.com/hc/fr/articles/1500000580222-Ephemeral-Messages-FAQ) : seul le lanceur le voit. Deux choix sont ensuite possibles :
- **Envoyer en MP** (coché) : le résultat reste uniquement éphémère, aucune copie n'est conservée.
- **Channel de réception** (option décochée) : une copie du résultat est envoyée dans ce salon, par exemple un salon réservé aux MJ.

<small>Pour plus d’informations sur la syntaxe des champs : [consultez la page dédiée](../introduction/format.mdx).</small>
