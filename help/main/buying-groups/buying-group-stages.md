---
title: Étapes des groupes d’achat
description: Découvrez le fonctionnement des étapes de groupe d’achat dans Adobe [!DNL Journey Optimizer B2B Edition], depuis l’examen et la configuration d’un modèle d’étape jusqu’à l’utilisation d’étapes dans les parcours de compte.
feature: Buying Groups
role: User
level: Beginner
doc-type: Feature Video
duration: 569
last-substantial-update: 2026-12-07
jira: KT-17438
exl-id: 413980c6-9705-4bc6-a0f1-61605719db37
source-git-commit: 7fea80b4bc5df7814e36b0770a38974f73c784b7
workflow-type: tm+mt
source-wordcount: '494'
ht-degree: 1%
---
# Étapes des groupes d’achat

Découvrez comment les étapes du groupe d’achats suivent la progression d’un achat dans [!DNL Adobe Journey Optimizer B2B Edition]. Une étape décrit où un groupe en est dans son processus de prise de décision, et non le nombre de rôles attribués. Un groupe d&#39;achat complet peut encore être au début de sa décision.

Ce tutoriel est destiné aux professionnels du marketing qui souhaitent aligner un cycle de vie partagé avec les ventes et utiliser la progression des groupes d’achats pour guider les parcours de compte.

>[!VIDEO](https://video.tv.adobe.com/v/3509253/?learn=on&enablevpops)

>[!NOTE]
>
>La vidéo passe en revue un modèle actif existant et utilise des captures d’écran de documentation pour expliquer la configuration et les configurations de parcours spécifiques à une étape. Il ne publie pas de modèle ni ne présente un changement d’étape réel.

Inclus dans cette vidéo :

* Ouvrez l’onglet **Étapes** dans l’espace de travail Groupes d’achats et passez en revue un modèle dynamique.
* Planifiez le cycle de vie avec le marketing et les ventes, puis créez un modèle de brouillon avec des noms et des descriptions d’étape. Un seul modèle d’étape est pris en charge.
* Désignez une ou plusieurs étapes de point d’entrée, une étape de succès et des étapes d’échec facultatives. Les points d’entrée permettent à un groupe d’entrer à partir d’un état vide.
* Définissez les règles **Transit autorisé vers** pour chaque étape hors destination. Les transitions peuvent se ramifier et une étape d’échec peut éventuellement comporter un chemin de réactivation. L’ordre de la liste des phases contrôle l’affichage, et non la progression.
* Passez en revue la table de transition, résolvez les erreurs de validation et confirmez la publication pour activer le modèle.
* Associez le modèle dynamique à une solution qui vous intéresse. Si l&#39;option **Mettre à jour les groupes d&#39;achats existants** est activée, les groupes existants sont mis à jour tout au long du cycle de synchronisation de 24 heures, et non immédiatement.
* Acheminer les comptes avec **A un groupe d&#39;achat** ou des personnes avec **membre du groupe d&#39;achat**, en utilisant l&#39;intérêt de la solution associée et une contrainte d&#39;étape de **groupe d&#39;achat**.
* Utilisez l&#39;action de compte **Mettre à jour l&#39;étape du groupe d&#39;achat** pour demander une transition autorisée. Le modèle lié n’applique pas un déplacement qu’il n’autorise pas.
* Utilisez l’événement de compte **Changement dans l’étape du groupe d’achat** pour répondre à la progression, avec des contraintes de **nouvelle étape**, **étape précédente** ou **date de l’activité** selon les besoins.
* Vérifiez la condition, l’action ou la définition d’événement résultante dans les propriétés de nœud avant d’utiliser le parcours .

>[!IMPORTANT]
>
>Les étapes enregistrées ne peuvent pas être supprimées et les modèles publiés sont en lecture seule. Examinez le cycle de vie et les transitions autorisées avant de les publier. Ne vous limitez pas à la suppression d’un modèle comme stratégie de récupération ; confirmez les restrictions actuelles avant d’apporter des modifications irréversibles.

Dans les exemples de parcours, une condition de division pour **Luma Secure** à **Achat** achemine les comptes qualifiés ou les membres du groupe d’achat ; elle ne modifie pas leur étape. Sélectionner uniquement l’intérêt de la solution ne rend pas un fractionnement basé sur les étapes.

L’exemple d’événement spécifie _Luma Secure_ et _l’étape précédente : sensibilisation_, mais n’affiche pas de contrainte _Nouvelle étape_. Il ne se limite pas à une transition de la sensibilisation à l&#39;intention. Ajoutez uniquement les contraintes requises par votre scénario et ne copiez pas une date de démonstration expirée.

Pour plus d’informations, voir [_Étapes d’achat de groupe_](https://experienceleague.adobe.com/fr/docs/journey-optimizer-b2b/user/accounts/buying-groups/buying-group-stages) dans le guide d’utilisation.
