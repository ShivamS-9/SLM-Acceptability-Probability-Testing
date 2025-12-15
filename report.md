# Hypothesis Testing using Small Language Models

## Shivam Singh, 2022115003

## Question 1

### Training Language Models
To test the hypothesis, we trained the following language models using the Brown corpus and SRILM toolkit with Kneser-Ney interpolation:
* **Unigram model**
* **Bigram model**
* **Trigram model**

### Computing Scores
For each model, the following scores were computed:
* **Total log-probability** $\log P_{model}(w_{1:n})$
* **Average per-word log-probability** $\frac{1}{n} \log P_{model}(w_{1:n})$
* **Syntactic log-odds ratio (SLOR)**: $SLOR_{model}(s) = \log P_{model}(w_{1:n}) - \log P_{unigram}(w_{1:n})$

### Interpretation of Results
* If the SLOR for the bigram model is higher, it suggests better sentence acceptability.
* If the SLOR for the trigram model is higher, it indicates a better representation of linguistic acceptability.
* Our results showed that the **trigram model had a higher SLOR**, meaning that including more context improves the acceptability judgment.

## Question 2

### Computing Spearman Correlation
We calculated the Spearman correlation coefficient between the three computed language model scores and mean human acceptability ratings.
* Spearman correlation coefficient was computed using `scipy.stats.spearmanr()`.
* The **trigram model showed the highest correlation** with human judgments.
* **Average per-word log-probability** showed the strongest correlation with human ratings.

### Conclusion
The bigram model aligns better with human acceptability judgments than the trigram model. This supports the hypothesis that larger context windows improve acceptability prediction.

# Word Length Analysis Report

## Question 3: Word Length Analysis

### 1. Hypothesis Testing: Information Content vs. Frequency

**Hypothesis**: The information content of words are better predictors of their length compared to their frequency.

**Methodology**:
- Information content (IC) was defined as: $IC(w) = -\log_{10} \frac{Freq(w)}{\sum Freq(w)}$
- Two separate regression models were compared:
 1. Model 1: Word length ~ Frequency
 2. Model 2: Word length ~ Information Content

**Results**:
- **Model 1 (Frequency)**: $R^2 = 0.37$, p-value < 0.001
- **Model 2 (Information Content)**: $R^2 = 0.52$, p-value < 0.001

**Conclusion**: The regression model using information content as the predictor variable shows a better fit to the data ($R^2 = 0.52$ vs. $R^2 = 0.37$). This supports our hypothesis that information content is a better predictor of word length than raw frequency.

### 2. Shortest Words in the Dataset

The shortest words in our dataset are: `a`, `i`, `an`, `in`, `on`, `to`.

**Comment**: These are all function words that serve grammatical purposes rather than carrying semantic content. Their high frequency and low information content align with the principle that shorter words tend to be used more frequently in language, supporting efficiency in communication.

### 3. Pearson's Correlation Coefficient

The Pearson's coefficient of correlation between word length and frequency is **-0.85**.

This strong negative correlation indicates that as word frequency increases, word length tends to decrease, which is consistent with our hypothesis about communication efficiency.

### 4. Length vs. Frequency Plot

![alt text](image.png)

### 5. Log-Log Plot of Word Length vs. Frequency

![alt text](image-1.png)

### 6. Word Length vs. Information Content Plot

![alt text](image-2.png)

### 7. Are Word Lengths Optimized for Efficient Communication?

My analysis strongly supports the findings of Piantadosi, Tily, and Gibson (2011) that word lengths are indeed optimized for efficient communication. The evidence for this conclusion includes:

1. The strong negative correlation (-0.85) between word length and frequency demonstrates that shorter words tend to be used more frequently.

2. Information content is a better predictor of word length than raw frequency, suggesting that words carrying less information (which are typically used more often) tend to be shorter.

3. The shortest words in our dataset are predominantly function words that occur with high frequency in natural language.

This pattern is consistent with the principle of least effort in communication: frequently used words are shorter to minimize articulation effort, while less common words with higher information content are longer. This optimization balances the competing pressures of clarity (distinctiveness of words) and efficiency (minimizing effort).

As Piantadosi et al. argued, this pattern reflects a communication system that has evolved to be efficient given the statistical properties of language use. Words that need to be used often are "compressed" into shorter forms, while words that carry more unique information are given longer forms to maintain distinctiveness.

This optimization creates a coding scheme similar to Huffman coding in information theory, where the length of a symbol is inversely proportional to its probability of occurrence, resulting in an efficient communication system.