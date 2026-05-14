# Binary Change Detection on EO-SAR Image Pairs
Given a co-registered pre-event and post-event image pair (EO and SAR), produce a binary pixel-level change mask.

## Requirements:
**Major Requirments**
- albumentations==2.0.8
- rasterio==1.5.0
- segmentation_models_pytorch==0.5.0
- torch==2.10.0
- torchvision==0.25.0

## Environment setup
**setup**
- copy dataset into google drive

- install rasterio - advanced Geospacial data processing and segmentation_models_pytorch - for image segmentation specific architectured models and pre-trained components(i.e encoders)

**Environment**
1. Storage: google drive for persistent storage.
2. Compute: 
    - Initially, I used google colab with T4 GPU 16GB VRAM and 100GB Disk Space.
    - Then, used A100 GPU(colab pro) with 40GB VRAM and 100GB disk space.

*note: copy dataset from google drive to google colab's local storage before processing to reduce I/O bottleneck.*


## Dataset Structure
```
galaxeye_assessment
├── test
│           ├── diff
│           ├── post-event
│           ├── pre-event
│           ├── re_labelled-target
│           └── target
├── train
│           ├── diff
│           ├── post-event
│           ├── pre-event
│           ├── re_labelled-target
│           └── target
└── val
               ├── diff
               ├── post-event
               ├── pre-event
               ├── re_labelled-target
               └── target
```
## **Training**
to train,
- adjust configs in `CONFIG` cell
- set train dataset and val dataset path (which you can configure through `CONFIG` dictionary)to DataLoader
- and just run the cell which have `train` function

## Evaluation 
to evaluate,
- set test dataset path to DataLoader
- and again just run the cell which have `evaluate` function, it will fetch the best checkpoint to evaluate.

## Model Weights
- [checkpoints_resnet50_1024px_bs16_v2](https://drive.google.com/file/d/1NgQ7GE7IcqTBBXL98GHb4KTe2-b40d9g/view?usp=sharing)
- [checkpoints_resnet50_1024px_bs8_v2](https://drive.google.com/file/d/15ZebP0ZgogtXNsT3D6NSNpwWt83v-sws/view?usp=sharing)
- [checkpoints_efficientnet-b0_512px_bs8_v2](https://drive.google.com/file/d/1-GmBH-VOSXeqrCmEOYAWAoPOKrXGbvAH/view?usp=sharing)
- [checkpoints_efficientnet-b0_512px_bs8_v3](https://drive.google.com/file/d/1Tcm2RsldkcQtI_WWMxP_Cubk3awgsGtP/view?usp=sharing)
- [checkpoints_efficientnet-b0_512px_bs8_v4](https://drive.google.com/file/d/1z4HDLEhbyNwP_bAfCdtAJxKvHEmDrZPS/view?usp=sharing)

## Results
**val**
| model | F1 | IOU | Precision | Recall |
|-------|----|-----|-----------|--------|
| checkpoints_resnet50_1024px_bs16_v2 | 0.1960 | 0.1086 | 0.2454 | 0.1632 |
| checkpoints_resnet50_1024px_bs8_v2 | 0.0460 | 0.0235 | 0.0235 | 0.9699 |
| checkpoints_efficientnet-b0_512px_bs8_v2 | 0.4818 | 0.3173 | 0.3718 | 0.6842 |
| checkpoints_efficientnet-b0_512px_bs8_v3 | 0.4714 | 0.3084 | 0.3656 | 0.6636 |
| checkpoints_efficientnet-b0_512px_bs8_v4 | 0.5004 | 0.3337 | 0.4421 | 0.5764 |

**test**
| model | F1 | IOU | Precision | Recall |
|-------|----|-----|-----------|--------|
| checkpoints_resnet50_1024px_bs16_v2 | 0.0057 | 0.0028 | 0.0308 |  0.0031 |
| checkpoints_resnet50_1024px_bs8_v2 | 0.0169 | 0.0085 | 0.0085 | 0.9899 |
| checkpoints_efficientnet-b0_512px_bs8_v2 | 0.0344 | 0.0175 | 0.0328 | 0.0369 |
| checkpoints_efficientnet-b0_512px_bs8_v3 | 0.0107 | 0.0054 | 0.0067 | 0.0273 |
| checkpoints_efficientnet-b0_512px_bs8_v4 | 0.0025 | 0.0012 | 0.0016 | 0.0056 |



## Citation / References
- [rasterio](https://rasterio.readthedocs.io/en/stable/api/index.html)
- [segmentations model pytorch](https://segmentation-modelspytorch.readthedocs.io/en/latest/docs/api.html)
- [albumentations](https://albumentations.ai/docs/api-reference/)
- [imagenet](https://www.image-net.org/)
- [Getting Started with Medical Image Segmentation with Machine Learning](https://medium.com/@25benjaminli/getting-started-with-medical-image-segmentation-with-machine-learning-3d5f71be993a)
