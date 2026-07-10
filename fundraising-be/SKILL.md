---
name: fundraising-be
metadata:
  last_updated: 2026-07-10
  jurisdiction: Belgium
  source_fork: "romainsimon/paperasse (MIT)"
description: |
  Financement et levée de fonds pour PME et start-ups belges. Couvre augmentation
  de capital sous le CSA 2019 (SRL sans capital minimum, apport en nature, acte
  notarié), tax shelter start-up/scale-up (art. 14526 CIR92 — réduction 30/45/25%),
  prêts régionaux entre particuliers (Coup de Pouce Wallonie, Winwinlening Flandre,
  Prêt Proxi Bruxelles), garanties publiques (Sowalfin, PMV, finance&invest.brussels),
  equity/convertible/dette/crowdfunding (Règlement ECSP 2020/1503), pacte
  d'actionnaires. Use for structuration de tour de table, term sheet, cap table,
  due diligence et checklist de closing.
---

## Langue · Taal · Sprache · Language

Ce skill répond dans la langue utilisée par l'utilisateur.
**FR** Français · **NL** Nederlands · **DE** Deutsch · **EN** English

Tous les termes techniques → [Glossaire quadrilingue](../terminology/glossary.md) + section 9 ci-dessous (termes spécifiques financement).

---

# Financement PME · KMO-financiering · KMU-Finanzierung · SME Fundraising — Belgique

## Règle absolue

