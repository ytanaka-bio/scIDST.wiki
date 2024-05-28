# Frequently Asked Questions (FAQ)
## What is a difference between the classifier's output and the probability labels?
Reef/Snuba algorithm calculates the probabilistic labels by agreement and disagreement of decision trees that are iteratively generated and pruned to fit a small portion of datasets. Therefore, the output from Reef/Snuba is relatively rough to that from subsequent ANN classifier. In addition, although the decision tree is faster and applicable for various types of datasets, ANN is more suitable to model complex relationships. Therefore, we recommend using the output of ANN classifier rather than the probabilistic labels from Reef/Snuba for subsequent analysis.

![](https://github.com/ytanaka-bio/scIDST/blob/main/Fig/Appendix1.png)

Appendix 1. Comparison between Reef/Snuba outputs and outputs from subsequent ANN classifier.
## Does imbalanced data affect output?
[Adams et al. 2024](https://pubmed.ncbi.nlm.nih.gov/38491288/) dataset contain 14 PD patients and 9 young and 8 aged healthy donors-derived scRNA-seq libraries. To test the effects of imbalanced data, we gradually remove PD samples (from 14 samples to 1 sample), and performed Reef/Snuba. We found that the probabilistic labels were dramatically decreased, when the number of patient-derived cells was less than 20% (removing more than half of PD samples). If the number of patient-derived cells is more than 20%, the probabilistic labels were very similar.

![](https://github.com/ytanaka-bio/scIDST/blob/main/Fig/Appendix2.png)

Appendix 2. Distribution of the probabilistic labels in PD patient-derived cells. The calculation of the probabilistic labels was performed by gradually removing PD samples in [Adams et al. 2024](https://pubmed.ncbi.nlm.nih.gov/38491288/) dataset. The percentage of PD patient-derived cells is shown by red line.
## Does ratio of an initial dataset for Reef/Snuba algorithm affect the probabilistic labels?
The probabilistic labels are calculated from a small portion (10% default, can be adjusted by ```-v``` option) of the datasets. We expect the bimodal distribution of disease level (healthy/early vs progressive), and test how this bimodality is affected by the ratio of the initial dataset. The bimodality was with low percentage of the initial datasets (10 \~ 50%), but disappeared when the ratio of the initial datasets were increased (70% \~). We noticed that the most of the probabilistic labels become 1 or 0 (similar with supervised learning), if we used high portion of the initial datasets. Therefore, we recommend that the ratio of the initial datasets should be set as **small percentage (10~50%)** for the weak supervision.

![](https://github.com/ytanaka-bio/scIDST/blob/main/Fig/Appendix3.png)

Appendix 3. Comparison of Reef/Snuba outputs with different ratio of the initial datasets. The ratio was tested from 10% and 90%. Heatmap represents Person correlation of Reef/Snuba outputs. Histograms in the right panel represents 3 representative Reef/Snuba outputs.
