# Supply Chain Review Sentiment with Multi-task BERT

Code and data from my MSc Business Analytics dissertation at Aston University (2024), *Enhancing Supply Chain Performance Based on Customer Reviews using Blockchain Integrated Sentiment Analysis*.

The model reads one sentence of a customer review and predicts two things at once. The first is the sentiment (positive, neutral, negative). The second is the supply chain component the sentence is about (retailer, warehouse, supplier). One shared `bert-base-uncased` encoder feeds two linear heads, one per task.

## Result reported in the dissertation

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| BERT, multi-task | 92.09% | 92.75% | 92.09% | 92.16% |

Weighted metrics on the held-out test split. LSTM, RoBERTa, DistilBERT and classical models (SVM, Random Forest, KNN, Naive Bayes, Logistic Regression) were run as baselines.

The notebooks were saved from Google Colab without their outputs, so the figures above come from the dissertation report. A rerun will land close to them but not on them exactly, because the split is random and unseeded.

## Repository

```
notebooks/
  00_labelling_eda_classical_ml.ipynb  labelling, augmentation, EDA, classical baselines, grid search
  01_bert_multitask.ipynb              final model (bert-base-uncased, two heads)
  02_roberta_multitask.ipynb           RoBERTa baseline
  03_distilbert_multitask.ipynb        DistilBERT baseline
data/
  reviews_labelled.xlsx                1,490 review sentences with weak labels
  reviews_augmented.xlsx               3,618 rows after WordNet synonym augmentation and class balancing
  reviews_augmented2.xlsx              same rows, label column renamed to component (used by 01)
```

## Pipeline

1. Amazon reviews of a smart bulb were split into sentences.
2. Each sentence got a weak sentiment label from TextBlob polarity and a component label from TF-IDF cosine similarity against keyword lists for each component.
3. Minority sentiment and component pairs were oversampled with `nlpaug` WordNet synonym replacement until every pair matched the largest one.
4. The augmented set was split 70/15/15 and the multi-task model was fine-tuned for 4 epochs, batch size 16, max length 126.

## Running it

Open a notebook in Google Colab with a GPU runtime and point `file_path` at the matching file in `data/`. In `01_bert_multitask.ipynb`, either load `reviews_augmented.xlsx` or rename the `component` column to `category` first, since the call at the bottom expects `category`.

## Known limitations

I would design these parts differently today.

- **Weak labels.** The labels come from TextBlob and keyword similarity, not from human annotation. The model learns to reproduce those rules, so the 92% measures agreement with them, not with human judgement.
- **Augmentation before the split.** Synonym copies were made before the 70/15/15 split in `01`, so a sentence and its paraphrase can sit on both sides of it. That inflates test scores. Augmenting only the training fold would remove the leak.
- **One product, one source.** Every review is for the same smart bulb on Amazon, which limits how far the results generalise.

The blockchain half of the dissertation, a Streamlit simulation of how review signals move between supply chain parties, is in [supplyChainDissertation](https://github.com/nauvalZulfikar/supplyChainDissertation).
