# 🏴󠁧󠁢󠁥󠁳󠁣󠁴󠁿 Analyse Exploratoire de la Premier League (2019-2024)

## 📋 Description du Projet

Analyse rigoureuse et chiffrée des facteurs influençant la performance des équipes en Premier League sur 5 saisons complètes (2019-2024).

**Contexte:** Cabinet de conseil sportif → Insight pour clients (clubs, investisseurs, analystes)

---

## 🎯 Objectif Principal

Identifier et quantifier les **facteurs clés** qui expliquent la performance:
- Rôle de l'avantage du terrain
- Impact des tirs cadrés sur les victoires
- Variables de performance corrélées
- Prédiction des buts marqués

---

## 📊 Données

- **Source:** [football-data.co.uk](https://www.football-data.co.uk/)
- **Périodes:** 2019-20, 2020-21, 2021-22, 2022-23, 2023-24
- **Matchs:** ~1900 (38 journées × 20 équipes × 5 saisons)
- **Variables:** 21 métriques de performance par match

### Variables clés:
- `FTHG / FTAG`: Buts marqués (domicile/extérieur)
- `HST / AST`: Tirs cadrés (domicile/extérieur)
- `HC / AC`: Corners (domicile/extérieur)
- `HF / AF`: Fautes (domicile/extérieur)
- `HY / AY`: Cartons jaunes (domicile/extérieur)

---

## 🛠️ Installation & Utilisation

### 1. Cloner le repo
```bash
git clone https://github.com/ton-username/premier-league-analysis.git
cd premier-league-analysis
```

### 2. Créer un environnement virtuel
```bash
python -m venv venv
source venv/bin/activate  # Sur Windows: venv\Scripts\activate
```

### 3. Installer les dépendances
```bash
pip install -r requirements.txt
```

### 4. Lancer Jupyter
```bash
jupyter notebook notebooks/EDA_Premier_League.ipynb
```

---

## 📈 Structure du Projet

```
premier-league-analysis/
├── notebooks/
│   └── EDA_Premier_League.ipynb      # Notebook principal (8 sections)
├── data/
│   ├── raw/                          # Données brutes (CSV)
│   └── processed/                    # Données nettoyées
├── src/
│   ├── data_loading.py              # Chargement des données
│   ├── analysis.py                  # Analyses statistiques
│   └── visualization.py             # Graphiques
├── reports/
│   └── figures/                     # Graphiques exportés
├── README.md                        # Ce fichier
├── requirements.txt                 # Dépendances
└── .gitignore                       # Fichiers à ignorer
```

---

## 📚 Sections de l'Analyse (Barème: 20 pts)

| Section | Thème | Points | Contenus |
|---------|-------|--------|----------|
| **1** | Prise en main & Qualité des données | 3 | Structure, valeurs manquantes, cohérence |
| **2** | Analyses univariées | 2 | Distributions, statistiques descriptives |
| **3** | Feature engineering | 3 | Variables temporelles, dérivées, classements |
| **4** | Bivariées & Corrélation | 3 | Scatter plots, matrice, Pearson vs Spearman |
| **5** | Analyse croisée | 2 | Avantage terrain, heatmaps |
| **6** | Régression | 3 | Simple, multiple, résidus |
| **7** | ACP | 2 | Réduction dimensionnelle, loadings, biplot |
| **8** | Synthèse & Recommandations | 2 | Insights, limites, questions ouvertes |

---

## 🔍 Résultats Clés (Spoilers!)

### 🥇 Avantage du terrain
- **Taux de victoire domicile:** 44.7%
- **Taux de victoire extérieur:** 27.5%
- **Écart:** 17.2% (très significatif!)
- **Impact huis clos 2020-21:** Baisse de 4.7% (le public compte!)

### ⚽ Prédiction des buts
- **Corrélation (Tirs cadrés ↔ Buts):** r = 0.764 (très forte!)
- **Modèle simple R²:** 0.584 (58.4% de variance expliquée)
- **Équation:** Buts = 0.077 + 0.365 × Tirs_cadrés

### 🏆 Dominance de Manchester City
- **Moyenne:** 92.2 pts/saison (sur 5 ans)
- **Champions:** 2019-20, 2020-21, 2021-22, 2023-24
- **Buts/match:** 2.04 (meilleure offensive)

### 📊 ACP
- **PC1 (26.8%):** Intensité offensive (tirs, tirs cadrés)
- **PC2 (19.8%):** Discipline (fautes, cartons)
- **4 composantes:** 71.8% de variance

---

## 📝 Technologies Utilisées

- **Python 3.9+**
- **Pandas:** Manipulation de données
- **NumPy:** Calculs numériques
- **Matplotlib & Seaborn:** Visualisations
- **Scikit-learn:** Régression, ACP, scaling
- **SciPy:** Tests statistiques
- **Jupyter:** Notebook interactif

---

## 👤 Auteur

**Analyste Data** - Cabinet de Conseil Sportif
- Formation: HETIC MD4
- Date: 2024
- Email: [ton-email]

---

## 📄 Licence

MIT License - Libre d'utilisation

---

## 🤝 Contributions

Les contributions sont bienvenues! Pour proposer des améliorations:
1. Fork le repo
2. Crée une branche (`git checkout -b feature/amelioration`)
3. Commit tes changements (`git commit -m 'Add feature'`)
4. Push (`git push origin feature/amelioration`)
5. Ouvre une Pull Request

---

## 📞 Questions?

Si tu as des questions sur l'analyse ou le code, ouvre une **Issue** sur GitHub!

---

**Dernière mise à jour:** Mai 2024
