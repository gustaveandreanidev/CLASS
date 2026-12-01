# Contrôle continu 2026-27 — Guide SPSS pas à pas

Résultats calculés par Claude sur `cc_2026-27_dataset.sav` (Python, mêmes méthodes que SPSS). **Tes chiffres SPSS doivent être identiques ou à l'arrondi près** ; si ce n'est pas le cas, tu t'es trompé de variable ou d'option.

Pour chaque question : 🖱️ = clics SPSS · 🎯 = ce que tu dois trouver · ✍️ = réponse à adapter (en anglais, comme le devoir).
Rappel du prof : pour chaque question, **colle le tableau SPSS + interprète** ; pour un test, **justifie le choix du test**, donne **H0/H1**, la **p-value** et la **conclusion**.

---

## 0. Avant de commencer

1. Ouvre `cc_2026-27_dataset.sav` dans SPSS **sur ton ordinateur** (le prof vérifie qui a créé le `.spv`).
2. Fais toutes les analyses dans la même session, puis **File > Save As** la fenêtre Output : `Nom1_Prenom1_ Nom2_Prenom2.spv`.
3. Après chaque **Data > Select Cases**, pense à revenir à **All cases** avant la question suivante.

---

# Problem 1

### Q1. Prix moyen accepté = 2,5 € ? (Q14)

🖱️ **Analyze > Compare Means > One-Sample T Test** → Test Variable : `Q14.montant` → Test Value : **2.5** → OK.

🎯 n = 800 · moyenne = **3.34 €** · écart-type = 1.15 · t = **20.57** · df = 799 · p < 0.001 · IC 95 % de la différence : [0.76 ; 0.92].

✍️ *We test a mean on one sample against a target value, so we use the one-sample t-test (n = 800 is large, so the test is valid even if Q14 is not perfectly normal). H0: µ = 2.5 €; H1: µ ≠ 2.5 €. The p-value is below 0.001 < 5%, so we reject H0: the mean amount people are willing to pay is not 2.5 €. It is significantly higher (3.34 € in the sample; the mean is between 3.26 € and 3.42 € with 95% confidence). This is good news: young consumers accept a higher price than our selling price, so we may have room to increase it.*

### Q2. IC 95 % du goût citron (Q15-7)

🖱️ **Analyze > Descriptive Statistics > Explore** → Dependent List : `Q157.goutsCitron` → Display : Statistics → OK. (Lis la ligne « 95% Confidence Interval for Mean ».)

🎯 moyenne = **4.49** · écart-type = 3.14 · IC 95 % = **[4.27 ; 4.71]**.

✍️ *We are 95% confident that the true mean attraction to a lemon-flavoured mayonnaise in the population of 18-30 year olds is between 4.27 and 4.71 out of 10. Exact meaning: if we drew many samples and built an interval each time, 95% of these intervals would contain the true population mean. Since the whole interval is below 5 (the middle of the scale), young people are on average rather not attracted by a lemon taste: it is not a priority flavour for a new product.*

### Q3. Corrélation mayo light (Q10-4) × importance du % de MG (Q12-12), variables ordinales

