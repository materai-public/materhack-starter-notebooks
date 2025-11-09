# MaterHack Starter Notebooks

Ready-to-use Jupyter notebooks for [MaterHack](https://materhack.com) competitions.

## 🚀 Quick Start

### Open in Google Colab (Recommended)

**Baseline Starter** (Beginner)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/materai-public/materhack-starter-notebooks/blob/main/baseline_starter.ipynb)

**Intermediate Starter** (Advanced)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/materai-public/materhack-starter-notebooks/blob/main/intermediate_starter.ipynb)

### Download for Local Use

```bash
# Clone this repository
git clone https://github.com/materai-public/materhack-starter-notebooks.git
cd materhack-starter-notebooks

# Install dependencies
pip install pandas numpy scikit-learn xgboost matplotlib seaborn

# Open in Jupyter
jupyter notebook
```

## 📚 Available Notebooks

### 1. Baseline Starter (`baseline_starter.ipynb`)

**Level:** Beginner  
**Model:** Random Forest  
**Expected Score:** Baseline performance

**Includes:**
- Data loading and exploration
- Basic data preprocessing
- Simple Random Forest model
- Model evaluation
- Submission file generation

### 2. Intermediate Starter (`intermediate_starter.ipynb`)

**Level:** Intermediate  
**Model:** XGBoost  
**Expected Score:** 10-20% better than baseline

**Includes:**
- Advanced feature engineering
- XGBoost gradient boosting
- Cross-validation
- Hyperparameter tuning
- Feature importance analysis

## 🎯 How to Use

1. **Get Competition Data**
   - Visit [MaterHack](https://materhack.com)
   - Join a competition
   - Download `train.csv` and `test.csv`

2. **Run Notebook**
   - Click "Open in Colab" badge above
   - Upload your data files
   - Run all cells
   - Download `submission.csv`

3. **Submit**
   - Go back to MaterHack
   - Upload `submission.csv`
   - Get your score!

## 💡 Tips

- Start with **Baseline** to understand the workflow
- Use **Intermediate** for better leaderboard scores
- Modify the code to experiment with your own ideas
- Share your improved notebooks with the community!

## 🛠️ Requirements

```
pandas>=2.0.0
numpy>=1.24.0
scikit-learn>=1.3.0
xgboost>=2.0.0
matplotlib>=3.7.0
seaborn>=0.12.0
```

## 📖 Learn More

- [MaterHack Platform](https://materhack.com)
- [Competition Rules](https://materhack.com/competitions/)
- [Documentation](https://github.com/materai-public/materhack)

## 🤝 Contributing

Found a bug or have an improvement? Open an issue or pull request!

## 📄 License

These notebooks are provided as educational resources for MaterHack users.

---

**Built by [MaterAI LLC](https://materai.com)**
