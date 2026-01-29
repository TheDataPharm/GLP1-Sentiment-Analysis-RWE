# Real-World Evidence: Patient Sentiment Analysis of GLP-1 Agonists
**Author:** Omoyele Oluwatobiloba


## Objective
To analyze unstructured patient reviews using NLP to extract insights on tolerability and efficacy of GLP-1 receptor agonists.


## 🏥 Executive Summary
This project analyzes **3,033 real-world patient narratives** for GLP-1 Receptor Agonists (e.g., Ozempic, Saxenda, Victoza) to quantify the impact of adverse events on treatment satisfaction.

Unlike clinical trials which report *frequency* of side effects, this NLP analysis determines the *sentiment burden*—revealing which side effects actually drive patients to dislike the treatment.

## 📊 Key Findings
1.  **The "Nausea Tax":** Nausea is the most frequent complaint (**1,266 mentions**), yet maintains a neutral sentiment score (-0.06). Patients appear to view GI issues as an acceptable trade-off for efficacy.
2.  **The Silent Adherence Killer:** While rare (**52 mentions**), **Anxiety/Mood Changes** drove the lowest sentiment (-0.48), significantly worse than physical side effects. This suggests mental health adverse events are a higher risk factor for discontinuation than physical discomfort.
3.  **Indication Divergence:** Unsupervised Topic Modeling (LDA) successfully distinguished between:
    * **Diabetes Users:** Focused on "A1C", "Blood Sugar", and "Victoza".
    * **Obesity Users:** Focused on "Weight", "Eating", and "Saxenda".

## 🛠 Technical Approach
* **Data:** Filtered UCI Drug Review Dataset for GLP-1 class (Semaglutide, Liraglutide, etc.).
* **NLP Pipeline:**
    * Custom Spacy pipeline with "medical-grade" stopword removal (preserving negations like "not").
    * **Aspect-Based Sentiment Analysis (ABSA):** Mapping clinical terms to VADER sentiment scores.
    * **LDA Topic Modeling:** Unsupervised extraction of latent patient themes.

## 📈 Visualizations
![Impact of Side Effects](results/sentiment_by_ae.png)


## 👨‍⚕️ Author's Note
As a pharmacist, I applied domain knowledge to distinguish between "expected" side effects (nausea) and "severe" QoL impacts (anxiety), providing actionable intelligence for patient support programs.