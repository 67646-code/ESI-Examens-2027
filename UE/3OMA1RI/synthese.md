# 3OMA1RI — Outils mathématiques appliqués

**Analyse validée par l’utilisateur le 1er décembre 2026 : il reste le dernier TD, et les modalités sont identiques à la fiche ECTS.** Le TD restant n’a pas été identifié plus précisément par l’utilisateur. BSC a été observé au laboratoire de C222 ; le calendrier actuel associe également BSC à C222. Les supports communs signés CLG et les deux scripts du dossier BSC sont retenus. Les ressources d’autres enseignants restent secondaires.

## Code, calendrier et modalités

Le [cours Moodle](https://poesi.esi-bru.be/course/view.php?id=32), la [grille ECTS 2026–2027](https://ects.esi-bru.be/online/grilles/ac2627_ttsr.html) et l’[UE ECTS](https://ects.esi-bru.be/online/cours/ac2627_3oma1ri.html) utilisent **3OMA1RI**, au Q3 pour les orientations réseaux et industrielle. Le [calendrier](https://poesi.esi-bru.be/calendar/view.php?view=month&time=1798758000), événement **1592**, affiche **3OMA1R — jeudi 21 janvier 2027, 9 h–18 h, BSC, C222, salle 502**.

Le rapprochement de cet événement avec le cours préparé repose sur la matière, BSC et C222 ; la différence de code est conservée. La plage est collective : **aucune durée ou heure individuelle n’est établie** par cet événement.

L’[introduction actuelle](https://poesi.esi-bru.be/mod/resource/view.php?id=1431), 2026–2027, p. 3, annonce **un examen oral portant sur le cours et les laboratoires**. Elle précise que les transparents ne contiennent pas toutes les explications ni tous les correctifs : les notes prises en classe restent utiles pour l’étude, sans que cela prouve leur autorisation pendant l’examen.

La [fiche ECTS d’activité](https://ects.esi-bru.be/online/cours/ac2627_3oma1ri_3oma1ri.html), également liée depuis Moodle, annonce 2 ECTS, 24 h, 12 h de théorie et 12 h de laboratoire, sans prérequis ni corequis officiel. Ses détails d’évaluation demandent des réserves :

| Mention de la fiche | Limite |
|---|---|
| Bloc 1 / quadrimestre 1 | Incohérent avec le code et l’UE Q3 de la grille actuelle |
| Première session « Juin », seconde « Septembre » | Ne décrit pas correctement à elle seule le calendrier de janvier observé |
| Oral + machine : **33/100 théorie + 66/100 laboratoire** | Total **99/100**, pas 100 ; ne pas normaliser ou inventer le point restant |

Le lien Moodle pointe bien vers l’activité `ac2627` ; ces incohérences ne proviennent donc pas du choix d’une fiche d’une autre année. **L’utilisateur confirme des modalités identiques à cette fiche : oral + machine, 33/100 théorie et 66/100 laboratoire, conservés sans normalisation.** Le total de 99/100 et les mentions calendaires incohérentes restent signalés. Les documents autorisés ne sont pas précisés par cette fiche ; aucune autorisation n’est déduite. Aucun barème par chapitre n’a été trouvé.

## Précision officielle de CLG — annonce du 3 novembre

L'[annonce « Au sujet des TDs »](https://poesi.esi-bru.be/mod/forum/discuss.php?d=83#p89), retrouvée dans Gmail HE2B le 1er décembre, confirme explicitement janvier et seconde session, avec **deux questions tirées au hasard** : théorie du cours et des labos (33/100), exercices Python (66/100). Le dépôt Python attribué doit être alimenté avec les codes des cours, labos et exercices. Comprendre et expliquer les codes est indispensable. Le total 99/100 reste inchangé ; ni une autorisation générale de notes ni l'accès Internet ne sont établis.

## Corpus et limites statistiques

**Aucun ancien sujet ou corrigé d’examen identifié** dans la page du cours et les inventaires de dossiers inspectés. `analyse-examens.csv` contient seulement l’en-tête ; les fréquences sont **non calculables**, pas 0 %. Les TD, codes et annotations ne sont pas assimilés à des examens passés.

La préparation repose sur :

- le [dernier cours complet annoté](https://poesi.esi-bru.be/mod/resource/view.php?id=1891), **127 pages**, 2026–2027 ; son nom contient `17102026`, indication de version plutôt que date d’examen ;
- une variante complète sans annotations, également 127 pages, et l’inventaire des autres versions ;
- **TD1 Python/calcul numérique**, version 23 octobre 2026, 12 pages ;
- **TD2 RC et filtrage**, version 8 novembre 2026, 14 pages, avec variante annotée ;
- **TD3 RL/RLC et filtrage**, version 22 novembre 2026, 11 pages ;
- **TD4 Fourier**, version 29 novembre 2026, 15 pages ;
- les codes communs et BSC, lus statiquement de façon ciblée, ainsi que l’image fournie pour Fourier 2D.

Les dossiers CLG/NRI ont seulement été inventoriés : un fichier Python et un ZIP TD1, non téléchargés. La page « Questions CLG » est repérée mais non ouverte ; elle n’est ni attribuée à BSC ni présentée comme une banque d’anciens examens. Aucun forum parcouru directement lors de la collecte initiale ; annonce CLG retrouvée ensuite par Gmail. Aucun résultat ou travail d’autre étudiant consulté.

## Priorités de préparation

P0–P3 décrit un ordre de travail **provisoire**, fondé sur les acquis ECTS, l’introduction et les TD actuels. Sans ancien sujet, aucune priorité ne représente une fréquence historique, une probabilité ou une part de points.

| Niveau | Compétence à préparer | Sources et utilité |
|---|---|---|
| P0 | Relier modèle mathématique, paramètres, code Python et interprétation du résultat | Acquis ECTS et ensemble des TD ; préparer une explication, pas seulement la reproduction d’une courbe |
| P0 | Trigonométrie, dérivation/intégration, nombres complexes, module/argument et forme exponentielle | Cours p. 1–66 ; prérequis pédagogiques aux circuits et transformées, sans prérequis administratif ajouté |
| P0 | Calcul vectorisé, échantillonnage, tableaux, tracés lisibles et rôle de NumPy/SciPy/Matplotlib | TD1 ; éviter de confondre pas, nombre de points, dimensions et unités |
| P0 | Établir et résoudre l’équation RC/RL, appliquer la condition initiale, distinguer transitoire et régime forcé | TD2 p. 2–9 ; TD3 p. 2–3 ; scripts BSC. TD3 p. 2 demande explicitement de savoir démontrer les solutions vues en classe |
| P0 | Fonction de transfert, module/phase, Bode et coupure ; résonance, bande passante et qualité RLC | TD2 p. 10–14 ; TD3 p. 4–10 ; savoir justifier et interpréter les calculs |
| P0 | Séries de Fourier, harmoniques et reconstruction ; FFT/inverse et lien entre temps et fréquence | Cours p. 67–87 ; TD4 §2–3 ; paramètres et normalisations du code à expliquer |
| P1 | Fourier 2D, filtrage d’image et convolution ; interpréter un masque et un spectre | Cours p. 88–110 ; TD4 p. 8–15 ; pas d’exclusion déduite d’un périmètre historique absent |
| P1 | Transformée de Laplace, dérivée et conditions initiales, retour à la solution temporelle | Introduction et cours p. 111–127 ; matière théorique explicite même sans TD distinct nommé Laplace |
| P1 | Résolution de systèmes, valeurs/vecteurs propres et intégration numérique | TD1 ex. 11–13 ; savoir relier le résultat numérique à une vérification mathématique |
| P2 | Variantes supplémentaires de signaux/images et anciens états de supports | Après les exercices représentatifs ; les copies et variantes ne sont pas de nouvelles notions évaluées |
| P3 | Rejouer toutes les démonstrations et explorer les ressources d’autres groupes | Pas nécessaire pour cette collecte ; aucune simulation autorisée ou effectuée |

## Exercices représentatifs et préparation orale

La [sélection d’entraînement](entrainement.md) propose un parcours : bases numériques du TD1, mise en équation et interprétation RC, résonance/Bode RLC, décomposition-reconstruction Fourier, puis Laplace et filtrage d’image. Pour chaque thème, préparer à la fois le raisonnement mathématique, les lignes de code correspondantes et le sens des paramètres. Les exercices restent à réaliser ultérieurement ; aucune réussite n’est revendiquée.

Le TD3 p. 2 indique explicitement que la solution de l’équation RL est démontrée en classe et doit être connue, en renvoyant aux autres TD 2, 3 et 4. Ce constat justifie de préparer les démonstrations, sans inventer une liste exhaustive de questions orales.

Les planches de cours Fourier, les schémas RC/RL et le passage TD4 sur translation/convolution ont été examinés visuellement. Certaines tables et annotations sont des images : ne pas se fier à une extraction de texte vide ou désordonnée pour recopier une formule.

## Réserves sur les sources

- **Conventions Fourier :** le cours p. 70 définit ici `a0` comme la moyenne sur une période. Garder la convention du support utilisé et ne pas ajouter automatiquement un facteur 1/2 venant d’un autre cours. Les calculs en fréquence `f` et en pulsation `ω` doivent également rester cohérents.
- **TD4 ex. 9, p. 14 :** la formule d’« invariance de la transformée de Fourier par translation » est trop générale. Une translation introduit une phase dans la transformée ; l’invariance du module dans le cadre approprié ne signifie pas que la transformée complexe entière est inchangée. Clarification à garder lors de l’explication de cet exercice, sans modifier l’original.
- **Script `RC2Freq.py` :** il affecte `A2 = 0.2`, puis `A2 = 0.0` : dans la version fournie, la seconde composante est annulée malgré le titre « deux fréquences ». C’est un constat de lecture, pas un résultat de simulation ni une correction appliquée au fichier.
- Les variantes annotées peuvent compléter les explications, mais ne sont pas des corrigés d’examen et n’ont pas fait l’objet d’un audit exhaustif. Les modifications de versions ne prouvent pas à elles seules un changement de programme.

Les scripts importent notamment NumPy, SciPy, Matplotlib et, pour certaines images, OpenCV (`cv2`). Ces imports sont relevés comme dépendances du code fourni, **sans installation, importation ou vérification d’exécution**. Les commandes de tracé, d’enregistrement d’image et d’animation n’ont pas été lancées.

## Collecte et validation

**37 fichiers : 8 PDF, 27 Python et 2 TIFF, 41 471 584 octets.** L’inventaire distingue **30 empreintes SHA-256** : six groupes de doublons stricts sont conservés avec leurs différentes provenances. Les variantes des supports annotés non sélectionnées restent inventoriées, sans téléchargement exhaustif de tous leurs états.

Les originaux, extractions, inventaires et notices sont dans `collecte-locale/3OMA1RI/`, exclu de Git. Aucun code de cours, simulation, test ou benchmark exécuté, aucun programme modifié, aucun contenu publié.

L’utilisateur confirme le **1er décembre 2026** qu’il reste le dernier TD, que les modalités sont identiques à la fiche ECTS, et valide l’analyse. Ces confirmations sont acquises. Ne pas déduire qu’un TD déjà publié a été réalisé en classe, ni une exclusion ou une autorisation de documentation non nommée. Passage à **3PHA1R — Physique appliquée** dans le rythme convenu.
