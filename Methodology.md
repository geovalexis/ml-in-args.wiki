# Background

The final goal of this work is being able to predict potential AMR bacteria, so we will pay
special attention to some of state-of-the-art methods that allow the application of ML
techniques used in other related works.

<img width="625" alt="image" src="https://github.com/geovalexis/ml-in-args/assets/56429448/bb3b18be-910d-4ae9-b6b7-b02214fc2e8c">

ML methods for AMR prediction typically use supervised learning, where a set of data
with known labels (e.g., genome assemblies and their corresponding antimicrobial
susceptibility profiles) are used to train and test a predictive model. The goal is to learn
a set of rules or functions that can transform input genetic data (i.e., features) into output
predictions (i.e., labels) that are interpreted as phenotypes.

The type of genetic data we could use as input is very wide, from gene expression
profiles to metabolic pathways, but we will focus on the currently 3 most promising type
of genetic features: antibiotic resistance genes (ARGs), genetic variants and k-mers.

# Methods

The procedure will be divided in 3 main steps:

1. Data collection
2. Data cleaning and preparation
3. Model training and evaluation

As can be noticed, this workflow defines similar phases as the CRISP-DM methodology. Similarly, the process is not linear, as we will be iterating back and forth between the different steps. As we are discovering new insights about the data, we might need to go back to the data cleaning step in order to add more checks. The model training and evaluation step will also be done iteratively, as we will be trying different models and hyperparameters. 

To obtain a model capable of making such predictions, we will be using a supervised learning approach. This means that we will
need to train the model with a set of samples with known AMR profiles. This set of samples can be obtained from different sources, but we will be using NCBI's database.

<img width="826" alt="image" src="https://github.com/geovalexis/ml-in-args/assets/56429448/83c48e79-8a71-49c0-b318-a18ce2eefa5f">

The first step consists of retrieving the DNA samples, in our case, from NCBI. Then, we will proceed with the features extraction step, we will encode them and finally we will apply the typical Machine learning lifecycle. This step is only needed for the training process, as we will need to train the model with a set of samples with known AMR profiles. For the usage of the model, this step is not needed.