# BenchFlow — Préparation de la soutenance orale CREA

> Trame de préparation, à adapter à la durée exacte de l'oral et aux fonctionnalités réellement validées au moment de la présentation.

## 1. Présentation courte du projet (environ 45 secondes)

« BenchFlow est une Progressive Web App conçue pour accompagner les workflows expérimentaux. L'idée est de regrouper dans un même environnement la consultation des protocoles, l'exécution étape par étape, les notes d'expérience, les minuteries et des outils de calcul scientifique. Une contrainte importante de mon projet était de fonctionner sans backend. J'ai donc privilégié une architecture côté navigateur, avec React et TypeScript pour l'interface, IndexedDB pour les données locales et un service worker pour les ressources hors ligne. En bonus, j'ai ajouté l'importation de protocoles PDF avec étapes éditables, en conservant le document original. »

## 2. Plan suggéré pour une démonstration

1. **Problème initial :** les informations expérimentales sont dispersées entre PDF, notes et outils séparés.
2. **Objectif :** centraliser la préparation et le suivi d'une expérience.
3. **Contraintes :** PWA, fonctionnement local, absence de backend et délai de livraison.
4. **Architecture :** React, TypeScript, Vite, IndexedDB, service worker.
5. **Parcours utilisateur :** bibliothèque → détail → session → notes et timer.
6. **Import PDF :** sélection, extraction, correction humaine et conservation du fichier source.
7. **Difficultés rencontrées :** parsing PDF, erreurs TypeScript, persistance du timer.
8. **Validation :** tests, build, limites connues et perspectives.

Ne montrer en direct que les fonctionnalités dont le fonctionnement a été vérifié sur la version présentée.

## 3. Questions techniques probables et réponses

### Pourquoi une PWA ?

Pour fournir une expérience accessible depuis un navigateur, potentiellement installable et utilisable hors ligne après mise en cache, sans maintenir deux applications natives distinctes.

### Pourquoi React et TypeScript ?

React aide à organiser l'interface en composants réutilisables. TypeScript rend explicites les structures de données et aide à repérer des incohérences avant l'exécution.

### Pourquoi IndexedDB plutôt que localStorage ?

IndexedDB est adapté aux données structurées et aux volumes plus importants, y compris les Blob. Dexie simplifie son utilisation. Il faut toutefois gérer les erreurs et les migrations.

### Comment fonctionne l'application sans backend ?

Les calculs et interactions se déroulent dans le navigateur ; les données sont enregistrées localement. Le service worker gère la mise en cache des ressources. Cela ne signifie pas que les données sont synchronisées entre appareils.

### Comment fonctionne l'import PDF ?

PDF.js lit la couche texte du document. Un parseur local tente ensuite d'identifier les sections et étapes selon leur contenu et leur mise en page. L'utilisateur vérifie et corrige les informations avant enregistrement.

### Pourquoi ne pas utiliser Gemini ?

La V1 doit respecter une architecture sans backend. Une clé API insérée dans le code client serait exposée. De plus, une extraction locale permet de fonctionner sans envoyer les protocoles à un service distant. Le choix implique cependant des limites de compréhension documentaire : le programme cherche des mots-clés d'intitulés dans le PDF. L'enseignant a jugé cette explication satisfaisante lors d'un échange oral.

### Peut-on lire tous les PDF ?

Non. Les documents scannés, multicolonnes ou complexes peuvent poser problème. La V1 doit gérer ces limites explicitement et permettre la correction humaine.

### Comment éviter de perdre le temps restant quand un onglet est inactif ?

En utilisant une échéance absolue pour les timers actifs et en recalculant le temps restant à partir de l'heure actuelle, plutôt que de compter uniquement les ticks d'un intervalle.

### Pourquoi a-t-on utilisé Tailwind alors que votre CSS fonctionnait ?

« La spécification V1 annonçait Tailwind. J'ai d'abord écrit du CSS à la main pour avancer, puis migré en vérifiant par des captures avant/après que l'apparence ne changeait pas. Les couleurs sont des jetons nommés par rôle dans `@theme`, et les classes répétées sont dans `ui.ts`. »

### Comment supprimez-vous un protocole sans laisser de données orphelines ?

« Une seule transaction Dexie supprime les notes, les timers, les sessions puis le protocole : tout ou rien. Les protocoles de démonstration sont dans le code, donc je les masque avec la table `deletedProtocols` et je peux les restaurer. »

### Avez-vous utilisé l'IA ?

« Oui, c'est déclaré dans le README : ChatGPT pour la base du projet, Claude pour la correction du timer, les notifications, la suppression de protocoles, la migration Tailwind, le chargement différé de pdf.js et l'aide à la documentation, puis, du 11 au 25 novembre, les noms de session, les timers indépendants et les alertes globales, le titre de l'onglet, l'écran d'erreur, l'écran allumé et l'intégration continue. Le logo vient de ChatGPT ; Claude n'a fait que préparer les fichiers. Je relis, teste et sais expliquer chaque fichier. »

