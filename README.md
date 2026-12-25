# TP site vitrine : Premier Virage

Site vitrine d'un coaching karting fictif dans le Val-d'Oise, réalisé par Lucas Lacroix pour le M2 STAPS (Communication digitale), Université Paris Nanterre.

- **Site en ligne :** https://lucaslacroix-m2.github.io/TP-site-vitrine-LACROIX-Lucas/
- **Google Forms :** https://docs.google.com/forms/d/e/1FAIpQLSeNRGO4tVDu_G5as7co4neesV3oZls02vzInnUSAmtyhsw-bw/viewform
- **Journal des prompts :** ci-dessous, et dans le fichier [prompts.md](prompts.md)

Le site s'ouvre aussi sans connexion, en double-cliquant sur `index.html`.

---

## Journal des prompts

- **Projet :** Premier Virage, site vitrine de coaching karting (fictif)
- **Cours :** M2 STAPS, Communication digitale
- **Auteur :** Lucas Lacroix
- **LLM utilisé à toutes les étapes :** Claude Opus 5.6 (Anthropic), les 24 et 25 décembre 2026

### Comment lire ce journal

Mes messages de départ étaient courts et peu précis. Les prompts ci-dessous en sont des **versions reformulées après coup**, avec l'aide de l'IA : contexte, demande, format et contraintes. Ils montrent comment j'aurais dû formuler chaque demande.

Les résultats décrits viennent des échanges d'origine, pas d'un nouvel envoi des prompts reformulés. La ligne « Origine » renvoie à mes messages réels, recopiés en annexe 2 (M1 à M8), ou signale une question proposée par l'IA. Les analyses ont été rédigées avec l'IA. L'annexe 1 regroupe tous les prompts à jour.

### Étape 1. Stratégie marketing

#### Prompt 1.1 : choisir le projet et la cible

> Je suis en M2 STAPS et je dois créer un site vitrine fictif lié au karting. Propose une activité crédible dans le Val-d'Oise, sa proposition de valeur en une phrase et deux personas détaillés (âge, métier, pratique, besoins, freins, canaux). Présente les personas dans un tableau.

- **Origine :** M1.
- **Apport :** le concept de coaching en kart de location, et deux profils, Julien (29 ans) et Sophie (45 ans).
- **Correction ou limite :** mon message laissait le choix entre football et karting, sans cible ni zone. L'IA a choisi seule, et les personas restent des hypothèses.

#### Prompt 1.2 : construire le pipeline et les KPI

> À partir de ces personas, construis un pipeline en six étapes, du visiteur au client fidèle, avec un taux estimé et justifié à chaque étape. Ajoute 5 à 8 KPI avec leur formule, une cible à trois mois et l'action à mener si la cible n'est pas atteinte.

- **Origine :** M1.
- **Apport :** un parcours chiffré de 400 visiteurs à 3 clients par mois, et huit KPI reliés à une décision.
- **Correction ou limite :** les taux sont des hypothèses, pas des données observées. La page Informations le précise.

#### Prompt 1.3 : tester la solidité des chiffres

> Joue le rôle d'un enseignant en marketing. Quels taux de mon pipeline sont trop optimistes pour un coach qui se lance, et pourquoi ? Refais le calcul avec un scénario pessimiste et indique le nombre de clients nécessaire pour rembourser 360 € de publicité et de communication.

- **Origine :** question proposée par l'IA, traitée à ma demande (M7).
- **Apport :** le rendez-vous (70 %) et la signature (60 %) sont les taux les plus fragiles. Dans le scénario pessimiste, on passe de 9 à 2 clients et le ROI tombe à environ −56 %.
- **Correction :** scénario et seuil de quatre clients ajoutés à la rubrique 5.

### Étape 2. Structure et contenus

#### Prompt 2.1 : définir les pages

> Propose l'arborescence d'un site vitrine d'au moins six pages, dont Accueil, Informations et Formulaire. Pour chaque page, donne son objectif, son contenu et son appel à l'action. Le menu doit être identique partout.

- **Origine :** M1.
- **Apport :** sept pages : Accueil, Méthode, Offres, FAQ, Informations, Formulaire et Mentions.
- **Correction ou limite :** le nombre de pages venait de l'énoncé joint, pas de mon message.

