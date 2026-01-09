# 🏭 Gestion de Stock par Reinforcement Learning

## 📁 Contenu du Projet

- **`Notebook_Gestion_Stock_RL_Final.ipynb`** - Notebook Jupyter complet avec toutes les analyses
- **`requirements.txt`** - Liste des dépendances Python nécessaires
- **`image1.png` à `image7.png`** - Visualisations générées par le projet
- **`RAPPORT_ET_PRESENTATION/`** - Rapport et présentation PDF du projet

## 🚀 Installation et Configuration

### Prérequis
- Python 3.8 ou supérieur
- pip (gestionnaire de paquets Python)

### Installation des dépendances

1. **Option 1: Créer un environnement virtuel (Recommandé)**
   ```bash
   # Créer l'environnement virtuel
   python -m venv venv
   
   # Windows
   venv\Scripts\activate
   
   # Mac/Linux
   source venv/bin/activate
   
   # Installer les dépendances
   pip install -r requirements.txt
   ```

2. **Option 2: Installation directe**
   ```bash
   pip install -r requirements.txt
   ```

### Lancement du Notebook

1. **Démarrer Jupyter Notebook**
   ```bash
   jupyter notebook
   ```
   
2. **Ouvrir le fichier**
   - Dans l'interface qui s'ouvre, cliquer sur `Notebook_Gestion_Stock_RL_Final.ipynb`

3. **Exécuter le notebook**
   - Cliquer sur `Cell` → `Run All` pour exécuter toutes les cellules
   - Ou exécuter les cellules individuellement avec `Shift + Enter`

## 📚 Bibliothèques Utilisées

### Core Libraries
- **NumPy** - Calculs numériques
- **Pandas** - Manipulation de données
- **Matplotlib & Seaborn** - Visualisations

### Machine Learning
- **PyTorch** - Framework de deep learning
- **Gymnasium** - Environnements RL
- **Stable-Baselines3** - Algorithmes RL (PPO)
- **SciPy** - Analyses statistiques

## 🎯 Contenu du Notebook

Le notebook explore différents algorithmes de reinforcement learning pour optimiser la gestion de stock:

1. **Configuration et Imports**
2. **Environnements de Gestion de Stock**
   - Mono-produit (StockEnv)
   - Multi-produits (MultiProductStockEnv)
3. **Algorithmes RL**
   - Baseline (s,S) policy
   - Deep Q-Network (DQN)
   - Double DQN (DDQN)
   - Dueling DQN
   - Proximal Policy Optimization (PPO)
4. **Analyse des Résultats**
5. **Déploiement et Production**
6. **Conclusion et Perspectives**

## ⚠️ Notes Importantes

- **Temps d'exécution**: L'entraînement complet peut prendre plusieurs minutes selon votre machine
- **Ressources**: L'entraînement utilisera votre GPU si disponible (CUDA), sinon votre CPU
- **Images PNG**: Les images incluses sont des résultats d'exécutions précédentes

## 🔧 Dépannage

### Problème: Module non trouvé
```bash
pip install --upgrade -r requirements.txt
```

### Problème: Jupyter n'est pas installé
```bash
pip install jupyter notebook
```

### Problème: PyTorch ne trouve pas CUDA
- C'est normal si vous n'avez pas de GPU NVIDIA
- Le notebook fonctionnera sur CPU (plus lent mais fonctionnel)

## 📊 Résultats

Les images PNG présentes dans le dossier montrent:
- Les performances des différents algorithmes
- Les courbes d'apprentissage
- Les analyses comparatives
- Les visualisations des politiques apprises

## 📖 Documentation Complète

Consultez les fichiers dans `RAPPORT_ET_PRESENTATION/` pour:
- **RAPPORT.pdf** - Rapport détaillé du projet
- **PRESENTATION.pdf** - Présentation du projet
