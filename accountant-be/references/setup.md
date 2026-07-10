# Configuration initiale de l'entreprise

1. Copiez `company.example.json` vers `company.json`. Ce dernier est ignoré par Git.
2. Complétez les données avec les informations figurant à la BCE/KBO et sur votre
   identification TVA. Ne réutilisez jamais les numéros d'exemple.
3. Indiquez votre régime TVA et votre exercice comptable. Faites valider les choix
   fiscaux et comptables par un professionnel lorsque nécessaire.
4. Pour les connecteurs Qonto ou Stripe, placez les clés uniquement dans votre
   environnement ou dans un fichier `.env` non versionné.

`company.json` est un contexte de travail : il ne remplace ni la consultation de
la BCE/KBO ni une déclaration auprès du SPF Finances/FOD Financiën.
