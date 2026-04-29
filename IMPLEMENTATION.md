# Implementation Proof

This repo focuses on interpretable computer vision: producing class-discriminative visual explanations for CNN predictions.

## Paper Concepts Mapped To Code

| Paper / concept | Where | What it proves |
| --- | --- | --- |
| Global average pooling CAM model | `AlexNet_GAP`, `VGG_GAP` in `cam_cifar10.ipynb` | Modifies CNN classifiers so class weights can be projected back onto feature maps. |
| Class activation map generation | `CAM` in `cam_cifar10.ipynb` | Computes heatmaps from model weights and convolutional activations. |
| Pretrained CNN reconstruction | `AlexNet`, `VGGnet`, `make_layers` in `grad_cam_pretrained.ipynb` | Rebuilds model structures compatible with pretrained weights. |
| Gradient capture | `GradCAM.save_gradient` and `feature.register_hook` | Hooks gradients from target convolutional features during backpropagation. |
| Grad-CAM heatmap weighting | `GradCAM.gen_CAM` | Pools gradients into channel weights, combines activations, applies ReLU, resizes, and normalizes the map. |
| Guided backpropagation | `GBackprop` | Adds gradient-based visualization for sharper saliency evidence. |

## Reviewer Notes

- The strongest implementation proof is `GradCAM.gen_CAM`, because it expresses the Grad-CAM algorithm step by step rather than calling an interpretability library.
- The notebook keeps visual heatmap outputs, which makes the implementation reviewable at a glance.
- This project is useful for hackathon demos where users need to trust or debug AI predictions.
