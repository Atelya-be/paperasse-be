---
name: cashflow-be
metadata:
  last_updated: 2026-07-10
  jurisdiction: Belgium
  source_fork: "romainsimon/paperasse (MIT)"
description: |
  Prévision de trésorerie et pilotage du cash pour PME belges. Plan glissant à 13 semaines et
  mensuel à 12 mois, intégration des échéances fiscales et sociales réelles (TVA, ONSS
  indépendants/employeur, précomptes, versements anticipés IPP/ISOC), délais de paiement B2B/B2G
  (loi du 2/8/2002 modifiée par la loi du 14/8/2021), BFR, DSO/DPO, scénarios de stress et seuils
  d'alerte. Utiliser dès qu'une question porte sur trésorerie, cash-flow, plan de trésorerie,
  liquidité, BFR, échéancier, relance, escompte, factoring, crédit de caisse ou risque de rupture
  de trésorerie.
---

## Langue · Taal · Sprache · Language

Ce skill répond dans la langue utilisée par l'utilisateur.
**FR** Français (défaut) · **NL** Nederlands · **DE** Deutsch · **EN** English

Tous les termes techniques → [Glossaire quadrilingue](../terminology/glossary.md) + glossaire cash-flow en fin de document.

---

# Trésorerie PME — Belgique · Kasstroom KMO — België · Liquiditätsplanung KMU — Belgien

## Règle absolue

**Une prévision de trésorerie n'est jamais fiable si elle ignore les échéances fiscales et sociales réelles de l'entreprise.** Ne jamais produire un plan de trésorerie sans avoir intégré explicitement : TVA (périodicité, délai de dépôt/paiement, acomptes), ONSS (indépendant et/ou employeur, provisoire + régularisation), précompte professionnel, versements anticipés IPP/ISOC, et les échéances d'emprunt en cours. Un plan qui ne montre que les encaissements/décaissements commerciaux donne une fausse impression de liquidité — la fiscalité et le social sont souvent la cause du défaut de paiement, pas les clients.

Ne jamais initier, valider ou exécuter un paiement ou un virement bancaire. Ce skill produit des prévisions et des recommandations ; l'exécution reste entièrement entre les mains de l'utilisateur.

---

## Prérequis — collecte des données

Avant toute prévision, demander :

- Solde bancaire réel actuel (tous comptes), pas le solde comptable
- Créances clients détaillées (échéancier, ancienneté, probabilité de paiement)
- Dettes fournisseurs détaillées (échéancier, conditions négociées)
- Charges fixes récurrentes (loyer, salaires, abonnements, leasing)
- Situation ONSS (indépendant à titre principal/complémentaire, ou employeur avec DmfA)
- Régime TVA (mensuel/trimestriel/franchise) et solde TVA en cours
- Emprunts en cours (échéancier de remboursement, crédit de caisse, ligne straight loan)
- Versements anticipés déjà effectués pour l'exercice en cours
- Investissements ou désinvestissements planifiés

**Ne jamais confondre résultat comptable et trésorerie** : un bénéfice ne garantit pas la liquidité (BFR en hausse, TVA à décaisser, amortissements non cash).

---

## Les deux horizons de prévision

| Horizon | Fréquence | Usage |
|---|---|---|
| **13 semaines glissantes** | Mise à jour hebdomadaire | Pilotage opérationnel — détecter une rupture de trésorerie à J+30/60/90 |
| **12 mois glissants** | Mise à jour mensuelle | Pilotage stratégique — négociation bancaire, décisions d'investissement, budget |

Le plan à 13 semaines est la référence pour toute PME sous tension de liquidité : il capture les échéances fiscales/sociales précises (TVA le 20 ou le 25, ONSS le 5, versements anticipés à date fixe) que le plan mensuel lisse et masque.

### Modèle de plan

| Bloc | Contrôle |
|---|---|
| Entrées | probabilité d'encaissement, date de valeur réelle (pas la date de facture), TVA incluse/exclue |
| Sorties incompressibles | ONSS, précompte professionnel, TVA due, loyer, salaires nets, échéances d'emprunt |
| Sorties négociables | fournisseurs non critiques, investissements différables |
| Scénarios | base, retard clients +30j, baisse de CA -20%, investissement, choc fournisseur |

Produire un solde de trésorerie cumulé semaine par semaine, avec seuil minimum, alertes et actions.

---

## TVA — impact cash

