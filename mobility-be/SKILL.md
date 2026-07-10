---
name: mobility-be
metadata:
  last_updated: 2026-07-10
  jurisdiction: Belgium
  source_fork: "romainsimon/paperasse (MIT)"
description: |
  Mobilité PME belge — voitures de société et ATN (formule CO2, coefficient de
  référence 2025/2026), verdissement fiscal (loi du 25/11/2021 : déductibilité
  dégressive thermiques/hybrides jusqu'à 0% en 2028, électriques 100% en 2026
  puis dégressif 2027+), cotisation de solidarité CO2 ONSS, budget mobilité
  (loi du 17/03/2019, 3 piliers), indemnité vélo obligatoire (CCT n°164 CNT,
  depuis le 01/05/2023), bornes de recharge, frais domicile-travail. Ce domaine
  change chaque année (AR, indexation, circulaires) : toujours dater et vérifier
  les montants avant tout conseil chiffré.
---

## Langue · Taal · Sprache · Language

Ce skill répond dans la langue utilisée par l'utilisateur.
**FR** Français · **NL** Nederlands · **DE** Deutsch · **EN** English

Tous les termes techniques → [Glossaire quadrilingue](../terminology/glossary.md) et section 8 ci-dessous.

---

# Mobilité PME — Belgique · Mobiliteit KMO — België · Mobilität KMU — Belgien · Mobility SME — Belgium

## Règle absolue

**La fiscalité mobilité dépend de la date de commande/immatriculation et de la motorisation du véhicule précis.** Le verdissement fiscal (loi du 25/11/2021) crée des régimes transitoires différents selon que le véhicule a été commandé avant le 01/07/2023, entre le 01/07/2023 et le 31/12/2025, ou à partir du 01/01/2026 — et selon qu'il est thermique, hybride (rechargeable ou non) ou 100% électrique. **Toujours demander la date de commande exacte (pas la date de livraison), le type de motorisation et les émissions CO2 (g/km, cycle WLTP) avant tout calcul d'ATN, de déductibilité ou de cotisation CO2.** Ne jamais donner un pourcentage ou un montant définitif sans ces trois données. Ce domaine est réformé quasi chaque année (lois-programmes, indexation ONSS/SPF Finances) : dater toute réponse chiffrée et renvoyer vers le secrétariat social ou le fiscaliste pour la validation finale.

---

## 1. Voiture de société — Avantage de toute nature (ATN)

> L'ATN est ici traité côté **politique mobilité employeur**. Pour l'imposition de l'ATN dans le chef du bénéficiaire (déclaration IPP, autres ATN) → voir [[tax-advisor-be]].

Base légale : art. 36 CIR 1992 ; AR d'exécution CIR 1992, art. 18 §3.

### Formule légale

```
ATN annuel = valeur catalogue × 6/7 × % CO2 × % vétusté (dégressivité âge)
```

- **Valeur catalogue** : prix catalogue TVAC neuf, options incluses, sans remise commerciale.
- **% CO2** (véhicules non électriques) : `5,5% + [(CO2 réel – CO2 référence) × 0,1%]`, plancher 4%, plafond 18%.
- **% vétusté** : dégressif selon l'âge du véhicule depuis 1ère immatriculation (100% la 1ère année → environ 70% après 5 ans, palier tous les 12 mois — barème AR).
- **Véhicules 100% électriques** : % CO2 minimal = 4% (émissions nulles → toujours le plancher).

### Coefficient CO2 de référence — révisé chaque année

