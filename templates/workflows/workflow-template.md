---
# Workflow Configuration
name: "[NOM_WORKFLOW]"
version: "1.0"
project: "[PROJET]"
trigger: "manual" # manual, scheduled, event-based
frequency: null # daily, weekly, on-demand
owner: "jerome"
last_update: "{DATE}"

# Agents impliqués
primary_agent: "[AGENT_RESPONSABLE]"
supporting_agents: []
human_checkpoints: []

# Métriques
success_criteria: []
sla_target: null
---

# 🔄 Workflow: {NOM_WORKFLOW}

## 📝 Description

Description claire de ce que fait ce workflow, dans quel contexte, et pourquoi c'est important.

## 🎯 Objectifs

- **Objectif principal :** Résultat attendu mesurable
- **Objectifs secondaires :** Bénéfices additionnels
- **Critères de succès :** Comment savoir que ça marche

## ⚡ Déclencheurs

### Déclencheur principal
Qu'est-ce qui initie ce workflow et dans quelles conditions.

### Déclencheurs alternatifs
- Condition 1 : Alternative scenario
- Condition 2 : Exception ou urgence
- Manuel : Quand Jerome peut forcer

## 📋 Étapes du processus

### Étape 1: {NOM_ETAPE}
**Responsable :** [Agent/Humain]  
**Durée estimée :** [Temps]  
**Input :** Ce qui est nécessaire pour commencer  
**Output :** Ce qui est produit

**Actions détaillées :**
1. Action spécifique 1
2. Action spécifique 2
3. Validation/checkpoint si nécessaire

**Critères de passage :** Comment savoir qu'on peut passer à l'étape suivante.

---

### Étape 2: {NOM_ETAPE}
**Responsable :** [Agent/Humain]  
**Durée estimée :** [Temps]  
**Input :** Output de l'étape précédente  
**Output :** Ce qui est produit

**Actions détaillées :**
1. Action spécifique 1
2. Action spécifique 2
3. Validation/checkpoint si nécessaire

**Critères de passage :** Comment savoir qu'on peut passer à l'étape suivante.

---

### Étape 3: {NOM_ETAPE}
**Responsable :** [Agent/Humain]  
**Durée estimée :** [Temps]  
**Input :** Output de l'étape précédente  
**Output :** Livrable final

**Actions détaillées :**
1. Action spécifique 1
2. Action spécifique 2
3. Validation finale obligatoire

**Critères de completion :** Workflow terminé avec succès.

## 🔀 Points de décision

### Decision Point 1: {CONTEXTE}
**Moment :** Après étape X  
**Question :** Quelle décision doit être prise ?  
**Options :**
- Option A → Continue vers étape Y
- Option B → Branch vers étape Z  
- Option C → Escalade vers humain

**Critères de décision :** Comment choisir entre les options.

## 🚨 Gestion des exceptions

### Exception 1: {PROBLEME_COURANT}
**Symptômes :** Comment détecter le problème  
**Impact :** Conséquences si non traité  
**Résolution :**
1. Action corrective immédiate
2. Investigation root cause
3. Prévention récurrence

**Escalade :** Vers qui et dans quels délais.

### Exception 2: Blocage agent
**Symptômes :** Agent stuck > 30min  
**Résolution :**
1. Auto-diagnostic des blocages courants
2. Consultation agent expert si disponible
3. Escalade humain avec contexte complet

## 📊 Monitoring & Métriques

### KPIs opérationnels
- **Durée totale :** Target vs actual
- **Taux de succès :** % workflows completed sans intervention
- **Points de friction :** Où ça coince le plus souvent

### KPIs qualité
- **Satisfaction output :** Jerome feedback score  
- **Rework rate :** % outputs nécessitant corrections
- **Compliance :** % respect des standards/critères

### Alertes automatiques
- **Dépassement SLA :** Workflow > X heures
- **Échec étape critique :** Blocage sur étape indispensable
- **Pattern anormal :** Trop d'exceptions sur période donnée

## 🔧 Configuration technique

### Outils requis
- Outil 1 : Configuration et accès nécessaires
- Outil 2 : Configuration et accès nécessaires
- API/Services : Endpoints et authentification

### Variables d'environnement
```yaml
WORKFLOW_TIMEOUT: "24h"
RETRY_ATTEMPTS: 3
NOTIFICATION_CHANNELS: ["slack", "email"]
HUMAN_ESCALATION_DELAY: "2h"
```

### Intégrations
- **Task tracking :** Où créer/update les tasks
- **Communication :** Comment notifier les parties prenantes
- **Documentation :** Où stocker les outputs et logs

## 📚 Documentation & Formation

### Runbooks associés
- Runbook 1 : Troubleshooting common issues
- Runbook 2 : Manuel configuration agents
- Runbook 3 : Escalation procedures

### Formation agents
- **Pré-requis :** Compétences nécessaires pour ce workflow
- **Matériaux :** Documents, videos, exemples
- **Certification :** Comment valider la maîtrise

## 🔄 Amélioration continue

### Métriques d'optimisation
- **Vélocité :** Réduire durée totale de X%
- **Autonomie :** Réduire interventions humaines de Y%  
- **Qualité :** Augmenter first-time-right de Z%

### Review schedule
- **Quotidien :** Monitoring des métriques automatique
- **Hebdomadaire :** Review performance + ajustements mineurs
- **Mensuel :** Analyse tendances + optimisations workflow
- **Trimestriel :** Re-design si nécessaire

### Feedback loops
- **Agents :** Comment ils peuvent reporter problèmes/améliorations
- **Humains :** Points de feedback structurés
- **Système :** Logs et métriques pour analyse automatique

---

## 📝 Historique des versions

### v1.0 - {DATE}
- Workflow initial basé sur analyse des besoins
- Configuration baseline des agents
- Métriques et monitoring de base

### v1.1 - {DATE}  
- Optimisation suite premier mois de données
- Ajout gestion exception X après incidents
- Amélioration SLA étape critique Y

---

*Ce workflow évolue selon les résultats et feedback. Propositions d'amélioration bienvenues !*