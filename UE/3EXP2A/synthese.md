# 3EXP2A — Exploitation des systèmes II

Première analyse validée par l’utilisateur le 1er décembre 2026, avec les précisions ci-dessous. Enseignants observés pour C222 : NVS en théorie, AEL au laboratoire. Ressources communes et NVS retenues ; dossier MBA secondaire, non téléchargé.

## Ce qui est établi

- **3 ECTS**, prérequis officiel **1EXP1A**, 18 h de théorie et 18 h de laboratoire. [Fiche ECTS 2026–2027](https://ects.esi-bru.be/online/cours/ac2627_3exp2a_3exp2a.html).
- **Écrit, 100 %**, en première comme en seconde session ; théorie et structures de code des laboratoires. Aucune pondération par chapitre disponible dans les sources consultées. Même source, rubrique modalités.
- Calendrier : **lundi 4 janvier 2027, 13 h 30–15 h 30**, événement 1591 du [calendrier](https://poesi.esi-bru.be/calendar/view.php?view=month&time=1798758000). Plage affichée à revérifier avant l'épreuve.
- L'[introduction](https://poesi.esi-bru.be/mod/resource/view.php?id=1418), diapositives 18–19, annonce un écrit fondé sur la compréhension et des mises en situation. Elle décrit les réponses attendues : affichage exact, schéma des tables, contenu de fichier, justification, structure de code et explication d'un comportement.
- **Aucun ancien sujet identifié dans le périmètre consulté** : page du cours, sections de supports et dossiers NVS/MBA. Pas de fréquence historique calculable, ni de types d'exercices historiquement récurrents démontrés. Le forum n'a pas été parcouru directement lors de la collecte ; une annonce NVS a ensuite été retrouvée par Gmail.
- Les laboratoires contiennent des exemples résolus et des squelettes à compléter. Ce ne sont pas des corrigés d'examens.

## Préparation annoncée le 1er décembre

[NVS et MBA](https://poesi.esi-bru.be/mod/forum/discuss.php?d=136#p143) organisent une séance de révision mardi **8 décembre, 12 h 45–13 h 45, auditoire 004**. Un ou plusieurs documents préparatoires sont annoncés sur poESI d'ici la fin de la semaine du 1er décembre. Leur disponibilité et contenu restent à vérifier ; ils ne sont pas encore des sujets analysés. Cette annonce complète la lacune documentaire sans établir de fréquences historiques.

## Priorités proposées

Les niveaux sont des inférences pédagogiques à partir des acquis ECTS, des modalités annoncées et des exercices actuels, sans estimation de points. Toutes les fréquences d'examen sont **non calculables (0 sujet)** et toutes les pondérations par notion **inconnues**.

| Priorité | Notion / compétence à maîtriser | Preuve et exercice de référence |
|---|---|---|
| P0 | Lire du C : pointeurs, tableaux/chaînes, arguments, structures, valeurs de retour et paramètres en sortie | Introduction diapo 17 ; labo Introduction chap. 1–6. Prérequis transversal déduit |
| P0 | Reconstruire un affichage, un contenu de fichier et un état de tables à un instant donné | Introduction diapo 19 ; formats explicitement annoncés |
| P0 | Relier descripteurs/TH, TDFO, inodes et offsets ; différencier deux `open` et une duplication `dup2` | Théorie ED ; labo ED §2.1–2.2 ; exemples NVS `01_open` à `06_dup2_bis` |
| P0 | Structurer un filtre et expliquer arguments, entrée/sortie standard, redirections et erreurs d'appels système | Acquis ECTS ; labo ED §2.1 ; théorie ED rubrique errno |
| P0 | Décrire l'espace d'adressage ; distinguer projection privée et partagée, fichier et mémoire | ECTS ; labo MEM §1.1 et §2.1–2.3. `mmap` est explicitement traité au labo |
| P0 | Traduire une adresse virtuelle ; tables des pages, défaut de page, pagination Intel 32 bits | ECTS ; théorie MEM diapos 11–36, exercices diapos 47 et 51 |
| P0 | Relier clé, identifiant, attachement et persistance d'une mémoire partagée System V | Théorie IPC ; labo IPC §1.1–1.2 |
| P0 | Montrer une condition de course ; protéger une section critique ; organiser rendez-vous et alternance avec sémaphores | ECTS ; théorie IPC ; labo IPC §1.3 et §2.1–2.3 |
| P0 | Tracer `fork`, parenté, retours, COW, ordre d'exécution et attente/récupération d'un fils | ECTS ; théorie Processus ; labo Processus §1.1–1.2 et §3.1–3.2 |
| P1 | Fichiers creux, taille logique/blocs alloués, `lseek`/`ftruncate`, indirections et `stat`/`lstat` | Acquis ECTS ; théorie ED ; labo ED chap. 3–4. À travailler après les tables/offsets |
| P1 | Partitions, formatage, montage et rôle du VFS | Théorie ED ; labo ED chap. 1 ; tableau NVS du 23 septembre. Révision sur papier uniquement pour cette mission |
| P1 | Choix de victime, bits R/M, NRU, localité et working set | Théorie MEM diapos 37–52, notamment exercice diapo 48 |
| P1 | UID réel/effectif, SUID et `getrusage` | Labo Processus §2.1–2.2 ; acquis ECTS relatifs aux appels système/processus |
| P1, cours à venir | Signaux POSIX : tables, `kill`, `sigaction`, `signal`, `pause`, comportements par défaut/ignorés | ECTS et introduction diapo 11 ; Cours prévu la semaine suivante, confirmé par l’utilisateur le 1er décembre ; support dédié encore absent |
| P2 | Variantes « en roue libre » après maîtrise de l'exercice de base ; synthèse de situations combinant plusieurs chapitres | Rubriques des laboratoires ; approfondissement proposé, sans preuve de moindre pondération |
| P3 | Aides VirtualBox, scripts de branchement et logistique des locaux ; bibliographie approfondie | Ressources d'aide/bibliographie Moodle ; utiles selon le besoin matériel, peu prioritaires pour la révision immédiate |

Les fichiers et structures sont des prérequis pour comprendre les effets de `fork` sur les descripteurs ; l'espace d'adressage et les pointeurs préparent `mmap`/`shmat` ; la concurrence prépare les sémaphores. Cet ordre est une proposition de travail, pas une consigne de l'enseignant.

## Exercices et formats à privilégier

Prévoir sur papier : tracer les tables après une séquence d'appels, prédire les affichages autorisés, calculer une traduction d'adresse, identifier une course puis placer les opérations de synchronisation, compléter un squelette de code. Les références précises et productions attendues figurent dans [entrainement.md](entrainement.md).

Pour une question de code, apprendre à relier chaque appel à ses paramètres, retours, erreurs et effets sur les structures du noyau ; les noms seuls ne suffisent pas. Cette recommandation découle des acquis ECTS et des exemples de formulations de l'introduction.

## Programme, versions et points non résolus

Les supports de théorie portent l'année 2026–2027. La comparaison avec un programme ancien n'est pas possible sans corpus antérieur : **aucun changement de programme confirmé**. Les mises à jour suivantes sont des changements de supports observés, pas des changements d'examen démontrés :

- ED : notice Moodle du labo demandant `ftruncate` plutôt que `truncate` ; formulations et archive revues le 20 octobre.
- MEM : ajout/reformulation d'exercice « roue libre » ; retrait d'un exécutable pour permettre la compilation ARM, annoncé le 4 novembre.
- IPC : ordre des chapitres 2.2/2.3 revu le 7 novembre ; complément sur `shmget`/`shmat` annoncé le 18 novembre.
- Processus : numérotation et démonstration 0202 corrigées le 26 novembre. Les numéros 01-03 de l'énoncé se répètent dans le chapitre 3 : utiliser les titres et chemins d'archives pour identifier les exercices.

Errata Moodle à conserver pendant la révision : flèche de la TH dans ED diapo 24 ; affirmation sur les deux premiers champs de l'inode diapo 43 ; position de `r++` dans UP, IPC diapo 25. Les notices exactes sont conservées localement dans `notices-moodle.json`. Ne pas mémoriser les schémas sans ces corrections.

Le labo MEM §2.1 emploie « IPC_PRIVATE » dans une phrase alors que son titre et le code utilisent `MAP_PRIVATE` : incohérence à signaler et à vérifier avec la page man/enseignant, sans réécrire le support source.

Le labo Processus conserve une phrase renvoyant `fork` à 4EXP3, alors que la fiche actuelle et le chapitre Processus l'incluent explicitement dans 3EXP2. Traiter cette phrase comme une incohérence du support, pas comme une exclusion.

Les deux tableaux NVS du dossier lié ont été téléchargés et consultés visuellement : accueil/organisation, puis secteurs, unités, montage et tables des fichiers. Ils sont manuscrits, sans texte extractible ; ils ne prouvent pas la couverture des séances suivantes.

Précisions de l’utilisateur, le 1er décembre 2026 : préparer tout le programme jusqu’à la fin du cours ; signaux POSIX prévus la semaine suivante ; matériel autorisé : bic et fluide correcteur, donc préparation à un écrit sans documents ni outils. Ces précisions proviennent de l’utilisateur et ne sont pas des mentions de la fiche ECTS. Le chapitre signaux reste à compléter à partir du support lorsqu’il sera disponible ; aucune collecte future n’est programmée.

## Corpus local

31 fichiers téléchargés (supports communs, archives de labo, exemples et deux tableaux NVS), regroupés dans `collecte-locale/3EXP2A/bruts/`. Les archives ont été inventoriées sans exécution ; les démonstrations, binaires et Makefiles n'ont pas été lancés. Les PDF textuels ont été extraits ; les deux tableaux manuscrits ont été rendus en images et examinés visuellement.

Le [catalogue](../../ressources.csv) indique la provenance, les dates connues, le statut de lecture et la pertinence. Le tri est documentaire : aucune source brute supprimée. Les aides matérielles restent disponibles mais secondaires ; la bibliographie et le dossier MBA ne sont pas téléchargés.