| Année de revenus (exercice d'imposition) | Essence/LPG/gaz naturel | Diesel |
|---|---|---|
| 2025 (Ex. imp. 2026) | 71 g/km | 59 g/km |
| 2026 (Ex. imp. 2027) | 70 g/km | 58 g/km |

*Publié chaque année par le SPF Finances (fin d'année N-1 pour l'année N) — **vérifier le taux exact en vigueur au moment du calcul** via fin.belgium.be.*

### ATN minimum forfaitaire (plancher légal)

| Année | ATN minimum annuel |
|---|---|
| 2025 | 1,650 EUR (brut) |
| 2026 | 1,690 EUR (brut) — vérifier indexation définitive |

### Reporting employeur

- **Fiche 281.10** (code 250) : travailleurs salariés.
- **Fiche 281.20** (code 400) : dirigeants d'entreprise.
- Délai : envoi annuel au bénéficiaire + dépôt Belcotax-on-web (échéance habituelle : fin février/début mars de l'année suivante — vérifier le calendrier Belcotax de l'année en cours).
- L'ATN est soumis à l'IPP dans le chef du bénéficiaire et à une **cotisation CAP (Cotisation ATN Patronale / CO2-solidariteitsbijdrage)** dans le chef de l'employeur (voir section 3).

---

## 2. Verdissement fiscal — Déductibilité des frais de voiture (loi du 25/11/2021)

Base légale : Loi du 25/11/2021 « verdissement fiscal et social de la mobilité » (M.B. 03/12/2021), modifiant l'art. 198bis CIR 1992.

**Le régime applicable dépend de la date de COMMANDE (bon de commande signé), pas de la date de livraison ou d'immatriculation.**

### Véhicules thermiques et hybrides (y compris PHEV)

| Date de commande | Déductibilité |
|---|---|
| Avant le 01/07/2023 | Régime CO2 classique maintenu (formule liée aux émissions, jusqu'à 120%/100% selon CO2) — pas d'extinction programmée pour ce parc |
| 01/07/2023 – 31/12/2025 | Régime transitoire dégressif : maximum ~75% en 2025, **maximum 50% en 2026**, maximum 25% en 2027, **0% à partir de 2028** |
| À partir du 01/01/2026 | **100% non déductible dès l'achat** (aucune phase transitoire pour les commandes tardives) |

- **Hybrides rechargeables (PHEV) commandés à partir du 01/01/2023** : les frais de carburant/électricité sont plafonnés à 50% de déductibilité, sauf si la capacité de batterie atteint un seuil minimal (kWh/100 kg) fixé par la loi.
- **Frais de carburant des PHEV acquis/loués/leasés à partir du 01/01/2026** : ne sont plus déductibles du tout comme frais professionnels (seule la part électrique reste traitée comme un véhicule électrique).

### Véhicules 100% électriques (zéro émission)

| Date d'acquisition (achat/leasing/location) | Déductibilité |
|---|---|
| Jusqu'au 31/12/2026 | **100%, taux figé pour toute la durée de vie du véhicule** (pas de dégressivité ultérieure — « grandfathering ») |
| À partir du 01/01/2027 | 95% |
| À partir du 01/01/2028 | 90% |
| À partir du 01/01/2029 | 82,5% |
| À partir du 01/01/2030 | 75% |
| À partir du 01/01/2031 | 67,5% |

⚠️ Calendrier confirmé par plusieurs sources professionnelles (Securex, FLEET, Attentia) pour la réforme entrée en vigueur en 2026 — **vérifier la version consolidée de l'art. 198bis CIR 1992 en vigueur avant d'appliquer un taux à un dossier réel**, ce calendrier a déjà été ajusté par le passé.

### Bornes de recharge — déduction majorée

| Période d'installation | Déductibilité | Conditions |
|---|---|---|
| 01/09/2021 – 31/03/2023 | 200% | Neuve, fixe |
| Depuis le 01/09/2024 | 100% (jusqu'au 31/12/2029), puis 75% dès 2030 | Fixe, intelligente (gestion de capacité), amortie sur min. 5 ans ; 100% si accessible au public |

---

## 3. Cotisation de solidarité CO2 (ONSS/RSZ) — cotisation CAP

Base légale : art. 38 §3ter Loi du 29/06/1981 (charte sécurité sociale).

Due par l'**employeur** pour tout véhicule de société mis à disposition avec usage privé (y compris trajets domicile-travail), en plus de l'ATN dû par le travailleur.

### Formule de base

```
Cotisation mensuelle = MAX{ [(CO2 réel × 9 EUR) − abattement] / 12 × coefficient d'indexation ; minimum légal }
```

Abattement selon motorisation : 768 EUR (essence/LPG/gaz), 600 EUR (diesel), 990 EUR (LPG — variante). Véhicules électriques : formule à part, cotisation minimale uniquement.

### Coefficient d'indexation annuel

| Année | Coefficient |
|---|---|
| 2025 | 1,5948 |
| 2026 | 1,6291 |

### Multiplicateur « verdissement » — véhicules commandés à partir du 01/07/2023

Un multiplicateur pénalisant s'applique en plus de la formule de base pour les véhicules non zéro-émission commandés à partir du 01/07/2023 :

| Année | Multiplicateur |
|---|---|
| 2025 | 2,75 |
| 2026 | 4 |
| 2027+ | 5,5 |

### Cotisation minimale mensuelle 2026

| Catégorie de véhicule | Minimum mensuel 2026 |
|---|---|
| Véhicule non zéro-émission, commandé avant le 01/07/2023 | ~33 EUR (indexé — vérifier montant exact via calculateur ONSS) |
| Véhicule non zéro-émission, commandé à partir du 01/07/2023 | 23,41 EUR |
| Véhicule zéro-émission, commandé à partir du 01/07/2023 | 42,34 EUR |

⚠️ Ces montants minimums évoluent chaque 1er janvier (indexation + paliers de la loi de verdissement) — **toujours confirmer via le calculateur officiel ONSS (socialsecurity.be, instructions DmfA)** avant facturation à un client.

---

## 4. Budget mobilité (loi du 17/03/2019, élargie par la loi-programme du 27/12/2021)

Permet à un travailleur ayant droit à une voiture de société d'échanger cet avantage contre un budget géré en 3 piliers.

### Conditions d'accès

- Le travailleur doit disposer d'une voiture de société **ou** être éligible à en recevoir une (selon la politique de l'employeur), depuis une durée minimale continue chez l'employeur actuel (ou cumul employeurs précédents — vérifier condition exacte en vigueur).
- L'employeur doit avoir mis à disposition des voitures de société pendant une période antérieure minimale (condition d'ancienneté employeur, assouplie par la réforme 2022).

### Montant du budget

- Calculé sur le **TCO (Total Cost of Ownership)** annuel de la voiture de référence : leasing/amortissement, carburant, assurance, cotisation CO2, TVA non déductible — **pas** un pourcentage forfaitaire de la rémunération brute utilisé comme base de calcul (le brut sert de plafond, pas de base).
- Plafonds légaux 2026 (indexés annuellement) : minimum 3,233 EUR/an, maximum 1/5 (20%) de la rémunération annuelle brute totale, plafonné en valeur absolue à 17,244 EUR/an. *Vérifier indexation en vigueur.*

### 3 piliers

| Pilier | Contenu | Traitement fiscal/social |
|---|---|---|
| **1 — Véhicule respectueux de l'environnement** | Voiture zéro émission (ou transitoirement basse émission selon calendrier), facultatif pour l'employeur | Comme une voiture de société (ATN) |
| **2 — Modes doux et logement** | Vélo (achat/leasing/accessoires), transports publics/partagés, abonnement mobilité, remboursement partiel loyer/prêt hypothécaire si domicile proche du travail | **Totalement exonéré** IPP et ONSS |
| **3 — Solde en cash** | Versement automatique du solde non consommé, en fin de période | Exonéré d'IPP mais soumis à une **cotisation spéciale de 38,07%** à charge du travailleur (retenue à la source) |

Le pilier 2 est **légalement obligatoire à proposer** par l'employeur dès lors qu'il instaure un budget mobilité ; le pilier 1 est facultatif ; le pilier 3 est automatique (solde résiduel).

---

## 5. Indemnité vélo — CCT n°164 (Conseil National du Travail)

Base légale : **CCT n°164** du 24/01/2023 (Conseil National du Travail), généralisant l'indemnité vélo à tous les secteurs sans CCT sectorielle ou d'entreprise préexistante. **Entrée en vigueur : 01/05/2023.**

⚠️ Ne pas confondre avec la CCT n°109 (motivation du licenciement) — sujet sans rapport, erreur de référence fréquente.

### Champ d'application

- Obligatoire pour tout employeur du secteur privé dont le secteur (commission paritaire) ou l'entreprise ne prévoit **pas déjà** d'indemnité vélo pour les trajets domicile-lieu de travail.
- Reste supplétive : une CCT sectorielle (CP) ou d'entreprise plus favorable prime.

### Montants (indexés chaque 1er janvier)

| Période | Montant CCT n°164 (plancher) | Plafond exonération fiscale (tous régimes confondus) |
|---|---|---|
| 2023 (entrée en vigueur) | 0,27 EUR/km | 0,27 EUR/km |
| 2025 | ~0,36 EUR/km (montant indexé — vérifier CCT sectorielle applicable) | 0,36 EUR/km |
| 2026 | 0,30 EUR/km (plancher CCT n°164, plafonné à 40 km/jour aller-retour) | **0,37 EUR/km**, plafond annuel 3,690 EUR |

⚠️ Deux échelles coexistent : le **plancher CCT n°164** (obligation minimale employeur, montant propre) et le **plafond d'exonération fiscale/sociale ONSS-IPP** (montant maximal non imposable, quel que soit le régime qui s'applique). Les deux sont indexés séparément — **toujours vérifier les deux valeurs en vigueur** via le SPF Finances (exonération) et la CCT sectorielle applicable au client (plancher).

