# Carnet de voyages — site public

Site statique français de présentation, d’assistance et de confidentialité de l’application iPhone **Carnet de voyages**, éditée par **Laurent**.

**État : fichiers locaux proposés pour validation. Aucune publication réalisée par cette livraison.** Aucun lien App Store n’est affiché avant confirmation de la disponibilité de l’application. Le dépôt du site est indépendant du projet Flutter ; aucun fichier du projet Flutter n’est nécessaire au fonctionnement du site.

## Fichiers

```text
.
├── index.html       Présentation
├── support.html     Contact, FAQ et signalement
├── privacy.html     Politique de confidentialité
├── style.css        Styles communs et illustration CSS
├── .nojekyll        Fichier vide : désactive le traitement Jekyll
└── README.md        Ce guide
```

HTML5 et CSS uniquement : aucune dépendance, compilation, JavaScript, police distante, image externe, cookie, traceur, statistique ou serveur applicatif. Les liens internes sont relatifs et fonctionnent sous le sous-chemin d’un site de projet GitHub Pages. Les liens vers les politiques des fournisseurs sont de simples liens, sans chargement automatique de ressources externes. Le lien de contact ouvre la messagerie de l’utilisateur.

## Contenu et décisions de confidentialité

Sources locales examinées : lot `openspec/changes/prepare-appstore-release/` du projet Flutter `amelie_dashboard` (notamment `design.md`, D1 et D3), composition du stockage, configuration iOS, adaptateurs SQLite et sélecteur de fichiers, carte OSM. Ces sources ne sont pas copiées dans ce dépôt public.

Décisions confirmées dans le chat le 13 décembre 2026 :

- Nom : Carnet de voyages ; éditeur public : Laurent.
- Contact assistance et confidentialité : `carnetvoyage.support@icloud.com`.
- Aucun service externe ajouté depuis l’audit OpenSpec.
- Courriels d’assistance et pièces jointes : suppression 12 mois après la résolution de la demande. **Laurent doit appliquer ce délai dans sa messagerie** ; ce site ne réalise pas cette suppression.

Pratiques décrites : journal SQLite local ; position ponctuelle facultative ; cartes OSM Standard ; exports JSON lisibles avec destination choisie ; restauration confirmée ; dictée du clavier système. Aucun compte, publicité, analytics, envoi automatique de diagnostics à l’éditeur, accès photothèque ou service Immich identifié dans le périmètre examiné.

L’inspection en lecture seule montre que la base utilise le dossier Documents iOS et qu’aucune exclusion explicite des sauvegardes n’a été identifiée dans les chemins examinés. Les données **peuvent** donc être incluses dans une sauvegarde système selon les réglages. Aucune sauvegarde/restauration iCloud réelle ni archive finale de distribution n’a été testée. Ne pas transformer cette observation en promesse de sauvegarde garantie ou d’absence de transfert hors appareil.

La politique distingue le contenu actif, les exports, les copies temporaires, les sauvegardes système et les traitements propres aux fournisseurs. Elle ne fixe pas de délai inventé pour les logs OSM, GitHub ou Apple. GitHub Pages journalise les IP pour la sécurité ; l’absence d’analytics ajouté au site ne signifie pas que l’hébergeur ne traite aucune donnée.

## Examiner localement

Ouvrir `index.html` dans un navigateur suffit ; les liens fonctionnent également en `file://`. Aucun serveur n’est requis pour utiliser le site.

Pour une prévisualisation HTTP facultative avec Python déjà installé :

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Depuis le dossier du site, ouvrir `http://127.0.0.1:8000/`. Arrêter le serveur avec Ctrl+C. Ce serveur est uniquement un outil local de contrôle, pas une condition d’hébergement.

Contrôles avant validation :

- Lire les trois pages et vérifier le nom, l’adresse courriel et toutes les affirmations de confidentialité.
- Vérifier les liens de navigation, le sommaire de confidentialité, les liens courriel et la FAQ (clic, Entrée/Espace).
- Tester au clavier : lien d’évitement, ordre de tabulation, focus visible et indication de la page courante.
- Examiner à 320, 390, 768, 1024 et 1440 pixels ; agrandir le texte/zoom à 200 % et vérifier l’absence de contenu masqué ou de défilement horizontal gênant.
- Vérifier avec VoiceOver sur Safari/iPhone : titres, repères, navigation et éléments `details`/`summary`. L’illustration est décorative et masquée aux lecteurs d’écran.
- Dans l’onglet Réseau, vérifier qu’aucune ressource tierce n’est demandée au chargement ; seul le HTML et `style.css` sont nécessaires.

## Publication sur GitHub Pages — après validation explicite

Ces étapes sont documentées, pas exécutées. **Ne pas créer de commit ni effectuer de push sans autorisation explicite.** Une validation des textes n’autorise pas à elle seule une publication.

1. Choisir le compte GitHub et le nom du dépôt public indépendant du projet Flutter. GitHub Free permet GitHub Pages depuis un dépôt public. Ne copier que les six fichiers du site ; aucun journal personnel, sauvegarde JSON, secret ou fichier Flutter.
2. Après validation et autorisation explicite de commit/push, placer ces fichiers à la racine de la branche choisie, par exemple `main`, et les envoyer vers le dépôt approuvé. Si le dépôt distant existe déjà, vérifier son contenu avant toute opération ; ne pas écraser son historique.
3. Dans le dépôt GitHub : **Settings → Pages → Build and deployment → Source → Deploy from a branch**.
4. Sélectionner la branche contenant les fichiers, puis le dossier **/(root)** et enregistrer. `.nojekyll` doit être présent. Aucun workflow personnalisé ni compilation n’est nécessaire.
5. Attendre la réussite du déploiement GitHub Pages dans l’onglet **Actions** et relever l’URL réellement affichée dans **Settings → Pages**. Ne pas déduire qu’un déploiement a réussi du seul fait qu’un push est terminé.
6. Activer ou vérifier **Enforce HTTPS** dans **Settings → Pages**.

