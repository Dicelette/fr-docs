---
title: Préfixe des commentaires
sidebar_position: 4
---
Par défaut, il est possible de modifier le commentaire d'un jet de dés en répondant au message du résultat avec un commentaire préfixé par `///`. Seuls vos propres jets peuvent être modifiés.

Ce préfixe se change dans le champ **Préfixe d'édition des commentaires** (section *Général* de l'onglet **Personnel**, ou de l'onglet *Joueur* de [Mon compte](./account.md)). Videz le champ pour revenir au préfixe par défaut (`///`).

Les regex sont supportés avec la syntaxe suivante : `$/regex/flags$`.

:::example[ `$/\({2}(.*)\){2}/$` qui matchera `((commentaire))` et remplacera le commentaire par `commentaire` ]
:::

Si vous utilisez un regex, il y a deux possibilités :
- Dans le cas où vous capturez un groupe (`(.*)` dans l'exemple), le commentaire sera remplacé par le contenu du groupe capturé.
- Dans le cas où vous ne capturez pas de groupe, le commentaire sera remplacé par le texte détecté par le regex, en incluant donc le texte du regex. Par exemple, avec le regex `$/\({2}.*\){2}/$`, le commentaire sera remplacé par `((commentaire))` et non pas par `commentaire`.

:::info
La modification par réponse ne fonctionne que sur les serveurs qui ont le bot : ailleurs (messages privés, bot ajouté à votre compte), Discord ne lui transmet pas les messages.
:::
