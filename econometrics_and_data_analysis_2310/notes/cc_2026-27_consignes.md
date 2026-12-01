# Continuous assessment 2026-27 (Bénédicta) — consignes

Source : `cc_2026-27_consignes.docx` (texte + 4 images : exemple de réponse et listes de variables, retranscrites ici → inutile de relire le .docx).
Dataset : `cc_2026-27_dataset.sav`.

## Modalités
- **Binôme** (trinôme seulement si accepté par le prof). Deadline sur Ieseg-Online, **différente de celle du Capstone**.
- Rendre **2 fichiers** : `Nom1_Prenom1_ Nom2_Prenom2.pdf` (réponses sous chaque question, en PDF) + `Nom1_Prenom1_ Nom2_Prenom2.spv` (output SPSS).
- Le `.spv` doit être **créé sur l'ordinateur d'un des deux** (le prof vérifie l'auteur). Sans `.spv` → **pas corrigé**. Réutiliser le fichier d'un autre groupe = plagiat.
- Pour chaque question : **tableau SPSS copié-collé + interprétation** (pas de tableau ou pas d'explication → 0). Pour les tests : **justifier le choix du test**.
- 1 point par question sauf mention. **25 (+1 bonus) → ramené sur 20.**

## Exemple de réponse attendue (image 1)
« We conclude that they are independent. » → test choisi (chi² d'indépendance) + H0/H1 + vérification des conditions (expected count ≥ 5, donc pas besoin de Fisher) + niveau 5 % → tableau SPSS → « p-value = 12 % > 5 %, pas assez de preuves pour rejeter l'indépendance ». **Conclusion d'abord, puis justification.**

## Problem 1 (fin du chapitre 3) — 10 questions + bonus
1. Q14 (prix accepté, 18-30 ans) : moyenne = 2,5 € ? (5 %). Bonne nouvelle ?
2. IC 95 % de Q15-7 (goût citron) : calcul + sens exact + déduction.
3. Corrélation Q10-4 (aime mayo light) × Q12-12 (importance % de MG), **les deux ordinales** → test + hypothèses.
4. Q10-1 (aime mayo classique) selon `Q122binary_fidelemarque` (0/1) → test à choisir et justifier.
5. Lien Q19-12 (mayo tendance) × Q26-10 (regarde TV/streams) → test ; ceux qui regardent la TV trouvent-ils la mayo plus tendance ?
6. Genre × `lOVECLASSICMAYONNAISE` → test de dépendance ; qui aime le plus ?
7. % « Très intéressante » à Q23-3 (attractivité Bénédicta) **parmi** les revenus 3 500-4 000 € (Q8) → dans l'échantillon ; peut-on généraliser « grande famille à gros revenu » ?
8. Proportion qui ne connaît pas Bénédicta (Q25-1) = 13 % ? (5 %)
9. Q10-1 diffère-t-il selon Q11-1 (fréquence d'achat en supermarché) **considérée nominale** → test (indice : vidéo, méthode peut-être pas vue en cours).
- Bonus : parmi ceux qui connaissent Bénédicta, note moyenne Q24 (/100) > 70 ?

## Problem 2 (fin du chapitre 4) — régression, 10 points
Variable expliquée : **Q10-2 (aime la mayo au citron)**, 0-10 quantitative. Vérifier qu'on utilise la version **numérique** de Q213 et Q132.

Variables explicatives imposées (images 2 et 3) :
Q1.Gendernum (1 = femme, 2 = homme) ; Q12-1 prix influence ; Q12-2 fidèle aux marques ; Q12-3 goût ; Q12-4 texture ; Q12-5 qualité ingrédients ; Q12-11 qualité nutritionnelle ; Q12-12 % MG ; Q3.CSP.numeric ; Q8revenu.ordinal ; Q4.etude.ordinal (0 = pas de diplôme … 6 = Bac+5) ; Q18-1 avec viande (ordinal 0-6) ; Q18-2 avec poisson (ordinal 0-6) ; Q128binary_bio ; Q129binary_locaux ; Q26-1 mayos se ressemblent ; Q26-2 toujours de la mayo à la maison ; Q26-3 parents consommaient ; Q26-4 sort le soir ; Q26-5 nouvelles expériences ; Q22-1 idées de recettes ; Q22-2 chefs connus ; Q22-3 réseaux sociaux ; Q21-1 plus légère ; Q21-2 goûts différents ; Q21-3 moins d'ingrédients ; Q19-1 moderne ; Q19-2 traditionnel ; Q19-3 à la mode ; Q19-4 sain ; Q16-1 bocal en verre ; Q16-2 flacon souple ; Q17-1 recettes originales ; Q17-2 produit en France ; Q14 montant ; Q15-7 goût citron ; Q15-8 goût poivre ; Q231attractiveauchannumeric (0-4, **5 = pas d'avis, 6 = ne connaît pas**) ; Q132.consomaisonMayonnaiseAmoranum (0-6, **« ne connaît pas » et « jamais » codés 0**) ; Q10-1 classique ; Q10-3 poivrée ; Q10-4 light ; Q10-5 ketchup ; Q10-6 aïoli ; Q10-7 béarnaise ; Q10-8 bourguignonne ; Q10-9 cocktail ; Q10-10 piquante ; Q126_binary_francais (dernière).

Questions :
1. Qualité globale « très bonne » ? (R²) 2. Modèle globalement significatif ? (F) 3. Effet de Q10-3 (poivrée). 4. Effet de Q126_binary_francais.
5. **Variables problématiques dans la liste** : les nommer toutes, 2 lignes max chacune (**2 points**).
6. Non-normalité des résidus ? 7. Multicolinéarité ? 8. Hétéroscédasticité avec Q12-2 ? 9. Pourquoi Q24 (note Bénédicta) n'est pas dans le modèle ?

## Problem 3 (fin de la 1re partie du chapitre 5) — ACP, 6 points
Variables (image 4) : Q19-1 à Q19-17 sauf Q19-5 et Q19-10 (images de la mayo) ; Q10-1, Q10-2, Q10-3, Q10-4 ; Q12-1 à Q12-12 ; Q18-3 frites, Q18-6 sandwich/burger, Q18-1 viande, Q18-2 poisson (ordinaux 0-6) ; Q11-3 mayo au restaurant/à emporter ; Q11-4 ketchup à la maison.

1. ACP (Factor Analysis, **Varimax**) : combien de facteurs ? Garder toutes les variables ? Pourquoi ?
2. Variables liées aux **5 premières composantes** + interprétation, types de consommateurs (**2 points**).
3. Ceux qui mangent la mayo avec des frites (Q18-3) accordent-ils de l'importance à la marque (Q12-10) ?
4. Ceux qui tiennent au goût (Q12-3) tiennent-ils aussi à la texture (Q12-4) ?
5. Cette ACP doit-elle servir à expliquer les préférences des clients ? (justifier avec le cours)
