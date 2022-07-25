A page to look at matters around AI privacy, security and safety.
## Scientific Publications:
In this page several surveys are provided.
* [Security and Privacy for Artificial Intelligence: Opportunities and Challenges](https://arxiv.org/abs/2102.04661): 
This survey provides a framework for AI attack techniques and cyber defenses. The demonstration of how attack vectors would exploit vulnerabilities in AI models is explained. It also stresses the importance of understanding adversarial intentions and capabilities, especially current attacks against commercial applications, to design adaptive AI defenses.

* [Review of Artificial Intelligence Adversarial Attack
and Defense Technologies](https://mdpi-res.com/d_attachment/applsci/applsci-09-00909/article_deploy/applsci-09-00909.pdf) A review on adversarial attacks on AI systems and the (lack of) defenses against such attacks.


## Data anonymity and differential privacy

The problem with data anonymity is that when a database associates multiple factors with an individual, removing the individual's name is not sufficient. Cross-referencing the factors through other databases can usually allow the individual to be identified.  Yet training on multiple factors is valuable.

Differential privacy is an approach that allows data sharing, while preserving individual anonymity (see [Wikipedia summary](https://en.wikipedia.org/wiki/Differential_privacy)).  Information is shared about the patterns of groups within the dataset while withholding information about individuals in the dataset.

We quantify the amount of privacy of an individual loses when their data is present in the data. When this is known, we can reduce this loss of privacy to a level of our choice by adding a suitable amount of noise to the dataset.

## k-anonymity
[k-anonymity](https://en.wikipedia.org/wiki/K-anonymity). A simple way of getting at the "data anonymity" problem. An individual is "k-anonymous" if their data cannot be distinguished from (k-1) individuals in the dataset.

## l-diversity
[l-diversity](https://en.wikipedia.org/wiki/L-diversity). A technique that builds on k-anonymity, addressing some of it's weaknesses by addressing background knowledge attacks. 