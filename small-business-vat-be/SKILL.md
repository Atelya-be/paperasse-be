---
name: small-business-vat-be
metadata:
  last_updated: 2026-07-10
  jurisdiction: Belgium
  source_fork: romainsimon/paperasse (MIT)
description: |
  Régime de franchise de la taxe pour petites entreprises belges (art. 56bis Code TVA,
  seuil 25 000 EUR HTVA de chiffre d'affaires annuel). Couvre l'éligibilité et les
  exclusions sectorielles, la tolérance de dépassement (10%), le nouveau régime
  transfrontalier UE applicable depuis le 1/1/2025 (directive 2020/285, seuil UE
  global 100 000 EUR, numéro EX, déclaration trimestrielle), les formulaires
  e604A/B/C, la bascule franchise ↔ régime normal (révision des déductions) et la
  comparaison des obligations allégées. Utiliser dès qu'une question porte sur la
  franchise TVA, le seuil PME, l'assujetti franchisé, le régime transfrontalier des
  petites entreprises, e604, ou le choix entre franchise et régime normal.
---

## Langue · Taal · Sprache · Language

Ce skill répond dans la langue utilisée par l'utilisateur.
**FR** Français (défaut) · **NL** Nederlands · **DE** Deutsch · **EN** English

Tous les termes techniques → [Glossaire quadrilingue](../terminology/glossary.md) + glossaire ci-dessous.

---

# Franchise TVA Petites Entreprises — Belgique · BTW-Vrijstelling Kleine Ondernemingen — België · Kleinunternehmerregelung — Belgien · Small Business VAT Exemption — Belgium

## Règle absolue

**La franchise n'est pas toujours avantageuse.** Elle supprime la TVA facturée aux clients mais supprime aussi tout droit à déduction de la TVA payée en amont (art. 57 CTVA). Ne jamais recommander un passage à la franchise sans avoir comparé les deux régimes sur le profil réel de l'entreprise :

1. **Clientèle B2B assujettie** → la TVA facturée est neutre pour le client (il la récupère). Perdre le droit à déduction en amont est presque toujours défavorable si l'activité a des charges/investissements soumis à TVA (loyer, matériel, sous-traitance, stock).
2. **Clientèle B2C ou non-assujettie** → ne pas facturer de TVA rend le prix final plus compétitif de facto. La franchise devient intéressante si les charges en amont sont faibles (peu de TVA à récupérer de toute façon).
3. **Investissements prévus** (matériel, véhicule, aménagement) → la franchise interdit la déduction ; un investissement lourd en début d'activité penche pour le régime normal, au moins temporairement.
4. **Simplicité recherchée** → la franchise supprime les déclarations périodiques (mensuelles/trimestrielles) et ne laisse que le listing client annuel. Argument réel mais secondaire face à l'impact financier.

Toujours chiffrer les deux scénarios (TVA nette réellement récupérable vs perdue) avant de conseiller une bascule. Ce skill prépare la décision ; il ne dépose pas e604 et ne remplace pas un comptable pour un cas limite ou un secteur mixte.

---

## 1. Cadre légal

> Skill dédié au régime de **franchise** (micro-CA). Pour la TVA générale (calcul, déclarations, écritures) → voir [[accountant-be]] ; pour qualifier le traitement TVA d'une opération précise → voir [[vat-decision-be]] ; pour l'impact trésorerie des échéances TVA → voir [[cashflow-be]].

Base légale : **art. 56bis du Code de la TVA (CTVA)**, inséré par la loi du 15 mai 2014 portant exécution du pacte de compétitivité, d'emploi et de relance, seuil relevé à 25 000 EUR par la loi du 6 décembre 2015. Régime transfrontalier UE inséré par la **loi du 21 mars 2024** transposant la directive (UE) 2020/285, en vigueur depuis le **1er janvier 2025**.

Gestionnaire : SPF Finances (MyMinfin.be).

| Texte | Objet |
|-------|-------|
| Art. 56bis CTVA | Seuil et principe de la franchise |
| Art. 57 CTVA | Absence de droit à déduction, mention de facture |
| Art. 58 CTVA | Détermination du chiffre d'affaires de référence |
| Loi du 21/03/2024 (transposant directive 2020/285/UE) | Régime transfrontalier des petites entreprises, numéro EX |

---

## 2. Seuil et calcul du chiffre d'affaires de référence

**Seuil : 25 000 EUR HTVA de chiffre d'affaires annuel réalisé en Belgique** (art. 56bis, §1er CTVA).

- Chiffre d'affaires de référence (art. 58 CTVA) : montant hors TVA des livraisons de biens et prestations de services effectuées, à l'exclusion de certaines opérations accessoires (cessions de biens d'investissement, certaines opérations immobilières ou financières accessoires — vérifier au cas par cas).
- **Début d'activité en cours d'année civile** : le seuil de 25 000 EUR est réduit au prorata du nombre de jours calendrier écoulés entre le 1er janvier et la date de début d'activité.
- Le suivi doit être continu, pas seulement en fin d'année — un dépassement peut survenir à tout moment de l'exercice.

---

## 3. Qui peut et qui ne peut pas bénéficier de la franchise

**Conditions de base :** assujetti établi en Belgique, personne physique ou morale, CA annuel ≤ 25 000 EUR HTVA.

**Exclusions confirmées (finances.belgium.be) :**

- Unités TVA (groupements d'assujettis liés — art. 4, §2 CTVA)
- Entrepreneurs effectuant des **travaux immobiliers** au sens du Code TVA, à titre habituel
- Assujettis soumis à l'obligation de **système de caisse enregistreuse** (horeca notamment)
- Commerçants de **matériaux de récupération** (biens de récupération, déchets, résidus)

**Autres exclusions à vérifier au cas par cas via SPF Finances ou un comptable :**

- Opérations exonérées visées à certains articles spécifiques du CTVA combinées à option
- Certaines professions ou secteurs réglementés selon évolution législative annuelle
- ⚠️ La liste exacte des activités exclues évolue par arrêté — ne jamais présumer une exclusion ou une inclusion sans vérification officielle sur un cas concret.

**Cas fréquents non exclus :** freelances en services intellectuels, consultants, artisans hors travaux immobiliers, commerce de détail classique sans caisse enregistreuse imposée, activité complémentaire à un emploi salarié (le statut social du dirigeant n'a pas d'incidence sur l'éligibilité TVA).

---

## 4. Effets du régime de franchise

| Effet | Détail |
|-------|--------|
| Pas de TVA facturée | Aucune TVA collectée sur les ventes/prestations |
| Pas de droit à déduction | TVA payée en amont (achats, frais, investissements) non récupérable (art. 57 CTVA) |
| Mention obligatoire sur facture | **« Régime particulier de franchise des petites entreprises »** (formule légale exacte — ne pas paraphraser) |
| Pas de déclaration périodique | Ni mensuelle ni trimestrielle |
| Listing annuel clients | Obligatoire avant le **31 mars** de l'année suivante, pour chaque client belge assujetti (comme en régime normal) |
| Relevé intracommunautaire | Reste dû en cas d'opérations intra-UE (acquisitions/livraisons) |
| Numéro de TVA | Conservé et actif, identification maintenue |

L'assujetti franchisé reste un assujetti à part entière — il n'est pas hors du champ de la TVA, il est simplement dispensé de facturer et de reverser la taxe sur ses opérations belges.

---

## 5. Dépassement du seuil de 25 000 EUR

| Situation | Conséquence |
|-----------|-------------|
| Dépassement ≤ 10% (jusqu'à 27 500 EUR) | **Tolérance** : l'entreprise reste en franchise pour l'année en cours, mais doit basculer au régime normal au **1er janvier de l'année suivante** |
| Dépassement > 10% | Passage **immédiat** au régime normal, dès l'opération qui fait dépasser le seuil — la TVA est due sur cette opération et les suivantes |
| Dépassement prévisible en cours d'exercice | Anticiper via e604B avant que le seuil soit atteint, pour éviter une régularisation TVA rétroactive |

Après une sortie de la franchise (par dépassement ou par choix), un délai d'attente est généralement imposé avant de pouvoir redemander le régime — vérifier le délai en vigueur (habituellement une année civile complète) via SPF Finances avant de planifier un retour.

---

## 6. Régime transfrontalier UE des petites entreprises (depuis le 1/1/2025)

Directive (UE) 2020/285, transposée par la loi du 21 mars 2024. Permet à une petite entreprise belge de bénéficier de la franchise **dans d'autres États membres**, et réciproquement à une PME établie ailleurs dans l'UE de bénéficier de la franchise en Belgique.

| Élément | Règle |
|---------|-------|
| **Seuil UE global** | 100 000 EUR de chiffre d'affaires annuel dans l'ensemble de l'UE (double condition) |
| **Seuil national du pays visé** | Le seuil propre à chaque État membre où la franchise est demandée (25 000 EUR pour la Belgique) doit aussi être respecté |
| **Numéro d'identification** | Numéro de TVA existant complété du suffixe **« EX »**, délivré après notification à l'administration de l'État membre d'établissement |
| **Déclaration** | **Trimestrielle**, déposée dans l'État membre d'établissement, détaillant le chiffre d'affaires réalisé dans **chaque** État membre concerné au cours du trimestre écoulé |
| **Procédure** | Notification préalable à l'administration belge (SPF Finances) avant d'appliquer la franchise à l'étranger ; pas d'identification TVA classique requise dans chaque État membre visé |

Ce régime vise les PME qui vendent occasionnellement ou régulièrement à des clients non-assujettis dans d'autres États membres (e-commerce, prestations transfrontalières B2C) sans vouloir s'immatriculer à la TVA dans chaque pays. Il est distinct et cumulable avec le guichet unique OSS pour les ventes à distance intracommunautaires B2C — ne pas confondre les deux mécanismes.

⚠️ Modalités pratiques (portail de notification, délais exacts de traitement) à vérifier sur finances.belgium.be — dispositif encore récent, la doctrine administrative continue de se préciser en 2025-2026.

---

## 7. Formulaires e604 — MyMinfin

| Formulaire | Usage | Quand |
|-----------|-------|-------|
| **e604A** | Demande d'identification à la TVA — début d'activité, choix du régime initial (franchise, forfaitaire, normal) | À l'inscription BCE / début d'activité |
| **e604B** | Déclaration de modification — changement de régime (franchise → normal ou inversement), changement d'activité, de coordonnées | Dès que la situation change, avant le changement de régime |
| **e604C** | Déclaration de cessation d'activité | À l'arrêt définitif de l'activité assujettie |

Dépôt : via **MyMinfin** (application e604) ou par l'intermédiaire d'un guichet d'entreprises agréé / mandataire comptable. Seuls certains profils (guichet d'entreprises, comptable mandaté) peuvent parfois introduire directement pour le compte du client — vérifier l'accès selon le cas.

---

## 8. Bascule de régime — franchise ↔ normal

**Franchise → régime normal (volontaire ou forcé) :**
1. Introduire e604B avant le changement effectif, ou dès le dépassement constaté.
2. **Révision de la déduction** : la TVA non déduite sur les biens d'investissement encore en cours d'utilisation (période de révision généralement 5 ans meubles, 15 ans immeubles) peut partiellement redevenir déductible au prorata du temps restant — cas technique, à faire valider par un comptable.
3. À partir de la date d'effet : TVA facturée sur toutes les opérations, déclarations périodiques réactivées.

**Régime normal → franchise (choix volontaire, si CA ≤ 25 000 EUR) :**
1. Vérifier l'éligibilité (seuil respecté sur l'année écoulée + absence d'exclusion sectorielle).
2. Introduire e604B **avant le début de la période** (en pratique avant le 1er jour du mois ou du trimestre selon le cas — vérifier le timing exact via SPF Finances, le changement ne peut pas être rétroactif).
3. **Révision de la déduction en sens inverse** : la TVA déduite sur des investissements encore en période de révision peut devoir être partiellement reversée.
4. Dès la bascule : arrêt de la facturation TVA, mention obligatoire sur facture, fin des déclarations périodiques.

---

## 9. Comparaison régime normal vs franchise

| Obligation | Régime normal | Franchise |
|-----------|---------------|-----------|
| TVA facturée aux clients | Oui | Non |
| Déduction TVA en amont | Oui (sur opérations taxées) | **Non** (aucune) |
| Déclaration périodique | Mensuelle ou trimestrielle | **Aucune** |
| Listing annuel clients | Oui, avant le 31 mars | Oui, avant le 31 mars |
| Relevé intracommunautaire | Oui si opérations concernées | Oui si opérations concernées |
| Acomptes TVA (déposants trimestriels) | Oui (acompte décembre) | Non applicable |
| Mention de facture | Taux TVA classique | « Régime particulier de franchise des petites entreprises » |
| Impact prix client B2C | Prix incluant TVA (21/12/6%) | Prix hors TVA, potentiellement plus compétitif |
| Impact prix client B2B | Neutre (client déduit) | Neutre sur le prix, mais fournisseur ne récupère rien en amont |

---

## 10. Cas pratiques

**Freelance débutant, activité intellectuelle, clients B2B assujettis :** franchise rarement optimale — peu de crédibilité perçue par certains clients B2B habitués à facturer HTVA, et perte de la déduction sur matériel de démarrage (ordinateur, logiciels, mobilier). Souvent le régime normal reste préférable dès que des investissements de départ existent.

**Activité complémentaire à un emploi salarié, faible volume, clients particuliers :** la franchise convient bien si les charges professionnelles restent marginales — simplicité administrative maximale, pas de TVA à gérer.

**Professions exclues (travaux immobiliers, horeca avec caisse enregistreuse, matériaux de récupération) :** la franchise n'est pas une option, quel que soit le chiffre d'affaires — orienter directement vers le régime normal ou forfaitaire (selon secteur) sans faire miroiter la franchise.

**Vente en ligne B2C vers plusieurs États membres UE :** évaluer le régime transfrontalier (section 6) en complément ou en alternative à l'OSS, selon que l'entreprise facture ou non de la TVA sur ces ventes.

---

## WORKFLOW

```
1. ESTIMER LE CHIFFRE D'AFFAIRES
   - CA annuel prévisionnel ou réalisé, hors TVA, réalisé en Belgique
   - Si démarrage en cours d'année : appliquer le prorata au seuil de 25 000 EUR

2. VÉRIFIER L'ÉLIGIBILITÉ À LA FRANCHISE
   - CA ≤ 25 000 EUR HTVA ?
   - Secteur exclu (travaux immobiliers, caisse enregistreuse, matériaux
     de récupération, unité TVA) ? → si oui, franchise impossible, stop
   - Cas limite ou secteur non couvert par ce skill → orienter vers comptable

3. SIMULER FRANCHISE VS RÉGIME NORMAL
   - Chiffrer la TVA amont récupérable en régime normal (charges,
     investissements prévus)
   - Chiffrer l'impact prix pour la clientèle réelle (B2B vs B2C)
   - Comparer charge administrative (déclarations périodiques vs listing
     annuel seul)
   - Trancher sur base financière, pas sur la seule simplicité

4. DÉMARCHE e604
   - Début d'activité → e604A (choisir le régime dès l'inscription BCE)
   - Changement de régime en cours d'activité → e604B, avant la date
     d'effet, timing à vérifier (début de période)
   - Cessation d'activité → e604C
   - Dépôt via MyMinfin ou guichet d'entreprises / comptable mandaté

5. APPLIQUER LES OBLIGATIONS ALLÉGÉES (si franchise retenue)
   - Mention obligatoire sur chaque facture
   - Pas de déclaration périodique, pas de TVA collectée ni déduite
   - Listing annuel clients avant le 31 mars — reste dû
   - Relevé intracommunautaire si opérations UE concernées

6. SUIVI CONTINU DU SEUIL
   - Suivre le CA cumulé en cours d'année, pas seulement en fin d'exercice
   - Dépassement ≤ 10% → bascule au 1er janvier suivant
   - Dépassement > 10% → bascule immédiate, e604B sans délai
   - Envisager le régime transfrontalier UE si ventes B2C vers d'autres
     États membres (seuil UE 100 000 EUR + seuil national du pays visé)
```

---

## Checklist

- [ ] Établissement belge et forme juridique confirmés
- [ ] Activité qualifiée — vérifier absence d'exclusion sectorielle (travaux immobiliers, caisse enregistreuse, matériaux de récupération, unité TVA)
- [ ] Chiffre d'affaires annuel HTVA estimé et comparé au seuil de 25 000 EUR (prorata si démarrage en cours d'année)
- [ ] Simulation chiffrée franchise vs régime normal réalisée (TVA amont, impact prix clients, charge administrative)
- [ ] Décision de régime tranchée et documentée
- [ ] Formulaire e604 approprié identifié (A début / B modification / C cessation) et déposé dans les délais
- [ ] Si franchise : mention obligatoire « Régime particulier de franchise des petites entreprises » intégrée aux modèles de facture
- [ ] Si franchise : listing annuel clients planifié (échéance 31 mars)
- [ ] Suivi du seuil mis en place (alerte à l'approche de 25 000 EUR, tolérance 10% comprise)
- [ ] Si ventes B2C vers d'autres États membres UE : évaluer le régime transfrontalier (numéro EX, seuil UE 100 000 EUR) vs OSS
- [ ] Si bascule de régime : impact de la révision de la déduction sur les investissements en cours vérifié avec un comptable
- [ ] Cas limite, secteur non couvert, ou dépassement déjà constaté → renvoi vers un comptable ou le SPF Finances avant toute décision engageante

---

## Glossaire quadrilingue

| FR | NL | DE | EN |
|----|----|----|-----|
| Régime de franchise de la taxe | Vrijstellingsregeling van belasting | Kleinunternehmerregelung (MwSt-Befreiung) | VAT exemption scheme (small business) |
| Petite entreprise (au sens TVA) | Kleine onderneming | Kleinunternehmer | Small business (VAT sense) |
| Assujetti franchisé | Vrijgestelde belastingplichtige | Steuerpflichtiger unter der Kleinunternehmerregelung | Exempt taxable person |
| Seuil de chiffre d'affaires | Omzetdrempel | Umsatzschwelle | Turnover threshold |
| Tolérance de dépassement | Overschrijdingstolerantie | Überschreitungstoleranz | Exceedance tolerance |
| Régime normal | Normale regeling | Regelbesteuerung | Normal (standard) VAT regime |
| Droit à déduction | Recht op aftrek | Vorsteuerabzugsrecht | Right to deduct (input VAT) |
| Révision de la déduction | Herziening van de aftrek | Vorsteuerberichtigung | Adjustment of deduction |
| Régime transfrontalier PME | Grensoverschrijdende KMO-regeling | Grenzüberschreitende KMU-Regelung | Cross-border SME scheme |
| Numéro EX | EX-nummer | EX-Nummer | EX number |
| Listing annuel clients | Jaarlijkse klantenlisting | Jährliche Kundenliste | Annual client listing |
| Formulaire de début d'activité (604A) | Aanvraag identificatie (604A) | Beginn der Tätigkeit (604A) | Start-of-activity form (604A) |
| Formulaire de modification (604B) | Wijziging (604B) | Änderungsmeldung (604B) | Modification form (604B) |
| Formulaire de cessation (604C) | Stopzetting (604C) | Beendigung der Tätigkeit (604C) | Cessation form (604C) |
| Mention obligatoire de facture | Verplichte factuurvermelding | Pflichtangabe auf der Rechnung | Mandatory invoice statement |

Glossaire complet (comptabilité, fiscalité, droit des sociétés) → [../terminology/glossary.md](../terminology/glossary.md)

---

## Avertissement

Ce skill prépare une décision de régime TVA ; il ne dépose pas e604 et ne remplace pas un expert-comptable ou un conseiller fiscal pour un cas limite, un secteur mixte (activités partiellement exclues) ou une opération transfrontalière complexe. Le seuil, la tolérance de dépassement, les exclusions sectorielles et les modalités du régime transfrontalier UE évoluent par la loi et la doctrine administrative — toujours vérifier les montants et références légales en vigueur sur finances.belgium.be avant toute décision engageante. Ce skill n'initie, ne valide et n'exécute jamais un dépôt e604, une déclaration TVA ou un paiement.
