# EXP2 — Exercices sélectionnés

Sélection fondée sur les modalités et supports actuels, sans ancien sujet disponible. Aucun exercice, script, test ou benchmark n'a été exécuté. Les productions proposées se font sur papier ; elles ne sont pas des sujets d'examen authentiques.

Complément du 1er décembre : [NVS/MBA](https://poesi.esi-bru.be/mod/forum/discuss.php?d=136#p143) annoncent une séance le 8 décembre de 12 h 45 à 13 h 45 (004) et des documents préparatoires d'ici la fin de la semaine. Compléter cette sélection après lecture des nouveaux documents, sans supposer leur contenu.

Les pages « PDF » sont les positions physiques du fichier, à partir de 1. Les diapositives correspondent aux numéros imprimés dans les supports de théorie, qui comportent parfois des pages de notes supplémentaires.

| Ordre | Source officielle | Travail proposé et production attendue |
|---|---|---|
| 1 | [Labo Introduction](https://poesi.esi-bru.be/mod/resource/view.php?id=1360), chap. 3–6 | Lire les exemples de pointeurs, tableaux, arguments et paramètres en sortie ; annoter ce que désignent les variables et adresses, sans lancer les codes |
| 2 | [Exemples NVS](https://poesi.esi-bru.be/mod/folder/view.php?id=695), `01_open.c` à `06_dup2_bis.c` ; [théorie ED](https://poesi.esi-bru.be/mod/resource/view.php?id=1213), rubriques open/double open/dup2 | Tracer TH, TDFO, références à l'inode et offsets après chaque appel ; calculer le contenu lu/écrit et vérifier le traitement des erreurs |
| 3 | [Labo ED](https://poesi.esi-bru.be/mod/resource/view.php?id=1880), §2.1–2.2, PDF 7–10 | Reconstituer le canevas de `McatArgs`, puis expliquer l'effet de deux ouvertures distinctes ; distinguer argument de fichier et redirection par le shell |
| 4 | Même labo, §3.1–3.3, PDF 11–16 ; §4.1, PDF 17–18 | Pour un fichier creux : justifier taille logique et blocs ; ordonner `lseek`, écriture et `ftruncate` ; expliquer les différences de résultat de `stat` et `lstat`. Ne manipuler aucun disque |
| 5 | [Labo MEM](https://poesi.esi-bru.be/mod/resource/view.php?id=2004), §1.1 et §2.1–2.3, PDF 3–17 | Dessiner les segments ; indiquer quelles modifications sont privées, partagées ou visibles dans le fichier ; repérer les mises à jour concurrentes |
| 6 | [Théorie MEM](https://poesi.esi-bru.be/mod/resource/view.php?id=1674), exercices diapos 47, 48 et 51, PDF 55, 56 et 60 | Résoudre la traduction d'adresse, le choix NRU et la chronologie d'un défaut de page ; montrer les étapes et unités, sans inventer des données manquantes |
| 7 | [Labo IPC](https://poesi.esi-bru.be/mod/resource/view.php?id=2050), §1.1–1.3, PDF 3–14 | Schématiser création/attachement de la mémoire, puis produire un entrelacement expliquant une condition de course. Les commandes de nettoyage ou lancements multiples restent non exécutés |
| 8 | Même labo, §2.1–2.3, PDF 15–26 | Placer DOWN/UP pour section critique, rendez-vous puis alternance ; donner les valeurs initiales et états bloquants ; justifier l'ordre des opérations |
| 9 | [Théorie Processus](https://poesi.esi-bru.be/mod/resource/view.php?id=2028) et [labo Processus](https://poesi.esi-bru.be/mod/resource/view.php?id=2153), §1.1–1.2, PDF 3–6 | Dessiner la parenté ; calculer les passages dans les branches et les affichages possibles ; expliquer les copies et COW sans supposer un ordonnancement unique |
| 10 | Même labo Processus, chap. 3, PDF 11–14 | Compléter sur papier l'attente et la récupération du statut ; expliquer `waitpid`/`WNOHANG` et les retours ; proposer une attente sans boucle active |
| 11 | Même labo Processus, chap. 2, PDF 7–10 | Expliquer les identités réelles/effectives et lire les champs de mesure utilisés. Ne modifier aucun droit ni bit SUID |
| En attente de support | [ECTS](https://ects.esi-bru.be/online/cours/ac2627_3exp2a_3exp2a.html), acquis signaux ; introduction diapo 11 | Cours confirmé pour la semaine suivant le 1er décembre ; compléter la sélection après publication du support, sans inventer des exercices représentatifs |

Pour chaque réponse, respecter le format annoncé dans l'[introduction](https://poesi.esi-bru.be/mod/resource/view.php?id=1418), diapo 19 : affichage seul lorsqu'il est demandé, schéma lorsqu'un dessin est attendu, explication lorsque la consigne demande de justifier. Les exemples résolus des laboratoires servent de références de comparaison ; certaines sections sont volontairement des squelettes à compléter et les errata Moodle restent applicables.

Consigne confirmée par l’utilisateur le 1er décembre : bic et fluide correcteur seulement. Travailler les productions sur papier sans consulter le support, puis comparer aux exemples ; ne pas compter sur les pages man le jour de l’écrit.
