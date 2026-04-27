# MLP from scratch in NumPy

## 🎯 Objectif

Devenir chercheur de premier plan en IA, en partant des fondations.
Construire un **Multi-Layer Perceptron (MLP) en NumPy pur** (zéro PyTorch / scikit-learn) pour classifier mes propres emails (export Gmail `.mbox`).

- **Sujet d'étude** : Algèbre linéaire pour l'IA
- **Rythme** : 10h / semaine
- **Mentorat** : skill `learning-skill-with-mentor` (Socratic, hostile code review, pas de solution complète)

---

## 🗺️ Roadmap — Algèbre linéaire via MLP from scratch (12 milestones)

| # | Milestone | Concepts AL | Livrable code |
|---|-----------|-------------|---------------|
| **1** | **Vecteurs & espaces** | Vecteur, norme, produit scalaire, base, dim | `vector.py` : classe Vector from scratch (sans NumPy) |
| **2** | **Matrices comme transformations** | Mult matricielle, transposée, identité, inverse | `matrix.py` : multiplication, déterminant 2×2, 3×3 |
| **3** | **Représenter ton dataset** | Vecteurs-features, matrice de design X | Charger dataset → matrice NumPy `(n, d)` |
| **4** | **Système linéaire & régression** | Ax=b, moindres carrés, pseudo-inverse | Régression linéaire from scratch |
| **5** | **Dérivées & gradient** | Gradient, Jacobien, règle de chaîne matricielle | Gradient descent (sans autograd) |
| **6** | **Forward pass d'un MLP** | Multiplication par couches, activation non-linéaire | 1 couche cachée : `y = σ(W₂σ(W₁x + b₁) + b₂)` |
| **7** | **Backpropagation** ⚠️ BRUTAL | Chain rule matricielle, gradients par couche | Backprop manuel, vérifié par gradient numérique |
| **8** | **Entraînement complet** | SGD, mini-batches, loss CE/MSE | MLP s'entraîne sur le vrai problème |
| **9** | **Initialisation & stabilité** | Xavier/He init, valeurs propres de W | Comparer init aléatoire vs Xavier |
| **10** | **Décomposition spectrale** | Valeurs/vecteurs propres, diagonalisation | Visualiser eigen-features de la couche cachée |
| **11** | **SVD & compression** | SVD, rang, approximation low-rank | Compresser les poids via SVD |
| **12** | **Capstone** | Tout ensemble | Rapport technique + benchmark vs PyTorch |

### Règles du parcours

- Aucune ligne de code non reproductible 24h après (24h rewrite challenge).
- Uniquement NumPy (et rien au début pour Milestone 1).
- Quiz écrit + mini-essai de 200 mots par milestone.

---

## 📂 Structure

```
email-mlp-from-scratch/
├── README.md
├── data/                    # export Gmail .mbox (Google Takeout)
└── milestones/
    └── 01_vectors/
        ├── README.md        # challenge + ressources du milestone
        └── vector.py        # classe Vector from scratch
```

---

## 📍 Statut actuel : Milestone 1 — Vecteurs & espaces

Voir [milestones/01_vectors/README.md](milestones/01_vectors/README.md).

### Tâches en attente

1. **Data** : Exporter les emails via Google Takeout (`.mbox`) → `data/`.
2. **Théorie** :
   - 3Blue1Brown — *Essence of Linear Algebra*, Chapitre 1.
   - Axler, *Linear Algebra Done Right*, Section 1.A.
3. **Challenge conceptuel** (100–200 mots) — *Qu'est-ce qu'un vecteur ?*
   - Trois définitions différentes selon le point de vue.
   - Ce qui les unifie.
   - Un exemple où chaque définition est la plus naturelle.

---

## 🧑‍🏫 Principes de mentorat

> Skill : `learning-skill-with-mentor`

- **Workflow** : Intake → Socratic loop (Build → Break → Explain → Improve) → Mental model extraction → Consolidation (quiz + 24h rewrite).
- **Règles strictes** :
  - Pas de solutions de code complètes.
  - Questions avant réponses.
  - Indices progressifs uniquement.
  - Revues de code « hostiles ».
