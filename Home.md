# Frequently Asked Questions (FAQ)
## What is a difference between the classifier's output and the probability labels?

## Does imbalanced data affect output?

## Does ratio of an initial dataset for Reef/Snuba algorithm affect the probabilistic labels?
The probabilistic labels are calculated from a small portion (10% default, can be adjusted by ```-v``` option) of the datasets. We expect the bimodal distribution of disease level (healthy/early vs progressive), and test how this bimodality is affected by the ratio of the initial dataset. The bimodality was with low percentage of the initial datasets (10 \~ 50%), but disappeared when the ratio of the initial datasets were increased (70% \~). We noticed that the most of the probabilistic labels become 1 or 0 (similar with supervised learning), if we used high portion of the initial datasets. Therefore, we recommend that the ratio of the initial datasets should be set as **small percentage (10~50%)** for the weak supervision.
![](https://github.com/ytanaka-bio/scIDST/blob/main/Fig/Appendix3.png)

