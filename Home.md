# Project summary

Using genetic information from resistant bacteria, it is possible to model the characteristics that confer resistance to certain antibiotics. This information could be used to predict new potential resistant genes or sets of genes and take appropriate action. In this project, real data from a series of resistant bacteria identified in the laboratory will be used to build a machine learning model capable of predicting potential resistance genes (ARGS).

# Abstract

Antimicrobial resistance (AMR) is an increasingly common problem worldwide. The
uncontrolled use of antibiotics contributes to an accelerated increase in the
development of resistance and may provide pathogenic mechanisms to bacteria that
are initially commensal.

In recent years, it has become a priority problem to address, and different strategies
have been proposed to combat this problem. One of them is the development of
algorithms based on statistical methods, which could model the characteristics that
confer bacteria resistance to certain antibiotics.

This work aims to apply Machine Learning (ML) algorithms to predict new potentially
resistant bacteria. A set of 5425 _Salmonella enterica_, 770 _Campylobacter spp_. and 47
_Escherichia coli_ samples with known AMR profiles were used. DNA features such as
resistance genes or single nucleotide mutations were extracted from these samples and
used to train a Random Forest model. An accuracy of 0.8 and a F1 score of 0.91 for 9
different antibiotics was achieved. A good performance for a proof of concept but not
enough for clinical settings.
