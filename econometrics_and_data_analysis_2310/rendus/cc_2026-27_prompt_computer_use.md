# Prompt — Contrôle continu Econometrics avec Computer Use

À coller dans une **conversation locale** de l'app Claude desktop, avec **Computer Use activé**.

**Avant de lancer**, crée un dossier `CC_Econometrics` sur ton Bureau avec ces 3 fichiers, téléchargés depuis le repo GitHub `CLASS` (dossier `econometrics_and_data_analysis_2310/`) :
- `cc_2026-27_dataset.sav`
- `cc_2026-27_consignes.docx`
- `rendus/cc_2026-27_guide_spss.md`

Remplace `NOM1_PRENOM1` et `NOM2_PRENOM2` dans le prompt.

---

```
Tu vas réaliser entièrement mon contrôle continu d'Econometrics & Data Analysis (IESEG, 2026-27, cas Bénédicta) sur mon ordinateur, avec Computer Use, dans SPSS et Word. Travaille de façon très rigoureuse et très explicative.

## Fichiers (dossier Bureau/CC_Econometrics)
- cc_2026-27_dataset.sav : le dataset SPSS (800 répondants de 18 à 30 ans).
- cc_2026-27_consignes.docx : l'énoncé. C'est AUSSI le document de réponse : on répond directement dans ce fichier, juste sous chaque question.
- cc_2026-27_guide_spss.md : un guide déjà préparé. Pour chaque question, il donne les menus SPSS, les options à cocher, les résultats attendus (🎯) et une réponse rédigée en anglais (✍️). Lis-le en entier avant de commencer.

## Livrables (exigences du professeur)
1. NOM1_PRENOM1_ NOM2_PRENOM2.pdf : l'énoncé avec les réponses sous chaque question, exporté en PDF.
2. NOM1_PRENOM1_ NOM2_PRENOM2.spv : le fichier Output SPSS contenant TOUTES les analyses, créé et enregistré sur cet ordinateur.
Enregistre aussi la version Word (.docx) avec le même nom, pour que je puisse la modifier.
Ne dépose rien sur Ieseg-Online : je le ferai moi-même.

## Règles de rédaction (notées par le professeur)
- Réponses en anglais.
- Pour CHAQUE question : (1) colle le tableau SPSS pertinent, (2) interprète-le. Pas de tableau ou pas d'explication = 0 point.
- Pour chaque test, suis le format attendu par le prof :
  a. Phrase de conclusion en gras au début (ex. "We conclude that the variables are dependent.").
  b. Pourquoi ce test (type des variables : quantitative/ordinale/nominale ; nombre de groupes ; échantillons indépendants ou non ; conditions vérifiées, ex. expected count ≥ 5, Levene).
  c. H0 et H1 explicites.
  d. Niveau de signification 5 %.
  e. Tableau SPSS.
  f. Lecture de la statistique de test et de la p-value, comparaison à 5 %, décision (reject / cannot reject H0).
  g. Conclusion concrète pour Bénédicta (managériale), avec les chiffres utiles (moyennes, %, intervalles).
- Sois très explicatif, mais sans répéter dix fois la même méthode : une explication détaillée par test, claire et précise.
- Les questions marquées (2 points) méritent une réponse plus développée.

## Méthode de travail
1. Ouvre SPSS, puis File > Open > Data > cc_2026-27_dataset.sav. Repère si SPSS est en anglais ou en français et adapte les noms de menus.
2. Ouvre cc_2026-27_consignes.docx dans Word et fais immédiatement File > Save As "NOM1_PRENOM1_ NOM2_PRENOM2.docx".
3. Traite les questions dans l'ordre (Problem 1 Q1 à Q9 + Bonus, Problem 2 Q1 à Q9, Problem 3 Q1 à Q5). Pour chacune :
   - lance l'analyse exactement comme indiqué dans le guide (menus et options) ;
   - fais une capture d'écran de l'Output et COMPARE tes résultats aux valeurs 🎯 du guide. S'ils diffèrent au-delà de l'arrondi, cherche l'erreur (mauvaise variable, mauvaise option, Select Cases resté actif, version texte au lieu de numérique) et refais l'analyse ;
   - copie le tableau depuis l'Output (clic droit > Copy, ou Copy Special en image si le collage se déforme) et colle-le dans Word sous la question ;
   - rédige la réponse sous le tableau, en t'appuyant sur le ✍️ du guide, mais en l'enrichissant et en utilisant les chiffres réellement obtenus.
4. Enregistre le Word et l'Output SPSS régulièrement (Ctrl+S), en particulier après chaque Problem.

## Points d'attention (pièges repérés)
- Après chaque Data > Select Cases (ex. le Bonus), reviens à "All cases" avant la question suivante.
- P1 Q6 : lis la ligne "Pearson Chi-Square" (p = 0.043), pas "Continuity Correction".
- P1 Q8 : le test binomial affiché par SPSS est unilatéral → multiplie la p-value par 2 et explique-le.
- P1 Q9 : ANOVA à un facteur ; utilise la version numérique de Q11-1 comme facteur (les codes 0-6 servent seulement à nommer les 7 groupes) ; Levene est significatif → lis le test de Welch.
- P2 : 49 variables explicatives, Method Enter ; coche Collinearity diagnostics, Histogram, Normal probability plot, ZRESID vs ZPRED, et Save > unstandardized predicted values + residuals. Utilise les versions numériques de Q213 et Q132. n = 797 (listwise).
- P2 Q5 (2 points) : variables problématiques. Q8revenu.ordinal est codé par ordre alphabétique (7 = <1500 €, 8 = "ne souhaite pas répondre", 9 = >6000 €) ; Q3.CSP.numeric nominale ; Q231attractiveauchannumeric (codes 5/6 non ordinaux, et marque Auchan) ; Q157.goutsCitron quasi identique à Y (r = 0.71) ; Q132 ("jamais" et "ne connaît pas" codés 0) ; Q1.Gendernum codée 1/2. Vérifie chaque point toi-même dans Variable View et via Analyze > Descriptive Statistics > Frequencies, et colle les tableaux qui le prouvent.
- P2 Q8 : fais le nuage de points résidus (RES_1) × Q12-2 via Graphs > Legacy Dialogs > Scatter/Dot.
- P3 : Analyze > Dimension Reduction > Factor, 37 variables, Principal components, eigenvalues > 1, Varimax, KMO and Bartlett, Sorted by size, Suppress < 0.3. SPSS peut numéroter les composantes dans un autre ordre que le guide : identifie-les par les variables qu'elles regroupent, et prends les 5 premières selon TA numérotation SPSS.

## Finalisation
1. Relis tout le Word : chaque question a un tableau + une interprétation ; les numéros et chiffres sont cohérents avec l'Output ; mise en page propre (tableaux pas coupés, lisibles).
2. Enregistre l'Output SPSS : File > Save As > "NOM1_PRENOM1_ NOM2_PRENOM2.spv" dans Bureau/CC_Econometrics.
3. Enregistre le Word, puis File > Save As > PDF : "NOM1_PRENOM1_ NOM2_PRENOM2.pdf".
4. Fais-moi un récapitulatif : les 3 fichiers créés et leur emplacement, toute différence entre tes résultats et le guide (avec ton explication), et les points où tu as dû faire un choix.

Si quelque chose bloque (SPSS ne s'ouvre pas, licence, menu introuvable, fichier manquant), arrête-toi et demande-moi plutôt que d'improviser.
```
