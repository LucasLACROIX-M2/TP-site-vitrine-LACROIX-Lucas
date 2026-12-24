# Journal des prompts

- **Projet :** Premier Virage, site vitrine de coaching karting (fictif)
- **Cours :** M2 STAPS, Communication digitale
- **Auteur :** Lucas Lacroix
- **LLM utilisé :** Claude Opus 5.6 (Anthropic), le 24 décembre 2026

> **À lire avant de rendre, puis à supprimer.** Deux prompts ont réellement été envoyés : les prompts 1 et 2.
> Les prompts marqués « À ENVOYER » sont des propositions. Envoyez ceux qui vous intéressent, puis
> remplacez l'analyse par ce que vous avez vraiment obtenu et corrigé. Ne rendez pas comme utilisé un prompt
> que vous n'avez pas envoyé. L'énoncé demande 3 à 5 prompts significatifs par étape.

## Étape 0. Lancement du projet

### Prompt 1 (envoyé)

Documents joints : les deux énoncés de TP.

> Bonjour Claude possible de suivre étape par étape toutes les indications de cet exercice ? Les 2 documents que je vais te donner sont les consignes mais attention je pense que ces 2 documents sont liés (à toi de voir). Si tu dois imaginer quelque chose, je veux quelque chose en lien avec le football ou le karting pour le site vitrine

**Ce que la réponse a apporté :** le choix du karting, la stratégie marketing, les sept pages, les images, le script des deux Google Forms et un tableur de contrôle.

**Limite du prompt :** il ne précisait ni la cible, ni la zone, ni les prix, ni le style. L'IA a donc fait ces choix seule. Un prompt plus précis aurait permis de les diriger.

**Ce que j'ai corrigé :** À COMPLÉTER après votre relecture.

### Prompt 2 (envoyé)

> pour cela je veux que tu le fasses toi meme stp : [suivi de la liste des six étapes restantes : exécuter le script, mettre le lien, tester, faire les captures, exporter le tableur, compléter le journal]

**Ce que la réponse a apporté :** après ma connexion à mon compte Google, l'IA a exécuté le script. Il a créé les deux formulaires, leurs tableurs, les 8 réponses de l'énoncé, la feuille Statistiques et le graphique. Le lien du formulaire a ensuite été ajouté à la page Formulaire.

**Limite du prompt :** l'IA ne pouvait rien créer sans connexion. J'ai dû saisir mon mot de passe et valider l'accès sur mon téléphone. Elle ne pouvait pas non plus écrire l'analyse de prompts que je n'ai pas envoyés.

**Ce que j'ai corrigé :** À COMPLÉTER.

### Corrections faites par l'IA pendant la production

Ces points sont réels et peuvent servir d'exemples à l'oral.

| Problème | Correction |
|---|---|
| Un extrait de recherche laissait croire que le stage adulte d'Aerokart à 140 € était un stage de karting | La lecture de la page a montré qu'il s'agit de chute libre. Le prix a été écarté, et City Kart (129 €) sert de comparaison |
| Sur mobile, un deux-points se retrouvait seul en début de ligne dans un titre | Espaces insécables ajoutées devant la ponctuation dans toutes les pages |
| Un mini-plan de circuit était mal dessiné sur l'image de la tablette | Élément supprimé |
| Le code collé dans Apps Script s'était inséré à l'intérieur d'une fonction vide déjà présente | Fonction vide supprimée avant l'exécution |
| Un validateur HTML signalait des blocs de tableaux mal balisés | `div role="region"` remplacé par `section` |

## Étape 1. Stratégie marketing

### Prompt 3 (À ENVOYER)

> Relis la page Informations de mon site. Joue le rôle d'un enseignant en marketing : quels taux du pipeline te semblent trop optimistes pour un coach qui se lance, et pourquoi ? Propose une version pessimiste.

**Analyse :** À COMPLÉTER

### Prompt 4 (À ENVOYER)

> Voici ce que je sais des pilotes de loisir autour de moi : [vos observations]. Que faut-il changer dans le persona de Julien ?

**Analyse :** À COMPLÉTER

### Prompt 5 (À ENVOYER)

> Pose-moi cinq questions d'oral sur mes KPI et mon pipeline, une par une, et corrige mes réponses.

**Analyse :** À COMPLÉTER

## Étape 2. Structure et contenus

### Prompt 6 (À ENVOYER)

> Quelles phrases de la page d'accueil sonnent génériques ? Cite-les et propose deux réécritures pour chacune.

**Analyse :** À COMPLÉTER

### Prompt 7 (À ENVOYER)

> Quelle question d'un parent ou d'un débutant manque dans ma FAQ ? Donne-m'en trois, sans inventer de règle ou de prix.

**Analyse :** À COMPLÉTER

### Prompt 8 (À ENVOYER)

> Compare les 12 questions de mon Google Forms avec ma définition d'un lead chaud, tiède et froid. Une question est-elle inutile ?

**Analyse :** À COMPLÉTER

## Étape 3. Code HTML et CSS

### Prompt 9 (À ENVOYER)

> Explique-moi comment fonctionnent les media queries de mon fichier style.css, avec un exemple pour le menu et un pour les cartes d'offres.

**Analyse :** À COMPLÉTER

### Prompt 10 (À ENVOYER)

> Change la couleur principale du site pour [votre choix] en modifiant seulement les variables CSS. Vérifie que le texte reste lisible.

**Analyse :** À COMPLÉTER

### Prompt 11 (À ENVOYER)

> Sur mon téléphone, [ce que vous avez observé en testant]. Corrige uniquement ce point.

**Analyse :** À COMPLÉTER

## Lien du Google Forms

https://docs.google.com/forms/d/e/1FAIpQLSeNRGO4tVDu_G5as7co4neesV3oZls02vzInnUSAmtyhsw-bw/viewform

## Sources des images

Les six images du dossier `images/` sont des dessins SVG générés par code avec Claude Opus 5.6. Ce sont des créations originales pour ce projet, sans image externe. Le détail figure sur la page « Mentions ».

Police : Archivo, licence SIL Open Font License 1.1.
