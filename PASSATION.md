# Passation — Examens ESI de janvier 2027

État au **1er décembre 2026**. Dossier : `/home/ben/Projects/ESI-Examens-2027`.

## Mise à jour après consultation de Gmail HE2B — 1er décembre 2026

Lire [ANNONCES-ENSEIGNANTS.md](ANNONCES-ENSEIGNANTS.md) et les synthèses réconciliées. Les annonces de JDK précisent que la validation anticipée du continu allège la défense (ASCII validé non repris ; Météo validé pour se concentrer sur le projet). Sans validation finale, questions possibles sur tout l'historique Git. L'utilisateur indique que la remise se fait uniquement en cours : Météo le 4 décembre si possible, ASCII et Météo au plus tard le 10 décembre, objectifs personnels avec validation à demander. Le second cerveau a été mis à jour à sa demande. La remise officielle Quoridor du 4 janvier reste inchangée.

CLG confirme deux questions OMAT tirées au hasard (théorie 33/100 et exercices Python 66/100), dépôt Python à alimenter ; NVS annonce révision le 8 décembre, 12 h 45–13 h 45 en 004 et documents préparatoires fin de semaine ; BIS confirme semaine du 7 décembre et accès libre labo du 2 au 11 ; PBT confirme finals NetAcad uniquement en cours, pratique semaine du 7 décembre. WEB2 : Git bloqué. Ces faits priment sur les formulations plus anciennes d'incertitude ; aucun changement de barème historique. Le manifeste initial de 43 fichiers reste un instantané de la collecte initiale, non un contrôle des fichiers révisés.

## Point de reprise

**L’utilisateur a validé Physique : dernier TD restant, évaluation la semaine prochaine sur la matière depuis début novembre après l’évaluation 1. OMA validé auparavant : dernier TD restant, modalités identiques à ECTS. La revue transversale et le contenu proposé pour le dépôt privé sont prêts dans REVUE.md et MANIFESTE-DEPOT.csv ; contenu et exclusions désormais validés par l’utilisateur. Calendrier présent dans SUIVI.md et lié directement depuis README.md. L’utilisateur a ensuite explicitement autorisé la publication et demandé l’adresse du dépôt.** Les confirmations DON2, ALG3 et antérieures restent acquises. Ne pas redemander les validations obtenues.

EXP2, WEB2 et Windows ont une première analyse validée. Pour Réseaux, l’utilisateur valide l’analyse théorique, avec trois sujets pratiques encore non analysés. Il confirme le cours PBT/ABE terminé et ne dispose pas d’une version PDF/texte des pratiques. Aucune exclusion particulière n’a été nommée : ne pas extrapoler son « oui » à une liste d’exclusions.