Pour un site de projet, la forme habituelle sera `https://<compte>.github.io/<depot>/`. Les variables ci-dessous sont des exemples à remplacer par l’URL réelle, jamais des URLs publiques déjà vérifiées.

## Vérifier le site publié en HTTPS

Ouvrir directement chaque URL dans une fenêtre privée, sans connexion GitHub :

```text
https://<compte>.github.io/<depot>/
https://<compte>.github.io/<depot>/support.html
https://<compte>.github.io/<depot>/privacy.html
https://<compte>.github.io/<depot>/style.css
```

Vérifier que les pages sont publiques, renvoient un statut HTTP 200, s’affichent sans avertissement de certificat ni contenu mixte et conservent leurs styles. Tester une entrée directe sur `privacy.html`, tous les liens internes et la redirection de HTTP vers HTTPS. Vérifier également sur un iPhone et un réseau mobile.

Contrôle facultatif en ligne de commande, avec l’URL réelle :

```sh
curl -I 'https://<compte>.github.io/<depot>/support.html'
curl -I 'https://<compte>.github.io/<depot>/privacy.html'
```

Dans App Store Connect, utiliser les URLs publiques finales de `support.html` pour l’assistance et de `privacy.html` pour la confidentialité, après vérification. La modification d’App Store Connect et l’intégration des liens dans Flutter sont des opérations distinctes de ce site.

## Mettre à jour et maintenir

1. Modifier localement les fichiers concernés et relire le résultat. Les éléments communs (navigation, contact, pied de page) sont présents dans chaque HTML ; les maintenir cohérents.
2. Si les pratiques changent, mettre à jour la politique et sa date visible (`time datetime` inclus). Ne pas changer la date pour une simple correction CSS sans modification de fond.
3. Refaire les contrôles de contenu, liens, clavier et affichage utiles à la modification.
4. Présenter les fichiers/diff pour validation. Effectuer un commit/push uniquement après autorisation explicite. Un push sur la branche publiée déclenche la mise à jour publique : il s’agit d’une publication.
5. Vérifier le déploiement et les URLs publiques après chaque publication. Éviter de renommer `support.html` ou `privacy.html`, utilisés par l’application et Apple.

À chaque version de l’application : rapprocher la politique et la FAQ du candidat réel et des décisions OpenSpec à jour ; contrôler nouveaux SDK, permissions, requêtes réseau, sauvegardes, suppression, formats d’export, contact et hébergeur. Revoir aussi la déclaration de confidentialité App Store Connect séparément. Ne pas ajouter de compte, photos, synchronisation ou analytics dans le texte sans changement réel et validé du produit.

Organiser régulièrement la suppression des courriels et pièces jointes arrivés à échéance, sans publier de données de demandeurs dans le dépôt. Le site seul n’automatise aucune gestion de boîte mail.

## Ajouter ultérieurement l’anglais

Conserver le français à la racine pour maintenir les URLs déjà publiées. Créer ensuite `en/index.html`, `en/support.html` et `en/privacy.html`, en utilisant `lang="en"`, les mêmes noms de fichiers et `href="../style.css"`. Les liens internes anglais restent `support.html`, `privacy.html` et `index.html`.

Ajouter des liens de langue réciproques seulement lorsque toutes les traductions sont disponibles. Traduire les titres, descriptions, libellés accessibles, dates et textes de confidentialité à partir de la version française validée. Les politiques doivent décrire les mêmes pratiques. Aucun sélecteur inactif ni lien vers une traduction inexistante n’est présent aujourd’hui.

## Vérifications de cette livraison

Le 13 décembre 2026 : liens et ancres internes résolus ; un titre principal et une indication de page courante par document ; `.nojekyll` vide ; absence de script et de ressource externe dans les fichiers ; contrastes principaux compris entre 5,58:1 et 11,77:1 ; `git diff --check` sans erreur. Vérification visuelle de l’accueil à 320 et 1440 pixels via des cadres locaux de contrôle, et contrôle de la FAQ et de son lien vers la confidentialité au clavier dans le navigateur intégré.

Ces contrôles ne constituent pas une recette sur iPhone/iPad physique ni une certification complète d’accessibilité. Les vérifications VoiceOver sur appareil et HTTPS public restent à effectuer. Aucun déploiement, commit ou push n’a été réalisé. Les fichiers de contrôle temporaires ne font pas partie du site livré.

## Références officielles

Consultées le 13 décembre 2026 ; à recontrôler si les fournisseurs ou leurs règles évoluent :

- [Configurer la source GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
- [HTTPS sur GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https).
- [GitHub Pages : disponibilité et journalisation des IP](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages).
- [Confidentialité GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).
- [Confidentialité OpenStreetMap Foundation](https://osmfoundation.org/wiki/Privacy_Policy) et [conditions des tuiles](https://operations.osmfoundation.org/policies/tiles/).
- [Données incluses dans la sauvegarde iCloud](https://support.apple.com/en-us/108770).
