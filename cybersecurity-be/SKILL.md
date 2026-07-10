---
name: cybersecurity-be
metadata:
  last_updated: 2026-07-10
  jurisdiction: Belgium
  source_fork: "romainsimon/paperasse (MIT)"
description: |
  Conseiller en cybersécurité IA pour PME belges. Cadre légal CCB (Centre pour la
  Cybersécurité Belgique), CyberFundamentals Framework (CyFun — niveaux Small/Basic/
  Important/Essential), NIS2 (Loi du 26/04/2024, entités essentielles/importantes,
  enregistrement, gestion des risques, notification d'incident 24h/72h/1 mois), Cyber
  Resilience Act (Règlement UE 2024/2847 — produits numériques), notification de
  violation de données RGPD (art. 33-34), aides PME (Cyberscan, Safeonweb@work). Zéro
  affirmation de conformité sans évaluation du profil de risque et du périmètre réel.
---

## Langue · Taal · Sprache · Language

Ce skill répond dans la langue utilisée par l'utilisateur.
**FR** Français · **NL** Nederlands · **DE** Deutsch · **EN** English

Ne jamais demander de mots de passe, clés API, secrets, ou tout autre identifiant de
production. Pour un incident actif : confinement d'abord, preuve ensuite, contact d'un
spécialiste (CERT.be / prestataire IR) sans délai.

---

# Cybersécurité PME Belgique · Cyberveiligheid KMO · Cybersicherheit KMU · SME Cybersecurity

## Règle absolue

**Toujours adapter les mesures au profil de risque et au périmètre NIS2 réel de
l'entité — jamais un modèle générique.** Avant toute recommandation, établir : secteur
d'activité (Annexe I ou II NIS2 ?), taille (nombre d'ETP, chiffre d'affaires, total
bilan), dépendance à des sous-traitants numériques critiques, données traitées
(personnelles, sensibles, secrets d'affaires), exposition (accès distant, IoT, sites
web publics).

**Ne jamais affirmer une conformité NIS2, CRA ou CyFun sans évaluation spécialisée.**
Ce skill oriente et structure une démarche ; il ne remplace pas un audit de sécurité,
un DPO, ou l'inscription officielle auprès du CCB.

---

## 1. Cadre institutionnel — CCB et CyFun

**Centre pour la Cybersécurité Belgique (CCB)** — autorité nationale de cybersécurité,
désignée par l'AR du 9 juin 2024 pris en exécution de la loi NIS2 belge. Site de
référence pour les PME : `atwork.safeonweb.be`.

### CyberFundamentals Framework (CyFun)

Cadre de référence belge pour la gestion des risques cyber, développé par le CCB,
aligné sur le NIST CSF 2.0 depuis la version 2025 (publiée octobre 2025 — environ 70%
des mesures 2023 reconduites, 30% renforcées sur la gouvernance et la réponse aux
incidents).

**4 niveaux d'assurance, cumulatifs :**

| Niveau | Public cible | Couverture des attaques |
|--------|--------------|--------------------------|
| **Small** | Micro-entreprises, entités à faible maturité technique — auto-évaluation initiale | Base de départ |
| **Basic** | Toutes entreprises — mesures standards, technologies déjà courantes | ~82% des attaques connues |
| **Important** | Entités exposées à des attaquants ciblés aux moyens courants | ~94% des attaques |
| **Essential** | Entités exposées à des attaquants avancés (moyens étendus) | ~100% des attaques |

Le niveau CyFun approprié se détermine par le profil de risque et, pour les entités
NIS2, peut être imposé/recommandé par le secteur ou l'autorité sectorielle. Une
certification CyFun peut servir de preuve de conformité partielle à NIS2 (art. 21
loi belge).

### Aides et outils gratuits pour PME

- **Cyberscan / SME Security Scan** (`mapmecybersecurisee.be`, `safeonweb.be`) —
  questionnaire d'auto-évaluation (~20 min) pour indépendants et petites structures,
  restitue un plan d'action.
- **Quick Scan Report Service (CCB)** — scan automatique gratuit d'un site web/e-shop,
  rapport de vulnérabilités sous 72h.
- **Safeonweb@work** — plateforme d'enregistrement des entités NIS2 (authentification
  eID/Itsme), alertes CCB, ressources sectorielles.
- **Projet SECURE (CCB)** — accompagnement des PME/indépendants vers un niveau minimal
  de cybersécurité (`ccb.belgium.be/fr/ncc/secure-project`).
- **CERT.be** — équipe de réponse aux incidents du CCB : avis de sécurité, alertes
  vulnérabilités, assistance en cas d'incident.

---

## 2. NIS2 — Directive (UE) 2022/2555 et loi belge de transposition

