# Installer Gabio sur Windows, Android, Mac, iPhone ou iPad

[Présentation de Gabio](README.md) · [English guide](GUIDE.en.md) · [Première lecture](#lancer-un-film-ou-un-épisode) · [Regarder ensemble](#regarder-ensemble) · [Dépannage](#dépannage) · [Signaler un problème](#signaler-un-problème)

Les captures utilisent des données de démonstration. Certains menus varient selon l’appareil.

## Télécharger Gabio

| Votre appareil | Fichier à choisir | Installation |
| --- | --- | --- |
| PC Windows 64 bits | [Windows 6.3.0 · EXE](https://github.com/GabGaabS/gabio-release/releases/download/v6.3.0/Gabio-Setup-6.3.0.exe) | [Guide Windows](#installer-sur-windows) |
| Android 13 ou plus récent | [Android 3.0.1 · ARM64](https://github.com/GabGaabS/gabio-release/releases/download/android-v3.0.1/Gabio-Android-3.0.1-arm64-v8a.apk) pour la plupart des téléphones ou [APK universel](https://github.com/GabGaabS/gabio-release/releases/download/android-v3.0.1/Gabio-Android-3.0.1-universal.apk) | [Guide Android](#installer-sur-android) |
| Mac sous macOS 13 ou plus récent | Préversion 1.6.2 pour [puce Apple](https://github.com/GabGaabS/gabio-release/releases/download/apple-v1.6.2/Gabio-macOS-1.6.2-arm64.zip) ou [Intel](https://github.com/GabGaabS/gabio-release/releases/download/apple-v1.6.2/Gabio-macOS-1.6.2-x64.zip) | [Guide Mac](#installer-sur-mac) |
| iPhone ou iPad | Préversion 1.6.2 avec signature personnelle. **Attendez sur iOS et iPadOS 17.** | [Guide AltStore Classic](#installer-sur-iphone-ou-ipad) |

> [!WARNING]
> Sur **iOS 17 et iPadOS 17**, la préversion actuelle peut se fermer dès le lancement. Attendez la prochaine version, y compris pour une mise à jour. Les versions antérieures à 17 ne sont pas prises en charge.

Les notes et fichiers officiels sont sur les pages [Windows](https://github.com/GabGaabS/gabio-release/releases/tag/v6.3.0), [Android](https://github.com/GabGaabS/gabio-release/releases/tag/android-v3.0.1) et [Apple](https://github.com/GabGaabS/gabio-release/releases/tag/apple-v1.6.2). Le repère **Latest** de GitHub suit Windows. Le code de l’application reste privé.

## Installer sur Windows

Terminez votre lecture ou quittez la salle, puis ouvrez **Paramètres → Mises à jour → Rechercher une mise à jour**. Depuis la 6.2.0, cliquez sur **Installer et relancer** pour passer à la 6.3.0. Sur les versions plus anciennes, cliquez d’abord sur **Télécharger 6.3.0** si ce bouton apparaît.

Si Gabio indique encore « Gabio est à jour », réessayez dans quelques minutes. Vous pouvez aussi installer le fichier ci-dessous par-dessus la version actuelle. Gardez votre installation pour conserver votre bibliothèque et vos réglages.

### Première installation

1. Téléchargez [Gabio-Setup-6.3.0.exe](https://github.com/GabGaabS/gabio-release/releases/download/v6.3.0/Gabio-Setup-6.3.0.exe). Les fichiers `.blockmap` et `latest.yml` servent aux mises à jour automatiques. Seul l’EXE vous sera utile.
2. Fermez Gabio s’il est ouvert. Dans **Téléchargements**, double-cliquez sur le fichier et suivez les étapes. Ouvrez ensuite Gabio depuis le menu **Démarrer**.

### Si Windows affiche « Windows a protégé votre ordinateur »

<img loading="lazy" decoding="async" src="https://wiki.unil.ch/ci/uploads/images/gallery/2025-07/smartscreen1.png" alt="Fenêtre bleue SmartScreen avec le lien Informations complémentaires encadré" width="370">

*Exemple de l’alerte SmartScreen du [Centre informatique de l’Université de Lausanne](https://wiki.unil.ch/ci/uploads/images/gallery/2025-07/smartscreen1.png).*

1. **Lisez le message.** Si Windows indique qu’un logiciel malveillant a été détecté, choisissez **Ne pas exécuter**. Gardez Microsoft Defender activé.
2. Si le message indique seulement que l’application est inconnue, cliquez sur **Informations complémentaires** pour afficher le nom du fichier et l’éditeur. Pour cette version, le fichier attendu est **Gabio-Setup-6.3.0.exe**. L’éditeur peut être indiqué comme inconnu car l’installateur est sans signature Windows.
3. Vérifiez que le fichier provient de la [publication officielle 6.3.0](https://github.com/GabGaabS/gabio-release/releases/tag/v6.3.0). Si vous avez confiance dans ce fichier et acceptez le risque, **Exécuter quand même** peut être proposé. En cas de doute, annulez. Si le bouton est absent, respectez le blocage de Windows. [À propos de SmartScreen chez Microsoft](https://learn.microsoft.com/fr-fr/windows/apps/package-and-deploy/smartscreen-reputation).

<details>
<summary>Vérifier le fichier téléchargé avec PowerShell</summary>

Dans l’Explorateur, ouvrez le dossier contenant l’installateur. Faites un clic droit sur une zone vide et choisissez **Ouvrir dans le Terminal**. Dans PowerShell, collez cette commande et appuyez sur Entrée.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Gabio-Setup-6.3.0.exe
```

La colonne **Hash** doit correspondre à cette valeur pour la 6.3.0, sans tenir compte des majuscules.

```text
C4E07A7772C553EC6E99A86FC857EEC6566909925C28428D2367EEDDA8E718EA
```

Si le résultat diffère, n’ouvrez pas le fichier.

</details>

## Installer sur Android

Les étapes ci-dessous installent la version stable **3.0.1**. Pour essayer le nouvel écran [Amis](#inviter-un-ami), choisissez plutôt l’APK ARM64 sur la page de la [préversion facultative 3.3.0 (50)](https://github.com/GabGaabS/gabio-release/releases/tag/android-v3.3.0). Elle inclut les correctifs de sécurité de la 3.0.2.

1. Vérifiez la version dans **Paramètres → À propos du téléphone → Version d’Android**. Il faut Android 13 ou plus récent.
2. Téléchargez l’[APK ARM64](https://github.com/GabGaabS/gabio-release/releases/download/android-v3.0.1/Gabio-Android-3.0.1-arm64-v8a.apk). Un APK est un fichier d’installation Android. En cas d’incompatibilité avec le processeur, choisissez l’[APK universel](https://github.com/GabGaabS/gabio-release/releases/download/android-v3.0.1/Gabio-Android-3.0.1-universal.apk).
3. Ouvrez le fichier depuis **Téléchargements**. Si Android demande l’autorisation [d’installer des applications depuis cette source](https://support.google.com/android/answer/9457058?hl=fr), accordez-la au navigateur ou au gestionnaire de fichiers utilisé. Vous pourrez la retirer après l’installation. Gardez Play Protect activé.
4. Appuyez sur **Installer** ou **Mettre à jour**. Pour la suite, utilisez **Profil → Mises à jour**.

Si vous utilisez déjà la préversion **3.2.0**, ouvrez **Profil → Mises à jour** et touchez **Installer** pour passer à la 3.3.0. Si Android le demande, autorisez Gabio à installer des applications, puis confirmez la mise à jour.

**« Application non installée »**. Vérifiez la version d’Android, l’espace libre et le fichier choisi. Si une mise à jour est refusée, gardez votre installation et relevez le message exact. Désinstaller Gabio ou effacer ses données peut supprimer la bibliothèque et les téléchargements.

### Si Android affiche un avertissement

Ces deux exemples montrent des parcours différents sur Android 13. Votre téléphone peut n’en afficher qu’un.

<img loading="lazy" decoding="async" src="assets/guide/android-installation-sources-inconnues.png" alt="Android affiche l’autorisation pour Chrome. Le bouton Autoriser depuis cette source est désactivé." width="235"> <img loading="lazy" decoding="async" src="assets/guide/android-gabio-confirmation.png" alt="L’ouverture de l’APK de Gabio depuis Fichiers déclenche un avertissement avec Annuler et Continuer" width="235">

- **Depuis le navigateur**. La première capture montre où se trouve l’autorisation. Vérifiez le nom du navigateur avant de la lui accorder. Après installation, vous pouvez la retirer dans **Paramètres → Applications → Accès spécial → Installation d’applis inconnues**.
- **Depuis Fichiers**. La seconde capture apparaît à l’ouverture de l’APK officiel. Si vous n’êtes pas à l’origine du téléchargement ou si une menace est signalée, choisissez **Annuler**. Gardez Play Protect activé.

### Premier lancement sur Android

Choisissez un nom pour vos séances entre amis. Vous pouvez remettre les addons et la synchronisation à plus tard. Pour rouvrir ces étapes, touchez **Profil → Revoir la configuration initiale**.

## Choisir Français ou English

Sur Windows et Mac, ouvrez **Paramètres → Langue de l’interface**. Sur Android, allez dans **Profil → Langue de Gabio**. Sur iPhone et iPad en anglais, cherchez **Profile → App language**. Les langues du son et des sous-titres se règlent séparément.

## Lancer un film ou un épisode

Gabio lit vos fichiers personnels et les vidéos proposées par vos sources. Les extensions compatibles Stremio peuvent compléter les catalogues. Quand vous utilisez un torrent, [les autres participants à l’échange peuvent voir votre adresse IP](https://www.bittorrent.com/en/support/solutions/articles/29000051981-can-other-users-see-my-ip-address-while-downloading-or-seeding-/).

1. Dans **Découvrir**, recherchez un titre et ouvrez sa fiche. Pour une série, choisissez la saison et l’épisode.
2. Sélectionnez une **source**, c’est-à-dire la copie de la vidéo que vous souhaitez lire. Une affiche peut apparaître sans qu’une vidéo soit disponible. Un **addon** est une extension qui propose des catalogues, des sources ou des sous-titres. Dans **Addons**, choisissez des fournisseurs de confiance et utilisez les contenus que vous avez le droit de regarder.
3. Dans le lecteur, ouvrez les menus audio et sous-titres pour choisir les pistes. Les pistes **SDH** précisent aussi les bruitages et les personnes qui parlent. Si le texte apparaît trop tôt ou trop tard, ajustez son décalage. Le lecteur permet aussi de régler la vitesse.

Sur Windows, **Choisir un fichier local** ouvre une vidéo de votre PC. Sinon, filtrez les sources par langue ou qualité. Le fournisseur peut annoncer une langue absente du fichier. Vérifiez les pistes dans le lecteur.

<img loading="lazy" decoding="async" src="assets/guide/gabio-fiche.png" alt="Fiche Windows avec les boutons de lecture, de choix de source et de séance à plusieurs" width="800">

## Voir les films d’un réalisateur ou d’un acteur

Sur Windows 6.3.0 ou dans la préversion Android 3.3.0, sélectionnez **Personnes** dans la barre de recherche du PC ou dans **Découvrir** sur Android. Saisissez un nom puis validez. Pour distinguer les homonymes, regardez le film et, si elle apparaît, l’année de naissance.

<img loading="lazy" decoding="async" src="assets/guide/gabio-personnes.png" width="1281" alt="Recherche de Nolan sur PC avec un film et une année de naissance pour chacun des quatre résultats">

Choisissez **Films réalisés** ou **Rôles au cinéma**. Vous pouvez aussi toucher un nom sous **Réalisation** ou **Acteurs principaux** sur la fiche d’un film. Chaque rôle a son propre pourcentage. Chaque film compte une fois, même si vous le revoyez. Pour choisir le prochain, cochez **Masquer les films vus**.

En mode **Personnes**, Gabio envoie votre recherche à Wikidata. Pour réserver le nom à ce service, sélectionnez ce mode avant de le saisir.

La liste dépend des films sortis répertoriés sur Wikidata avec un identifiant IMDb. Certains crédits peuvent manquer. Gabio compare les films à votre historique et à vos imports Letterboxd sur votre appareil.

## Reprendre la lecture et suivre une série

Dans la bibliothèque, touchez l’affiche sous **Reprendre**. Gabio peut réutiliser la même source si elle est encore en cache. Pour un trajet, téléchargez les épisodes à l’avance et vérifiez que le transfert est terminé. Le cache de lecture est temporaire. Sur Android, vous pouvez aussi libérer automatiquement l’espace occupé par les épisodes terminés.

<img loading="lazy" decoding="async" src="assets/guide/android-decouvrir.png" alt="Découvrir sur Android avec les filtres et les affiches" width="300"> <img loading="lazy" decoding="async" src="assets/guide/android-bibliotheque.png" alt="Bibliothèque Android avec les positions de reprise sous les affiches" width="300">

Dans **Séries suivies**, la cloche règle les alertes pour chaque série. Les dates annoncées et les titres des prochains épisodes apparaissent dès qu’ils sont connus. Il peut s’écouler un délai avant qu’une source soit disponible. Les **Statistiques** récapitulent vos visionnages par mois et par année.

<img loading="lazy" decoding="async" src="assets/guide/gabio-series.png" alt="Bibliothèque Windows avec les prochaines diffusions et la cloche de chaque série" width="800">

Pour retrouver votre progression sur un autre appareil, ouvrez **Paramètres → Profil et synchronisation** sur Windows ou **Profil → Synchronisation** sur Android. Saisissez votre code d’association uniquement sur vos propres appareils. Vos fichiers vidéo restent sur l’appareil qui les a téléchargés.

## Notes et statistiques

Sur Windows, ouvrez **Paramètres → Compte Letterboxd** pour connecter votre compte ou importer le fichier `ratings.csv` de votre export. La synchronisation du compte récupère aussi les films vus et les séances. Sur une fiche, choisissez votre note puis **Enregistrer**. Vous pouvez garder vos notes locales et consulter les **Statistiques** par mois ou année.

## Télécommande et télévision

Pour piloter la lecture, créez une salle sur le PC. Sur votre téléphone Android, ouvrez **Piloter** et saisissez le code de la salle. Vous pouvez mettre le film en pause ou avancer sans charger la vidéo sur le téléphone.

Pour diffuser depuis Windows, connectez le PC et le téléviseur compatible au même réseau local. Dans le lecteur, ouvrez le menu de diffusion et sélectionnez le téléviseur. Pour revenir au PC, choisissez **Cet ordinateur**. La compatibilité dépend du format de la vidéo et du téléviseur.

## Regarder ensemble

1. Sur l’accueil ou la fiche, sélectionnez **Regarder ensemble**, avec l’icône de deux personnes.
2. Choisissez **Créer une salle** et envoyez le **code de salle** à votre ami en privé. Gardez vos codes de synchronisation et d’association pour vous.
3. Votre ami choisit **Regarder ensemble → Rejoindre avec un code**. Sélectionnez chacun une source pour le même film ou épisode.

<img loading="lazy" decoding="async" src="assets/guide/gabio-ensemble.png" alt="Menu Windows pour créer une salle ou rejoindre un ami avec son code" width="800">

### Inviter un ami

Sur **Windows 6.3.0** et dans la **préversion Android 3.3.0**, vous pouvez inviter quelqu’un sans renvoyer un code de salle à chaque séance.

1. Ouvrez **Amis** et activez les invitations si nécessaire. Dans **Ajouter** (ou **+** sur petit écran), copiez **Mon code ami** et envoyez-le en privé à votre ami.
2. Votre ami ouvre **Amis → Ajouter**, colle votre code et vous envoie une demande. Dans **Demandes → Reçues**, choisissez **Accepter**. Les demandes que vous envoyez figurent dans **Envoyées**.
3. Recherchez votre ami par son nom, même sans les accents. Ouvrez **⋯ → Ajouter aux favoris** pour le garder en tête de liste sur cet appareil.
4. Cliquez sur **Inviter**. Si vous n’avez pas de salle, confirmez **Créer et inviter**. Dans une salle existante, seul l’hôte peut inviter.

Votre ami a **15 minutes** pour ouvrir **Amis** et choisir **Rejoindre** en haut de la liste. Sur Android, gardez Gabio au premier plan pour recevoir l’invitation.

## Installer sur Mac

La [préversion 1.6.2](https://github.com/GabGaabS/gabio-release/releases/tag/apple-v1.6.2) demande macOS 13 ou plus récent. Elle comporte une signature locale et n’a pas été notarisée par Apple. Ce paquet reste à tester sur Mac.

1. Ouvrez le menu ** → À propos de ce Mac**. [Repérez la ligne Puce ou Processeur](https://support.apple.com/fr-fr/116943), puis choisissez le fichier correspondant.

   | Votre Mac affiche | Fichier à télécharger |
   | --- | --- |
   | **Puce** Apple M1, M2, M3 ou autre puce Apple | [Gabio pour puce Apple (ARM64)](https://github.com/GabGaabS/gabio-release/releases/download/apple-v1.6.2/Gabio-macOS-1.6.2-arm64.zip) |
   | **Processeur** Intel | [Gabio pour Intel (x64)](https://github.com/GabGaabS/gabio-release/releases/download/apple-v1.6.2/Gabio-macOS-1.6.2-x64.zip) |

2. Dans **Finder → Téléchargements**, ouvrez le ZIP, puis faites glisser **Gabio.app** dans **Applications**. Pour une mise à jour, quittez Gabio avant de remplacer l’application. Gardez les dossiers de données.
3. Ouvrez **Applications → Gabio**. Pour les prochaines versions, utilisez **Paramètres → Mises à jour** dans Gabio.

### Si le Mac refuse d’ouvrir Gabio

- **Développeur non identifié** ou **Apple ne peut pas vérifier l’app**. Vérifiez la provenance du ZIP. Si vous avez confiance dans ce fichier et acceptez le risque, [Apple explique comment autoriser uniquement cette app](https://support.apple.com/fr-fr/102445) dans **Réglages Système → Confidentialité et sécurité → Ouvrir quand même**.
- **App endommagée** ou **risque pour votre ordinateur**. N’ouvrez pas le fichier. Vérifiez la version de macOS et le modèle choisi. En cas d’alerte persistante, arrêtez l’installation. Ne désactivez pas les protections du Mac.

<details>
<summary>Comparer les deux alertes macOS</summary>

**Vérification impossible.** macOS n’a pas pu vérifier l’application. Vérifiez son origine et le modèle de Mac choisi avant toute décision.

<img loading="lazy" decoding="async" src="https://cdsassets.apple.com/live/7WUAS350/images/macos/sequoia/locale/fr-fr/macos-sequoia-app-not-opened-could-not-verify-free-from-malware.png" alt="Alerte macOS indiquant qu’Apple ne peut pas vérifier l’application" width="310">

**Logiciel malveillant bloqué.** Arrêtez l’installation et laissez le fichier dans la corbeille.

<img loading="lazy" decoding="async" src="https://cdsassets.apple.com/live/7WUAS350/images/macos/sequoia/locale/fr-fr/macos-sequoia-malware-blocked-and-moved-to-trash-app-not-opened-contains-malware-send-to-apple.png" alt="Alerte macOS indiquant qu’un logiciel malveillant a été bloqué" width="310">

[Captures de l’assistance Apple](https://support.apple.com/fr-fr/102445). Les fenêtres utilisent un nom d’application d’exemple.

</details>

## Installer sur iPhone ou iPad

> **Sur iOS ou iPadOS 17, attendez un correctif.** La [préversion 1.6.2, build 17](https://github.com/GabGaabS/gabio-release/releases/tag/apple-v1.6.2) peut se fermer dès le lancement. Ne l’installez pas, même pour une mise à jour. Les versions antérieures à iOS 17 ne sont pas prises en charge. Sur les systèmes plus récents, cette préversion reste expérimentale et n’a pas été validée sur appareil physique.

Le fichier IPA disponible sur GitHub n’est pas signé. [Apple exige une signature sur iPhone et iPad](https://support.apple.com/fr-fr/guide/security/sec7c917bf14/web). Pour essayer Gabio, il vous faut un ordinateur, un câble USB et votre compte Apple. AltStore Classic signe l’application pour vous avec AltServer sur l’ordinateur. Vous pouvez utiliser un compte gratuit.

1. **Sur l’ordinateur**, suivez le guide AltStore pour [Windows](https://faq.altstore.io/altstore-classic/how-to-install-altstore-windows) ou [Mac](https://faq.altstore.io/altstore-classic/how-to-install-altstore-macos). Lancez **AltServer**, branchez l’iPhone ou l’iPad déverrouillé et confirmez la connexion à votre ordinateur.
2. Dans le menu **AltServer**, choisissez **Install AltStore**, puis votre appareil. Ne communiquez jamais vos identifiants Apple à Gabio, sur GitHub ou dans une demande d’aide.
3. **Sur l’iPhone ou l’iPad**, ouvrez **Réglages → Général → VPN et gestion de l’appareil** et autorisez uniquement votre propre profil. Si vous acceptez d’activer le [mode développeur](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device), ouvrez **Réglages → Confidentialité et sécurité → Mode développeur**, redémarrez et confirmez. Ce mode réduit certaines protections de l’appareil.
4. Ouvrez ce guide dans Safari sur l’appareil. Touchez [Ajouter Gabio dans AltStore Classic](https://altstore.io/source/raw.githubusercontent.com/GabGaabS/gabio-release/main/altstore/gabio.json?app=io.gabio.apple), confirmez, puis installez **Gabio**. Si le lien ne s’ouvre pas, téléchargez [le fichier IPA pour iPhone et iPad](https://github.com/GabGaabS/gabio-release/releases/download/apple-v1.6.2/Gabio-iOS-1.6.2-unsigned.ipa) dans **Fichiers**. Dans **AltStore → My Apps**, touchez **+** et sélectionnez ce fichier.

<details>
<summary>Reconnaître « Mode développeur requis » sur iPhone ou iPad</summary>

<img loading="lazy" decoding="async" src="https://f000.backblazeb2.com/file/help-testappio/2023/01/ios-16-developer-mode-0.png" alt="Exemple anglais de l’alerte iPhone Developer Mode Required" width="240">

Cet [exemple de TestApp.io](https://help.testapp.io/faq/enable-developer-mode-ios/) affiche le nom d’une app de démonstration. Si vous voyez ce message pour votre installation personnelle, revenez à l’étape 3. Vous pouvez renoncer à l’installation si vous préférez garder ce mode désactivé. L’activer ne corrige pas le problème de démarrage de Gabio sur iOS 17.

</details>

### Téléchargements en arrière-plan

Sur iPhone et iPad, iOS peut suspendre le transfert lorsque vous quittez Gabio ou verrouillez l’écran. Avant un trajet, vérifiez que le téléchargement est terminé.

### Si l’installation ou le démarrage échoue

- **Could not find AltServer**. Gardez l’ordinateur allumé et AltServer ouvert. Rebranchez le câble USB ou vérifiez que les deux appareils utilisent le même Wi-Fi avec la synchronisation activée. [Dépannage AltStore](https://faq.altstore.io/altstore-classic/troubleshooting-guide).
- **Gabio ne s’ouvre plus après quelques jours**. Avec un compte gratuit, le [profil de signature expire après sept jours](https://developer.apple.com/help/account/basics/about-your-developer-account). Avant cette échéance, ouvrez [AltStore → My Apps → Refresh All](https://faq.altstore.io/altstore-classic/your-altstore). Pour une mise à jour, gardez le même compte et installez le nouveau fichier par-dessus Gabio. Ne supprimez pas l’app pour renouveler la signature.
- **Gabio se ferme aussitôt sur iOS ou iPadOS 17**. Le problème connu touche le démarrage de l’application. Renouveler la signature ne le résout pas.

## Dépannage

| Ce qui se passe | Que faire |
| --- | --- |
| Aucune source pour un titre | Vérifiez que l’addon est activé et configuré. Relancez la recherche depuis la fiche. |
| « Métadonnées torrent indisponibles dans le délai imparti » | Gabio n’a pas reçu à temps la liste des fichiers de cette source. Réessayez ou choisissez une autre source sans fermer l’application. |
| La vidéo charge indéfiniment | Sur Windows, choisissez **Changer de source** pendant le chargement. Le nombre de personnes connectées ne garantit pas la disponibilité du passage demandé. |
| Le son continue mais l’image se fige | Notez le minutage et le dernier geste effectué. Essayez une résolution plus basse ou une autre source. Consultez le dernier incident dans **Diagnostic et signalement**. |
| Impossible d’avancer ou de reculer sur PC | Installez la version 6.3.0 et rouvrez la vidéo. Si Gabio indique `GAB_PLAY_TIMEOUT`, le début du fichier reste indisponible. Cliquez sur **Réessayer** ou **Changer de source**. |
| Les sous-titres manquent après une coupure | Sur Android 3.0.1, laissez le menu ouvert au retour du réseau ou touchez **Réessayer**. Sur Windows 6.3.0, relancez la recherche dans le menu des sous-titres. |
| La lecture hors connexion s’interrompt | Vérifiez que le téléchargement est terminé. Avec un cache partiel, la suite peut nécessiter une connexion. |
| Mon ami ne voit pas mon invitation | Vérifiez que la demande d’ami a été acceptée. Gardez Gabio ouvert et vérifiez les invitations en haut de la liste. Après 15 minutes, l’hôte peut renvoyer l’invitation. |
| Mon ami rejoint la salle sans voir la vidéo | Vérifiez que vous avez choisi le même épisode et que chacun peut lire sa source sur son appareil. |
| Le rapport reste sans confirmation | Conservez une copie locale du diagnostic et le code affiché. Vérifiez la connexion avant de réessayer. |

## Signaler un problème

Sur **Windows 6.3.0**, ouvrez **Paramètres → Diagnostic et signalement**. Sur **Android 3.0.1**, allez dans **Profil → Diagnostic et signalement**.

- Pour garder une copie, choisissez **Voir et enregistrer le diagnostic** sur Windows ou **Enregistrer le diagnostic** sur Android. Les journaux détaillés peuvent contenir des informations personnelles. Relisez le fichier avant de le partager.
- Pour demander de l’aide, choisissez **Signaler un problème**. Décrivez le dernier geste, ce que vous avez observé et le code d’erreur. Évitez les mots de passe, les codes privés et les liens de configuration d’addons.
- Les informations supplémentaires sur l’appareil sont facultatives et désactivées par défaut. Cochez la case si vous voulez les joindre à ce rapport. Lisez l’aperçu et confirmez l’envoi. Vous pouvez fermer l’aperçu sans rien envoyer.

Les signalements sont transmis en privé. Leur suppression est programmée après 30 jours. Gardez la référence affichée à la fin de l’envoi.
