# UNet-Image-SuperResolution
## Image Super-Resolution using U-Net

This project demonstrates how to build and train a U-Net model for image super-resolution using deep learning. The objective is to convert low-resolution images of size 64x64 into high-resolution images of size 128x128 while preserving important visual details.

The project uses the CelebA dataset and showcases how encoder-decoder architectures with skip connections can effectively capture both local textures and global structures in images.

---

## Project Overview

Image super-resolution is a fundamental problem in computer vision with applications in photography, medical imaging, satellite imagery, and video enhancement. In this project, a U-Net based model is trained to learn a mapping between low-resolution and high-resolution images.

Key highlights of the project include:
- Use of a U-Net architecture for image reconstruction
- Training on the CelebA face dataset
- Visual comparison of generated images during training
- Quantitative evaluation using Mean Absolute Error loss

---

## Dataset

- **CelebA Dataset**
- Low-resolution images resized to 64x64
- High-resolution target images resized to 128x128

The dataset provides a large and diverse set of facial images, making it suitable for learning detailed image upscaling patterns.

---

## Model Architecture

The model is based on the U-Net architecture, which consists of:
- An encoder that progressively downsamples the input image to capture high-level features
- A decoder that upsamples the feature maps to reconstruct the high-resolution image
- Skip connections that transfer spatial information from the encoder to the decoder

This structure helps the model preserve fine-grained details during upscaling.

---

## Training Details

- Input size: 64x64 images
- Output size: 128x128 images
- Loss function: Mean Absolute Error (MAE)
- Optimizer: Adam
- Framework: TensorFlow and Keras

During training, the MAE loss consistently decreases, indicating that the model is learning to generate higher-quality images.

---

## Results

- Progressive improvement in reconstructed image quality across epochs
- Generated sample images provide visual evidence of learning
- The model successfully produces sharper and more detailed images compared to the low-resolution inputs

---

## Future Improvements

Potential enhancements to further improve model performance include:
- Using perceptual loss functions for better visual quality
- Training on larger and more diverse datasets
- Implementing GAN-based super-resolution models such as SRGAN
- Performing extensive hyperparameter tuning
- Evaluating results using metrics like PSNR and SSIM

---

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib

---

## Conclusion

This project demonstrates the effectiveness of U-Net architectures for image super-resolution tasks. It serves as a solid foundation for exploring more advanced techniques in image enhancement and generative modeling.


