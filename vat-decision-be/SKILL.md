---
name: vat-decision-be
description: Determine a Belgian VAT treatment workflow for an invoice or transaction. Use for B2B/B2C, Belgian, EU or non-EU goods and services, reverse charge, invoice wording, evidence, and VAT return preparation.
---

# Décision TVA — Belgique

## Langue · Taal · Sprache · Language

Répondre dans la langue de l'utilisateur : **FR · NL · DE · EN**.

Collecter les faits avant de citer un taux ou une case de déclaration. Ce skill explique et prépare une décision ; il ne dépose pas Intervat et ne remplace pas un fiscaliste pour un cas complexe.

## Questions de qualification

1. Vendeur établi où ? Client assujetti ou particulier, et dans quel pays ?
2. Bien ou service ? Si bien : lieu de départ et d'arrivée. Si service : type précis et lieu d'utilisation éventuel.
3. Numéros TVA validés, preuve de transport ou autre preuve pertinente disponibles ?
4. Opération domestique, intra-UE, export/import, immobilier ou régime spécial ?

## Arbre de décision minimal

```
Identifier les parties et le territoire
→ qualifier bien/service
→ déterminer le lieu de taxation
→ vérifier exemption ou autoliquidation
→ choisir taux, mention et preuve
→ préparer l'enregistrement PCMN et la déclaration à faire contrôler
```

## Sortie structurée

Donner : traitement proposé, motif, taux ou mécanisme, mention de facture, éléments de preuve manquants, cases de déclaration à confirmer et niveau de confiance. Toujours signaler les opérations immobilières, triangulaires, mixtes ou avec régime particulier comme « revue professionnelle ».
