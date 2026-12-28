# ECE-57000

## About This Project

This project began as an original implementation for the ECE-57000 class @ Purdue. It is being developed and refined beyond the original course submission, with plans to improve the training, evaluation, and deployment workflow.

## Project Description [Incomplete work]

This project explores trash detection and segmentation in real-world images. It uses the a collection of litter images in different settings. TACO provides manually labeled images and segmentation annotations in COCO format for training and evaluating waste-object detection models.

The notebook is intended to set up model training and evaluation and produce bounding boxes and segmentation masks for trash objects. A deployable version, located in the “runs” section near the end of the notebook, is intended to load pretrained weights and accept images or videos so that detections can be displayed on images or a live feed.

## Dataset

[TACO: Trash Annotations in Context](http://tacodataset.org/) is used to train and evaluate the trash detection model. It contains annotated images of litter in natural and urban environments and represents a variety of object categories.

## Training

The current implementation is incomplete. Training and evaluation are set up for both stages, and training can be started by running the notebook cells sequentially.