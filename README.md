<div align="center">

# 🤖 AI & ML Practical Lab

### *From Symbolic Logic in Prolog to Probabilistic & Statistical Machine Learning in Python*

[![Experiments](https://img.shields.io/badge/Experiments-30-6366f1?style=for-the-badge)](./AI-ML%20Practical)
[![Units](https://img.shields.io/badge/Units-5-8b5cf6?style=for-the-badge)](#curriculum-roadmap)
[![Prolog](https://img.shields.io/badge/SWI--Prolog-15%20Programs-e11d48?style=for-the-badge&logo=prolog&logoColor=white)](https://www.swi-prolog.org/)
[![Python](https://img.shields.io/badge/Python-15%20Scripts-3b82f6?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Zero Bloat](https://img.shields.io/badge/Dependencies-Stdlib%20%2B%20Matplotlib-10b981?style=for-the-badge)](#dependencies)

<p align="center">
  <a href="#overview">Overview</a> •
  <a href="#curriculum-roadmap">Roadmap</a> •
  <a href="#repository-structure">Structure</a> •
  <a href="#experiments-catalog">Experiments</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#running-the-experiments">Usage</a>
</p>

</div>

---

## Overview

**AI-ML Practical** is a structured, end-to-end collection of **30 hands-on laboratory experiments** organized across **5 academic units**. Designed for clarity and self-contained execution, the repository bridges classical **Symbolic Artificial Intelligence** (implemented in **SWI-Prolog**) and modern **Probabilistic & Machine Learning** fundamentals (implemented from scratch in **Python**).

### ✨ Key Highlights

- **30 Self-Contained Experiments**: Every file runs independently with built-in sample data and `main` entry points.
- **Dual-Paradigm Learning**: 15 declarative logic programs (`.pl`) + 15 imperative/probabilistic scripts (`.py`).
- **From-Scratch Implementations**: Core algorithms—BFS, DFS, Hill Climbing, Minimax, Resolution, Chaining, Bayes' Theorem, Bayesian Networks, Confidence Factors, Naive Bayes, and k-NN—are written without black-box ML frameworks so the math and logic remain transparent.
- **Minimal Dependencies**: 14 out of 15 Python scripts rely purely on the Python Standard Library; only one visualization script uses `matplotlib`.

---

## Curriculum Roadmap

```mermaid
flowchart LR
    U1["<b>Unit 1</b><br/>AI & Intelligent Agents<br/><i>Exp 01–06 (Prolog)</i>"]
    U2["<b>Unit 2</b><br/>Problem Solving & Search<br/><i>Exp 07–12 (Prolog)</i>"]
    U3["<b>Unit 3</b><br/>Knowledge & Reasoning<br/><i>Exp 13–18 (Prolog + Python)</i>"]
    U4["<b>Unit 4</b><br/>ML Fundamentals<br/><i>Exp 19–24 (Python)</i>"]
    U5["<b>Unit 5</b><br/>Advanced ML & Metrics<br/><i>Exp 25–30 (Python)</i>"]

    U1 --> U2 --> U3 --> U4 --> U5
```

| Unit | Theme | Language | Experiments | Core Focus |
| :---: | :--- | :---: | :---: | :--- |
| **01** | Introduction to AI & Intelligent Agents | `Prolog` | `01 – 06` | Knowledge bases, recursion, lists, rule-based systems |
| **02** | Problem Solving and Searching | `Prolog` | `07 – 12` | Uninformed, heuristic, state-space & adversarial search |
| **03** | Knowledge Representation and Reasoning | `Prolog` + `Python` | `13 – 18` | Expert systems, resolution, chaining & Bayes' theorem |
| **04** | Fundamentals of Machine Learning | `Python` | `19 – 24` | Bayesian networks, MYCIN CFs, Naive Bayes & data labeling |
| **05** | Advanced ML Concepts, Applications & Ethics | `Python` | `25 – 30` | k-NN, bias-variance, scaling, visualization & metrics |

---

## Repository Structure

```text
AI-ML Practical/
├── README.md
└── AI-ML Practical/
    ├── Unit 1 - Introduction to AI and Intelligent Agents/
    │   ├── Exp01_Knowledge_Base.pl
    │   ├── Exp02_Arithmetic_Factorial_Fibonacci.pl
    │   ├── Exp03_List_Operations.pl
    │   ├── Exp04_Timetable_Database.pl
    │   ├── Exp05_Student_Classification.pl
    │   └── Exp06_Route_Recommendation.pl
    ├── Unit 2 - Problem Solving and Searching/
    │   ├── Exp07_BFS_Shortest_Path.pl
    │   ├── Exp08_DFS_State_Space.pl
    │   ├── Exp09_Hill_Climbing.pl
    │   ├── Exp10_Blocks_World.pl
    │   ├── Exp11_Water_Jug.pl
    │   └── Exp12_Game_Playing_Agent_TicTacToe.pl
    ├── Unit 3 - Knowledge Representation and Reasoning/
    │   ├── Exp13_Disease_Diagnosis_Expert_System.pl
    │   ├── Exp14_Elective_Course_Recommender.pl
    │   ├── Exp15_Resolution_and_Unification.pl
    │   ├── Exp16_Forward_Backward_Chaining.py
    │   ├── Exp17_Prior_Conditional_Posterior.py
    │   └── Exp18_Bayesian_Diagnosis.py
    ├── Unit 4 - Fundamentals of Machine Learning/
    │   ├── Exp19_Burglary_Alarm_Bayesian_Network.py
    │   ├── Exp20_Uncertain_Reasoning_Confidence_Factors.py
    │   ├── Exp21_Naive_Bayes_Classifier.py
    │   ├── Exp22_Weather_Prediction_Probabilistic.py
    │   ├── Exp23_Student_Exam_Performance_Prediction.py
    │   └── Exp24_Iris_Data_Labeling.py
    └── Unit 5 - Advanced ML Concepts, Applications and Ethics/
        ├── Exp25_Loan_Approval_Classifier.py
        ├── Exp26_Bias_Variance_Tradeoff.py
        ├── Exp27_MinMax_Scaling_Standardization.py
        ├── Exp28_Charts_Bar_Pie_Histogram.py
        ├── Exp29_Viral_Infection_Prediction.py
        └── Exp30_Classifier_Metrics_Confusion_Matrix.py
```

---

## Experiments Catalog

### Unit 1 — Introduction to AI and Intelligent Agents

| # | Experiment | Lang | Description & Concepts |
| :-: | :--- | :---: | :--- |
| **01** | [Simple Knowledge Base](./AI-ML%20Practical/Unit%201%20-%20Introduction%20to%20AI%20and%20Intelligent%20Agents/Exp01_Knowledge_Base.pl) | `Prolog` | Models a student–course knowledge base using `student/1`, `course/1`, `enrolled/2`, and `likes/2` predicates and queries. |
| **02** | [Arithmetic, Factorial & Fibonacci](./AI-ML%20Practical/Unit%201%20-%20Introduction%20to%20AI%20and%20Intelligent%20Agents/Exp02_Arithmetic_Factorial_Fibonacci.pl) | `Prolog` | Demonstrates Prolog arithmetic operators (`+`, `-`, `*`, `/`, `mod`), cuts (`!`), and recursive `fact/2` and `fib/2` predicates. |
| **03** | [List Operations](./AI-ML%20Practical/Unit%201%20-%20Introduction%20to%20AI%20and%20Intelligent%20Agents/Exp03_List_Operations.pl) | `Prolog` | Custom recursive implementations of core list utilities: `my_append/3`, `my_reverse/2`, `my_member/2`, and `my_length/2`. |
| **04** | [College Timetable Database](./AI-ML%20Practical/Unit%201%20-%20Introduction%20to%20AI%20and%20Intelligent%20Agents/Exp04_Timetable_Database.pl) | `Prolog` | Relational database of faculty, subjects, days, times, and classrooms with rule-based schedule queries. |
| **05** | [Student Classification](./AI-ML%20Practical/Unit%201%20-%20Introduction%20to%20AI%20and%20Intelligent%20Agents/Exp05_Student_Classification.pl) | `Prolog` | Classifies students into `topper` ($\ge 75\%$), `average` ($40\%–74\%$), or `fail` ($< 40\%$) using conditional rules. |
| **06** | [Travel Route Recommendation](./AI-ML%20Practical/Unit%201%20-%20Introduction%20to%20AI%20and%20Intelligent%20Agents/Exp06_Route_Recommendation.pl) | `Prolog` | Graph-based travel recommender over bidirectional city roads with cycle avoidance and total distance calculation. |

---

### Unit 2 — Problem Solving and Searching

| # | Experiment | Lang | Description & Concepts |
| :-: | :--- | :---: | :--- |
| **07** | [BFS Shortest Path](./AI-ML%20Practical/Unit%202%20-%20Problem%20Solving%20and%20Searching/Exp07_BFS_Shortest_Path.pl) | `Prolog` | Breadth-First Search using a queue of paths and `findall/3` to guarantee the shortest path between graph nodes. |
| **08** | [DFS State Space](./AI-ML%20Practical/Unit%202%20-%20Problem%20Solving%20and%20Searching/Exp08_DFS_State_Space.pl) | `Prolog` | Depth-First Search over a graph/state-space tree with visited-node tracking to prevent infinite loops. |
| **09** | [Hill Climbing Optimization](./AI-ML%20Practical/Unit%202%20-%20Problem%20Solving%20and%20Searching/Exp09_Hill_Climbing.pl) | `Prolog` | Local heuristic search maximizing $f(x) = -(x - 7)^2 + 50$ by iteratively stepping to the better neighbor. |
| **10** | [Blocks World](./AI-ML%20Practical/Unit%202%20-%20Problem%20Solving%20and%20Searching/Exp10_Blocks_World.pl) | `Prolog` | Classical planning state representation (`on/2`, `on_table/1`, `clear/1`) with stacking precondition validation (`can_stack/2`). |
| **11** | [Water Jug Problem](./AI-ML%20Practical/Unit%202%20-%20Problem%20Solving%20and%20Searching/Exp11_Water_Jug.pl) | `Prolog` | State-space search for the classic 4L & 3L water jug puzzle to measure exactly 2L in the 4L jug via fill, empty, and pour transitions. |
| **12** | [Tic-Tac-Toe Minimax Agent](./AI-ML%20Practical/Unit%202%20-%20Problem%20Solving%20and%20Searching/Exp12_Game_Playing_Agent_TicTacToe.pl) | `Prolog` | Adversarial game-playing agent using the **Minimax** algorithm on a 9-cell board (`x` maximizes, `o` minimizes). |

---

### Unit 3 — Knowledge Representation and Reasoning

| # | Experiment | Lang | Description & Concepts |
| :-: | :--- | :---: | :--- |
| **13** | [Disease Diagnosis Expert System](./AI-ML%20Practical/Unit%203%20-%20Knowledge%20Representation%20and%20Reasoning/Exp13_Disease_Diagnosis_Expert_System.pl) | `Prolog` | Rule-based medical expert system using dynamic `has/1` symptom facts and `IF-THEN` diagnostic rules. |
| **14** | [Elective Course Recommender](./AI-ML%20Practical/Unit%203%20-%20Knowledge%20Representation%20and%20Reasoning/Exp14_Elective_Course_Recommender.pl) | `Prolog` | Recommends elective courses by matching student `interest/2` and `skill/2` facts against domain rules. |
| **15** | [Resolution & Unification](./AI-ML%20Practical/Unit%203%20-%20Knowledge%20Representation%20and%20Reasoning/Exp15_Resolution_and_Unification.pl) | `Prolog` | Automated theorem proving by refutation using clausal form (`[~p, q]`) and deriving the empty clause `[]`. |
| **16** | [Forward & Backward Chaining](./AI-ML%20Practical/Unit%203%20-%20Knowledge%20Representation%20and%20Reasoning/Exp16_Forward_Backward_Chaining.py) | `Python` | Semantic network of `(subject, relation, object)` triples demonstrating data-driven forward chaining and goal-driven backward chaining. |
| **17** | [Prior, Conditional & Posterior Probabilities](./AI-ML%20Practical/Unit%203%20-%20Knowledge%20Representation%20and%20Reasoning/Exp17_Prior_Conditional_Posterior.py) | `Python` | Computes empirical prior, conditional, and posterior probabilities from an `(Outlook, Play)` dataset. |
| **18** | [Bayesian Diagnosis](./AI-ML%20Practical/Unit%203%20-%20Knowledge%20Representation%20and%20Reasoning/Exp18_Bayesian_Diagnosis.py) | `Python` | Applies Bayes' Theorem to compute post-test disease probability from prevalence (prior), sensitivity, and false-positive rate. |

---

### Unit 4 — Fundamentals of Machine Learning

| # | Experiment | Lang | Description & Concepts |
| :-: | :--- | :---: | :--- |
| **19** | [Burglary-Alarm Bayesian Network](./AI-ML%20Practical/Unit%204%20-%20Fundamentals%20of%20Machine%20Learning/Exp19_Burglary_Alarm_Bayesian_Network.py) | `Python` | Computes full joint probabilities over the classic Burglary, Earthquake, Alarm, JohnCalls, and MaryCalls DAG (`itertools.product`). |
| **20** | [Uncertain Reasoning (Confidence Factors)](./AI-ML%20Practical/Unit%204%20-%20Fundamentals%20of%20Machine%20Learning/Exp20_Uncertain_Reasoning_Confidence_Factors.py) | `Python` | MYCIN-style certainty factor propagation for rule evaluation (`AND` premise combination) and evidence aggregation. |
| **21** | [Naive Bayes Classifier](./AI-ML%20Practical/Unit%204%20-%20Fundamentals%20of%20Machine%20Learning/Exp21_Naive_Bayes_Classifier.py) | `Python` | Categorical Naive Bayes classifier trained on the Play Tennis dataset (`Outlook`, `Temp`, `Humidity`, `Wind`) using `Counter`. |
| **22** | [Probabilistic Weather Prediction](./AI-ML%20Practical/Unit%204%20-%20Fundamentals%20of%20Machine%20Learning/Exp22_Weather_Prediction_Probabilistic.py) | `Python` | Predicts `Rain` vs. `Sunny` from `Temperature` and `Humidity` using conditional probability estimation. |
| **23** | [Student Exam Performance Prediction](./AI-ML%20Practical/Unit%204%20-%20Fundamentals%20of%20Machine%20Learning/Exp23_Student_Exam_Performance_Prediction.py) | `Python` | Probabilistic `Pass` / `Fail` prediction based on `Attendance` and `Internal` marks. |
| **24** | [Iris Data Labeling](./AI-ML%20Practical/Unit%204%20-%20Fundamentals%20of%20Machine%20Learning/Exp24_Iris_Data_Labeling.py) | `Python` | Rule-based data labeling and categorization on an Iris dataset sample using `petal_length` thresholds. |

---

### Unit 5 — Advanced ML Concepts, Applications and Ethics

| # | Experiment | Lang | Description & Concepts |
| :-: | :--- | :---: | :--- |
| **25** | [Loan Approval Classifier](./AI-ML%20Practical/Unit%205%20-%20Advanced%20ML%20Concepts,%20Applications%20and%20Ethics/Exp25_Loan_Approval_Classifier.py) | `Python` | Hybrid distance-based (**k-NN** with min-max scaled income & credit score) and rule-based loan approval classifier. |
| **26** | [Bias-Variance Tradeoff](./AI-ML%20Practical/Unit%205%20-%20Advanced%20ML%20Concepts,%20Applications%20and%20Ethics/Exp26_Bias_Variance_Tradeoff.py) | `Python` | Demonstrates underfitting vs. overfitting by varying model complexity ($k$ in $k$-NN) on synthetic noisy data. |
| **27** | [Min-Max Scaling & Standardization](./AI-ML%20Practical/Unit%205%20-%20Advanced%20ML%20Concepts,%20Applications%20and%20Ethics/Exp27_MinMax_Scaling_Standardization.py) | `Python` | Implements feature normalization to $[0, 1]$ (`min_max`) and Z-score standardization ($\mu = 0, \sigma = 1$). |
| **28** | [Data Visualization Charts](./AI-ML%20Practical/Unit%205%20-%20Advanced%20ML%20Concepts,%20Applications%20and%20Ethics/Exp28_Charts_Bar_Pie_Histogram.py) | `Python` | Generates a 3-panel figure (Bar Chart, Pie Chart, and Histogram) for Iris species counts and petal length distributions via `matplotlib`. |
| **29** | [Viral Infection Prediction](./AI-ML%20Practical/Unit%205%20-%20Advanced%20ML%20Concepts,%20Applications%20and%20Ethics/Exp29_Viral_Infection_Prediction.py) | `Python` | Sequential Bayesian updating over partial/missing clinical evidence (`fever`, `cough`, `fatigue`, pending tests). |
| **30** | [Classifier Metrics & Confusion Matrix](./AI-ML%20Practical/Unit%205%20-%20Advanced%20ML%20Concepts,%20Applications%20and%20Ethics/Exp30_Classifier_Metrics_Confusion_Matrix.py) | `Python` | Computes `TP`, `TN`, `FP`, `FN`, **Accuracy**, **Precision**, **Recall**, **F1-Score**, and prints a formatted confusion matrix. |

---

## Getting Started

### Prerequisites

1. **SWI-Prolog** (for Experiments `01–15`)
   - Download from [swi-prolog.org](https://www.swi-prolog.org/Download.html) or install via package manager:
     - **Windows (winget)**: `winget install SWI-Prolog.SWI-Prolog`
     - **macOS (Homebrew)**: `brew install swi-prolog`
     - **Linux (apt)**: `sudo apt-get install swi-prolog`

2. **Python 3.8+** (for Experiments `16–30`)
   - Download from [python.org](https://www.python.org/downloads/).

3. **Matplotlib** *(only required for Experiment 28)*
   ```bash
   pip install matplotlib
   ```

### Clone the Repository

```bash
git clone https://github.com/nikhiltiwarijmr/AI-ML-Practical.git
cd "AI-ML-Practical"
```

---

## Running the Experiments

### Running Prolog Programs (`Exp01` – `Exp15`)

Every `.pl` file includes `:- initialization(main).`, so loading it with `swipl` automatically executes its `main` predicate:

```bash
# Run and stay in the interactive Prolog REPL
swipl -q -s "AI-ML Practical/Unit 1 - Introduction to AI and Intelligent Agents/Exp01_Knowledge_Base.pl"

# Run and exit immediately after output
swipl -q -s "AI-ML Practical/Unit 2 - Problem Solving and Searching/Exp07_BFS_Shortest_Path.pl" -g halt
```

### Running Python Scripts (`Exp16` – `Exp30`)

```bash
python "AI-ML Practical/Unit 3 - Knowledge Representation and Reasoning/Exp18_Bayesian_Diagnosis.py"
python "AI-ML Practical/Unit 5 - Advanced ML Concepts, Applications and Ethics/Exp30_Classifier_Metrics_Confusion_Matrix.py"
```

---

## Dependencies

| Experiment(s) | Runtime / Library | Purpose |
| :--- | :--- | :--- |
| `Exp01` – `Exp15` | **SWI-Prolog** (`swipl`) | Logic programming & search |
| `Exp16` – `Exp27`, `Exp29` – `Exp30` | **Python Standard Library** (`math`, `random`, `collections`, `itertools`) | Core algorithms & probability |
| `Exp28` | **Matplotlib** (`matplotlib.pyplot`) | Bar, Pie, and Histogram plotting |

---

<div align="center">

Made with ❤️ for AI & ML Lab Practicals • [nikhiltiwarijmr/AI-ML-Practical](https://github.com/nikhiltiwarijmr/AI-ML-Practical)

</div>
