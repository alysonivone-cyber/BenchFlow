# 03 — Historique des commits et chronologie du développement

**Projet :** BenchFlow — Experimental Workflow Companion  
**Période documentée :** 20 octobre – 30 novembre 2026  
**Dernière mise à jour documentaire :** 30 novembre 2026  
**Document complémentaire :** `08-journal-de-bord.md`

**Objectif :** documenter l'évolution du projet BenchFlow, les différentes étapes de développement, les décisions techniques, les difficultés rencontrées ainsi que le suivi des versions Git.

---

## 1. Chronologie générale

### Du 20 au 28 octobre 2026 — Développement exploratoire et structuration du projet

Durant cette période, j'ai travaillé localement sur le développement de BenchFlow afin de construire une première version fonctionnelle de mon application et d'évaluer la faisabilité technique des fonctionnalités envisagées.

Cette phase m'a permis d'expérimenter plusieurs solutions, notamment la gestion des protocoles scientifiques, le suivi des expériences, les minuteries, les notes expérimentales, le calculateur scientifique et l'importation de protocoles PDF.

J'ai également rencontré différentes difficultés techniques, notamment concernant l'interprétation des documents PDF, la structuration du code et la persistance des données.

Ces premiers essais m'ont permis de mieux identifier les fonctionnalités réalisables dans le temps imparti, celles nécessitant des améliorations et celles pouvant être reportées à une version ultérieure.

Ce travail exploratoire a ainsi contribué à préciser le périmètre de la V1 et à réévaluer certains éléments du cahier des fonctionnalités essentielles, dont le PDF intitulé « Document des fonctionnalités PWA » était à rendre pour le **27 octobre 2026**.

Le 28 octobre 2026, j'ai procédé aux premiers commits Git locaux afin d'enregistrer le travail développé localement et de commencer un suivi structuré des versions (deux commits avaient déjà été créés sur GitHub le 25 octobre : voir la section 2).

Le nombre de fichiers présents dans les premiers commits s'explique donc par l'existence d'une première base de développement réalisée avant l'initialisation de Git.

Cette démarche m'a permis de passer d'une phase d'expérimentation à une organisation plus rigoureuse du projet, fondée sur le versionnement, les tests et la documentation des décisions techniques.

### Précision — dates des fichiers et dates des commits

La date d'un commit indique le moment où un état du projet a été **enregistré** dans Git ; elle ne prouve pas la date à laquelle le code a été écrit. De même, la date de création d'un fichier affichée par Windows peut changer quand un fichier est remplacé par une version complète. Les dates de développement local (20–28 octobre) reposent donc sur ce journal et non sur les métadonnées des fichiers.

Pour la suite, je conserve les fichiers existants, je documente les réécritures importantes et je fais des commits ciblés après vérification.

### Frise chronologique (vue d'ensemble)

Les sections ci-dessous suivent l'ordre du temps, mais certaines périodes n'ont aucun commit. Ce tableau montre d'un coup d'œil où se trouve chaque période et ce qui prouve le travail dans Git. Les numéros de section (4 bis, 4 ter, etc.) ont été gardés tels quels, car d'autres documents y renvoient.

| Date | Ce qui s'est passé | Trace Git | Section |
|---|---|---|---|
| 20 au 28/10 | Développement local exploratoire | aucune (avant Git) | 1 et 3 |
| 25/10 | Deux commits créés sur GitHub (interface web), avant les commits locaux | `8c5779f`, `f1ef1cf` | 2 |
| 28/10 | Premiers commits locaux (5) | `ef00ee4` à `40794ba` | 2 |
| 1 au 3/11 | Rédaction des specs à la main | aucun commit (fichiers non suivis) | 4 |
| 4 au 10/11 | Vérification des specs par rapport au code, planification | aucun commit | 4 |
| 11/11 | Session avec Claude : 10 commits regroupés par sujet, puis 9 commits dans l'après-midi (noms de session, DT-16, DT-17, specs, fusion avec l'historique GitHub) ; 19 au total | `2f2b3dc` à `6ed7e62` | 4 bis |
| 12 au 16/11 | Séances de nettoyage reportées | aucun commit | 4 ter |
| 17/11 | Nettoyage du code, logo, icône (11) | `f7730cf` à `2906358` | 4 ter |
| 18/11 | Timers indépendants, alertes globales, pastille grise (13) | `e98ce95` à `ac2b8e5` | 4 quater |
| 19 au 21/11 | Séances reportées, regroupées le 22 | aucun commit | 4 quinquies |
| 22/11 | Temps restant dans l'onglet, notes, import PDF (15) | `ed9ed56` à `08107a8` | 4 quinquies |
| 24/11 | Test hors ligne et icône de l'onglet (4) | `d0344ea` à `e1c55ef` | 4 sexies |
| 25/11 | Écran d'erreur, écran allumé, intégration continue, tests manuels et specs | `3a6f928` et suivants | 4 septies |

---

