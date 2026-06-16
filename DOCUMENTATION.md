# Technical Documentation: FAKE NEWS DETECTOR

This documentation details the system architecture, mathematical formulas, data processing pipelines, and model evaluation metrics implemented in the **FAKE NEWS DETECTOR** website.

---

## 🛠️ 1. System Architecture & Flow

The application is structured as a client-side Single Page Application (SPA) utilizing modular JavaScript. The process flow from input text to visual dashboard representation follows a structured pipeline:

```mermaid
graph TD
    A[User Inputs: Headline, Text, Domain] --> B[NLP Pre-processing Engine]
    B --> C[Linguistic Feature Engineering]
    B --> D[Sentiment & Polarization Profiling]
    B --> E[Source Reputation Check]
    
    C --> F[Weighted Credibility Algorithm]
    D --> F
    E --> F
    
    F --> G[Reliability Score % & Verdict]
    G --> H[Chart.js Visualizations & Gauge Update]
    
    I[Data Science Simulator Slider] --> J[Compute Confusion Matrix on Mock Corpus]
    J --> K[Calculate Accuracy, Precision, Recall, F1]
    J --> L[Update active coordinates on ROC Curve Chart]
```

---

## 📊 2. Data Science & NLP Heuristics

### A. Data Cleaning & Tokenization
Before performing extraction, the input text is sanitized inside [detector.js](file:///c:/Users/karthik/OneDrive/Desktop/fake%20news%20detector/js/detector.js):
1. **Case Normalization**: All characters are converted to lowercase to match lexicons.
2. **Punctuation Stripping**: General punctuation (`.,/#!$%^&*;:{}=-_~()`) is stripped using regex, preserving spaces and sentence boundary marks (`.`, `!`, `?`) for structural calculations.
3. **Stop Word Filtering**: Common English grammatical articles and prepositions (e.g., *the, a, is, under, which*) are filtered out to extract lexical keywords.

### B. Feature Engineering & Formulation
The detector extracts five key linguistic features to assess reliability:

#### 1. Flesch Reading Ease Readability Index
Calculates the reading difficulty of the writing style. Fake news articles frequently use low-grade, sensationalized writing styles.
$$\text{Readability Score} = 206.835 - 1.015 \left( \frac{\text{Total Words}}{\text{Total Sentences}} \right) - 84.6 \left( \frac{\text{Total Syllables}}{\text{Total Words}} \right)$$
* *Syllable estimation is computed using vowel-sequence parsing with rules handling silent trailing characters.*

#### 2. Capitalization Ratio (ALL CAPS)
Measures the density of words written in all caps (ignoring single letters like "I"), which correlates with sensationalist writing.
$$\text{AllCaps Ratio} = \frac{\text{Count of All-Caps Words}}{\text{Total Words}}$$

#### 3. Punctuation Density (Sensational Exclamation)
Exclamation marks are heavily used in propaganda to provoke emotional responses.
$$\text{Exclamation Ratio} = \frac{\text{Count of Exclamation Marks}}{\text{Total Words}}$$

#### 4. Sensational Keywords Density
Matches tokens against a compiled dictionary of clickbait terms (e.g., *shocking*, *conspiracy*, *exposed*, *cabal*).
$$\text{Sensationalism Ratio} = \frac{\text{Count of Matched Sensational Words}}{\text{Total Tokens (Filtered)}}$$

#### 5. Sentiment Polarization
Analyzes positive vs negative emotional vocabulary to calculate bias. Factual news reports tend to maintain an objective, neutral emotional profile.
$$\text{Polarity} = \frac{\text{Positive Count} - \text{Negative Count}}{\text{Positive Count} + \text{Negative Count} + 1}$$
$$\text{Emotional Intensity} = \frac{\text{Positive Count} + \text{Negative Count}}{\text{Total Tokens}}$$

---

## 🔬 3. Machine Learning Simulator & Evaluation

The **Data Science Sandbox** evaluates predictions over a training corpus of 100 benchmark articles (`MOCK_DATASET`). By dragging the **Decision Threshold Slider** ($T$), the system maps predicted probabilities ($P$) into binary classes:
* **Labeled Fake**: If $P \ge T$
* **Labeled Real**: If $P < T$

### A. Confusion Matrix Coordinates
* **True Positive (TP)**: Actual class is Fake, predicted as Fake.
* **False Positive (FP)**: Actual class is Real, predicted as Fake (Type I Error / False Alarm).
* **True Negative (TN)**: Actual class is Real, predicted as Real.
* **False Negative (FN)**: Actual class is Fake, predicted as Real (Type II Error / Miss).

### B. Evaluation Metrics Formulas
$$\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}$$
$$\text{Precision} = \frac{TP}{TP + FP}$$
$$\text{Recall (Sensitivity)} = \frac{TP}{TP + FN}$$
$$F_1\text{-Score} = 2 \times \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$$

### C. ROC Curve Mechanics
The **Receiver Operating Characteristic (ROC)** curve plots:
- **Y-axis (True Positive Rate)**: $\text{TPR} = \text{Recall} = \frac{TP}{TP + FN}$
- **X-axis (False Positive Rate)**: $\text{FPR} = \frac{FP}{FP + TN}$
The slider dynamically highlights the coordinate $(\text{FPR}, \text{TPR})$ on the ROC curve. This visualizes the trade-off: **lowering $T$ catches more fake news (higher Recall) but increases false alarms (higher FPR)**.

---

## 📸 4. Project Validation Screenshots

Below are screenshots showing the application running successfully in the browser:

### 1. Dashboard Landing (Empty State)
Shows the clean, glassmorphic layout, inputs, file upload button, and navigation tabs.
![Dashboard Landing](assets/dashboard_empty.png)

### 2. Fake News Analysis (Mutant Space Rock Preset)
Shows a flagged fake news preset. The gauge shows **30% (High Risk)** in red, and the flagged clickbait keywords (such as *mutant*, *shocking*, *conspiracy*) are listed at the bottom.
![Fake News Results](assets/nasa_fake_results.png)

### 3. Credible News Analysis (exoplanet Atmospheric Water Preset)
Shows a verified credible news preset. The gauge shows **99% (Highly Credible)** in emerald green.
![Credible News Results](assets/credible_results.png)

### 4. Data Science Sandbox (Threshold = 0.70)
Demonstrates the metrics panel, confusion matrix grid, ROC curve, and raw database table view updating interactively.
![Sandbox Threshold 0.70](assets/sandbox_threshold_070.png)

### 5. Data Science Sandbox (Threshold = 0.30)
Shows the updated performance metrics when the decision threshold is lowered to 0.30.
![Sandbox Threshold 0.30](assets/sandbox_threshold_030.png)

### 6. Media Literacy & Resources Tab
Shows the guidelines for spotting fake news alongside Snopes, PolitiFact, and Reuters directory links.
![Media Literacy Resources](assets/media_literacy.png)
