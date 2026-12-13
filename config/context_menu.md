---
title: Menu Contextuel
sidebar_position: 5
---

:::tip
Pour ouvrir un menu contextuel, faites un clic droit (ou un appui long sur mobile) sur un message, puis sélectionnez `Application`
:::

# Créer un lien vers un résultat

Cette commande permet de créer un lien direct vers un résultat de dé lancé avec le bot. Utile pour partager un résultat précis dans un autre canal ou avec un autre utilisateur.

Le format du lien se personnalise sur le [dashboard](./index.md), dans la section **Modèle du lien vers les résultats** :
- Par serveur, par les administrateurs : onglet **Jets**.
- Par joueur, pour chaque serveur : onglet **Personnel**.

:::important
Le format du serveur a la priorité sur le format de l'utilisateur.
:::

## Format

La section contient les champs suivants :
- **Format final** : combine les autres variables pour créer le lien.
- **Format d'une ligne de résultat** (`results`) : combinaison de `dé`, `info` et `dé original`, jointe par le séparateur.
- **Séparateur de résultats** : texte utilisé pour joindre plusieurs résultats.
- **Sous-formats** :
  - **Dés** : le résultat du dé lui-même, généralement `[RES](SIGNE)(COMPARAISON)`, par exemple `[29]>=10`.
  - **Info** : le texte d'information (critiques, dont personnalisés, échec ou réussite).
  - **Nom de la stat** : le nom de la statistique ou de la macro, si elle existe.
  - **Dés originaux** : le dé lancé, par exemple `1d100`.
  - **Personnage** : le nom du personnage ayant lancé le dé.

Lorsque les champs sont laissés vides, les valeurs par défaut sont utilisées. Le bouton **Réinitialiser** rétablit le format par défaut.

### Variables

Pour simplifier la création du format, vous pouvez utiliser les variables suivantes dans les champs de format :
- `{{dice}}` : Résultat du dé (exemple : `[29]>=10`)
- `{{info}}` : Texte d'information (exemple : `Échec critique`)
- `{{name}}` : Nom de la statistique (exemple : `Force`) ou de la macro
- `{{results}}` : Liste pouvant combiner plusieurs `{{dice}}` et `{{info}}`
- `{{link}}` : Lien vers le message contenant le résultat du dé.
- `{{original_dice}}` : Le dé original lancé (exemple : `1d100`)
- `{{character}}` : Le nom du personnage ayant lancé le dé

Il est aussi possible d'associer des fonctions spécifiques à ces variables, en ajoutant :
- `:upper` : met en majuscule tous les caractères.
- `:lower` : met en minuscule tous les caractères.
- `:title` : met en majuscule la première lettre de chaque mot.
- `:capitalize` : met en majuscule la première lettre uniquement.
- `:standardize` : Supprime les accents en remplaçant par les caractères standards (`é -> e`, `ü -> u`, etc.)
- `:trunc=N` : Tronque à N caractères. Par exemple, `{{name:trunc=5}}` donnera les `5` premiers caractères du nom.
- `:short` : Ne garde que les initiales si le mot en contient plusieurs (exemple : `Jean-Luc Picard` devient `JLP`).
- `:long` : Conserve le mot complet sans modification (exactement comme si aucune option n'était appliquée).
- `:standardize_short` : Fusion entre `:short` et `standardize`, sauf que les accents ne seront supprimés que pour les initiales (exemple : `Émile Zola` devient `EZ` au lieu de `ÉZ`). Doit être utilisé à la place de `:short` et `:standardize`.

Ces options sont appliquées dans l'ordre avec lequel elles sont écrites. Par exemple, `{{name:short:upper}}` donnera les initiales en majuscules.

Ces variables ne sont utilisables que dans les champs de format correspondants, et non dans le format final.

#### Résultats (`{{results}}`)

La variable `{{results}}` est en réalité une liste qui est jointe par le séparateur de résultats. Cette variable **ne peut** être composée que de :
- `{{dice}}`
- `{{info}}`
- `{{original_dice}}`

#### Final

Le format final ne peut contenir que les variables `{{results}}`, `{{link}}`, `{{name}}` et `{{character}}`.

![Schéma des variables](../assets/variable_diagram.png)

### Défaut

Par défaut, le format est défini comme suit :
- Final : `[[{{name}}{{results}}]](<{{link}}>)`,
- Résultats : ``{{info}} `{{dice}}` ``,
- Jointure résultats :`; `,
- Dé : `{{dice}}`,
- Info : `{{info}} - `,
- Nom : `__{{name}}__: `,
- Dé original : `{{original_dice}}`,
- Personnage : `{{character}}`

Ce qui donne : ``[[__Force__ :  Échec critique - `[29] ⩾ 10`]](<https://discord.com/channels/guildId/channelId/messageId>)``
