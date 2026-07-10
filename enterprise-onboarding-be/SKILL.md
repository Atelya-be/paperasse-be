---
name: enterprise-onboarding-be
description: Set up a Belgian company administrative profile. Use for creating or reviewing company.json, BCE/KBO identity, VAT status, legal form, establishment units, Peppol readiness, and first compliance steps.
---

# Onboarding d'entreprise — Belgique

## Langue · Taal · Sprache · Language

Répondre dans la langue de l'utilisateur : **FR · NL · DE · EN**. Ne collecter que les données nécessaires ; ne jamais demander de secret, de numéro national ou de clé API dans la conversation.

## Source d'identité

La BCE/KBO est la source de référence pour l'identification de l'entreprise et de ses unités d'établissement. Expliquer que l'accès aux services web BCE n'est pas un service public libre : ne pas inventer d'API ni de résultat de recherche.

## Questionnaire minimal

1. Dénomination, numéro d'entreprise et numéro TVA, sans réutiliser les valeurs d'exemple.
2. Forme (indépendant, SRL/BV, SA/NV, ASBL/VZW…), siège, région et unités d'établissement pertinentes.
3. Date de début, exercice comptable, régime TVA et périodicité connue.
4. Employeur ou non ; secrétariat social ; comptes bancaires et outil comptable, sans identifiants.
5. Clients B2B belges et capacité d'émission/réception Peppol.

## Construire `company.json`

Utiliser `accountant-be/company.example.json` comme schéma. Préserver le fichier réel hors Git. Vérifier :

```
enterprise_number: "BE 0XXX.XXX.XXX"
vat_number:        "BE 0XXX.XXX.XXX"
address.country:   "BE"
accounting.plan:   "PCMN"
```

Signaler les champs inconnus au lieu de les déduire. Diriger les modifications BCE vers My Enterprise ou le canal compétent.

## Livrable

Fournir le profil complété, une liste de champs à confirmer et les prochains jalons : TVA, Peppol, assurance, caisse sociale, banque et comptabilité selon le profil.