## 2. 28 octobre 2026 — Premiers commits Git

Après la phase de développement exploratoire, j'ai commencé à enregistrer le projet avec Git afin de conserver un historique des modifications.

Les premiers commits ont permis de sauvegarder la base fonctionnelle existante et d'améliorer progressivement l'organisation du code.

| Date | Commit | Objet | Justification |
|---|---|---|---|
| 28/10/2026 | `ef00ee4` | Premier enregistrement de BenchFlow | Conserver un état de référence du projet développé localement |
| 28/10/2026 | `b0decdf` | Restructuration du projet | Clarifier l'organisation du code et faciliter sa maintenance |
| 28/10/2026 | `4fb1ae8` | Polissage des sessions expérimentales et du timer | Clarifier ces deux modules |
| 28/10/2026 | `bb83d6a` | Polissage du calculateur scientifique et tests supplémentaires | Renforcer la fiabilité des calculs |
| 28/10/2026 | `40794ba` | Polissage du schéma de base de données et des modèles | Stabiliser la couche de données |

Ces cinq commits sont ceux présents dans `git log` pour le 28 octobre (entre 14 h 33 et 16 h 15). Les messages exacts et les fichiers concernés peuvent être consultés directement dans l'historique Git.

### Commits du 25 octobre 2026 (créés sur GitHub)

L'historique Git compte aussi deux commits antérieurs aux commits locaux. Ils ont été créés directement sur GitHub, avec l'interface web, et non depuis mon dossier local ; leur historique a été fusionné dans ma branche locale le 11 novembre (`b7e9399`, section 4 bis).

| Date | Commit | Message |
|---|---|---|
| 25/10/2026 | `8c5779f` | `Add files via upload` |
| 25/10/2026 | `f1ef1cf` | `Update GitHub link in CAHIER_DES_FONCTIONNALITES.md` |

Les commits locaux commencent donc le 28 octobre.

### Commit `ef00ee4` — Premier enregistrement du projet

**Contexte :** plusieurs fonctionnalités et fichiers avaient déjà été développés localement avant la mise en place du versionnement.

**Objectif :** créer un premier état de référence de BenchFlow.

**Justification :** disposer d'une version enregistrée permettant de suivre les modifications futures et de revenir à un état antérieur si nécessaire.

**Particularité :** ce commit contient un nombre important de fichiers, car il enregistre une base de travail préexistante. Il ne signifie pas que toutes les fonctionnalités ont été développées le jour du commit.

**Enseignement :** commencer le versionnement plus tôt aurait facilité le suivi individuel des modifications. Cette expérience m'a encouragée à adopter une méthode de commits plus régulière.

### Commit `b0decdf` — Restructuration du projet

**Contexte :** BenchFlow comprend plusieurs domaines fonctionnels, notamment les protocoles, les sessions expérimentales, les minuteries, les calculs scientifiques et la persistance locale.

**Objectif :** améliorer la lisibilité du projet en séparant les différentes responsabilités techniques.

**Choix technique :** organiser le code par fonctionnalités dans `src/features/`, avec les modèles partagés dans `src/types/` et la gestion de la base de données locale dans `src/db/`.

**Bénéfices attendus :** faciliter les corrections, les évolutions futures, la maintenance et la compréhension de l'architecture.

**Vérifications nécessaires :** contrôler les imports, exécuter la compilation TypeScript, réaliser un build de production et vérifier les fonctionnalités concernées.

---

## 3. Travaux techniques réalisés pendant la phase initiale

Les travaux suivants correspondent aux fonctionnalités développées ou aux difficultés rencontrées pendant la phase exploratoire. Ils ne sont pas associés à des commits individuels lorsque leur référence Git n'a pas été vérifiée. La colonne « État documenté » décrit la fin de la phase exploratoire (28 octobre) ; l'état actuel de chaque point se trouve dans `05` et `06`.

| Domaine | Travail entrepris | État documenté |
|---|---|---|
| Gestion des protocoles | Création et consultation de protocoles scientifiques | Base fonctionnelle développée |
| Importation PDF | Utilisation de PDF.js pour lire les documents directement dans le navigateur | Extraction en cours d'amélioration |
| Extraction structurée | Reconnaissance des titres, objectifs, matériels et étapes | Résultats améliorés sur un document de démonstration |
| Sessions expérimentales | Suivi des protocoles étape par étape | Interface développée, validation complète à poursuivre |
| Notes expérimentales | Préparation de la prise de notes pendant les expériences | Fonctionnalité intégrée au travail exploratoire |
| Minuteries | Gestion du temps pendant les étapes expérimentales | Problème de persistance constaté dans certaines sessions |
| Calculateur scientifique | Développement d'outils de calcul destinés au laboratoire | Fonctionnalités développées pendant la phase initiale |
| TypeScript | Correction d'erreurs de typage et d'intégration de PDF.js | Compilation réussie observée |
| PWA | Configuration du projet avec Vite et génération des ressources PWA | Build réussi observé, tests hors ligne à compléter |

