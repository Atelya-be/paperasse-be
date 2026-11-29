# Chapitre 2 — Diagnostic : quelles tâches confier à l'IA ?

On commence souvent par choisir un outil, puis on cherche à quoi il pourrait servir. Ce chapitre prend le chemin inverse : on part de votre travail, et on regarde ensuite où l'IA peut aider.

À la fin, vous aurez une liste de tâches notées et trois candidates pour commencer.

---

## 2.1 Faire l'inventaire

On ne repère pas les tâches répétitives de mémoire. Interrogé à froid, un gérant cite deux ou trois corvées évidentes et oublie le reste : les dix minutes passées chaque matin à trier les e-mails, la relance téléphonique qu'on refait à chaque facture en retard, le tableau de suivi qu'on remet à jour le vendredi.

La méthode la plus fiable est un relevé sur une semaine normale, pas une semaine de vacances ni de clôture. Chaque personne concernée note, à la fin de la journée, les tâches qu'elle a faites plus d'une fois et le temps approximatif qu'elles ont pris. Un carnet ou un tableur partagé suffit. Personne ne doit chronométrer quoi que ce soit : une estimation au quart d'heure près est largement assez précise.

Dans une entreprise de moins de dix personnes, le gérant peut faire le relevé seul en interrogeant chacun dix minutes en fin de semaine. Au-delà, il vaut mieux que chacun tienne sa propre liste.

Quelques questions aident à faire remonter ce qu'on ne voit plus :

- Qu'est-ce que vous recopiez d'un endroit à un autre ?
- Quels e-mails écrivez-vous presque à l'identique plusieurs fois par semaine ?
- Quels documents lisez-vous seulement pour en extraire une ou deux informations ?
- Qu'est-ce qui vous attend tous les vendredis, ou tous les débuts de mois ?
- Quelle tâche remettez-vous toujours à plus tard parce qu'elle est fastidieuse ?

À la fin de la semaine, la liste sera sans doute plus longue que vous ne l'imaginiez. C'est le but de l'exercice.

---

## 2.2 Noter chaque tâche

Pour chaque tâche, on attribue une note de 1 à 3 sur trois critères. La grille complète se trouve en annexe A.

**Le temps passé par mois**, toutes personnes confondues. Une tâche de dix minutes faite tous les jours par trois personnes pèse plus lourd qu'elle n'en a l'air.

| Note | Temps par mois |
|---|---|
| 1 | Moins de 2 heures |
| 2 | Entre 2 et 8 heures |
| 3 | Plus de 8 heures |

**La répétitivité**, c'est-à-dire à quel point la tâche se ressemble d'une fois à l'autre. L'IA est à l'aise quand la structure est stable et que seuls les détails changent.

| Note | Répétitivité |
|---|---|
| 1 | Chaque cas est différent et demande une vraie réflexion |
| 2 | Même structure, avec des variations à adapter |
| 3 | Presque identique à chaque fois |

**La gravité d'une erreur.** On reprend ici les niveaux de la section 1.4, mais la note est inversée : plus l'erreur est grave, plus la note est basse, puisque la tâche est moins bonne candidate.

| Note | Si l'IA se trompe… |
|---|---|
| 3 | Sans conséquence |
| 2 | Gênant mais rattrapable avant que quelqu'un ne s'en aperçoive |
| 1 | Coûteux ou engageant pour l'entreprise |
| — | Grave ou irréversible : la tâche sort de la liste |

On additionne les trois notes. Le total va de 3 à 9. Au-dessus de 7, la tâche mérite qu'on s'y intéresse de près. En dessous de 5, on la laisse de côté pour l'instant.

Ajoutez une dernière colonne, sans note : **la tâche implique-t-elle des données sensibles ?** Noms et coordonnées de clients, données de travailleurs, informations médicales, documents couverts par un secret professionnel. Un « oui » n'exclut pas la tâche, mais il impose un outil adapté et des précautions que l'on verra aux chapitres 4 et 5. Pour vos premiers essais, une tâche sans données sensibles est plus simple.

---

## 2.3 Les fausses bonnes idées

Certaines tâches obtiennent un bon score et restent pourtant de mauvais points de départ.