#### Prompt 2.2 : améliorer les textes de l'accueil

> Relis ma page d'accueil comme un client qui découvre le site. Cite les phrases trop générales, puis réécris-les avec un prix, une durée ou une action concrète. N'invente aucun chiffre absent du site.

- **Origine :** question proposée par l'IA, traitée à ma demande (M7).
- **Apport :** trois passages trop vagues repérés, dont le titre « Trois façons de progresser ».
- **Correction :** le titre devient « Un coaching à 59, 99 ou 220 € », et les textes du diagnostic et du pack sont réécrits.

#### Prompt 2.3 : compléter la FAQ

> Quelles questions d'un débutant ou d'un parent manquent dans ma FAQ ? Propose-en trois, avec une réponse courte fondée uniquement sur les informations du site. Vérifie aussi que la FAQ correspond au formulaire.

- **Origine :** question proposée par l'IA, traitée à ma demande (M7).
- **Apport :** le coût total, le report et la présence d'un parent.
- **Correction :** trois réponses ajoutées. La FAQ invitait aussi à poser une question dans le formulaire, qui n'a pas de champ libre : ce texte a été corrigé.

### Étape 3. Code HTML et CSS

#### Prompt 3.1 : produire les pages

> Écris les sept pages en HTML5, un fichier par page, avec une seule feuille de style externe `css/style.css` et un dossier `images/`. N'utilise ni framework ni JavaScript. Chaque image doit avoir un texte alternatif.

- **Origine :** M1.
- **Apport :** le site complet, qui s'ouvre en double-cliquant sur `index.html`.
- **Correction :** un validateur HTML a signalé des blocs de tableaux mal balisés. `div role="region"` a été remplacé par `section`.

#### Prompt 3.2 : vérifier l'affichage sur téléphone

> Teste les sept pages à 360, 390, 800 et 1 280 px de large. Signale tout débordement, texte coupé ou image absente, corrige uniquement ces points et explique le rôle de chaque media query.

- **Origine :** question proposée par l'IA, traitée à ma demande (M7).
- **Apport :** aucun débordement. Sous 960 px, les offres s'empilent ; sous 700 px, l'image passe au-dessus du texte et le menu se resserre.
- **Correction :** sur mobile, un deux-points se retrouvait seul en début de ligne. Des espaces insécables ont été ajoutées.

#### Prompt 3.3 : contrôler la lisibilité

> Calcule le contraste entre le texte et le fond pour les couleurs principales de ma feuille de style. Compare-le au minimum de 4,5 pour 1 des WCAG et propose une correction seulement si une couleur est insuffisante.

- **Origine :** question proposée par l'IA, traitée à ma demande (M7).
- **Apport :** des contrastes compris entre 7,6 et 11,4 pour 1.
- **Correction :** aucune, la palette est conservée.

### Étape 4. Google Forms et suivi des leads

#### Prompt 4.1 : créer le formulaire du site

> Crée un Google Forms de 12 questions au maximum pour qualifier les demandes de coaching : contact, niveau, objectif, budget, échéance, origine et consentement. Relie-le à un Google Sheets, puis ajoute le lien dans la page Formulaire, dans un nouvel onglet.

- **Origine :** M1 et M2.
- **Apport :** le formulaire, son tableur de suivi et une feuille KPI, créés par un script Google Apps Script.
- **Correction ou limite :** le code collé était tombé dans une fonction vide, supprimée avant l'exécution. L'IA avait besoin de ma connexion à Google et de ma validation sur téléphone.

#### Prompt 4.2 : vérifier la cohérence avec les leads

> Compare les questions du formulaire avec ma définition d'un lead chaud, tiède et froid. Une réponse peut-elle classer un client dans la mauvaise catégorie ? Manque-t-il une information pour proposer un circuit ?

- **Origine :** question proposée par l'IA, traitée à ma demande (M7).
- **Apport :** deux défauts. Une personne prête à payer 59 € cochait « Moins de 60 € » et devenait un lead froid. La ville n'était pas demandée.
- **Correction :** faite avec le prompt suivant.

#### Prompt 4.3 : corriger le formulaire

