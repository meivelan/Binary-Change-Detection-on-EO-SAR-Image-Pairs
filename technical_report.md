







<!-- # Binary Change Detection on EO-SAR Image Pairs
## Abstract
Given the co-registered pre-event(EO) and post-event(SAR) image pairs, I built a Unet based model with dice and focal loss to detect pixel level change(Image segmentation).

## Literature Survey


## Methodolgy
Design Choices:
- removed invalid files - focused only on images with changes.
- feature engineering - added a extra feature as difference between co-registered pixels.
- augmentation - Rotation, resize, vertical flip, horizontal flip, normalize
- model - Unet
- loss function - combined Dice and Focal Loss.

### Pre-processing
- computed statistics
- found corrupted files
- removed invalid files
- Feature engineering
- augmentation

### Training:
training strategy:
strategy 1: train with T4 GPU
since initially, I cannot buy google colab's A100 GPU,
I stuck on T4 GPU, took more than 1 and half hours, before even a epoch ends, the colab will disconnects its runtime due to restricted 1 hour 20 minutes runtime per session.
then moved on to next strategy

strategy 2: train an epoch only with a subset.
this time around, still T4 GPU, trained only on randomly selected 35% of training examples. to reduce epoch time, it did reduced the time, but with a cost of performance performed literally F1=1e-3.
then tried with higher learning rate, smaller image sizes(1024x1024 -> 512x512 -> 256x256).

strategy 3:
got access to A100 GPU
trained with different parameters with Unet

loss - dice and focal loss for adressing class imbalance

## Results
### checkpoints_resnet50_1024px_bs16_v2
![best_confusion_matrix.png](/mnt/extra/projects/galaxeye_assessment/checkpoints_resnet50_1024px_bs16_v2/best_confusion_matrix.png)
training curves and so on
 five prediction examples covering both success cases and failure cases
 also for tests
![]
similarly for 
## Future Work
may be can try dig deeper into understand data more and come with creative ways for feature engineering and augmentation data specific design choices

## Conclusion
Everything was felt fine until i saw the scores, i thought i was on a right track but couldnt make it -->