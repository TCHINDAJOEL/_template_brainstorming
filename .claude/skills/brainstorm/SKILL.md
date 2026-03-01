---
name: brainstorm
description: Lance une session de brainstorming structuree. Accepte 1 ou plusieurs URLs GitHub ou sujets pour analyser, comparer et fusionner des projets.
argument-hint: [url1] [url2] [...] ou [sujet libre]
allowed-tools: Read, Edit, Write, Grep, Glob, WebSearch, WebFetch, Task
---

# Session de Brainstorming Multi-Sources

Tu dois lancer et faciliter une session de brainstorming structuree qui supporte **plusieurs projets GitHub** en entree pour les analyser, comparer et planifier une fusion.

## Phase 1 : Collecte des sources

1. **Parse `$ARGUMENTS`** pour identifier toutes les sources fournies :
   - URLs GitHub (detecte les patterns `github.com/...`)
   - Sujets textuels (tout ce qui n'est pas un URL)
   - Separes par des espaces

2. **Pour chaque URL GitHub** — lancer **4 agents en parallele** via Task (background) :
   - `researcher` : analyse technique du projet (nom, description, stack, architecture, stars, forks, activite, contributeurs, forces/faiblesses, features, licence)
   - `reddit-scout` : retours communautaires Reddit sur le projet (subreddits pertinents, consensus, critiques, alternatives citees)
   - `twitter-scout` : sentiment Twitter/X autour du projet (buzz, opinions, influenceurs, tendances)
   - `blog-scout` : articles techniques, benchmarks et retours production (HN, dev.to, Medium, engineering blogs)

3. **Pour chaque sujet textuel** — lancer **4 agents en parallele** via Task (background) :
   - `project-discovery` : trouver les 5-8 projets GitHub les plus pertinents pour le sujet
   - `reddit-scout` : discussions communautaires autour du sujet
   - `twitter-scout` : sentiment et tendances autour du sujet
   - `blog-scout` : articles et benchmarks sur le sujet

4. **Lis les fichiers existants** dans `brainstorming/` pour connaitre l'etat actuel.

## Phase 2 : Analyse individuelle (SWOT par projet)

Pour chaque projet source, presente une analyse SWOT :

```
### Projet : [nom]
┌────────────────────────────┬────────────────────────────┐
│ FORCES (interne +)         │ FAIBLESSES (interne -)     │
│ - ...                      │ - ...                      │
├────────────────────────────┼────────────────────────────┤
│ OPPORTUNITES (externe +)   │ MENACES (externe -)        │
│ - ...                      │ - ...                      │
└────────────────────────────┴────────────────────────────┘
```

## Phase 3 : Comparaison (si 2+ sources)

Si plusieurs projets sont fournis, genere une **matrice de comparaison** sur ces 12 dimensions (score 1-10 chacune) :

```
Dimension              Poids   Projet A   Projet B   ...
─────────────────────────────────────────────────────────
Sante communautaire     15%      ?          ?
Velocite maintenance    15%      ?          ?
Qualite documentation   12%      ?          ?
Architecture            12%      ?          ?
Securite                10%      ?          ?
Performance             10%      ?          ?
Licence                  8%      ?          ?
Adoption & confiance     8%      ?          ?
Couverture tests         7%      ?          ?
Experience dev           6%      ?          ?
Sante dependances        4%      ?          ?
Pret pour l'entreprise   3%      ?          ?
─────────────────────────────────────────────────────────
SCORE PONDERE          100%      ?          ?
```

## Phase 4 : Pistes de fusion (SCAMPER)

Si 2+ projets, applique la methode SCAMPER pour generer des idees de fusion :

- **S (Substituer)** : Quel composant de A pourrait remplacer celui de B ?
- **C (Combiner)** : Quelles fonctionnalites de A+B ensemble creent quelque chose de nouveau ?
- **A (Adapter)** : Quels patterns de A resolvent les faiblesses de B ?
- **M (Modifier)** : Quelle feature devrait etre amplifiee ou reduite dans le projet fusionne ?
- **P (Autre usage)** : Quel module d'un projet peut servir un autre objectif ?
- **E (Eliminer)** : Quels doublons ou complexites inutiles supprimer ?
- **R (Reverser)** : Et si l'architecture etait inversee ?

## Phase 5 : Synthese et hypotheses

Presente **8 a 15 hypotheses** organisees par axes :

1. **Architecture & Infrastructure** : Decisions de stack, patterns, structure
2. **Fonctionnalites & UX** : Features a combiner, ajouter, ameliorer
3. **Performance & Optimisation** : Gains identifies, bottlenecks a resoudre
4. **Securite & Fiabilite** : Vulns a corriger, pratiques a adopter
5. **Integration & Extensibilite** : APIs, plugins, interop
6. **Fusion & Hybridation** : Comment combiner les meilleurs morceaux

Pour chaque hypothese, indique :
- Source(s) : quel(s) projet(s) l'inspirent
- Impact estime : Haut / Moyen / Bas
- Effort estime : Haut / Moyen / Bas
- Justification en 1-2 phrases

## Phase 6 : Questions ouvertes

Pose **3 a 5 questions ouvertes** strategiques pour orienter la suite de la discussion.

Rappelle a l'utilisateur les commandes disponibles :
- `/summarize` pour capturer les idees dans `in_review.md`
- `/compare` pour approfondir la comparaison entre projets
- `/evaluate` pour evaluer une hypothese en profondeur
- `/classify` pour valider ou rejeter une hypothese

## Regles
- Sois creatif mais realiste
- Appuie chaque affirmation sur des donnees concretes quand possible
- Explique le "pourquoi" et le "comment", pas juste le "quoi"
- Si un seul projet est fourni, saute les phases 3 et 4
- Ne bloque pas si un URL est inaccessible : note-le et continue avec les autres sources
