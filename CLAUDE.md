# [NOM DU PROJET] - Espace de Brainstorming Structure

## Contexte

[DESCRIPTION - Decris ici le contexte de ton projet et l'objectif du brainstorming.
Exemples :
- "Exploration et comparaison de frameworks frontend pour notre nouvelle app"
- "Brainstorming pour fusionner 3 projets open-source en une plateforme unifiee"
- "Analyse et selection d'outils pour notre pipeline data"
]

## Structure du projet

```
brainstorming/
  validated.md          -- Hypotheses validees avec justification et prochaines etapes
  in_review.md          -- Hypotheses en cours d'evaluation avec scores impact/effort
  rejected.md           -- Hypotheses rejetees avec raisons et lecons tirees
  comparison_matrix.md  -- Matrices de comparaison quantitatives entre projets
  session_log.md        -- Journal chronologique des sessions (append-only)
```

## Commandes disponibles (6 skills)

| Commande | Usage | Description |
|----------|-------|-------------|
| `/brainstorm` | `/brainstorm [url1] [url2] [sujet]` | Lance une session complete : accepte **plusieurs URLs GitHub** pour analyser, comparer (SWOT + matrice 12 dimensions) et planifier une fusion (SCAMPER) |
| `/compare` | `/compare [url1] [url2] [url3]` | Comparaison approfondie dediee entre 2+ projets : matrice quantitative, forces complementaires, compatibilite fusion, plan d'integration |
| `/evaluate` | `/evaluate [BRST-ID]` | Evaluation en profondeur d'une hypothese : scoring FDV (/30), RICE, matrice impact/effort, analyse de risques, verdict argumente |
| `/summarize` | `/summarize [titre-session]` | Resume la discussion en cours, extrait et classe les hypotheses dans `in_review.md`, log la session |
| `/classify` | `/classify [ID\|batch\|all\|all-except] [...]` | Deplace des hypotheses avec documentation. Modes : simple (`ID`), `batch` (interactif), `all` (toutes d'un coup), `all-except IDs` (toutes sauf certaines) |
| `/status` | `/status` | Dashboard complet : compteurs, hypotheses par statut, scores projets, questions ouvertes, actions suggerees |

## Agents specialises

| Agent | Role | Modele | Mode |
|-------|------|--------|------|
| `researcher` | Recherche web approfondie sur un projet/sujet (GitHub, docs, code) | Sonnet | Background |
| `evaluator` | Evaluation critique d'hypotheses (faisabilite, impact, risques) | Sonnet | Foreground |
| `reddit-scout` | Veille Reddit : discussions communautaires, retours d'XP, comparaisons dans les subreddits tech | Sonnet | Background |
| `twitter-scout` | Veille Twitter/X : sentiment communautaire, buzz, opinions d'influenceurs tech | Sonnet | Background |
| `blog-scout` | Veille articles tech : benchmarks, analyses approfondies, retours production (HN, dev.to, Medium, engineering blogs) | Sonnet | Background |
| `project-discovery` | Decouverte de projets GitHub pertinents quand le sujet est textuel (pas d'URL) | Sonnet | Background |

## Methodologies integrees

- **SWOT** : Analyse Forces/Faiblesses/Opportunites/Menaces par projet
- **SCAMPER** : Generation d'idees de fusion (Substituer/Combiner/Adapter/Modifier/Autre usage/Eliminer/Reverser)
- **Matrice 12 dimensions** : Comparaison quantitative ponderee (communaute, architecture, securite, perf, etc.)
- **RICE Scoring** : Reach x Impact x Confidence / Effort pour prioriser
- **FDV** : Faisabilite + Desirabilite + Viabilite pour evaluer
- **Impact/Effort** : Quadrant Quick Win / Strategique / Bonus / A eviter

## Regles de travail

1. **Langue** : Toujours communiquer en francais
2. **IDs** : Format BRST-XXX incrementiel, jamais de trou dans la sequence
3. **Documentation** : Chaque hypothese doit avoir un "pourquoi" documente
4. **Pas de doublons** : Toujours verifier les 3 fichiers avant d'ajouter
5. **Pas de suppression** : Deplacer entre fichiers, jamais supprimer
6. **Scores justifies** : Chaque note doit s'appuyer sur un fait, pas du feeling
7. **Web** : Utiliser WebSearch/WebFetch librement pour enrichir les analyses
8. **Sous-agents** : Deleguer les recherches en background — lancer `researcher`, `reddit-scout`, `twitter-scout` et `blog-scout` en parallele pour chaque sujet/projet analyse. Utiliser `project-discovery` quand le sujet est textuel sans URL
9. **Session log** : Toujours logger les sessions (append-only, jamais modifier)
