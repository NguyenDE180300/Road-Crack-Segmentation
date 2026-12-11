# Road Crack Segmentation

This repository contains notebook-based experiments for pixel-level road crack
segmentation. It compares encoder-decoder and transformer-based models, loss
functions, feature-fusion strategies, and attention modules.

## Models and experiments

- **DeepCrack:** baseline and modified implementations, including attention,
  combined-loss experiments, and backbone comparisons with VGG16, ResNet, and
  EfficientNet.
- **DeepLabV3-ResNet50:** a separate segmentation baseline.
- **Swin-UNet:** base and Tiny variants, with experiments using BCE, Dice,
  Focal, IoU, and combined losses.
- **iSwin-UNet:** an improved Swin-UNet line with skip-attention and loss
  variants.
- **UPerNet with a Swin encoder:** experiments with alternative upsampling
  methods.
- **LM-Net:** a prototype with multi-branch modules, feature-pyramid
  processing, and feature-fusion components.

The notebooks are research experiments rather than a packaged training
library. Their cells contain the model definitions, data-loading code,
training loops, evaluation, and visualizations.

## Repository layout

```text
DeepCrack/
  DeepCrack and DC-UNet experiments, attention variants, and DeepLabV3-ResNet50
LM_Net/
  LM-Net architecture and training experiments
SwinUNet/
  Base, Tiny, iSwin-UNet, and Swin-UPerNet experiments
```

## Dataset

The notebooks use the **UDTIRI-Crack** road-crack dataset. The dataset is not
included in this repository. Several notebooks expect a train/validation layout
with separate image and label directories, for example:

```text
UDTIRI-Crack Detection/
├── train/
│   ├── image/
│   └── label/
└── val/
    ├── image/
    └── label/
```

Some notebooks contain paths specific to Kaggle or a local Windows machine.
Update those paths to match your dataset location before running the cells.

## Running the experiments

Open the notebook for the model and loss variant you want to explore, then run
its cells in order. The notebooks use PyTorch and, depending on the experiment,
may also require `torchvision`, `transformers`, `timm`, `albumentations`,
OpenCV, Pillow, Matplotlib, and `tqdm`. Install the dependencies used by the
selected notebook in your environment.

Training settings and evaluation outputs are recorded in individual
notebooks. Results may not be directly comparable across notebooks because
they can use different image sizes, batch sizes, losses, data splits, and
training schedules.

## Notes

- The repository contains notebooks and a short project description; it does
  not provide a unified command-line training entry point or dependency lock
  file.
- Check each notebook's data paths, preprocessing, and configuration before
  training.
- Dataset files and trained model checkpoints are not included.
