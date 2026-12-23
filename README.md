# Intelligent Network Intrusion Detection System (IDS)

An end-to-end **Computational Intelligence** project for Cybersecurity and Network Intrusion Detection, developed for **AI312 – Computational Intelligence** at the Faculty of Computers and Information Technology, Innovation University.

This repository demonstrates the evolution of an Intrusion Detection System across three progressive stages:
1. **Task 1:** Rule-based **Mamdani Fuzzy Inference System (Fuzzy IDS)**.
2. **Task 2:** Metaheuristic **Threshold Optimization** using **GA, PSO, and ACO**.
3. **Task 3:** Data-driven **Artificial Neural Network (MLPClassifier)** trained and evaluated on the **NSL-KDD** benchmark dataset.

---

## Project Overview

Network security systems must accurately distinguish between normal traffic and malicious intrusions while minimizing false alarms. This project explores and compares three core paradigms of Computational Intelligence:

### Task 1: Mamdani Fuzzy Intrusion Detection System (Fuzzy IDS)
A knowledge-based Mamdani Fuzzy Logic Controller (FLC) that estimates a crisp **Threat Level** score ($0\text{–}100$) from two handcrafted network-activity metrics:
* **Input 1:** Failed Login Attempts per minute ($0\text{–}20$) — *Few, Moderate, Many*
* **Input 2:** Distinct Destination Ports contacted in 10 seconds ($0\text{–}100$) — *Low, Medium, High*
* **Output:** Threat Level ($0\text{–}100$) — *Normal, Low, Medium, High, Critical*
* **Inference & Defuzzification:** 10 IF–THEN rules (9 `AND` rules + 1 `OR` rule), Mamdani min/max inference, max aggregation, and comparative defuzzification (**COG/COA, COS, FOM, LOM, MOM**).

### Task 2: Metaheuristic Optimization of the Detection Threshold (GA, PSO, ACO)
Extends the Task 1 Fuzzy IDS without altering its membership functions or rule base. Instead, it optimizes the final binary classification threshold $T \in [0, 100]$ (where Threat Score $S \ge T \rightarrow \text{Attack}$) to maximize the **F1-score**:
* **Algorithms Implemented:**
  * **Genetic Algorithm (GA):** Tournament selection, blend crossover, Gaussian mutation, and elitism.
  * **Particle Swarm Optimization (PSO):** Inertia weight ($w = 0.72$), cognitive/social coefficients ($c_1 = c_2 = 1.49$).
  * **Ant Colony Optimization (ACO):** Discrete threshold grid ($0.0\text{–}100.0$, step $0.1$), pheromone evaporation ($\rho = 0.20$), and $5\%$ uniform exploration.
* **Dataset:** Reproducible 8,000-record synthetic dataset with overlapping normal/attack distributions ($70\%$ optimization split / $30\%$ held-out test split, `seed = 42`).

### Task 3: Artificial Neural Network (ANN) Intrusion Detection (NSL-KDD)
Transitions from a 2-input fuzzy controller to a data-driven **Multilayer Perceptron (`MLPClassifier`)** operating on **41 connection-level network features**:
* **Dataset:** Official **NSL-KDD** benchmark (`KDDTrain+.txt`: 125,973 records; `KDDTest+.txt`: 22,544 records) mapped to binary classification (`Normal = 0`, `Attack = 1`).
* **Leak-Free Preprocessing:** Scikit-learn `ColumnTransformer` applying `OneHotEncoder(handle_unknown="ignore")` to 3 categorical features (`protocol_type`, `service`, `flag`) and `StandardScaler()` to 38 numerical features, fitted strictly on `KDDTrain+`.
* **Architecture:** Two hidden layers `(64, 32)` with **ReLU** activations, **Adam** optimizer ($\text{lr} = 0.001$), L2 regularization ($\alpha = 0.0001$), mini-batch size `256`, and **early stopping** (`validation_fraction = 0.10`).

---

## Key Results Summary

### Task 2: Metaheuristic Threshold Optimization (Held-Out Synthetic Test Set)
| Algorithm | Best Threshold ($T^*$) | Optimization F1 | Test Accuracy | Test Precision | Test Recall | Test F1 | False-Alarm Rate |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **GA** | `25.041` | `0.8385` | `86.21%` | `82.84%` | `86.96%` | `0.8485` | `14.39%` |
| **PSO** | `25.035` | `0.8385` | `86.21%` | `82.84%` | `86.96%` | `0.8485` | `14.39%` |
| **ACO** | `25.500` | `0.8381` | `86.17%` | `82.89%` | `86.77%` | `0.8478` | `14.32%` |

### Task 3: ANN (`MLPClassifier`) on Independent `KDDTest+` Partition
| Metric | Value |
| :--- | :---: |
| **Test Accuracy** | `78.67%` |
| **Attack Precision** | `92.44%` |
| **Attack Recall** | `68.10%` |
| **Attack F1-Score** | `78.42%` |
| **ROC-AUC** | `89.25%` |
| **False-Alarm Rate (FAR)** | `7.36%` |
| **Training Iterations (Early Stopping)** | `26 / 60` |

---

## Getting Started

### Prerequisites
Make sure you have Python 3.9+ installed, then install the required dependencies:

```bash
pip install numpy pandas matplotlib scikit-learn
```

### Running the Tasks
1. **Task 1 (Fuzzy IDS):** Open and run the Task 1 Jupyter Notebook to visualize membership functions, rule firing strengths, aggregation, and defuzzification results.
2. **Task 2 (GA, PSO, ACO Optimization):** Run the Task 2 notebook or Python script:
   ```bash
   python optimize_fuzzy_ids.py --out outputs --seed 42
   ```
   *(Optional: pass a custom labeled CSV with `--csv your_data.csv` containing `failed_login_attempts`, `distinct_destination_ports`, and `label`.)*
3. **Task 3 (ANN on NSL-KDD):** Run the Task 3 notebook or script. It automatically downloads `KDDTrain+.txt` and `KDDTest+.txt`, trains the `MLPClassifier`, saves metrics/reports, and plots the confusion matrix and training loss curve.

---

## Project Team

* **Keyrollos Maged George** — `24030207`
* **Mark Amir Raymond** — `24030224`
* **Mohamed Elsayed Abo elmaaty** — `24030219`

**Course:** AI312 – Computational Intelligence  
**Institution:** Innovation University, Faculty of Computers and Information Technology  
**Academic Year:** 2026–2027##
