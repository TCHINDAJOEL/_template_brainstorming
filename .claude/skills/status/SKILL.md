---
name: status
description: Affiche un dashboard complet de l'etat du brainstorming avec toutes les hypotheses, scores et statistiques.
allowed-tools: Read, Grep, Glob
---

# Dashboard Brainstorming — Vue Complete

Tu dois lire tous les fichiers du projet et presenter un tableau de bord professionnel et actionnable.

## Instructions

### Etape 1 : Collecter les donnees

Lis les fichiers suivants **en parallele** (utilise Read sur tous) :

**Brainstorming :**
- `brainstorming/validated.md`
- `brainstorming/in_review.md`
- `brainstorming/rejected.md`
- `brainstorming/session_log.md`
- `brainstorming/comparison_matrix.md`

**Actions :**
- Lis tous les fichiers `actions/ACT-*.md` (utilise Glob `actions/ACT-*.md`)

**Recaps :**
- Lis le recap le plus recent dans `recaps/` (utilise Glob `recaps/SESSION-*.md`, prends le dernier)

### Etape 2 : Analyser et compter

Pour chaque fichier de brainstorming, compte :
- Nombre d'hypotheses validees (cherche les `### BRST-` dans validated.md)
- Nombre d'hypotheses en revue (cherche les `### BRST-` dans in_review.md)
- Nombre d'hypotheses rejetees (cherche les `### BRST-` dans rejected.md)
- Nombre de sessions logguees

Pour les actions :
- Compte les `[ ]` (a faire), `[~]` (en cours), `[x]` (termine), `[!]` (bloque)

### Etape 3 : Generer le dashboard

Affiche le dashboard suivant :

```
╔═══════════════════════════════════════════════════════════════════════╗
║                    [NOM DU PROJET] — DASHBOARD                       ║
║                    Date : [date du jour]                             ║
╠═══════════════════════════════════════════════════════════════════════╣
║                                                                       ║
║  HYPOTHESES                                                          ║
║  ┌──────────────┬──────────────┬──────────────┬──────────────┐       ║
║  │  Validees    │  En revue    │  Rejetees    │  TOTAL       │       ║
║  │     [N]      │     [N]      │     [N]      │    [N]       │       ║
║  └──────────────┴──────────────┴──────────────┴──────────────┘       ║
║                                                                       ║
║  SESSIONS : [N] session(s) enregistree(s)                            ║
║  ACTIONS  : [N] a faire | [N] en cours | [N] terminees               ║
║                                                                       ║
╠═══════════════════════════════════════════════════════════════════════╣
║ CONTEXTE — OU EN EST-ON ?                                            ║
╠═══════════════════════════════════════════════════════════════════════╣
║                                                                       ║
║  [Resume en 3-5 lignes de l'etat actuel du projet :                  ║
║   - D'ou on vient (projet source analyse)                            ║
║   - Ce qu'on a decide (decisions strategiques cles)                  ║
║   - Ou on en est (phase actuelle, derniere action)                   ║
║   - Ce qui bloque ou attend (questions ouvertes principales)]         ║
║                                                                       ║
╠═══════════════════════════════════════════════════════════════════════╣
║ HYPOTHESES VALIDEES                                                   ║
╠═══════════════════════════════════════════════════════════════════════╣
║                                                                       ║
║  ID        Titre                              FDV    RICE   Phase    ║
║  ────────────────────────────────────────────────────────────────    ║
║  BRST-XXX  [titre]                            ??/30  ??.?   ?       ║
║  ...                                                                  ║
║                                                                       ║
╠═══════════════════════════════════════════════════════════════════════╣
║ HYPOTHESES EN REVUE — A TRAITER                                      ║
╠═══════════════════════════════════════════════════════════════════════╣
║                                                                       ║
║  QUICK WINS (impact haut, effort bas — a valider en priorite) :      ║
║  ────────────────────────────────────────────────────────────────    ║
║  BRST-XXX  [titre]                                                   ║
║  ...                                                                  ║
║                                                                       ║
║  STRATEGIQUES (impact haut, effort moyen/haut) :                     ║
║  ────────────────────────────────────────────────────────────────    ║
║  BRST-XXX  [titre]                                                   ║
║  ...                                                                  ║
║                                                                       ║
║  BONUS / A EVALUER :                                                  ║
║  ────────────────────────────────────────────────────────────────    ║
║  BRST-XXX  [titre]                                                   ║
║  ...                                                                  ║
║                                                                       ║
╠═══════════════════════════════════════════════════════════════════════╣
║ ACTIONS EN COURS                                                      ║
╠═══════════════════════════════════════════════════════════════════════╣
║                                                                       ║
║  [ACT-XXX] [titre]              Statut: [A revoir/En cours/...]      ║
║            Hypotheses liees: BRST-XXX                                 ║
║  ...                                                                  ║
║                                                                       ║
╠═══════════════════════════════════════════════════════════════════════╣
║ ROADMAP — PHASES                                                      ║
╠═══════════════════════════════════════════════════════════════════════╣
║                                                                       ║
║  Phase 1 — [Nom]    [N validees / M total]  [█████░░░░░] ??%        ║
║  Phase 2 — [Nom]    [N validees / M total]  [░░░░░░░░░░]  0%        ║
║  Phase 3 — [Nom]    [N validees / M total]  [░░░░░░░░░░]  0%        ║
║  ...                                                                  ║
║                                                                       ║
║  [NOTE: Personnaliser le mapping des phases dans ce fichier           ║
║   apres la premiere session de brainstorming]                         ║
║                                                                       ║
╠═══════════════════════════════════════════════════════════════════════╣
║ QUESTIONS OUVERTES                                                    ║
╠═══════════════════════════════════════════════════════════════════════╣
║                                                                       ║
║  1. [question extraite des hypotheses ou actions]                     ║
║  2. [question]                                                        ║
║  3. [question]                                                        ║
║  ...                                                                  ║
║                                                                       ║
╠═══════════════════════════════════════════════════════════════════════╣
║ PROCHAINES ACTIONS RECOMMANDEES                                       ║
╠═══════════════════════════════════════════════════════════════════════╣
║                                                                       ║
║  [Suggestions intelligentes basees sur l'etat actuel. Exemples :]    ║
║                                                                       ║
║  1. /classify batch → [N] Quick Wins pretes a valider                ║
║  2. /evaluate BRST-XXX → Hypothese critique non encore evaluee       ║
║  3. Revoir ACT-XXX → Action en attente depuis [date]                 ║
║  4. /brainstorm [sujet] → Nouvelle exploration si besoin              ║
║                                                                       ║
╚═══════════════════════════════════════════════════════════════════════╝
```

