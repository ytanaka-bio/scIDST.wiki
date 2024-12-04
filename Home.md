# Frequently Asked Questions (FAQ)
## 1. What is a difference between the classifier's output and the probability labels?
Reef/Snuba algorithm calculates the probabilistic labels by agreement and disagreement of decision trees that are iteratively generated and pruned to fit a small portion of datasets. Therefore, the output from Reef/Snuba is relatively rough to that from subsequent ANN classifier. In addition, although the decision tree is faster and applicable for various types of datasets, ANN is more suitable to model complex relationships. Therefore, we recommend using the output of ANN classifier rather than the probabilistic labels from Reef/Snuba for subsequent analysis.

![](https://github.com/ytanaka-bio/scIDST/blob/main/Fig/Appendix1.png)

Appendix 1. Comparison between Reef/Snuba outputs and outputs from subsequent ANN classifier.
## 2. Does imbalanced data affect output?
[Adams et al. 2024](https://pubmed.ncbi.nlm.nih.gov/38491288/) dataset contain 14 PD patients and 9 young and 8 aged healthy donors-derived scRNA-seq libraries. To test the effects of imbalanced data, we gradually remove PD samples (from 14 samples to 1 sample), and performed Reef/Snuba. We found that the probabilistic labels were dramatically decreased, when the number of patient-derived cells was less than 20% (removing more than half of PD samples). If the number of patient-derived cells is more than 20%, the probabilistic labels were very similar.

![](https://github.com/ytanaka-bio/scIDST/blob/main/Fig/Appendix2.png)

Appendix 2. Distribution of the probabilistic labels in PD patient-derived cells. The calculation of the probabilistic labels was performed by gradually removing PD samples in [Adams et al. 2024](https://pubmed.ncbi.nlm.nih.gov/38491288/) dataset. The percentage of PD patient-derived cells is shown by red line.

The dataset imbalance is one of the issue in the integrative analysis of single-cell data (Maan et al., 2024). If the dataset is skewed to specific class, we recommend under or oversampling the skewed class before running Reef/Snuba. For example, if patient-derived cells are less than 20%, please under or oversample cells from healthy donors or patients, respectively, and increase the ratio of the minority groups. This under and oversampling improves the performance of Reef/Snuba probabilistic label calculation.

![](https://github.com/ytanaka-bio/scIDST/blob/main/Fig/Appendix4.png)

Appendix 3. Improvement of the probabilistic label calculation by under and oversampling. Given dataset with less than 20% of patient-derived cells, the under or oversampling of cells from healthy donors or patients respectively improved the performance of probabilistic label calculation.

## 3. Does ratio of an initial dataset for Reef/Snuba algorithm affect the probabilistic labels?
The probabilistic labels are calculated from a small portion (10% default, can be adjusted by ```-v``` option) of the datasets. We expect the bimodal distribution of disease level (healthy/early vs progressive), and test how this bimodality is affected by the ratio of the initial dataset. The bimodality was with low percentage of the initial datasets (10 \~ 50%), but disappeared when the ratio of the initial datasets were increased (70% \~). We noticed that the most of the probabilistic labels become 1 or 0 (similar with supervised learning), if we used high portion of the initial datasets. Therefore, we recommend that the ratio of the initial datasets should be set as **small percentage (10~50%)** for the weak supervision.

![](https://github.com/ytanaka-bio/scIDST/blob/main/Fig/Appendix3.png)

Appendix 4. Comparison of Reef/Snuba outputs with different ratio of the initial datasets. The ratio was tested from 10% and 90%. Heatmap represents Person correlation of Reef/Snuba outputs. Histograms in the right panel represents 3 representative Reef/Snuba outputs.

## 4. How is batch effect correction?
By comparing the distribution of individual cells across different patient/donor samples, we demonstrated that the removal of the batch effect was comparable with that in Seurat dimension-reduced data. UMAP plots represent similar distribution of individual cells across patient/donor samples. These results indicate that the batch effect is trivial level in our autoencoder-based dimension-reduced data. Variational autoencoder (VAE) is an alternative dimensionality reduction method that is probabilistic mapping and less susceptible to overfitting than autoencoder. Like Seurat and autoencoder, the VAE-based dimension-reduced data displayed limited batch effect.

![](https://github.com/ytanaka-bio/scIDST/blob/main/Fig/Appendix5.png)

Appendix 5. Comparison of the batch effects by three dimension-reduced data: Seurat, autoencoder, and variational autoencoder (VAE). UMAP plots of individual cells from distinct patient/donor are shown.


## Reference
Please also see Supplemental Note in F. Wehbe, L. Adams, J. Babadoudou, S. Yuen, Y.-S. Kim and Y. Tanaka, Inferring Disease Progressive Stages in Single-Cell Transcriptomics Using Weakly-Supervised Deep Learning Approach, Genome Research (doi: 10.1101/gr.278812.123)
