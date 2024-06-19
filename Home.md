# Super-Resolution CNN Project

## Team Members
- Dhia El Hak Ben Aicha
- Karina Pikul
- Linus Reul
- Niclas Gregor

## Abstract
This project outlines our super-resolution project, detailing its significance, approach, and potential impact.

## Introduction
Super-resolution is a sophisticated technique that amplifies the resolution of an image, transforming a low-resolution input into a high-resolution output. This method finds extensive applications across a wide variety of fields, including medical imaging, satellite and aerial imagery, restoration of historical photographs, and mobile technology. Our project is centered around developing a deep learning model for super-resolution tasks using PyTorch.

## Importance and Interest
The importance of super-resolution lies in its ability to extract more information from low-resolution images, thereby improving visual quality, aiding better analysis, and enabling more accurate decision-making. This project presents an exciting opportunity to delve into cutting-edge research, contribute to the advancement of image processing techniques, and gain practical experience in implementing deep neural networks.

## Approach
### Data Collection and Preprocessing
We utilize datasets such as Urban100, DIV2K, and Flickr2k for training, validation, and testing. The preprocessing consists of transformations applied to the images, such as artificially degrading the image quality.

### Model Architecture
We design and implement a deep neural network architecture for super-resolution, based on the SRCNN model, using PyTorch.

### Training and Optimization
We train the model using Google TPUs available on Google Colab. The training involves experimenting with Pixel-Based losses like MSE, MAE, TV loss, and Network-Based losses like Perceptual, Texture, and Adversarial loss. We use the Adam optimizer for its bias correction advantages.

### Evaluation and Testing
The model is evaluated using the Structural Similarity Index Measure (SSIM), which calculates the “perceived” error by considering the image structure, mimicking the human visual perception system.

### Collaboration and Documentation
The project code is shared and managed on GitHub, following the Scrum methodology with regular sprints for collaboration and continuous improvement. Comprehensive user documentation is created to facilitate its use.

## Conclusion
Our project aims to explore and implement techniques in super-resolution using deep learning, focusing on practical applicability and performance optimization. By addressing the challenges associated with enhancing image resolution, we aspire to contribute to the advancement of computer vision technology and its diverse applications.