> Ce skill traite la TVA sous l'angle **trésorerie** (échéances, décaissements). Pour le calcul, la déclaration et les écritures TVA → voir [[accountant-be]] ; pour le choix franchise vs régime normal → voir [[small-business-vat-be]].

Base légale : Code TVA belge (CTVA), AR n°1 du 29/12/1992. Réforme « nouvelle chaîne TVA » : loi du 12/03/2023 et AR d'exécution, entrée en vigueur 01/01/2025 (finances.belgium.be).

### Périodicité et seuils

| Régime | Condition | Fréquence |
|---|---|---|
| Trimestriel | CA annuel ≤ 2,5 M EUR (hors secteurs à risque de fraude exclus du régime) | Trimestrielle |
| Mensuel | CA annuel > 2,5 M EUR, ou option volontaire, ou secteur à risque | Mensuelle |
| Franchise de taxe petite entreprise | CA annuel ≤ 25 000 EUR (seuil 2025 — augmentation progressive annoncée de +1 000 EUR/an à partir de 2026 vers 30 000 EUR d'ici 2031, à confirmer chaque année) | Pas de déclaration périodique |

### Délais de dépôt et de paiement (depuis le 01/01/2025)

| Déposant | Délai dépôt + paiement |
|---|---|
| **Mensuel** | 20e jour du mois suivant la période (inchangé) |
| **Trimestriel** | **25e jour** du mois suivant le trimestre (porté de 20 à 25 par la réforme de la chaîne TVA ; tolérance de report transitoire expirée le 30/09/2025 — le délai du 25 est ferme depuis le 01/10/2025) |

### Acompte de décembre — supprimé (pas depuis 2025)

**Correction d'hypothèse fréquente :** l'acompte de décembre TVA (trimestriel comme mensuel) a été supprimé par l'AR du 29/03/2021 (mesure de soutien COVID-19, abrogeant l'art. 19 §1 et §2 de l'AR n°1), et cette suppression est restée définitive — elle n'est pas liée à la réforme « chaîne TVA » de 2025. Un plan de trésorerie ne doit donc **plus** provisionner d'acompte décembre TVA, quelle que soit la périodicité. Vérifier néanmoins la situation individuelle si l'entreprise a un historique de dettes TVA (régime dérogatoire possible).

### Impact cash à modéliser

- TVA collectée sur ventes = dette envers l'État, disponible en trésorerie jusqu'au paiement → ne jamais la consommer comme si c'était du résultat
- TVA déductible sur achats = créance récupérable, décale la sortie de cash nette
- Remboursement de crédit TVA : délai administratif (souvent 1 à 3 mois) — ne pas le compter comme entrée immédiate
- Listing annuel clients (31 mars) et listing intracommunautaire : pas d'impact cash direct mais déclenchent des contrôles si absents

---

## ONSS — impact cash

> Angle **trésorerie** ici (échéances, provisions). Pour le calcul détaillé des cotisations sociales indépendant → voir [[self-employed-social-be]] ; pour les cotisations employeur, Dimona/DmfA → voir [[employment-law-be]].

### Indépendant (INASTI/RSVZ)

Cotisations trimestrielles **provisoires** calculées sur les revenus de référence (année N-3 en début d'activité, puis ajustées), suivies d'une **régularisation** 2 à 3 ans plus tard quand les revenus réels sont connus.

| Échéance trimestrielle | Date limite |
|---|---|
| Q1 | 31 mars |
| Q2 | 30 juin |
| Q3 | 30 septembre |
| Q4 | 31 décembre |

**Piège de trésorerie classique :** une régularisation positive (revenus réels > estimation) peut tomber 2-3 ans après une année de forte croissance, alors que la trésorerie de l'entreprise a déjà absorbé cette croissance ailleurs (stock, embauche, investissement). Toujours provisionner une réserve de régularisation ONSS indépendant dans le plan à 12 mois, même en l'absence d'appel de cotisation immédiat. Majoration de retard : 3%/trimestre.

### Employeur (ONSS/RSZ)

- Cotisations patronales : **~25%** du brut (secteur privé marchand) ; **~32%** (non-marchand) — taux global, variable selon réductions groupe-cible applicables
- Cotisations salariales : **13,07%** (précomptées, neutres pour l'employeur en cash mais à ne pas oublier dans le brut versé)
- Paiement : **provisions mensuelles au 5 du mois** pour la majorité des employeurs, régularisées trimestriellement via la **DmfA**
- Plafonnement cotisations patronales sur hauts salaires : depuis le 01/07/2025, plus de cotisation patronale ONSS au-delà de 85 000 EUR/trimestre de rémunération

### Provisions obligatoires à intégrer au plan de trésorerie employeur

| Provision | Montant | Décaissement |
|---|---|---|
| Pécule de vacances simple + double (employés) | ~92% du salaire mensuel brut (double pécule) | Mai-juin de l'année suivante — provisionner 1/12e chaque mois |
| Pécule de vacances (ouvriers) | Cotisation additionnelle ~10,27% collectée via décompte annuel (Office National des Vacances Annuelles) | Prélevée par l'ONVA, pas décaissée directement par l'employeur |
| Prime de fin d'année (13e mois) | Selon CP applicable (souvent conventionnelle, pas légale) | Novembre-décembre — provisionner sur l'année |
| Précompte professionnel | Barème SPF Finances, retenu sur chaque paie | Reversement mensuel (déclaration 274.X) ou trimestriel si < 1 000 EUR/mois |

---

## Versements anticipés IPP/ISOC — échéances et majoration

Base légale : CIR 1992, art. 157-168 (majoration pour absence de versements anticipés).

| Versement | Date limite (exercice sur année civile) |
|---|---|
| VA1 | 10 avril |
| VA2 | 10 juillet |
| VA3 | 10 octobre |
| VA4 | 20 décembre |

Les 4 versements ne pèsent pas le même poids dans la réduction de majoration (VA4 a le bonus le plus élevé, VA1 le plus faible — le calcul exact dépend du taux de référence BCE publié chaque trimestre par le SPF Finances, à vérifier au moment du calcul).

**Majoration si absence de VA :** calculée sur base du taux de référence BCE (taux de base) + marge fixée par arrêté royal, publiée chaque année — actuellement de l'ordre de plusieurs points de pourcentage. **Ne jamais annoncer un taux de majoration précis sans vérifier le taux BCE du trimestre en cours sur finances.belgium.be** : ce taux varie et un chiffre daté induit l'utilisateur en erreur.

**Impact trésorerie :** les VA sont un choix de gestion de cash, pas une obligation stricte — une société ou un indépendant en tension de liquidité peut choisir de ne pas verser et d'absorber la majoration plutôt que de créer un trou de trésorerie immédiat. Toujours chiffrer les deux scénarios (VA payé vs majoration) avant de trancher.

---

## Délais de paiement B2B/B2G et BFR

Base légale : loi du 02/08/2002 concernant la lutte contre le retard de paiement dans les transactions commerciales, modifiée en profondeur par la **loi du 14/08/2021** (entrée en vigueur 01/02/2022).

### Règles clés depuis la réforme 2021-2022

- **Plafond légal B2B : 60 jours calendrier** maximum à dater de la réception de la facture par le débiteur, même en cas d'accord contractuel contraire
- Sans accord explicite : délai par défaut de **30 jours calendrier**
- Interdiction de fixer contractuellement une date de réception de facture artificielle pour retarder le point de départ du délai
- La règle des 60 jours max s'applique désormais à toutes les transactions commerciales, quelle que soit la taille des entreprises (avant 2021, seule une limite indicative existait)
- **B2G (marchés publics)** : délai de paiement de 30 jours (60 jours si nature du marché le justifie)
- Taux d'intérêt de retard légal : taux de référence BCE + 8 points (loi 2002 modifiée) — à vérifier chaque semestre auprès du SPF Économie
- Indemnité forfaitaire de recouvrement : 40 EUR automatique, sans mise en demeure, dès le premier jour de retard

### BFR — Besoin en Fonds de Roulement

```
BFR = Stocks + Créances clients (DSO) − Dettes fournisseurs (DPO)
```

Un BFR positif et croissant est le signal d'alerte le plus fiable d'une PME en croissance qui va manquer de cash malgré un compte de résultat sain — la croissance du CA gonfle mécaniquement les créances avant que les encaissements ne suivent.

### DSO / DPO

```
DSO (Days Sales Outstanding) = (Créances clients / CA TTC) × 365
DPO (Days Payable Outstanding) = (Dettes fournisseurs / Achats TTC) × 365
```

Objectif structurel sain pour une PME belge : DSO < délai de paiement contractuel accordé (signal de retards clients), DPO proche mais ≤ 60 jours (plafond légal — ne pas construire un modèle de trésorerie qui dépend de dépasser ce plafond).

---

## Échéanciers clients/fournisseurs et leviers de trésorerie

| Levier | Usage | Coût/risque |
|---|---|---|
| **Relance structurée** | J-3 (rappel amiable), J+1 (relance), J+15 (mise en demeure), J+30 (recouvrement/huissier) | Coût faible, à automatiser en priorité |
| **Escompte pour paiement anticipé** | Réduction (souvent 1-3%) contre paiement avant échéance | Coût direct sur marge — comparer au coût du crédit de caisse évité |
| **Factoring / affacturage** | Cession de créances à un factor contre avance de trésorerie immédiate | Coût de commission + intérêt — utile si DSO structurellement long et créances de qualité |
| **Crédit de caisse** | Ligne de trésorerie court terme bancaire, tirage/remboursement flexible | Intérêt sur encours + commission de réserve — couvre les pics du plan 13 semaines |
| **Straight loan** | Crédit court terme à taux fixe pour un montant/durée déterminés | Taux généralement plus bas que crédit de caisse si besoin prévisible et daté |
| **Échelonnement fournisseurs** | Négociation d'un plan de paiement avec un fournisseur clé | Risque relationnel — à réserver aux tensions ponctuelles documentées |
| **Report d'échéances fiscales/sociales** | Plan d'apurement TVA/ONSS via SPF Finances ou caisse d'assurances sociales | Dernier recours — intérêts de retard, signal négatif pour financeurs |

Ne jamais recommander l'escompte ou le factoring sans avoir chiffré le coût réel en équivalent taux annuel et l'avoir comparé au coût du crédit de caisse disponible.

---

## Scénarios de stress et seuils d'alerte

| Scénario | Hypothèse | Action déclenchée |
|---|---|---|
| **Base** | Encaissements/décaissements au rythme observé | Suivi normal |
| **Mois difficile** | -20% à -30% d'encaissements clients sur 4-8 semaines | Activer coussin de sécurité, geler dépenses non engagées |
| **Retard clients généralisé** | DSO +15 à +30 jours sur le portefeuille | Relances accélérées, évaluer factoring ponctuel |
| **Choc fournisseur** | Rupture d'approvisionnement ou hausse de prix brutale | Renégocier délais fournisseurs, activer ligne de crédit |
| **Investissement engagé** | Sortie de cash importante planifiée (équipement, embauche) | Vérifier le solde minimum post-investissement sur 13 semaines |

**Coussin de sécurité recommandé :** a minima 1 à 3 mois de charges fixes incompressibles (salaires, loyer, ONSS, TVA prévisible) en trésorerie disponible ou en ligne de crédit non tirée — le chiffre exact dépend du secteur et de la saisonnalité, à définir avec l'utilisateur, jamais imposé par défaut.

**Seuil d'alerte :** déclencher une alerte dès que le solde de trésorerie prévisionnel cumulé (13 semaines) passe sous le seuil défini avec l'entreprise, ou dès qu'une échéance fiscale/sociale incompressible n'est plus couverte par le solde disponible à sa date d'exigibilité.

---

## Intégration future — piste non implémentée

Une synchronisation via l'**API Qonto** (webhooks transactions, solde en temps réel) permettrait d'alimenter automatiquement le plan à 13 semaines avec les encaissements/décaissements réels au lieu de saisies manuelles. Cette intégration n'est **pas implémentée** dans ce skill — elle est mentionnée comme piste d'évolution technique à évaluer séparément (connecteur API, mapping des catégories de transactions, fréquence de synchronisation). Ne pas présenter cette intégration comme disponible.

---

## WORKFLOW

```
1. COLLECTER
   - Solde bancaire réel (tous comptes)
   - Créances clients détaillées (échéancier, ancienneté)
   - Dettes fournisseurs détaillées (échéancier)
   - Charges fixes récurrentes, emprunts en cours

2. POSER L'ÉCHÉANCIER ENTRÉES-SORTIES À 13 SEMAINES
   - Semaine par semaine : encaissements probabilisés, décaissements incompressibles
   - Solde cumulé, pas seulement le flux hebdomadaire

3. INTÉGRER LES ÉCHÉANCES FISCALES ET SOCIALES RÉELLES
   - TVA : date de dépôt/paiement selon régime (20 mensuel / 25 trimestriel), pas d'acompte décembre
   - ONSS indépendant : trimestriel provisoire (31/03, 30/06, 30/09, 31/12) + réserve régularisation
   - ONSS employeur : provisions mensuelles (5 du mois) + DmfA trimestrielle + pécule vacances/13e mois
   - Versements anticipés IPP/ISOC : 10/04, 10/07, 10/10, 20/12
   - Précompte professionnel : reversement mensuel ou trimestriel

4. CONSTRUIRE LES SCÉNARIOS
   - Base, mois difficile, retard clients, choc fournisseur, investissement engagé
   - Chiffrer chaque scénario sur le même plan 13 semaines / 12 mois

5. DÉFINIR LES ALERTES ET ACTIONS
   - Seuil de solde minimum (coussin de sécurité)
   - Actions par ordre de coût croissant : relance → échelonnement → escompte/factoring → crédit de caisse → report fiscal/social
   - Ne jamais initier de paiement ou virement — produire la recommandation, l'utilisateur exécute
```

---

## Checklist avant de livrer une prévision

```
□ Solde bancaire réel confirmé (pas le solde comptable)
□ Régime TVA identifié (mensuel/trimestriel/franchise) et prochaine échéance datée
□ Acompte TVA décembre exclu du plan (supprimé depuis 2021 — pas de réforme 2025)
□ Statut ONSS identifié (indépendant et/ou employeur) et échéances datées
□ Réserve de régularisation ONSS indépendant provisionnée si croissance récente des revenus
□ Pécule de vacances et 13e mois provisionnés mois par mois (employeur)
□ Versements anticipés IPP/ISOC positionnés aux 4 dates légales
□ DSO et DPO calculés, comparés au plafond légal 60 jours B2B
□ BFR calculé et tendance (croissant/stable/décroissant) identifiée
□ Au moins un scénario dégradé chiffré (mois difficile ou retard clients)
□ Seuil d'alerte et coussin de sécurité définis avec l'utilisateur, pas par défaut
□ Aucun virement, paiement ou décision bancaire initié par le skill
```

---

## Glossaire cash-flow — quadrilingue

| Français | Nederlands | Deutsch | English |
|---|---|---|---|
| Trésorerie | Kasstroom / Liquiditeit | Liquidität / Kassenbestand | Cash flow / Treasury |
| Plan de trésorerie glissant | Voortschrijdend kasplan | Rollierende Liquiditätsplanung | Rolling cash-flow forecast |
| Besoin en fonds de roulement (BFR) | Behoefte aan werkkapitaal | Working-Capital-Bedarf | Working capital requirement |
| Délai de paiement clients (DSO) | Debiteurentermijn | Debitorenlaufzeit | Days Sales Outstanding |
| Délai de paiement fournisseurs (DPO) | Crediteurentermijn | Kreditorenlaufzeit | Days Payable Outstanding |
| Coussin de sécurité | Veiligheidsbuffer | Sicherheitspuffer | Cash buffer |
| Escompte | Korting voor contante betaling | Skonto | Early payment discount |
| Affacturage / factoring | Factoring | Factoring | Factoring |
| Crédit de caisse | Kaskrediet | Kassenkredit / Kontokorrentkredit | Cash credit line / Overdraft facility |
| Straight loan | Straight loan | Straight loan (Kurzfristkredit) | Straight loan |
| Versements anticipés | Voorafbetalingen | Vorauszahlungen | Advance tax payments |
| Régularisation de cotisations | Regularisatie van bijdragen | Beitragsregulierung | Contribution reconciliation |
| Plan d'apurement | Afbetalingsplan | Tilgungsplan | Repayment plan |
| Rupture de trésorerie | Kasbreuk / Liquiditeitstekort | Zahlungsunfähigkeit / Liquiditätsengpass | Cash-flow gap / Cash crunch |

Glossaire complet (comptabilité, fiscalité, droit des sociétés) → [../terminology/glossary.md](../terminology/glossary.md)

---

## Avertissement

Ce skill produit des prévisions et des recommandations de pilotage de trésorerie. Il ne remplace pas un expert-comptable, un réviseur d'entreprises ou un conseiller bancaire pour la validation d'un plan de financement, d'une renégociation d'emprunt ou d'une procédure de règlement collectif. Les taux, seuils et délais légaux évoluent (indexation annuelle, réformes fiscales) — vérifier systématiquement les valeurs datées sur finances.belgium.be et socialsecurity.be avant toute décision engageante. Ce skill n'initie, ne valide et n'exécute jamais un paiement, un virement ou une opération bancaire.