Les tâches rares mais pénibles en font partie. La déclaration annuelle ou le dossier de subside qu'on monte une fois par an sont fastidieux, mais le temps gagné sur l'année est faible, et vous ne ferez pas assez d'essais pour apprendre à bien utiliser l'outil.

Il y a aussi les tâches qui dépendent d'un savoir que personne n'a écrit. Si la réponse à un client dépend de ce que le gérant sait de son historique, de ses habitudes ou de la relation commerciale, l'outil n'a pas ces informations. Il produira un texte poli et à côté du sujet.

Viennent ensuite les tâches où l'IA ne ferait que déplacer le travail. Si la relecture et la correction prennent autant de temps que la tâche elle-même, rien n'est gagné. C'est fréquent pour les textes très techniques ou très courts.

Enfin, les tâches qui touchent directement à une décision sur une personne, comme le tri de candidatures ou l'évaluation d'un travailleur, ne sont pas des premiers projets. Elles posent des questions juridiques précises, abordées au chapitre 5.

---

## 2.4 Choisir ses trois tâches

Parmi les tâches les mieux notées, retenez-en trois, de difficulté différente.

La première doit être facile : bon score, aucune donnée sensible, erreur sans conséquence. Elle sert à prendre la main sur l'outil et à constater un premier gain rapidement. La rédaction des premiers jets de vos posts LinkedIn, ou la mise au propre de vos notes de réunion, sont des candidates typiques.

La deuxième est d'un niveau moyen. Elle prend du temps chaque semaine, et une erreur serait gênante sans être grave. Les réponses aux demandes clients récurrentes ou la préparation des relances d'impayés entrent souvent dans cette catégorie.

La troisième est plus ambitieuse : un gain de temps important, mais avec des données sensibles ou un contrôle plus serré. L'extraction des données de factures fournisseurs en est un bon exemple. Vous ne la lancerez pas tout de suite. Elle sert de cap, et vous y viendrez quand les deux premières fonctionneront.

Pour reprendre la menuiserie namuroise du chapitre 1, son relevé pourrait aboutir à un tableau comme celui-ci. Les chiffres sont fictifs ; seuls la méthode et le raisonnement comptent.

| Tâche | Temps | Répét. | Gravité | Total | Données sensibles | Choix |
|---|---|---|---|---|---|---|
| Lire les demandes de devis et recopier les mesures | 3 | 3 | 2 | 8 | Oui (coordonnées clients) | Tâche 3 |
| Répondre aux questions sur les délais et les essences de bois | 2 | 3 | 2 | 7 | Non | Tâche 2 |
| Rédiger les posts Facebook des chantiers terminés | 1 | 3 | 3 | 7 | Non | Tâche 1 |
| Relancer les factures impayées | 2 | 2 | 1 | 5 | Oui | Plus tard |
| Préparer le dossier annuel de prime à l'emploi | 1 | 1 | 1 | 3 | Oui | Non |

La tâche la mieux notée n'est pas la première choisie. Elle implique des coordonnées de clients et des devis qui engagent l'entreprise : mieux vaut y arriver avec un peu d'expérience.

> **En pratique — Remplissez la grille.**
> Faites le relevé pendant une semaine, puis remplissez la grille de l'annexe A. Comptez une heure pour la notation, à faire de préférence à deux : la personne qui fait la tâche et celle qui en connaît les risques. Notez vos trois tâches et la raison de chaque choix. Vous en aurez besoin au chapitre 6 pour préparer votre pilote.

> **Aller plus loin avec Atelya**
> Besoin d'un regard extérieur pour choisir vos premières tâches ? Atelya accompagne les PME belges dans l'adoption de l'IA : [offre à préciser]. atelya.be

---

## En résumé

Partez de votre travail, pas d'un outil. Une semaine de relevé, une grille à trois critères et une colonne pour les données sensibles suffisent à classer vos tâches. Retenez-en trois de difficulté croissante, et commencez par la plus simple, même si ce n'est pas celle qui rapporte le plus. Le chapitre 3 vous donne des fiches prêtes à l'emploi pour les tâches les plus courantes.