### Conditions d'exonération

- Trajet domicile-lieu de travail réellement effectué à vélo (y compris vélo électrique/speed pedelec).
- Distance plafonnée pour le calcul de l'exonération selon le régime applicable (ex. 40 km/jour pour la CCT n°164).
- Cumul possible avec transports publics pour un trajet mixte (vélo + train), sur la portion effectivement parcourue à vélo.
- Totalement exonérée d'IPP et de cotisations ONSS si dans les plafonds — au-delà, la partie excédentaire est un avantage imposable.

---

## 6. Frais de déplacement domicile-travail — autres modes

| Mode | Traitement |
|---|---|
| Transports publics (train, bus, tram, métro) | Remboursement intégral exonéré d'IPP et d'ONSS si justifié (abonnement) ; base légale variable selon CP |
| Véhicule privé (mission professionnelle, pas domicile-travail) | Indemnité kilométrique forfaitaire — barème officiel SPF Mobilité/BOSA (circulaire trimestrielle, révisée plusieurs fois par an selon indexation) — **toujours vérifier le montant en vigueur au moment du déplacement**, ce barème change plusieurs fois par an |
| Covoiturage / mobilité partagée (autopartage, trottinette, vélo en libre-service) | Traitement au cas par cas — exonération possible dans le cadre du pilier 2 du budget mobilité ou d'une politique employeur spécifique ; vérifier circulaire applicable |
| Carte carburant / carte de recharge fournie par l'employeur | Composante de l'ATN voiture de société si usage privé ; à ne pas confondre avec un avantage distinct — intégrée dans la valeur catalogue/CO2 du véhicule concerné |

