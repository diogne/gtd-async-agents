---
# Métadonnées de tâche
id: "TASK-{YYYY-MM-DD}-{NNN}"
title: "[TITRE DE LA TÂCHE]"
project: "[NOM_PROJET]"
status: "backlog" # backlog, active, blocked, review, done
priority: "P2" # P0(urgent), P1(important), P2(normal), P3(later)
effort: "M" # S(mall), M(edium), L(arge), XL
type: "feature" # feature, bug, research, ops, doc

# Attribution
assigned_agent: "[TYPE_AGENT]" # dev, content, research, analyst
human_supervisor: "jerome"
dependencies: []
blocks: []

# Timing
created: "{DATE}"
due_date: null
estimated_hours: null
actual_hours: null

# Contexte
context: "[CONTEXTE_NECESSAIRE]" # next, waiting, someday
energy: "high" # high, medium, low
location: "anywhere" # office, home, online, anywhere
---

# {TITRE DE LA TÂCHE}

## 🎯 Objectif

Décrire clairement ce qui doit être accompli et pourquoi.

## 📋 Critères d'acceptation

- [ ] Critère 1 : Description précise et mesurable
- [ ] Critère 2 : Comment on sait que c'est fini
- [ ] Critère 3 : Qualité attendue

## 🤖 Instructions pour l'agent

### Rôle
Quel type d'agent doit prendre cette tâche et avec quelles compétences.

### Approche recommandée
1. Étape 1 : Commencer par quoi
2. Étape 2 : Ensuite faire quoi  
3. Étape 3 : Finaliser comment

### Ressources disponibles
- Lien 1 : Documentation
- Lien 2 : Exemples
- Accès : Quels outils/APIs nécessaires

### Points d'attention
⚠️ Pièges à éviter ou contraintes importantes

## 🔄 Checkpoints humains

- **Après analyse** : Valider l'approche avant de coder/produire
- **Avant livraison** : Review finale obligatoire
- **Si bloqué** : Escalader vers humain après 30min

## 📝 Notes et contexte

Informations complémentaires, historique, décisions prises...

## 🔗 Liens

- Issue GitHub : 
- Documentation : 
- Dépendances :