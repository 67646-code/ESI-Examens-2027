# 3ALG3A — Algorithmique III

Collecte reprise à la demande de l’utilisateur le **1er décembre 2026**. **Analyse validée par l’utilisateur, qui confirme le cours MSA terminé.** Aucune exclusion particulière n’a été nommée. MSA observé pour C222 dans le suivi existant ; il figure parmi les auteurs du syllabus commun actuel et du lot d’examens nommé `20260113`. Aucun nouveau relevé d’horaire des enseignants n’a été effectué.

## Évaluation actuelle

L’[ECTS de l’activité 2026–2027](https://ects.esi-bru.be/online/cours/ac2627_3alg3a_3alg3a.html) annonce **un examen écrit pour 100 %**, en première comme en seconde session : sur papier, environ **3 heures**, sans ordinateur ni notes, à l’exception d’un aide-mémoire non annoté. L’activité compte 3 ECTS et 36 heures ; prérequis officiels : **1ALG1A et 2ALG2A**, sans corequis.

Le [cours Moodle](https://poesi.esi-bru.be/course/view.php?id=24) précise que l’aide-mémoire est **fourni vierge le jour de l’examen**. Le [PDF actuel](https://poesi.esi-bru.be/mod/resource/view.php?id=655), six pages, interdit d’y écrire quoi que ce soit, même son nom. L’ECTS le situe en fin de syllabus ; Moodle le distribue aussi séparément. Préparer cette version 2026–2027, sans supposer qu’une fiche personnelle est permise.

Le [calendrier janvier](https://poesi.esi-bru.be/calendar/view.php?view=month&time=1798758000), événement **1588**, affiche **vendredi 15 janvier 2027, 14 h–17 h**. C222 et MSA figurent dans l’événement commun à plusieurs groupes. Plusieurs salles sont listées : ce constat ne donne pas une salle individuelle. Horaire à revérifier avant l’épreuve.

## Corpus retenu et dates incertaines

Le [dossier des anciens examens](https://poesi.esi-bru.be/mod/folder/view.php?id=663) contient **13 PDF d’énoncés**, un PDF portant des solutions et un correctif Java de Q3 d’août 2022. Les treize énoncés représentent **10 lots**, après regroupement des séries A/B de trois lots. Le corrigé et le correctif ne créent pas de nouveaux sujets.

L’analyse principale porte sur les **trois lots nommés `202501`, `202508`, `20260113`**, soit six variantes A/B. Dans chaque paire, les Q2–Q4 sont identiques et Q1 varie par l’arbre et les valeurs. Une paire compte donc **une seule fois** par notion. Les sept autres lots sont consignés dans le [relevé par question](analyse-examens.csv), dans un corpus contextuel séparé : leur format et leurs interfaces sont plus anciens. Total : **46 blocs de questions relevés** dans les treize énoncés.

Les noms des fichiers ne suffisent pas à certifier les sessions :

| Lot selon le nom du fichier | En-tête imprimé | Version imprimée | Traitement |
|---|---|---|---|
| `202501`, A/B | Janvier 2024 | 16 décembre 2024 | Année de session à confirmer ; garder l’identifiant du lot |
| `202508`, A/B | Août 2025 | 18 août 2025 | Concordance nom/en-tête |
| `20260113`, A/B | Janvier 2025 | 14 décembre 2025 | Année de session à confirmer ; MSA coauteur |
| `202308` | 21 août 2022 | 7 juillet 2023 | Lot contextuel, année de session à confirmer |

Les indications de version suggèrent des en-têtes non actualisés, mais cette explication reste une **hypothèse**. Ne pas rebaptiser les PDF ni affirmer une date exacte. La version d’un document n’est pas sa date d’examen : le sujet du 9 janvier 2018 porte, par exemple, une version du 10 août 2019.

Les [deux documents du dossier « Examens blancs »](https://poesi.esi-bru.be/mod/folder/view.php?id=662) restent hors du corpus des vrais examens. Celui nommé `201605-sols` est une interrogation formative avec solutions ; ses points par question ne sont pas chiffrés. Celui nommé `201712` reprend explicitement des questions de **juin 2012**, avec solutions, dans un document de préparation versionné le 10 janvier 2018 : ne pas le compter comme un examen réel de décembre 2017.

Les cinq liens d’[interrogations anciennes NRI](https://poesi.esi-bru.be/mod/folder/view.php?id=661) sont inventoriés, sans téléchargement ni analyse. Ils restent secondaires face aux sujets communs et au lot citant MSA. Aucun résultat nominatif, chat ou forum n’a été consulté.

## Fréquences et points observés

Dénominateur : **trois lots réels distincts selon les fichiers**, A/B regroupées, avec les réserves de datation ci-dessus. Ces fréquences décrivent le corpus et **ne sont pas des probabilités pour janvier 2027**. Le découpage est identique dans les six variantes :

| Compétence | Présence | Points dans chaque variante | Part du sujet |
|---|---|---|---|
| Q1 : insertions/suppressions et rééquilibrage AVL | **3/3** | **4/30** | 13,33 % |
| Q2 : algorithme récursif sur un arbre général | **3/3** | **8/30** | 26,67 % |
| Q3 : backtracking d’optimisation | **3/3** | **10/30** | 33,33 % |
| Q4 : algorithme itératif et preuve par invariant | **3/3** | **8/30** | 26,67 % |
| **Total des quatre blocs** | | **30/30** | **100 %** |

Sources : [lot nommé janvier 2025, A](https://poesi.esi-bru.be/pluginfile.php/1216/mod_folder/content/0/ALG3_202501_a.pdf?forcedownload=1), [août 2025, A](https://poesi.esi-bru.be/pluginfile.php/1216/mod_folder/content/0/ALG3_202508_a.pdf?forcedownload=1), [lot nommé janvier 2026, A](https://poesi.esi-bru.be/pluginfile.php/1216/mod_folder/content/0/ALG3_20260113_a.pdf?forcedownload=1) ; variantes B également lues. Les figures AVL des trois séries A et le schéma de vertex cover du dernier lot ont été examinés visuellement. Les [fréquences détaillées](frequences-notions.csv) conservent le regroupement et les limites.

Q2 varie entre feuilles les plus profondes, nœuds à profondeur k et propriété « chaque nœud a un nombre pair d’enfants ». Les arbres ne sont **pas nécessairement binaires**. Q3 varie entre sac à dos, bin-packing et minimum vertex cover. Q4 porte sur des tableaux dans deux lots, puis sur deux listes doublement chaînées dans le dernier.

Le minimum vertex cover évalue aussi les graphes dans **1/3** lot récent. Ses 10 points font déjà partie de Q3 : ne pas les additionner une seconde fois. Aucun sous-barème code/preuve ou insertion/rotation n’est publié dans ces sujets. Ce barème ancien n’est pas une annonce du barème de janvier 2027.

## Priorités de préparation

P0–P3 décrit un ordre de travail proposé, à confirmer selon le cours effectivement donné par MSA.

| Niveau | Travail | Fondement et limites |
|---|---|---|
| P0 | Manipuler tableaux, listes, maillons, dictionnaires, piles/files avec les seules opérations autorisées ; rendre chaque coût visible | Moodle, aide-mémoire et syllabus chap. 2–3 ; prérequis des quatre blocs, sans points séparés attribués |
| P0 | Écrire un invariant précis, justifier initialisation, conservation et résultat à la sortie ; expliciter pourquoi la boucle termine | Q4 dans 3/3 lots, 8/30 ; syllabus chap. 5. Une boucle correcte sans preuve ne répond pas à toute la demande |
| P0 | Construire des fonctions récursives sur des arbres généraux : cas de base, parcours de tous les enfants, informations remontées ou transmises | Q2 dans 3/3 lots, 8/30 ; syllabus chap. 6–7 ; ne pas limiter le raisonnement aux fils gauche/droit |
| P0 | Modéliser le backtracking : état partiel, choix, acceptabilité, solution complète, restauration et conservation du meilleur résultat | Q3 dans 3/3 lots, 10/30 ; syllabus chap. 9. Distinguer une solution, toutes les solutions et une solution optimale |
| P0 | Tracer un AVL après chaque insertion/suppression et justifier absence de rotation ou rotation choisie | Q1 dans 3/3 lots, 4/30 ; syllabus §7.4–7.5. Le lot `20260113` demande les justifications sur les feuilles p. 3–5 ; respecter sa priorité au sous-arbre droit en cas de choix |
| P1 | Représentations des graphes, marquage, DFS/BFS, composantes et distances ; distinguer vérifier une couverture et en chercher une minimum | ECTS et syllabus chap. 8 ; ancien Q2 janvier 2024 et Q3 janvier 2022 ; vertex cover dans le lot récent citant MSA |
| P1 | Comparer les coûts, éviter les parcours inutiles et respecter les variantes destructives/non destructives | Acquis ECTS et consignes des sujets ; listes/piles dans plusieurs anciens lots. Aucun poids distinct n’est inventé |
| P1, à confirmer | Roy-Warshall et accessibilité par matrices | Explicitement évalué en 2018 et août 2022, mais le nom n’a pas été retrouvé dans le syllabus actuel. Vérifier avec MSA avant de lui consacrer une révision détaillée ; pas d’exclusion confirmée |
| P2 | Variantes plus exigeantes du syllabus : arbres de jeu, preuves de rotations, exercices étoilés après maîtrise des exercices sélectionnés | Supports actuels ; ordre pédagogique proposé, pas une déclaration de faible probabilité |
| P3 | Canevas d’arbres, exploration exhaustive des anciens groupes et outils animés | Aides matérielles et compléments ; n’ajoutent aucune occurrence d’examen |

Le syllabus 2026–2027 couvre complexité, structures de base, invariants, récursivité, arbres/AVL, graphes et backtracking. Les quatre familles récentes s’y retrouvent. Le format des anciens sujets sur 20 ou 40 points diffère du découpage récent sur 30 ; cela **ne prouve pas** à lui seul un changement de programme. Les supports communs restent pertinents même lorsqu’un autre enseignant les signe.

## Corrigés, anomalies et limites

- Le [fichier `ALG3_201608-sols.pdf`](https://poesi.esi-bru.be/pluginfile.php/1216/mod_folder/content/0/ALG3_201608-sols.pdf?forcedownload=1) contient des réponses, avec des discordances importantes : Q1 demande de compter les taches, mais le code fourni teste si deux cases appartiennent à une même tache ; Q2 décrit un héritage, mais le code compte des prénoms. Ne pas le traiter comme un corrigé complet fiable.
- Le [correctif Java d’août 2022, Q3](https://poesi.esi-bru.be/pluginfile.php/1216/mod_folder/content/0/ALG3_202208_Q3_correctif.java?forcedownload=1) montre une recherche par backtracking du chemin de dénivelé ascendant minimal. Lecture statique uniquement : aucun audit fonctionnel exhaustif, compilation ou lancement. Il ne corrige pas tout le sujet.
- Aucun corrigé des six variantes récentes n’a été trouvé dans le dossier inspecté. Les deux documents de préparation anciens contiennent des solutions, sans audit complet de leur exactitude.
- L’exemple bin-packing d’août 2025 annonce cinq objets mais énumère **six poids** ; l’affectation illustrée contient bien six positions. Conserver cette réserve en utilisant l’exercice.
- Dans le syllabus, exercice **8.12, p. imprimée 129 / PDF 143**, la caractérisation des graphes bipartis par absence de cycle « de longueur paire » est erronée : il faut lire **impaire**. Les autres définitions données dans l’exercice permettent de repérer la contradiction. L’original est conservé sans modification.

La syntaxe du pseudo-code est souple, mais doit rester claire, non ambiguë et ne masquer aucun coût. L’aide-mémoire avertit aussi qu’après suppression d’un maillon, ses accès successeur/prédécesseur renvoient le vide : point à prendre en compte pendant les exercices de listes. La complexité des opérations est celle du modèle du cours, pas celle supposée d’une bibliothèque Java.

## Collecte et validation restante

**22 fichiers bruts : 21 PDF et 1 Java, 8 400 767 octets.** Syllabus commun : 173 pages ; aide-mémoire : 6 pages. Sources, textes extraits, notices et inventaire SHA-256 sont conservés dans `collecte-locale/3ALG3A/`, exclu de Git. Les PDF sans texte des canevas ne sont pas considérés comme des téléchargements vides.

Les deux ressources HTML DFS/BFS et « Aire des tâches » ont été identifiées par lecture HTTP via le contexte Playwright, sans exécuter leurs scripts ni charger leurs dépendances. Les liens GitLab et la démonstration AVL sont seulement repérés. Aucun programme, démonstration interactive, test ou benchmark des cours n’a été exécuté. Aucune publication.

L’utilisateur confirme le **1er décembre 2026** que le cours MSA est terminé et valide l’analyse. Il ne nomme aucune exclusion particulière ; le statut précis de Roy-Warshall reste non confirmé, sans bloquer la poursuite. Ne pas redemander si le cours est terminé. Passage à **3DON2A — Bases de données II** autorisé dans le rythme convenu.
