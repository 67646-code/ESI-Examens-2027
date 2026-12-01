# Outils mathématiques appliqués — Sélection d’entraînement

Exercices et questions de préparation proposés à partir du cours et des TD, **pas d’anciens sujets**. Aucun exercice résolu ici. Aucun script, simulation, test ou benchmark exécuté ; les modifications suggérées restent du travail à réaliser ultérieurement dans un cadre autorisé.

L’utilisateur confirme des modalités identiques à la fiche ECTS : **oral + machine, 33/100 théorie et 66/100 laboratoire**, sans normaliser le total publié de 99/100. Il reste le dernier TD ; le fait qu’un TD soit déjà publié ne signifie pas qu’il a été réalisé en classe. Les documents autorisés ne sont pas précisés dans les sources. Les références de pages ci-dessous concernent les PDF locaux retenus.

D'après [CLG, 3 novembre](https://poesi.esi-bru.be/mod/forum/discuss.php?d=83#p89), les deux questions sont tirées au hasard : une de théorie cours/labos (33/100) et une sur les exercices Python (66/100). Alimenter le dépôt Python attribué ; être capable d'expliquer chaque exercice sans se contenter de reproduire le code. Entraînement proposé : tirages au sort simulés de questions orales et d'exercices, sans exécution par l'agent sans autorisation.

## Relier calcul, code et interprétation

Pour chaque exercice, préparer cinq éléments : les données et leurs unités, les hypothèses, le raisonnement mathématique, le rôle des lignes de code et le résultat qualitatif attendu. Expliquer comment on pourrait vérifier le résultat sans prendre l’affichage d’une courbe pour une preuve.

## 1. Bases et calcul numérique