### Pourquoi le premier commit contient-il autant de fichiers ?

Le développement avait commencé localement avant l'initialisation de Git. Le premier commit a enregistré une base déjà existante. Par la suite, le suivi des versions est devenu plus régulier. Il faut pouvoir le montrer dans l'historique réel.

### Pourquoi y a-t-il deux commits du 25 octobre, avant les premiers commits du 28 octobre ?

« Ces deux commits ont été créés sur GitHub avec l'interface web (dépôt de fichiers, puis mise à jour du lien du cahier des fonctionnalités), avant que je commence à versionner mon dossier local. Leur historique a été fusionné dans ma branche le 11 novembre. Mes commits locaux commencent le 28 octobre. »

### Pourquoi deux semaines sans commit, puis une série de commits le 11 novembre ?

« J'ai continué à modifier le code en local sans enregistrer d'étapes, c'est un défaut de méthode. Le 11 novembre j'ai enregistré ce travail par sujets, après l'avoir testé, et je le dis dans `03`. Depuis, je commite par fonction terminée (les séances de nettoyage prévues du 12 au 16 novembre ont été reportées au 17 novembre, voir le journal). »

**À ne pas affirmer :** qu'un commit du 28 octobre prouve, à lui seul, qu'un fichier existait déjà le 20 octobre. Pour étayer cette période, s'appuyer sur le journal de bord et, si disponibles, les historiques locaux ou sauvegardes.

### Que retirez-vous de votre méthode de travail ?

« J'ai d'abord codé et écrit mes spécifications seule, sans commits : je le reconnais comme un défaut de méthode. Mon calendrier ne tenait pas compte de l'aide de l'IA, donc plusieurs fonctions étaient prêtes plus tôt que prévu (les notes, le calculateur et le timer, prévus fin novembre, existaient dès la phase exploratoire). Les critères de commits réguliers m'ont obligée à mieux planifier mon temps et à changer ma façon de travailler avec l'IA. Je relis, teste et sais expliquer tout le code soumis, comme le déclare le README. Aujourd'hui, je ferais un commit après chaque fonction dès le début et je construirais le calendrier en tenant compte de l'IA. Le détail est dans `specs/03`, section 7 bis. »

### Comment savez-vous que l'application fonctionne ?

En distinguant compilation, tests unitaires et essais fonctionnels. Un build réussi prouve que le projet compile ; il ne suffit pas à démontrer que toutes les interactions sont correctes. Les scénarios d'utilisation doivent être testés séparément.

### Que feriez-vous avec plus de temps ?

Améliorer la robustesse de l'extraction PDF, ajouter des tests sur plusieurs formats, proposer une sauvegarde/export local, optimiser les performances et, comme l'indique `06`, envisager l'OCR local et la prise en charge de PDF plus complexes.

## 4. Questions difficiles : réponses crédibles

**« Votre parseur a déjà donné des résultats incorrects : pourquoi ? »**

« Les PDF ne fournissent pas toujours une structure logique exploitable. Les retours à la ligne, les colonnes et les numérotations peuvent perturber l'analyse. J'ai donc travaillé sur la détection des sections et sur un parcours de validation humaine. Je ne prétends pas que le système comprend tous les documents. »

**« Votre timer a affiché une erreur de stockage : est-ce corrigé ? »**

« Oui, corrigé le 11 novembre. En développement, React.StrictMode exécute les effets deux fois ; ma fonction `ensureTimer` lisait puis ajoutait le timer en deux étapes, donc deux appels simultanés essayaient d'ajouter la même clé et Dexie levait une erreur. Je fais maintenant la lecture et la création dans une seule transaction. J'ai écrit un test qui lance deux appels en même temps ; il échouait avant la correction. »

**« Pourquoi ne pas tout mettre dans un seul composant ? »**

« La séparation des composants, services et types facilite la lecture, la maintenance, les tests et les évolutions. »

**« Quel a été votre principal apprentissage ? »**

« Le développement ne consiste pas uniquement à écrire du code. Il faut structurer le projet, vérifier les hypothèses, corriger les erreurs, tester et documenter les décisions. »

## 5. Préparation de la démonstration

