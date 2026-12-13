---
title: Affichage des jets
sidebar_position: 3
---

La section **Affichage des jets** de l'onglet **Jets** du dashboard définit la forme des messages de résultat envoyés par le bot. Un **aperçu** à droite montre en direct le rendu d'un jet avec une comparaison et d'un jet simple ; le bouton **Relancer** tire de nouveaux dés.

Deux modes sont disponibles :
- **Simple** : des interrupteurs et des listes déroulantes pour les cas courants.
- **Avancé (modèle)** : un modèle de message entièrement libre, écrit avec des variables `{{…}}`.

Les options **Verdict**, **Dés** et **Logs** s'appliquent dans les deux modes.

:::info
L'affichage est celui du serveur pour tout le monde : il n'existe pas d'affichage par joueur sur un serveur qui a le bot. Votre propre affichage ne s'applique qu'ailleurs, voir [Mon compte](./user%20settings/account.md).
:::

## Mode simple

![Mode simple](../assets/v6/affichage-simple.png)

### En-tête du jet

- **Nom affiché** : ce qui identifie le lanceur.
  - <u>Personnage et mention</u> (par défaut) : `Aria (@Joueur)`. Sans personnage, seule la mention est affichée.
  - <u>Personnage seul</u> : le nom du personnage (la mention est utilisée s'il n'y en a pas).
  - <u>Mention seule</u> : `@Joueur`.
- **Position du commentaire** : <u>Sur sa propre ligne</u> (sous le joueur, par défaut) ou <u>À côté du joueur</u>.
- **Masquer la comparaison à côté du joueur** : retire le rappel `(⩾ 10)` de l'en-tête.
- **Masquer la mention du joueur** : retire la mention quand le bot répond directement au lanceur (commande slash, ou message conservé). Cela évite une notification inutile.

### Ligne du jet

- **Masquer la notation** : retire le dé lancé (`1d20+3`).
- **Masquer le détail des dés** : retire les dés obtenus (`[14]+3`).

Avec les deux options actives, la ligne ne contient plus que le verdict et le total.

## Options communes

### Verdict

