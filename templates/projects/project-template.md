---
# Métadonnées projet
id: "PROJ-{YYYY}-{NNN}"
title: "[NOM DU PROJET]"
status: "planning" # planning, active, paused, done, cancelled
priority: "P1" # P0, P1, P2, P3
phase: "discovery" # discovery, planning, execution, review, maintenance

# Ownership
project_owner: "jerome"
tech_lead_agent: "[AGENT_TYPE]"
stakeholders: []

# Timeline
start_date: "{DATE}"
target_date: "{DATE}"
last_update: "{DATE}"

# Resources
estimated_effort: "{PERSON_DAYS}"
agents_required: []
budget: null

# Success metrics
kpi_1: "[MÉTRIQUE_CLÉ]"
kpi_2: "[MÉTRIQUE_CLÉ]"
---

# 🎯 {NOM DU PROJET}

## Vision

**En une phrase :** Que va accomplir ce projet et pourquoi c'est important.

## 🚀 Objectifs & Résultats

### Objectif principal
Description claire de ce qu'on veut atteindre.

### Résultats mesurables (OKRs)
- **O1 :** Objectif 1
  - KR1.1 : Résultat mesurable 1
  - KR1.2 : Résultat mesurable 2
- **O2 :** Objectif 2  
  - KR2.1 : Résultat mesurable 3

## 🎭 Parties prenantes

| Rôle | Qui | Responsabilité |
|------|-----|----------------|
| Product Owner | Jérôme | Décisions, validation, budget |
| Tech Lead | [Agent IA] | Architecture, code, livraison |
| Subject Expert | [Agent IA] | Expertise domaine, recherche |
| QA | [Agent IA] | Tests, validation qualité |

## 📊 Matrice RACI

Voir `raci/project-raci-template.md` pour le détail des responsabilités.

## 🗓 Planning & Milestones

### Phase 1 : Discovery (Semaine 1-2)
- [ ] Recherche & analyse
- [ ] Architecture technique
- [ ] Validation approche

### Phase 2 : MVP (Semaine 3-6)  
- [ ] Développement core features
- [ ] Tests & validation
- [ ] Documentation

### Phase 3 : Polish (Semaine 7-8)
- [ ] Optimisations
- [ ] Documentation utilisateur
- [ ] Déploiement

## ⚠️ Risques & Mitigation

| Risque | Probabilité | Impact | Mitigation |
|--------|-------------|--------|------------|
| Complexité technique sous-estimée | Moyenne | Fort | Spike technique en phase 1 |
| Agent IA bloqué sur tâche complexe | Forte | Moyen | Checkpoints quotidiens |

## 🧠 Décisions clés

Voir `decisions/` pour le détail des ADRs.

- **ADR-001** : Choix technologique principal
- **ADR-002** : Architecture données

## 📈 Suivi & Métriques

### Métriques de vélocité
- Tasks/jour par agent
- Cycle time moyen
- % tâches terminées sans iteration

### Métriques business
- {MÉTRIQUE_MÉTIER_1}
- {MÉTRIQUE_MÉTIER_2}

## 🔧 Configuration agents

### Workflow automatique
- **Déclencheur** : Push sur main
- **Pipeline** : Test → Build → Deploy  
- **Notifications** : Telegram @jerome

### Règles de priorité
1. P0 : Bloquant projet → Escalade immédiate
2. P1 : Critique → Dans les 4h
3. P2 : Important → Dans la journée
4. P3 : Normal → Dans la semaine

## 📚 Ressources

- **Repo** : 
- **Doc technique** : 
- **Slack/Discord** :
- **Suivi** : 