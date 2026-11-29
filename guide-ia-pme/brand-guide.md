# Guide de marque — « L'IA dans votre PME » par Atelya

> Statut : **proposition à valider**. Aucun livre de marque officiel Atelya n'existe dans ce dépôt.
> Ce document est construit à partir de la présentation d'Atelya dans le `README.md`,
> du glossaire quadrilingue (`terminology/glossary.md`) et des règles de design de la forge (`atelya-ux`).
> Les éléments marqués **[À DÉCIDER]** doivent être tranchés avant la mise en page.

---

## 1. Le produit

| | |
|---|---|
| **Format** | PDF payant, environ 40 pages + annexes |
| **Public** | Dirigeants et gestionnaires de PME en Belgique francophone (Wallonie, Bruxelles) |
| **Promesse** | Identifier trois tâches à confier à l'IA, le faire sans risque juridique évitable, mesurer le gain réel |
| **Signature** | « par Atelya » **[À DÉCIDER : texte seul, logo, ou les deux]** |

## 2. L'ADN

**Belge.** Le guide parle du droit, des institutions et des usages belges : APD, BCE, Peppol, SPF Finances, régions. Rien de copié d'un guide français ou américain sans adaptation.

**Précis.** Chaque affirmation juridique renvoie à un texte. Chaque chiffre a une source. Ce qu'on ne sait pas, on le dit.

**Pratique.** Une méthode qu'on applique lundi matin vaut mieux qu'une vision de l'avenir. Chaque chapitre se termine par une action concrète.

**Honnête.** L'IA fait gagner du temps sur certaines tâches et en fait perdre sur d'autres. Le guide montre les deux.

## 3. Le ton

On vouvoie le lecteur. Les phrases sont courtes, les verbes concrets. Le texte s'adresse à quelqu'un d'intelligent et pressé, qui n'est pas informaticien.

Le guide explique sans condescendance et sans enthousiasme forcé. Il ne vend pas l'IA : il aide à décider où elle sert.

### À faire / à éviter

| Éviter | Écrire plutôt |
|---|---|
| Révolutionnez votre PME avec l'IA ! | Trois tâches à automatiser cette semaine, sans exposer vos données. |
| L'IA va transformer votre métier. | L'IA rédige un premier jet de devis en deux minutes. Vous le relisez. |
| Selon une étude, 80 % des PME… | *(rien, sauf source citée avec titre, auteur et date)* |
| Il est conseillé de respecter le RGPD. | Avant d'envoyer un fichier client dans un outil d'IA, vérifiez trois points (voir encadré). |
| Un outil magique pour vos factures. | Un outil qui extrait les montants d'une facture PDF. Taux d'erreur à contrôler. |

### Mots bannis

révolutionnaire, magique, boost, game changer, disruptif, incontournable, « à l'ère de », « dans un monde où », « libérez votre potentiel ».

### Tics d'écriture « IA » à proscrire

Un texte peut ne contenir aucun mot banni et sonner quand même généré. Les motifs suivants sont à retirer à la relecture :

- **Antithèses en miroir** : « Il ne fait plus X. Il fait Y. », « Ce n'est pas X, c'est Y. »
- **Triades systématiques** : trois adjectifs, trois verbes, trois propositions en cascade, paragraphe après paragraphe.
- **Phrases-chocs en fin de paragraphe** : « C'est la clé de tout. », « Et ça change tout. »
- **Faux suspense par deux-points** : « Résultat : », « Pire : », « Le danger ? »
- **Métaphores d'ouverture génériques** : la voiture, la boussole, le voyage, la révolution industrielle.
- **Intertitre en gras au début de chaque paragraphe** d'une liste, quand une phrase normale suffit.
- **Récapitulatif final qui répète le chapitre** point par point.
- **Questions rhétoriques en série.**
- **Adverbes d'intensité** : vraiment, véritablement, profondément, réellement.
- **Exemples génériques** (« une entreprise », « un client ») quand un exemple belge précis est possible (une commune, un organisme, un document réel).