- **Désactiver la comparaison succès/échec** : voir [Comportement des dés](./dice_behaviour.md#désactiver-la-comparaison).
- **Succès**, **Échec**, **Succès critique**, **Échec critique** : remplacent les mots affichés pour le verdict. Laissez vide pour garder le texte par défaut, traduit dans la langue du serveur.

:::tip
Le [karma](./karma.md) reconnaît vos mots personnalisés : les succès et échecs restent comptés.
:::

### Dés

- **Ordre de tri des résultats** : trie par défaut les dés de chaque groupe (`4d6` → `[1, 3, 4, 6]`). Choix entre <u>Aucun</u> (par défaut), <u>Croissant</u> et <u>Décroissant</u>. Un tri écrit dans le dé ([`s`, `sa`, `sd`](https://dice-roller.github.io/documentation/guide/notation/modifiers.html#sorting)) reste prioritaire.
- **Symboles des dés** : voir [ci-dessous](#symboles-des-dés).

### Logs

- **Afficher l'horodatage dans les logs** : ajoute la date et l'heure du jet (à l'heure du lecteur) dans la copie du résultat (fil ou salon de résultats). Dans le modèle avancé, il s'agit de la variable `{{time}}`.

## Symboles des dés

Le détail des dés signale l'effet des modificateurs par un symbole collé au dé : `[6!, 3]` pour une explosion, `[20▲]` pour un succès critique, etc.

![Symboles des dés](../assets/v6/symboles-des.png)

Chaque symbole peut être remplacé par le texte ou l'emoji de votre choix. Laisser un champ vide garde le symbole par défaut, et l'icône 👁 le **masque** complètement. Le nombre entre parenthèses indique combien de symboles sont modifiés.

| Effet | Symbole par défaut | Exemple |
|---|---|---|
| Explosion | `!` | `2d6!` |
| Explosion cumulée | `!` | `2d6!!` |
| Explosion pénétrante | `p` | `2d6!p` |
| Explosion par lot | `!m` | `2d6!m` |
| Échec d'explosion par lot | `mf` | `2d6!m>=5f<=2` |
| Succès critique | `▲` | `1d20cs` |
| Échec critique | `▼` | `1d20cf` |
| Succès (cible) | `✓` | `{5d10>=8}` |
| Échec (cible) | `✗` | `4d6>4f<3` |
| Dé écarté | <s>barré</s> | `4d6kh3` |
| Plafonné (max) | `v` | `4d6max3` |
| Plancher (min) | `^` | `4d6min3` |
| Relancé | `r` | `2d6r<3` |
| Relancé une fois | `ro` | `2d6ro<3` |
| Unique | `u` | `3d10u` |
| Unique une fois | `uo` | `3d10uo` |

:::note
Les dés écartés (`kh`, `dl`…) sont toujours barrés : le symbole ne fait que s'y ajouter. Un symbole fait au plus 8 caractères et ne peut pas contenir d'accent grave (`` ` ``).
:::

## Mode avancé (modèle)

![Mode avancé](../assets/v6/affichage-avance.png)

Le mode avancé remplace les options d'en-tête et de ligne par **un seul modèle**, qui décrit tout le message. Les valeurs sont **brutes** : c'est à vous d'écrire le markdown autour (`**gras**`, `*italique*`, `` `code` ``, `> citation`, `-# petit texte`…).

En passant en mode avancé, le champ est prérempli avec un modèle équivalent à vos options simples. Le bouton **Réinitialiser** le remet à cet état. Revenir au mode simple conserve le modèle pour plus tard.

Le modèle par défaut :

```md
{{name}} (`{{compare}}`) • {{time}}
 [__{{stat}}__] *{{comment}}*
  **{{verdict}}** — `{{notation}}` ⟶ `{{details}}` = `{{total}}`
```

### Variables

Le bouton **?** du champ ouvre la liste des variables.

![Aide des variables](../assets/v6/aide-variables.png)

**Message** (une seule fois) :

| Variable | Contenu | Exemple |
|---|---|---|
| `{{name}}` | Le personnage et la mention, comme le bot les affiche | **<u>Aria</u>** (*@Joueur*) |
| `{{character}}` | Le nom du personnage, s'il y en a un | `Aria` |
| `{{player}}` | La mention du joueur | `@Joueur` |
| `{{compare}}` | La comparaison du jet | `⩾ 10` |
| `{{time}}` | La date et l'heure, si l'horodatage est activé | `07/12/2026 08:57` |
| `{{stat}}` | La statistique utilisée | `Force` |
| `{{comment}}` | Le commentaire du jet | `Attaque` |

**Lignes du jet** (répétées pour chaque résultat) :

| Variable | Contenu | Exemple |
|---|---|---|
| `{{verdict}}` | Le verdict (succès, échec, critique), avec vos mots personnalisés | `Succès` |
| `{{notation}}` | Le dé lancé, avec les valeurs des statistiques | `1d20+3` |
| `{{details}}` | Le détail des dés obtenus | `[14]+3` |
| `{{dice}}` | Les dés obtenus seuls, sans les modificateurs | `[14]` |
| `{{total}}` | Le résultat, avec la comparaison s'il y en a une | `[17] ⩾ 10` |

### Règles

- **Lignes répétées** : une ligne qui contient une variable de jet est répétée pour chaque résultat. Avec un [jet partagé](../introduction/expression.mdx#jets-uniques-partagés-réutilisation-de-résultats) ou un [lancer en masse](../introduction/expression.mdx#lancers-en-masse-bulk-rolls), elle apparaît une fois par résultat.
- **Variables vides** : quand une variable n'a pas de valeur (pas de commentaire, pas de statistique, pas d'horodatage…), le bot retire aussi le markdown et les guillemets qui l'entourent, le séparateur qui la précède (`—`, `•`, `|`, `:`, `#`, ou une flèche comme `←`, `→`, `⟶`), ou celui qui la suit s'il n'y en a pas avant, et la ligne entière si elle devient vide. Inutile donc de prévoir un modèle « sans commentaire ».
- **Auteur obligatoire** : le modèle doit contenir `{{name}}`, `{{player}}` ou `{{character}}`. Le bot s'en sert pour retrouver l'auteur du jet (modification du commentaire, karma).
- **Au moins une variable de jet** : `{{verdict}}`, `{{notation}}`, `{{details}}`, `{{dice}}` ou `{{total}}`.
- **Sans `{{verdict}}`**, le modèle reste valide, mais les succès et échecs ne sont plus comptés dans le [karma](./karma.md).

Le dashboard refuse de sauvegarder un modèle qui ne respecte pas les deux règles obligatoires, et affiche un avertissement pour le verdict.

:::example[Une ligne compacte]
```md
{{character}} · {{stat}} : **{{verdict}}** ({{total}}) — *{{comment}}*
```
Donne : `Aria · Force : **Succès** ([17] ⩾ 10) — *Attaque*`, ou `Aria · Force : **Succès** ([17] ⩾ 10)` sans commentaire.
:::

:::example[Résultat en citation]
```md
-# {{player}} • {{time}}
> **{{verdict}}** `{{total}}`
> -# {{notation}} ⟶ {{details}}
```
:::

:::tip
Le [bac à sable](../introduction/playground.md) permet de tester un modèle sur n'importe quel dé avant de l'enregistrer.
:::

<small>Pour plus d’informations sur la syntaxe des champs : [consultez la page dédiée](../introduction/format.mdx).</small>
