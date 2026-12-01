# 3DON2A — Base de données II

**Analyse validée par l’utilisateur le 1er décembre 2026 : cours terminé, tout est sur Moodle, examen de deux heures.** Aucune exclusion particulière nommée. Sources communes privilégiées : le suivi antérieur observe **ZAT en théorie et DBO au laboratoire** pour C222 ; l’introduction actuelle annonce MSA/ZAT en théorie et une équipe de laboratoire comprenant DBO. Aucun nouveau relevé des enseignants n’a été effectué.

## Évaluation actuelle et durée confirmée

L’[ECTS de l’activité](https://ects.esi-bru.be/online/cours/ac2627_3don2a_3don2a.html) et le [cours Moodle](https://poesi.esi-bru.be/course/view.php?id=28) annoncent **un examen écrit en session pour 100 % de la note**. Le [chapitre d’introduction](https://poesi.esi-bru.be/mod/resource/view.php?id=1238), PDF p. 10 / diapositive 11, précise : **sans notes ni machine**, en première comme en seconde session ; savoir écrire les requêtes de mémoire sur un schéma non vu au cours. Le résumé SQL/PLSQL est un outil d’étude, pas un document autorisé à l’examen selon ces modalités.

Le [calendrier janvier](https://poesi.esi-bru.be/calendar/view.php?view=month&time=1798758000), événement **1590**, affiche **lundi 18 janvier 2027, 13 h 30–15 h 30**. C222, ZAT et DBO figurent dans cet événement commun à plusieurs groupes. Plusieurs salles sont listées, sans affectation individuelle déterminée ici.

**Durée confirmée par l’utilisateur : 2 heures.** Le sujet de janvier 2026 accordait **2 h 30** : cette durée ancienne ne s’applique pas à janvier 2027. La plage actuelle est cohérente avec la confirmation ; les horaires pourront évoluer.

L’activité compte **4 ECTS**, 24 h de théorie et 24 h de laboratoire. L’ECTS imprime le prérequis `2DON2A`, tandis que l’introduction et le laboratoire de révision désignent **2DON1/2DON1A**. Cette discordance de code est conservée ; pédagogiquement, le cours demande la maîtrise de DON1. Elle ne permet pas de réécrire une condition administrative.

## Corpus et limites

Un seul ancien sujet trouvé dans la section d’évaluations inspectée : [**janvier 2026, version B**](https://poesi.esi-bru.be/mod/resource/view.php?id=1229), **7 pages, 7 questions, 30 points**. L’en-tête et le nom concordent sur janvier 2026 ; la version du document est le **15 décembre 2025**. Aucun corrigé ni autre variante de cet examen n’a été trouvé dans le périmètre inspecté. L’introduction mentionne d’anciens examens dont certains corrigés, ce qui ne suffit pas à affirmer qu’ils sont tous actuellement disponibles.

Le schéma de l’examen concerne accidents, véhicules, contrats, personnes, implications et témoins. Il a été lu visuellement, avec les clés composées, l’identifiant alternatif `{cVehicule, cType}` des contrats et les attributs facultatifs. Les pages de questions et les barèmes ont également été examinés visuellement.

Le [laboratoire récapitulatif](https://poesi.esi-bru.be/mod/resource/view.php?id=1263) réutilise un **schéma** annoncé comme provenant d’une évaluation de septembre 2022. C’est un document d’exercices sans barème, contenant aussi une date de 2024 dans une question : il **n’est pas compté comme un second examen complet de septembre 2022**. Les autres laboratoires et exemples de cours ne créent pas d’occurrences d’examen.

## Barème observé

Le dénominateur est **un seul sujet réel**. Chaque famille ci-dessous y apparaît, soit **1/1** ; aucune récurrence entre sessions ni probabilité pour janvier 2027 ne peut être établie.

| Bloc | Questions | Points | Part du sujet |
|---|---|---|---|
| SELECT complexes | Q2–Q4 | **13/30** | 43,33 % |
| Index : expliquer, créer et illustrer | Q1 | **4/30** | 13,33 % |
| Permissions et vues | Q5 | **4/30** | 13,33 % |
| Procédure PL/SQL | Q6 | **4/30** | 13,33 % |
| Triggers PL/SQL | Q7 | **5/30** | 16,67 % |
| **Total** | **7 questions** | **30/30** | **100 %** |

Source : [sujet janvier 2026 B](https://poesi.esi-bru.be/mod/resource/view.php?id=1229), PDF p. 3–7. Les pourcentages arrondis peuvent présenter un écart de 0,01 point ; les points font foi. Le [relevé par question](analyse-examens.csv) et les [fréquences avec limites](frequences-notions.csv) conservent les références.

- **Q2, 4 points** : véhicules sans accident et preneur sans email ; **jointure externe imposée**.
- **Q3, 5 points** : conducteurs ayant le plus d’accidents en tort ; agrégats et maxima, avec les éventuels ex æquo.
- **Q4, 4 points** : accidents de véhicules sans contrat, regroupés par modèle et triés ; **SELECT imbriqué interdit**. La question n’impose pas textuellement une jointure externe.
- **Q5, 4 points au total** : retirer DELETE, donner lecture/modification sur les contrats Omnium et leurs données liées, conserver la catégorie lors des modifications, permettre de transmettre SELECT. Aucun sous-barème entre ces exigences.
- **Q6, 4 points** : procédure paramétrée par une sous-chaîne de lieu, calcul d’une moyenne par accident et mise à jour des montants inférieurs.
- **Q7, 5 points** : un ou plusieurs triggers garantissant qu’un véhicule de 1985 ou avant ne peut être assuré. Aucun sous-barème par trigger publié.

Les agrégats présents dans la procédure ou les vues ne donnent pas de points supplémentaires à ajouter aux blocs ci-dessus. La concurrence et les transactions n’ont pas de question dédiée dans ce sujet : **cela ne les exclut pas du programme actuel**.

## Priorités proposées

L’utilisateur confirme le cours terminé et Moodle exhaustif, sans nommer d’exclusion. Le classement reste fondé sur un seul sujet et les supports disponibles. P0–P3 décrit un ordre de travail, pas une prédiction d’examen.

| Niveau | Compétence à préparer | Sources et raison |
|---|---|---|
| P0 | Lire un schéma inconnu, clés/relations, NULL et multiplicités ; maîtriser DDL/DML de base | Introduction actuelle et labo 1 ; préalable aux Q2–Q7 |
| P0 | Construire des SELECT avec sous-requêtes, corrélation, agrégats, HAVING, maxima et jointures externes | Q2–Q4, 13/30 ; chap. 1–3 et labos 2–6. Respecter les méthodes imposées et le niveau auquel on compte |
| P0 | Écrire procédures PL/SQL : paramètres, SQL dans les blocs, curseurs utiles, calculs et mises à jour | Q6, 4/30 ; chap. 6 et labos 8–9. Aucun curseur particulier n’est imposé par Q6 |
| P0 | Concevoir des triggers : événements à couvrir, granularité, OLD/NEW, erreur et contrainte entre tables | Q7, 5/30 ; chap. 7 et labos 10–11. Ne pas réduire une contrainte à un seul événement par défaut |
| P0 | Articuler GRANT/REVOKE, vues filtrées, conditions de modification et transmission des droits | Q5, 4/30 ; chap. 4 et labo 7. Distinguer WITH CHECK OPTION et WITH GRANT OPTION |
| P1, support incomplet | Index : attributs adaptés, syntaxe de création et requête illustrant l’intérêt | Q1, 4/30, et ECTS. La syntaxe est dans le résumé p. 4, mais aucun chapitre dédié retrouvé dans le cours visible ; limite documentaire maintenue malgré Moodle exhaustif selon l’utilisateur |
| P1 | Transactions, ACID, concurrence, verrous, COMMIT/ROLLBACK et contraintes différables | ECTS, chap. 5 et labo 7 ; présents au programme, même sans question dédiée dans cet ancien sujet |
| P1 | Expliquer la sémantique d’une requête et corriger une requête qui s’exécute mais répond mal | Labos 3, 4 et récapitulatif 6 ; entraînement au raisonnement sans machine |
| P2 | Catalogue Oracle, fonctions avancées, variantes de schémas et rappels DON1 ciblés | Compléments utiles selon les lacunes ; aucune nécessité de relire les 890 pages PDF de DON1 avant les exercices sélectionnés |
| P3 | Consignes de connexion et mise en place d’un environnement | Sans utilité pour cette collecte et la préparation écrite immédiate |

## Supports actuels et lacunes

Les ressources sont communes, avec ZAT et DBO parmi les auteurs ; aucun dossier d’un autre enseignant n’a été substitué au cours. Les [chapitres 0–4, 6–7](https://poesi.esi-bru.be/course/view.php?id=28) portent 2026–2027. Le **chapitre 5 concurrence** porte **2025–2026** tout en étant publié dans le cours actuel : ne pas en déduire une exclusion ou un programme inchangé à partir de la seule couverture.

Pour les jointures, les versions avec et sans réponses sont conservées ; la version avec réponses est privilégiée. Le chapitre triggers n’est disponible dans la page inspectée qu’en version **sans toutes les réponses**. Les solutions des intermèdes PL/SQL sont **volontairement omises**, selon Moodle. Aucune de ces versions ne constitue un corrigé complet d’examen.

Les **index** sont annoncés par l’ECTS et l’introduction, et le chapitre 6 renvoie à un chapitre 8, mais seuls les chapitres 0–7 sont visibles. Le résumé donne `CREATE INDEX`, et DON1 comporte quelques mentions du stockage/indexation, sans fournir ici le développement ciblé attendu par Q1. L’utilisateur confirme que **tout est sur Moodle** : la limite de couverture reste documentée, sans supposer un support extérieur à fournir ni en déduire une exclusion des index. Ne pas inventer de cours extérieur pour combler cette lacune.

Le résumé SQL/PLSQL comporte des coquilles : sa dernière page imprime `SERVEUROUTPUT` et `USER_ERROR`, alors que le chapitre 6 p. PDF 33 et le labo 8–9 emploient respectivement **`SERVEROUTPUT`** et **`USER_ERRORS`**. Utiliser les supports détaillés pour trancher ces différences, sans modifier l’original. Le catalogue fourni annonce **Oracle 11** ; ce titre ne prouve pas la version du serveur actuel.

Le script Employé-Département contient déjà `DEFERRABLE` sur les deux clés étrangères croisées. La consigne du labo 7 demandant de recréer les contraintes différables doit donc être lue en tenant compte du fichier actuel. Ce constat est statique : aucune table, contrainte, vue, procédure, permission ou trigger n’a été créé ou modifié.

## Collecte et validation

**27 fichiers : 26 PDF et 1 SQL, 19 226 527 octets.** Sources, textes extraits et inventaire SHA-256 sont dans `collecte-locale/3DON2A/`, exclu de Git. Les rappels DON1 ont été téléchargés et consultés ponctuellement ; aucune analyse exhaustive de ce cours antérieur n’est revendiquée.

La ressource d’informations de connexion aux bases ESI n’a été ni ouverte ni téléchargée. Aucun accès à une base ou à APEX, aucune récupération de données d’étudiants, aucun script SQL, programme, test ou benchmark exécuté. Les consignes d’import, de partage entre comptes ou de désactivation de triggers restent des énoncés de cours, sans exécution. Aucun contenu publié.

L’utilisateur confirme le **1er décembre 2026** : cours terminé, tout est sur Moodle, durée **2 h**, analyse validée. Ces points sont acquis et ne sont pas à redemander. Aucune exclusion particulière n’a été nommée ; la lacune documentaire sur les index ne bloque pas la suite. Passage à **3DEV3A — Développement III** dans le rythme convenu.
