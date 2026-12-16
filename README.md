<div align="center">

<img src="./profile/hero.svg" alt="Arindam Mahapatra, Generative AI Intern. I build AI that has to show its work." width="100%" />

**[Live demo](https://tessera-pi-snowy.vercel.app)** · **[LinkedIn](https://www.linkedin.com/in/arindam-mahapatra-996305280/)** · **[Email](mailto:mahapatraarindam4@gmail.com)**

</div>

## Model card

| Field | |
|:--|:--|
| **Model** | Arindam Mahapatra, B.Tech CSE 2026, Cooch Behar Government Engineering College, CGPA 8.4/10 |
| **Current deployment** | Generative AI Intern at SureTrust |
| **Intended use** | Generative AI, Data Science and ML Engineering roles |
| **Trained on** | AI Engineering Intern (Infosys Springboard) · Data Analytics Intern (Deloitte) · Oracle Agentic AI Foundations Associate (2026) |
| **Fine-tuning** | Daily DSA practice, GRE preparation for an MS in Computer Science |

## Flagship: Tessera

> **Would you let an AI move your money?** Not unless something other than the AI has the final word.

A treasury agent for small businesses that work in several currencies. The planner proposes, and a deterministic policy engine approves, escalates or blocks. Built for the Airwallex Agentic Banking Hackathon.

```mermaid
flowchart LR
    F[Forecast] --> P[Planner<br/>proposes] --> G{Policy gate<br/>13 rules}
    G -- approve --> W[Worker<br/>re-checks] --> A[(Hash-chained<br/>audit log)]
    G -- escalate --> H[Human] --> W
    G -- block --> A
```

| Evaluation | Result |
|:--|:--|
| Red team | 156 attacks, **0 harmful actions executed** |
| 4-week forecast error (WAPE, lower is better) | **0.413**, against 0.556 for seasonal-naive |
| Known limits | Synthetic data and a mock bank API. The LLM planner has not yet run against a real model. FX saving not demonstrated. |

`Python` `FastAPI` `LightGBM` `PostgreSQL` `Next.js` · **[Repository](https://github.com/BuildbyArindam/Tessera)** · **[Live demo](https://tessera-pi-snowy.vercel.app)**

## More work

| Project | What is in it | Stack |
|:--|:--|:--|
| [TransferIQ](https://github.com/BuildbyArindam/TRANSFRIQ) | Dashboard for exploring football player market values | Python, Streamlit, Plotly |
| [Smart Attendance](https://github.com/BuildbyArindam/smart-attendance-system) | B.Tech capstone. Public so far: database design and project plan | PostgreSQL |
| [Mental Health Companion](https://github.com/BuildbyArindam/MentalHealthSupport) | Chatbot that reads sentiment and replies with supportive messages | Flask, Transformers |
| [Water Conservation Assistant](https://github.com/BuildbyArindam/Smart-Water-Conservation-Assistant) | Browser app for tracking water use | JavaScript |
| [Daily Coding Log](https://github.com/BuildbyArindam/Daily-Coding-Log) | DSA practice with notes on approach and complexity | Python, C++, Java, SQL |

## Languages

<div align="center">
<img src="./profile/languages.svg" alt="Share of code by language: Python 71.7%, TypeScript 17.5%, C++ 3.3%, JavaScript 2.4%, SQL 1.9%, Java 1.0%, CSS 0.9%, Jupyter 0.7%, HTML 0.3%, Shell 0.2%" width="100%" />
</div>

<sub>Share of non-blank lines of code across my projects and coding log, counted 16 December 2026.</sub>

## Toolbox

| Area | Tools |
|:--|:--|
| Machine learning | scikit-learn, XGBoost, LightGBM, SHAP |
| Deep learning | PyTorch, TensorFlow |
| Data and apps | Pandas, NumPy, FastAPI, Streamlit |
| Practice | Testing, CI, Git |

## Consistency

<div align="center">
<img src="./profile/streak.svg" alt="GitHub contribution streak" />
</div>

<details>
<summary>🥚 <code>>>> import this_profile</code></summary>

```text
'Data tells the story. Models predict the next chapter.'
```

</details>
