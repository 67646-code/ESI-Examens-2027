# Base de données II — Sélection d’entraînement

Travail à réaliser ultérieurement **sur papier, sans notes ni machine**, conformément à l’introduction actuelle. Aucun exercice résolu ici, aucune requête envoyée à une base. **Durée actuelle confirmée par l’utilisateur : deux heures** ; les 2 h 30 de l’ancien sujet ne s’appliquent pas à janvier 2027.

## Commencer par le sujet de janvier 2026

Source : [version B](https://poesi.esi-bru.be/mod/resource/view.php?id=1229), schéma et description PDF p. 1–2, questions p. 3–7. Lire les clés, attributs facultatifs et liens avant d’écrire. Les noms des personnes sont des attributs de l’énoncé, pas des données à récupérer.

| Ordre proposé | Question et points | Travail à produire |
|---|---|---|
| 1 | Q2, **4/30** | Requête respectant la **jointure externe imposée** ; distinguer véhicule, conducteur et preneur ; absence d’accident et email absent |
| 2 | Q3, **5/30** | Comptage par conducteur, filtre sur le tort et sélection de tous les maxima ; vérifier les doublons possibles dans le résultat |
| 3 | Q4, **4/30** | Comptage par modèle, absence de contrat, tri ; **aucun SELECT imbriqué**. Préciser ce qui est compté et surveiller les multiplications de lignes |
| 4 | Q5, **4/30** | Suite de requêtes couvrant toutes les exigences de droits, filtrage, modification et transmission de SELECT ; vérifier les conditions de modification des vues |
| 5 | Q6, **4/30** | Procédure paramétrée, moyenne calculée par accident, mise à jour conditionnelle ; tenir compte du montant facultatif sans changer la consigne |
| 6 | Q7, **5/30** | Avant le code, lister les opérations qui pourraient violer la règle ; justifier les tables, événements et granularités des triggers retenus |
| 7 | Q1, **4/30** | Explication du choix d’index, création et requête cohérente ; réviser avec les éléments Moodle en conservant la limite de couverture du support |

L’ordre est pédagogique, pas une distribution obligatoire du temps. Aucun sous-barème par clause, par trigger ou par étape n’est publié. Aucun corrigé de ce sujet trouvé dans la section inspectée.

## Consolider les SELECT avec les laboratoires

Les trois premiers ensembles utilisent le [schéma Employé-Département](https://poesi.esi-bru.be/mod/resource/view.php?id=1267).

| Source | Sélection | Objectif |
|---|---|---|
| [Labo 2, sous-requêtes](https://poesi.esi-bru.be/mod/resource/view.php?id=1259), p. 1 | Exercices 1–4 du premier bloc, puis 1–2 du bloc corrélé | Minimum, absence, combinaison de relations, moyenne globale puis moyenne par groupe |
| [Labo 3, agrégats](https://poesi.esi-bru.be/mod/resource/view.php?id=1260), p. 1 | Ex. 1, questions 2–5 et 8 ; ex. 2, deuxième requête | GROUP BY/HAVING, comptages et formulation simple de la sémantique |
| [Labo 4, jointures](https://poesi.esi-bru.be/mod/resource/view.php?id=1261), p. 1 | Ex. 1, questions 2–4 ; ex. 2 ; ex. 3, question 6 | Conserver les lignes sans correspondance et les zéros ; distinguer le résultat voulu du résultat d’une requête donnée |
| [Labo 6, récapitulatif ferroviaire](https://poesi.esi-bru.be/mod/resource/view.php?id=1263), p. 2–3 | Requêtes 3–5, puis les deux requêtes erronées | Transférer à un schéma nouveau ; séparer correction minimale, sémantique réelle et correction pour la demande |

Le labo 6 emploie un schéma annoncé comme ancien, mais reste un **laboratoire sans barème**. Les requêtes à corriger sont volontairement erronées : ne pas les apprendre comme modèles. Pour les questions de comptage, expliquer d’abord l’unité comptée et les relations qui peuvent multiplier les lignes.

## Permissions, PL/SQL et triggers

1. **[Labo 7](https://poesi.esi-bru.be/mod/resource/view.php?id=1264), parties 2 et 3 :** préparer les vues et droits sur papier. Déterminer si la vue est modifiable ; distinguer maintien du filtre et transmission d’un privilège. Les exercices de partage avec un camarade ne sont pas à exécuter pendant cette préparation documentaire.
2. **[Labos 8–9](https://poesi.esi-bru.be/mod/resource/view.php?id=1265), p. 1 :** fonction `MasseSal`, procédure `PtsfGroupe`, procédure `SuppDpt`. Définir entrées, résultat, requêtes et comportement en cas d’erreur. Puis reprendre Q6 de l’examen sur son autre schéma.
3. **[Labos 10–11](https://poesi.esi-bru.be/mod/resource/view.php?id=1266), partie 1 :** concevoir `no_big_sal` et `no_weekend_modif`, sans les créer ni les activer/désactiver. Expliquer événement, condition et action, avec les anciennes/nouvelles valeurs nécessaires.
4. **Même document, partie 4, p. 2 :** lire le nouveau schéma Employé-Projet-Participation et préparer les contraintes. Commencer par l’analyse des événements ; certaines questions demandent de discuter la possibilité d’une solution, pas de supposer qu’un trigger suffit toujours.
5. **Chapitre 7, PDF p. 32 / diapositive 248 :** exercices de conception. Respecter la consigne : décrire comment garantir la cohérence, **sans écrire les triggers** pour cette série. Cet exercice prépare le raisonnement précédant Q7.

Le [chapitre 6](https://poesi.esi-bru.be/mod/resource/view.php?id=1244) contient des exercices PDF p. 27, 37 et 57, dont les solutions sont volontairement omises. Le [chapitre 7](https://poesi.esi-bru.be/mod/resource/view.php?id=1250) est une version sans toutes les réponses. Leur présence ne fournit pas un corrigé complet des exercices ni de l’examen.

## Transactions et prérequis à maintenir

Les transactions restent au programme ECTS, même sans question dédiée dans le sujet disponible. Reprendre le [chapitre 5](https://poesi.esi-bru.be/mod/resource/view.php?id=1243) : expliquer ACID, frontières d’une transaction et problèmes de concurrence à partir des situations du cours. Dans le [labo 7](https://poesi.esi-bru.be/mod/resource/view.php?id=1264), partie 1, préparer le raisonnement sur les dépendances et contraintes différables **sans importer de données ni modifier les clés**. Le script fourni contient déjà `DEFERRABLE` sur les deux références croisées.

Si les bases bloquent, commencer par le [labo 1](https://poesi.esi-bru.be/mod/resource/view.php?id=1258), exercices 1–4 : contraintes, DDL, DML et SELECT. Consulter DON1 ponctuellement selon la difficulté ; sa copie de 890 pages PDF comporte les étapes de diapositives et n’est pas un nouveau programme à étudier intégralement.

## Aides et limites

Le [résumé SQL/PLSQL](https://poesi.esi-bru.be/mod/resource/view.php?id=1270) sert à vérifier la syntaxe pendant l’étude, puis il faut refaire sans lui. Il n’est pas autorisé comme notes à l’examen selon l’introduction actuelle. Pour ses coquilles `SERVEUROUTPUT` et `USER_ERROR`, se référer au chapitre 6 et aux labos 8–9 : `SERVEROUTPUT` et `USER_ERRORS`.

L’utilisateur confirme le cours terminé et Moodle exhaustif. Aucun chapitre détaillé sur les index n’a été retrouvé dans la page inspectée ; ne pas considérer Q1 comme couverte par la seule ligne `CREATE INDEX` du résumé, ni supposer qu’un support extérieur reste à fournir. Aucun exercice supplémentaire sur cette matière manquante n’est inventé ici.