Ce qui rend un texte humain : des phrases de longueurs variées, des détails concrets et locaux, des transitions simples, et des paragraphes qui ne se terminent pas tous sur une formule.

## 4. La langue

**Français de Belgique.** On écrit pour le lecteur belge : « numéro d'entreprise », « SPF Finances », « ONSS », « indépendant complémentaire ».

**Termes officiels à la première occurrence,** avec l'équivalent néerlandais quand le lecteur risque de le croiser :

> Le numéro d'entreprise (BCE / KBO) figure sur chaque facture.
> La facturation électronique passe par le réseau Peppol.

Le glossaire `terminology/glossary.md` est la référence pour les équivalents NL et DE.

**Anglicismes.** On utilise le mot français s'il existe et s'il est compris. On garde l'anglais quand c'est le nom d'un produit ou l'usage dominant. Décision : on écrit **« prompt »** (usage courant), défini une fois au chapitre 1 comme « la consigne écrite que vous donnez à l'outil d'IA ».

**Citations juridiques.** Format court et vérifiable :

> Règlement (UE) 2024/1689 (AI Act), art. 4.
> Loi du 30 juillet 2018 relative à la protection des personnes physiques à l'égard des traitements de données à caractère personnel.

Chaque référence juridique est vérifiée à la date de publication et le guide porte une date de mise à jour visible.

## 5. Identité visuelle

Genre : **modern-minimal**. Sobre, lisible, aéré. Le contenu porte la marque, pas la décoration.

### Couleurs (proposition)

| Token | Usage | Valeur proposée |
|---|---|---|
| `--color-paper` | Fond des pages | Blanc légèrement teinté, jamais `#ffffff` pur **[À DÉCIDER]** |
| `--color-ink` | Texte courant | Encre très foncée, contraste ≥ 4,5:1 sur le fond |
| `--color-muted` | Légendes, notes | Gris lisible, contraste ≥ 4,5:1 |
| `--color-accent` | Titres de chapitre, filets, encadrés clés | **[À DÉCIDER]** — une seule couleur, utilisée avec parcimonie |
| `--color-warning` | Encadrés « Attention » (risques juridiques) | Ambre |
| `--color-border` | Séparateurs, tableaux | Gris clair |

Règle : on ne reprend pas la couleur d'un autre produit du groupe (le teal de WasteSite appartient à WasteSite).

### Typographie

| Rôle | Police | Remarque |
|---|---|---|
| Titres | Inter Tight | Libre (OFL), dense, lisible en grand |
| Corps | Inter | Libre (OFL), 10,5–11 pt en impression, interligne 1,5 |
| Chiffres | Inter, chiffres tabulaires | Pour les tableaux de coûts et de temps |

Deux familles maximum. Pas de troisième police « pour faire joli ».

### Éléments récurrents

- **Encadré « En pratique »** : l'action concrète de fin de section.
- **Encadré « Attention »** (couleur warning) : risque juridique ou erreur fréquente.
- **Encadré « Base légale »** : la référence du texte, en petit, sous le paragraphe concerné.
- **Fiche cas d'usage** : une page par cas, toujours la même structure (problème, méthode, temps gagné, risques, point de contrôle humain).

### Interdits visuels

- Images générées « style IA » (cerveaux lumineux, robots, circuits bleus).
- Faux cadres de navigateur ou de téléphone autour des captures.
- Emoji comme icônes. Icônes en trait fin (style Lucide) uniquement.
- Statistiques, logos clients ou témoignages inventés.

## 6. Appel à l'action (Atelya)

Le guide est payant : le lecteur ne doit pas avoir l'impression d'avoir acheté une brochure commerciale. L'appel à l'action est donc présent, mais à des endroits précis, et toujours après avoir donné la méthode complète. On ne retient jamais une information pour la vendre ensuite.

### Où il apparaît

