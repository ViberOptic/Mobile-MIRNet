# Mobile-MIRNet: Mobile-Friendly Low-Light Image Enhancement

This project is a modified implementation of the MIRNet-v2 architecture (Learning Enriched Features for Fast Image Restoration and Enhancement by Zamir et al., 2022). The original MIRNet-v2 architecture was designed to maintain high-resolution spatial details while combining contextual information from low resolutions. In this project, we modified MIRNet-v2 into MobileMIRNet, a variant that is significantly more lightweight, efficient, and optimized for compute-constrained devices (such as processing local CCTV footage) without sacrificing too much image restoration quality, particularly for Low-Light Image Enhancement tasks.

## Key Features & Modifications

This project retains the core structure of MIRNet (such as the Multi-scale Residual Block and Selective Kernel Feature Fusion), but with several significant architectural modifications:
- MobileNetV3 Components: Replaced standard convolution blocks with Inverted Residual Blocks inspired by MobileNetV3, complete with H-Swish activation and Squeeze-and-Excitation (SE) layers.
- Group Normalization: Replaced Batch Normalization with GroupNorm to maintain training stability on small batch sizes.
- Global Color Correction: Added a global computation path using AdaptiveAvgPool2d to predict lighting parameters (Scale and Shift). This serves as a curve adjustment for global color and exposure correction.
- Lightweight & Efficient: Produces a model with a parameter size of only about 1.53 Million and compute operations of approximately 6.65 GFLOPs.

## Dataset

This project was trained using the LoL (Low-Light) Dataset.
- Characteristics: Contains image pairs with low-light conditions (input) and normal lighting conditions (ground-truth).
- Data Split: 400 images for Training and 85 images for Validation.
- Augmentation: Random Crop (128x128 size), Random Horizontal Flip, and Random Vertical Flip.

## Model Architecture

This model consists of several main components:
- SKFF (Selective Kernel Feature Fusion): A dynamic feature aggregation module using a self-attention mechanism to combine features from various resolution scales (adopted from the original MIRNet concept).
- MRB (Multi-scale Residual Block): Consists of parallel streams with different resolutions. The modification in this project utilizes MobileNetV3 Blocks within each stream.
- RRG (Recursive Residual Group): A collection of several MRB blocks.
- Global Path: Extracts global features to manipulate the overall image exposure (Affine transformation).

## Training Details

- Loss Function: Charbonnier Loss (more robust to outliers compared to standard MSE/L2 Loss).
- Optimizer: AdamW with an initial learning rate of 2e-4 and weight decay of 1e-4 to prevent overfitting.
- Scheduler: CosineAnnealingWarmRestarts (Restarts every 20 epochs).
- Evaluation Metrics: PSNR (Peak Signal-to-Noise Ratio) and SSIM (Structural Similarity Index).
- Final Performance: After training for 100 epochs, the model achieved a Validation PSNR 21.25 dB and Validation SSIM 0.817.

## Usage (Inference)

An inference script has been specially prepared to process data from a local folder (e.g., dark CCTV screenshots or videos).

### Prerequisites

- Anaconda Navigator (Recommended for environment and package management)
- Python 3.10 or Latest
- PyTorch & Torchvision
- PIL (Pillow)
- Tqdm
- NumPy
- Matplotlib
- thop (for FLOPs calculation)

### Running Inference

You can use the trained model (best_mirnet.pth) to brighten your dark CCTV images by following these steps:
- Open Anaconda Navigator, launch your preferred environment (e.g., Jupyter Notebook or Spyder), and ensure your required packages are installed.
- Prepare a folder containing the dark CCTV images formatted as .jpg, .jpeg, .png, or .bmp.
- Run the inference script (based on Cell 8 in the project notebook).
- The script will automatically load the model's state_dict and clear residual keys from the profiler if any.
- The script will automatically pad the image resolution so it is divisible by 8.
- The script will process the image through MobileMIRNet.
- Finally, the script will save the result (enhanced image) to the output folder.

## References

- Zamir, S. W., Arora, A., Khan, S., Hayat, M., Khan, F. S., Yang, M.-H., & Shao, L. (2022). Learning Enriched Features for Fast Image Restoration and Enhancement. IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI).