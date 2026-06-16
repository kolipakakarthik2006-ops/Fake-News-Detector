# Project Submission: FAKE NEWS DETECTOR

This repository contains the complete submission for the web development and data science internship. 

---

## 📋 Intern Details

> [!IMPORTANT]
> **Please fill in your specific details inside the brackets below before final submission:**
- **INTERN ID:** `[ENTER_YOUR_INTERN_ID]`
- **FULL NAME:** `[ENTER_YOUR_NAME]`
- **NO. OF WEEKS:** `[ENTER_YOUR_INTERN_DURATION_IN_WEEKS]`
- **PROJECT NAME:** FAKE NEWS DETECTOR
- **PROJECT SCOPE:** 
  Development of a web application that analyzes news articles for credibility using Natural Language Processing (NLP) text classification heuristics. Includes a **Data Science & Analytics Sandbox** containing dataset distributions, interactive confusion matrices, and ROC curves to demonstrate classifier model training and statistical evaluation principles.

---

## 📁 Repository Directory Structure

The project code is organized cleanly into modular folders as follows:

```
fake-news-detector/
│
├── index.html            # Main dashboard interface layout
├── styles.css            # Custom variable-based styling (glassmorphism UI)
│
├── js/
│   ├── main.js           # Core event handling and threshold state management
│   ├── detector.js       # NLP analysis engine (syllabification, sentiment, heuristics)
│   ├── dataset.js        # Positive/negative lexicons, domains, and 100-row mock dataset
│   └── dashboard.js      # Chart.js visualization wrappers for gauges, bars, and ROC curves
│
├── README.md             # This submission cover file
└── DOCUMENTATION.md      # Detailed system architecture & data science methodology
```

---

## ⚙️ How to Run Locally

Since this is a client-side application utilizing vanilla HTML/CSS/JS modules, there are **no compile or build steps required**:
1. Open the project root folder.
2. Double-click [index.html](file:///c:/Users/karthik/OneDrive/Desktop/fake%20news%20detector/index.html) to run it immediately in your default browser (Chrome, Edge, Firefox, or Safari).
3. Alternatively, you can serve it using a lightweight local web server:
   - With Python installed: `python -m http.server 8000`
   - With Node.js installed: `npx serve .`

---

## 🔍 Core Features Built

### 1. Linguistic Detection Engine (NLP)
Pasting any news article body immediately computes:
- **Readability Index**: Flesch Reading Ease algorithm based on average sentence lengths and word syllable counts.
- **Sensationalism Factor**: Density scanner tracking clickbait words, exclamation marks, and excessive ALL CAPS capitalization.
- **Sentiment Profiling**: Lexicon-matching of polarized positive and negative words to identify biased editorial tone.
- **Source Authority**: Checks the host domain against databases of trusted vs flagged untrusted portals.

### 2. Data Science Sandbox
- **Model Threshold Control**: Real-time slider adjusting classification threshold ($T$) from $0.05$ to $0.95$.
- **Dynamic Confusion Matrix**: Counts True Positives, False Positives, False Negatives, and True Negatives directly as the slider moves.
- **ROC Curve Plot**: Plots the True Positive Rate against the False Positive Rate, showing exactly how the active threshold positions on the model's trade-off curve.
- **Topic Distributions**: Renders category-wise distribution of the training dataset.
- **Raw Database View**: Lists rows from the training corpus with headline, category, features, predicted scores, and labels.

---

## 📄 Documentation & Assets

- **Technical Guide**: Comprehensive explanation of pre-processing, scoring formulas, and evaluation metrics is located in [DOCUMENTATION.md](file:///c:/Users/karthik/OneDrive/Desktop/fake%20news%20detector/DOCUMENTATION.md).
- **Project Screenshots**: Reference screenshots demonstrating the running application are linked directly in the documentation.
