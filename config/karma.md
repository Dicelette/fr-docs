---
title: Karma
sidebar_position: 11
---

Le bot compte automatiquement, par joueur et par serveur, les jets réussis, ratés et critiques. Seuls les jets lancés avec le bot **avec une comparaison** (et donc un verdict) sont comptés.

Le karma se consulte dans le groupe **Karma** du [dashboard](./index.md), ou avec la commande [`/karma`](../usage/index.md#karma).

## Classement

![Classement](../assets/v6/karma-classement.png)

- **Statistiques du serveur** : nombre total de jets et de joueurs, puis le total et la moyenne par joueur des succès, échecs, succès critiques et échecs critiques.
- **Classement** des joueurs :
  - **Rechercher** un joueur par son nom.
  - **Trier par** total, succès, échecs, succès critiques ou échecs critiques, en valeur **brute** ou en **ratio** (pourcentage des jets du joueur).
  - **Jets min.** : n'affiche que les joueurs ayant lancé au moins ce nombre de jets, pour éviter qu'un joueur avec trois jets chanceux soit premier en ratio.
  - Cliquez sur un joueur pour afficher son détail.

## Bilan

![Bilan](../assets/v6/karma-bilan.png)

Votre propre karma sur le serveur : nombre de jets, succès, échecs et critiques, avec leur pourcentage, ainsi que vos séries en cours et vos records.

### Réinitialiser le karma

La section **Réinitialiser le karma** efface définitivement des statistiques :
- un joueur peut réinitialiser son propre karma ;
- un administrateur peut choisir n'importe quel joueur du serveur.

:::danger
Cette action est irréversible.
:::

## Pages publiques

Le bouton de partage (<kbd>⤴</kbd>) du classement, d'un joueur ou du bilan copie un lien public. Les pages publiques (`/karma/<serveur>/leaderboard` et `/karma/<serveur>/<joueur>`) se consultent sans connexion, et peuvent être partagées sur Discord avec un aperçu.

![Page publique du karma](../assets/v6/karma-public.png)

## Ce qui est compté

- Le verdict du message (succès, échec, succès critique, échec critique), y compris avec des [mots de verdict personnalisés](./display.md#verdict).
- Les [critiques personnalisés](../sheet/model/critics.md#personnalisées) ne sont pas comptés comme des critiques standard.
- Avec un [modèle d'affichage avancé](./display.md#mode-avancé-modèle) sans `{{verdict}}`, ou lorsque la [comparaison est désactivée](./dice_behaviour.md#désactiver-la-comparaison), plus rien n'est compté.