### Difficultés techniques rencontrées

**Extraction PDF :** la structure des documents scientifiques varie considérablement. L'identification automatique des sections, des étapes et des informations expérimentales a nécessité plusieurs ajustements.

**Typage TypeScript :** certaines intégrations, notamment avec PDF.js, ont généré des erreurs nécessitant une adaptation des types et des imports.

**Persistance des minuteries :** un problème de stockage a été observé dans certaines sessions expérimentales, avec l'affichage du message « Timer storage unavailable ». **Cause identifiée et corrigée le 11 novembre** : voir DT-13.

**Organisation du code :** l'évolution du nombre de fonctionnalités a rendu nécessaire une structuration plus claire des composants et services.

Ces difficultés ont contribué à orienter les décisions techniques et à identifier les améliorations prioritaires pour la suite du développement.

---

## 4. Du 1er au 3 novembre 2026 — Création et structuration des spécifications techniques

Durant cette période, j'ai consacré une partie de mon travail à la création et à l'organisation des spécifications techniques de BenchFlow afin de compléter la documentation existante.

Le README et le cahier des fonctionnalités essentielles étant déjà rédigés, l'objectif était de produire une documentation complémentaire permettant de présenter l'architecture de l'application, les décisions techniques, les difficultés rencontrées, les tests réalisés et l'évolution du développement.

J'ai préparé plusieurs fichiers Markdown regroupés dans un dossier `specs`, distinct du dossier `docs` et du code source `src`.

### Documents créés

| Fichier | Objectif |
|---|---|
| `00-index.md` | Présenter l'organisation générale des spécifications |
| `02-architecture-technique.md` | Documenter l'architecture et les technologies utilisées |
| `03-historique-des-commits.md` | Retracer les étapes de développement et les commits Git |
| `04-decisions-techniques.md` | Expliquer les choix techniques et leurs justifications |
| `05-tests-et-validation.md` | Centraliser les vérifications et résultats observés |
| `06-limites-et-ameliorations.md` | Identifier les limites actuelles et les évolutions envisagées |
| `07-preparation-oral.md` | Préparer la présentation et les questions techniques |
| `08-journal-de-bord.md` | Conserver un suivi chronologique du travail effectué |

### Cohérence avec la chronologie du projet

Une attention particulière a été portée à la cohérence entre les spécifications techniques, le journal de bord et l'historique Git.

J'ai notamment documenté la période exploratoire du 20 au 28 octobre, l'échéance du document des fonctionnalités essentielles du 27 octobre et les premiers commits réalisés le 28 octobre.

J'ai également précisé la distinction entre les dates de développement local, les dates de création ou de remplacement des fichiers Windows et les dates des commits Git.

Cette démarche permet d'éviter de confondre la création d'un fichier actuellement présent sur le disque avec le début du développement de la fonctionnalité correspondante.

### 3 novembre 2026 — Intégration du dossier `specs` dans VS Code

Le 3 novembre, j'ai intégré les fichiers de documentation technique dans un dossier `specs` situé à la racine du projet BenchFlow.

Cette organisation permet de séparer clairement :

- Le code source de l'application dans `src/`.
- Les documents complémentaires dans `docs/`.
- Les spécifications techniques dans `specs/`.
- Le README et le cahier des fonctionnalités essentielles à la racine du projet.

Cette structuration facilite la consultation, la maintenance et la mise à jour des documents pendant les prochaines étapes du développement.

### Suivi Git des spécifications

Lors de leur intégration dans VS Code, les nouveaux fichiers du dossier `specs` apparaissaient avec l'indication `U`, correspondant au statut *untracked*.

Cela signifie qu'ils avaient été créés dans le dossier du projet, mais n'étaient pas encore enregistrés dans l'historique Git.

Leur création documentaire et leur premier commit doivent donc être distingués.

**Commit d'intégration des SPECS :** « docs: add and update project specs », enregistré le 11 novembre 2026 (hash dans le tableau de la section 4 bis).

### Bilan documentaire du 1er au 3 novembre

**Travail effectué :** création, révision et organisation des spécifications techniques de BenchFlow.

**Décisions prises :** conserver les documents pédagogiques existants, centraliser la documentation technique dans un dossier dédié et adopter une méthode de suivi chronologique.

**Résultat :** une documentation structurée permettant d'accompagner le développement et de préparer la présentation orale.

**Prochaines étapes :** maintenir les documents à jour, vérifier les informations techniques et enregistrer les modifications documentaires dans Git.

### Précision sur le travail du 1er au 10 novembre

Du 1er au 3 novembre, j'ai écrit seule, à la main, la première version de ces spécifications : trois jours consacrés à la rédaction. Je sauvegardais mes fichiers localement (Ctrl + S), sans passer par Git, ce qui explique qu'ils soient restés *untracked* jusqu'au 11 novembre. Du 4 au 10 novembre, j'ai surtout vérifié les spécifications par rapport au code et planifié l'organisation des semaines suivantes. Je n'ai pas commité pendant cette période : c'est le défaut de méthode que je reconnais dans la section 4 bis. Ces dates reposent sur mon journal de bord, pas sur les métadonnées des fichiers.

