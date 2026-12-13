---
title: "Gérer le modèle"
description: "Créer, modifier et supprimer le modèle de fiche de personnage depuis le dashboard."
sidebar_position: 1
---

Le modèle se gère dans l'onglet **Modèle** du [dashboard](../../config/index.md). Les joueurs sans droit d'administration y voient le modèle en lecture seule.

:::info
Les commandes `/modèle enregistrer`, `/modèle modifier` et `/modèle supprimer` ont été retirées en v6 : tout se fait sur le dashboard.
:::

## Créer le modèle

![Aucun modèle](../../assets/v6/modele-vide.png)

Sans modèle, l'onglet propose le bouton **Créer un modèle**. Une fenêtre s'ouvre, avec plusieurs onglets :

- **Channels** :
  - **Channel du modèle** (obligatoire) : salon textuel où le bot envoie le message du modèle, avec le bouton d'enregistrement des personnages. Le message est épinglé.
  - **Channel par défaut** : salon (texte ou forum[^1]) où sont publiées les fiches.
  - **Channel privé** (optionnel) : salon des fiches privées.
- **Général** : nom de personnage obligatoire, total des statistiques et **distribution forcée** (erreur si la somme des statistiques est inférieure au total), dé type, seuils de succès et d'échec critiques. Voir [Dés et critiques](./dice.md).
- **Statistiques** : nom, minimum, maximum, ou combinaison d'autres statistiques, et exclusion du dé type. Voir [Statistiques](./statistics.md).
- **Macros** : dés de compétence, nom et formule.
- **Critiques personnalisés** : voir [Critiques](./critics.md).

Le bouton **Importer** remplit le formulaire à partir d'un fichier JSON (un modèle exporté, ou créé avec le [formulaire](../form.mdx)).

Cliquez sur **Sauvegarder** pour enregistrer le modèle et envoyer son message.

:::danger À propos des fiches privées
Si la fiche n'est pas marquée comme privée mais est publiée dans un salon auquel les joueurs n'ont normalement pas accès, ils peuvent tout de même la voir avec <mark>`/afficher`</mark> et <mark>`/graph`</mark>.
:::

## Modifier le modèle

Le bouton **Modifier** rouvre la même fenêtre. Dans l'onglet **Channels**, deux options s'ajoutent :
- **Mettre à jour tous les personnages du serveur** : met à jour les informations du modèle sur toutes les fiches existantes.
- **Supprimer tous les personnages du serveur** : supprime définitivement toutes les fiches. Pensez à les [exporter](../import_export.md) avant.

Le bouton **Exporter** télécharge le modèle au format JSON.

Changer le salon par défaut ne déplace pas les fiches existantes : leur salon et leur message sont conservés.

## Supprimer le modèle

Le bouton **Supprimer** retire le modèle (et son message, si le bot y a accès). Les personnages existants ne sont pas affectés.

## Autres réglages de l'onglet

- **Channels fiches** : salon par défaut et salon privé, modifiables sans rouvrir le modèle.
- [**Rôles automatiques**](../../config/auto_role.md).
- [**Auto-inscription**](../../config/self_registration.md).

---

<small>Pour plus d’informations sur la syntaxe des champs : [consultez la page dédiée](../../introduction/format.mdx).</small>

[^1]: Avec un forum, le bot crée automatiquement un post pour chaque personnage, où le joueur (et les administrateurs) sont mentionnés.
