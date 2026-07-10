---
name: compliance-calendar-be
description: Build a Belgian business compliance calendar. Use for VAT, annual accounts, corporate tax, social-security, payroll, general-meeting and regional deadlines, with assumptions and verification dates.
---

# Calendrier de conformité — Belgique

## Langue · Taal · Sprache · Language

Répondre dans la langue de l'utilisateur : **FR · NL · DE · EN**.

Ne jamais présenter une échéance comme définitive sans exercice, statut TVA, forme juridique, région et année. Indiquer `à vérifier` lorsqu'un portail officiel ou un professionnel doit confirmer la date.

## Entrées obligatoires

Demander : date de clôture, régime TVA mensuel/trimestriel/franchise, ISOC ou IPP,
employeur ou non, région, forme juridique et délégations (comptable, secrétariat social).

## Construire le calendrier

| Domaine | Événement à suivre | Propriétaire |
|---|---|---|
| TVA | déclaration, paiement, listing clients, opérations intracommunautaires | dirigeant/comptable |
| Société | approbation des comptes, dépôt BNB si applicable, ISOC et versements anticipés | dirigeant/comptable |
| Employeur | Dimona avant l'entrée, DmfA et paiements ONSS | employeur/secrétariat social |
| Indépendant | cotisations sociales trimestrielles et régularisations | indépendant/caisse sociale |
| E-invoicing | réception/émission structurée et contrôle Peppol | finance/IT |

Ajouter une alerte interne 30, 14 et 3 jours avant l'échéance. Séparer clairement échéance légale, rappel interne et tâche déléguée.

## Format de sortie

Produire un tableau daté avec : obligation, date, source à vérifier, responsable, preuve attendue et statut. Ajouter une section « changements réglementaires à surveiller ».
