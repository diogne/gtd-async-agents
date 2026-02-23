---
# Registre des risques
project: "[NOM_PROJET]"
version: "1.0" 
last_update: "{DATE}"
owner: "jerome"
review_frequency: "weekly"
---

# ⚠️ Registre des risques - {NOM_PROJET}

## 📊 Vue d'ensemble

| Niveau | Nombre | Action requise |
|--------|---------|----------------|
| 🔴 Critique | 0 | Traitement immédiat |
| 🟡 Élevé | 2 | Plan de mitigation actif |
| 🟢 Modéré | 3 | Surveillance |
| ⚪ Faible | 1 | Monitoring passif |

## 🎯 Matrice d'évaluation

| Probabilité ↓ / Impact → | Faible | Modéré | Élevé | Critique |
|-------------------------|---------|--------|-------|----------|
| **Très probable (>75%)** | 🟡 Élevé | 🔴 Critique | 🔴 Critique | 🔴 Critique |
| **Probable (50-75%)** | 🟢 Modéré | 🟡 Élevé | 🔴 Critique | 🔴 Critique |
| **Possible (25-50%)** | 🟢 Modéré | 🟢 Modéré | 🟡 Élevé | 🔴 Critique |
| **Improbable (5-25%)** | ⚪ Faible | 🟢 Modéré | 🟢 Modéré | 🟡 Élevé |
| **Très improbable (<5%)** | ⚪ Faible | ⚪ Faible | 🟢 Modéré | 🟢 Modéré |

---

## 📋 Risques identifiés

### RISK-001: Agent IA bloqué sur tâche complexe
**Catégorie:** Technique  
**Probabilité:** Probable (60%)  
**Impact:** Modéré (retard 2-3 jours)  
**Niveau:** 🟡 Élevé

**Description:**  
Un agent IA peut rester bloqué sur une tâche trop complexe sans escalader, causant des retards silencieux.

**Indicateurs d'alerte:**
- Aucun progress report depuis 2h
- Agent pose les mêmes questions en boucle
- Métrique "stuck_time" > 30min

**Plan de mitigation:**
- ✅ **Préventif:** Checkpoints automatiques toutes les 30min
- ✅ **Détectif:** Monitoring "heartbeat" des agents
- 🔄 **Correctif:** Escalade auto après 30min de blocage
- 🔄 **Contingence:** Human takeover si critique

**Responsable:** CoordinatorAgent  
**Review:** Hebdomadaire  
**Status:** Plan en cours d'implémentation

---

### RISK-002: Dérive des priorités agents
**Catégorie:** Organisationnel  
**Probabilité:** Possible (40%)  
**Impact:** Élevé (wrong focus, retard projet)  
**Niveau:** 🟡 Élevé  

**Description:**  
Les agents IA peuvent se concentrer sur les mauvaises tâches si les priorités ne sont pas claires ou changent fréquemment.

**Indicateurs d'alerte:**
- Tâches P0 pas démarrées après 1h
- Trop de tâches P2/P3 en cours simultanément
- Jerome reporte souvent les priorités

**Plan de mitigation:**
- ✅ **Préventif:** Matrice de priorité claire dans chaque task
- 🔄 **Détectif:** Dashboard temps réel des focuses agents  
- 🔄 **Correctif:** Réalignement quotidien automatique
- ✅ **Contingence:** Jerome peut forcer la priorité

**Responsable:** Jerome + CoordinatorAgent  
**Review:** Quotidienne  
**Status:** Monitoring actif

---

### RISK-003: Qualité output agent insuffisante  
**Catégorie:** Qualité  
**Probabilité:** Probable (65%)  
**Impact:** Modéré (rework nécessaire)  
**Niveau:** 🟡 Élevé

**Description:**  
La qualité des livrables d'un agent peut être insuffisante, nécessitant du rework et ralentissant le projet.

**Indicateurs d'alerte:**
- Taux de rejection Jerome > 30%
- Temps de rework > temps initial
- Critères d'acceptation pas respectés

**Plan de mitigation:**
- ✅ **Préventif:** Critères d'acceptation détaillés dans tasks
- ✅ **Détectif:** Review automatique par QAAgent avant Jerome
- 🔄 **Correctif:** Formation continue des agents sur standards
- 🔄 **Contingence:** Agent expert en backup

**Responsable:** QAAgent  
**Review:** Après chaque livrable  
**Status:** QA process en place

---

### RISK-004: Dépendances externes bloquantes
**Catégorie:** Externe  
**Probabilité:** Possible (30%)  
**Impact:** Critique (projet en pause)  
**Niveau:** 🟡 Élevé

**Description:**  
APIs externes, services tiers, ou ressources humaines externes peuvent bloquer les agents.

**Indicateurs d'alerte:**
- API down > 1h
- Attente response externe > 24h  
- Service tiers deprecated

**Plan de mitigation:**
- 🔄 **Préventif:** Monitoring santé des dépendances
- ✅ **Détectif:** Alertes automatiques sur failures
- 🔄 **Correctif:** Fallback/alternatives identifiées
- 🔄 **Contingence:** Buffer tasks sans dépendances

**Responsable:** DevAgent + Jerome  
**Review:** Quotidienne si active  
**Status:** Monitoring baseline à implémenter

---

### RISK-005: Surcharge cognitive Jerome
**Catégorie:** Humain  
**Probabilité:** Improbable (20%)  
**Impact:** Élevé (bottleneck décisionnel)  
**Niveau:** 🟢 Modéré

**Description:**  
Trop de décisions/validations requises simultanément peuvent créer un goulot d'étranglement.

**Indicateurs d'alerte:**
- Queue validation Jerome > 5 items
- Temps response Jerome > 4h sur P1
- Jerome reports feeling overwhelmed

**Plan de mitigation:**
- ✅ **Préventif:** Batch des reviews quotidiennes
- 🔄 **Détectif:** Dashboard charge validation Jerome
- ✅ **Correctif:** Délégation validations routine aux agents
- 🔄 **Contingence:** Simplification temporaire du process

**Responsable:** Jerome + CoordinatorAgent  
**Review:** Hebdomadaire  
**Status:** Monitoring baseline actif

---

## 📈 Historique des risques

| Date | Risque | Action | Résultat |
|------|--------|---------|----------|
| 2024-01-15 | RISK-001 | Implémentation checkpoints | Stuck_time réduit de 50% |
| 2024-01-20 | RISK-003 | QA process activé | Rejection rate: 45% → 25% |

---

## 🔄 Actions en cours

| Action | Responsable | Due date | Status |
|--------|-------------|----------|---------|
| Monitoring dépendances externes | DevAgent | 2024-02-01 | 🟡 En cours |
| Dashboard charge Jerome | CoordinatorAgent | 2024-01-25 | 🔴 En retard |
| Formation agents sur standards | QAAgent | 2024-02-15 | ⚪ Planifié |

---

## 📝 Notes de review

### 2024-01-22 - Review hebdomadaire
- RISK-002 upgraddé de Modéré à Élevé suite incident priorités
- RISK-004 ajouté suite analyse dépendances projet
- Actions correctives prises sur monitoring

### Prochaine review: 2024-01-29