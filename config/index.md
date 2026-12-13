---
title: Le dashboard
sidebar_position: 1
---

Depuis la v6, **toute la configuration du bot se fait sur le [Dashboard](https://dashboard.dicelette.app/)**. Les anciennes commandes de paramétrage (`/admin …`, `/settings …`, `/modèle …` et `/csv`) ont été retirées : il ne reste que deux sous-commandes à `/admin`.

## Commandes restantes

:::usage
**`/admin dashboard`**
:::
Donne le lien direct vers la page du serveur sur le dashboard.

:::usage
**`/admin éditer_moi (pseudo) (bio) (avatar) (bannière)`**
- `(pseudo)` : Nouveau pseudo du bot sur le serveur.
- `(bio)` : Nouvelle biographie du bot.
- `(avatar)` : Nouvelle image d'avatar du bot, sous forme de fichier.
- `(bannière)` : Nouvelle image de bannière du bot, sous forme de fichier.
:::

Permet de configurer un profil personnalisé du bot sur le serveur. Lorsqu'une valeur n'est pas fournie, le champ correspondant est réinitialisé à sa valeur par défaut.

Ces deux commandes sont réservées par défaut aux membres ayant la permission <mark>Gérer les rôles</mark>.

:::tip
Les commandes `/import`, `/export` et `/supprimer_char` existent toujours : voir [Import et export de données](../sheet/import_export.md) et [Suppression](../sheet/edits/deletion.md).
:::

## Se connecter

1. Rendez-vous sur [dashboard.dicelette.app](https://dashboard.dicelette.app/) et cliquez sur **Se connecter avec Discord**.
2. La page **Vos serveurs** liste les serveurs où Dicelette est présent. Vous pouvez en mettre en favoris, rechercher un serveur, ou ajouter le bot sur un serveur dont vous êtes administrateur.
3. Cliquez sur un serveur pour ouvrir sa configuration.

:::info
La liste des serveurs est mise en cache 15 minutes. Le bouton **Actualiser** force sa mise à jour (après avoir ajouté le bot, par exemple).
:::

## Navigation

La page d'un serveur est découpée en trois groupes, dans le menu de gauche (ou le menu ☰ sur mobile) :

| Groupe | Onglet | Contenu | Accès |
|---|---|---|---|
| Configuration | **Serveur** | Langue, logs, restriction d'accès, suppression HRP | Admin |
| | **Jets** | Comportement des dés, salons de résultats, [affichage des jets](./display.md), jets cachés, lien vers les résultats | Admin |
| | **Modèle** | [Modèle de fiche](../sheet/model/ref.md), salons des fiches, rôles automatiques, auto-inscription | Admin (lecture seule pour les joueurs) |
| | **Personnel** | Vos [paramètres personnels](./user%20settings/index.md) sur ce serveur | Tout le monde |
| Personnages | **Serveur** | Toutes les fiches du serveur, import/export CSV | Admin |
| | **Fiches** | Vos propres personnages | Joueurs ayant une fiche |
| Karma | **Classement** / **Bilan** | Statistiques de chance du serveur et les vôtres ([Karma](./karma.md)) | Tout le monde |

Un joueur sans droit d'administration ne voit que les onglets qui le concernent.

Les modifications ne sont appliquées qu'au clic sur **Sauvegarder**, dans la barre qui apparaît en bas de l'écran dès qu'un champ est modifié. **Réinitialiser** annule les modifications non enregistrées. Tant qu'il reste des modifications non enregistrées, vous ne pouvez pas changer d'onglet.

## Onglet Serveur

![Onglet Serveur](../assets/v6/dashboard-serveur.png)

### Restriction d'accès au dashboard

Par défaut, les membres ayant la permission <mark>Gérer le serveur</mark> peuvent administrer le serveur depuis le dashboard. Le champ **Rôles autorisés** limite cet accès aux membres possédant l'un des rôles choisis.

:::warning
Lorsque cette option est active, les membres ayant « Gérer le serveur » perdent l'accès par défaut : pensez à leur donner l'un des rôles sélectionnés. Les administrateurs du serveur ont toujours accès, et sont les seuls à pouvoir modifier ce paramètre.
:::

### Langue & Général

- **Langue** : langue du bot sur tout le serveur, prioritaire sur la langue du client Discord (français ou anglais).
- **Channel de logs** : voir [Journalisation](./logs.md).

### Suppression des messages HRP

Voir [Suppression des messages HRP](./strip_ooc.md).
