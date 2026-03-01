---
name: compare
description: Comparaison approfondie de 2+ projets GitHub avec matrice 12 dimensions, analyse des forces complementaires et plan de fusion.
argument-hint: [url1] [url2] [...urls]
allowed-tools: Read, Edit, Write, Grep, Glob, WebSearch, WebFetch, Task
---

# Comparaison Approfondie Multi-Projets

Tu dois produire une comparaison detaillee et actionnable entre plusieurs projets GitHub.

## Instructions

### Etape 1 : Collecte parallele

Parse `$ARGUMENTS` pour extraire toutes les URLs GitHub.
Pour chaque URL, lance un sous-agent `researcher` en **background** via Task avec ce prompt :
> "Analyse le projet GitHub [URL]. Extrais : nom, description, stack technique, architecture, stars/forks/contributeurs, date dernier commit, license, forces, faiblesses, fonctionnalites cles, dependances principales, couverture tests, qualite doc, securite connue. Retourne un rapport structure en markdown."

Pendant que les agents travaillent, lis les fichiers `brainstorming/*.md` pour connaitre le contexte existant.

### Etape 2 : Matrice de comparaison quantitative

Remplis cette matrice avec des scores 1-10 justifies :

```
DIMENSION                POIDS   [Projet A]  [Projet B]  [Projet C]
──────────────────────────────────────────────────────────────────────
1. Sante communautaire    15%      /10          /10          /10
   (contributeurs, PR merge time, issue close rate, bus factor)

2. Velocite maintenance   15%      /10          /10          /10
   (frequence releases, commits recents, roadmap, issues stales)

3. Documentation          12%      /10          /10          /10
   (getting started, API ref, exemples, guides migration)

4. Architecture           12%      /10          /10          /10
   (modularite, extensibilite, plugins, separation concerns)

5. Securite               10%      /10          /10          /10
   (CVEs, politique securite, deps pinnees, SAST en CI)

6. Performance            10%      /10          /10          /10
   (benchmarks, latence, memoire, scalabilite)

7. Licence                 8%      /10          /10          /10
   (permissivite, compatibilite avec notre stack)

8. Adoption & confiance    8%      /10          /10          /10
   (trend stars, dependants downstream, adoption entreprise)

9. Tests & qualite         7%      /10          /10          /10
   (CI/CD, couverture, tests integration, mutation testing)

10. Experience dev         6%      /10          /10          /10
    (setup time, ergonomie API, erreurs claires, tooling)

11. Sante dependances      4%      /10          /10          /10
    (deps transitives, % outdated, vulns connues)

12. Pret entreprise        3%      /10          /10          /10
    (gouvernance, support commercial, certifications)
──────────────────────────────────────────────────────────────────────
SCORE PONDERE           100%      ?.??         ?.??         ?.??
```

Formule : Score = SUM(Score_i x Poids_i)

### Etape 3 : Carte des forces complementaires

Identifie ou chaque projet excelle et ou il est faible. Presente un mapping :

```
BESOIN                    MEILLEUR CANDIDAT    POURQUOI
─────────────────────────────────────────────────────────
Auth & securite           Projet B             Score securite 9/10, OAuth2 natif
API modulaire             Projet A             Architecture plugin, clean separation
Performance runtime       Projet C             Benchmarks 2x plus rapide
Documentation             Projet B             Guides complets, exemples reels
...
```

### Etape 4 : Analyse de compatibilite pour fusion

```
ASPECT               COMPATIBLE?   DETAILS
──────────────────────────────────────────────────
Licences              Oui/Non      [details]
Stack technique       Oui/Non      [overlaps et conflits]
Architecture          Oui/Non      [patterns compatibles?]
Dependances           Oui/Non      [conflits de versions?]
Philosophie/design    Oui/Non      [approches similaires?]
```

### Etape 5 : Plan de fusion recommande

Si les projets sont complementaires, propose un plan de fusion concret :

1. **Fondation** : Quel projet utiliser comme base et pourquoi
2. **Modules a integrer** : Quels composants prendre de chaque projet
3. **Adaptations necessaires** : Interfaces, wrappers, refactoring requis
4. **Risques d'integration** : Conflits anticipes et mitigations
5. **Effort estime** : Timeline approximative par phase

### Etape 6 : Verdict et recommandation

Presente une recommandation claire :

```
SI score_max > 8.0 :
  → Adopter [projet] tel quel, contribuer upstream

SI aucun score > 7.0 :
  → Fusion recommandee (detail du plan ci-dessus)

SI top 2 projets sont a < 0.5 l'un de l'autre :
  → Approfondir avec /evaluate sur les criteres differenciants
```

Sauvegarde automatiquement la matrice dans `brainstorming/comparison_matrix.md`.

## Regles
- Minimum 2 URLs requises, sinon redirige vers `/brainstorm`
- Justifie chaque score avec un fait concret (pas de notes au feeling)
- Cite tes sources (URLs des repos, docs, benchmarks)
- Sois honnete : si une donnee manque, note "N/D" et non un score invente
