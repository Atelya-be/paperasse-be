---
name: export-be
metadata:
  last_updated: 2026-07-10
  jurisdiction: Belgium
  source_fork: romainsimon/paperasse (MIT)
description: |
  Préparation des opérations d'export pour PME belges. Distingue livraison intra-UE
  (exonération art. 39bis Code TVA, VIES, Intrastat, OSS/IOSS) et export hors UE
  (exonération art. 39, EORI, déclaration douanière DAU/PLDA, origine EUR.1/REX).
  Couvre Incoterms 2020, documents commerciaux (facture, packing list, CMR/B.L/AWB,
  crédit documentaire), financement et assurance-crédit export (Credendo, Finexpo),
  et orientation vers les agences régionales (AWEX, hub.brussels, FIT). Utiliser dès
  qu'une question porte sur export, vente intracommunautaire, Incoterm, EORI, douane,
  TVA export, certificat d'origine ou financement à l'exportation.
---

## Langue · Taal · Sprache · Language

Ce skill répond dans la langue utilisée par l'utilisateur.
**FR** Français · **NL** Nederlands · **DE** Deutsch · **EN** English

Tous les termes techniques → [Glossaire quadrilingue](../terminology/glossary.md) + glossaire export ci-dessous.

---

# Export — PME Belge · Export — Belgische KMO · Export — Belgische KMU · Export — Belgian SME

## Règle absolue

**Toujours distinguer livraison intra-UE et export hors UE avant toute chose : les régimes TVA et douane sont radicalement différents.** Une livraison vers l'Allemagne n'a rien à voir, juridiquement, avec une livraison vers la Suisse ou le Royaume-Uni (pays tiers depuis le Brexit).

Avant de qualifier une opération ou de rédiger une facture, toujours vérifier :
1. **Le statut du client** — assujetti TVA identifié (vérification VIES obligatoire pour toute exonération intra-UE) ou particulier (B2C) ?
2. **L'Incoterm convenu** — il détermine qui organise le transport, qui supporte le risque, et souvent qui est l'exportateur/importateur officiel pour la douane.

Ne jamais confirmer un taux, une exonération ou un code douanier sans base légale citée. En cas de doute sur la qualification bien/service, la classification tarifaire (code SH) ou un régime spécial, orienter vers un déclarant en douane agréé ou le SPF Finances — Douanes et Accises.

---

## 1. Incoterms 2020

Les Incoterms (International Commercial Terms), publiés par la CCI (Chambre de Commerce Internationale), répartissent coûts, risques et formalités entre vendeur et acheteur. Version en vigueur : **Incoterms 2020** (pas de révision majeure annoncée avant 2029).

### Groupe polyvalent — tout mode de transport

| Incoterm | Transfert du risque | Transport organisé par | Formalités export | Formalités import |
|----------|---------------------|------------------------|--------------------|--------------------|
| **EXW** (Ex Works) | À la mise à disposition dans les locaux du vendeur | Acheteur | Acheteur | Acheteur |
| **FCA** (Free Carrier) | À la remise au transporteur désigné par l'acheteur | Acheteur (vendeur si livraison à ses locaux) | Vendeur | Acheteur |
| **CPT** (Carriage Paid To) | À la remise au premier transporteur | Vendeur (paie le transport) | Vendeur | Acheteur |
| **CIP** (Carriage and Insurance Paid To) | Idem CPT | Vendeur (transport + assurance tous risques min. clause A) | Vendeur | Acheteur |
| **DAP** (Delivered At Place) | À l'arrivée, prêt à décharger, non dédouané import | Vendeur | Vendeur | Acheteur |
| **DPU** (Delivered at Place Unloaded) | Après déchargement au lieu convenu | Vendeur | Vendeur | Acheteur |
| **DDP** (Delivered Duty Paid) | À l'arrivée, tout compris, dédouané import | Vendeur | Vendeur | Vendeur |

### Groupe maritime/fluvial uniquement

| Incoterm | Transfert du risque | Transport organisé par |
|----------|---------------------|--------------------------|
| **FAS** (Free Alongside Ship) | Marchandise placée le long du navire | Acheteur |
| **FOB** (Free On Board) | Marchandise chargée à bord | Acheteur |
| **CFR** (Cost and Freight) | Chargement à bord (fret payé par vendeur) | Vendeur (fret uniquement) |
| **CIF** (Cost, Insurance and Freight) | Idem CFR + assurance minimale (clause C) | Vendeur (fret + assurance min.) |

