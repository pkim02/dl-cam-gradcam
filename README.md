# CAM and Grad-CAM Visual Explanations

Portfolio project by `@pkim02`.

**Implementation proof:** see [IMPLEMENTATION.md](IMPLEMENTATION.md) for the CAM/Grad-CAM math-to-code mapping, gradient hook implementation, heatmap generation, and guided backprop evidence.

## Project Goal

A pair of interpretability notebooks implementing CAM and Grad-CAM to visualize class-discriminative image regions in convolutional networks.

## Notebooks

- `cam_cifar10.ipynb`: Class Activation Mapping on CIFAR-10
- `grad_cam_pretrained.ipynb`: Grad-CAM with Pretrained CNNs

## What I Implemented

- CAM workflow with CIFAR-10 classifiers and class activation maps.
- AlexNet and VGG-style model definitions compatible with pretrained weights.
- Grad-CAM gradient hook, channel weighting, ReLU filtering, and heatmap normalization.
- Visual comparison of model evidence across classes and architectures.

## Results

The notebooks preserve the heatmap outputs and final discussion about using CAM/Grad-CAM to inspect what regions drive model predictions.

The notebooks keep most executed outputs so reviewers can inspect the results directly on GitHub. Full reproduction may require downloading the referenced public datasets or pretrained weights.

## How To Run

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Open the notebook listed above and run cells in order. GPU is optional for review, but recommended for rerunning training-heavy experiments.

## Citations

- Learning Deep Features for Discriminative Localization: https://arxiv.org/abs/1512.04150
- Grad-CAM: Visual Explanations from Deep Networks via Gradient-based Localization: https://arxiv.org/abs/1610.02391
- ImageNet Classification with Deep Convolutional Neural Networks: https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks.pdf
- Very Deep Convolutional Networks for Large-Scale Image Recognition: https://arxiv.org/abs/1409.1556

## Copyright And Data Note

This repository contains a cleaned portfolio version of my own implementation work. Assignment prompts, submission metadata, personal identifiers, and course-provided local figures were removed. The MIT license applies only to the code and documentation in this repository. Papers, datasets, pretrained weights, and any third-party libraries or assets keep their original licenses and terms.
