# BBB Permeability Prediction using GCN

## About the Project
This project uses a Graph Convolutional Network (GCN) to predict whether a molecule can cross the Blood–Brain Barrier (BBB).

The model is developed using the B3DB dataset and molecular structures represented as graphs.

## Dataset
- Dataset: B3DB
- Total molecules: 7,802
- BBB+ = 1 (Permeable)
- BBB− = 0 (Non-permeable)

Dataset: https://github.com/theochem/B3DB

## Methodology
1. Preprocessed molecular SMILES using RDKit.
2. Converted molecules into graphs.
3. Extracted atom-level features.
4. Split the dataset using molecular scaffolds.
5. Trained a Graph Convolutional Network.
6. Evaluated the model on the test dataset.

## Model Performance

| Metric | Score |
|---|---:|
| Accuracy | 86.27% |
| Precision | 92.96% |
| Recall | 87.26% |
| F1-Score | 90.02% |
| ROC-AUC | 93.21% |

## Technologies Used
- Python
- RDKit
- PyTorch
- PyTorch Geometric
- Pandas
- Scikit-learn
- Matplotlib

## Project Structure
```text
BBB-GCN/
│
├── data/
├── notebooks/
├── models/
├── results/
├── requirements.txt
└── README.md
```

## Future Work
- Model optimization
- Comparison with existing approaches
- Validation using independent datasets
- Exploring other graph neural network architectures

## Reference
B3DB Research Paper: https://doi.org/10.1038/s41597-021-01069-5

**Note:** This project is developed for academic and research purposes.