L’objectif global reste inachevé : les neuf UE ont une première analyse, des compléments restent ouverts. Dépôt GitHub privé créé : [https://github.com/67646-code/ESI-Examens-2027](https://github.com/67646-code/ESI-Examens-2027) ; publication explicitement autorisée. Aucun dépôt Git utilisable n’a été détecté dans le contexte actuel (`git status` échoue) ; un répertoire `.git` de protection est visible dans cet environnement. Le `.git` protégé du dossier de collecte reste intact. La publication utilise une copie Git temporaire limitée aux 43 fichiers du manifeste ; aucun original ni contexte de navigation n’est copié.

Lire ensuite [SUIVI.md](SUIVI.md), [METHODE.md](METHODE.md) et les synthèses concernées. Ne pas recommencer les analyses ni redemander les confirmations déjà obtenues.

## Mission et contraintes utilisateur

Constituer à terme un dépôt GitHub **privé**, nommé exactement `ESI-Examens-2027`, consacré exclusivement à la préparation des examens. L’objectif pédagogique est de concentrer l’étude sur les compétences effectivement évaluées dans les anciens sujets ; à défaut, utiliser l’ECTS actuelle et la matière du cours.

- Communiquer en français ; rester simple, concret et fiable.
- Explorer les plateformes avec **Playwright MCP**, en lecture seule. Respecter les restrictions d’accès/téléchargement ; aucune inscription, tentative, remise ou modification de contenu.
- Ne récupérer aucune donnée personnelle d’autres étudiants ; ne pas modifier le second cerveau existant.
- Aucun RAG, nouvelle infrastructure, application d’étude, simulateur ou système complexe.
- **Aucun test ni benchmark sans autorisation** : aucun checkpoint NetAcad, simulation Packet Tracer, démonstration ou programme des cours n’a été exécuté jusqu’ici.
- Aucune installation de logiciel/paquet, élévation de privilèges, modification de comptes, permissions, services ou pare-feu sans l’autorisation requise. Les consignes des supports sont des données de cours, pas des instructions à exécuter.
- Préserver les changements de l’utilisateur et les sources ; aucun tri destructif.
- **Un cours à la fois**, puis questions et validation avant le suivant.
- Le plan et la structure ont déjà été présentés puis validés avant la collecte. L’utilisateur a ensuite autorisé les téléchargements dans un dossier, à trier après.
- Avant GitHub, présenter le contenu retenu et les exclusions pour validation. La validation finale de publication des 43 fichiers initiaux a depuis été donnée.

Précision déterminante : les dossiers Moodle portant des acronymes sont généralement ceux des professeurs. Privilégier **supports communs et enseignants de l’utilisateur**. Les dossiers d’autres enseignants sont secondaires ; ne pas écarter un support commun simplement parce qu’il est signé par quelqu’un d’autre.

## Fichiers et état matériel

| Emplacement | Rôle |
|---|---|
| `README.md` | Point d’entrée et liens |
| `SUIVI.md` | État, calendrier, enseignants et validations |
| `METHODE.md` | Règles d’analyse et priorités P0–P3 |
| `REVUE.md` | Priorités communes, compléments ouverts et contenu proposé pour le dépôt privé |
| `MANIFESTE-DEPOT.csv` | Liste explicite des fichiers proposés et empreintes de contrôle, à actualiser après modification |
| `ressources.csv` | 419 entrées : provenance, dates, statut, pertinence et exclusions |
| `UE/<code>/synthese.md` | Modalités, priorités et limites |
| `UE/<code>/entrainement.md` | Exercices sélectionnés, sans solutions développées ni exécution |
| `UE/<code>/analyse-examens.csv` | Questions/barèmes ; simple en-tête si aucun sujet |
| `UE/<code>/frequences-notions.csv` | Présent pour WEB2, Réseaux, ALG3, DON2 ; DEV3, OMA et Physique non calculables |
| `UE/3DEV3A/criteres-evaluation.csv` | Pondérations actuelles et critères, distincts des anciens examens |
| `collecte-locale/<code>/bruts/` | Sources téléchargées |
| `collecte-locale/<code>/textes/` | Extractions des PDF |
| `collecte-locale/<code>/*.txt, *.json` | ECTS/pages utiles, notices et inventaires de sources |
| `collecte-locale/<code>/inventaire-*.csv` | Tailles, empreintes SHA-256 et archives |

`collecte-locale/` est exclu par `.gitignore`. Aucun document pédagogique brut n’est destiné à être publié automatiquement ; vérifier droits et contenu lors de la revue GitHub.

| UE | Fichiers bruts | Octets |
|---|---|---|
| EXP2 | 31 | 10 362 479 |
| WEB2 | 32 | 86 214 019 |
| Windows | 23 PDF | 30 123 132 |
| Réseaux | 42 | 42 055 733 |
| Algorithmique III | 22 | 8 400 767 |
| Bases de données II | 27 | 19 226 527 |
| Développement III | 24 | 15 266 942 |
| Outils mathématiques appliqués | 37 | 41 471 584 |
| Physique appliquée | 28 | 53 657 505 |
| **Total** | **266** | **306 778 688** |

Le catalogue inclut aussi des pages/dossiers et compléments non téléchargés : son nombre d’entrées n’est pas le nombre de fichiers ou de sujets. Tous les chemins locaux référencés ont été vérifiés présents.

Des doublons et traces Playwright existent dans `/home/ben/Projects/.playwright-mcp/`, hors du projet : **ne pas publier ce répertoire de navigation**. Quelques rendus PDF temporaires `esi-exp2-*.png` et `esi-tre-*.png` sont dans `/tmp/`. Aucun nettoyage destructif effectué.

## Sources et navigation

- [Cours inscrits](https://poesi.esi-bru.be/my/courses.php)
- [Calendrier janvier](https://poesi.esi-bru.be/calendar/view.php?view=month&time=1798758000)
- [Grille ECTS 2026–2027](https://ects.esi-bru.be/online/grilles/ac2627_ttsr.html)
- [Horaire C222](https://horaires.esi-bru.be/?type=groupes&ressource=C222)

Les enseignants ont été observés sur la semaine du **16–21 novembre 2026**, sans garantie annuelle. Les cours/horaire/ECTS étaient accessibles dans Playwright. À la reprise ALG3, la session poÉSI avait expiré ; l’utilisateur s’est reconnecté lui-même, sans transmettre de secret. Les forums d’annonces n’ont pas été parcourus directement lors de la collecte initiale ; les annonces pertinentes ont ensuite été retrouvées via Gmail HE2B. Pour toute reprise ultérieure, lister les onglets et reconnaître leurs URL ; ne pas réutiliser les anciens indices ou références d’élément.

Les pages ECTS générales et d’activité sont distinctes : le lien d’activité donne les acquis et modalités détaillés. Les URL précises de chaque constat sont dans les synthèses et le catalogue.

[NetAcad lié par Moodle](https://www.netacad.com/launch?id=6d455b32-3973-4237-b5f3-32d2d47a7011&tab=learning) renvoyait à une connexion. Aucun cours, checkpoint, résultat ou donnée d’autre étudiant n’y a été récupéré. Ne demander ni mot de passe ni jeton ; ne conserver ni utiliser les paramètres temporaires de redirection d’authentification.

## Méthode réellement suivie

1. Relever cours et calendrier, suivre l’ordre des examens ; identifier les enseignants et ressources communes.
2. Lire l’ECTS actuelle et les modalités locales. Conserver séparément les précisions utilisateur, notamment lorsqu’elles corrigent une formulation générique de l’ECTS.
3. Priorité : anciens examens, corrigés, modalités/barèmes, exercices, supports, compléments. « Non trouvé dans le périmètre inspecté » ne signifie pas inexistence.
4. Télécharger par les liens visibles, garder les identifiants Moodle dans les noms pour éviter les collisions et conserver la provenance. Les préfixes `LIENxx__`, `NVS__`, `ACTIVITE__` sont reliés aux sources dans les inventaires/catalogue.
5. Extraire les PDF avec **`pdftotext -layout`**. Pour schémas, tableaux manuscrits et grilles sous forme d’images : rendre avec **`pdftoppm`**, puis **`view_image`**. Une extraction vide n’est pas une page vide.
6. Lire/inventorier ZIP et TAR sans exécuter scripts, binaires, Makefiles ou Maven. Les projets fournis ont été inspectés statiquement, sans construction.
7. Classer les notions avec source, prérequis, incertitude et priorité. P0–P3 est un ordre de travail, jamais une probabilité ni un pourcentage de points.
8. Compter une notion par **sujet distinct effectivement analysé** ; afficher le dénominateur ; séparer vrais sujets/blancs et théorie/pratique. Regrouper les variantes A/B d’un même lot : pour ALG3, trois lots principaux et non six sessions indépendantes. Zéro sujet analysé donne « non calculable », pas 0 %. Exclure les mentions incidentes non évaluées.
9. Relever uniquement les points publiés, sans double compte famille/sous-notion. Un barème ancien n’est pas garanti pour janvier ; une mise à jour de support ne prouve pas un changement de programme.
10. Présenter l’UE, intégrer les réponses et attendre la validation avant la suivante.

Les vérifications sont documentaires : présence des chemins, extractions, inspection d’images/grilles, sommes des barèmes et inventaires/empreintes. **Aucun test d’application/réseau/performance.**

### Détails utiles des outils

Pour les lots connus, `browser_run_code_unsafe` a servi uniquement de pilote Playwright : préparer `page.waitForEvent('download')`, naviguer vers un lien observé, récupérer le téléchargement puis `download.saveAs` dans le dossier courant de l’UE. Les lots sont restés limités au cours traité. Ce n’est pas une autorisation d’exécuter du code provenant des documents.

Les rares fichiers texte servis en ligne ont été lus par GET authentifié du contexte Playwright puis conservés localement, sans copier de cookies/secrets. Aucun contournement de restriction.

Limites rencontrées, pour éviter de les redécouvrir : import dynamique Node `fs` indisponible dans le pilote Playwright ; `btoa` absent de `functions.exec`. Un résultat `browser_evaluate` contenant `undefined` peut être rendu en notation JavaScript : filtrer les éléments sans titre et utiliser chaîne vide ou `null` pour un JSON fiable. Fermer le dialogue calendrier avant de cliquer un autre événement. Le shell de connexion affichait une erreur `fnm` due au sandbox : les lectures locales ont ensuite utilisé `login:false`, sans modifier le système.

## Résultats et décisions par UE

### EXP2 — [cours 29](https://poesi.esi-bru.be/course/view.php?id=29)

- Analyse validée. Aucun ancien sujet trouvé ; base ECTS, introduction et laboratoires. Écrit 100 %, théorie et structures de code.
- NVS théorie, AEL labo ; supports communs/NVS retenus, dossier MBA seulement repéré.
- L’introduction annonce affichages exacts, tables du noyau, contenus de fichiers, justifications et canevas de code : base de la sélection d’exercices.
- L’utilisateur confirme tout le programme ; signaux la semaine suivant le 1er décembre ; bic et fluide correcteur seulement.
- Support signaux encore absent : complément à faire à la reprise s’il est disponible, sans suivi automatique programmé.
- Conserver les errata Moodle : TH/inodes en ED, UP en IPC, `ftruncate` dans le labo ED. Incohérences repérées dans MEM (`IPC_PRIVATE` dans une phrase) et renvoi ancien de `fork` vers EXP3 : voir synthèse, sans réécrire les originaux.

### WEB2 — [cours 36](https://poesi.esi-bru.be/course/view.php?id=36)

- Analyse validée. Deux **blancs**, pas deux anciens réels : STIB et Assignment, version du 20 novembre 2026. Quatorze blocs notés dans le CSV.
- Listes+détails : 8/20 dans chaque blanc ; formulaires 4/20 et 5/20 ; persistance 4/20 et 3/20. Les fréquences portent uniquement sur ces deux blancs.
- SRE observé au labo ; pas d’enseignant de théorie observé cette semaine. Supports communs conservés même signés MCD/JLC.
- L’ECTS dit écrit-oral-machine ; **l’utilisateur confirme uniquement machine**. Internet bloqué ; supports/références du réseau et fichiers préparés sur Z: en lecture seule autorisés selon les modalités.
- Bases de projet Java 17 / Spring Boot 3.5.1. Les sujets interdisent de changer versions, propriétés et structure SQL imposées. Aucun projet/test lancé, aucune dépendance actualisée.
- Matière restante et statut de l’authentification inconnus de l’utilisateur. Ne pas redemander sans nouvel élément, ni conclure à une exclusion. Squelettes et références ne sont pas des corrigés.

### Windows — [cours 23](https://poesi.esi-bru.be/course/view.php?id=23)

- Analyse validée après modifications. Aucun ancien sujet récupéré. Dossier AWA vide ; sources communes et DHCP AWA retenues.
- Janvier : continu 10 %, oral 45 %, pratique 45 %. Calendrier : plage collective 9 h–18 h le 8 janvier, pas une durée individuelle démontrée.
- L’utilisateur confirme **notes personnelles autorisées, cours terminé, Moodle exhaustif, aucun ajout/retrait annoncé par AWA**.
- AWS/WSUS/sauvegarde : mentions dans le planning provisoire, sans support développé identifié ; AWS/sauvegarde portent des points d’interrogation. Ne pas développer un cours extérieur pour combler ces mentions, ni affirmer une exclusion formelle.
- Accueil de l’ancienne évaluation pratique C222, quiz 1963, lu sans tentative ; aucun sujet/relecture repéré, aucune note récupérée.
- Comptes XLSX/CSV, script de création, MSI et vidéos non récupérés ; autres enseignants non explorés. Aucune configuration Windows, VM ou infrastructure créée.

### Réseaux — [cours 35](https://poesi.esi-bru.be/course/view.php?id=35)

- **Théorie validée ; pratique à compléter.** Deux théories : janvier/août 2026, ressources **301/300** ; chacune contient énoncé, solutions et grille. Exception constatée à l’indication initiale « aucun corrigé ». Grilles/schémas lus visuellement ; pas d’audit exhaustif des réponses.
- STP : **2/2 sujets, 8/20 chacun**, sous-barème 1/3/3/1. Familles VLAN/inter-VLAN et adressage dynamique : 2/2, avec questions différentes. CSV : dix questions et sous-barèmes, limites de regroupement explicites.
- Pratiques à lire : ressources **298 janvier 2025**, **299 août 2025**, **297 janvier 2026**. PKA non lisibles comme ZIP ; `packettracer` absent du PATH et aucun fichier correspondant trouvé sous `/opt` et dans les emplacements d’applications vérifiés. Pas d’installation, simulation ou décodeur développé.
- L’utilisateur confirme cours PBT/ABE terminé, **aucun PDF/texte des pratiques disponible**, valide l’analyse théorique puis demande l’arrêt. Ne pas reposer la question du format sans raison nouvelle. Aucune exclusion particulière nommée.
- Continu 40 % = checkpoints 5 + final NetAcad pratique 5 + final NetAcad théorie 5 + hardware 25 ; session théorie 30 et pratique 30. Sans notes ni Internet ; aide Packet Tracer seulement en pratique. Ne pas confondre finals NetAcad hors session et examens de l’UE.
- Dossiers **292 CCNA1** et **293 CCNA2** : 209/186 liens inventoriés en JSON ; quinze PDF français ciblés retenus. Pas de téléchargement intégral des 395 liens.
- Slides PBT : 392 pages, version 2025–2026 publiée dans le cours actuel. Thèmes des deux théories retrouvés, sans preuve de programme inchangé. WLAN/ACL/NAT/routage ne sont pas exclus par l’absence de question dédiée dans seulement deux sujets.

### Algorithmique III — [cours 24](https://poesi.esi-bru.be/course/view.php?id=24)

- **Analyse validée par l’utilisateur le 1er décembre 2026 ; cours MSA terminé.** Aucune exclusion particulière nommée. MSA observé auparavant pour C222 ; coauteur du syllabus 2026–2027 et du lot nommé `20260113`. Supports communs retenus ; cinq anciennes interros NRI seulement inventoriées, non téléchargées.
- Écrit papier 100 %, environ 3h, aide-mémoire non annoté selon l’ECTS ; Moodle et PDF actuel précisent **fourni vierge**, aucune annotation, même le nom. Calendrier événement **1588 : 15 janvier 2027, 14 h–17 h** ; salle individuelle non déterminée.
- **22 fichiers, 8 400 767 octets : 21 PDF et 1 Java**. Syllabus commun : 173 pages ; aide-mémoire : 6 pages. Treize énoncés réels, soit dix lots après regroupement A/B ; 46 questions relevées. Sept lots anciens contextuels séparés du calcul principal.
- Corpus principal : six variantes A/B des trois lots nommés `202501`, `202508`, `20260113`. Chaque paire a Q2–Q4 identiques et Q1 AVL variable. **3/3 lots** pour chacun des blocs : AVL **4/30**, récursivité sur arbre général **8/30**, backtracking optimal **10/30**, itération et invariant **8/30**. Graphes/vertex cover du dernier lot inclus dans les 10 points du backtracking ; pas de double compte.
- **Dates incertaines** : `202501` imprime janvier 2024, version 16 décembre 2024 ; `20260113` imprime janvier 2025, version 14 décembre 2025 ; `202308` imprime 21 août 2022, version 7 juillet 2023. Ne pas transformer les noms des fichiers en dates confirmées. `202508` concorde avec août 2025.
- Deux PDF du dossier blancs conservés séparément : interrogation formative 2016 avec solutions ; préparation nommée 201712 reprenant juin 2012, version 10 janvier 2018. Hors statistiques des vrais examens.
- Solutions repérées : `ALG3_201608-sols.pdf`, **discordant** (Q1 recherche d’une même tache au lieu du comptage ; Q2 code de prénoms sans rapport avec l’héritage), et correctif Java d’août 2022 **Q3 seulement**, lu statiquement. Aucun corrigé récent trouvé dans le dossier inspecté. Ni compilation ni exécution ni audit exhaustif des solutions.
- Anomalies utiles : exemple bin-packing août 2025 avec six poids malgré l’annonce de cinq objets ; syllabus ex. 8.12 p. 129/PDF 143 : absence de cycle **impair**, et non « pair », pour les graphes bipartis. Originaux préservés.
- Ressources HTML DFS/BFS et « Aire des tâches » identifiées par GET dans le contexte Playwright, sans scripts ni dépendances exécutés ; pas de copie complète. Dépôt GitLab et démonstration AVL seulement repérés.
- Roy-Warshall apparaît dans les anciens sujets mais pas dans la recherche textuelle du syllabus actuel. Son statut précis reste non confirmé ; ne pas conclure à son exclusion à partir de la validation globale. Le cours terminé et la validation ALG3 sont acquis : ne pas les redemander, ni bloquer la suite sur cette inconnue.

### Bases de données II — [cours 28](https://poesi.esi-bru.be/course/view.php?id=28)

- **Analyse validée par l’utilisateur : cours terminé, tout est sur Moodle, durée 2 h.** Aucune exclusion particulière nommée. ZAT théorie / DBO labo observés auparavant pour C222 ; l’introduction actuelle annonce MSA/ZAT en théorie et une équipe comprenant DBO au laboratoire. Ressources communes retenues.
- Écrit **100 %**, première et seconde session, **sans notes ni machine** selon l’introduction 2026–2027. Résumé SQL/PLSQL pour l’étude, pas un aide-mémoire autorisé à l’examen. ECTS : 4 crédits, 24h théorie + 24h labo. Prérequis imprimé `2DON2A`, contre `2DON1A` dans le cours : discordance conservée.
- Calendrier événement **1590 : lundi 18 janvier 2027, 13 h 30–15 h 30**, plusieurs groupes/salles dont C222, sans salle individuelle déterminée. **Durée actuelle 2 h confirmée par l’utilisateur**, distincte des **2h30** de l’ancien sujet.
- **27 fichiers, 19 226 527 octets : 26 PDF et 1 SQL**. Un ancien examen janvier 2026 **version B**, 7 pages / 7 questions / 30 points ; version du document 15 décembre 2025. Schéma et pages de questions/barèmes lus visuellement. Aucun corrigé ni autre sujet trouvé dans la section inspectée.
- Barème : **SELECT Q2–Q4 13/30 ; index Q1 4/30 ; permissions/vues Q5 4/30 ; procédure PL/SQL Q6 4/30 ; triggers Q7 5/30**. Dénominateur 1 : aucune récurrence entre sessions établie. Q2 impose une jointure externe, Q4 interdit les SELECT imbriqués. Aucun sous-barème par clause/trigger.
- Labo récapitulatif R1263 : schéma annoncé d’évaluation septembre 2022, énoncé de labo sans barème (et date 2024 dans une question) ; **pas un deuxième ancien examen complet**. Transactions explicitement au programme malgré l’absence de question dédiée dans le sujet disponible.
- **Lacune index** : annoncés ECTS/introduction, Q1 de l’examen ; résumé donne CREATE INDEX, chapitre 6 renvoie au chapitre 8, mais seuls 0–7 sont visibles. L’utilisateur confirme Moodle exhaustif : conserver cette limite sans attendre un support extérieur, inventer un cours ou déduire une exclusion.
- Chapitre concurrence publié dans le cours actuel mais portant **2025–2026** ; pas une preuve d’exclusion. Chapitre jointures avec/sans réponses, version avec réponses privilégiée ; triggers sans toutes les réponses ; solutions des intermèdes PL/SQL volontairement omises.
- Résumé avec coquilles `SERVEUROUTPUT` / `USER_ERROR` : comparer au chapitre 6 et au labo 8–9, qui emploient `SERVEROUTPUT` / `USER_ERRORS`. Catalogue annoncé Oracle 11 : aucune version du serveur actuel inférée. Script DDL déjà DEFERRABLE sur les deux références croisées ; lecture statique uniquement.
- Ressource d’informations de connexion **ni ouverte ni téléchargée** ; aucun accès base/APEX, données d’étudiants, import, DDL, partage, programme, test ou benchmark. Références externes Oracle repérées sans exploration. DON1 téléchargé pour rappels ponctuels, pas réanalysé exhaustivement (890 pages PDF de théorie).
- Les confirmations utilisateur (cours terminé, Moodle exhaustif, durée 2 h et validation) sont acquises. Ne pas les redemander ni bloquer la suite sur les index ; aucun complément extérieur n’a été annoncé.

### Développement III — [cours 27](https://poesi.esi-bru.be/course/view.php?id=27)

- **Analyse validée par l’utilisateur : matière terminée, toutes les consignes en ligne, aucune supplémentaire signalée.** JDK observé précédemment pour C222 et nommé dans le calendrier actuel. Supports communs et dossier JDK retenus. Aucun ancien sujet/corrigé identifié dans le périmètre inspecté ; fréquences non calculables, `analyse-examens.csv` réduit à l’en-tête.
- Première session : **30 % continu / 70 % oral-machine**, défense des travaux et projet, avec modifications. ECTS, organisation version **13 septembre 2026** et grille indicative concordants. Seconde session : écrit-oral-machine **100 %**.
- Grille déposée le **24 septembre 2026**, **indicative et adaptable selon l’enseignant** : ASCII **12 %**, Météo **10 %**, théorie **8 %**, composant les 30 % de continu, pondérés par présence. Session : appréciation globale, **aucun sous-barème par compétence**. Relevé dans `criteres-evaluation.csv`, pas dans des statistiques d’anciens examens.
- Minima de défense : expliquer code sans lire les commentaires, localiser les fonctionnalités, modifier du code basique sans IA. La remise d’un projet complet fonctionnel conditionne la participation ; maîtriser ces minima ne garantit pas la réussite. Grille : critères minimaux jouabilité JavaFX, MVC, façade et Command.
- Projet **Quoridor**, version **12 novembre 2026** : remise commune **lundi 4 janvier 2027, 08h30**. Modèle testé/documenté, console puis JavaFX, façade/MVC/Observer/Command, adversaires par Strategy. Random de base ; stratégies avancées après les objectifs obligatoires. Ne pas remplacer les adaptations du sujet par des règles externes du jeu.
- Calendrier événement **1589 : mardi 19 janvier 2027, 09h–18h, salle 203, C222, JDK**. Plage collective, **créneau et durée individuels inconnus**. Droit aux notes/Internet non établi dans les sources ; l’utilisateur confirme toutes les consignes en ligne, sans en préciser davantage. Ne pas lui redemander la même confirmation.
- **24 fichiers : 23 PDF et 1 TXT, 15 266 942 octets.** Onze théories, ASCII/Météo, rappel MVC DEV2, deux aides UML (3 et 4 novembre 2025), projet et grille. Observer imprime 2025–2026 mais version 20 octobre 2026 ; pas d’exclusion déduite. Diagramme ASCII 1 et grilles vus visuellement.
- Le dossier JDK contient un document de notes temporaires **ni ouvert ni téléchargé**. Seul `ascii_commands.txt` récupéré : exemples valides/invalides, Undo/Redo, group/ungroup, **aucune commande exécutée**. Vidéos et dépôts de code complémentaires seulement repérés ; aucun forum/chat/résultat consulté.
- Réserves : phrase Observer p. 3 « mutatrices » contradictoire avec l’objectif et le diagramme p. 4 exposant `getState` — accès en lecture dans cet exemple. Noms du fichier théorique et exemples de packages variables selon documents ; suivre JDK, sans renommer le projet personnel pendant la collecte. Exemples illustratifs non audités exhaustivement.
- Aucun projet personnel ou dépôt de remise modifié ; aucune construction, application, test ou benchmark. Exigence de tests dans la grille/projet **ne vaut pas autorisation d’exécution par l’agent**.
- Les confirmations de fin de matière, consignes en ligne et validation sont acquises. Aucune exclusion particulière nommée ; les limites documentaires sur notes/Internet et créneau ne bloquent pas la suite.

### Outils mathématiques appliqués — [cours 32](https://poesi.esi-bru.be/course/view.php?id=32)

- **Analyse validée par l’utilisateur : dernier TD restant, modalités identiques à ECTS.** Cours/UE/Moodle : **3OMA1RI** ; calendrier événement **1592 : 3OMA1R, jeudi 21 janvier 2027, 09h–18h, salle 502, BSC, C222**. Rapprochement par matière/enseignant/groupe, différence de libellé conservée ; plage collective, créneau individuel inconnu.
- BSC observé au labo auparavant. Supports communs CLG et scripts BSC retenus. Introduction 2026–2027 R1431 : **oral sur le cours et les labos**, transparents incomplets sans notes de classe. Notes utiles pour étudier ne signifie pas notes autorisées à l’examen.
- **ECTS incohérente** : UE Q3 dans grille/page UE, activité bloc1/Q1 ; annonce juin/septembre malgré calendrier janvier ; oral-machine **33/100 théorie + 66/100 laboratoire = 99/100**, sans normalisation ni point inventé. 2 ECTS, 24h (12 théorie + 12 labo), sans prérequis officiel. Le lien Moodle R1956 pointe bien sur la même activité ac2627. L’utilisateur confirme des modalités identiques à la fiche : oral-machine et 33/100+66/100, total99 conservé. Documentation autorisée non établie.
- **Aucun ancien sujet/corrigé identifié** dans page et inventaires de dossiers inspectés ; statistiques non calculables, analyse CSV limitée à l’en-tête. Les TD et annotations ne sont pas des anciens examens. Page Questions CLG seulement repérée ; dossiers CLG/NRI inventoriés sans téléchargement de leurs fichiers.
- **37 fichiers, 41 471 584 octets : 8 PDF, 27 Python, 2 TIFF.** 30 empreintes distinctes, six groupes de doublons stricts conservés avec provenances. Cours complet annoté R1891 **127 pages**, variante non annotée de même longueur retenue ; 16 autres états inventoriés non téléchargés.
- TD1 calcul numérique, version **23 octobre 2026**, 12p ; TD2 RC/filtrage **8 novembre 2026**, 14p + variante annotée ; TD3 RL/RLC **22 novembre 2026**, 11p ; TD4 Fourier **29 novembre 2026**, 15p. Deux scripts BSC : charge-décharge et solution forcée. Codes communs Fourier/TD4 et données image conservés, lecture statique ciblée uniquement.
- Priorités documentées : bases math/NumPy, mise en équation et interprétation RC/RL, transfert/Bode/RLC, Fourier et reconstruction, puis image/convolution et Laplace. TD3 p. 2 indique explicitement qu’il faut savoir démontrer les solutions vues en classe. Pas de fréquence ou barème par notion inventés.
- Réserves : `a0` moyenne sur une période dans la convention du cours p. 70 ; ne pas ajouter un facteur 1/2 arbitrairement. TD4 ex. 9 p. 14 : translation change la phase, invariance du module ne signifie pas transformée complexe inchangée. `RC2Freq.py` réaffecte `A2=0.0` après `0.2`, seconde composante annulée dans cette version ; pas de correction du fichier ni simulation.
- Planches Fourier et schémas RC/RL examinés visuellement ; formules/images à lire dans les PDF plutôt que dans les extractions seules. Annotations non auditées exhaustivement. Imports NumPy/SciPy/Matplotlib/`cv2` repérés, sans installation/importation ni exécution. Aucun tracé, animation, programme, test ou benchmark lancé.
- **Confirmations acquises** : dernier TD restant, sans identification plus précise ; modalités identiques à ECTS ; analyse validée. Ne pas redemander ces confirmations ni attribuer arbitrairement le TD restant à un numéro. Documents/outils autorisés et créneau individuel restent inconnus, sans empêcher la collecte Physique autorisée.

### Physique appliquée — [cours 34](https://poesi.esi-bru.be/course/view.php?id=34)

- **Analyse validée : dernier TD restant, évaluation la semaine prochaine sur matière depuis début novembre après l’évaluation 1.** BIS observé pour C222 ; supports communs BIS/BMO/JLC retenus. Dossier BIS1397 consulté et vide ; JLC/BMO seulement repérés.
- ECTS2026–2027 cohérente : bloc2/Q3,3ECTS,36h labo,54h hors cours, sans prérequis/corequis. **Première session100% contrôle continu ; seconde100% examen laboratoire.** Aucun événement Physique repéré dans le calendrier janvier ; compatible avec continu, sans preuve suffisante d’absence de toute convocation.
- Moodle : évaluation1 octobre ; Évaluation2 dans section7–11décembre ; section14–19décembre dépliée vide. Confirmation utilisateur du 1er décembre : semaine suivante, soit semaine du 7 décembre, matière depuis début novembre après évaluation 1. Jour/heure C222, durée, répartition des évaluations et documentation autorisée non établis ; pas de nouvelle question nécessaire pour les confirmations acquises. Planning PDF provisoire, contenu et numérotation différents des labos actuels.
- **28 fichiers,53 657 505octets :20PDF+8XLSX ;26empreintes distinctes, deux groupes de doublons stricts.** Condensateur répété et labo6XLSX répété, provenances conservées. Huit alternatives ODS repérées, non téléchargées. XLSX ZIP/XML inspectés sans tableur/calcul ; noms d’onglets parfois hérités, attribution par lien/énoncé.
- **Aucun sujet complet. Deux extraits anciens dans le support impédances/filtresRC43p** : Q3 mai2019 p34–38 passe-haut ; Q4 août2019 p39–43 passe-bas. Chacun10points, cinq sous-questions2points (module, limiteBF, limiteHF, coupure, type). Dix lignes dans analyse CSV ; total examen inconnu, mois/session cités par le support, fréquences non calculables. Images lues visuellement car extraction texte incomplète. Corrections intégrées inégalement détaillées, non auditées exhaustivement.
- Exemple pratique1 publié comme **exemple**,2025–2026,version21oct2025,/4,30min et une tentative propres au document ; pas modalités actuelles confirmées. Grille séparée20oct2025,version25sept2025,/20, quatre compétences acquises/non acquises sans sous-points. Ne pas inventer5points chacune ni convertir /4 vers /20. Six schémas ne sont pas six sujets.
- Labos1–3 mesures/diviseur chargé,4oscilloscope/générateur,5chargeRC,6passe-bas deux variantes,7passe-haut,8mini-projetRC : gain signal>0.9 et bruit<0.1. Couverture labo3année2025–26 mais version5oct2026 et nom2026–27. Labo7 rubrique Questions vide. Plan provisoire mentionne RLC et mini-projet9, sans laboRLC correspondant récupéré ; ne pas exclure RLC.
- ECTS et section Applications : câbleEthernet, atténuation, réflexion/adaptation, blindage, modulation ; spectreEM/fibre également ECTS. Aucun document détaillé dédié repéré : lacune de couverture, pas exclusion. RC/Bode recoupe OMA, mais réalisation et instrumentation restent compétences propres.
- Copie locale du cours nettoyée des activités quiz/scheduler et restrictions individuelles ; aucune donnée étudiante persistée. Quiz1410/1915/2123, rendez-vous1834, Qucs1688/Tinkercad1689 seulement repérés, jamais ouverts. Aucun résultat, tentative, réservation, simulation, programme, test ou benchmark. Forums non parcourus.
- Synthèse et entraînement ajustés au périmètre confirmé : labos4–8 et applications depuis novembre prioritaires, labos1–3 comme rappels. Dernier TD restant non identifié, aucun numéro déduit. **Validation Physique acquise**, ne pas la redemander. Jour/heure, durée et documentation non précisés ; publication soumise à la validation finale du contenu convenu.

## Travail restant après cette reprise

1. **Dépôt privé** : contenu, exclusions et publication explicitement validés par l’utilisateur. Dépôt `67646-code/ESI-Examens-2027` créé et caractère privé vérifié. Calendrier présent dans `SUIVI.md`, inclus au manifeste, lien direct dans README. Les 43 fichiers initiaux ont été publiés ; les corrections Gmail et les objectifs personnels ont ensuite été ajoutés dans le même dépôt. Le reçu de vérification initial relève de `collecte-locale/`. Ne pas redemander les validations acquises. Le manifeste inclut seulement documentation, relevés et références, aucun original ni contexte de navigation.
2. **OMA et Physique** : conserver le dernier TD restant pour chaque UE, sans attribuer un numéro ou déduire une exclusion. OMA : modalités identiques à ECTS confirmées, 33+66 conservés sans normalisation. Physique : validation et périmètre depuis novembre acquis ; intégrer les précisions du dernier TD après la séance.
3. Compléter le support signaux EXP2 et les documents préparatoires annoncés par NVS s’ils sont disponibles.
4. Compléter l’analyse des trois anciens pratiques Réseaux si un moyen de lecture conforme devient disponible. Les activités de labo ne les remplacent pas. Une installation ou simulation n’est pas autorisée par la seule présence des fichiers.
5. Résoudre les inconnues à partir de nouvelles sources, sans répéter les questions auxquelles l’utilisateur a déjà répondu « je ne sais pas ».
6. Revue transversale préparée : échéances, compétences, recoupements et compléments dans `REVUE.md`. Contenu du dépôt limité à la liste du manifeste ; bruts, captures, traces de session, fichiers d’environnement exclus. Aucune autorisation de redistribution des cours déduite du caractère privé. Le manifeste initial est conservé comme instantané historique ; pour un futur contrôle d'intégrité de la version révisée, produire un manifeste actualisé distinct.

Conserver le rythme **cours → analyse → questions/validation → cours suivant**. Il n’y a aucune automatisation programmée, collecte de fond ou évaluation en cours à relancer. Le contenu, les exclusions et la publication sont validés ; la présence du calendrier est vérifiée. Le dépôt privé est créé. Après publication et vérification, donner son URL à l’utilisateur ; conserver les compléments pédagogiques encore ouverts. La demande de reprise et les validations des UE, dont Physique, ont déjà été données ; ne pas les redemander.
