# Towards the theory for mitigating gradient issues and dead neurons in deep learning through a modified Gaussian activation function

Official code repositories for the paper:

**Towards the theory for mitigating gradient issues and dead neurons in deep learning through a modified Gaussian activation function**

Linu Pinto, Savitha K N, Tinu John, Judy M.V

Linu Pinto, Tinu John Affiliation:
Department of Mathematics, Cochin University of Science & Technology, Cochin, India.

Judy M.V Affiliation:
Department of Computer Application, Cochin University of Science & Technology, Cochin, India.

## Overview

This repository implements R-Gaussian, a modified Gaussian activation function that dynamically adapts to pre activation values through a data driven modulation parameter C, without adding trainable parameters. The function maintains stable gradient propagation across deep layers, mitigating vanishing gradients, exploding gradients, and dead-neuron issues. Benchmarked against Sigmoid, ReLU, Swish, Adaptive Swish, Mish, GELU, SELU, Leaky ReLU, and tanh on Iris, Dry Bean, CIFAR-10, and UCI HAR datasets.

## Implementations

| Model | Description | Repository |
|-------|-------------|------------|
| FBGO-MLP-RGaussian | [one line] | [Code](https://github.com/Savithakn/FBGO-MLP-RGaussian) |
| MBGO-MLP-RGaussian | [one line] | [Code](https://github.com/Savithakn/MBGO-MLP-RGaussian) |
| RNN-MLP-RGaussian  | [one line] | [Code](https://github.com/Savithakn/RNN-MLP-RGaussian) |

## Citation 
```bibtex
@article{pinto2025towards,
  title={Towards the Theory for Mitigating Gradient Issues and Dead Neurons in Deep Learning through a Modified Gaussian Activation Function},
  author={Pinto, Linu and Savitha, K and John, Tinu and Judy, MV},
  journal={Neural Networks},
  pages={108353},
  year={2025},
  publisher={Elsevier},
  doi={10.1016/j.neunet.2025.108353}
}
```