> Dans le formulaire Premier Virage, aligne le seuil de budget sur le prix du diagnostic (59 €) et ajoute une question sur la ville, sans dépasser 12 questions. Mets aussi à jour les formules du tableur et la page Informations.

- **Origine :** M8.
- **Apport :** le formulaire, le tableur et le site utilisent le même seuil.
- **Correction ou limite :** la ville remplace la question sur le moyen d'être recontacté. Le formulaire ne demande donc plus si la personne préfère un e-mail ou un appel.

### Étape 5. Mise en ligne

#### Prompt 5.1 : obtenir un lien

> Mets le site en ligne et donne-moi un lien que mon enseignant pourra ouvrir sans compte. Indique-moi les étapes que je dois faire moi-même.

- **Origine :** M3.
- **Apport :** une première version en ligne.
- **Correction ou limite :** mon message ne précisait pas qui devait ouvrir le lien. Cette version n'était visible que par moi.

#### Prompt 5.2 : publier avec GitHub

> Publie le site avec GitHub Pages dans un nouveau dépôt, sans modifier mon dépôt TP3. Ajoute un fichier README avec le lien du site, celui du formulaire et celui du journal.

- **Origine :** M4 et M5.
- **Apport :** un lien public et un code consultable.
- **Correction ou limite :** j'ai créé le dépôt et activé GitHub Pages moi-même, car l'IA n'y était pas autorisée. Cette contrainte aurait dû figurer dès le premier message.

#### Prompt 5.3 : contrôler avant le rendu

> Ouvre le site, le formulaire et le tableur sans être connecté, comme le ferait mon enseignant. Compare ensuite le travail aux deux énoncés et liste ce qui manque et ce qui peut me faire perdre des points.

- **Origine :** M6.
- **Apport :** les liens s'ouvrent sans compte, et une liste des livrables manquants a été établie.
- **Correction ou limite :** l'IA évalue ici son propre travail. Son estimation ne remplace pas une relecture humaine.

### Vérification des informations

| Problème | Correction |
|---|---|
| Un extrait de recherche faisait passer un stage de chute libre d'Aerokart (140 €) pour du karting | Prix écarté après lecture de la page, comparaison faite avec City Kart (129 €) |

### Annexe 1. Les 15 prompts à jour

Versions reformulées, regroupées par étape et prêtes à être réutilisées.

#### Étape 1. Stratégie marketing

**1.1 Choisir le projet et la cible**

> Je suis en M2 STAPS et je dois créer un site vitrine fictif lié au karting. Propose une activité crédible dans le Val-d'Oise, sa proposition de valeur en une phrase et deux personas détaillés (âge, métier, pratique, besoins, freins, canaux). Présente les personas dans un tableau.

**1.2 Construire le pipeline et les KPI**

> À partir de ces personas, construis un pipeline en six étapes, du visiteur au client fidèle, avec un taux estimé et justifié à chaque étape. Ajoute 5 à 8 KPI avec leur formule, une cible à trois mois et l'action à mener si la cible n'est pas atteinte.

**1.3 Tester la solidité des chiffres**

> Joue le rôle d'un enseignant en marketing. Quels taux de mon pipeline sont trop optimistes pour un coach qui se lance, et pourquoi ? Refais le calcul avec un scénario pessimiste et indique le nombre de clients nécessaire pour rembourser 360 € de publicité et de communication.

#### Étape 2. Structure et contenus

**2.1 Définir les pages**

> Propose l'arborescence d'un site vitrine d'au moins six pages, dont Accueil, Informations et Formulaire. Pour chaque page, donne son objectif, son contenu et son appel à l'action. Le menu doit être identique partout.

**2.2 Améliorer les textes de l'accueil**

> Relis ma page d'accueil comme un client qui découvre le site. Cite les phrases trop générales, puis réécris-les avec un prix, une durée ou une action concrète. N'invente aucun chiffre absent du site.

**2.3 Compléter la FAQ**

> Quelles questions d'un débutant ou d'un parent manquent dans ma FAQ ? Propose-en trois, avec une réponse courte fondée uniquement sur les informations du site. Vérifie aussi que la FAQ correspond au formulaire.

#### Étape 3. Code HTML et CSS