- [x] Version stable : code gelé le 30 novembre 2026, tag `v1.0` sur le commit `79ec66a`.
- [ ] Lancer le build et les tests avant la présentation.
- [ ] Lancer la démonstration en local : `npm run build` puis `npm run preview -- --port 4173 --strictPort` (l'examen se fait en localhost, sans publication en ligne).
- [x] Après le gel du code, réinstaller l'application depuis le build final et refaire un test hors ligne rapide : fait le 30 novembre 2026 (voir `05`, T35).
- [ ] Prévoir un protocole de démonstration non sensible.
- [ ] Vérifier l'ouverture du PDF source et la lisibilité des étapes.
- [ ] Tester le timer et les notifications dans une session réelle (permission du navigateur).
- [ ] Préparer une capture d'écran de secours pour chaque étape importante.
- [ ] Prévoir une explication claire du mode hors ligne.
  - Appui : test strict du 24 novembre 2026 (serveur arrêté, onglet fermé, application rechargée depuis le cache) ; défaut d'icône hors ligne trouvé et corrigé (`ignoreURLParametersMatching`, commit `d0344ea`).
- [ ] Garder le README, le cahier des fonctionnalités et les specs accessibles.
- [ ] Préparer une réponse transparente sur les limites.

## 6. Conclusion possible

« BenchFlow m'a permis de travailler à la fois sur la conception d'une interface, la structuration d'une application TypeScript, la persistance locale et la résolution de problèmes concrets. Le projet illustre aussi l'importance de définir un périmètre réaliste, de tester régulièrement et de conserver un historique compréhensible des décisions. »

## Expliquer la phase exploratoire et le rendu du 27 octobre

**Question possible :** « Pourquoi avoir réalisé autant de commits le 28 octobre alors que le projet avait déjà avancé ? »

**Réponse proposée :** « Du 20 au 28 octobre, j'ai développé et expérimenté plusieurs fonctionnalités localement. Ces essais m'ont aidée à évaluer leur faisabilité et à préciser le périmètre de la V1, notamment pour le document des fonctionnalités PWA à rendre le 27 octobre. Le 28 octobre, j'ai commencé à enregistrer le code existant dans Git, puis à structurer son suivi. C'est pourquoi les premiers commits contiennent déjà plusieurs fichiers. »

**Question possible :** « Les commits prouvent-ils que tout a été codé entre le 20 et le 28 octobre ? »

**Réponse proposée :** « Non. Git date les versions enregistrées, pas nécessairement la première rédaction des fichiers avant leur suivi. Mon journal de bord présente la période de développement ; les commits servent ensuite de preuves des versions enregistrées. »

## Réponses courtes sur les ajouts du 25 novembre

**Pourquoi l'application n'est-elle pas publiée en ligne ?** « L'examen du 10 décembre se fait en localhost : une publication ne changerait rien à la démonstration. Je l'ai classée hors V1 dans `06`. L'application est déjà installable et fonctionne hors ligne depuis le build local. »

**À quoi sert l'écran d'erreur (R-01) ?** « C'est une extension de TECH-01 : si l'interface plante pendant l'affichage, un écran de récupération remplace la page blanche et rappelle que les protocoles, sessions et notes restent sur l'appareil. React impose un composant de classe pour cela (`getDerivedStateFromError`). Sa limite, écrite dans `06` : il ne rattrape pas les erreurs des gestionnaires d'événements ni des opérations asynchrones, donc pas un échec d'écriture Dexie. »

**Comment fonctionne l'écran allumé (L-01) ?** « C'est une extension de TIME-01 et de WORK-01 : l'API Screen Wake Lock garde l'écran allumé pendant une session, le verrou est relâché quand on quitte la page et repris quand on revient sur l'onglet. Je l'ai vérifié dans Edge avec un journal de console ; le 1er décembre, j'ai aussi constaté sur mon téléphone que l'écran reste allumé pendant toute une session. Si le navigateur ne le gère pas, il ne se passe rien et l'application continue de fonctionner. Limite : il reste actif même sans timer. »

**Ton extracteur de PDF a-t-il des tests automatiques ?** « Non. C'est une limite que je connais : l'extracteur a été vérifié à la main sur de vrais PDF et sur deux PDF de test avec leurs résultats attendus (dossier `docs/tests-pdf/`), mais aucun test automatique ne le couvre. Les 55 tests portent sur les minuteurs, la calculatrice, les noms de session, la suppression des protocoles et les alertes. La suite logique serait de tester `parse` avec des lignes de texte ; je ne l'ai pas fait dans la V1. »

**À quoi sert l'intégration continue ?** « Un workflow GitHub Actions construit l'application et lance les tests automatiques (55 aujourd'hui) à chaque push sur `main`, sous Linux avec Node 22. La première exécution a réussi en 30 secondes : cela montre que le projet se construit sur une machine propre. »

**L'application est-elle installable (TECH-02) ?** « Le 25 novembre, sur le build de production, Edge a proposé l'installation et l'application s'est ouverte dans sa propre fenêtre, avec ses données. Le 30 novembre, j'ai aussi essayé sur mon téléphone (Chrome) : ouverture, installation et mode hors ligne ont fonctionné, mais je n'ai pas noté le modèle ni les détails ; je ne l'ai pas testée dans Safari ni dans Firefox. »

**Que se passe-t-il si le stockage échoue (TECH-01) ?** « J'ai testé l'effacement complet du stockage : l'application redémarre proprement avec les protocoles de démonstration. Je n'ai pas provoqué un échec d'écriture isolé, comme un quota plein : c'est une limite que je documente dans `06`. »
