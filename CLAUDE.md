# CLAUDE.md — Repo CLASS

Ce repo est la **mémoire de cours** de l'étudiant : tous les supports de cours, annales et projets du semestre, rangés par matière. Il sert à :
1. **Réviser** (questions, explications, fiches, quiz, entraînement sur annales), souvent depuis le téléphone ;
2. **Produire les rendus** (projets, dossiers, présentations — ex. le Capstone).

Claude ne garde aucun souvenir d'une session à l'autre : **ce fichier et le contenu du repo sont la seule mémoire**. Mets-le à jour quand une convention change ou qu'une info durable apparaît (voir « Journal » en bas).

## Langue

- Répondre à l'étudiant **en français**.
- Les cours sont majoritairement **en anglais** : garder les termes techniques anglais quand c'est utile (avec la traduction si besoin).
- Un rendu est rédigé dans la langue exigée par le cours (en général l'anglais) — en cas de doute, demander.

## Structure

Un dossier par matière, nommé `<intitule>_<code>`. Chaque dossier a un `README.md` (nom, code, crédits).

| Dossier | Matière | Code | Crédits |
|---|---|---|---|
| `advanced_financial_accounting_3874/` | Advanced Financial Accounting | 3874 | 3 |
| `cost_accounting_2313/` | Cost Accounting | 2313 | 2 |
| `designing_and_implementing_a_new_offering_2307/` | Designing and Implementing a New Offering (Capstone) | 2307 | 3 |
| `digital_innovation_3810/` | Digital Innovation | 3810 | 2 |
| `econometrics_and_data_analysis_2310/` | Econometrics & Data Analysis | 2310 | 3 |
| `english_for_debating_2333/` | English for Debating | 2333 | 2 |
| `italien_niveau_3_3352/` | Italien niveau 3 | 3352 | 2 |
| `marketing_management_2331/` | Marketing Management | 2331 | 3 |
| `market_structures_and_prices_4422/` | Market Structures and Prices | 4422 | 3 |
| `operations_management_2315/` | Operations Management | 2315 | 3 |
| `sales_techniques_2332/` | Sales Techniques | 2332 | 2 |
| `trademark_law_2311/` | Trademark Law | 2311 | 2 |

Total : 30 crédits.

### Sous-dossiers à créer au besoin (dans chaque matière)

- `fiches/` — fiches de révision en Markdown générées par Claude (une par chapitre/topic/session), ex. `fiches/ch3_hypothesis_testing.md`.
- `rendus/` — travaux à rendre : brouillons (`.md`) et versions finales (`.docx`, `.pptx`, `.xlsx`, `.pdf`).
- `notes/` — notes personnelles de l'étudiant, consignes orales, infos d'examen.

Les supports de cours restent à la racine du dossier de la matière.

## Conventions de nommage

- Minuscules, `_` entre les mots, **pas d'espaces, pas d'accents, pas de `(1)`**.
- Pas de numéro de version (`v2`, `v3`) dans le nom : garder la dernière version.
- Doublons : **ne jamais supprimer** ; suffixe `_copie`.
- Schémas par matière :
  - Econometrics : `ch<N>_p<M>_<sujet>.pptx` (cours), `exam_<annee>_sujet|corrige.<ext>` (annales), `cc_<annee>_consignes|dataset.<ext>` (contrôle continu).
  - Advanced Financial Accounting : `topic<N>_<sujet>_students|solutions.pdf`, `qa_exercises_students|solutions.pdf`.
  - Trademark Law : `session<N>.pdf`.
  - Capstone : `capstone_<objet>.<ext>`.
  - Autres matières : suivre le découpage du cours (`ch`, `topic`, `session`, `week`…) + sujet court en anglais.

L'étudiant uploade via l'interface web de GitHub avec les noms d'origine. **Quand il signale de nouveaux fichiers** : `git pull`, lister ce qui a été ajouté (sans ouvrir les fichiers), vérifier les formats avec `file`, repérer doublons (`md5sum`) et trous dans les séries, puis renommer avec `git mv` selon ces conventions, commit et push.

## Économie de tokens (important)

- **Ne jamais lire un document sans besoin.** Pour savoir ce qu'il y a : `git ls-files`, `ls -l`, `file` — ça ne coûte rien.
- **Avant d'ouvrir un support, vérifier s'il existe une fiche** dans `fiches/` : la lire en priorité.
- Lire **uniquement les pages/slides utiles** (PDF : paramètre `pages`, max 20 pages par lecture).
- Pour un document surtout textuel, extraire le texte (`pdftotext`, `python-pptx`, `python-docx`) plutôt que de lire les pages en image ; ne passer en lecture visuelle que pour les graphiques, tableaux ou formules.
- Quand un support a été lu en entier, **en faire une fiche** dans `fiches/` pour ne plus jamais avoir à le relire.
- Pour une question précise, chercher d'abord (`pdftotext` + `grep`) plutôt que tout lire.

## Révisions — ce que Claude peut faire

- Expliquer une notion à partir des supports (en citant le fichier et la slide/page).
- Générer une fiche de chapitre dans `fiches/` (définitions, formules, méthodes, pièges, exemple corrigé).
- Faire un quiz / des questions type examen, corriger les réponses de l'étudiant.
- S'entraîner sur les annales : poser le sujet sans montrer le corrigé, puis comparer avec le corrigé.
- Faire un planning de révision par matière (pondérer par les crédits et les dates d'examen notées dans `notes/`).

Format adapté au téléphone : réponses courtes, structurées, pas de gros tableaux. **L'étudiant veut des réponses très synthétiques** : aller à l'essentiel, pas de longues explications.

## Rendus — ce que Claude peut faire

- Lire d'abord les consignes et templates fournis (ex. `capstone_guide_2026-27.pptx`, `capstone_template.docx`, `template_dino_fall26.docx`, `capstone_explication_2026-27.xlsx`) et respecter leur structure.
- Rédiger un brouillon en `.md` dans `rendus/`, itérer avec l'étudiant, puis produire le fichier final au format demandé (`.docx`, `.pptx`, `.xlsx`, `.pdf`).
- Pour Econometrics, le dataset du contrôle continu est un fichier SPSS (`cc_2026-27_dataset.sav`) : il peut être lu en Python (`pyreadstat` / `pandas.read_spss`) pour vérifier ou préparer des analyses.
- Le travail rendu doit rester celui de l'étudiant : aider, structurer, relire, expliquer ; signaler si une consigne interdit l'usage de l'IA.

## Envoi par mail

Un connecteur Gmail est disponible dans les sessions Claude de l'étudiant : Claude peut **envoyer un mail avec pièce jointe** (25 Mo max au total) ou **créer un brouillon** depuis le compte Gmail connecté.

- **Quand l'étudiant demande d'envoyer un mail, l'envoyer directement, sans demander de confirmation** (consigne explicite de l'étudiant).
- Destinataire par défaut (si aucun n'est précisé) : l'étudiant lui-même, via l'adresse du compte Gmail connecté.
- Créer un brouillon au lieu d'envoyer seulement si l'étudiant le demande.
- Pièce jointe > 25 Mo : le signaler et proposer un lien Google Drive à la place.

## Git

- Repo privé personnel : commit et push **directement sur `main`**.
- Toujours `git pull` en début de session (l'étudiant uploade depuis le web).
- Messages de commit en français, courts.
- Fichiers > 100 Mo refusés par GitHub (> 25 Mo via l'upload web).

## Manques connus

- Econometrics : pas de `ch1_p1` (la série commence à la partie 2).
- Trademark Law : `session7` manquante.
- Advanced Financial Accounting : pas de version solutions pour le Topic 6 ; titres des Topics 1 et 2 inconnus (fichiers non lus).
- Matières encore vides : Cost Accounting, Digital Innovation, English for Debating, Italien, Market Structures and Prices, Marketing Management, Operations Management, Sales Techniques.

Mettre à jour cette liste au fil des uploads.

## Journal

Infos durables à retenir (dates d'examen, consignes orales, choix faits pour un rendu, groupe de projet…). Ajouter une ligne datée à chaque nouvelle info.

- 2026-12-01 — Création du repo, des dossiers par matière, renommage des 53 premiers fichiers.
- 2026-12-01 — Capstone (Kraft Heinz / Bénédicta) : offre = mayonnaise Bénédicta riche en protéines, à côté de la recette classique. Marques déposées : logo figuratif « Protein Light » + marque de forme (pot en forme d'haltère), INPI, classe 30, au nom de H.J. Heinz France SAS. Brouillons dans `designing_and_implementing_a_new_offering_2307/rendus/` (consumer insights, data synthesis, trademark). Consignes Trademark Law résumées dans `notes/capstone_trademark_law_consignes.md`.
- 2026-12-01 — Contrôle continu Econometrics : consignes dans `econometrics_and_data_analysis_2310/notes/cc_2026-27_consignes.md`, guide SPSS pas à pas avec résultats attendus dans `rendus/cc_2026-27_guide_spss.md`. Piège repéré : `Q8revenu.ordinal` est codé par ordre alphabétique (pas ordinal).