---

## 4 bis. 11 novembre 2026 — Corrections, nouvelles fonctions et enregistrement dans Git

**Constat honnête :** après les cinq commits du 28 octobre, je n'ai plus enregistré de commit pendant deux semaines, alors que je continuais à modifier le code en local (fichiers modifiés entre le 28 octobre et le 5 novembre selon leurs dates de modification). Le 11 novembre, j'ai fait une session de travail avec l'assistant IA Claude : correction du timer, notifications, badge « Open me », suppression de protocoles, chargement différé de pdf.js, migration vers Tailwind. Je n'ai pas commité au fil de l'eau : **les commits ci-dessous ont été créés après coup, regroupés par sujet**, à partir de l'état final de mon dossier. Ils portent donc tous la date du 11 novembre et **ne reflètent pas l'ordre ni l'heure exacts du travail**. Je le précise pour ne pas laisser croire à un historique minuté.

**Ce que j'en retiens :** un commit après chaque fonction terminée aurait donné un historique plus fidèle. À partir de maintenant : un commit par correction ou fonction, avec un message `type(portée): objet`, et le hash noté dans le journal.

Chaque groupe contient des fichiers entiers ; un fichier qui touche plusieurs sujets (par exemple `TimerPanel.tsx`) est dans le commit de son sujet principal. Après chaque commit, `tsc` et les tests passent (18, puis 23, 28, 28, 32, 32, 32 tests).

### Commits du 11 novembre 2026

| Hash | Commit | Contenu |
|---|---|---|
| `2f2b3dc` | `refactor(ui): migrate styles to Tailwind CSS v4 and add shared UI helpers` | Tailwind v4, `styles.css`, `ui.ts`, `Chip`, `Layout`, `App`, calculateur, `vite.config.ts`, favicon |
| `3a85b20` | `fix(timer): create the step timer in one Dexie transaction` | `timerService.ts` et test de régression (DT-13) |
| `f551ae3` | `feat(timer): alert the user when a step timer ends (NOTIF-01)` | `TimerPanel.tsx`, `timerAlerts.ts` et tests (DT-14) |
| `05f3636` | `feat(protocols): add Open me / Close badge on protocol steps` | `ProtocolDetail.tsx` |
| `b838542` | `feat(protocols): delete any protocol with its sessions, notes and timers` | Dexie v3, service, dialogue, tests (DT-12) |
| `8c5b3fb` | `feat(protocols): import a protocol from a PDF, loaded on demand` | `NewProtocol.tsx`, `pdfExtractor.ts` (DT-11) |
| `286a477` | `chore: development diagnostic and small clean-ups` | `main.tsx`, `models.ts`, `sessionService.ts` |
| `a922194` | `chore(vscode): silence Tailwind at-rule warnings and recommend the extension` | `.vscode/` |
| `56ea93d` | `docs: add and update project specs` | Dossier `specs/` |
| `880c22d` | `docs(readme): declare Claude assistance, update scope and styling` | `README.md` |

### Commits de l'après-midi du 11 novembre 2026

Après les dix commits ci-dessus, neuf commits ont suivi le même jour : les noms lisibles des sessions (DT-15), le message « introuvable » (DT-16), le titre de l'onglet du PDF (DT-17), leurs entrées dans les specs et une fusion avec l'historique GitHub de `main`. Ces commits ont été faits fonction par fonction, au fil du travail de l'après-midi. Tests après chaque fonction : 37 (noms de sessions), puis 38 (DT-16).

| Hash | Commit | Contenu |
|---|---|---|
| `62a9068` | `docs(specs): record commit hashes` | Hash des commits du 11 novembre dans les specs |
| `b7e9399` | `merge: bring the GitHub history of main into the project branch` | Fusion de l'historique GitHub de `main` dans la branche du projet |
| `42f7722` | `feat(sessions): show readable names (date, time, title) instead of the UUID prefix` | Noms lisibles des sessions (DT-15) |
| `e6e8f53` | `docs(specs): add DT-15 readable session names and journal entry` | DT-15 et journal |
| `4fdd999` | `feat(protocols): open the source PDF in a titled page instead of a UUID tab` | Ouverture du PDF source dans une page titrée (DT-17) |
| `4e96da6` | `docs(specs): add DT-17 and record the PDF tab title` | DT-17 et titre de l'onglet du PDF |
| `31e0010` | `fix(pages): show 'not found' for unknown protocol and session ids` | Message « introuvable » pour les identifiants inconnus (DT-16) |
| `f0fee14` | `docs(specs): restore the journal and add the DT-16 and DT-17 entries` | Journal restauré, entrées DT-16 et DT-17 |
| `6ed7e62` | `docs(specs): add DT-16 and DT-17 journal entries and fix the test count` | Entrées DT-16 et DT-17, nombre de tests corrigé |

