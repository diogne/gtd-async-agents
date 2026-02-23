---
# Métadonnées RACI
project: "[NOM_PROJET]"
version: "1.0"
last_update: "{DATE}"
owner: "jerome"
---

# 🎭 Matrice RACI - {NOM_PROJET}

## Légende adaptée IA

| Code | Rôle | Description |
|------|------|-------------|
| **R** | **Responsible** | Agent IA qui exécute la tâche |
| **A** | **Accountable** | Humain qui valide et assume la responsabilité |
| **C** | **Consulted** | Agent/humain consulté avant décision |
| **I** | **Informed** | Agent/humain informé du résultat |
| **S** | **Supervisor** | Agent coordinateur qui orchestre |
| **T** | **Trigger** | Qui/quoi déclenche la tâche |

## Acteurs

### 👨‍💼 Humains
- **Jerome** : Product Owner, décideur final
- **External** : Consultants, clients, partenaires

### 🤖 Agents IA  
- **DevAgent** : Développement, code, architecture
- **ContentAgent** : Rédaction, documentation, marketing
- **ResearchAgent** : Analyse, veille, recherche
- **QAAgent** : Tests, validation, qualité
- **CoordinatorAgent** : Orchestration, suivi, reporting

## Matrice des responsabilités

| Activité | Jerome | DevAgent | ContentAgent | ResearchAgent | QAAgent | CoordinatorAgent |
|----------|---------|----------|--------------|---------------|---------|------------------|
| **Définition produit** | A | C | I | C | I | S |
| **Architecture technique** | A | R | I | C | I | S |
| **Développement features** | A | R | I | I | C | S |
| **Tests & validation** | A | I | I | I | R | S |
| **Documentation technique** | A | C | R | I | I | S |
| **Documentation user** | A | I | R | C | C | S |
| **Recherche & analyse** | A | I | C | R | I | S |
| **Planning & roadmap** | A | C | C | C | I | R |
| **Monitoring & alertes** | I | I | I | I | I | R |
| **Décisions go/no-go** | A | C | C | C | C | T |

## Workflows spécifiques

### 🔄 Développement feature

```
1. Jerome (T) → Crée task
2. CoordinatorAgent (S) → Assigne à DevAgent
3. DevAgent (R) → Développe + consulte ResearchAgent (C) si besoin
4. QAAgent (R) → Teste et valide
5. Jerome (A) → Review finale et approval
6. Tous agents (I) → Informés de la mise en prod
```

### 🔄 Contenu & communication

```  
1. Jerome (T) → Brief contenu
2. CoordinatorAgent (S) → Assigne à ContentAgent
3. ContentAgent (R) → Produit + consulte ResearchAgent (C) pour data
4. Jerome (A) → Review et validation
5. Autres agents (I) → Informés de la publication
```

### 🔄 Décision technique majeure

```
1. DevAgent (T) → Identifie besoin de décision
2. ResearchAgent (R) → Recherche options + pros/cons
3. DevAgent (C) → Input technique 
4. Jerome (A) → Décision finale
5. CoordinatorAgent (S) → Communique à tous (I)
```

## ⚠️ Règles d'escalade

### Blocages techniques
- **Niveau 1** : Agent essaie 30min seul
- **Niveau 2** : Consulte autre agent spécialisé (C)
- **Niveau 3** : Escalade vers Jerome (A) avec contexte complet

### Décisions hors scope
- **Budget** : Toujours Jerome (A)
- **Stratégie** : Toujours Jerome (A)  
- **Technique routine** : DevAgent (R) puis inform Jerome (I)
- **Contenu sensible** : ContentAgent (R) avec validation Jerome (A)

## 🎯 Points de synchronisation

### Daily (automatique)
- **CoordinatorAgent** → Status report à Jerome
- **Tous agents** → Update progress dans outils partagés

### Weekly (manuel)
- **Jerome** → Review priorities avec CoordinatorAgent
- **Jerome** → Validation roadmap et ajustements

### Monthly (stratégique)  
- **Jerome** → Bilan performance agents
- **Jerome** → Évolution du RACI si besoin

---

💡 **Cette matrice évolue** : Ajustez selon l'apprentissage et la maturité des agents.