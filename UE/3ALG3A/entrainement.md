# Algorithmique III — Sélection d’entraînement

Sélection documentaire : exercices à faire ultérieurement, sans solution développée ici. Aucun programme, test ou benchmark lancé. Conditions annoncées : papier, environ trois heures, aide-mémoire 2026–2027 fourni vierge, sans ordinateur ni autres notes.

## Première série : le lot qui cite MSA

Commencer par [`ALG3_20260113_a.pdf`](https://poesi.esi-bru.be/pluginfile.php/1216/mod_folder/content/0/ALG3_20260113_a.pdf?forcedownload=1). Le nom indique janvier 2026 mais l’en-tête imprime janvier 2025 : garder le nom pour retrouver le fichier, sans prétendre avoir confirmé sa date d’examen.

1. **Q4, listes inversées — 8/30, p. 2.** Écrire la vérification itérative, puis la preuve par invariant. Traiter les listes vides, les longueurs différentes et les bornes du parcours. Dire précisément ce qui est déjà vérifié à chaque étape ; distinguer invariant, résultat final et terminaison.
2. **Q2, arbres pairs — 8/30, p. 2.** Écrire la vérification récursive sur un arbre général. Préciser le comportement sur une feuille et la façon de combiner les résultats des enfants. Ne pas remplacer un arbre général par un arbre binaire.
3. **Q3, minimum vertex cover — 10/30, p. 2.** Avant le pseudo-code, définir l’état partiel, les choix et le critère d’optimalité. Prévoir comment préserver la meilleure liste de sommets lorsque l’exploration continue. Une couverture valide n’est pas forcément minimum.
4. **Q1, AVL — 4/30, p. 1 et feuilles p. 3–5.** Produire un arbre après chaque opération, puis justifier le rééquilibrage. Le sujet impose de privilégier le sous-arbre droit en cas de choix. Les cases de justification des feuilles de réponse font partie de la consigne.

La [série B du même lot](https://poesi.esi-bru.be/pluginfile.php/1216/mod_folder/content/0/ALG3_20260113_b.pdf?forcedownload=1) offre une autre séquence AVL. Q2–Q4 sont identiques : les refaire peut servir à s’entraîner, mais ne constitue pas un nouveau problème ni un examen supplémentaire dans les fréquences.

## Deuxième série : changer les problèmes

| Compétence | Exercice retenu | Travail à produire |
|---|---|---|
| Invariants sur tableaux | Lot `202501`, Q4 ; août 2025, Q4 | Algorithme et preuve ; tableaux de longueurs différentes pour le premier, bornes inclusives pour le second |
| Profondeur et récursivité | Lot `202501`, Q2 ; août 2025, Q2 | D’abord feuilles les plus profondes, puis liste des nœuds de profondeur k ; aucune fonction hauteur fournie pour le second |
| Optimisation par backtracking | Lot `202501`, Q3, sac à dos ; août 2025, Q3, bin-packing | Identifier ce qui change dans l’état, les contraintes et la meilleure solution ; respecter les types de retour demandés |
| AVL | Q1 des séries A/B des deux lots | Tracer toutes les étapes et expliquer les rotations ; lire la convention de chaque sujet |

Sources : [lot `202501`, A](https://poesi.esi-bru.be/pluginfile.php/1216/mod_folder/content/0/ALG3_202501_a.pdf?forcedownload=1), [août 2025, A](https://poesi.esi-bru.be/pluginfile.php/1216/mod_folder/content/0/ALG3_202508_a.pdf?forcedownload=1), variantes B dans le dossier des examens. L’en-tête du lot `202501` imprime janvier 2024 : date de session non confirmée. L’exemple bin-packing énumère six objets malgré la mention de cinq ; utiliser les six poids effectivement listés pour lire cet exemple.

## Consolider avec le syllabus actuel

Source : [syllabus commun 2026–2027](https://poesi.esi-bru.be/mod/resource/view.php?id=654). Les numéros ci-dessous distinguent pagination imprimée et page du PDF téléchargé.

| Besoin | Exercices | Pages imprimées / PDF |
|---|---|---|
| Passer d’un algorithme simple à sa preuve | 5.1 puis 5.2 : preuves des exercices de base et du palindrome | 56 / 70 |
| Construire une récursivité sur arbre | 7.1–7.4 : nœuds, feuilles, hauteur, niveau | 107–108 / 121–122 |
| Généraliser la question des arbres pairs | 7.8 : arbre divisible par k | 109 / 123 |
| Préparer les rotations et suppressions AVL | 7.19–7.22 : facteurs d’équilibre, rotations, insertions puis suppressions | 112–113 / 126–127 |
| Choisir un parcours de graphe | 8.8–8.9 : composantes connexes et distances | 128 / 142 |
| Commencer le backtracking par une décision | 9.1 : partition en deux sommes égales | 146 / 160 |
| Passer à un optimum | 9.11 : chemin avec un maximum de moutons | 149–150 / 163–164 |

Pour l’exercice 8.12, si tu l’utilises ensuite : l’absence de cycle **impair** caractérise un graphe biparti ; le PDF imprime « paire » par erreur. Les exercices plus étoilés viennent après ces bases, sans être déclarés hors programme.

## Compléments ciblés dans les sujets anciens

- **Janvier 2024, Q2, 7/20** : sommet le plus éloigné. Le cas non connexe est explicitement demandé ; lire la fin de la question en p. 2. À rapprocher des composantes et distances du syllabus.
- **Janvier 2022, Q3, 6/20** : taille d’une composante depuis une matrice d’adjacence.
- **Lot `202308`, Q2, 7/20**, puis **lot `20260113`, Q3, 10/30** : distinguer vérifier une couverture fournie et chercher une couverture minimum. L’année du premier lot est également incertaine.
- **Janvier 2024, Q1, 4/20** : inversion de liste en place, sans nouvelle allocation ni structure auxiliaire.
- **Août 2019, Q2, 12/40** : palindrome d’une liste doublement chaînée, sans mutation ni comparaisons redondantes.

Tous ces sujets sont dans le [dossier des examens](https://poesi.esi-bru.be/mod/folder/view.php?id=663), avec chemins et références dans `analyse-examens.csv`. Ils complètent le travail récent ; leurs barèmes ne se mélangent pas à ceux des sujets sur 30.

Roy-Warshall apparaît dans les anciens sujets 2018 et août 2022, mais n’a pas été retrouvé dans le syllabus actuel : réserver son entraînement détaillé à une confirmation du périmètre MSA. Les solutions anciennes de 2016 comportent des réponses décalées ; ne pas s’en servir comme référence automatique. Le correctif Java d’août 2022 est conservé pour lecture, sans autorisation d’exécution.

## Utiliser l’aide-mémoire

Préparer les exercices avec le [PDF 2026–2027](https://poesi.esi-bru.be/mod/resource/view.php?id=655). Justifier le choix des structures et les coûts avec ses opérations : parcourir les enfants ou les voisins a un coût, même si obtenir leur collection est une opération constante. Ne pas inventer d’accès direct au milieu d’une liste ou d’itération directe sur une pile/file.

Les [canevas simples](https://poesi.esi-bru.be/mod/resource/view.php?id=659) et [recto-verso](https://poesi.esi-bru.be/mod/resource/view.php?id=660) peuvent servir aux dessins AVL. Leur mise à disposition dans le cours ne prouve pas qu’un canevas personnel est autorisé à l’examen.