**3.1 Produire les pages**

> Écris les sept pages en HTML5, un fichier par page, avec une seule feuille de style externe `css/style.css` et un dossier `images/`. N'utilise ni framework ni JavaScript. Chaque image doit avoir un texte alternatif.

**3.2 Vérifier l'affichage sur téléphone**

> Teste les sept pages à 360, 390, 800 et 1 280 px de large. Signale tout débordement, texte coupé ou image absente, corrige uniquement ces points et explique le rôle de chaque media query.

**3.3 Contrôler la lisibilité**

> Calcule le contraste entre le texte et le fond pour les couleurs principales de ma feuille de style. Compare-le au minimum de 4,5 pour 1 des WCAG et propose une correction seulement si une couleur est insuffisante.

#### Étape 4. Google Forms et suivi des leads

**4.1 Créer le formulaire du site**

> Crée un Google Forms de 12 questions au maximum pour qualifier les demandes de coaching : contact, niveau, objectif, budget, échéance, origine et consentement. Relie-le à un Google Sheets, puis ajoute le lien dans la page Formulaire, dans un nouvel onglet.

**4.2 Vérifier la cohérence avec les leads**

> Compare les questions du formulaire avec ma définition d'un lead chaud, tiède et froid. Une réponse peut-elle classer un client dans la mauvaise catégorie ? Manque-t-il une information pour proposer un circuit ?

**4.3 Corriger le formulaire**

> Dans le formulaire Premier Virage, aligne le seuil de budget sur le prix du diagnostic (59 €) et ajoute une question sur la ville, sans dépasser 12 questions. Mets aussi à jour les formules du tableur et la page Informations.

#### Étape 5. Mise en ligne

**5.1 Obtenir un lien**

> Mets le site en ligne et donne-moi un lien que mon enseignant pourra ouvrir sans compte. Indique-moi les étapes que je dois faire moi-même.

**5.2 Publier avec GitHub**

> Publie le site avec GitHub Pages dans un nouveau dépôt, sans modifier mon dépôt TP3. Ajoute un fichier README avec le lien du site, celui du formulaire et celui du journal.

**5.3 Contrôler avant le rendu**

> Ouvre le site, le formulaire et le tableur sans être connecté, comme le ferait mon enseignant. Compare ensuite le travail aux deux énoncés et liste ce qui manque et ce qui peut me faire perdre des points.

### Annexe 2. Mes messages d'origine

Extraits recopiés sans correction. Les passages entre crochets résument un texte long.

- **M1 :** « Bonjour Claude possible de suivre étape par étape toutes les indications de cet exercice ? Les 2 documents que je vais te donner sont les consignes mais attention je pense que ces 2 documents sont liés (à toi de voir). Si tu dois imaginer quelque chose, je veux quelque chose en lien avec le football ou le karting pour le site vitrine »
- **M2 :** « pour cela je veux que tu le fasses toi meme stp : [liste des six étapes restantes : script, lien, tests, captures, export, journal] »
- **M3 :** « lien du site vitrine ? »
- **M4 :** « n'oublie pas qu'il faut faire ça via github ! Est ce que ça pose un problème ? »
- **M5 :** « [adresse de mon dépôt] Je prefere que tu geres ça toi meme »
- **M6 :** « Je veux que tu me dises si une personne extérieure arrive bien à les ouvrir correctement (pour savoir si le prof va réussir à ouvrir) Ensuite je veux que tu me fasses un bilan de ce qui a été réalisé et des manquements (en tenant compte des consignes de base). N'hésite pas à me dire la ou je vais perdre des points [trois liens] »
- **M7 :** « corrige toi même les prompts. Sincèrement je ne sais pas ce que je dois faire de plus »
- **M8 :** « corrige le formulaire Premier Virage »

### Lien du Google Forms

https://docs.google.com/forms/d/e/1FAIpQLSeNRGO4tVDu_G5as7co4neesV3oZls02vzInnUSAmtyhsw-bw/viewform

### Sources des images

Les six images du dossier `images/` sont des dessins SVG générés par code avec Claude Opus 5.6, sans image externe. Le détail figure sur la page « Mentions ». Police : Archivo, licence SIL Open Font License 1.1.