**Piège fréquent :** FOB/CIF utilisés à tort pour du transport conteneurisé/multimodal — préférer FCA/CPT/CIP dans ce cas (recommandation CCI elle-même). DDP expose le vendeur belge à des obligations d'immatriculation TVA/douane dans le pays de destination — à éviter sans structure locale.

---

## 2. Livraison intra-UE — TVA

### 2.1 Exonération art. 39bis Code TVA (B2B)

Base légale : **article 39bis du Code de la TVA** (transposition art. 138 Directive 2006/112/CE).

Conditions cumulatives pour facturer **hors TVA** :
1. Le client est **assujetti identifié à la TVA** dans un autre État membre (ou personne morale non assujettie tenue de soumettre ses acquisitions à la TVA).
2. Le **numéro de TVA du client est validé sur VIES** (système d'échange d'informations TVA de la Commission européenne) — vérification obligatoire, à conserver comme preuve (capture d'écran datée ou consultation via l'application VIES SPF Finances).
3. Le vendeur **prouve le transport effectif** des biens vers l'autre État membre (CMR signée, bon de livraison, confirmation du transporteur, preuve de paiement — la charge de la preuve incombe au vendeur).
4. La facture porte la mention **« Exonération TVA, art. 39bis du Code de la TVA »** et les deux numéros de TVA (vendeur + acheteur).

Sans preuve de transport valable, l'administration peut réclamer la TVA a posteriori + amende + intérêts de retard.

### 2.2 Autoliquidation côté acheteur

