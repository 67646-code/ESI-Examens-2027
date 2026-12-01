# 3TRE1RI — Techniques réseaux I / CCNA2 SRWE

Analyse théorique validée par l’utilisateur le 1er décembre 2026, avec pratique explicitement à compléter. PBT observé en théorie, ABE au laboratoire de C222. Les slides sont signés PBT ; les autres ressources retenues sont communes. **Deux sujets théoriques analysés ; trois sujets pratiques collectés mais encore non analysés.**

## Évaluation actuelle

L'[ECTS 2026–2027](https://ects.esi-bru.be/online/cours/ac2627_3tre1ri_3tre1ri.html) indique 4 ECTS, 24 h de théorie, 24 h de laboratoire, sans prérequis ni corequis officiel. Les [modalités détaillées](https://poesi.esi-bru.be/pluginfile.php/815/mod_label/intro/evaluation-2026-2027.pdf), version 2026–2027, sont annoncées sur Moodle comme version du 15 octobre 2026.

| Première session | Part de la note finale |
|---|---|
| Checkpoints NetAcad | 5 % |
| Final NetAcad Packet Tracer | 5 % |
| Final NetAcad théorie | 5 % |
| Manipulations hardware | 25 % |
| **Total contrôle continu** | **40 %** |
| Théorie en session | 30 % |
| Pratique sur machine en session | 30 % |

Les quatre lignes du continu composent les 40 %, elles ne s'y ajoutent pas. En seconde session : théorie 50 %, pratique 50 %, sans reprise du contrôle continu. Les finaux NetAcad hors session sont distincts des examens de l'UE en janvier.