Source : [TD1](https://poesi.esi-bru.be/mod/resource/view.php?id=1949), version 23 octobre 2026.

| Sélection | Pages | Travail à préparer |
|---|---|---|
| Ex. 2–4 | 3–4 | Comparer `arange`/`linspace`, décrire formes et indices de tableaux, expliquer une formule vectorisée sans boucle |
| Ex. 5–8 | 4–6 | Définir période/amplitude d’un signal, représenter plusieurs courbes et expliquer somme/produit de sinus |
| Ex. 11–12 | 9 | Système linéaire et intégration numérique ; relier les résultats attendus aux équations de départ |
| Ex. 13 | 10–11 | Enchaîner création du tableau, calcul, tracé et calcul numérique pour une fonction donnée |
| Ex. 14 | 11 | Lire le signal synthétique et le bruit, expliquer le passage du tracé temporel au spectre ; aucun tirage aléatoire ni programme lancé ici |

Si les bases mathématiques bloquent, reprendre dans le [cours complet](https://poesi.esi-bru.be/mod/resource/view.php?id=1891) : trigonométrie p. 1–9, dérivées p. 10–18, intégrales p. 19–39 et complexes p. 40–66. Commencer notamment par les exercices p. 9, 18 et 36–39 ; ne pas recopier une table mathématique depuis le texte extrait sans vérifier le PDF.

## 2. RC, RL et filtrage

Sources : [TD2](https://poesi.esi-bru.be/mod/folder/view.php?id=1950), p. 2–14, et [dossier BSC](https://poesi.esi-bru.be/mod/folder/view.php?id=2018).

1. Repartir du schéma RC et retrouver l’équation, puis la solution de charge/décharge avec sa condition initiale. Expliquer la constante de temps et l’allure qualitative de la courbe. Préparer les questions « atteindre 99 % » et « descendre à 1 % », p. 3–4, sans donner ici leurs réponses.
2. Pour l’entrée sinusoïdale, distinguer solution transitoire et solution forcée ; relier la solution mathématique aux lignes de `solutionforcee.py` de BSC.
3. Comparer les deux valeurs de résistance dans `charge-decharge.py` de BSC : expliquer ce qui change dans les paramètres et ce qu’on s’attend à observer, sans exécuter le fichier.
4. Préparer la dérivation et la lecture du gain/de la phase d’un passe-bas et d’un passe-haut, TD2 p. 10–14. Distinguer fréquence et pulsation, rapport d’amplitudes et décibels.
5. Lire `RC2Freq.py` : repérer les deux affectations de `A2`, puis expliquer leur conséquence et ce qu’il faudrait examiner pour comparer deux composantes non nulles. Le fichier original n’a pas été modifié.

Questions orales proposées : pourquoi cette condition initiale ; que représente chaque paramètre ; quel changement physique suit une variation de R ou C ; quelle partie du code correspond à la fonction de transfert ? Ce sont des suggestions pédagogiques, pas des questions historiquement mesurées.

## 3. RLC : résonance et Bode

Source : [TD3](https://poesi.esi-bru.be/mod/folder/view.php?id=2092), version 22 novembre 2026.

- **P. 2–3 :** reprendre le circuit RL, l’équation et la démonstration de la solution. Le support demande explicitement de savoir la faire.
- **P. 4–9 :** relier les impédances complexes, le choix de la tension de sortie et la fonction de transfert au type de filtre.
- **P. 10, exercices 1 et 3 :** résonance, facteur de qualité, fonction de transfert et bande passante ; présenter les étapes et les unités.
- **P. 10, exercices 2 et 4 :** interpréter un cas limite et lire les fréquences de coupure ; expliquer le sens du niveau −3 dB.

Relire ensuite un des scripts `RLC1.py` à `RLC4.py` : identifier les paramètres, la grille de fréquences, les formules et les axes. Aucun de ces scripts n’a été lancé et aucune courbe simulée n’est présentée comme vérifiée.

## 4. Fourier : analyser et reconstruire

Source : [TD4](https://poesi.esi-bru.be/mod/folder/view.php?id=2126), version 29 novembre 2026, et cours p. 67–110.

| Sélection | Pages TD4 | Travail à préparer |
|---|---|---|
| Signal carré et coefficients | 2–3 | Expliquer période, fondamentale, harmoniques, symétrie et coefficients ; annoncer la convention choisie pour la composante moyenne |
| Ex. 1–3 | 7 | Préparer la décomposition et la reconstruction d’un créneau, d’un signal composé puis d’un autre signal ; relier les sommes aux tableaux du code |
| Fonction porte et sa transformée | 7–9 | Comparer ce que représentent le calcul analytique et la FFT ; expliquer l’échantillonnage, les axes et le facteur de normalisation du code |
| Ex. 4–8 | 14 | Interpréter la fréquence d’une image synthétique puis le passage Fourier/inverse sur une image en niveaux de gris |
| Ex. 9–10 | 14–15 | Distinguer translation, phase et module ; expliquer le filtrage passe-bas et le lien convolution/multiplication |

Attention à la formulation de l’exercice 9 : une translation peut conserver le module du spectre dans le cadre adéquat tout en changeant sa phase ; elle ne laisse pas généralement toute la transformée complexe inchangée. Les originaux et leurs conventions sont conservés.

Les scripts des dossiers Fourier et TD4 se recouvrent parfois exactement : choisir une provenance pour travailler, sans compter les copies comme de nouvelles compétences ni de nouveaux sujets d’examen.

## 5. Laplace et équations différentielles

Source : [cours complet](https://poesi.esi-bru.be/mod/resource/view.php?id=1891), p. 111–127.

Préparer la définition et l’intérêt de Laplace, la transformée d’une dérivée avec les conditions initiales, le passage à l’équation transformée et le retour à la solution temporelle. Reprendre l’application développée p. 121–127 : être capable d’expliquer chaque étape puis le sens de la solution. Aucun TD distinct intitulé Laplace n’a été retrouvé ; sa présence au cours et dans l’introduction maintient ce thème dans les révisions.

## Conditions de préparation

Les exemples comprennent des écritures de fichiers et des affichages/animations, et certains scripts d’image importent `cv2`. Leur lecture ne vaut pas autorisation de les exécuter ou d’installer des dépendances. Les seules vérifications de cette collecte portent sur les documents, les références et les inventaires.

Calendrier : **21 janvier 2027, plage collective 9 h–18 h, salle 502, BSC/C222**, sans créneau individuel établi. Le code `3OMA1R` du calendrier est rapproché du cours `3OMA1RI` par la matière, le groupe et l’enseignant ; garder la différence de libellé et confirmer les modalités précises avec les informations réellement annoncées.