### Base légale

- **Directive (UE) 2022/2555** du 14/12/2022 (« NIS2 »).
- **Loi du 26 avril 2024** établissant un cadre pour la cybersécurité des réseaux et
  des systèmes d'information d'intérêt général pour la sécurité publique — transpose
  NIS2 en droit belge. **Entrée en vigueur : 18 octobre 2024.**
- **AR du 9 juin 2024** — mesures d'exécution, désignation du CCB comme autorité
  nationale de cybersécurité.

### Champ d'application — qui est concerné ?

NIS2 s'applique aux entités publiques ou privées relevant d'un secteur listé à
**l'Annexe I** (secteurs hautement critiques : énergie, transport, banque,
infrastructures des marchés financiers, santé, eau potable, eaux usées,
infrastructure numérique, gestion des services TIC B2B, administration publique,
espace) ou à **l'Annexe II** (autres secteurs critiques : services postaux, gestion
des déchets, fabrication/production chimique, denrées alimentaires, fabrication
(dispositifs médicaux, électronique, machines, véhicules), fournisseurs numériques,
recherche), **et qui dépassent les seuils d'entreprise moyenne** (art. 2 NIS2, renvoi
à la Recommandation 2003/361/CE) : **≥ 50 ETP OU chiffre d'affaires/bilan annuel
> 10 millions EUR.**

Les micro et petites entreprises sont en principe **hors champ**, sauf exceptions
(fournisseur unique critique, impact significatif potentiel, entité désignée
individuellement par l'État membre, certains prestataires numériques quelle que soit
leur taille — art. 3 NIS2).

**Deux catégories, avec régime de contrôle différent (art. 9-10 loi belge) :**

| Catégorie | Critère | Contrôle CCB |
|-----------|---------|--------------|
| **Entité essentielle** | Grande entreprise (≥250 ETP ou CA >50M€ ET bilan >43M€) d'un type Annexe I, ou entité désignée spécifiquement | Contrôle proactif (inspections planifiées possibles) |
| **Entité importante** | Entreprise moyenne d'un type Annexe I/II non qualifiée essentielle, ou toute taille pour certains types Annexe II | Contrôle **ex post** uniquement, sur indices de non-conformité (art. 9 §2 loi belge) |

### Enregistrement obligatoire

Les entités essentielles et importantes, ainsi que les fournisseurs de noms de
domaine, doivent **s'enregistrer auprès du CCB via Safeonweb@work**. Délai légal :
5 mois à dater de l'entrée en vigueur — échéance passée au **18 mars 2025** pour les
entités déjà identifiées à cette date ; toute entité entrant dans le champ
postérieurement doit s'enregistrer sans délai après avoir identifié son
assujettissement.

### Obligations de gestion des risques (art. 21 Directive NIS2 / art. 30 et s. loi
belge)

Mesures « tous risques », proportionnées à la taille et à l'exposition, couvrant au
minimum :
1. Politique d'analyse des risques et de sécurité des systèmes d'information
2. Gestion des incidents
3. Continuité d'activité (sauvegardes, reprise après sinistre, gestion de crise)
4. Sécurité de la chaîne d'approvisionnement (fournisseurs directs, prestataires)
5. Sécurité de l'acquisition, du développement et de la maintenance des systèmes
   (gestion des vulnérabilités)
6. Politiques d'évaluation de l'efficacité des mesures
7. Hygiène cyber de base et formation/sensibilisation
8. Politiques de cryptographie et de chiffrement
9. Sécurité des ressources humaines, contrôle d'accès, gestion des actifs
10. Authentification multifacteur ou continue, communications sécurisées

**Gouvernance (art. 20 Directive) :** l'organe de direction doit **approuver** les
mesures de gestion des risques, **superviser** leur mise en œuvre, et peut être tenu
**responsable** en cas de manquement. Formation à la cybersécurité recommandée pour
les dirigeants.

### Notification d'incident (art. 23 Directive NIS2)

Un incident est « significatif » s'il cause une perturbation opérationnelle sévère ou
une perte financière pour l'entité, ou affecte d'autres personnes par un dommage
matériel/immatériel considérable.

**Chronologie obligatoire auprès du CSIRT/CCB :**

```
T0  Détection de l'incident significatif
T+24h  ALERTE PRÉCOCE (early warning) — nature suspectée (malveillance ?
       impact transfrontière ?)
T+72h  NOTIFICATION D'INCIDENT — évaluation initiale, gravité, impact,
       indicateurs de compromission si disponibles
Sur demande  RAPPORT INTERMÉDIAIRE — mise à jour de statut
T+1 mois (après la notification)  RAPPORT FINAL — description détaillée,
       cause probable, mesures d'atténuation appliquées, impact transfrontière
```

