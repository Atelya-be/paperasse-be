# Chapitre 1 — Ce que l'IA fait bien, et ce qu'elle fait mal

Ce chapitre ne vous expliquera pas comment l'IA fonctionne de l'intérieur. Il vous donne de quoi juger, tâche par tâche, si elle vous fera gagner du temps ou vous en fera perdre. Tout le reste du guide repose là-dessus.

---

## 1.1 De quoi parle-t-on ?

Quand on parle d'IA dans une PME aujourd'hui, on parle en général de deux choses différentes, que l'on confond souvent.

La première est l'IA générative. Ce sont les assistants comme ChatGPT, Claude, Gemini ou Copilot, auxquels on écrit une demande et qui répondent par un texte, un tableau ou une image.

La seconde est l'automatisation, beaucoup plus ancienne. Ce sont des règles qui enchaînent des actions : quand une facture arrive dans la boîte « compta », elle est rangée dans le bon dossier et la comptable reçoit une notification. Il n'y a là aucune compréhension, seulement de l'exécution.

En pratique, les gains intéressants viennent souvent du mélange des deux. L'automatisation déplace les documents, et l'IA générative les lit.

### Le prompt

On appelle prompt la consigne que vous écrivez à l'outil. « Résume ce courrier » est un prompt. « Résume ce courrier de l'ONSS en cinq lignes et dis-moi s'il contient une date limite » en est un meilleur, parce qu'il dit précisément ce que vous attendez. Chaque fiche du chapitre 3 vous donne un prompt prêt à l'emploi.

### Ce qui se passe quand vous posez une question

L'outil a été entraîné sur une énorme quantité de textes. Quand vous lui écrivez, il produit, mot après mot, la suite qui lui paraît la plus probable. Il ne va pas chercher la réponse dans une base de données vérifiée.

La plupart du temps, la suite la plus probable est aussi la bonne. Mais pas toujours, et le texte ne change pas de ton quand il se trompe. Une bonne partie des conseils de ce guide découle de ce seul constat.

---

## 1.2 Ce que l'IA fait bien

L'IA est utile quand un brouillon correct vous fait gagner du temps et que vous êtes capable de juger le résultat. Six usages reviennent sans cesse dans les PME.

Le premier est le premier jet : un e-mail délicat, une offre d'emploi, la procédure interne que personne n'a jamais pris le temps d'écrire. Vous partez d'un texte imparfait plutôt que d'une page vide, et vous y ajoutez ce que l'outil ne peut pas savoir.

Vient ensuite le résumé d'un long fil d'e-mails, d'un contrat de vingt pages ou du compte rendu d'une réunion de chantier. Gardez l'original ouvert à côté : si un point du résumé a de l'importance, vérifiez-le dans le texte.

La reformulation est sans doute l'usage le plus sûr, parce que c'est vous qui fournissez le fond. On peut rendre un mail plus court, plus ferme ou plus diplomate, ou expliquer une contrainte technique à un client qui n'y connaît rien.

L'extraction consiste à sortir d'un document les informations utiles. D'une facture fournisseur, on tire le montant, la TVA, l'échéance et le numéro d'entreprise ; d'un formulaire de contact, le nom, la commune et la demande.

Le tri sert à classer les e-mails entrants par type, à signaler ceux qui semblent urgents et à regrouper les questions que les clients posent le plus souvent.

La traduction, enfin, compte particulièrement en Belgique. Une offre en néerlandais pour un client gantois, une réponse en anglais à un fournisseur allemand : la qualité est en général bonne. Pour un document qui part chez un client, faites tout de même relire par quelqu'un qui parle la langue.

Prenons une menuiserie de huit personnes à Namur, qui reçoit chaque semaine une vingtaine de demandes de devis par e-mail. Le gérant les lit le soir et recopie les mesures dans son tableur. Avec un outil d'IA, il peut faire extraire les dimensions, l'essence de bois et le délai souhaité, puis obtenir un brouillon de devis construit à partir de sa propre grille de prix. Il relit, ajuste le prix quand le chantier s'annonce compliqué, puis envoie. Il décide toujours du prix et des chantiers qu'il accepte, mais il ne recopie plus de mesures à dix heures du soir.

---

## 1.3 Ce que l'IA fait mal

Cette section est la plus importante du chapitre.

### Elle invente, sans prévenir

Quand l'outil ne connaît pas la réponse, il lui arrive d'en fabriquer une : un article de loi qui n'existe pas, un arrêt imaginaire de la Cour de cassation, une référence produit fantaisiste. On parle alors d'« hallucination ».

Le texte inventé ressemble en tout point à un texte juste. La syntaxe est la même, l'assurance aussi, et il cite parfois une source, inventée elle aussi.

> **Attention — Une réponse bien écrite n'est pas une réponse vérifiée.**
> Un texte clair et sûr de lui inspire confiance, et c'est précisément ce réflexe dont il faut se méfier. Vérifiez avant usage tout chiffre, toute date, tout nom et toute référence légale que vous ne pouvez pas confirmer vous-même.

