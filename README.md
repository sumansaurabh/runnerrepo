# Digits Dataset

This repository contains a digits classification dataset commonly used for machine learning and pattern recognition tasks.

## Dataset Structure

- **X.csv**: Feature data containing 64 features (8x8 pixel values) per sample representing handwritten digits
- **y.csv**: Target labels (0-9) corresponding to each digit image
- **v2_data/**: Version 2 dataset with additional data
  - **data.csv**: Combined dataset
  - **MLTable**: Metadata file

## Features

Each sample in X.csv contains 64 numerical values (0-16) representing the pixel intensity of an 8x8 grayscale image of a handwritten digit.

## Labels

The y.csv file contains the corresponding digit labels (0-9) for each sample in X.csv.

## Usage

This dataset can be used for:
- Digit classification
- Pattern recognition
- Machine learning model training
- Computer vision tasks

## Data Format

- CSV format with comma-separated values
- Features are normalized to range 0-16
- Each row represents one digit sample

## Version Information

- Main dataset: X.csv and y.csv
- Version 2 data available in v2_data directory

---

For README in other languages:
- [中文版 (Chinese)](README_zh.md)
- [हिंदी (Hindi)](README_hi.md)