Obtenir les hashes du 11 novembre : `git log --format="%h %ad %s" --date=short | Select-String "2026-11-11"`.

Détail des décisions : voir `04-decisions-techniques.md` (DT-10 à DT-14).

---

## 4 ter. 17 novembre 2026 — Nettoyage du code, logo et icône de l'application

Aucun commit n'a été fait entre le 12 et le 16 novembre : les séances de nettoyage prévues ces jours-là n'ont pas pu avoir lieu. Je les ai faites le 17 novembre, avec un commit par sujet à la date réelle (voir le journal de bord).

### Commits du 17 novembre 2026

| Commit | Message | Contenu |
|---|---|---|
| `f7730cf` | `chore(db)` | Suppression du diagnostic de base de données, utile seulement pendant le développement |
| `f773e35` | `chore` | Suppression d'un fichier inutilisé (`ProtocolPages`, qui ne faisait que ré-exporter) |
| `4db4b47` | `refactor` | Une seule fonction `twoDigits` partagée, au lieu d'une copie dans chaque fichier |
| `700bc0c` | `docs(specs)` | Journal de la séance de nettoyage |
| `59d2a1d` | `feat(home)` | Logo BenchFlow sur la page d'accueil |
| `0a1982a` | `feat(pwa)` | Emblème BenchFlow comme icône de l'application |
| `209f602` | `docs(specs)` | DT-18 (logo et slogan) et entrée du journal |
| `2d2d3ea` | `fix(pwa)` | Contournement du cache du navigateur pour l'icône de l'onglet |
| `a49213a` | `feat(layout)` | Emblème à côté du nom BenchFlow dans la barre latérale |
| `afef00c` | `docs(readme)` | Déclaration de l'aide de Claude jusqu'au 17 novembre et de l'origine du logo |
| `2906358` | `docs(readme)` | Paragraphes de la déclaration d'IA séparés |

---

## 4 quater. 18 novembre 2026 — Timers indépendants, alertes globales et pastille grise

### Commits du 18 novembre 2026

| Commit | Message | Contenu |
|---|---|---|
| `e98ce95` | `style(protocols)` | Ligne vide en trop supprimée dans `ProtocolDetail` |
| `7af23e6` | `refactor(timer)` | Logique du timer extraite dans le hook `useLabTimer` |
| `a8b0e2d` | `feat(timer)` | Timer de la calculatrice enregistré séparément des timers de session (DT-19) |
| `2fec44d` | `feat(timer)` | Étiquette lisible sur chaque timer enregistré (DT-20) |
| `ada49ec` | `feat(timer)` | Surveillance globale des alertes dans `Layout` |
| `7e1e707` | `feat(timer)` | Bandeau dans l'application à la fin d'un timer |
| `4cd042c` | `fix(timer)` | Plus de clignotement ni de seconde en trop après un rafraîchissement |
| `f1d8d4a` | `docs(specs)` | DT-19 et DT-20 |
| `d162f47` | `docs(readme)` | Déclaration de l'aide de l'IA du 18 novembre |
| `d93b052` | `docs(specs)` | Entrée du 18 novembre dans le journal de bord |
| `cf2c332` | `docs(specs)` | Résultats des tests du 18 novembre |
| `93bccc9` | `style(protocols)` | Pastille ronde grise pour ouvrir et fermer les étapes |
| `ac2b8e5` | `docs(specs)` | DT-21 (pastille grise) |

---

## 4 quinquies. 22 novembre 2026 — Temps restant dans l'onglet et confirmation des notes

### Commits du 22 novembre 2026

