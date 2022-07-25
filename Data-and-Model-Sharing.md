A page to look at work on data and model sharing

## Federated learning

Wikipedia provides a [useful overview](https://en.wikipedia.org/wiki/Federated_learning).  The idea is to run machine learning across a network of machines, but with the data staying local to the individual machines.  Thus avoiding issues around bringing data (which may have privacy/security issues) all together on one machine.

## Data sharing websites specific to AI

### Google Dataset Search

[Google Dataset Search](https://datasetsearch.research.google.com/) allows researchers to identify public datasets suitable for machine learning.

### Kaggle

Kaggle provides a [collection of datasets](https://www.kaggle.com/datasets) suitable for machine learning.

### Trove

[Microsoft Trove](https://www.microsoft.com/en-us/garage/profiles/trove/) was a smartphone app which allowed people to contribute to AI projects by submitting photos for payment that developers could then use to train machine learning models. The app is now retired.

### UCI Machine Learning Repository

The [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/index.php) is a collection of several hundred datasets suitable for machine learning and AI.

## Data anonymity and differential privacy

The problem with data anonymity is that when a database associates multiple factors with an individual, removing the individual's name is not sufficient. Cross-referencing the factors through other databases can usually allow the individual to be identified.  Yet training on multiple factors is valuable.

Differential privacy is an approach that allows data sharing, while preserving individual anonymity (see [Wikipedia summary](https://en.wikipedia.org/wiki/Differential_privacy)).  Information is shared about the patterns of groups within the dataset while withholding information about individuals in the dataset.

We quantify the amount of privacy of an individual loses when their data is present in the data. When this is known, we can reduce this loss of privacy to a level of our choice by adding a suitable amount of noise to the dataset.

## k-anonymity
[k-anonymity](https://en.wikipedia.org/wiki/K-anonymity). A simple way of getting at the "data anonymity" problem. An individual is "k-anonymous" if their data cannot be distinguished from (k-1) individuals in the dataset.

## l-diversity
[l-diversity](https://en.wikipedia.org/wiki/L-diversity). A technique that builds on k-anonymity, addressing some of it's weaknesses by addressing background knowledge attacks. 