---
name: summarize
description: Resume la discussion de brainstorming en cours, extrait les hypotheses, les classe par theme et les enregistre dans in_review.md avec un log de session.
argument-hint: [titre-optionnel-de-la-session]
allowed-tools: Read, Edit, Write, Grep, Glob
---

# Resume de Session de Brainstorming

Tu dois analyser toute la conversation et en extraire un resume structure, documentant chaque idee dans les fichiers de brainstorming.

## Instructions

### Etape 1 : Analyse de la conversation

Relis toute la conversation depuis le debut (ou depuis le dernier `/summarize`).
Identifie :
- Toutes les idees et hypotheses (explicites et implicites)
- Les decisions prises
- Les questions restees ouvertes
- Les projets GitHub mentionnes et analyses
- Les comparaisons faites
- Les consensus et desaccords

### Etape 2 : Verifier les doublons

Lis les 3 fichiers :
- `brainstorming/validated.md`
- `brainstorming/in_review.md`
- `brainstorming/rejected.md`

Determine le prochain ID disponible (BRST-XXX).
Si une idee existante a ete enrichie pendant la session, mets a jour l'entree au lieu d'en creer une nouvelle.

### Etape 3 : Generer les entrees

Pour chaque **nouvelle** hypothese, cree une entree au format :

```markdown
### [BRST-XXX] - Titre court et descriptif
- **Date** : [date du jour]
- **Session** : $ARGUMENTS
- **Axe** : [Architecture | Fonctionnalites | Performance | Securite | Integration | Fusion]
- **Source(s)** : [projet(s) GitHub concerne(s) ou sujet]
- **Description** : [resume clair et complet, 2-4 phrases]
- **Arguments pour** :
  - [point positif 1]
  - [point positif 2]
- **Arguments contre** :
  - [risque ou point negatif 1]
  - [risque ou point negatif 2]
- **Impact estime** : Haut / Moyen / Bas
- **Effort estime** : Haut / Moyen / Bas
- **Quadrant** : Quick Win / Investissement strategique / Bonus / A eviter
- **Questions ouvertes** :
  - [question 1]
- **Recherche necessaire** : [ce qu'il faut investiguer]
- **Statut** : En attente
```

### Etape 4 : Ajouter au fichier in_review.md

Insere toutes les nouvelles hypotheses dans `brainstorming/in_review.md`, groupees par axe.

### Etape 5 : Logger la session

Ajoute une entree dans `brainstorming/session_log.md` (le creer s'il n'existe pas) :

```markdown
## Session [date] - $ARGUMENTS
- **Hypotheses generees** : [N] nouvelles, [N] mises a jour
- **Projets analyses** : [liste des URLs/noms]
- **Themes principaux** : [liste des axes couverts]
- **Decisions cles** : [resume en bullets]
- **Questions ouvertes** : [top 3 questions]
- **Prochaines etapes** : [actions suggerees]
```

### Etape 6 : Afficher le resume

Presente a l'utilisateur :

```
RESUME DE SESSION
═══════════════════════════════════════════
Nouvelles hypotheses  : [N]
Hypotheses mises a jour : [N]
Total en revue        : [N]

HYPOTHESES CAPTUREES :
  [ID] [Titre]                    [Axe]        [Impact] [Effort]
  ──────────────────────────────────────────────────────────────
  BRST-001  Auth OAuth2 unifiee   Securite     Haut     Moyen
  BRST-002  Plugin architecture   Architecture Haut     Haut
  ...

TOP QUESTIONS OUVERTES :
  1. ...
  2. ...
  3. ...

COMMANDES SUGGEREES :
  /evaluate BRST-001   → Evaluer en profondeur
  /classify BRST-002 validated [raison]  → Valider
  /status              → Voir le dashboard complet
═══════════════════════════════════════════
```

## Regles
- Ne duplique jamais une hypothese
- Si une idee existante est enrichie, METS A JOUR l'entree (ne cree pas de doublon)
- Chaque hypothese doit avoir au moins 1 argument pour et 1 contre
- Le quadrant Impact/Effort est obligatoire pour faciliter la priorisation
- Le log de session est append-only (ne jamais supprimer d'anciennes entrees)
