---
title: Commandes de base
sidebar_position: 1
aliases:
  - commande de base
---

## Lancer de dés

:::usage
**`/roll (dice) (?caché)`**
- `dice` : Expression à lancer (ex : `1d20+3`, ou voir [Notations des dés](./../introduction/expression.mdx))
- `?caché` : Option pour rendre le jet invisible (voir [Jets invisibles](../config/threads.md#jets-cachés))
:::

Pour comprendre toutes les notations de dés utilisables avec le bot (notation directe, indirecte, semi-directe), consultez la page [Notations des dés](./message.md).

![Roll](/assets/rolls/slash-commands.gif)

## Créer une nouvelle scène

:::usage
**`/scene [nom] (tempo)`**
- `nom` : Nom de la scène à créer
- `tempo` : Crée une bulle temporelle (le salon sera préfixé par une horloge et nommé par défaut à la date du jour)
:::

Le bot créera alors un nouveau fil de discussion, préfixé par `🎲`, où il enverra les logs des dés. Ce fil de discussion prendra le nom de la `scène`, et tous les autres fils de discussion préfixés par `🎲` seront archivés.

![Scene](/assets/rolls/scene.gif)

## Karma

Le bot va automatiquement compter les jets réussis et ratés dans le serveur par utilisateur. <mark>Cela ne fonctionne que pour les dés lancés avec le bot avec une comparaison</mark>, avec l'indication `Échec` ou `Réussite` dans le message. Les critiques sont aussi comptés.

Le karma se consulte aussi, avec plus de détails, sur le [dashboard](../config/karma.md).

Cette commande permet d'obtenir :
- Un leaderboard des joueurs les plus (ou moins !) chanceux du serveur,
- Les mesures d'un joueur en particulier.
- Des statistiques globales du serveur.

:::usage
**`/karma bilan (@utilisateur)`**
- `@utilisateur` : Optionnel, permet d'obtenir les statistiques d'un utilisateur en particulier.
:::

:::usage
**`/karma classement (type)`**
- `type` : Permet de choisir le type de dés à afficher. Choix entre `Succès`, `Échecs`, `Succès critique`, `Échec critique` et `Total`.
Sans type choisi, affiche les statistiques du serveur, ainsi que le classement pour chaque type.
:::

:::usage
**`/karma serveur`**
Affiche les statistiques globales du serveur.
:::

:::usage
**`/karma réinitialisation (@user) (everyone)`**
Permet de réinitialiser le classement.

Les options sont réservées aux administrateurs du serveur.
- `@user` : Optionnel, permet de réinitialiser les statistiques d'un utilisateur en particulier.
- `everyone` : Optionnel, réinitialise les statistiques de tous les utilisateurs du serveur
:::

:::warning
Le karma ne fonctionne que pour les dés lancés avec le bot. Les critiques personnalisés ne sont pas comptés comme des critiques, mais les [mots de verdict personnalisés](../config/display.md#verdict) sont reconnus.
:::

## Choisir
:::usage
**`/choisir [liste] (combien)`**
- `liste` : Liste des options séparées par des points-virgules, virgule ou espace.
- `combien` : Nombre d'options à sélectionner (par défaut 1).
:::

Cette commande permet de choisir aléatoirement une ou plusieurs options parmi une liste fournie.

## 8ball
:::usage
**`/8ball (question)`**
- `question` : La question à poser à la boule magique.
- `?inclure_évasif` : Permet d'inclure les réponses évasives ("Peut-être", "Je ne sais pas", etc.) dans les réponses possibles.
:::

Pose une question à la [boule magique](https://fr.wikipedia.org/wiki/Magic_8-Ball) et obtenez une réponse aléatoire parmi les réponses possibles.

## Aide

Il existe plusieurs commandes d'aide, en fonction de ce dont vous avez besoin :
- `/commandes info` : Affiche les infos générales sur le bot, notamment comment lancer un dé ou créer une scène.
- `/commandes admin` : Rappelle que la configuration se fait sur le [dashboard](../config/index.md) et liste les commandes d'administration restantes.
- `/commandes enregister` : Affiche l'aide spécifique pour enregistrer un modèle de serveur et les fiches de personnages et vous dirige vers [la documentation](../sheet/model/index.md).
- `/commandes bug` : Affiche un lien pour créer un rapport de bug.
- `/commandes suggestion` : Affiche un lien pour faire une suggestion.
- `/aide` : Aide générale (syntaxe, utilisation) du bot.
- `/info` : Affiche les statistiques générales du bot (nombre de serveurs, version, uptime…) ainsi que des liens utiles.

<small>Pour plus d’informations sur la syntaxe des champs : [consultez la page dédiée](../introduction/format.mdx).</small>