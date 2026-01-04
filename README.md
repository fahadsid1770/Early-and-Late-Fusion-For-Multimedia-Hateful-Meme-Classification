# Integrating-Early-and-Late-Fusion-for-Multimodal-Hateful-Meme-Classification

This repository contains code for Multimodal Hateful Meme Classification using Early Fusion and Late Fusion techniques.

## Dataset
- **Dataset Name**: Facebook Hateful Meme Dataset
- **Dataset Link**: [Facebook Hateful Meme Dataset](https://www.kaggle.com/datasets/parthplc/facebook-hateful-meme-dataset/data)

## Overview
This project explores the application of Early Fusion and Late Fusion for Multimodal Hateful Meme Classification. It combines visual information from pretrained CNN models and textual information from pretrained BERT models to classify hateful memes.

### Early Fusion and Late Fusion in Multimodal Learning

#### Early Fusion:
Early Fusion, also known as feature-level fusion or data-level fusion, involves merging information from multiple modalities at an initial stage, creating a single unified representation that encompasses all modalities. In the context of multimodal hateful meme classification:

- **Explanation**: Early Fusion combines features extracted from different modalities (such as images and text) into a joint representation before passing it through the classification model.


#### Late Fusion:
Late Fusion, or decision-level fusion, involves integrating decisions or predictions made independently by models operating on distinct modalities at a later stage of the process.

- **Explanation**: Instead of combining features at the beginning, Late Fusion combines decisions or predictions made separately by models operating on each modality.



## Pretrained Models Used
### Pretrained CNN Models
- ResNet50
- ResNet152
- VGG19
- MobileNet V2
- MobileNet V3
- DenseNet121
- DenseNet201
### Pretrained BERT Model
- mBERT

## Requirements

- Python 3.x
- PyTorch
- Transformers
- Torchvision
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- Scikit-learn
- Pillow
- tqdm

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/Early-and-Late-Fusion-for-Multimodal-Hateful-Meme-Classification.git
   cd Early-and-Late-Fusion-for-Multimodal-Hateful-Meme-Classification
   ```

2. Install the required packages:
   ```bash
   pip install torch torchvision transformers pandas numpy matplotlib seaborn nltk scikit-learn pillow tqdm
   ```

3. Download the dataset from [Facebook Hateful Meme Dataset](https://www.kaggle.com/datasets/parthplc/facebook-hateful-meme-dataset/data) and place it in the appropriate directory as specified in the notebooks.

## Usage

Each Jupyter notebook in this repository implements multimodal hateful meme classification using a specific combination of CNN model and fusion technique. To use:

1. Open the desired notebook in Jupyter Lab or Notebook.
2. Follow the instructions in the notebook cells to load the dataset, preprocess data, train the model, and evaluate performance.
3. Notebooks are designed to run on platforms like Kaggle or Google Colab with GPU support for faster training.

## Notebooks

The repository contains the following notebooks, each implementing early or late fusion with different CNN architectures:

- `hateful-meme-classification-using-densenet121-mbert-early-fusion.ipynb`: Early fusion using DenseNet121 and mBERT.
- `hateful-meme-classification-using-densenet121-mbert-late-fusion.ipynb`: Late fusion using DenseNet121 and mBERT.
- `hateful-meme-classification-using-densenet201-mbert-early-fusion.ipynb`: Early fusion using DenseNet201 and mBERT.
- `hateful-meme-classification-using-densenet201-mbert-late-fusion.ipynb`: Late fusion using DenseNet201 and mBERT.
- `hateful-meme-classification-using-mobilenet-v2-mbert-early-fusion.ipynb`: Early fusion using MobileNet V2 and mBERT.
- `hateful-meme-classification-using-mobilenet-v3-mbert-early-fusion.ipynb`: Early fusion using MobileNet V3 and mBERT.
- `hateful-meme-classification-using-mobilenetv2-mbert-late-fusion.ipynb`: Late fusion using MobileNet V2 and mBERT.
- `hateful-meme-classification-using-mobilenetv3-mbert-late-fusion.ipynb`: Late fusion using MobileNet V3 and mBERT.
- `hateful-meme-classification-using-resnet50-mbert-early-fusion.ipynb`: Early fusion using ResNet50 and mBERT.
- `hateful-meme-classification-using-resnet50-mbert-late-fusion.ipynb`: Late fusion using ResNet50 and mBERT.
- `hateful-meme-classification-using-resnet152-mbert-early-fusion.ipynb`: Early fusion using ResNet152 and mBERT.
- `hateful-meme-classification-using-resnet152-mbert-late-fusion.ipynb`: Late fusion using ResNet152 and mBERT.
- `hateful-meme-classification-using-vgg19-mbert-early-fusion.ipynb`: Early fusion using VGG19 and mBERT.
- `hateful-meme-classification-using-vgg19-mbert-late-fusion.ipynb`: Late fusion using VGG19 and mBERT.

Each notebook includes data preprocessing, model training, evaluation metrics, and visualization of results.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## References

- Facebook Hateful Meme Dataset: [Kaggle](https://www.kaggle.com/datasets/parthplc/facebook-hateful-meme-dataset/data)
- PyTorch Documentation: [pytorch.org](https://pytorch.org/)
- Transformers Library: [huggingface.co/transformers](https://huggingface.co/transformers/)
- Multimodal Learning Papers (add relevant citations if available)