**Tout instrument de levée de fonds engage la structure du capital et doit être validé juridiquement et fiscalement avant signature.** Ne jamais garantir un avantage fiscal (tax shelter, crédit d'impôt régional) sans vérifier que TOUTES les conditions d'éligibilité sont réunies au moment de l'investissement — un avantage refusé a posteriori par l'administration reste à charge de l'investisseur, pas de la société. Toute émission de titres, modification statutaire ou acte notarié requiert la revue d'un notaire, d'un avocat d'affaires et d'un comptable/fiscaliste.

---

## 1. Augmentation de capital — CSA 2019

Base légale : Code des sociétés et des associations (loi du 23/03/2019, en vigueur depuis le 01/05/2019).

### SRL — pas de capital minimum

La SRL (ex-SPRL) n'a **plus de capital minimum légal** depuis le CSA. Elle doit disposer d'un **patrimoine initial suffisant** au regard de son activité prévue (plan financier obligatoire — art. 5:4 CSA), engageant la responsabilité des fondateurs pendant 3 ans en cas de faillite dans ce délai si le patrimoine était manifestement insuffisant.

| Type d'apport | Formalité |
|---|---|
| Apport en numéraire | Versement sur compte bancaire bloqué au nom de la société en formation, attestation bancaire jointe à l'acte |
| Apport en nature | **Rapport du réviseur d'entreprises** obligatoire (art. 5:133 CSA) évaluant l'apport + rapport spécial des fondateurs justifiant l'intérêt de l'opération |
| Apport en industrie (SRL uniquement) | Autorisé mais sans droit de vote lié à cet apport sauf disposition statutaire contraire ; pas de titre représentatif classique |

### SA — capital minimum 61.500 EUR

La SA conserve un capital minimum de **61.500 EUR intégralement libéré à la constitution** (art. 6:6 CSA). Apport en nature : rapport réviseur (art. 6:8 CSA) obligatoire, sans exception de minimis.

### Acte notarié

Toute constitution de société à responsabilité limitée (SRL/SA/SC) et toute **modification statutaire** (dont augmentation de capital, création de nouvelle classe de titres, modification des droits de vote) requiert un **acte authentique notarié**, publié aux Annexes du Moniteur belge. Prévoir 2-4 semaines entre signature du term sheet et closing effectif pour la préparation notariale.

### VVPRbis — dividendes réduits

Pour la fiscalité des dividendes issus d'apports en numéraire post-01/07/2013 (précompte mobilier réduit 15% via VVPRbis) → voir **[tax-advisor-be](../tax-advisor-be/SKILL.md)**, hors périmètre de ce skill.

---

## 2. Tax shelter start-up / scale-up — art. 14526 CIR92

Base légale : art. 14526 CIR92, introduit par la loi du 10/08/2015, plafonds doublés par la loi-programme du 27/12/2021 (effet 01/01/2021).

### Taux de réduction d'impôt (investisseur particulier)

| Régime | Taux réduction | Âge société | Conditions |
|---|---|---|---|
| Start-up — petite société | **30%** | < 4 ans | Capital investi non repris via apport en nature d'actions existantes |
| Start-up — micro-société | **45%** | < 4 ans | Seuils micro-société art. 1:24 §6 CSA (≤ 1 travailleur ETP, ≤ 350.000 EUR CA, ≤ 175.000 EUR bilan, au choix 2 sur 3) |
| Scale-up | **25%** | Entre 5 et 10 ans, augmentation de capital dans cette fenêtre | Société ayant déjà bénéficié ou non du tax shelter start-up |

### Plafonds (vérifiés SPF Finances — finances.belgium.be, juillet 2026)

| Plafond | Montant | Depuis |
|---|---|---|
| Levée maximale par société — start-up | **500.000 EUR** (doublé, était 250.000 EUR) | 01/01/2021 |
| Levée maximale par société — scale-up | **1.000.000 EUR** (doublé, était 500.000 EUR) | 01/01/2021 |
| Investissement max par investisseur/an | **100.000 EUR** (start-up + scale-up cumulés) | — |
| Participation max investisseurs tax shelter dans le capital | 30% du capital de la société | — |

### Conditions de conservation

- **Détention minimale : 48 mois** — sortie anticipée = perte proportionnelle de l'avantage fiscal (recapture)
- Attestation annuelle (formulaire 281.88) à fournir par la société avant le 31 mars de l'année suivante, pendant 5 ans
- **Dirigeants d'entreprise actifs dans la société ne peuvent pas bénéficier de la réduction** pour leur propre investissement (art. 14526 §3 CIR92)
- Investissement direct ou via véhicule de financement agréé (crowdfunding platform, holding starter fund)
- ⚠️ Secteurs exclus et cas de holding/refinancement : conditions détaillées non reprises intégralement ici — **faire valider chaque dossier via la circulaire 2020/C/75 (start-up) et son équivalent scale-up avant d'engager l'investisseur**, la matière évolue par circulaires.

---

## 3. Prêts régionaux entre particuliers/proches

Trois dispositifs régionaux distincts, non cumulables entre eux pour un même emprunteur/prêteur sur un même prêt. Taux d'intérêt encadré identique dans les trois régions : **entre 2,25% et 4,50%** (taux légal indexé annuellement).

### 3.1 Prêt Coup de Pouce — Wallonie

| Paramètre | Valeur |
|---|---|
| Plafond emprunteur (PME/indépendant wallon) | 250.000 EUR |
| Plafond prêteur | 125.000 EUR |
| Durée | 4, 6, 8 ou 10 ans |
| Crédit d'impôt prêteur — années 1-4 | 4%/an sur le solde moyen prêté |
| Crédit d'impôt prêteur — années suivantes | 2,5%/an |
| Crédit d'impôt en cas de perte (faillite) | 30% one-shot sur le capital définitivement perdu |
| ⚠️ Statut 2025-2026 | Dispositif **prolongé jusqu'au 31/05/2026** ; au moment de la vérification, l'enregistrement de nouvelles demandes était suspendu dans l'attente de l'officialisation de la prolongation — **vérifier le statut courant sur wallonie-entreprendre.be avant d'orienter un client** |

### 3.2 Winwinlening — Flandre

| Paramètre | Valeur |
|---|---|
| Plafond emprunteur (KMO) | 300.000 EUR |
| Plafond prêteur | 75.000 EUR |
| Durée | 5 à 10 ans |
| Crédit d'impôt prêteur | 2,5%/an du montant moyen prêté, plafonné à 1.875 EUR/an |
| Garantie en cas de faillite | Crédit d'impôt unique de 30% sur le capital perdu |
| Enregistrement | Auprès de PMV (winwinlening@pmv.eu) dans les 3 mois de l'acte |

### 3.3 Prêt Proxi — Bruxelles

| Paramètre | Valeur |
|---|---|
| Plafond emprunteur | 250.000 EUR (tous prêts Proxi confondus) |
| Plafond prêteur | 50.000 EUR/an, max absolu 200.000 EUR |
| Durée | 5 ou 8 ans (fixe) |
| Crédit d'impôt prêteur — années 1-3 | 4%/an |
| Crédit d'impôt prêteur — années suivantes | 2,5%/an |
| Crédit d'impôt majoré (entreprise "exemplaire" social/environnemental) | 50% |
| Garantie en cas de faillite | 30% one-shot (50% si entreprise exemplaire) |
| Gestion | finance&invest.brussels (finance.brussels) |

**Point commun aux 3 dispositifs :** prêt subordonné, entre personne physique (hors activité professionnelle) et PME/indépendant établi dans la région concernée ; société ne peut pas être immobilière de gestion patrimoniale, financière ou cotée.

---

## 4. Garanties publiques et fonds d'investissement régionaux

| Région | Organisme | Mécanisme |
|---|---|---|
| Wallonie | **Sowalfin** + filiales (Novallia, Wallonie Entreprendre) | Garantie bancaire jusqu'à 75-80% du crédit, prêts subordonnés, co-investissement |
| Flandre | **PMV/Participatiemaatschappij Vlaanderen** | Waarborgregeling (garantie), prêts subordonnés (achtergestelde lening), capital-risque (PMV/z) |
| Bruxelles | **finance&invest.brussels** (ex-Finance.brussels/GIMB) | Garantie Brussels Guarantee Fund, prêts Proxi, co-investissement equity |
| Fédéral | **SFPI-FPIM** (Société Fédérale de Participations et d'Investissement) | Fonds fédéraux sectoriels (relance, transition) — souvent en co-investissement avec les régions |

Ces garanties couvrent le prêteur bancaire, pas directement l'emprunteur : elles augmentent la capacité de la PME à obtenir un crédit d'investissement classique en réduisant le risque perçu par la banque.

---

## 5. Instruments de financement — comparatif

| Instrument | Dilution | Remboursement | Usage typique |
|---|---|---|---|
| **Fonds propres (equity)** — business angels, VC | Oui, dès l'entrée | Non (sortie via cession/exit) | Croissance forte, besoin de smart money |
| **Convertible / obligation convertible** | Différée à la conversion | Non si converti, oui si échéance sans conversion | Bridge entre deux tours, valorisation difficile à fixer |
| **SAFE (Simple Agreement for Future Equity)** | Différée | Non | ⚠️ Instrument d'origine US (Y Combinator) — **pas de reconnaissance directe en droit belge** ; en pratique structuré comme obligation convertible ou promesse d'augmentation de capital avec BSA (bon de souscription d'actions) pour produire un effet équivalent. Faire rédiger par un avocat, ne pas utiliser un template SAFE US tel quel. |
| **Dette classique** — crédit d'investissement bancaire | Non | Oui, avec intérêts et covenants | Investissement tangible (matériel, immobilier), cashflow prévisible |
| **Leasing / renting financier** | Non | Oui via loyers | Financement d'actifs mobiliers/matériels |
| **Crowdfunding** | Selon type (equity ou lending) | Selon type | Notoriété, validation marché, montants < 5M EUR |

### Term sheet — points clés à négocier

Valorisation **pre-money** (avant l'entrée de l'investisseur) vs **post-money** (pre-money + montant investi) — la dilution du fondateur = montant investi / valorisation post-money. Toujours faire confirmer le calcul par un tiers avant signature, les erreurs de méthode (fully diluted vs non-diluted, option pool inclus ou non) sont la source n°1 de litige post-closing.

### Crowdfunding — Règlement européen ECSP

Base légale : Règlement (UE) 2020/1503 du 07/10/2020 (European Crowdfunding Service Providers), applicable depuis le 10/11/2021.

- Plateforme doit détenir un agrément **PSFP/ECSP** délivré par l'autorité compétente (en Belgique : **FSMA**), passeportable dans toute l'UE
- Plafond de levée : **5.000.000 EUR par projet sur 12 mois glissants**, à l'échelle de l'UE
- Couvre le crowdequity (souscription de titres) et le crowdlending (prêts rémunérés)
- Au-delà du seuil ECSP ou pour des offres publiques classiques : régime prospectus (Règlement UE 2017/1129), généralement disproportionné pour une PME

---

## 6. Pacte d'actionnaires — clauses essentielles

Document contractuel distinct des statuts, non publié, réglant les rapports entre associés au-delà du cadre légal minimal du CSA.

| Clause | Fonction |
|---|---|
| **Préemption** | Droit de priorité des associés existants en cas de cession de titres par un associé à un tiers |
| **Tag along** (droit de sortie conjointe) | Un associé minoritaire peut exiger de céder ses titres aux mêmes conditions si le majoritaire vend |
| **Drag along** (obligation de sortie conjointe) | Un majoritaire peut forcer les minoritaires à céder leurs titres dans une vente globale de la société |
| **Good leaver / bad leaver** | Conditions de rachat des titres d'un fondateur/dirigeant qui quitte la société, avec décote selon le motif de départ (bad leaver = décote significative, ex. faute grave, concurrence déloyale) |
| **Anti-dilution** (ratchet) | Protection de l'investisseur contre une levée future à valorisation inférieure (down round) — full ratchet ou weighted average |
| **Clause de non-concurrence / non-sollicitation** | Engagement des fondateurs pendant et après leur présence au capital |
| **Gouvernance** | Composition du conseil, matières réservées (réserved matters) nécessitant l'accord de l'investisseur |

---

## WORKFLOW

```
1. QUALIFIER LE BESOIN
   - Montant recherché, horizon (court/moyen/long terme), usage des fonds
   - Stade de l'entreprise (âge, CA, EBITDA, cap table actuelle)
   - Région d'établissement (détermine l'éligibilité aux dispositifs régionaux)

2. CHOISIR LA CATÉGORIE D'INSTRUMENT
   - Dette (capacité de remboursement suffisante, sûretés disponibles) ?
   - Fonds propres (dilution acceptée, besoin de smart money) ?
   - Financement aidé/hybride (société < 4-10 ans, éligible tax shelter ou prêt régional) ?
   → Souvent une combinaison des trois (financement en cascade)

3. VÉRIFIER LES CONDITIONS D'AVANTAGE FISCAL/RÉGIONAL
   - Âge société, taille (micro/petite), secteur non exclu
   - Plafonds société ET plafonds investisseur/prêteur (les deux doivent être respectés)
   - Statut courant du dispositif (certains sont périodiquement suspendus/prolongés)
   - NE JAMAIS garantir l'avantage avant confirmation écrite (attestation, enregistrement PMV/Sowalfin/finance.brussels)

4. STRUCTURER L'OPÉRATION
   - Term sheet (valorisation pre/post-money, montant, instrument, gouvernance)
   - Choix de la forme juridique et de l'instrument (capital, convertible, prêt)
   - Rédaction du pacte d'actionnaires si entrée au capital

5. DUE DILIGENCE
   - Investisseur : revue juridique, fiscale, financière et opérationnelle de la cible
   - Société : mise à jour de la data room (statuts, comptes, contrats clés, litiges, cap table)

6. CLOSING
   - Acte notarié si augmentation de capital ou modification statutaire
   - Signature term sheet + pacte d'actionnaires + documents de prêt le cas échéant
   - Enregistrement auprès de l'organisme régional (Sowalfin/PMV/finance.brussels) si applicable
   - Mise à jour du registre UBO et du registre des actions/parts
```

---

## Checklist documents

- [ ] Business plan à jour (hypothèses financières, plan de trésorerie 3 ans)
- [ ] Comptes annuels (2-3 derniers exercices) et situation intermédiaire récente
- [ ] Cap table actuelle et pro forma post-tour
- [ ] Statuts coordonnés à jour
- [ ] Plan financier (obligatoire à la constitution/augmentation de capital SRL — art. 5:4 CSA)
- [ ] Term sheet signé
- [ ] Pacte d'actionnaires (si entrée au capital de nouveaux investisseurs)
- [ ] Rapport du réviseur d'entreprises (si apport en nature)
- [ ] Data room due diligence (contrats clients/fournisseurs clés, IP, litiges, RH, conformité RGPD/fiscale)
- [ ] Projet d'acte notarié (augmentation de capital / modification statutaire)
- [ ] Attestations fiscales (tax shelter 281.88) ou dossier d'enregistrement (Coup de Pouce/Winwinlening/Proxi)
- [ ] Mise à jour registre UBO post-closing

---

## Glossaire quadrilingue — Financement

| FR | NL | DE | EN |
|---|---|---|---|
| Levée de fonds | Kapitaalophaling | Kapitalbeschaffung | Fundraising |
| Augmentation de capital | Kapitaalverhoging | Kapitalerhöhung | Capital increase |
| Apport en numéraire | Inbreng in geld | Bareinlage | Cash contribution |
| Apport en nature | Inbreng in natura | Sacheinlage | In-kind contribution |
| Rapport du réviseur | Verslag van de commissaris | Prüfungsbericht | Auditor's report |
| Term sheet | Term sheet | Term Sheet | Term sheet |
| Valorisation pré-money | Pre-money waardering | Pre-Money-Bewertung | Pre-money valuation |
| Valorisation post-money | Post-money waardering | Post-Money-Bewertung | Post-money valuation |
| Dilution | Verwatering | Verwässerung | Dilution |
| Pacte d'actionnaires | Aandeelhoudersovereenkomst | Aktionärsvereinbarung / Gesellschaftervereinbarung | Shareholders' agreement |
| Droit de préemption | Voorkooprecht | Vorkaufsrecht | Right of first refusal |
| Clause de sortie conjointe (tag along) | Meeverkooprecht | Mitverkaufsrecht | Tag-along right |
| Clause d'entraînement (drag along) | Meesleeprecht | Mitverkaufspflicht | Drag-along right |
| Bon leaver / mauvais leaver | Good leaver / bad leaver | Good Leaver / Bad Leaver | Good leaver / bad leaver |
| Anti-dilution | Anti-verwateringsclausule | Verwässerungsschutz | Anti-dilution |
| Prêt subordonné | Achtergestelde lening | Nachrangdarlehen | Subordinated loan |
| Crédit d'impôt | Belastingkrediet | Steuergutschrift | Tax credit |
| Réduction d'impôt | Belastingvermindering | Steuerermäßigung | Tax reduction |
| Financement participatif | Crowdfunding | Crowdfunding / Schwarmfinanzierung | Crowdfunding |
| Garantie publique | Overheidswaarborg | Öffentliche Bürgschaft | Public guarantee |
| Due diligence | Due diligence | Due-Diligence-Prüfung | Due diligence |
| Data room | Data room | Datenraum | Data room |
| Registre UBO | UBO-register | UBO-Register | UBO register |

---

## Avertissement

Ce skill fournit une orientation générale, non un conseil juridique, fiscal ou financier personnalisé. Les taux, plafonds et statuts des dispositifs régionaux (Coup de Pouce, Winwinlening, Prêt Proxi) et fédéraux (tax shelter) évoluent par arrêté, circulaire ou loi-programme — **vérifier systématiquement le taux/plafond en vigueur à la date de l'opération** sur les sources officielles (finances.belgium.be, wallonie-entreprendre.be, vlaio.be/pmv.eu, finance.brussels, 1819.brussels). Toute émission de titres, augmentation de capital, pacte d'actionnaires ou prêt structuré doit être rédigé ou validé par un **avocat d'affaires**, un **notaire** (pour les actes authentiques) et un **comptable/fiscaliste** avant signature. Ne jamais garantir l'obtention d'un avantage fiscal ou d'une garantie publique avant confirmation écrite de l'organisme compétent.
