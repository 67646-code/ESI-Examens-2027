# Techniques réseaux — Sélection d'entraînement

Travail documentaire uniquement : aucune simulation, manipulation hardware, évaluation NetAcad ou commande réseau exécutée. Les exercices ci-dessous restent à réaliser ultérieurement ; aucune réussite n'est revendiquée.

## Théorie : commencer par les anciens sujets

1. **STP janvier 2026, Q3**, puis **STP août 2026, Q5**. Les figures sont en PDF 2 et les grilles en PDF 8 de chaque sujet. Faire les élections et justifications sur une copie du schéma avant de consulter la solution. Comparer les coûts, identifiants et ports sans supposer que la topologie est identique. Le barème est 1 + 3 + 3 + 1 sur les quatre étapes.
2. **Janvier Q1–2** : expliquer broadcast L2/L3 et router-on-a-stick ; relier la réponse aux deux côtés de la liaison et aux sous-interfaces. **Août Q1** : compléter avec le tag et la trame 802.1Q.
3. **Janvier Q4** : DHCPv4 et relais. **Août Q3** : SLAAC avec DHCPv6 sans état ; cette question précise qu'aucune commande IOS n'est demandée. Préparer l'explication des échanges et paramètres.
4. **Janvier Q5**, puis **août Q2 et Q4** : HSRP, EtherChannel et sécurité MAC. Répondre aux consignes exactes, puis comparer aux critères de la grille sans confondre les points d'une question avec ceux d'un thème entier du programme.

Sources : [janvier 2026](https://poesi.esi-bru.be/mod/resource/view.php?id=301), [août 2026](https://poesi.esi-bru.be/mod/resource/view.php?id=300). Les solutions sont déjà intégrées aux fichiers ; ne les consulter qu'après une tentative personnelle lors de l'étude.

## Pratique : exercices lisibles sans lancer Packet Tracer

Les fichiers suivants disposent d'un PDF d'énoncé retenu localement et d'un PKA correspondant. Les liens renvoient aux activités Moodle ou aux dossiers qui contiennent les PDF ; aucun fichier PKA n'a été démarré.

| Besoin | Activité / source | Travail à préparer sur papier |
|---|---|---|
| Consolider CCNA1 et IOS | [Rappels](https://poesi.esi-bru.be/mod/resource/view.php?id=1449), [basic router settings](https://poesi.esi-bru.be/mod/resource/view.php?id=1564), [17.8.2 intégration](https://poesi.esi-bru.be/mod/resource/view.php?id=1565) | Lire topologie et plan d'adressage ; attribuer le rôle de chaque interface et repérer ce qui doit être configuré ou observé |
| VLAN/trunks | Activités [3.3.12](https://poesi.esi-bru.be/mod/resource/view.php?id=1644), [3.4.6](https://poesi.esi-bru.be/mod/resource/view.php?id=1645), [3.6.1](https://poesi.esi-bru.be/mod/resource/view.php?id=1646) et [hardware 3.6.2](https://poesi.esi-bru.be/mod/resource/view.php?id=1803) | Déduire VLAN, affectations de ports, trunks et observations de vérification attendues |
| Inter-VLAN et dépannage | [4.2.7](https://poesi.esi-bru.be/mod/resource/view.php?id=1706), [4.4.8](https://poesi.esi-bru.be/mod/resource/view.php?id=1707), [4.5.1](https://poesi.esi-bru.be/mod/resource/view.php?id=1708) | Tracer un trajet inter-VLAN ; lister les prérequis ; justifier l'ordre du diagnostic |
| STP | [5.1.9](https://poesi.esi-bru.be/mod/resource/view.php?id=1807) | Relier la prévention des boucles et la convergence aux rôles de ports calculés dans les anciens sujets |
| EtherChannel | [6.2.4](https://poesi.esi-bru.be/mod/resource/view.php?id=1808), [6.3.4](https://poesi.esi-bru.be/mod/resource/view.php?id=1809), [hardware 6.4.2](https://poesi.esi-bru.be/mod/resource/view.php?id=1805) | Déterminer les modes compatibles et les incohérences à chercher avant une mise en service |
| DHCPv4 | [7.2.10](https://poesi.esi-bru.be/mod/resource/view.php?id=1811), [7.4.1](https://poesi.esi-bru.be/mod/resource/view.php?id=1812) | Distinguer serveur, client et relais ; préparer exclusions/plages/options selon l'énoncé |
| HSRP | [9.3.3](https://poesi.esi-bru.be/mod/resource/view.php?id=1813) | Identifier passerelle virtuelle, actif/secours et effet attendu d'une panne, sans provoquer de panne |
| Sécurité des switches | [11.1.10](https://poesi.esi-bru.be/mod/resource/view.php?id=1815), [11.6.1](https://poesi.esi-bru.be/mod/resource/view.php?id=1816) | Expliquer port security, ports inutilisés, protections STP et DHCP snooping selon l'activité |

Les PDF français correspondants sont dans le [dossier CCNA1](https://poesi.esi-bru.be/mod/folder/view.php?id=292) pour 17.8.2 et le [dossier CCNA2](https://poesi.esi-bru.be/mod/folder/view.php?id=293) pour les quatorze autres. L'inventaire local précise chaque paire. Certaines étiquettes Moodle affichent un numéro différent du nom du fichier : utiliser le titre réel de l'énoncé et l'identifiant de ressource.

## Points restant à couvrir

- Les trois anciens pratiques sont téléchargés, mais leurs énoncés internes n'ont pas été lus : ne pas les présenter comme des exercices analysés ou corrigés.
- SLAAC/DHCPv6 et WLAN sont présents dans le cours/ECTS même si les laboratoires explicitement sélectionnés ne couvrent pas encore tout ce périmètre.
- Ne pas lancer les checkpoints pour préparer cette collecte. Ils contribuent au contrôle continu et leur date butoir est distincte de l'examen de janvier.
- Pour toute future exécution par l'agent : obtenir l'autorisation préalable, puis respecter l'environnement et les consignes hardware du cours. Aucune installation de Packet Tracer n'a été effectuée.

Les conditions actuelles de session sont sans notes ni Internet : lors d'un futur entraînement autorisé, travailler les raisonnements et commandes sans dépendre d'une fiche personnelle, avec uniquement l'aide de Packet Tracer pour la partie pratique.

État à la passation du 1er décembre : cours PBT/ABE terminé selon l’utilisateur ; analyse théorique validée ; aucune version PDF/texte des anciens pratiques disponible auprès de l’utilisateur. Collecte arrêtée à sa demande.
