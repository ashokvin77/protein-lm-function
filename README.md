# Predicting Protein Function from Sequence

![Protein structure](figures/protein.png)

A protein is a chain of amino acids. That chain folds into a shape, and the shape decides what the protein does. In this project my question is: can a model read the raw sequence and predict its function, without ever seeing the shape?

The answer is yes. The trick is a protein language model. ESM2 is a transformer trained the way a large language model is trained. It turns each sequence into a point in vector space. A small neural network reads that vector and predicts which molecular functions the protein carries. On a held-out test set it reaches an auPRC of 0.618, roughly thirteen times better than guessing from class frequency, and twenty times better than a coin flip.


---

## The idea in one picture

The pipeline has three stages.

```
CAFA5 sequences --> ESM2-650M --> 1280-dim vector --> 3-layer MLP --> 278 functions
   
```

ESM2 stays frozen. It was pretrained on millions of protein sequences and already knows the grammar of proteins. I never touch its weights. I only train the small network that sits on top.

---

## What the data looks like

The raw data is the CAFA5 challenge set from Kaggle: sequences in FASTA, Gene Ontology function labels, and a taxonomy table. I kept only human proteins, only molecular-function labels, and only sequences between 50 and 1000 amino acids.

![Protein length distribution](figures/eda_protein_length.png)

*Protein lengths across the human set. The mass sits at the left; the tail is long but thin. The 50-1000 window keeps the bulk and discards the extremes.*

### Filtering the labels

A few terms are so common they carry no signal: "molecular_function" covers nearly every protein, "binding" most of them. I dropped the three most generic outright. On the other hand, I dropped terms appearing in fewer than 50 proteins. What survives is 278 functions, common enough to learn and specific enough to matter, in a matrix of one row per protein and one 0/1 column per function.

---

## Turning sequences into vectors

ESM2-650M maps each amino acid to a 1280-dimensional vector that captures its role in context, and I average across the sequence to get one vector per protein.

---

## The model

The classifier is small on purpose. Three linear layers, narrowing from 1280 to 640 to 320 to the 278 outputs, with ReLU activations and dropout of 0.3 between them.

```
1280 --> 640 --> 320 --> 278
        ReLU    ReLU
        drop    drop
```

The loss is binary cross-entropy applied to each of the 278 outputs independently. This is the right choice because a protein can have many functions at once. Each output answers its own yes-or-no question.


## What happened during training

Both loss curves drop together and stay close which means the model is not overfitting.

![Training curves](figures/training_curves.png)

*Left: training and validation loss fall together over 20 epochs. Right: the validation metrics. auPRC and precision climb steadily. Recall climbs more slowly. Accuracy and auROC sit near the top the whole time.*

The right panel tells the real story, and it needs reading with care.

Accuracy and auROC start high and barely move. On this problem they are misleading. Most labels are negative, since any given protein lacks most of the 278 functions. A model that mostly predicts "no" scores well on both. So I ignore them as headline numbers.

auPRC is the metric I trust. It only rewards the model for finding the rare "yes" cases, and it does not give credit for the easy "no" answers.

---

## How good is 0.618 (auPRC), really
| Metric | Coin flip | Proportional | My model |
|---|---|---|---|
| auPRC | 0.030 | 0.045 | **0.608** |
| auROC | 0.499 | 0.535 | **0.946** |
| precision | 0.028 | 0.092 | **0.586** |
| recall | 0.500 | 0.097 | **0.364** |
| accuracy | 0.499 | 0.949 | 0.980 |

*Per-protein averaged metrics on validation. The model beats proportional guessing by about thirteen times on auPRC and beats the coin flip by twenty.*

Notice the accuracy column. Proportional guessing scores 0.949 while learning nothing about any protein. That is exactly why accuracy is the wrong headline. The honest gap between the model and the baselines lives in auPRC, precision, and auROC.

![Top 20 functions vs baselines](figures/top20_auprc_vs_baselines.png)

*The 20 functions the model predicts best, each compared against both baselines. The green bars tower over the others across the board. The functions that score highest are mostly receptors, channels, kinases, and transporters, the kinds of proteins with strong, conserved sequence motifs.*


---

## The final test

The test set was untouched until the model was finalized. I evaluated it once.

| Split | auPRC | auROC | precision | recall |
|---|---|---|---|---|
| Validation | 0.608 | 0.946 | 0.586 | 0.364 |
| **Test** | **0.618** | **0.947** | **0.592** | **0.367** |

Test and validation land in the same range, so there is no overfitting. The headline figure is a test auPRC of 0.618 from a single run.


## Limitations and next steps

Exact-duplicate removal catches identical twin sequences but not close homologs. And the mean-pooled embedding discards sequence order; an attention-pooling layer over the token embeddings would keep some of it and likely lift recall. Also, I used human only not other species. Adding other species could surface more signal.

---


## Credits

Inspired by the second chapter, Learning the Language of Proteins of *Deep Learning for Biology* (O'Reilly). Data from the [CAFA5 protein function prediction challenge](https://www.kaggle.com/competitions/cafa-5-protein-function-prediction) on Kaggle. Embeddings from Meta AI's [ESM2](https://github.com/facebookresearch/esm).