### Elle calcule mal

Ces outils produisent du texte. Additionner une colonne de montants, calculer une échéance à trente jours fin de mois, passer d'un montant hors TVA à un montant TVA comprise : ils savent le faire, et ils peuvent aussi se tromper sans le signaler. Certains outils font appel à une calculatrice ou à un tableur en arrière-plan, d'autres non, et vous ne savez pas toujours lequel a fait quoi.

Pour une facture, une déclaration ou une paie, le calcul se fait dans votre logiciel, pas dans la conversation.

### Elle répond souvent avec le droit français

Ces outils ont lu beaucoup plus de textes français, américains et britanniques que de textes belges. Si vous posez une question juridique ou fiscale sans préciser le pays, vous risquez une réponse de droit français, avec une « SARL » au lieu d'une SRL, une TVA à 20 % au lieu de 21 %, ou un renvoi au Code du travail français et à l'Urssaf. Il arrive aussi que la réponse mélange les deux droits sans le dire. Quant aux différences entre la Wallonie, Bruxelles et la Flandre, elles passent souvent à la trappe.

Écrivez « en droit belge », précisez la région quand elle compte, et prenez la réponse comme une piste à vérifier.

### Elle n'est pas à jour

L'outil a appris sur des textes arrêtés à une certaine date. Il ignore ce qui a changé depuis, sauf s'il fait une recherche sur internet, et même dans ce cas il peut mal lire ce qu'il trouve. En Belgique, les taux, les seuils et les obligations changent presque chaque année, si bien qu'une réponse correcte l'an dernier peut ne plus l'être.

### Elle ne répond de rien

Si une réponse de l'outil vous fait envoyer une facture erronée ou rater une échéance, c'est votre entreprise qui en répond. Ni le client ni le SPF Finances ne vous demanderont quel outil vous avez utilisé.

---

## 1.4 L'IA prépare, une personne compétente valide

Cette règle revient dans tout le guide. L'outil fait le brouillon, le tri, l'extraction ou le résumé, puis une personne qui connaît le sujet relit et décide. Le degré de contrôle dépend de ce que coûterait une erreur.

| Si l'erreur est… | Par exemple | Contrôle nécessaire |
|---|---|---|
| **Sans conséquence** | Idées de titres pour un post, brouillon pour soi, reformulation d'une note interne | Un coup d'œil |
| **Gênante mais rattrapable** | Réponse à un e-mail client courant, résumé de réunion, traduction d'un document interne | Relecture complète avant envoi |
| **Coûteuse ou engageante** | Devis, facture, courrier à l'administration, offre d'emploi, document contractuel | Relecture complète et vérification de chaque chiffre, date et référence |
| **Grave ou irréversible** | Déclaration fiscale, décision concernant un travailleur, avis juridique, données de santé | L'IA ne décide pas. Elle peut au mieux vous aider à préparer vos questions pour un professionnel. |

Au chapitre 2, vous chercherez vos premières tâches dans les deux premières lignes de ce tableau.

---

## 1.5 Trois questions avant de commencer

Avant de confier une tâche à l'IA, prenez trente secondes pour vous poser les trois questions suivantes.

D'abord, quelles données allez-vous lui confier ? Ce que vous collez dans l'outil part sur les serveurs du fournisseur. Selon l'outil et vos réglages, ces données peuvent être conservées, ou servir à améliorer le service. Les noms de clients, les numéros de registre national, les données médicales et les contrats confidentiels relèvent du RGPD, et parfois du secret professionnel ; le chapitre 5 y revient en détail. D'ici là, une règle simple suffit : ce que vous n'enverriez pas par e-mail à un inconnu n'a rien à faire dans un outil grand public.

Ensuite, qui va relire ? Désignez une personne, et assurez-vous qu'elle est capable de juger le résultat. Un résumé de contrat relu par quelqu'un qui n'a jamais ouvert le contrat n'a pas vraiment été relu.

Enfin, que se passe-t-il si la réponse est fausse ? Si la tâche se situe dans la dernière ligne du tableau, l'IA n'est pas le bon outil pour la faire.

> **En pratique — Posez-lui des questions dont vous connaissez la réponse.**
> Avant de faire confiance à un outil, testez-le sur trois ou quatre questions de votre métier : le délai de paiement prévu dans vos conditions générales, le taux de TVA de votre activité principale, la marche à suivre quand un client conteste une facture.
> Regardez si les réponses sont justes, si l'outil parle de droit belge ou de droit français, et s'il admet quand il ne sait pas. Dix minutes suffisent pour vous faire une première idée de sa fiabilité.

---

## En résumé

L'IA générative écrit des réponses probables, et non des réponses vérifiées. Servez-vous-en pour les brouillons, les résumés, la reformulation, l'extraction, le tri et la traduction, et vérifiez tout ce qui touche aux faits, aux chiffres et au droit belge. Le chapitre 2 vous aide à choisir les trois tâches par lesquelles commencer.
