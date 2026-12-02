# RBIF 125 Week 5 README - PneumoniaMNIST: Binary Classification of Chest X-Rays

## Project Overview
This project develops a deep learning model using a Convolutional Neural Network (CNN) to classify chest X-ray images as either normal or pneumonia using the PneumoniaMNIST dataset from MedMNIST.

## Dataset
The PneumoniaMNIST dataset contains 5,856 grayscale chest X-ray images at a resolution of 28x28 pixels, divided into three predefined datasets:
- Training: 4,708 images
- Validation: 524 images
- Testing: 624 images

**Dataset source:** [MedMNIST](https://medmnist.com/)

**Original research:** Kermany et al. (2018), *Identifying medical diagnoses and treatable diseases by image-based deep learning*, Cell, 172(5), 1122–1131.e9.

## Technologies Used
- Python
- PyTorch
- MedMNIST
- Torchvision
- Scikit-learn
- Matplotlib
- Google Colab
- Git and GitHub

## Model Architecture
A CNN was developed using PyTorch with the following components:
- Two convolutional layers
- ReLU activation functions
- Max pooling layers
- Flattening layer
- Fully connected classification layer
- Dropout regularization
- Two output classes (normal and pneumonia)

## Model Training
The predefined training and validation splits were used for model development and hyperparameter tuning.
The model was trained using:
- Adam Optimizer with learning rate of 0.001
- CrossEntropyLoss function
- Batch size 0f 128
- 20 training epochs
- Hardware (designed for free-tier when available): Google Colab NVIDIA T4 GPU
	- Built to run on local CPU as well

## Model Evaluation
The final model was evaluated using the independent test dataset.

Evaluation metrics include:
- Accuracy
- Precision
- Recall (Sensitivity)
- F1 Score
- ROC-AUC
- Confusion Matrix

## Repository Structure
```text
RBIF125_Wk5/
├── First_RBIF125_Wk5.ipynb
├── README.md
└── .gitignore
```

## References

Daniel S. Kermany, Michael Goldbaum, et al., "Identifying medical diagnoses and treatable diseases by image-based deep learning," Cell, vol. 172, no. 5, pp. 1122 – 1131.e9, 2018.

Hill, S. T., Kuintzle, R., Teegarden, A., Merrill, E., 3rd, Danaee, P., & Hendrix, D. A. (2018). A deep recurrent neural network discovers complex biological rules to decipher RNA protein-coding potential. Nucleic acids research, 46(16), 8105–8113. https://doi.org/10.1093/nar/gky567

MedMNIST. https://medmnist.com/

Reza, M.H., Sibly, M.N.B., Rabbani, S.G. et al. A comprehensive review of convolutional neural networks: foundations, enhancements and applications. Neural Comput & Applic 38, 56 (2026). https://doi.org/10.1007/s00521-025-11827-w

Saboo, Y. S., Kapse, S., & Prasanna, P. (2023). Convolutional Neural Networks (CNNs) for Pneumonia Classification on Pediatric Chest Radiographs. Cureus, 15(8), e44130. https://doi.org/10.7759/cureus.44130

Schwessinger, R. (n.d.). Tutorial: Deep learning for genomics. GitHub. https://github.com/rschwess/tutorial_dl_for_genomics

Zhang, E. Y., Cheok, A. D., Pan, Z., Cai, J., & Yan, Y. (2023). From Turing to Transformers: A Comprehensive Review and Tutorial on the Evolution and Applications of Generative Transformer Models. Sci, 5(4), 46. https://doi.org/10.3390/sci5040046