---

## WORKFLOW

```
1. DÉFINIR LA POLITIQUE MOBILITÉ
   - Cartographier les postes éligibles à un véhicule/budget
   - Choisir : voiture de société classique, budget mobilité, ou politique vélo/TP seule
   - Rédiger une politique écrite (car policy) — condition de sécurité juridique

2. CHOISIR VÉHICULE / BUDGET / VÉLO
   - Si véhicule : demander date de commande précise, motorisation, CO2 WLTP
   - Comparer TCO thermique vs électrique sur la durée de détention prévue
   - Si budget mobilité : vérifier conditions d'éligibilité et calculer le TCO de référence
   - Si vélo : vérifier CCT sectorielle applicable avant d'appliquer le plancher CCT n°164

3. CALCULER DÉDUCTIBILITÉ + ATN
   - Déductibilité société : appliquer le tableau verdissement selon date de commande + motorisation
   - ATN travailleur/dirigeant : formule CO2 × 6/7 × coefficient de référence de l'année × vétusté
   - Vérifier le plancher ATN minimum de l'année en cours
   - Préparer fiche 281.10/281.20

4. COTISATION DE SOLIDARITÉ (employeur)
   - Identifier si le véhicule a été commandé avant/après le 01/07/2023 (multiplicateur applicable)
   - Appliquer la formule + coefficient d'indexation + multiplicateur
   - Comparer au minimum légal de l'année

5. ALTERNATIVES
   - Simuler le budget mobilité (piliers 1/2/3) vs voiture classique
   - Simuler indemnité vélo + transports publics seuls (coût employeur minimal, 100% exonéré)
   - Documenter l'impact carbone si politique RSE/CSRD du client

6. CONFORMITÉ CCT VÉLO ET AUTRES OBLIGATIONS
   - Vérifier existence d'une CCT sectorielle vélo antérieure au 01/05/2023 (prime sur CCT n°164)
   - Vérifier égalité de traitement entre travailleurs (pas de politique discriminatoire)
   - Documenter les justificatifs (trajets réels, abonnements, factures vélo)
```

---

## Checklist pratique