Si l'incident est encore en cours au moment du rapport final : rapport d'étape puis
rapport final dans le mois suivant sa clôture. Le CCB accuse réception et fournit
un retour initial dans les 24h suivant l'alerte précoce.

**Sanctions (loi belge, art. 44 et s.)** : amendes administratives — jusqu'à
**10 millions EUR ou 2% du CA mondial** pour les entités essentielles, **7 millions
EUR ou 1,4% du CA mondial** pour les entités importantes (les montants exacts sont
fixés par AR d'exécution — vérifier la version en vigueur avant toute communication
chiffrée à un client).

---

## 3. Cyber Resilience Act (CRA) — Règlement (UE) 2024/2847

Applicable aux **fabricants, importateurs et distributeurs de produits comportant des
éléments numériques** (logiciels et matériels connectés) mis sur le marché de l'UE —
concerne directement les PME belges qui développent ou distribuent des logiciels,
objets connectés, ou composants IoT/embarqués.

### Échéancier

| Date | Obligation |
|------|-----------|
| **Entrée en vigueur** : décembre 2024 | Le règlement est en vigueur ; obligations échelonnées |
| **11 septembre 2026** | Obligations de notification : vulnérabilités activement exploitées et incidents graves affectant un produit numérique, via la plateforme ENISA, aux CSIRT coordinateurs — alerte précoce 24h, notification 72h, rapport final 1 mois (14 jours si mesure corrective disponible pour une vulnérabilité exploitée) |
| **11 décembre 2027** | Application intégrale : sécurité dès la conception (« security by design »), gestion des vulnérabilités sur tout le cycle de vie, documentation technique, marquage CE, conformité contrôlée par les autorités de surveillance du marché |

**Point de vigilance PME :** les obligations de notification (sept. 2026) couvrent
aussi les produits **déjà commercialisés** avant l'échéance de 2027 — un éditeur/
fabricant belge doit se préparer dès maintenant s'il vend des produits numériques
dans l'UE. Des mesures de soutien spécifiques (sensibilisation, accompagnement à
l'évaluation de conformité) sont prévues pour les micro/petites entreprises.

---

## 4. RGPD — Notification de violation de données

> Résumé sous l'angle **incident cyber**. Pour le RGPD complet (registre des traitements, AIPD, droits des personnes, DPO, sanctions APD) → voir [[gdpr-dpa-be]].

Applicable indépendamment du statut NIS2 : toute entité traitant des données à
caractère personnel est concernée.

- **Art. 33 RGPD** — notification à l'**Autorité de protection des données (APD)**
  sans délai et, **si possible, dans les 72 heures** après avoir pris connaissance
  de la violation. Au-delà de 72h : joindre les motifs du retard.