**Finals NetAcad de décembre (distincts de janvier)** : [PBT, 1er décembre](https://poesi.esi-bru.be/mod/forum/discuss.php?d=132#p138) confirme le final théorique pendant le labo de la semaine du 30 novembre et l'activité Packet Tracer finale pendant le labo de la semaine du 7 décembre, uniquement à l'école. Ne pas lancer les finals à domicile ; le blanc Practice est autorisé pour s'entraîner. [AWA, 29 novembre](https://poesi.esi-bru.be/mod/forum/discuss.php?d=128#p134) rappelle que l'enquête de fin de cours débloque le final théorique. Jour individuel du final pratique non établi ; objectif personnel : être prêt le 8 décembre.

En session : **sans Internet et sans notes**. Matériel d'écriture pour la théorie ; uniquement l'aide de Packet Tracer pour la pratique. Le document autorise aussi latte et fluide correcteur dans sa précision sur le matériel d'écriture. Ces conditions sont documentées, pas déduites des consignes Windows.

[Calendrier](https://poesi.esi-bru.be/calendar/view.php?view=month&time=1798758000), événement 1593 : **mardi 12 janvier 2027, 13 h 45–16 h 45**. Les sujets théoriques 2026 indiquent trois heures pour l'ensemble théorie + pratique, à répartir par l'étudiant. Horaire actuel à revérifier avant l'épreuve.

## Corpus et comparabilité

- [Théorie janvier 2026](https://poesi.esi-bru.be/mod/resource/view.php?id=301) et [théorie août 2026](https://poesi.esi-bru.be/mod/resource/view.php?id=300) : énoncés, barèmes sur 20, éléments de solution et grille détaillée. Les schémas et grilles, sous forme d'images, ont été examinés visuellement.
- [Pratique janvier 2025](https://poesi.esi-bru.be/mod/resource/view.php?id=298), [août 2025](https://poesi.esi-bru.be/mod/resource/view.php?id=299), [janvier 2026](https://poesi.esi-bru.be/mod/resource/view.php?id=297) : fichiers `.pka` téléchargés. Leur contenu n'est pas assimilé à un énoncé lu ; aucun lecteur Packet Tracer n'a été trouvé dans les emplacements vérifiés. Aucune simulation lancée et aucun décodage de format développé.
- Les [slides actuellement publiés](https://poesi.esi-bru.be/mod/resource/view.php?id=291) comportent 392 pages ; Moodle les désigne comme version 2025–2026. Les notions des deux théories 2026 s'y retrouvent. Cela permet une comparaison thématique, sans garantir l'identité du programme de janvier 2027.
- Les dossiers CCNA1/CCNA2 ont été inventoriés : 209 et 186 liens de fichiers. Quinze PDF d'activités correspondant aux laboratoires sélectionnés ont été retenus, en français quand disponibles. Les variantes et doublons linguistiques ne constituent pas des examens supplémentaires.

NetAcad renvoie à une page de connexion dans la session Playwright actuelle. Aucun contenu de cours NetAcad, checkpoint, résultat ou donnée d'autre étudiant n'y a été récupéré. Les activités disponibles sur Moodle permettent déjà de sélectionner des exercices sans démarrer Packet Tracer.

## Fréquences et pondérations observées

Dénominateur : **deux anciens examens théoriques de 2026**. Un sujet compte au plus une fois par notion. Les pourcentages ci-dessous décrivent ce corpus ; ce ne sont pas des probabilités pour janvier. Les trois pratiques non lues sont exclues du calcul, et leur absence d'analyse ne vaut pas absence d'une notion.

| Notion ou famille explicitement évaluée | Présence | Janvier, sur 20 | Août, sur 20 |
|---|---|---|---|
| STP : topologie, élections et ports | **2/2 (100 %)** | **8 (40 %)**, Q3 | **8 (40 %)**, Q5 |
| VLAN / 802.1Q / routage inter-VLAN, famille regroupée | **2/2 (100 %)** | 3 (15 %), Q2 : router-on-a-stick | 3 (15 %), Q1 : tag/trame |
| Adressage dynamique DHCP/SLAAC, famille regroupée | **2/2 (100 %)** | 3 (15 %), Q4 : DHCPv4/relais | 4 (20 %), Q3 : SLAAC/DHCPv6 |
| Broadcast L2/L3 | 1/2 (50 %) | 3, Q1 | Aucune question dédiée |
| FHRP/HSRP | 1/2 (50 %) | 3, Q5 | Aucune question dédiée |
| EtherChannel | 1/2 (50 %) | Aucune question dédiée | 2, Q2 |
| Sécurité MAC / port security | 1/2 (50 %) | Aucune question dédiée | 3, Q4 |
| **Total des blocs distincts** | | **20** | **20** |

DHCPv4 et SLAAC/DHCPv6, pris séparément, apparaissent chacun dans **1/2** sujet. EtherChannel est mentionné comme exclu des liens du schéma STP de janvier : cette mention de contexte n'est pas comptée comme une question EtherChannel évaluée.

La grille STP attribue, dans **chacun** des sujets : **1 point à l'élection du root bridge, 3 aux root ports, 3 aux designated ports, 1 au blocage des ports**. L'entraînement doit donc expliciter les comparaisons et les raisons de chaque choix, pas seulement désigner le commutateur racine.

WLAN, ACL, NAT et routage dynamique n'ont pas de question dédiée dans ces deux théories ; cela ne les exclut ni de la pratique ni du programme. Les [données par question](analyse-examens.csv) reprennent aussi les sous-barèmes publiés. Le [tableau des fréquences](frequences-notions.csv) distingue les familles de leurs sous-notions et garde la pratique non calculable.

## Priorités proposées

| Niveau | Compétence à préparer | Justification |
|---|---|---|
| P0 | Résoudre un schéma STP en quatre étapes et justifier chaque rôle/état de port | 2/2 théories, 8/20 chacune ; slides PDF 75 et suivantes ; activité 5.1.9 |
| P0 | VLAN, trunks 802.1Q et router-on-a-stick ; expliquer le trajet et repérer une incohérence | Famille 2/2 ; laboratoires VLAN/inter-VLAN ; préalable à plusieurs activités pratiques |
| P0 | DHCPv4/relais et SLAAC/DHCPv6 : messages, rôles, paramètres et différences entre méthodes | Famille 2/2, sous-thèmes distincts ; slides modules 7–8 et activités DHCPv4 |
| P0 | Configuration de base, adressage IPv4/IPv6, lecture des sorties IOS et diagnostic LAN | Acquis ECTS et laboratoire de rappels ; prérequis des exercices. Fréquence dans les anciens pratiques inconnue |
| P1 | EtherChannel : protocoles, modes, compatibilités et diagnostic | Août Q2, 2/20 ; activités 6.2.4/6.3.4 et hardware 6.4.2 |
| P1 | FHRP/HSRP : passerelle virtuelle, actif/secours et paramètres | Janvier Q5, 3/20 ; activité 9.3.3 |
| P1 | Sécurité des switches : table MAC, port security, sécurisation des ports et protections des laboratoires | Août Q4, 3/20 ; activités 11.1.10 et 11.6.1 |
| P1 | Broadcast, couches L2/L3 et sous-réseaux | Janvier Q1, 3/20 ; prérequis VLAN et relais |
| P1 | WLAN : concepts, conception et configuration | Présent dans les contenus ECTS et slides modules 12–13 ; pas de question dédiée dans les deux théories, pratique non analysée |
| P1, périmètre à confirmer | ACL, NAT, routage statique/dynamique selon la matière réellement vue | Mentionnés dans les objectifs ECTS ; ne pas inventer le détail à préparer à partir des seuls anciens sujets |
| P2 | Variantes de topologies et activités complémentaires après maîtrise des exercices sélectionnés | Approfondissement proposé ; petits corpus et pratique manquante empêchent de conclure à une faible importance réelle |
| P3 | Parcours exhaustif de toutes les variantes bilingues des dossiers CCNA | Dossiers très larges ; sélectionner selon les lacunes et le cours effectif plutôt que compter les fichiers |

## Prérequis et changements de programme

Sans prérequis administratif, la préparation exige néanmoins les acquis CCNA1 : couches OSI, distinction IP/MAC, adressage et sous-réseaux IPv4, bases IPv6, rôle des équipements, passerelle, interfaces et commandes IOS. Le laboratoire de rappels couvre ces besoins. Cette liste décrit une dépendance pédagogique, pas une UE prérequise ajoutée à l'ECTS.

Les deux théories 2026 restent thématiquement cohérentes avec les supports actuellement publiés. Aucun changement de programme n'est confirmé ; les pratiques 2025/2026 n'ont pas été comparées à ce stade. L’utilisateur confirme le 1er décembre que le programme PBT/ABE est terminé. Sa réponse ne nomme aucune exclusion particulière ; ne pas en inventer, ni la transformer en confirmation détaillée de chaque thème.

## Corrigés et limites

Les deux PDF théoriques sont bien des sujets **avec éléments de solution publiés sur Moodle**. La mention de rédaction aidée par IA, relue/corrigée, figure dans les documents. Leurs barèmes et schémas ont été lus ; une validation technique exhaustive de chaque réponse n'a pas été réalisée.

Pour EtherChannel, bien distinguer le mode forcé `on` des modes de négociation : le cours PDF 129–131 précise le fonctionnement sans PAgP/LACP du mode forcé, même si les tableaux regroupent les modes. L'objectif est de comprendre le mécanisme et les compatibilités, pas de recopier une liste ambiguë.

L'analyse pratique reste **à compléter** avec un moyen de lire les trois énoncés `.pka`. L’utilisateur confirme ne pas disposer de version PDF ou texte ; ne pas lui reposer cette question sans nouvel élément. Aucune fréquence ou pondération pratique n'est inventée. Les 15 PDF d'activités donnent un entraînement documenté mais ne remplacent pas ces anciens sujets.

## Collecte locale

42 fichiers téléchargés : **23 PDF, 18 PKA et 1 DOCX**, soit **42 055 733 octets**. Le PDF et le DOCX du laboratoire de rappels sont deux formats du même support. Les originaux et extractions restent dans `collecte-locale/3TRE1RI/`, exclu de Git ; aucune publication.

Aucun checkpoint, test, benchmark, programme Packet Tracer ou équipement n'a été lancé/configuré. Les consignes hardware du cours, dont l'interdiction de sauvegarder les configurations sur les équipements du local, sont seulement relevées pour une future préparation autorisée.

L’utilisateur a demandé l’arrêt de la collecte et une passation le 1er décembre 2026. La validation de cette analyse théorique ne vaut pas analyse achevée des trois sujets pratiques. Voir `PASSATION.md` à la racine avant toute reprise.
