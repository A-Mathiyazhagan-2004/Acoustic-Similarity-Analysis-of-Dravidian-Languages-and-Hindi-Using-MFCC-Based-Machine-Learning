# Acoustic Similarity Analysis of Dravidian Languages and an Indo-Aryan Language (Hindi)

## Abstract

This project investigates whether acoustic speech features (MFCCs) can
capture measurable similarities and distinctions between four Dravidian
languages --- Tamil, Telugu, Kannada, Malayalam --- and one Indo-Aryan
language, Hindi.

Using supervised machine learning models trained on MFCC representations
of 5-second speech recordings, we analyze classification behavior and
inter-language confusion patterns to study acoustic proximity between
language groups.

------------------------------------------------------------------------

## Research Motivation

Language families are traditionally defined through historical and
structural linguistics. This study explores a computational perspective:

> Can acoustic speech features alone reflect measurable relationships
> between language families?

Rather than focusing only on classification accuracy, this work examines
confusion matrices and misclassification statistics to analyze relative
acoustic similarity.

------------------------------------------------------------------------

## Dataset

Source:\
Kaggle -- Audio Dataset with 10 Indian Languages\
https://www.kaggle.com/datasets/hbchaitanyabharadwaj/audio-dataset-with-10-indian-languages/data

### Dataset Characteristics

-   5-second audio clips\
-   Extracted from regional YouTube videos\
-   10 total Indian languages\
-   This study uses:
    -   Tamil\
    -   Telugu\
    -   Kannada\
    -   Malayalam\
    -   Hindi

**Disclaimer:**\
The dataset was created from publicly available sources and must not be
used for proprietary applications.

------------------------------------------------------------------------

## Feature Extraction

Only MFCC features were used.

-   40 MFCC coefficients\
-   Delta and Delta-Delta features\
-   Aggregated using mean and standard deviation per utterance\
-   Each audio sample converted into a fixed-length feature vector

MFCCs were selected because they approximate human auditory perception
and encode spectral-phonetic structure.

------------------------------------------------------------------------

## Models Used

-   Support Vector Machine (RBF kernel)\
-   Random Forest\
-   Multi-Layer Perceptron (MLP)\
-   AdaBoost

------------------------------------------------------------------------

## Evaluation Strategy

For each model:

-   Train/Test split\
-   Accuracy measurement\
-   Full classification report\
-   Confusion matrix visualization (heatmap)\
-   Per-language misclassification statistics

Confusion matrices are visualized to analyze cross-language prediction
behavior.

------------------------------------------------------------------------

## Results Overview

Across all four models:

-   Overall classification accuracy exceeded 96%\
-   SVM and MLP achieved approximately 99% accuracy\
-   Very low cross-language misclassification rates

### Observations

-   Each language is highly separable in MFCC feature space.\
-   Misclassifications occur, but at relatively small percentages.\
-   Cross-family confusion (Dravidian ↔ Hindi) remains low.\
-   Intra-Dravidian misclassifications are limited due to strong
    discriminability of MFCC features.

These results indicate that MFCC-based acoustic representations provide
sufficient discriminatory power to distinguish between these languages
with high reliability.

------------------------------------------------------------------------

## Interpretation

The high separability suggests:

-   Distinct phonetic-acoustic signatures exist for each language.\
-   MFCC features capture enough spectral structure to differentiate
    both intra-family and inter-family languages.

This project should therefore be interpreted as:

> A comparative acoustic analysis of Dravidian languages and Hindi using
> MFCC-based machine learning classification.

It does not claim strong acoustic overlap, but demonstrates measurable
structural separability within and across language families.

------------------------------------------------------------------------

## Academic Context

This project lies at the intersection of:

-   Speech Processing\
-   Computational Linguistics\
-   Phonetics\
-   Machine Learning\
-   Language Family Analysis

It provides an experimental ML-based perspective on language similarity
using acoustic evidence.

------------------------------------------------------------------------

## Author

Mathiyazhagan A\
Machine Learning & Speech Processing
