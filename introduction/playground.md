---
title: Bac à sable
sidebar_position: 7
---

Le **bac à sable** ([playground.dicelette.app](https://playground.dicelette.app)) permet de lancer n'importe quel dé et de voir exactement comment le bot afficherait le résultat sur Discord, sans connexion ni serveur. C'est l'endroit idéal pour tester une notation, un critique personnalisé ou un [modèle d'affichage](../config/display.md) avant de l'utiliser.

![Bac à sable](../assets/v6/playground.png)

## Lancer un dé

- Saisissez une **expression de dé** puis cliquez sur **Lancer** (ou appuyez sur Entrée). Toute la [notation](./expression.mdx) du bot est acceptée : comparaisons, oppositions, critiques `{cs:…}`/`{cf:…}`, commentaires, jets partagés, lancers en masse, [modificateurs de la v6](./notation.mdx)…
- Les boutons **d4** à **d100** lancent directement un dé courant.
- Le menu **Exemples** remplit l'expression avec un cas typique : jet simple, comparaison, opposition, garder les meilleurs, jets partagés, jets multiples, critiques personnalisés, commentaire.

## Résultat

- **Aperçu** : le message tel qu'il apparaîtra sur Discord (mentions, markdown, symboles des dés).
- **Markdown** : le texte brut envoyé par le bot. Le bouton de copie le place dans le presse-papiers.
- Sous le message : le **total**, ainsi que le **minimum**, le **maximum** et la **moyenne** théoriques de l'expression.

L'**historique** garde vos derniers jets : cliquez sur une ligne pour reprendre l'expression, ou sur ↻ pour la relancer. **Effacer** vide l'historique.

## Configuration

Le panneau de **configuration**, à gauche, reproduit les réglages d'un serveur. Le bouton **Masquer la configuration** le replie pour laisser toute la place au résultat, et **Réinitialiser** remet toutes les options à zéro.

Les sections dépliables :
- **Générale** : [formule personnalisée](../config/custom_formula.md) et [désactivation de la comparaison](../config/dice_behaviour.md#désactiver-la-comparaison).
- **Personnage** : pseudo du joueur, nom du personnage et nom de la statistique, pour voir l'en-tête du message.
- **Critiques** : seuils de succès et d'échec critiques du modèle, éventuellement sur le dé naturel uniquement.

Les sections suivantes s'ouvrent dans une sous-page (le bouton **Retour à la configuration** ramène au menu) :
- **Statistiques** : définissez des statistiques (nom et valeur), puis utilisez-les dans vos dés avec `$nom` (par exemple `1d20+$force`).
- **Critiques personnalisés** : nom, signe et formule, comme dans le [modèle](../sheet/model/critics.md#personnalisées).
- **Affichage** : toutes les options de l'[affichage des jets](../config/display.md), mode simple ou modèle avancé.
- **Symboles des dés** : les [symboles](../config/display.md#symboles-des-dés) de chaque effet.
- **Liens et logs** : horodatage, lien vers le contexte et lien vers la sauvegarde du dé.

![Sous-page Affichage](../assets/v6/sous-page-affichage.png)

:::note
La configuration du bac à sable n'est pas enregistrée : elle est perdue en quittant la page. Pour l'appliquer à un serveur, reportez les mêmes réglages dans le [dashboard](../config/index.md).
:::

## Sur mobile

Sur un petit écran, la configuration est cachée : le bouton flottant **Configuration**, en bas à droite, ouvre le panneau sur le côté.

![Bouton Configuration sur mobile](../assets/v6/bouton-config-mobile.png)
