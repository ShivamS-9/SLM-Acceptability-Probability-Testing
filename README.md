# SLM-Acceptability-Probability-Testing

## Hypothesis Testing: Relating Linguistic Acceptability to N-gram Language Model Probability

This project investigates the relationship between human sentence acceptability judgments and probabilistic scores derived from Small Language Models (SLMs), specifically N-gram models. It aims to test the hypothesis that sentence acceptability is monotonically increasing in the log-probability of the sentence under the language model.

The study is based on the theoretical framework presented in the paper: *Grammaticality, Acceptability, and Probability: A Probabilistic View of Linguistic Knowledge*.

---

## Methodology & Datasets

### Language Models (SLMs)
Unigram, Bigram, and Trigram language models were trained on the **Brown Corpus** using the **SRILM toolkit** with **Kneser-Ney interpolation** for smoothing.

### Datasets Used
* **BNC Acceptability Dataset**: Contains English sentences with human-annotated acceptability ratings.
* **Brown Corpus**: Used for training and testing the N-gram language models.

### Key Scores Computed
For each sentence, the following scores were calculated under the trained models:
1.  **Total Log-Probability**: $\log P_{model}(w_{1:n})$
2.  **Average Per-Word Log-Probability**: $\frac{1}{n} \log P_{model}(w_{1:n})$
3.  **Syntactic Log-Odds Ratio (SLOR)**:
    $$SLOR_{model}(s) = \log P_{model}(w_{1:n}) - \log P_{unigram}(w_{1:n})$$

---

## Key Findings

### Acceptability & Correlation
| Metric | Best Performing Model | Score Type with Highest Correlation | Result Interpretation |
| :--- | :--- | :--- | :--- |
| **SLOR** | Trigram Model | N/A | Higher context (trigram) provides a better representation of linguistic acceptability. |
| **Spearman $\rho$** | Trigram Model | Average Per-Word Log-Probability | The trigram model scores showed the strongest alignment with human acceptability ratings. |

**Conclusion**: The average per-word log-probability computed by the **Trigram Model** is the strongest predictor of human acceptability judgments, confirming that incorporating more context improves prediction.

### Word Length Analysis & Efficiency

This section explores the relationship between word length, frequency, and information content, supporting the theory of efficient communication.

| Metric | Value | Interpretation |
| :--- | :--- | :--- |
| **Pearson's $\rho$ (Length vs. Freq)** | **-0.85** | Strong negative correlation: Shorter words are used more frequently. |
| **$R^2$ (Length ~ Frequency)** | $0.37$ | Frequency explains 37% of the variance in word length. |
| **$R^2$ (Length ~ Information Content)** | **$0.52$** | **Information Content** is a better predictor of word length than frequency, explaining 52% of the variance. |

**Shortest Words**: `a`, `i`, `an`, `in`, `on`, `to`. These are high-frequency function words, consistent with the principle of least effort.

**Conclusion: Word Length Optimization**: The strong negative correlation and the superior predictive power of Information Content support the hypothesis that **word lengths are optimized for efficient communication**, similar to the principle of Huffman coding, where frequently used (low-information) words are "compressed" into shorter forms.

---

## Installation and Usage

### Prerequisites
* Python 3.x
* Required Python libraries (`pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`, `scikit-learn`)
* The **SRILM toolkit** binaries (`ngram` and `ngram-count`) must be in the project directory or accessible via the environment path.

### Setup Instructions

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/your-username/SLM-Acceptability-Probability-Testing.git](https://github.com/ShivamS-9/SLM-Acceptability-Probability-Testing.git)
    cd SLM-Acceptability-Probability-Testing
    ```

2.  **Place Data/Tools:**
    * Ensure the `ngram` and `ngram-count` binaries are in the base directory.
    * Ensure the `bnc.csv` (acceptability data) and the Brown corpus data (`brown-train.txt`, `brown-test.txt`, etc.) are placed in the structure expected by the provided script (e.g., in a `/data` sub-directory).
    * *Note: The provided script assumes a specific file structure and uses `chmod +x` to make the binaries executable.*

3.  **Run the Analysis Script:**
    The core analysis is performed in the Python script.
    ```bash
    # Assuming your script is named analysis.py
    python analysis.py
    ```
    The script will:
    * Train the N-gram models.
    * Compute the required log-probabilities and SLOR scores.
    * Calculate Spearman and Pearson correlation coefficients.
    * Perform the linear regression analysis for word length prediction.
    * Generate and display the required plots (Length vs. Freq, Log-Log Plot, IC Plot).

---

## References

* *Grammaticality, Acceptability, and Probability: A Probabilistic View of Linguistic Knowledge*
* *Word lengths are optimized for efficient communication* by Steven T. Piantadosi, Harry Tily, and Edward Gibson.
