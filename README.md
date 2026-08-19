# Rice Image Classification with CNNs

This project compares six convolutional neural network (CNN) architectures for classifying rice-grain images into five varieties: Arborio, Basmati, Ipsala, Jasmine, and Karacadag.

## Highlights

- Trained and evaluated six CNNs built from scratch; no pretrained weights were used.
- Used the [Rice Image Dataset](https://www.kaggle.com/datasets/muratkokludataset/rice-image-dataset): 75,000 RGB images across five balanced classes.
- Applied a reproducible 75% / 20% / 5% train, test, and validation split.
- Compared accuracy, loss, validation stability, and parameter count to assess the accuracy-efficiency trade-off.

## Results

| Model | Parameters | Test accuracy | Test loss | Notes |
| --- | ---: | ---: | ---: | --- |
| Base CNN | 5,765 | 96.49% | 0.1170 | Lightweight baseline |
| Model 2 | 37,605 | 99.56% | 0.0129 | Best efficiency-to-accuracy trade-off |
| Model 3 | 38,117 | 41.26% | 6.0066 | Batch normalization experiment; unstable validation |
| Model 4 | 38,117 | 72.42% | 1.3469 | Lower learning-rate experiment |
| Model 5 | 38,117 | 84.45% | 0.5827 | Dropout experiment |
| VGG-inspired CNN | 304,165 | **99.64%** | **0.0108** | Best test accuracy |

The full experiment log is available in [model_results.csv](model_results.csv).

## Repository structure

```text
.
├── rice-classify-tensorflow.ipynb  # Data preparation, training, and evaluation
├── model_results.csv               # Metrics for all six architectures
├── requirements.txt                # Python dependencies
└── .gitignore
```

## Getting started

1. Download the dataset from Kaggle and add it locally; do not commit the images to Git.
2. Create and activate a virtual environment.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Update `data_path` in the notebook to your local `Rice_Image_Dataset` directory, then run the notebook.

The notebook was originally run in Kaggle. Its first data-path cells point to `/kaggle/input`; changing them to a local path is the only required environment-specific step.

## Tech stack

Python, TensorFlow/Keras, NumPy, Pandas, Matplotlib, Seaborn, scikit-learn, and Pillow.

## Author

Mahsa Shadi — [GitHub](https://github.com/Mahsa-Shadi) · [LinkedIn](https://www.linkedin.com/in/mahsa-shadi-061677380/)
