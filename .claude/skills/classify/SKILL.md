---
name: classify
description: Classe une ou plusieurs hypotheses comme validees, en cours ou rejetees, avec documentation complete du raisonnement.
argument-hint: [BRST-ID|batch|all|all-except] [validated|in_review|rejected] [raison] -- modes: simple, batch, all, all-except
allowed-tools: Read, Edit, Write, Grep, Glob
---

# Classification d'Hypotheses

Tu dois deplacer une (ou plusieurs) hypotheses entre les fichiers de brainstorming avec une documentation complete.

## Mode simple : une hypothese

### Parse les arguments
- `$0` = ID de l'hypothese (ex: BRST-001) ou `batch`
- `$1` = Classification cible : `validated`, `in_review`, `rejected`
- `$2+` = Raison du changement

### Recherche et deplacement

1. Cherche l'hypothese dans les 3 fichiers (`validated.md`, `in_review.md`, `rejected.md`)

2. Si trouvee, copie le bloc complet et adapte le format selon la destination :

**Si → validated** :
```markdown
### [ID] - Titre
[... contenu original preserve ...]
- **Date de validation** : [date du jour]
- **Pourquoi validee** : [raison fournie par l'utilisateur]
- **Impact attendu** : [deduit de l'analyse ou demande]
- **Priorite** : [Haute / Moyenne / Basse - deduite du quadrant]
- **Prochaines etapes** :
  1. [action concrete 1]
  2. [action concrete 2]
  3. [action concrete 3]
```

**Si → rejected** :
```markdown
### [ID] - Titre
[... contenu original preserve ...]
- **Date de rejet** : [date du jour]
- **Pourquoi rejetee** : [raison fournie par l'utilisateur]
- **Alternatives considerees** : [si mentionnees dans la discussion]
- **Lecons tirees** : [ce qu'on retient de cette exploration]
- **Revisitable** : [Oui si les conditions pourraient changer / Non si definitivement ecartee]
```

**Si → in_review** :
```markdown
### [ID] - Titre
[... contenu original preserve ...]
- **Date de reclassification** : [date du jour]
- **Raison du retour en revue** : [raison fournie]
```

3. Supprime l'entree du fichier source
4. Ajoute l'entree adaptee dans le fichier destination

## Mode batch : plusieurs hypotheses

Si `$0` = `batch`, entre en mode interactif :

1. Lis `brainstorming/in_review.md` et liste toutes les hypotheses
2. Pour chaque hypothese, affiche un resume compact :
   ```
   BRST-001 | Auth OAuth2       | Impact: Haut  | Effort: Moyen | Quick Win
   BRST-002 | Plugin system     | Impact: Haut  | Effort: Haut  | Strategique
   ```
3. Demande a l'utilisateur de classifier chacune :
   - `v` = validated
   - `r` = rejected
   - `-` = laisser en revue
4. Pour chaque classification, demande une breve raison
5. Applique tous les changements d'un coup

## Mode all : classifier toutes les hypotheses d'un coup

Si `$0` = `all` :

### Parse les arguments
- `$1` = Classification cible : `validated` ou `rejected`
- `$2+` = Raison commune appliquee a toutes les hypotheses

### Fonctionnement

1. Lis `brainstorming/in_review.md` et compte toutes les hypotheses
2. Affiche un recap avant confirmation :
   ```
   MODE ALL — Classification groupee
   ═══════════════════════════════════════
   Action : Toutes → [validated/rejected]
   Raison : "[raison fournie]"
   Hypotheses concernees : [N] hypotheses

     BRST-001 | Titre hypothese 1
     BRST-002 | Titre hypothese 2
     ... (liste complete)

   Confirmer ? (oui / non)
   ═══════════════════════════════════════
   ```
3. Attends la confirmation explicite de l'utilisateur via AskUserQuestion
4. Si confirme : applique la classification a TOUTES les hypotheses avec la raison commune
5. Si refuse : annule et suggere le mode `all-except` ou `batch`

## Mode all-except : classifier toutes SAUF certaines

Si `$0` = `all-except` :

### Parse les arguments
- `$1` = Liste d'IDs a EXCLURE, separes par des virgules (ex: `BRST-003,BRST-015,BRST-011`)
- `$2` = Classification cible : `validated` ou `rejected`
- `$3+` = Raison commune appliquee aux hypotheses classifiees

### Fonctionnement

1. Lis `brainstorming/in_review.md` et identifie toutes les hypotheses
2. Separe en deux listes :
   - **Exclues** : les IDs fournis en `$1` → restent en `in_review`
   - **Classifiees** : toutes les autres → deplacees vers `$2`
3. Affiche un recap avant confirmation :
   ```
   MODE ALL-EXCEPT — Classification avec exclusions
   ═══════════════════════════════════════
   Action : Toutes → [validated/rejected] SAUF [N] exclues
   Raison : "[raison fournie]"

   Seront classifiees ([M] hypotheses) :
     ✓ BRST-001 | Titre hypothese 1
     ✓ BRST-002 | Titre hypothese 2
     ...

   Resteront en revue ([N] hypotheses) :
     ✗ BRST-003 | Titre hypothese exclue
     ...

   Confirmer ? (oui / non)
   ═══════════════════════════════════════
   ```
4. Attends la confirmation explicite de l'utilisateur via AskUserQuestion
5. Si confirme : applique la classification aux hypotheses non-exclues
6. Si refuse : annule et propose d'ajuster la liste d'exclusions
7. Si un ID exclu n'existe pas dans `in_review.md`, signale l'erreur et liste les IDs valides

## Confirmation

Affiche un resume des operations :

```
CLASSIFICATION EFFECTUEE
═══════════════════════════════════════
Deplacee(s) :
  BRST-001 : in_review → validated   "Confirmee par benchmark"
  BRST-003 : in_review → rejected    "Hors scope v1"

Inchangee(s) :
  BRST-002 : reste en in_review

Statistiques :
  Validees : [N] (+X)
  En revue : [N] (-X)
  Rejetees : [N] (+X)
═══════════════════════════════════════
```

## Regles
- Ne supprime JAMAIS une hypothese sans la deplacer
- Preserve TOUT le contenu original
- Si aucun argument fourni, demande les infos manquantes
- Si l'ID n'existe pas, liste les IDs disponibles
- Le mode batch ne fait rien tant que l'utilisateur n'a pas confirme
