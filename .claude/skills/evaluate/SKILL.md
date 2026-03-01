---
name: evaluate
description: Evaluation approfondie d'une hypothese avec scoring RICE, analyse FDV et matrice impact/effort pour recommander sa classification.
argument-hint: [BRST-ID] ou [description libre de l'hypothese]
allowed-tools: Read, Edit, Write, Grep, Glob, WebSearch, WebFetch, Task
---

# Evaluation Approfondie d'Hypothese

Tu dois evaluer une hypothese de brainstorming en profondeur avec des frameworks de decision rigoureux.

## Instructions

### Etape 1 : Identifier l'hypothese

- Si `$ARGUMENTS` contient un ID (BRST-XXX) : lis les fichiers `brainstorming/*.md` et retrouve l'hypothese
- Si `$ARGUMENTS` contient du texte libre : utilise-le comme hypothese a evaluer
- Si aucun argument : liste les hypotheses en `in_review.md` et demande laquelle evaluer

### Etape 2 : Recherche contextuelle

Lance un sous-agent `researcher` pour :
- Chercher des projets similaires qui ont implemente cette idee
- Trouver des benchmarks, retours d'experience, articles techniques
- Identifier les best practices du domaine

### Etape 3 : Analyse FDV (Faisabilite / Desirabilite / Viabilite)

```
┌─────────────────────────────────────────────────────────────┐
│ FAISABILITE (score /10)                                     │
│ - Complexite technique : Faible / Moyenne / Haute           │
│ - Competences requises : [liste]                            │
│ - Dependances et prerequis : [liste]                        │
│ - Stack compatible avec l'existant : Oui / Non / Partiel   │
│ - Prototype realisable en combien de temps : [estimation]   │
├─────────────────────────────────────────────────────────────┤
│ DESIRABILITE (score /10)                                    │
│ - Resout un vrai probleme utilisateur : Oui / Non          │
│ - Quel probleme exactement : [description]                  │
│ - Demande pull vs push : [les users le demandent-ils ?]    │
│ - Valeur differenciante : [en quoi c'est mieux]            │
│ - Qui en beneficie : [personas]                             │
├─────────────────────────────────────────────────────────────┤
│ VIABILITE (score /10)                                       │
│ - ROI estime : [justification]                              │
│ - Cout d'opportunite : [ce qu'on ne fait pas a la place]   │
│ - Ajoute ou reduit la dette technique : [detail]            │
│ - Maintenable a long terme : Oui / Non / Incertain         │
│ - Risque strategique : Faible / Moyen / Haut               │
└─────────────────────────────────────────────────────────────┘
FDV Total : ??/30
```

### Etape 4 : Scoring RICE

```
RICE Score = (Reach x Impact x Confidence) / Effort

Reach      = Nombre d'utilisateurs/devs impactes par periode
             (estimer sur base du contexte projet)

Impact     = Effet par utilisateur
             3.0 = massif | 2.0 = haut | 1.0 = moyen
             0.5 = faible | 0.25 = minimal

Confidence = Certitude des estimations
             100% = donnees solides | 80% = quelques donnees
             50% = intuition | 20% = pari

Effort     = Personne-semaines pour concevoir, coder, tester, livrer

RICE = (??? x ?.? x ??%) / ??? = ???
```

### Etape 5 : Matrice Impact/Effort

Place l'hypothese dans le quadrant :

```
              IMPACT HAUT
                   │
  INVESTISSEMENT   │   QUICK WIN
  STRATEGIQUE      │   (Faire en premier)
                   │
EFFORT HAUT ───────┼─────── EFFORT BAS
                   │
  GOUFFRE          │   BONUS
  (Eviter)         │   (Si temps dispo)
                   │
              IMPACT BAS
```

Quadrant determine : [QUICK WIN / INVESTISSEMENT / BONUS / GOUFFRE]

### Etape 6 : Analyse de risques

| Risque | Probabilite | Impact | Mitigation |
|--------|-------------|--------|------------|
| ...    | H/M/B       | H/M/B  | ...        |

### Etape 7 : Verdict et recommandation

```
╔═══════════════════════════════════════════╗
║ RECOMMANDATION : [validated/in_review/rejected]
║
║ Score FDV    : ??/30
║ Score RICE   : ???
║ Quadrant     : [QUICK WIN/etc.]
║ Priorite     : [1-10]
║ Confiance    : [Haute/Moyenne/Basse]
║
║ JUSTIFICATION :
║ [2-3 phrases expliquant la recommandation]
║
║ PROCHAINES ETAPES (si validated) :
║ 1. ...
║ 2. ...
║ 3. ...
╚═══════════════════════════════════════════╝
```

Demande a l'utilisateur s'il veut appliquer la classification recommandee via `/classify`.

## Regles
- Sois objectif : n'hesite pas a recommander le rejet
- Chaque score doit etre justifie par un fait ou un raisonnement explicite
- Si des donnees manquent, note-le et ajuste le score de Confidence
- Utilise la recherche web pour appuyer tes analyses avec des donnees reelles
