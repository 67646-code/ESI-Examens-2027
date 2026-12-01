# 3AGW1R — Administration et gestion Windows

Analyse validée par l’utilisateur le 1er décembre 2026 après intégration des précisions ci-dessous. Enseignant observé pour C222 : **AWA**. Supports communs et support DHCP AWA retenus ; dossier AWA vide lors de la consultation. Les dossiers BIS/BMO et la section spécifique JLC n'ont pas été explorés.

## Évaluation documentée

- **4 ECTS**, 48 h en laboratoire, aucun prérequis ni corequis officiel. [ECTS 2026–2027](https://ects.esi-bru.be/online/cours/ac2627_3agw1r_3agw1r.html) et [fiche UE Moodle](https://poesi.esi-bru.be/mod/resource/view.php?id=1368), pages 1–3.
- Janvier : **contrôle continu 10 %, oral 45 %, pratique de laboratoire 45 %**. Août : oral 50 %, pratique 50 %. Le [planning provisoire](https://poesi.esi-bru.be/mod/resource/view.php?id=1367) confirme cette répartition. Aucune ventilation par chapitre ou durée individuelle n'est fournie.
- [Calendrier](https://poesi.esi-bru.be/calendar/view.php?view=month&time=1798758000), événement 1587 : **vendredi 8 janvier 2027, 9 h–18 h**, AWA. C'est la plage affichée pour le groupe, pas la preuve d'une épreuve individuelle de neuf heures. Créneau personnel et déroulement à confirmer.
- **Notes personnelles autorisées**, selon l’utilisateur le 1er décembre. Le cours est terminé ; le contenu Moodle est exhaustif pour délimiter la préparation, toujours en privilégiant les supports communs et AWA. Aucun ajout ou retrait annoncé par AWA. Cette précision provient de l’utilisateur.
- Aucun ancien examen ni examen blanc identifié dans les ressources consultées. La page d'accueil de l'ancienne évaluation pratique C222 (quiz 1963) a été lue sans démarrer de tentative : aucun document de sujet ni lien de relecture repéré. Aucun questionnaire, résultat ou réponse n'a été récupéré.
- Moodle affiche des contrôles C222/AWA nommés GPO, permissions NTFS/partage et DHCP. Ce sont des indices directs de thèmes déjà évalués pendant l'année, pas un corpus de sujets permettant de compter des questions ou des points.

## Ce qui guide la préparation

Les compétences ECTS visent l'installation, la configuration, l'administration et l'explication d'Active Directory et des services Windows. Préparer deux productions complémentaires : **expliquer un comportement ou un choix à l'oral**, et **décrire une procédure de configuration avec sa vérification** pour la pratique. Cette organisation est une recommandation pédagogique ; le format précis des questions d'AWA reste inconnu.

Les priorités suivantes sont des inférences à partir des acquis ECTS, des ateliers publiés et des indications Moodle. Pour toutes les notions, fréquence d'ancien examen **non calculable : 0 sujet analysé** ; pondération par notion **inconnue**. Les pourcentages 10/45/45 concernent les composantes d'évaluation uniquement.

| Priorité | Compétence à préparer | Sources et justification |
|---|---|---|
| P0 | Décrire forêt, domaine, DC, sites, OU et objets AD ; relier structure logique, physique et comptes | Introduction, PDF 4–31 ; ateliers 1–2 ; acquis ECTS. Base des configurations suivantes |
| P0 | Gérer utilisateurs/groupes, types et étendues ; construire une stratégie AGLP/AGDLP ; calculer un accès effectif local ou par partage | Support AGLP et atelier 3 ; intitulé d'un contrôle C222 sur les permissions |
| P0 | Déterminer si une GPO s'applique et quel paramètre prévaut : cible utilisateur/ordinateur, liens, héritage, blocage/forçage et filtrage | GPO 1, atelier 6 ; contrôle C222 GPO ; exemples explicitement annoncés pour préparer l'examen |
| P0 | Traduire un besoin en GPO : restrictions, mots de passe/verrouillage, lecteurs et répertoires, profils/redirection, USB, installation de logiciels | Section Moodle « Préparation à l'évaluation et à l'examen », supports GPO 1–2 et ateliers 6–7. Aucun barème individuel disponible |
| P0 | Expliquer DHCP : DORA, baux, renouvellement et APIPA ; configurer étendue, options, filtres, réservation et haute disponibilité | Présentation DHCP AWA, atelier 8 ; contrôle C222 DHCP ; acquis ECTS |
| P0 | Expliquer et organiser DNS : résolution, zones directe/inverse, enregistrements, redirecteurs, SOA et secondaire ; distinguer zone intégrée AD et zone en fichier | Support DNS, ateliers 9–10 ; acquis ECTS. Questions de compréhension explicites dans les ateliers |
| P0 | Lire et expliquer les commandes PowerShell utiles aux tâches étudiées, leurs prérequis et les observations attendues | Acquis ECTS et atelier 10 DNS secondaire. Ne pas apprendre uniquement le chemin des menus |
| P1 | Comparer stratégie de domaine et PSO ; expliquer la délégation et le rôle des outils d'administration | Support PasswordPolicies et atelier 4 ; compétences ECTS explicites |
| P1 | Distinguer espace de noms DFS et réplication ; expliquer cibles, topologie, disponibilité et vérification | Support DFS et atelier 5 ; acquis ECTS |
| P1 | Profils, quotas, audit et bouclage GPO : comprendre les mécanismes au-delà des exemples de base | GPO 2 et atelier 7. Le bouclage est proposé comme approfondissement dans l'ancien atelier, sans preuve qu'il soit exclu du programme actuel |
| P1 | IIS/FTP : site, en-tête d'hôte et isolation des utilisateurs | Atelier 11 publié le 22 novembre 2026 ; raccordement au serveur DNS et aux droits |
| P1 | Certificats/PKI, AD CS, chaîne de confiance, révocation, HTTPS/TLS et rôle d'IIS | Support CA et atelier 12 annoncé cette semaine ; questions de révision PDF 10. Présence dans le cours actuel, même sans bloc séparé dans la liste ECTS |
| P1 | Bureau à distance | Acquis et contenus ECTS ; pas d'atelier dédié clairement identifié parmi les documents retenus |
| P2 | Cas combinés et variantes après maîtrise : pannes expliquées, choix de topologie, filtrage ou diagnostic plus complexe | Approfondissements des ateliers ; ce classement n'est pas une exclusion d'examen |
| P3, mentions de planning | AWS, WSUS et sauvegarde | Seulement évoqués dans le planning provisoire, sans support développé identifié ; AWS et sauvegarde portent un point d’interrogation. Le cours étant terminé et Moodle exhaustif selon l’utilisateur, ne pas inventer de contenu supplémentaire à étudier. Ces mentions ne prouvent pas une exclusion formelle |
| P3 | Bibliographie étendue, autres enseignants, MSI et logistique d'installation déjà maîtrisée | Compléments ; aucune valeur en points déduite de leur présence |

## Prérequis pratiques déduits

Même sans prérequis administratif, il faut comprendre l'adressage IPv4, le masque/passerelle/DNS, la relation client-serveur, les chemins locaux/UNC et les comptes de domaine. Les ateliers 1–2 fournissent le socle technique ; les notions d'OU et groupes préparent droits et GPO ; DNS et AD conditionnent plusieurs services. Ces dépendances sont pédagogiques, pas des UE prérequises ajoutées à l'ECTS.

## Versions, programme et incertitudes

Le programme actuel cite **Windows Server 2022 et Windows 11**. Le support d'introduction contient aussi des exemples plus anciens. L'atelier 6 est daté du **13 octobre 2024**, l'atelier 7 du **26 mars 2022**, avec un ancien code AGWR4. Ils sont actuellement publiés dans les semaines GPO du cours commun : conserver leur utilité conceptuelle tout en vérifiant les consignes et interfaces de l'année actuelle.

Le planning place DNS avant DHCP ; les semaines Moodle de novembre présentent DHCP avant DNS. Cela montre une adaptation du déroulement, pas une exclusion de matière. Le cours étant terminé et Moodle exhaustif selon la confirmation utilisateur, aucune nouvelle matière extérieure à ce périmètre n’est ajoutée. Les mentions AWS/WSUS/sauvegarde du planning restent des mentions non développées dans les supports repérés, sans prétendre à une exclusion formelle. Sans ancien sujet et ancien programme comparables, aucun changement de programme d'examen ne peut être démontré.

L'atelier 10 contient des réponses à ses quatre questions de compréhension, PDF 6. Le support CA propose également des questions de révision, PDF 10. Ce sont des aides de laboratoire et de révision, **pas des corrigés d'anciens examens**.

Les documents de comptes XLSX/CSV n'ont pas été téléchargés : leur contenu nominatif n'a pas été vérifié et il n'est pas nécessaire à cette analyse. Le script de création de comptes, les MSI et les vidéos restent repérés, sans récupération/exécution de leur contenu. Aucun changement de compte, permission, GPO, pare-feu, service ou machine n'a été effectué.

Précisions utilisateur intégrées : notes personnelles autorisées ; cours terminé ; Moodle exhaustif ; aucun ajout ou retrait annoncé par AWA. Le déroulement détaillé et le créneau individuel restent non documentés et ne sont pas déduits de la plage de calendrier.

## Corpus local

**23 PDF, 30 123 132 octets**, dans `collecte-locale/3AGW1R/bruts/`, avec extractions de texte et inventaire SHA-256. Lecture ciblée des objectifs, des thèmes, des questions et des modalités ; les nombreuses captures de menus ne constituent pas une procédure exécutée ou validée sur machine.

Le [catalogue](../../ressources.csv) conserve les dates connues, les sources et les exclusions. Voir [entrainement.md](entrainement.md) pour les tâches à préparer. Aucune VM ni nouvelle infrastructure créée ; aucun test, script, installation ou commande d'administration Windows exécuté.
