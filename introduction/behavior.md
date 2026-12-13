---
title: Comportement par défaut
sidebar_position: 3
---

:::info
Le comportement de Dicelette peut être modifié en passant par les menus de [configuration](../config/index.md). 
Par défaut, l'envoi du résultat dans des fils est désactivé.
:::

Le fonctionnement de Dicelette peut reposer sur l'utilisation de fils de discussion. Si le paramètre est activé, le bot recherchera un fil préfixé par `🎲` :

- Si aucun fil n'est trouvé, Dicelette en créera un nouveau et y dirigera tous les logs à venir.
- En revanche, s'il existe déjà un fil, Dicelette sélectionnera le plus récent et y enverra les logs.

:::note Remarque
En cas de découverte de plusieurs fils, Dicelette utilisera le plus récent et archivera les autres.
:::

Les commandes peuvent également être exécutées dans un fil existant. Dans ce cas, Dicelette y enverra simplement le résultat, accessible ensuite dans les canaux dont le nom commence par `🎲`.

Il est également possible de créer un nouveau fil en utilisant la commande [créer une nouvelle scène](../usage/index.md#créer-une-nouvelle-scène).

:::tip Astuce
Le bot fonctionne également dans les forums, mais avec quelques différences :
- Plusieurs logs peuvent coexister simultanément (sauf s'ils portent exactement le même nom).
- Les logs seront automatiquement nommés `🎲 [nom du sujet]`, avec l'ajout automatique du tag `🪡 Dicelette` (créé s'il n'existe pas).
- Dans ce cas, il s'agit donc d'un message qui sera créé à la place d'un fil.
:::

Il est aussi possible, depuis l'onglet **Jets** du [dashboard](../config/threads.md), de configurer ce comportement, en fixant un salon ou en désactivant la création automatique de fils.

# Canaux

Dicelette enverra **aussi** le résultat dans le channel dans lequel la commande a été initialement envoyée. Ce message :
- Sera supprimé après trois minutes (configurable sur le [dashboard](../config/threads.md#fils-et-canal-de-résultats)).
- Peut contenir un lien vers le message dans le log.

# Utilisation

Le bot peut être :

- Utilisé avec des commandes slash (voir [commandes](../usage/index.md)).
- Mais également directement sur le message.

# Reaction

Il existe deux fonctions sur les réactions :
- `📩` : Permet de recevoir le message du jet en DM. Dans le cas où la sauvegarde des résultats est activé, le message envoyé sera cette sauvegarde, utile notamment dans le cas où vous avez activé le lien vers le contexte !
- Lien entre les réactions : Dans le cas où la sauvegarde du jet est activée, les réactions sur le message du jet seront liées à la sauvegarde du jet. Tant que le bot a accès à l'émoji, il pourra réagir avec celui-ci sur le message de sauvegarde pour le lier au message du jet. Supprimer la réaction la supprimera également du message du jet.
