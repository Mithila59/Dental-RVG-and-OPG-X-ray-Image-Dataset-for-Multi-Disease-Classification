A Multi-Disease Dental RVG & OPG X-ray Image Dataset for Detection and Classification Using Deep Learning


OVERVIEW

This repository contains a multi-disease dental X-ray image dataset developed for the detection and classification of five dental conditions using deep learning techniques.

The dataset includes dental Radiovisiography (RVG) and Orthopantomogram (OPG) images collected from a registered dental clinic/practitioner in Bangladesh with permission.

The dataset consists of five classes:

1. Caries
2. Impacted Teeth
3. Periapical Diseases
4. Periodontitis
5. Normal Teeth


DATASET DESCRIPTION

The dataset contains 126 original dental X-ray images distributed across five classes.

Class Distribution:

Caries: 21 images (RVG)
Impacted Teeth: 23 images (OPG)
Periapical Diseases: 23 images (RVG)
Periodontitis: 27 images (RVG)
Normal Teeth: 32 images (RVG)

Total Original Images: 126

Four classes contain RVG images, whereas the Impacted Teeth class contains OPG images.


DATA COLLECTION

The original dental X-ray images were collected between May 20 and July 3 from a registered dental chamber in Bangladesh with permission.

The images were organized into five categories according to their respective dental conditions.


IMAGE ANNOTATION

A subset of 100 original images was manually annotated for object detection.

- 20 images were selected from each class.
- Annotation was performed using MakeSense.ai.
- Each image contains one bounding box annotation.
- YOLO-format annotation files were generated.
- A corresponding CSV annotation file was also prepared.
- Images were resized and padded to 640 × 640 pixels.


DATA AUGMENTATION

Data augmentation was performed using Albumentations (version 2.0.8) to increase dataset diversity and support model training.

Twelve augmentation transformations were applied, including:

- Horizontal and vertical flipping
- Brightness and contrast adjustment
- CLAHE
- Rotation
- Gaussian blur and noise
- Gamma adjustment
- Shift, scale, and rotation
- Coarse dropout
- Sharpening
- Downscaling
- Elastic transformation

Each of the 100 annotated original images generated 25 augmented images.

Dataset Summary:

Original Annotated Images: 100
Augmented Images: 2,500
Total Images: 2,600

The final dataset contains 520 images per class.


DATASET SPLITTING

A group-aware splitting strategy was applied to prevent data leakage between training, validation, and testing sets.

Training Set: 1,820 images (70 groups)
Validation Set: 390 images (15 groups)
Testing Set: 390 images (15 groups)

Total: 2,600 images (100 groups)

Each class contributes 14 groups to training, 3 groups to validation, and 3 groups to testing.

All augmented versions originating from the same original image were kept within the same split to avoid data leakage.


CLASS LABELS

The following class IDs were used for YOLO annotation:

0 - Caries
1 - Impacted_Teeth
2 - Periapical_Diseases
3 - Periodontitis
4 - Normal_Teeth


REPOSITORY STRUCTURE

Dental-RVG-and-OPG-X-ray-Image-Dataset-for-Multi-Disease-Classification/

\|-- Caries/
\|-- Impacted Teeth/
\|-- Normal Teeth/
\|-- Periapical Diseases/
\|-- Periodontitis/
|
\|-- Validation_Documents/
|
\|-- Annotation_file.csv
\|-- dental_dataset_Class.csv
\|-- Mendeley_Data_URL.txt
\|-- README.md


DATA AVAILABILITY

The dataset is publicly available on GitHub and archived in Zenodo. The permanent DOI for the dataset is https://doi.org/10.5281/zenodo.25525194.

GitHub Repository:
[https://github.com/Mithila59/Dental-RVG-and-OPG-X-ray-Image-Dataset-for-Multi-Disease-Classification](https://github.com/Mithila59/Dental-RVG-and-OPG-X-ray-Image-Dataset-for-Multi-Disease-Classification)

Zenodo DOI: https://doi.org/10.5281/zenodo.25525194

Dataset Citation

Mithila, S. A., Joy, A. H., Billah, M. M., & Rabbany, G. (2026). A Multi-Disease Dental RVG & OPG X-ray Image Dataset for Detection and Classification Using Deep Learning (Version v1.0.0) [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.25525194


Research Dataset | Dental Image Processing | Deep Learning | RVG | OPG