### Etape 4 : Intelligence du dashboard

Les suggestions de "PROCHAINES ACTIONS" doivent etre **contextuelles** :

**Si beaucoup de Quick Wins en revue :**
→ Suggerer `/classify batch` pour les valider rapidement

**Si des hypotheses n'ont pas de score FDV/RICE :**
→ Suggerer `/evaluate BRST-XXX` pour les plus critiques

**Si pas de session recente (> 7 jours depuis le dernier log) :**
→ Suggerer `/brainstorm` pour relancer la reflexion

**Si des actions ont le statut "A revoir" depuis longtemps :**
→ Alerter et suggerer de les traiter

**Si une phase a toutes ses hypotheses validees :**
→ Suggerer de passer a l'implementation

**Si des hypotheses sont en revue sans questions ouvertes :**
→ Suggerer de les classifier directement

### Etape 5 : Calcul de la progression par phase

Pour chaque phase, calcule le pourcentage de progression :
- Compte le nombre total d'hypotheses de la phase
- Compte le nombre de validees
- Progression = validees / total * 100

**NOTE** : Le mapping des phases (quels BRST-IDs appartiennent a quelle phase) doit etre personnalise apres la premiere session. Ajouter le mapping ici :

```
Mapping des phases (a personnaliser) :
- Phase 1 : BRST-...
- Phase 2 : BRST-...
- Phase 3 : BRST-...
```

La barre de progression utilise des caracteres bloc :
- `█` pour les segments remplis
- `░` pour les segments vides
- 10 segments par barre (chaque segment = 10%)

## Regles
- Ce skill est en **lecture seule** : ne modifie AUCUN fichier
- Si un fichier est vide ou n'existe pas, affiche "Aucune donnee"
- Presente les donnees de facon **compacte et lisible**
- Le contexte "OU EN EST-ON" doit etre ecrit en **francais clair**, pas en jargon technique
- Toujours terminer par des actions concretes et executables
- Adapter les suggestions selon l'etat reel (ne pas suggerer /brainstorm si plein d'hypotheses non traitees)
