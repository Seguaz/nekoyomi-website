---
title: Diagnostic
titleTemplate: Dépannage - Guides
description: Vous rencontrez des problèmes avec une source ou l'application ? Suivez ces étapes pour les diagnostiquer et trouver des solutions.
---

# Diagnostic {#diagnosis}

Vous rencontrez des problèmes avec une source ou l'application ?
Suivez ces étapes pour les diagnostiquer et trouver des solutions.

## Diagnostic de base {#primary-diagnosis}

1. **Mettre à jour les extensions** : vérifiez les mises à jour dans <nav to="extensions"> ; aucune mise à jour ne doit être en attente.
1. **Mettre à jour l'application** : allez dans <nav to="about"> et appuyez sur **Rechercher des mises à jour**.
1. **Actualiser manuellement la série** : faites glisser vers le bas pour actualiser manuellement la série qui pose problème.
1. **Tester d'autres séries** : essayez d'autres séries de la même source.
1. **Mettre à jour WebView** : assurez-vous que votre WebView est à jour.
1. **WebView public** : essayez d'ouvrir la série dans le WebView public. Attendez la fin du CAPTCHA ou de la protection Cloudflare si nécessaire.
1. **Changer de connexion** : changez de réseau (Wi-Fi, données mobiles, VPN) et vérifiez que votre IP a bien changé.
1. **Vérification collective** : demandez à d'autres personnes de reproduire l'erreur.
1. **État de la source** : vérifiez l'état de la source dans un navigateur.
1. **Bouton Réessayer** : cherchez un bouton pour réessayer sur la page de la série.
1. **Paramètres avancés** : dans <nav to="advanced">, essayez ces options :
   - Effacer le cache
   - Effacer les cookies
   - Effacer la base de données
   - DNS over HTTPS
1. **Problèmes de téléchargement** : supprimez la file d'attente et relancez les téléchargements.
1. **Redémarrer Nekoyomi** : forcez l'arrêt de l'application, puis rouvrez-la.

Si l'une de ces solutions vous aide, allez à [Problème personnel](#personalized-issue).
Si vous n'êtes pas le seul concerné, allez à [Problème généralisé](#widespread-issue).

Si aucune de ces solutions ne vous aide, essayez de demander sur notre [serveur Discord](https://discord.gg/ZAUadQD5EM).

Consultez d'abord les salons Discord pour voir si votre problème est déjà connu.
S'il n'y figure pas, indiquez votre version de l'application ainsi que la source, l'animé et l'épisode qui posent problème.

::: tip Une mise à jour de l'extension peut résoudre votre problème
Patientez ou recherchez une mise à jour de l'extension si ce n'est pas déjà fait.
Il n'y a pas de date prévue pour les mises à jour.
:::

## Problème personnel {#personalized-issue}
Si vous êtes le seul à rencontrer un problème, vous faites peut-être face à une protection [Cloudflare](/docs/guides/troubleshooting/#cloudflare), à un bannissement d'IP ou à d'autres contre-mesures mises en place par les propriétaires de sites contre des programmes comme **Nekoyomi**.

**Pour limiter les problèmes à l'avenir :**
- Évitez d'utiliser les téléchargements avec cette source.
- Réduisez le nombre de séries de cette source dans votre bibliothèque.

::: warning
Ce sont des recommandations générales, car chaque site a ses propres limites et déclencheurs, qui ne sont pas rendus publics.
:::

## Problème généralisé {#widespread-issue}
Lorsque tout le monde rencontre un problème, il peut venir de l'extension ou de l'application :

1. Consultez les [tickets ouverts](https://github.com/Seguaz/Nekoyomi/issues)
2. Consultez les [tickets fermés](https://github.com/Seguaz/Nekoyomi/issues?q=is%3Aissue+is%3Aclosed) au cas où le problème serait résolu mais pas encore publié.
3. Si vous ne trouvez rien, créez un nouveau ticket.

::: warning
Si le problème vient du site lui-même, la seule solution est de patienter jusqu'à ce qu'il fonctionne à nouveau.
:::
