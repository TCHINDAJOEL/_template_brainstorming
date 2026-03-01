# Brainstorming Structure - Template Reutilisable

## Comment utiliser ce template

### 1. Copier le dossier

```bash
# Copier le template pour un nouveau projet
cp -r _template/ mon-nouveau-projet/
cd mon-nouveau-projet/
```

### 2. Personnaliser le CLAUDE.md

Ouvrir `CLAUDE.md` et remplacer les placeholders :
- `[NOM DU PROJET]` : Le nom de ton projet
- `[DESCRIPTION]` : Une description courte du contexte
- Le mapping des phases dans le skill `status` (optionnel, a faire apres la premiere session)

### 3. Initialiser le projet

```bash
git init
git add .
git commit -m "Initial brainstorming setup"
```

### 4. Lancer Claude Code et commencer

```bash
claude
```

Puis utiliser les commandes :
- `/brainstorm [url1] [url2] [sujet]` - Lancer une session
- `/compare [url1] [url2]` - Comparer des projets
- `/summarize [titre]` - Capturer les idees
- `/evaluate [BRST-ID]` - Evaluer une hypothese
- `/classify [ID] [validated|rejected] [raison]` - Classifier
- `/status` - Dashboard complet

## Structure du template

```
.claude/
  settings.json         -- Permissions et hooks
  agents/
    evaluator.md        -- Agent d'evaluation (scoring FDV, RICE)
    researcher.md       -- Agent de recherche web (background)
    reddit-scout.md     -- Agent de veille Reddit (discussions, retours d'XP)
    twitter-scout.md    -- Agent de veille Twitter/X (sentiment, buzz)
    blog-scout.md       -- Agent de veille articles tech (benchmarks, analyses)
    project-discovery.md -- Agent de decouverte de projets GitHub
  skills/
    brainstorm/SKILL.md -- Session complete multi-sources (SWOT + SCAMPER)
    classify/SKILL.md   -- Classification d'hypotheses (simple/batch/all)
    compare/SKILL.md    -- Comparaison multi-projets (matrice 12 dimensions)
    evaluate/SKILL.md   -- Evaluation approfondie (FDV + RICE + Impact/Effort)
    status/SKILL.md     -- Dashboard complet
    summarize/SKILL.md  -- Resume et capture des hypotheses

brainstorming/
  validated.md          -- Hypotheses validees
  in_review.md          -- Hypotheses en cours d'evaluation
  rejected.md           -- Hypotheses rejetees
  comparison_matrix.md  -- Matrices de comparaison
  session_log.md        -- Journal des sessions (append-only)

actions/
  README.md             -- Convention de statut des actions

recaps/
  README.md             -- Convention des recaps de session

CLAUDE.md               -- Instructions du projet (a personnaliser)
```

## Methodologies integrees

- **SWOT** : Forces / Faiblesses / Opportunites / Menaces
- **SCAMPER** : Substituer / Combiner / Adapter / Modifier / Autre usage / Eliminer / Reverser
- **Matrice 12 dimensions** : Comparaison quantitative ponderee
- **RICE** : Reach x Impact x Confidence / Effort
- **FDV** : Faisabilite + Desirabilite + Viabilite (/30)
- **Impact/Effort** : Quick Win / Strategique / Bonus / A eviter