🖱️ **Analyze > Correlate > Bivariate** → `Q104.Mayonnaiselightouall` + `Q1212accordLepourcentagedematieregrasseestimportant` → décoche Pearson, coche **Spearman** (et **Kendall's tau-b** si tu veux montrer les deux) → Two-tailed → OK.

🎯 Spearman rho = **0.281**, p < 0.001 · Kendall tau-b = 0.214, p < 0.001 · n = 800.

✍️ *Both variables are ordinal, so we use a rank correlation (Spearman), not Pearson. H0: the two variables are not correlated in the population (ρ = 0); H1: they are correlated. rho = 0.28 with a p-value below 0.001 < 5%: we reject H0. The variables are positively correlated: people who care about the fat percentage tend to like light mayonnaise more. The correlation is weak to moderate.*

### Q4. Goût pour la mayo classique (Q10-1) selon la fidélité à la marque (binaire)

🖱️ **Analyze > Compare Means > Independent-Samples T Test** → Test Variable : `Q101.Mayonnaiseclassique` → Grouping Variable : `Q122binary_fidelemarque` → **Define Groups** : 0 et 1 → OK.

🎯 Groupe 0 (peu fidèles) : n = 225, moyenne **7.32** · Groupe 1 (très fidèles) : n = 575, moyenne **7.97** · Levene : F = 3.70, **p = 0.055** → variances égales → **lis la 1re ligne** : t = **4.31**, df = 798, p < 0.001.

✍️ *We compare the mean of a quantitative variable (0-10 scale) between two independent groups, so we use the independent-samples t-test. Levene's test (p = 0.055 > 5%) does not reject equal variances, so we read the first row. H0: the mean liking of classic mayonnaise is the same for loyal and non-loyal people; H1: it differs. t = 4.31, p < 0.001 < 5%: we reject H0. Brand-loyal people like classic mayonnaise significantly more (7.97 vs 7.32 out of 10).*

### Q5. Mayo « tendance » (Q19-12) × regarder TV/streams (Q26-10)

🖱️ **Analyze > Correlate > Bivariate** → `Q1912.imagemayoproduittendance` + `Q2610regardertvstream` → **Pearson** (les deux sont des échelles 0-10, traitées comme quantitatives) → OK.

🎯 Pearson r = **0.159**, p < 0.001 (Spearman 0.147, p < 0.001, même conclusion).

✍️ *Both variables are 0-10 scales that we treat as quantitative, so we run a Pearson correlation test. H0: no correlation in the population; H1: the variables are correlated. r = 0.16, p < 0.001 < 5%: we reject H0, the variables are related. The correlation is positive, so people who watch TV or streams more tend to see mayonnaise as more trendy. However, the link is weak (r = 0.16), a correlation does not prove causality, and the variable mixes TV and streaming, so we cannot say that watching TV itself makes people find mayonnaise trendy.*

### Q6. Genre × « aime la mayo classique » (binaire)

🖱️ **Analyze > Descriptive Statistics > Crosstabs** → Rows : `Q1.Gendernum` · Columns : `lOVECLASSICMAYONNAISE` → **Statistics** : Chi-square → **Cells** : Observed, Expected, **Row** percentages → OK.

🎯 Femmes : 338/410 aiment = **82.4 %** · Hommes : 299/390 = **76.7 %** · **Pearson Chi-Square = 4.105, df = 1, p = 0.043** · aucune cellule attendue < 5 (min 79.5).
⚠️ SPSS affiche aussi « Continuity Correction » (p = 0.053) : le cours lit la ligne **Pearson Chi-Square**.

✍️ *Both variables are qualitative, so we use the chi² test for independence. All expected counts are above 5, so Fisher's exact test is not needed. H0: gender and loving classic mayonnaise are independent; H1: they are dependent. Chi² = 4.11, p = 0.043 < 5%: we reject H0, the variables are dependent. Women love classic mayonnaise more: 82.4% of women vs 76.7% of men.*

### Q7. % « Très intéressante » (Q23-3) parmi les revenus 3 500-4 000 € (Q8)

🖱️ **Analyze > Descriptive Statistics > Crosstabs** → Rows : `Q8.revenu_menage` · Columns : `Q233.attractiveBenedicta` → Cells : Observed + **Row** percentages → OK.

🎯 Ligne 3 500-4 000 € : n = 64, dont **20 « Très intéressante » = 31.3 %**. Pour comparaison : 33.1 % sur tout l'échantillon.

✍️ *In the sample, 31.3% (20 out of 64) of respondents whose household income is between 3,500 and 4,000 € per month find Bénédicta "very interesting". We cannot deduce that large families with a large income are more attracted in the population: (1) this percentage is even slightly below the whole sample (33.1%); (2) income says nothing about family size (that would be Q6, not used here); (3) a percentage observed in a sample does not prove anything about the population without a test.*

➕ Option pour aller plus loin : un chi² entre revenu (sans « Ne souhaite pas répondre ») et « Très intéressante oui/non » donne p = 0.09 > 5 % → pas de lien significatif. (Le chi² sur le tableau complet n'est pas valide : 39 % des cellules ont un effectif attendu < 5.)

### Q8. Proportion qui ne connaît pas Bénédicta = 13 % ? (Q25-1)

🖱️ **Analyze > Nonparametric Tests > One Sample** → onglet **Fields** : garde seulement `Q251.benedictaJeconnaislamarqueBenedicta` → onglet **Settings** : Customize tests → **Compare observed binary probability to hypothesized (Binomial test)** → Options : Hypothesized proportion **0.13**, définis le succès comme la valeur **« Non »** → Run.

🎯 « Non » = 100/800 = **12.5 %** · SPSS affiche une p-value **unilatérale ≈ 0.36** → comme dit le cours, **multiplie par 2 : p ≈ 0.71**.

✍️ *We study one proportion with two outcomes on one sample, so we use the binomial test. H0: the proportion of people who do not know Bénédicta is 13%; H1: it is not 13%. In the sample it is 12.5% (100 out of 800). SPSS displays a one-tailed p-value, so the two-tailed p-value is about 0.71 > 5%: we cannot reject H0. The proportion of people who do not know the brand may be equal to 13% in the population.*

### Q9. Goût mayo classique (Q10-1) selon la fréquence d'achat (Q11-1, nominale)

On compare une moyenne entre **7 groupes indépendants** → **ANOVA à un facteur** (c'est la méthode « pas vue en cours » de l'indice).

🖱️ **Analyze > Compare Means > One-Way ANOVA** → Dependent : `Q101.Mayonnaiseclassique` · Factor : `Q111.FrequenceMayonnaiseacheteeenmagasinsupermarcheordinal` (SPSS exige un facteur numérique ; ici les codes 0-6 servent seulement à nommer les 7 groupes, donc la variable est bien traitée comme nominale) → **Options** : Descriptive, **Homogeneity of variance test**, **Welch** → OK.

🎯 Moyennes : Jamais 5.11 · Quelques fois par an 5.84 · ~1 fois/mois 6.93 · Plusieurs fois/mois 7.72 · Chaque semaine 7.89 · Plusieurs fois/semaine 8.74 · Tous les jours 9.11.
ANOVA : F = **42.14**, p < 0.001 · Levene : **p < 0.001** (variances inégales) → lis le **Welch** : F = **34.56**, p < 0.001.

✍️ *We compare the mean of a quantitative variable across seven independent groups (Q11-1 considered as nominal), so we use a one-way ANOVA. H0: the mean liking of classic mayonnaise is the same in all groups; H1: at least one mean differs. Levene's test rejects equal variances (p < 0.001), so we read the Welch robust test: F = 34.56, p < 0.001 < 5%. We reject H0: how much people like mayonnaise differs significantly depending on how often they buy it, from 5.1/10 for those who never buy it to 9.1/10 for daily buyers.*

### Bonus. Parmi ceux qui connaissent Bénédicta, note moyenne (Q24) > 70 ?

🖱️ **Data > Select Cases** → If condition : `Q251.benedictaJeconnaislamarqueBenedicta = 'Oui'` → OK. Puis **Analyze > Compare Means > One-Sample T Test** → `Q24.notebenedicta`, Test Value **70** → OK. Ensuite remets **All cases**.

🎯 n = 700 · moyenne = **70.80** · t = 1.10 · p bilatérale = 0.270 → **p unilatérale = 0.135** (SPSS récents l'affichent directement : « One-Sided p »).

✍️ *We first keep only people who know Bénédicta, because those who do not know it were given a grade of 0. We test one mean against a value with a one-sided alternative, so we use the one-sample t-test. H0: µ ≤ 70; H1: µ > 70. The mean is 70.8, but the one-sided p-value is 0.135 > 5%: we cannot reject H0. We cannot say that the average grade is significantly larger than 70 in the population.*

---

# Problem 2 — Régression (lemon mayonnaise)

🖱️ **Analyze > Regression > Linear**
- Dependent : `Q102.Mayonnaiseaucitron`
- Independent(s) : les **49 variables** de la liste (voir `notes/cc_2026-27_consignes.md`), Method : **Enter**. ⚠️ Pour Q213 et Q132 prends bien les versions numériques : `Q213.plusconsomaisonnombrereduitdingredients` et `Q132.consomaisonMayonnaiseAmoranum`.
- **Statistics** : Estimates, Model fit, **Collinearity diagnostics**
- **Plots** : Y = `*ZRESID`, X = `*ZPRED` ; coche **Histogram** et **Normal probability plot**
- **Save** : Unstandardized **Predicted values** et **Residuals**
- OK. (n = 797 : 3 répondants ont une réponse manquante et sont exclus automatiquement.)

### Q1. Qualité « très bonne » ? (Model Summary)

🎯 R² = **0.628** · R² ajusté = **0.604**.

✍️ *The adjusted R² is 0.604: the model explains about 60% of the variance of the liking for lemon mayonnaise. This is a good quality, but not "very good". Moreover, this quality is mainly driven by Q15-7 (attraction to a lemon taste), which measures almost the same thing as the explained variable (see Q5).*

### Q2. Globalement significatif ? (ANOVA)

🎯 F = **25.73** (df 49 et 747), **p < 0.001**.

✍️ *H0: all coefficients are equal to 0 (the model explains nothing); H1: at least one coefficient differs from 0. F = 25.73 with p < 0.001 < 5%: we reject H0, the model is globally significant.*

### Q3. Effet de Q10-3 (mayo poivrée)

🎯 B = **0.323**, t = 9.41, p < 0.001.

✍️ *The coefficient is significant (p < 0.001). When the liking for pepper mayonnaise increases by 1 point, the liking for lemon mayonnaise increases by 0.32 point on average, everything else being equal. People who like one flavoured mayonnaise tend to like the others.*

### Q4. Effet de Q126_binary_francais

🎯 B = **0.273**, t = 1.66, **p = 0.098**.

✍️ *The p-value is 0.098 > 5%, so the coefficient is not significantly different from 0: we cannot conclude that the importance of French ingredients has an effect on the liking for lemon mayonnaise. (If it were significant, it would mean that people for whom French origin matters rate lemon mayonnaise 0.27 point higher, everything else being equal.)*

### Q5. Variables problématiques (2 points) — 2 lignes max chacune

✍️
- **Q8revenu.ordinal**: despite its name it is not ordinal. Codes follow alphabetical order (7 = less than 1,500 €, 8 = "does not want to answer", 9 = more than 6,000 €), so the numbers mean nothing.
- **Q3.CSP.numeric**: a nominal variable with 6 categories coded 1 to 6. These numbers are just labels; it should be replaced by dummy variables.
- **Q231attractiveauchannumeric**: codes 5 ("no opinion") and 6 ("does not know the brand") are not on the 0-4 scale, so the variable cannot be used as a number. It is also about Auchan, unrelated to our question.
- **Q157.goutsCitron**: "attracted by a lemon taste" is almost the same question as the explained variable (r = 0.71). It explains Y by itself (circular) and inflates the R².
- **Q132.consomaisonMayonnaiseAmoranum**: "never" and "I do not know this product" are both coded 0, so 0 mixes two different meanings.
- **Q1.Gendernum** (moins grave, à mentionner) : nominal coded 1/2. It works with two categories, but it should be recoded 0/1 to be a proper dummy.

(À la limite : Q4.etude.ordinal, Q181 et Q182 sont ordinales, traitées comme quantitatives ; et 49 variables dont la grande majorité ne sont pas significatives.)

### Q6. Normalité des résidus

🖱️ Regarde l'**histogramme** et le **P-P plot** produits par la régression.

🎯 Forme en cloche, légère asymétrie à gauche (skewness −0.25), queues un peu épaisses (kurtosis +1.1). Un test de Shapiro-Wilk rejetterait la normalité stricte (p < 0.001), mais c'est fréquent avec 797 cas.

✍️ *The histogram is bell-shaped and the points of the P-P plot stay close to the diagonal, with small departures in the tails. Residuals are "more or less" normal. With 797 observations, this small departure is not a problem for the tests.*

### Q7. Multicolinéarité

🎯 Colonne **VIF** du tableau Coefficients : tous **< 5** (le plus élevé : 2.59 pour Q10-3).

✍️ *All VIFs are below 5 (maximum 2.59), so multicollinearity is not an issue in this model.*

### Q8. Hétéroscédasticité avec Q12-2 (fidélité)

🖱️ **Graphs > Legacy Dialogs > Scatter/Dot > Simple Scatter** → Y : `RES_1` (résidu sauvegardé) · X : `Q122accordJesuisfideleauxmarquesdemayonnaisequejeconnais` → OK.

🎯 Pas de forme en cône : la dispersion des résidus reste à peu près la même pour toutes les valeurs de Q12-2 (écart-type des résidus entre ~1.5 et 2.0 selon le niveau).

✍️ *The residual plot against Q12-2 shows no funnel (conic) shape: the spread of residuals is roughly the same for every level of brand loyalty. We do not detect heteroscedasticity with this variable.*

### Q9. Pourquoi Q24 (note de Bénédicta) n'est pas dans le modèle ?

✍️ *First, the 100 respondents who do not know Bénédicta were given a grade of 0, which is not a real grade: including Q24 would bias the model (we would have to remove them first, losing 100 cases). Second, there is no logical reason why the grade given to one brand would explain how much people like lemon mayonnaise as a product.*

---

# Problem 3 — ACP (PCA)

🖱️ **Analyze > Dimension Reduction > Factor** → les **37 variables** de la liste (voir la fiche des consignes) →
- **Descriptives** : Initial solution, **KMO and Bartlett's test of sphericity**
- **Extraction** : Method **Principal components**, Correlation matrix, **Eigenvalues greater than 1**, Scree plot
- **Rotation** : **Varimax**, Display rotated solution
- **Options** : Sorted by size, Suppress small coefficients **< 0.3**
- OK. (n = 797.)

⚠️ SPSS peut numéroter les composantes dans un autre ordre que ci-dessous : **identifie-les par leur contenu**.

### Q1. Combien de facteurs ? Garder toutes les variables ?

🎯 KMO = **0.886** · Bartlett p < 0.001 → l'ACP est pertinente. **9 composantes** ont une valeur propre > 1 ; elles expliquent **59.0 %** de la variance.
Communalités < 0.5 : **Q12-1 prix (0.37)**, Q12-4 texture (0.43), Q19-11 plaisir (0.44), Q11-4 ketchup à la maison (0.44), Q19-2 traditionnel (0.46), Q19-17 pique-niques (0.48), Q11-3 mayo au restaurant (0.49).

✍️ *KMO = 0.886 and Bartlett's test is significant (p < 0.001), so variables are correlated enough to run a PCA. Using Kaiser's rule (eigenvalue > 1), 9 components are created, explaining 59% of the total variance. Not all variables should be kept: seven have a communality below 0.5, meaning they are poorly represented by the components. The worst is Q12-1 (importance of price, 0.37), which does not load strongly on any component; it is the first candidate to remove. Moreover, some variables are ordinal (Q18, Q11), while a PCA assumes quantitative variables.*

### Q2. Les 5 premières composantes (2 points)

Familles trouvées (loading > 0.6 = très lié) :

| Famille | Variables (loading) |
|---|---|
| **Qualité / éthique des ingrédients** | Q12-9 locaux (0.83), Q12-7 œufs plein air (0.81), Q12-6 français (0.80), Q12-8 bio (0.76), Q12-5 qualité (0.75), Q12-11 nutrition (0.64), Q12-12 % MG (0.55) |
| **Convivialité / repas partagés** | Q19-15 repas de famille (0.74), Q19-14 fêtes (0.72), Q19-16 amis (0.71), Q19-7 festif (0.62), Q19-17 pique-niques (0.58), Q19-11 plaisir (0.49), Q19-2 traditionnel (0.48) |
| **Image moderne / tendance** | Q19-8 original (0.73), Q19-12 tendance (0.72), Q19-3 à la mode (0.71), Q19-1 moderne (0.68), Q19-4 sain (0.67) |
| **Usage fast-food** | Q18-3 frites (0.79), Q18-6 sandwich/burger (0.75), Q18-1 viande (0.70), Q10-1 aime la classique (0.50), Q11-3 restaurant (0.45) |
| **Goûts aromatisés** | Q10-2 citron (0.75), Q10-3 poivrée (0.75), Q10-4 light (0.49) |
| Marque / fidélité | Q12-10 marque (0.77), Q12-2 fidélité (0.80), Q12-4 texture (0.44), Q12-3 goût (0.38) |
| Restriction santé | Q19-9 limite à cause des calories (0.73), Q12-12 % MG (0.57), Q19-13 dépassé (0.53) |
| Autres usages | Q18-2 poisson (0.57), Q11-4 ketchup (0.53), Q11-3 restaurant (0.44) |
| Banal / prix | Q19-6 banal (0.75), Q12-1 prix (0.52) |

Dans notre calcul, l'ordre SPSS probable des 5 premières est : **1 Convivialité · 2 Qualité des ingrédients · 3 Image tendance · 4 Usage fast-food · 5 Restriction santé**. Vérifie avec ton tableau « Rotated Component Matrix ».

✍️ *(adapte avec tes numéros SPSS)* *Each component groups variables measuring the same idea, which suggests different types of consumers: "responsible buyers" who care about ingredient quality and origin; "convivial consumers" who see mayonnaise as a product for family, friends and festive meals; consumers who see mayonnaise as a modern, trendy and original product; "fast-food users" who eat it with fries, burgers and meat; and health-restricted consumers who limit it because of calories and fat.*

### Q3. Frites (Q18-3) et importance de la marque (Q12-10) ?

🎯 Dans l'ACP : Q18-3 → famille fast-food (0.79) ; Q12-10 → famille marque (0.77) : **deux familles différentes**. Corrélation de Spearman (Analyze > Correlate > Bivariate) : rho = **0.086**, p = 0.014.

✍️ *No. The two variables belong to two different components (fast-food use and brand), and their loadings on the other's component are close to 0. A Spearman correlation is statistically significant (p = 0.014) but negligible (rho = 0.09): eating mayonnaise with fries is practically unrelated to caring about the brand.*

### Q4. Goût (Q12-3) et texture (Q12-4) ?

🎯 Les deux chargent (modestement) sur la même famille « marque » : 0.38 et 0.44 ; communalités faibles (0.53 et 0.43). Corrélation : Pearson r = **0.35** (Spearman 0.40), p < 0.001.

✍️ *Yes, to some extent: both variables load on the same component (with moderate loadings, 0.38 and 0.44) and they are positively correlated (r = 0.35, p < 0.001). People who care about taste also tend to care about texture, but the link is moderate and both variables are not very well represented in the PCA (communalities around 0.4-0.5).*

### Q5. Cette ACP doit-elle servir à expliquer les préférences ?

✍️ *No. A PCA is a data reduction (descriptive) method: it groups correlated variables into families, but there is no explained variable, so it cannot explain or predict preferences; a regression would be needed for that. Moreover, the assumptions of the lecture are not well met: the variables mix different concepts (image of mayonnaise, liking of products, choice criteria, consumption situations), some are ordinal, and the 9 components only capture 59% of the variance. The PCA is useful to describe the data and to build consumer groups (for example with a clustering), not to explain preferences.*
