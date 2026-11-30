---
title: Problèmes courants
titleTemplate: Dépannage - Guides
description: Vous rencontrez des problèmes avec une source ou l'application ? Voici comment résoudre les difficultés courantes.
---

# Problèmes courants {#common-issues}

Vous rencontrez des problèmes avec une source ou l'application ?
Voici comment résoudre les difficultés courantes.

## Problèmes de base {#basic-issues}

### `Cannot Access SD Card` {#cannot-access-sd-card}
* Changez temporairement l'emplacement de téléchargement pour ne plus utiliser la carte SD, puis rétablissez-le et redémarrez l'application.
* Les noms de fichiers trop longs provoquent cette erreur. Le gestionnaire de fichiers d'Android ne prend pas en charge plus de **255** caractères.
  * Si vous savez de quel fichier il s'agit, raccourcissez le nom du fichier ou du dossier depuis un ordinateur, carte SD connectée.
* Sinon, supprimez le dossier de téléchargements de **Nekoyomi** sur la carte SD.

### Problèmes de stockage avec Android 11+ {#storage-issues-with-android-11}
Consultez [cette](/docs/faq/storage) section de la FAQ pour savoir comment le stockage limité (Scoped Storage) affecte **Nekoyomi** sous **Android 11+** et comment y remédier.

### Chargement lent {#slow-loading}
La lenteur des sources peut venir de la lenteur du site, de votre connexion Internet, ou de limites de requêtes ou de bannissements d'IP imposés par la source.

### La lecture est saccadée {#reading-is-laggy}
* Cela est dû à des images trop volumineuses dans les chapitres.
* Libérez de la mémoire vive (RAM).
* Utilisez des sources proposant des images plus petites.

### Application non installée {#app-not-installed}
Consultez la section « [Impossible d'installer l'application ou les extensions](/docs/guides/troubleshooting/#app-or-extension-installation-issues) ».

## Erreurs avancées {#advanced-errors}

### `Java.lang Exception: Failed to bypass Cloudflare` {#java-lang-exception-failed-to-bypass-cloudflare}
Cette erreur indique que la source sélectionnée est protégée par **Cloudflare**.

Consultez le [guide Cloudflare](/docs/guides/troubleshooting/#cloudflare) pour trouver des solutions.
Si le problème persiste, la source utilise peut-être une protection **Cloudflare** élevée.

### `Unable to resolve host` / `Connection failed` / `Failed to connect to` / `timeout` / `connection reset` {#unable-to-resolve-host-connection-failed-failed-to-connect-to-timeout-connection-reset}
Ces erreurs indiquent des problèmes de connexion. Causes possibles :

* Connexion Internet faible.
* L'application n'a pas accès à Internet.
* Votre fournisseur d'accès à Internet a bloqué le site.
* Le site est hors service.

Essayez ces solutions :

* Activez **DNS over HTTPS** dans <nav to="advanced">.
* Changez de réseau (Wi-Fi, données mobiles, VPN).
* Redémarrez votre routeur.

### `java.security.cert.CertPathValidatorException` / `Chain validation failed` {#java-security-cert-certpathvalidatorexception-chain-validation-failed}
Problème de validation du certificat de la source.

Essayez ces solutions :

* Vérifiez si le certificat a expiré à l'aide d'un outil de vérification SSL.
* Réglez correctement la date et l'heure de l'appareil.
* Dans <nav to="advanced">, essayez **Effacer le cache** et **Effacer les cookies**.
* Changez de réseau (Wi-Fi, données mobiles, VPN).
* Redémarrez l'appareil.

### `Attempt to invoke virtual method 'com.hippo.unifile...'` {#attempt-to-invoke-virtual-method-com-hippo-unifile}

Causes de cette erreur liée au stockage :

* Stockage plein : vérifiez l'appareil ou la carte SD.
* Accordez à **Nekoyomi** l'accès à la carte SD dans les paramètres d'Android.
* Problèmes d'accès au dossier de téléchargement : vérifiez les chemins.
* Support d'écriture corrompu ou inaccessible : vérifiez-le avec un gestionnaire de fichiers.

## Erreurs HTTP {#http-errors}
Vous rencontrez des erreurs HTTP ? Voici ce qu'elles signifient et comment y remédier.

### `HTTP Error: 403` - Accès interdit {#http-error-403-forbidden}
Raisons possibles de cette erreur :
* La source sélectionnée est protégée par Cloudflare. Consultez le [guide Cloudflare](/docs/guides/troubleshooting/#cloudflare) pour trouver des solutions.
* La source est peut-être hors service, a supprimé la série ou a banni votre IP.
  > Ouvrez WebView pour le vérifier.

### `HTTP Error: 404` - Introuvable {#http-error-404-not-found}
Cette erreur indique probablement une source hors service ou une série supprimée.
* Utilisez **WebView** pour le vérifier.
  > Envisagez de passer à une autre source pour cette série.

### `HTTP Error: 429` - Trop de requêtes {#http-error-429-too-many-requests}
Cette erreur suggère que la source a temporairement banni votre IP à cause de téléchargements ou de lectures trop rapides.

### `HTTP Error: 5xx` {#http-error-5xx}
Les erreurs comme `500`, `502`, etc. indiquent des problèmes côté serveur, du côté de la source.

[Vérifiez la source dans WebView](/docs/guides/troubleshooting/#accessing-websites-via-webview) pour confirmer si elle est hors service.

### `HTTP Error: 1006` {#http-error-1006}
Cette erreur signifie que la source a temporairement banni votre IP.

### `HTTP Error: 1020` {#http-error-1020}
Cette erreur indique la violation d'une règle de pare-feu définie par le propriétaire du site.
Le propriétaire a peut-être renforcé la protection Cloudflare ou bloque les IP situées hors de son pays.

::: warning
Pour les erreurs non répertoriées ou si ces instructions ne vous aident pas, consultez la page [Diagnostic](/docs/guides/troubleshooting/diagnosis).
:::