- [ ] Statut du travailleur confirmé (salarié / dirigeant) → détermine fiche 281.10 vs 281.20
- [ ] Date de commande exacte du véhicule obtenue (pas la date de livraison/immatriculation)
- [ ] Motorisation et CO2 WLTP confirmés
- [ ] Régime de déductibilité applicable identifié (tableau section 2)
- [ ] Coefficient CO2 de référence de l'année en cours vérifié (fin.belgium.be)
- [ ] ATN calculé avec le plancher minimum de l'année
- [ ] Cotisation de solidarité calculée avec le bon multiplicateur (avant/après 01/07/2023)
- [ ] Politique mobilité écrite existante et à jour vérifiée
- [ ] Éligibilité budget mobilité vérifiée si demandé
- [ ] CCT sectorielle vélo vérifiée avant application du plancher CCT n°164
- [ ] Égalité de traitement entre travailleurs contrôlée
- [ ] Client renvoyé vers secrétariat social/fiscaliste pour validation finale des montants

---

## 8. Glossaire quadrilingue

### Véhicules et fiscalité / Voertuigen en fiscaliteit / Fahrzeuge und Steuern / Vehicles and taxation

| FR | NL | DE | EN |
|----|----|----|-----|
| Avantage de toute nature (ATN) | Voordeel van alle aard (VAA) | Geldwerter Vorteil | Benefit in kind |
| Voiture de société | Bedrijfswagen | Firmenwagen | Company car |
| Valeur catalogue | Cataloguswaarde | Katalogwert | Catalogue value |
| Verdissement fiscal | Fiscale vergroening | Steuerliche Ökologisierung | Tax greening |
| Déductibilité fiscale | Fiscale aftrekbaarheid | Steuerliche Abzugsfähigkeit | Tax deductibility |
| Véhicule zéro émission | Emissievrij voertuig | Emissionsfreies Fahrzeug | Zero-emission vehicle |
| Hybride rechargeable (PHEV) | Plug-in hybride | Plug-in-Hybrid | Plug-in hybrid |
| Coefficient CO2 de référence | CO2-referentie-uitstoot | CO2-Referenzwert | CO2 reference coefficient |

### Cotisations et budget / Bijdragen en budget / Beiträge und Budget / Contributions and budget

| FR | NL | DE | EN |
|----|----|----|-----|
| Cotisation de solidarité CO2 | CO2-solidariteitsbijdrage | CO2-Solidaritätsbeitrag | CO2 solidarity contribution |
| Budget mobilité | Mobiliteitsbudget | Mobilitätsbudget | Mobility budget |
| Pilier (budget mobilité) | Pijler (mobiliteitsbudget) | Säule (Mobilitätsbudget) | Pillar (mobility budget) |
| Cotisation spéciale (pilier 3) | Bijzondere bijdrage (pijler 3) | Sonderbeitrag (Säule 3) | Special contribution (pillar 3) |
| Fiche 281.10 / 281.20 | Fiche 281.10 / 281.20 | Lohnbescheinigung 281.10/281.20 | Tax form 281.10/281.20 |

### Vélo et déplacements / Fiets en verplaatsingen / Fahrrad und Wege / Bicycle and commuting

| FR | NL | DE | EN |
|----|----|----|-----|
| Indemnité vélo | Fietsvergoeding | Fahrradvergütung | Bicycle allowance |
| Trajet domicile-travail | Woon-werkverkeer | Arbeitsweg | Home-to-work commute |
| Convention collective de travail (CCT) | Collectieve arbeidsovereenkomst (CAO) | Kollektivarbeitsvertrag (KAV) | Collective labour agreement (CLA) |
| Borne de recharge | Laadpaal | Ladestation | Charging station |
| Indemnité kilométrique | Kilometervergoeding | Kilometervergütung | Mileage allowance |
| Politique mobilité (car policy) | Mobiliteitsbeleid | Mobilitätsrichtlinie | Mobility policy |

---

## Avertissement

Ce skill fournit une information générale sur la mobilité et sa fiscalité en Belgique, à des fins d'orientation. **Il ne remplace pas un avis d'un secrétariat social agréé, d'un fiscaliste ou d'un expert-comptable.** Les taux, coefficients, montants et calendriers présentés sont ceux connus au 10/07/2026 et évoluent chaque année (indexation, lois-programmes, arrêtés royaux) — **toujours vérifier les valeurs en vigueur** via fin.belgium.be (SPF Finances), socialsecurity.be (ONSS/RSZ) et le Conseil National du Travail (CCT applicables) avant d'appliquer un calcul à un dossier réel. Aucun avantage de toute nature, déductibilité ou cotisation ne doit être communiqué comme définitif sans validation par un professionnel habilité.
