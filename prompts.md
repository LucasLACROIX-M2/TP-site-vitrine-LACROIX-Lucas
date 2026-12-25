# Journal des prompts

- **Projet :** Premier Virage, site vitrine de coaching karting (fictif)
- **Cours :** M2 STAPS, Communication digitale
- **Auteur :** Lucas Lacroix
- **LLM utilisé :** Claude Opus 5.6 (Anthropic), le 24 décembre 2026

**Comment ce journal a été rédigé.** Les prompts des parties A à C sont ceux que j'ai réellement envoyés, recopiés tels quels. La partie D contient des questions proposées par l'IA, qu'elle a traitées elle-même à ma demande. Les analyses ont été rédigées par l'IA.

## A. Stratégie, structure et production

### Prompt 1

Documents joints : les deux énoncés de TP.

> Bonjour Claude possible de suivre étape par étape toutes les indications de cet exercice ? Les 2 documents que je vais te donner sont les consignes mais attention je pense que ces 2 documents sont liés (à toi de voir). Si tu dois imaginer quelque chose, je veux quelque chose en lien avec le football ou le karting pour le site vitrine

- **Résultat :** choix du karting, stratégie marketing, sept pages, images, script des deux Google Forms.
- **Limite :** ni la cible, ni la zone, ni les prix, ni le style n'étaient précisés. L'IA a fait ces choix seule.
- **Prompt amélioré :** ajouter la cible, la zone géographique, la fourchette de prix et deux adjectifs pour le style.

### Prompt 2

> pour cela je veux que tu le fasses toi meme stp : [suivi de la liste des six étapes restantes : exécuter le script, mettre le lien, tester, faire les captures, exporter le tableur, compléter le journal]

- **Résultat :** les deux formulaires, leurs tableurs, les 8 réponses de l'énoncé, la feuille Statistiques et le graphique ont été créés, puis le formulaire relié au site.
- **Limite :** l'IA ne pouvait rien créer sans ma connexion à Google et ma validation sur téléphone.

## B. Mise en ligne

### Prompt 3

> lien du site vitrine ?

- **Résultat :** une première version en ligne, visible par moi seul.
- **Limite :** le prompt ne disait pas que l'enseignant devait pouvoir ouvrir le lien.

### Prompt 4

> n'oublie pas qu'il faut faire ça via github ! Est ce que ça pose un problème ?

- **Résultat :** passage à GitHub Pages, qui donne un lien public et rend le code consultable.
- **Limite :** cette contrainte aurait dû figurer dans le premier prompt.

### Prompt 5

> Je prefere que tu geres ça toi meme

- **Résultat :** envoi des fichiers dans le dépôt. La création du dépôt et l'activation de GitHub Pages sont restées à ma charge.

## C. Journal et relecture

### Prompt 6

> Je ne comprends pas cette étape : [suivi du passage sur le journal des prompts]

- **Résultat :** une explication plus simple du rôle du journal.

### Prompt 7

> corrige toi même les prompts. Sincèrement je ne sais pas ce que je dois faire de plus

- **Résultat :** les relectures de la partie D et les corrections du site qui en découlent.
- **Limite :** en déléguant la relecture, c'est l'IA qui juge son propre travail. Un regard humain reste nécessaire.

### Prompt 8

> corrige le formulaire Premier Virage

- **Résultat :** le seuil de budget passe de 60 à 59 €, le prix du diagnostic. La question sur la ville remplace celle sur le moyen d'être recontacté, pour rester à 12 questions. Le tableur de suivi et la page Informations ont été mis à jour.
- **Limite :** le formulaire ne demande plus si la personne préfère un e-mail ou un appel.

## D. Relectures proposées et traitées par l'IA

### Stratégie marketing

| Question | Constat | Suite donnée |
|---|---|---|
| Quels taux du pipeline sont trop optimistes pour un coach qui se lance ? | Le rendez-vous (70 %) et la signature (60 %) supposent un coach déjà connu | Ajout d'un scénario pessimiste dans la rubrique 5 : 2 clients au lieu de 9, ROI d'environ −56 % |
| À partir de combien de clients la communication est-elle remboursée ? | 360 € ÷ 95 € de panier moyen, donc 4 clients | Seuil ajouté sous le tableau |
| Le formulaire permet-il de classer un lead chaud, tiède ou froid ? | Oui, avec l'échéance et le budget. Deux défauts : une personne prête à payer 59 € cochait « Moins de 60 € » et passait en lead froid ; aucune question ne portait sur la ville, utile pour choisir le circuit | Corrigé (voir prompt 8) |

### Structure et contenus

| Question | Constat | Suite donnée |
|---|---|---|
| Quelles phrases de l'accueil sonnent génériques ? | « Trois façons de progresser » et les textes du diagnostic et du pack | Trois réécritures, avec des prix et des actions concrètes |
| Quelles questions manquent dans la FAQ ? | Le coût total, le report et la présence d'un parent | Trois questions ajoutées |
| Les textes correspondent-ils au formulaire ? | La FAQ invitait à poser une question dans le formulaire, qui n'a pas de champ libre | Texte de la FAQ et titre d'appel de l'accueil corrigés |

### Code HTML et CSS

| Question | Constat | Suite donnée |
|---|---|---|
| Comment fonctionnent les media queries ? | Sous 960 px, les offres s'empilent, image à gauche et texte à droite. Sous 700 px, l'image passe au-dessus du texte et les liens du menu se resserrent | Aucune modification nécessaire |
| Les couleurs restent-elles lisibles ? | Contrastes calculés entre 7,6 et 11,4 pour 1, au-dessus du minimum de 4,5 recommandé par les WCAG | Palette conservée |
| Le site tient-il sur un petit téléphone ? | Test des sept pages à 360 px de large : aucun débordement | Aucune modification nécessaire |

### Erreurs corrigées pendant la production

| Problème | Correction |
|---|---|
| Un extrait de recherche faisait passer un stage de chute libre d'Aerokart (140 €) pour du karting | Prix écarté après lecture de la page, comparaison faite avec City Kart (129 €) |
| Sur mobile, un deux-points se retrouvait seul en début de ligne | Espaces insécables ajoutées |
| Le code collé dans Apps Script était tombé dans une fonction vide | Fonction vide supprimée avant l'exécution |
| Un validateur signalait des blocs de tableaux mal balisés | `div role="region"` remplacé par `section` |

## Lien du Google Forms

https://docs.google.com/forms/d/e/1FAIpQLSeNRGO4tVDu_G5as7co4neesV3oZls02vzInnUSAmtyhsw-bw/viewform

## Sources des images

Les six images du dossier `images/` sont des dessins SVG générés par code avec Claude Opus 5.6, sans image externe. Le détail figure sur la page « Mentions ». Police : Archivo, licence SIL Open Font License 1.1.