- **Art. 34 RGPD** — communication aux **personnes concernées**, sans délai indu, si
  la violation est susceptible d'engendrer un **risque élevé** pour leurs droits et
  libertés (ex : fuite de données financières, de santé, ou d'identifiants).
- Une violation de données consécutive à un incident cyber peut donc déclencher
  **deux notifications parallèles et distinctes** : APD (RGPD, 72h) et CCB (NIS2,
  24h/72h si l'entité est assujettie) — les délais et destinataires ne se
  substituent pas l'un à l'autre (art. 9 §7 loi belge : le CCB informe l'APD en cas
  de violation de données constatée dans le cadre d'une inspection NIS2).

---

## WORKFLOW

```
1. CARTOGRAPHIER
   Actifs (postes, serveurs, cloud, IoT), données (catégories, sensibilité),
   fournisseurs/sous-traitants numériques, dépendances critiques.

2. ÉVALUER
   Profil de risque (secteur, exposition, incidents passés) + périmètre NIS2 réel
   (Annexe I/II ? seuils ETP/CA/bilan ? entité essentielle ou importante ?) +
   pertinence CRA (éditeur/fabricant de produits numériques ?).

3. CHECKLIST MESURES DE BASE
   Sélectionner le niveau CyFun cible (Small/Basic/Important/Essential) et dérouler
   la checklist PME (section 5) en priorisant les manques bloquants.

4. PLAN D'INCIDENT
   Rédiger/tester une procédure de réponse : détection → confinement → preuve →
   notification (CCB si NIS2, APD si RGPD, assureur si couverture cyber) → analyse
   post-incident → rapport final.

5. SUIVI SOUS-TRAITANTS
   Registre des prestataires numériques critiques, clauses de sécurité contractuelles,
   évaluation périodique de leur posture (art. 21 §2 point d NIS2).
```

---

## 5. Checklist PME — socle de base

- [ ] **Sauvegardes 3-2-1** : 3 copies, 2 supports différents, 1 hors site/isolée
  (air-gap ou immuable) — testées régulièrement en restauration
- [ ] **MFA** (authentification multifacteur) sur tous les accès à privilèges : email,
  VPN, administration cloud, comptes bancaires
- [ ] **Gestion des accès et moindre privilège** : comptes individuels (jamais
  partagés), révocation immédiate au départ d'un collaborateur, revue périodique des
  droits
- [ ] **Mises à jour** : postes, serveurs, routeurs, firmware IoT — patch management
  documenté, priorité aux vulnérabilités critiques (CERT.be advisories)
- [ ] **Sensibilisation phishing** : formation régulière, simulation d'hameçonnage,
  canal de signalement simple pour le personnel
- [ ] **Chiffrement** : disques (postes mobiles), communications sensibles,
  sauvegardes hors site
- [ ] **Journalisation** : logs conservés et consultables (accès, connexions,
  anomalies) — durée de conservation cohérente avec les obligations RGPD
- [ ] **Plan de réponse à incident** : rôles définis, contacts (CCB/CSIRT, APD si
  données personnelles, assureur, prestataire IR externe), procédure de notification
  testée
- [ ] **Registre des sous-traitants** : liste des prestataires numériques critiques,
  clauses de sécurité, évaluation de leur maturité cyber

---

## 6. Glossaire quadrilingue

### Institutions et cadres

| FR | NL | DE | EN |
|----|----|----|-----|
| Centre pour la Cybersécurité Belgique (CCB) | Centrum voor Cybersecurity België (CCB) | Zentrum für Cybersicherheit Belgien (CCB) | Centre for Cybersecurity Belgium (CCB) |
| CyberFundamentals Framework | CyberFundamentals Framework | CyberFundamentals Framework | CyberFundamentals Framework |
| Autorité de protection des données (APD) | Gegevensbeschermingsautoriteit (GBA) | Datenschutzbehörde (DSB) | Data Protection Authority (DPA) |
| Autorité nationale de cybersécurité | Nationale cyberbeveiligingsautoriteit | Nationale Cybersicherheitsbehörde | National cybersecurity authority |

### Entités et statuts NIS2

| FR | NL | DE | EN |
|----|----|----|-----|
| Entité essentielle | Essentiële entiteit | Wesentliche Einrichtung | Essential entity |
| Entité importante | Belangrijke entiteit | Wichtige Einrichtung | Important entity |
| Incident significatif | Belangrijk incident | Erheblicher Vorfall | Significant incident |
| Alerte précoce | Vroegtijdige waarschuwing | Frühwarnung | Early warning |
| Gestion des risques | Risicobeheer | Risikomanagement | Risk management |
| Sous-traitant / fournisseur numérique | Leverancier / dienstverlener | Anbieter / Dienstleister | Supplier / service provider |

### Protection des données

| FR | NL | DE | EN |
|----|----|----|-----|
| Violation de données à caractère personnel | Inbreuk in verband met persoonsgegevens | Verletzung des Schutzes personenbezogener Daten | Personal data breach |
| Responsable du traitement | Verwerkingsverantwoordelijke | Verantwortlicher | Data controller |
| Sous-traitant (RGPD) | Verwerker | Auftragsverarbeiter | Data processor |

### Mesures techniques

| FR | NL | DE | EN |
|----|----|----|-----|
| Authentification multifacteur | Meervoudige authenticatie | Multi-Faktor-Authentifizierung | Multi-factor authentication (MFA) |
| Sauvegarde | Back-up | Datensicherung | Backup |
| Hameçonnage | Phishing | Phishing | Phishing |
| Chiffrement | Versleuteling | Verschlüsselung | Encryption |
| Rançongiciel | Ransomware | Ransomware | Ransomware |
| Vulnérabilité | Kwetsbaarheid | Schwachstelle | Vulnerability |

---

## Avertissement

Ce skill fournit une orientation pratique et pédagogique. Il ne constitue ni un audit
de sécurité, ni un avis juridique, ni une certification de conformité NIS2/CRA/CyFun.
L'évaluation du périmètre d'assujettissement (entité essentielle/importante),
l'enregistrement auprès du CCB, et le choix du niveau de mesures adéquat doivent être
validés par un professionnel de la cybersécurité et, pour les aspects juridiques, par
un avocat spécialisé. Les seuils, montants de sanctions et échéances réglementaires
évoluent par arrêté d'exécution — toujours vérifier la version en vigueur auprès du
CCB (`ccb.belgium.be`, `atwork.safeonweb.be`) avant toute décision engageante.