| Commit | Message | Contenu |
|---|---|---|
| `ed9ed56` | `feat` L-02 | Temps restant du timer dans le titre de l'onglet (DT-22) |
| `823989d` | `feat` R-03 | Message « ✓ Notes saved » sous « Save Notes » |
| `e3a8963` | `docs(specs)` | DT-22, résultats des tests et journal du 22 novembre |
| `a76b242` | `docs` | Historique des commits (sections 4 ter à 4 quinquies), retour d'expérience, préparation de l'oral et déclaration d'IA |
| `fc5e331` | `docs(specs)` | Scénario du test 1 et index des specs |
| `42f554c` | `docs(specs)` | Phrases périmées corrigées, dates et statuts des tests |
| `4319ad5` | `docs(specs)` | Test des notifications système |
| `684cd3e` | `docs(specs)` | Correction du résultat de T19 |
| `a2db064` | `fix(protocols)` | Description d'étape vide masquée, cartes d'étapes non étirées, libellé du PDF sur sa propre ligne |
| `1529fa9` | `docs` | Correctif des cartes d'étapes enregistré et historique complété |
| `610c03d` | `fix(protocols)` | Import PDF : une ligne « Duration » en tête d'étape ne fait plus perdre les instructions qui suivent |
| `b555877` | `docs` | Tests manuels du 22 novembre (375 px, clavier, titre de l'onglet du PDF) et correctif de l'import PDF |
| `ffc7422` | `feat(sessions)` | Heure de début avec secondes sur chaque session pour distinguer deux sessions de la même minute |
| `1bb64fc` | `docs` | NOTE-01, T14 et heure de début des sessions dans les specs |
| `08107a8` | `docs` | Limites de l'import PDF dans `06` |

## 4 sexies. 24 novembre 2026 — Test hors ligne et icône de l'onglet

### Commits du 24 novembre 2026

| Commit | Message | Contenu |
|---|---|---|
| `d0344ea` | `fix(pwa)` | Icône de l'onglet reconnue par le cache hors ligne malgré `?v=2` |
| `6e634a4` | `docs` | Test hors ligne (T17) et correctif de l'icône dans les specs et le README |
| `019d286` | `docs` | Commits du 24 novembre déplacés dans leur propre section |
| `e1c55ef` | `docs` | Dates et sections de commits mises à jour dans l'index des specs |

## 4 septies. 25 novembre 2026 — Écran d'erreur, écran allumé et intégration continue

### Commits du 25 novembre 2026

| Commit | Message | Contenu |
|---|---|---|
| `3a6f928` | `feat(app)` | Écran d'erreur global : composant `ErrorBoundary` et son test (R-01) |
| `8591419` | `feat(app)` | Application enveloppée dans l'écran d'erreur dans `main.tsx` (R-01) |
| `f1ba657` | `feat(sessions)` | Écran maintenu allumé pendant une session : `useWakeLock` (L-01) |
| `83c4665` | `ci` | Build et tests à chaque push sur `main` (D-02) |
| `4cd7dbd` | `docs` | Documentation de R-01, L-01 et de la CI : DT-23 à DT-25, T24 à T26, journal, README |
| `ea42732` | `docs` | Résultats de la batterie de tests manuels du 25 novembre (T05 à T07, T16, T18, T27 à T29) |
| `2f18805` | `docs` | Extensions du 25 novembre, écran allumé et décision sur Vercel dans les limites |
| `08f33a3` | `docs` | T18 marqué comme réussi dans les limites |
| `bb0229b` | `docs` | Résultats de T03, T10 et T11 et réimport des PDF |
| `4fb1e8b` | `docs` | Installation de l'application marquée comme testée dans le tableau du build |
| `993050c` | `docs` | Retrait des mentions « non testé » devenues fausses (02, 04, 05, 06) |
| `92a7a55` | `docs` | Vérifications restantes de `03` et journal du 25 novembre |
| `3ae4141` | `docs` | Correspondance cahier, code et tests dans `05` et trace dans `03` |
| `0a15330` | `docs` | Réponses courtes sur les ajouts du 25 novembre dans `07` |
| `0d8403c` | `docs` | Frise chronologique et dernière vérification restante dans `03` |
| `33c04ce` | `docs` | Revue de `05` : statuts des cas PDF, défauts trouvés et corrigés, critères de validation de la V1 |
| `f2d28f8` | `docs` | Revue de `06` : timers multiples faits, vérifications déjà réalisées, constats mineurs |
| `76840d8` | `docs` | Revue de `03` : commits manquants du 25 novembre, réponse orale corrigée, conclusion |
| `ec55c30` | `docs` | Revue de `04` : DT-26, ordre des décisions, timers multiples marqués comme faits |
| `400c8fc` | `docs` | Les neuf commits de l'après-midi du 11 novembre dans `03` |
| `164f0c0` | `docs` | Commits GitHub du 25 octobre et commits manquants du 25 novembre dans `03` |
| `5808095` | `docs` | Revue de `08` : ordre chronologique, période, mentions « à faire » périmées |
| `95cbda9` | `docs` | Revue de `02` : arborescence, modèle de données, extensions du 25 novembre |
| `41a37f2` | `docs` | Revue de `07` : réponse sur l'IA, question du 25 octobre, checklist de démonstration |
| `cc22364` | `docs(readme)` | README : statuts des fonctions, timer de la calculatrice, déclaration d'IA |
| `4e41be0` | `docs` | Revue de `00-index` : commits du 25 octobre, DT-26 |
| `349adcf` | `docs` | Fin de la revue de `03` : mention des commits non listés |
| `5ba8075` | `docs` | Fin de la revue de `08` : journal du 25 novembre |
| `fdf4dd7` | `docs` | Revue de `02` à `08` face à `vite.config.ts`, `database.ts` et `package.json` : précache, index, versions |
| `be1da31` | `docs` | Revue de `05` et `06` face à `pdfExtractor.ts` : avertissements, listes numérotées, filtre d'en-têtes, PDF français non testé, heure de DT-17 |

Les commits qui enregistrent les révisions suivantes des specs (dont celui de cette section) ne sont pas listés ici (voir `git log`) : un hash ne peut pas figurer dans le commit qui le crée.

## 4 octies. 30 novembre 2026 — Tests manuels, audit Lighthouse et dernières retouches

### Commits du 30 novembre 2026

| Commit | Message | Contenu |
|---|---|---|
| `2f9e428` | `docs(pdf)` | Commentaire au-dessus de `isNoise` (numéros de page et phrases des PDF de test) |
| `79ec66a` | `fix(minuteur)` | Champ de durée du minuteur : plus de zéro initial (`010`), une ligne dans `TimerView.tsx` |
| `20b35fd` | `test(pdf)` | Les deux PDF de test (français, avertissements) et leurs résultats attendus, dans `docs/tests-pdf/` |
| `bda62de` | `chore` | `.gitattributes` : les PDF sont traités comme des fichiers binaires |

Le tag `v1.0` est posé sur `79ec66a`, dernier commit de code : le code est gelé. Les commits suivants ne modifient que les specs et le README (voir `git log`).

Note : `20b35fd` a été fait avant que `.gitattributes` n'existe ; Git a alors traité les deux PDF comme du texte (avertissement sur les fins de ligne). Le contenu enregistré est correct, et `bda62de` évite que Git ne les réécrive lors d'un futur clone ou d'une récupération des fichiers.

---

## 5. Tests et vérifications techniques

### Build de production

Un build de production réussi a été observé pendant la phase initiale, avec compilation TypeScript, génération des fichiers Vite et production des ressources PWA. L'avertissement de taille des bundles observé alors est **résolu le 11 novembre** (voir DT-11).

Un build réussi confirme la possibilité de compiler et de générer l'application, mais ne garantit pas le fonctionnement de toutes ses fonctionnalités.

### Résultats observés le 11 novembre 2026

- 32 tests automatisés réussis (Vitest) sur l'état final.
- `tsc -b` et `vite build` réussis ; 11 entrées précachées par le service worker (nombre annoncé par le build).
- Parcours vérifiés dans Chrome par un script automatisé (démarrage d'un timer de session, suppression d'un protocole et restauration des protocoles de démonstration, import PDF hors ligne) ; ce script a été exécuté dans l'environnement de l'assistant, pas sur ma machine.

### Vérifications prévues et leur état au 25 novembre

- Tester l'extraction PDF sur plusieurs documents scientifiques : fait (PDF vitamine C le 22 novembre 2026, PDF fraises le 24, réimport des deux le 25 ; PDF scanné, faux PDF et fichier de plus de 15 Mo refusés avec un message, voir `05`, T04 à T11).
- Rejouer à la main, sur ma machine, le timer et les notifications (permission du navigateur, onglet en arrière-plan) : fait le 22 novembre 2026 (voir `05`, T14 et T19).
- Vérifier le mode hors ligne sur un build de production installé : fait le 24 novembre 2026 sur le build de production servi par `vite preview` (voir `05`, T17), sans installer l'application ; l'installation a été testée séparément le 25 novembre 2026 (voir `05`, T29).
- Tester l'indépendance des notes entre deux sessions (NOTE-01) : fait le 22 novembre 2026 (voir `05`).
- Dernier test hors ligne sur le build final : fait le 30 novembre 2026, sur le build du tag v1.0, avec réinstallation de l'application (voir `05`, T35).

Les résultats seront ajoutés uniquement après exécution effective.

---

## 6. Méthode de suivi des prochains commits

Afin d'améliorer la traçabilité du développement, chaque modification importante fera l'objet d'une documentation comprenant :

1. **Date du travail :** moment où la fonctionnalité ou la correction a été développée.
2. **Objectif :** problème à résoudre ou amélioration recherchée.
3. **Fichiers concernés :** composants, services ou documents modifiés.
4. **Choix techniques :** solutions retenues et raisons de leur sélection.
5. **Tests effectués :** commandes exécutées et résultats réellement observés.
6. **Commit Git :** identifiant, date et description du commit.
7. **État final :** fonctionnalité validée, correction partielle ou points restant à traiter.

### Commandes utiles dans PowerShell

```powershell
git status
git log --date=iso-local --pretty=format:"%h | %ad | %s"
git show --stat --oneline ef00ee4
git show --stat --oneline b0decdf
npm.cmd run build
npx.cmd vitest run
```

Ces commandes sont fournies comme références pour les prochaines vérifications. Leur présence dans la documentation ne signifie pas qu'elles ont toutes été exécutées avec succès.

---

## 7. Préparation de la présentation orale

### Pourquoi les premiers commits contiennent-ils autant de fichiers ?

Le développement de BenchFlow a commencé localement avant l'initialisation de Git. Le premier commit enregistre donc une base de travail déjà constituée, et non uniquement du code écrit le jour de son enregistrement.

### Pourquoi y a-t-il deux commits du 25 octobre, avant les premiers commits du 28 octobre ?

Ces deux commits ont été créés sur GitHub avec l'interface web (dépôt de fichiers, puis mise à jour du lien GitHub dans `CAHIER_DES_FONCTIONNALITES.md`), avant que je commence à versionner mon dossier local. Leur historique a été fusionné dans ma branche locale le 11 novembre (`b7e9399`). Mes commits locaux, eux, commencent le 28 octobre.

### Pourquoi certains fichiers affichent-ils une date de création au 28 octobre ?

Windows peut modifier la date de création d'un fichier remplacé : la date affichée ne prouve pas le début du développement. Je m'appuie sur le journal de bord et sur l'historique Git, qui est lui-même daté de l'enregistrement et non de l'écriture.

### Pourquoi y a-t-il eu deux semaines sans commit, puis beaucoup de commits le 11 novembre ?

J'ai continué à modifier le code en local sans enregistrer d'étape. Le 11 novembre, j'ai enregistré ce travail par sujets, après l'avoir testé. C'est un défaut de méthode que je reconnais ; je commite désormais après chaque fonction terminée.

### Pourquoi avoir créé les spécifications après le début du développement ?

Les premiers essais techniques m'ont permis de mieux comprendre l'architecture de BenchFlow, les difficultés rencontrées et les fonctionnalités réellement réalisables.

La création des spécifications du 1er au 3 novembre m'a ensuite permis de formaliser ces choix, de structurer la documentation et de préparer un suivi plus rigoureux pour la suite.

### Pourquoi les fichiers SPECS n'ont-ils pas immédiatement de commit Git ?

Les fichiers ont d'abord été créés, révisés et organisés localement. Leur intégration dans Git constitue une étape distincte : elle est documentée avec la date et le hash du commit (`56ea93d`, 11 novembre, section 4 bis).

---

## 7 bis. Retour d'expérience sur ma méthode de travail

**Les spécifications.** Les spécifications jusqu'au 10 novembre, je les ai écrites seule, à la main, surtout du 1er au 3 novembre ; du 4 au 10 novembre, je les ai surtout vérifiées par rapport au code et j'ai planifié l'organisation des semaines suivantes. À partir du 11 novembre, j'ai demandé à Claude de m'aider à les compléter au fil des sessions (aide déclarée dans le README). Les écrire moi-même m'a aidée à repérer où préciser davantage que le document des fonctionnalités, et à préparer l'oral.

**Le calendrier prévisionnel.** Avoir commencé à coder seule dans mon coin m'a aidée à rédiger le document des fonctionnalités, parce que je savais ce qui était réalisable. En revanche, mon calendrier supposait que je travaillerais seule : je n'avais pas anticipé que l'IA m'aiderait pendant le développement. Par exemple, les notes, le calculateur et le timer, prévus pour fin novembre, existaient déjà dès la phase exploratoire, et les notifications, prévues début décembre, ont été ajoutées le 11 novembre. Pour ces fonctions, l'écart entre le plan et la réalité est donc une avance, pas un retard.

**Les commits.** Les critères d'évaluation demandent des commits nombreux et étalés dans le temps. Cela m'a obligée à structurer mon travail et à planifier mon temps en tenant compte du fait que je code avec l'IA. Je travaille d'habitude beaucoup seule : ces exigences m'ont permis de me challenger et de voir autrement ma manière de travailler, en particulier avec l'IA. Je relis, teste et dois pouvoir expliquer tout le code soumis, comme l'indique le README.

**Ce que je ferais autrement.** Faire un commit après chaque fonction terminée dès le début du projet, et construire le calendrier prévisionnel en tenant compte de l'aide de l'IA.

**Réponse courte à l'oral.** « J'ai d'abord codé et écrit mes spécifications seule, sans commits, ce que je reconnais comme un défaut de méthode. Mon calendrier ne tenait pas compte de l'aide de l'IA : plusieurs fonctions étaient prêtes plus tôt que prévu. Les critères de commits réguliers m'ont obligée à mieux planifier mon temps et à changer ma façon de travailler avec l'IA. »

---

## 8. Conclusion

Le développement de BenchFlow a commencé par une phase exploratoire locale du 20 au 28 octobre 2026, permettant de construire une première base fonctionnelle et d'évaluer les contraintes techniques du projet.

Les premiers commits du 28 octobre ont ensuite marqué le début du suivi des versions avec Git.

Du 1er au 3 novembre, la création et l'organisation des spécifications techniques ont permis de compléter cette démarche par une documentation structurée.

Cette évolution reflète une progression dans ma méthode de travail : passer de l'expérimentation et du prototypage à un développement davantage organisé, documenté et vérifiable.

À partir du 17 novembre, les commits sont ciblés et datés du jour réel du travail (sections 4 ter à 4 septies) ; les jours sans commit sont signalés (12 au 16 et 19 au 21 novembre, séances reportées).

L'objectif pour la suite est de maintenir cette cohérence entre le code source, les tests, les décisions techniques, le journal de bord et l'historique Git.