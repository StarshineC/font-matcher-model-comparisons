# font-matcher-model-comparisons
For a CS470 Class
## Custom Models
I trained two logistic regression models to identify six fonts from images of individual letters and digits. Both models used the same images. The raw-pixel model used the brightness of all 4,096 pixels in each 64 × 64 image. The HOG model used 1,764 features that describe the directions of edges in different parts of the character.

### Dataset

I generated 1,116 grayscale images using Arial, Bookman Old Style, Century Gothic, Comic Sans MS, Courier New, and Times New Roman. I rendered each character at three font sizes and split the dataset into 756 training images, 180 validation images, and 180 test images. I kept the uppercase and lowercase versions of each letter and all three sizes together in one split. This let me test whether the models could recognize a font from characters they had never seen during training.

### Results

| Model | Validation accuracy | Test accuracy | Correct test predictions |
|---|---:|---:|---:|
| Raw-pixel logistic regression | 52.2% | 49.4% | 89 of 180 |
| HOG logistic regression | 40.6% | 52.8% | 95 of 180 |

The raw-pixel model scored higher on validation, while HOG recognized six more images on the final test. Both models had the most success with Courier New. HOG correctly identified 25 of its 30 test images, and the raw-pixel model identified 22.

![Test confusion matrices for the raw-pixel and HOG models](test_confusion_matrices.png)

Each row shows the actual font, and each column shows the predicted font. For example, the raw-pixel model labeled 9 of the 30 Century Gothic images as Arial. The HOG model labeled 9 of the 30 Arial images as Courier New.

### Limitation

Every image contained one character centered on a white background. We would need a separate evaluation to see how well these models recognize fonts in whole words, screenshots, or photos.

[View the notebook](font_baselines.ipynb) · [View the full test results](custom_model_test_results.csv)