| Emplacement | Forme | Pourquoi là |
|---|---|---|
| Fin du chapitre 2 (diagnostic) | Encadré « Aller plus loin avec Atelya » | Le lecteur vient de lister ses tâches et peut vouloir un regard extérieur |
| Fin du chapitre 5 (cadre juridique) | Encadré « Aller plus loin avec Atelya » | C'est le chapitre où le doute est le plus fort |
| Fin du chapitre 6 (pilote) | Encadré « Aller plus loin avec Atelya » | Le lecteur passe à l'action et peut vouloir être accompagné |
| Dernière page | Page entière « Travailler avec Atelya » | Après la conclusion, quand le guide a fait ses preuves |
| Quatrième de couverture | Une ligne + adresse du site | Signature |

Pas d'appel à l'action dans les chapitres 1, 3, 4 et 7, ni au milieu d'une fiche.

### Ton

Sobre, comme le reste du guide. Pas de point d'exclamation, pas de promesse chiffrée, pas d'urgence artificielle (« offre limitée »). On dit ce qu'Atelya fait et comment la contacter.

### Encadré de fin de chapitre (modèle)

> **Aller plus loin avec Atelya**
> Besoin d'aide pour [objet lié au chapitre : choisir vos premières tâches / vérifier votre cadre juridique / lancer votre pilote] ? Atelya accompagne les PME belges dans l'adoption de l'IA : [offre à préciser]. atelya.be

### Page finale (modèle)

> **Besoin d'aide pour adopter l'IA dans votre PME ?**
>
> Ce guide vous donne la méthode. Si vous préférez être accompagné pour l'appliquer, Atelya peut intervenir à chaque étape : [offres à préciser, par exemple diagnostic de vos tâches, atelier d'équipe, mise en place d'un pilote, rédaction de votre charte IA].
>
> Atelya est une entreprise belge spécialisée dans les outils d'IA adaptés au droit et aux démarches belges.
>
> **Vous avez acheté ce guide ?** Son prix est déduit de votre premier accompagnement Atelya. Mentionnez le code [CODE] lors de votre prise de contact, avant le [date de validité].
>
> atelya.be · [e-mail de contact] · [téléphone]

Les encadrés de fin de chapitre ne mentionnent pas la remise. Elle n'apparaît que sur la page finale, pour ne pas transformer chaque chapitre en publicité.

### Remise acheteurs

| | Proposition |
|---|---|
| **Mécanisme** | Le prix du guide est déduit du premier accompagnement : l'achat du guide devient un acompte. **[À DÉCIDER : ou un pourcentage fixe]** |
| **Code** | Un code unique par acheteur, généré à la vente, plutôt qu'un code générique qui circule en ligne. Il permet aussi de savoir quels clients viennent du guide. **[À DÉCIDER : faisabilité selon la plateforme de vente]** |
| **Validité** | Douze mois à partir de l'achat **[À DÉCIDER]** |
| **Conditions** | Une remise par entreprise, non cumulable, non convertible en argent. Conditions complètes sur atelya.be. |

Pas de formule du type « offre exceptionnelle » ou « places limitées » : la remise est un avantage stable, présenté comme tel.

**[À COMPLÉTER]** : liste exacte des offres, coordonnées, mécanisme et durée de la remise.

## 7. Mentions obligatoires

Sur la page de copyright :

- Éditeur : nom de la société, forme juridique, numéro BCE, siège **[À COMPLÉTER]**
- Date de rédaction et de dernière mise à jour
- Avertissement : le guide est informatif et ne remplace pas un conseil juridique personnalisé
- Mention de relecture juridique (nom ou qualité du relecteur) **[À DÉCIDER]**
- Licence d'utilisation de l'acheteur (usage interne à l'entreprise, pas de redistribution)

## 8. Checklist avant publication

- [ ] Chaque référence juridique vérifiée à la date de publication
- [ ] Chaque chiffre a une source citée
- [ ] Aucun mot banni (section 3)
- [ ] Termes officiels avec équivalent NL à la première occurrence
- [ ] Contraste texte/fond ≥ 4,5:1, y compris dans les encadrés
- [ ] Relecture par un juriste belge
- [ ] Date de mise à jour sur la couverture ou la page de copyright