L'acheteur assujetti taxe lui-même l'acquisition intracommunautaire dans son propre pays (mécanisme d'autoliquidation / reverse charge) — pas de TVA belge facturée, pas de TVA étrangère collectée par le vendeur belge. Si c'est la PME belge qui **acquiert** des biens dans un autre État membre, elle applique symétriquement l'autoliquidation sur sa déclaration périodique belge (grilles 86/87 en opération, 55 en TVA due, 59 en TVA déductible si droit à déduction).

### 2.3 Déclarations

- **Déclaration TVA périodique** (mensuelle ou trimestrielle selon régime) via Intervat — case 46 pour les livraisons intracommunautaires exonérées.
- **Relevé intracommunautaire** (« listing » des livraisons intracommunautaires) — obligatoire dès qu'une livraison intra-UE exonérée a été réalisée, périodicité alignée sur la déclaration TVA.
- **Intrastat** (déclaration statistique des flux physiques de marchandises entre États membres, gérée par la Banque nationale de Belgique via la plateforme OneGate) — obligatoire dès dépassement d'un seuil annuel par flux :

| Flux | Seuil 2025 (déclenche l'obligation mensuelle) |
|------|-----------------------------------------------|
| Arrivées (achats intra-UE) | 1 500 000 EUR |
| Expéditions (ventes intra-UE) | 1 000 000 EUR |

Seuils inchangés depuis 2024 — à revérifier chaque année sur nbb.be (Intrastat). Une fois le seuil franchi un mois donné, la déclaration Intrastat devient mensuelle et continue même les mois sans opération (déclaration « nihil »).

### 2.4 Vente à distance B2C — guichet unique OSS/IOSS

Pour les **ventes B2C à distance** (biens vendus à des particuliers dans d'autres États membres, livraison depuis la Belgique) :
- **Seuil unique de 10 000 EUR HT/an**, apprécié globalement sur l'ensemble des ventes à distance intra-UE + services électroniques B2C. En dessous : TVA belge s'applique. Au-dessus : TVA du pays de consommation, déclarée via le **guichet unique OSS-UE** (déclaration trimestrielle, un seul enregistrement pour toute l'UE) plutôt qu'une identification TVA dans chaque État membre.
- **IOSS** (Import One-Stop-Shop) : régime distinct pour la vente à distance de biens de faible valeur (≤ 150 EUR) importés de pays tiers vers des consommateurs UE — déclaration mensuelle. Pertinent pour une PME belge qui importe puis revend à distance à des particuliers UE, ou qui vend en dropshipping depuis un pays tiers.

> **Changement en cours (2026)** : l'UE supprime la franchise douanière de 150 EUR pour les envois de faible valeur importés de pays tiers, remplacée par un droit forfaitaire de 3 EUR par ligne de produit, à partir du **1er juillet 2026** (période transitoire jusqu'en 2028). Ce changement touche les flux d'import à bas montant (y compris IOSS) mais ne modifie pas les mécanismes TVA existants — à surveiller si la PME importe des composants ou marchandises de pays tiers en petites valeurs. *Date d'entrée en vigueur à reconfirmer sur ec.europa.eu/taxation_customs — mesure récente.*

Pour toute qualification fine (immobilier, opérations triangulaires, régimes particuliers), voir `vat-decision-be`.

---

## 3. Export hors UE

### 3.1 Exonération art. 39 Code TVA

Base légale : **article 39 du Code de la TVA** (transposition art. 146 Directive 2006/112/CE). Toute livraison de biens expédiés ou transportés hors UE par le vendeur (ou pour son compte) est exonérée de TVA belge — le vendeur conserve son droit à déduction de la TVA amont.

**Preuve de l'exportation** — élément central, la charge de la preuve incombe au vendeur :
- **DAU (Document Administratif Unique)** établi au bureau de douane de sortie de l'UE, avec le nom du vendeur belge mentionné comme **exportateur** — sans cette mention, la preuve peut être contestée par l'administration.
- Documents complémentaires : documents de transport, bons de commande, preuve de paiement.
- Sans preuve valable : la TVA redevient exigible + amende + intérêts.

Facture : mention **« Exonération TVA, art. 39 du Code de la TVA »**, pas de numéro TVA acheteur à valider (client hors UE, pas de VIES).

### 3.2 Numéro EORI

**EORI** (Economic Operator Registration and Identification) : identifiant obligatoire pour toute entreprise qui importe ou exporte des marchandises depuis/vers l'extérieur de l'UE.

- Pour une entreprise belge, **le numéro EORI correspond au numéro d'entreprise BCE précédé de « BE »** — pas de nouveau numéro à demander dans le cas standard, une activation/enregistrement préalable auprès du SPF Finances — Douanes et Accises reste nécessaire avant la première déclaration.
- **Pas nécessaire pour les échanges intra-UE** — uniquement pour les opérations avec des pays tiers (y compris Royaume-Uni depuis le Brexit).
- Vérifiable via le système européen EORI (validation en ligne, base ec.europa.eu).

### 3.3 Déclaration en douane

- **PLDA** (Paperless Douane et Accises) : système belge de déclaration en douane électronique, identifie l'entreprise via son numéro EORI. Toute exportation hors UE nécessite une déclaration en douane (le **DAU**) déposée via PLDA.
- Classification tarifaire : chaque marchandise doit être rattachée à un **code SH/NC** (Système Harmonisé / Nomenclature Combinée) — détermine droits de douane éventuels à l'import dans le pays de destination et contrôles export (biens à double usage, embargos, licences).
- **Contrôle à l'exportation** : vérifier systématiquement l'absence de sanctions internationales, d'embargo ou de besoin de licence (biens à double usage — Règlement UE 2021/821) pour le pays et le produit concernés avant expédition. En cas de doute → SPF Économie (Service Licences).

### 3.4 Origine préférentielle

Nécessaire pour faire bénéficier le client d'un tarif préférentiel dans le cadre d'un accord de libre-échange UE :
- **Certificat de circulation EUR.1** : délivré par l'Administration des Douanes et Accises belge (accords de première génération) — demande avant expédition.
- **Système REX** (Registered Exporter / auto-certification) : pour les accords plus récents, l'exportateur enregistré appose lui-même une **déclaration d'origine** (« attestation d'origine ») sur la facture ou un document commercial, sans passer par la douane à chaque envoi. Enregistrement préalable requis auprès de l'Administration des Douanes et Accises.
- Certificat d'origine « non préférentiel » (usage commercial général, pas d'avantage tarifaire) : délivré par les Chambres de Commerce (CCI).

---

## 4. Documents commerciaux

| Document | Rôle |
|----------|------|
| **Facture commerciale** | Base de la transaction — mentions TVA (art. 39/39bis), Incoterm, description, valeur, origine |
| **Packing list** | Détail du contenu, poids, dimensions par colis — utilisé par la douane et le transporteur |
| **Certificat d'origine** (CCI, EUR.1, attestation REX) | Prouve l'origine des marchandises — préférentielle ou non |
| **CMR** | Lettre de voiture — transport routier international (Convention CMR 1956) |
| **B/L** (Bill of Lading) | Connaissement maritime — titre de propriété + preuve de contrat de transport |
| **AWB** (Air Waybill) | Lettre de transport aérien — non négociable, preuve de contrat |
| **Crédit documentaire (L/C)** | Garantie de paiement bancaire conditionnée à la remise de documents conformes — utile pour clients à risque ou pays sensibles |
| **DAU** | Document administratif unique — déclaration douanière export/import hors UE |
| **Certificat sanitaire/phytosanitaire, CITES, etc.** | Selon nature du produit (alimentaire, végétal, faune protégée) — organismes sectoriels compétents (AFSCA, etc.) |

---

## 5. Financement et assurance export

- **Credendo** — assureur-crédit public belge (4e groupe européen d'assurance-crédit), couvre les risques commerciaux et politiques à l'export : assurance-crédit acheteur, assurance-crédit fournisseur, garanties financières, financement moyen/long terme. Pertinent dès qu'il y a un risque de non-paiement (nouveau marché, client non noté, pays instable).
- **Finexpo** — comité consultatif interministériel (SPF Affaires étrangères, Finances, Économie, Régions, Credendo) qui étudie les dossiers d'aide publique au crédit export, notamment stabilisation de taux d'intérêt (TICR) pour financement de biens d'équipement et services associés — utile pour contrats à l'exportation de valeur significative avec financement.
- Autres pistes : garanties bancaires à l'export, factoring export, aides régionales à l'internationalisation (subsides missions commerciales, primes export) via AWEX/hub.brussels/FIT.

---

## 6. Orientation régionale

L'accompagnement à l'export est une **compétence régionale** en Belgique — pas d'organisme fédéral unique.

| Région | Agence | Rôle |
|--------|--------|------|
| Wallonie | **AWEX** (Agence wallonne à l'Exportation et aux Investissements étrangers) | Guichet unique PME wallonnes à l'international — missions commerciales, aides, attachés économiques et commerciaux (AEC) à l'étranger |
| Bruxelles-Capitale | **hub.brussels** | Fusion impulse.brussels/Brussels Invest & Export — accompagnement entreprises bruxelloises, export et attraction d'investissements |
| Flandre | **FIT** (Flanders Investment & Trade) | Réseau de représentants économiques flamands, missions, aides export |

Les trois agences coopèrent avec l'**Agence belge du Commerce extérieur** (missions économiques belges, sous égide princière/royale) et le SPF Affaires étrangères — Commerce extérieur.

---

## WORKFLOW

```
1. QUALIFIER LA DESTINATION
   - UE (intra-communautaire) ou hors UE (pays tiers) ?
   - Royaume-Uni = hors UE depuis le Brexit
   - B2B (assujetti) ou B2C (particulier) ?

2. CONVENIR DE L'INCOTERM (2020)
   - Qui organise le transport ? Qui supporte le risque et à quel moment ?
   - Qui est l'exportateur/importateur officiel pour la douane ?
   - Éviter DDP sans structure locale dans le pays de destination

3. DÉTERMINER LE RÉGIME TVA
   - Intra-UE B2B : art. 39bis — vérifier VIES + preuve de transport
   - Intra-UE B2C à distance : seuil 10 000 EUR → TVA belge ou OSS
   - Hors UE : art. 39 — preuve d'exportation (DAU) obligatoire
   - Cas complexe (triangulaire, immobilier, régime particulier) → vat-decision-be

4. DOUANE / EORI (uniquement hors UE)
   - Numéro EORI actif (BE + numéro BCE)
   - Code SH/NC du produit — droits de douane et contrôles associés
   - Vérifier sanctions/embargo/licence (biens à double usage)
   - Déclaration DAU via PLDA

5. PRÉPARER LES DOCUMENTS
   - Facture commerciale (mention TVA correcte) + packing list
   - Document de transport (CMR/B.L/AWB) selon mode
   - Origine si avantage tarifaire visé (EUR.1 ou attestation REX)
   - Certificats sectoriels si produit réglementé

6. FINANCEMENT / ASSURANCE (si pertinent)
   - Risque de non-paiement ou pays sensible → Credendo
   - Contrat de valeur significative avec financement → Finexpo
   - Garantie bancaire, crédit documentaire si client/pays à risque

7. ORIENTATION RÉGIONALE
   - Wallonie → AWEX | Bruxelles → hub.brussels | Flandre → FIT
   - Missions commerciales, aides, attachés économiques locaux
```

---

## Checklist documents par expédition

- [ ] Statut du client vérifié (assujetti VIES si UE, ou hors UE)
- [ ] Incoterm 2020 défini et documenté dans le contrat/la commande
- [ ] Régime TVA déterminé (art. 39bis / art. 39 / OSS / TVA belge) et mention facture correcte
- [ ] Preuve de transport ou d'exportation conservée (CMR, DAU avec mention exportateur, etc.)
- [ ] Numéro EORI actif si hors UE
- [ ] Code SH/NC identifié — droits de douane et contrôles export vérifiés
- [ ] Sanctions/embargo/licence double usage vérifiés si pays ou produit sensible
- [ ] Facture commerciale + packing list préparées
- [ ] Document de transport émis (CMR/B.L/AWB)
- [ ] Certificat d'origine ou attestation REX si avantage tarifaire visé
- [ ] Certificats sectoriels obtenus si produit réglementé (alimentaire, phyto, CITES...)
- [ ] Intrastat vérifié si seuil 2025 (1 500 000 EUR arrivées / 1 000 000 EUR expéditions) dépassé
- [ ] Risque de paiement évalué — assurance-crédit (Credendo) envisagée si pertinent
- [ ] Contact pris avec l'agence régionale compétente si primo-exportateur

---

## Glossaire export — quadrilingue

| FR | NL | DE | EN |
|----|----|----|-----|
| Livraison intracommunautaire | Intracommunautaire levering | Innergemeinschaftliche Lieferung | Intra-Community supply |
| Exportation (hors UE) | Uitvoer | Ausfuhr | Export |
| Numéro EORI | EORI-nummer | EORI-Nummer | EORI number |
| Document administratif unique (DAU) | Enig document | Einheitspapier | Single Administrative Document (SAD) |
| Certificat d'origine | Certificaat van oorsprong | Ursprungszeugnis | Certificate of origin |
| Exportateur enregistré (REX) | Geregistreerde exporteur (REX) | Registrierter Ausführer (REX) | Registered exporter (REX) |
| Autoliquidation | Verlegging van heffing | Reverse-Charge-Verfahren | Reverse charge |
| Relevé intracommunautaire | Intracommunautaire opgave | Zusammenfassende Meldung | EC sales list |
| Guichet unique (OSS) | One Stop Shop (OSS) | Einzige Anlaufstelle (OSS) | One-Stop-Shop (OSS) |
| Assurance-crédit export | Exportkredietverzekering | Exportkreditversicherung | Export credit insurance |
| Crédit documentaire | Documentair krediet | Dokumentenakkreditiv | Letter of credit (L/C) |
| Lettre de voiture (CMR) | Vrachtbrief (CMR) | Frachtbrief (CMR) | Consignment note (CMR) |
| Connaissement (B/L) | Cognossement | Konnossement | Bill of lading (B/L) |
| Droits de douane | Douanerechten | Zölle | Customs duties |
| Bien à double usage | Product voor tweeërlei gebruik | Gut mit doppeltem Verwendungszweck | Dual-use goods |

---

## Avertissement

Ce skill est un outil de préparation et d'orientation, pas un avis juridique, fiscal ou douanier définitif. Les seuils (Intrastat, OSS), taux, procédures et listes de sanctions évoluent régulièrement — toujours vérifier les montants et références légales en vigueur sur les sources officielles (SPF Finances, finances.belgium.be — Douanes et Accises, awex-export.be, hub.brussels, fitagency.com, ec.europa.eu — Taxation and Customs Union) avant toute décision. Pour la classification tarifaire, un régime douanier complexe, une opération TVA triangulaire ou un dossier de financement export, faire valider par un déclarant en douane agréé, un fiscaliste ou l'agence régionale compétente.
