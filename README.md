# Generating Synthetic Cup Images using GAN 

This repository contains implementations and experiments of different **Generative Adversarial Network (GAN)** strategies.  
Each approach is trained and evaluated on the same [dataset](https://www.kaggle.com/datasets/malikusman1221/cup-mug-dataset), with outputs including:  

- Generated sample images  
- Training curves (`Avg_Loss_D`, `Avg_Loss_G`)  
- Source code for each model  
- Documentation of methods  

---

### Implemented Strategies  

1. **Grayscale GAN**  
   - Standard GAN architecture applied to grayscale images.  

2. **RGB DCGAN**  
   - Deep Convolutional GAN for colored image generation.  

3. **DCGAN + Noise Injection**  
   - Adds controlled noise to stabilize training and improve diversity.  

4. **Feature Matching Only**  
   - Generator trained with **feature matching loss** instead of adversarial loss.  

5. **LPIPS Only**  
   - Uses **Learned Perceptual Image Patch Similarity (LPIPS)** as the main objective.  

6. **Feature Matching + LPIPS + Augmentations**  
   - Combined approach integrating **feature matching**, **perceptual similarity**, and **data augmentations** for robust image synthesis.  

