<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2e1065,50:6d28d9,100:a855f7&height=220&section=header&text=ChurnGuard&fontSize=64&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Customer%20Churn%20Prediction%20%26%20MLOps%20Platform&descAlignY=60&descSize=20" width="100%" />

<a href="https://github.com/mohammedseghiralaa/churnguard-ai">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=c084fc&center=true&vCenter=true&width=720&lines=Predict+which+telecom+customers+will+leave;Tuned+for+high+recall%3A+78%25+of+churners+caught;CatBoost+%2B+FastAPI+%2B+Next.js+dashboard;From+raw+CSV+to+a+deployed+API" alt="Typing SVG" />
</a>

<br/><br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-7c3aed?style=for-the-badge&logo=fastapi&logoColor=white)
![CatBoost](https://img.shields.io/badge/CatBoost-FFCC00?style=for-the-badge&logo=catboost&logoColor=black)
![XGBoost](https://img.shields.io/badge/XGBoost-EB5E28?style=for-the-badge)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-1a1033?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

<br/>

<div align="center">
  <img src="images/dashboard.png" alt="ChurnGuard dashboard" width="90%" />
</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6d28d9,100:c084fc&height=3" width="100%" />

## 📌 Table of Contents

- [The Problem](#-the-problem)
- [Key Results](#-key-results)
- [How It Works](#-how-it-works)
- [Dataset](#-dataset)
- [Model Comparison](#-model-comparison)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [API Example](#-api-example)
- [Tech Stack](#-tech-stack)

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6d28d9,100:c084fc&height=3" width="100%" />

## 🎯 The Problem

Telecom companies lose revenue every time a customer leaves. **ChurnGuard** predicts which customers are at risk, so the company can contact them **before** they go.

> The model is tuned for **high recall**: it is better to flag a few extra customers than to miss one who will leave.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6d28d9,100:c084fc&height=3" width="100%" />

## 🏆 Key Results

<div align="center">

| 🎯 Recall | 📈 ROC-AUC | ⚖️ F1-score | 🎚️ Threshold |
|:---:|:---:|:---:|:---:|
| **78.1%** | **0.863** | **0.65** | **0.30** |

</div>

CatBoost at threshold 0.30 on the test set: **precision 0.556**, **recall 0.781**, **F1 0.65**.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6d28d9,100:c084fc&height=3" width="100%" />

## ⚙️ How It Works

```mermaid
flowchart LR
    A[(Telco CSV<br/>7,043 customers)] --> B[Preprocessing &<br/>feature engineering]
    B --> C[4 models compared<br/>+ CV tuning]
    C --> D{{CatBoost<br/>threshold 0.30}}
    D --> E[(Saved model<br/>artifacts/)]
    E --> F[FastAPI<br/>REST API]
    F --> G[Next.js<br/>dashboard]

    style D fill:#6d28d9,stroke:#c084fc,color:#fff
    style F fill:#7c3aed,stroke:#fff,color:#fff
    style G fill:#000,stroke:#fff,color:#fff
```

1. **Preprocessing and feature engineering** in `src/churnguard/prepare.py`
2. **Four models compared**: Logistic Regression, Random Forest, CatBoost, XGBoost
3. **Hyperparameter tuning** with cross-validation in `scripts/tune.py`
4. **Final model**: CatBoost with a decision threshold of **0.30**
5. **Serving**: FastAPI backend and a Next.js dashboard

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6d28d9,100:c084fc&height=3" width="100%" />

## 🗂️ Dataset

**Telco Customer Churn** (IBM sample data, 7,043 customers).

1. Search "Telco Customer Churn" on [Kaggle](https://www.kaggle.com/) and download the CSV.
2. Place it at `data/WA_Fn-UseC_-Telco-Customer-Churn.csv`.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6d28d9,100:c084fc&height=3" width="100%" />

## 📊 Model Comparison

| Model | CV ROC-AUC | Test ROC-AUC |
|---|:---:|:---:|
| Logistic Regression | 0.843 | 0.856 |
| Random Forest | 0.844 | 0.856 |
| **CatBoost** ✅ | **0.848** | **0.863** |
| XGBoost | 0.845 | 0.863 |

CatBoost has the best cross-validation score, so it was chosen as the final model.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6d28d9,100:c084fc&height=3" width="100%" />

## 🧱 Project Structure

```text
Telco_churn/
├── src/churnguard/   # preprocessing, training, prediction, API
├── scripts/          # tuning and manual checks
├── tests/            # automated tests
├── dashboard/        # Next.js front end
├── design/           # UI design files
├── artifacts/        # trained models
├── data/             # dataset (not committed)
├── app.py            # API entry point (used by Docker)
├── Dockerfile
└── README.md
```

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6d28d9,100:c084fc&height=3" width="100%" />

## 🚀 Getting Started

<details open>
<summary><b>🐳 With Docker</b></summary>

```bash
docker build -t churnguard .
docker run -p 8000:8000 churnguard
```

</details>

<details>
<summary><b>🐍 Without Docker</b></summary>

```bash
pip install -r requirements.txt
uvicorn app:app --reload
```

</details>

<details>
<summary><b>🖥️ Dashboard (Next.js)</b></summary>

```bash
cd dashboard
npm install
npm run dev
```

</details>

📖 Interactive API docs: **http://127.0.0.1:8000/docs**

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6d28d9,100:c084fc&height=3" width="100%" />

## 🔮 API Example

Send a customer's data to the API (see `/docs` for the full request schema) and get a prediction back:

```json
{
  "prediction": "No Churn",
  "churn_probability": 0.0432,
  "churn_risk": "Low"
}
```

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6d28d9,100:c084fc&height=3" width="100%" />

## 🧰 Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,fastapi,sklearn,pandas,numpy,docker,nextjs,ts&perline=8" />

</div>

`Python` · `Pandas` · `Scikit-learn` · `CatBoost` · `XGBoost` · `FastAPI` · `Pydantic` · `Joblib` · `Pytest` · `Docker` · `Next.js` · `TypeScript`

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:6d28d9,100:c084fc&height=3" width="100%" />

## ⚠️ Disclaimer

This is an educational project. Predictions are estimates, not guarantees of customer behavior.

<div align="center">

**Made by [Mohammedseghir Alaeddine](https://github.com/mohammedseghiralaa)** · ⭐ Star the repo if you find it useful

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:a855f7,100:2e1065&height=110&section=footer" width="100%" />
