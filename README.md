# Generative Adversarial Networks (GANs) – Practical Work

## 📌 Project Overview
This repository contains the implementation and experiments of **Generative Adversarial Networks (GANs)** and their conditional extension (**cGANs**).

The objective is to understand the **principles of GANs**, their **adversarial training process**, and how conditioning improves stability and control over generated outputs.


## 🎯 Objectives
1. Implement and train a **Deep Convolutional GAN (DCGAN)**.
2. Explore the **adversarial training process** between Generator and Discriminator.
3. Experiment with **hyperparameters** such as:
   - Number of epochs
   - Generator/Discriminator capacity (ngf, ndf)
   - Latent vector size (nz)
   - Weight initialization
   - Dataset changes (MNIST, CIFAR-10, hand-drawn dataset)
4. Extend the model to **Conditional GANs (cGANs)**:
   - Conditioning on class labels (cDCGAN on MNIST).
   - Comparison with unconditional GANs.

## 🏗️ Methodology
- **GAN Principle**: 
  - The generator learns to map a noise vector `z` → fake image `x̃`.
  - The discriminator distinguishes real vs generated images.
- **Adversarial game**: Both models improve iteratively through a min-max optimization.
- **Conditional GAN**: Generator and discriminator both receive an additional input `y` (e.g., class label), enabling controlled generation.

## 🔬 Experiments
- Training GANs with different architectures and hyperparameters.
- Analysis of generator/discriminator loss curves.
- Effect of **epochs, architecture depth, latent vector size, and initialization**.
- Application to **CIFAR-10** and custom datasets.
- Demonstration of **cDCGAN** on MNIST: improved stability and condition-controlled outputs.

## 🖼️ Results
- GANs can progressively generate realistic digits with increasing epochs.
- Stability strongly depends on the balance between generator and discriminator.
- Conditional GANs (cGANs) produce **more distinct and controlled outputs** than unconditional GANs.
- Some limitations observed on more complex datasets (e.g., CIFAR-10).

## 🛠️ Technologies
- Python  
- PyTorch  
- Jupyter Notebook  

## 📂 Repository Structure
