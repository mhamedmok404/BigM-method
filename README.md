# 📊 Résolution de Programmes Linéaires – Méthode du Simplex & Big M

## 🧾 Description

Ce projet est une implémentation en Python de la résolution des **problèmes de programmation linéaire (PL)** en utilisant :

* ✅ La méthode du **Simplex**
* ✅ La méthode du **Big M** (pour les contraintes ≥ et =)

Le programme permet à l'utilisateur de saisir un problème linéaire et affiche toutes les étapes de résolution, y compris les tableaux intermédiaires.

---

## 🚀 Fonctionnalités

* Saisie interactive du problème linéaire
* Support des problèmes **MAX** et **MIN**
* Gestion des contraintes :

  * ≤ (inférieur ou égal)
  * = (égalité)
  * ≥ (supérieur ou égal)
* Implémentation automatique de la méthode **Big M**
* Affichage détaillé des tableaux du Simplex
* Gestion des cas :

  * Solution optimale
  * Solution infinie
  * Dégénérescence (avec règle de Bland)

---

## 🛠️ Technologies utilisées

* Python 3
* Programmation procédurale
* Algorithmes d’optimisation

---

## ⚙️ Installation

### 1. Cloner le projet

```bash id="8wq2sj"
git clone https://github.com/username/simplex-solver.git
cd simplex-solver
```

### 2. Installer les dépendances


```
 aucune dépendance externe n’est strictement requise.

---

## ▶️ Exécution

```bash id="2b92mf"
python main.py
```

---

## 📡 Utilisation

### 1. Choisir le type de problème

```id="1pz5k0"
MAX ou MIN
```

### 2. Entrer la fonction objectif

```id="kx0d39"
Ex: 3 2
```

### 3. Entrer les contraintes

```id="6z5m8c"
Ex: 
2 1
1 2
```

### 4. Entrer les seconds membres

```id="x6v2xj"
Ex:
18
14
```

### 5. Choisir les opérateurs

```id="m0z0pj"
1 → ≤
2 → =
3 → ≥
```

---

## 📌 Exemple

Maximiser :

```id="n87y2y"
Z = 3x₁ + 2x₂
```

Sous contraintes :

```id="d4j0rb"
2x₁ + x₂ ≤ 18
x₁ + 2x₂ ≤ 14
x₁, x₂ ≥ 0
```

---

## 🧠 Concepts implémentés

* Tableau du Simplex
* Variable de base (VBS)
* Variable d’écart
* Variable artificielle
* Pivot (ligne pivot / colonne pivot)
* Critère d’arrêt
* Règle de Bland

---

## 📁 Structure du projet

```id="3l1c9v"
simplex-solver/
│── main.py
```

---

## ⚠️ Remarques

* L'entrée utilisateur doit être valide (nombres uniquement)
* Le programme fonctionne en mode console
* Les matrices sont affichées sous forme textuelle

---

## 🔧 Améliorations possibles

* Interface graphique (Tkinter ou Web)
* Visualisation des étapes
* Export des résultats en PDF
* Support des grands problèmes (optimisation performance)

---


## 📜 Licence

Projet académique – usage éducatif.
