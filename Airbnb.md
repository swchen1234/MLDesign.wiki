# Room Classification
## Goal
Design ML model to classify room data (image, text) is Bedroom/LivingRoom/Gym etc.

## Metrics
* Use common metrics in classification like precision, recall, accuracy and f1score.
* We assume the room type is not too imbalanced. We aim to have high precision (≥95%\geq 95\%).

## Features
都为image features
如Listing images, amenities images, image description, amenities and host description.

## Model
<img airbnb_resnet>
* Resnet50 + two more fc and a softmax activation in the end
* data: 
  - 1) third-party vendors to obtain high-quality label
  - 2) images captured by hosts
* training: 
  - fine-tunning: Keep the base ResNet50 model fixed and only retrain the added two layers using minimal data. It’s easy and leads to decent results.
  - Retrain the whole modified ResNet50 from scratch. It’s more difficult, but we can get better performance from the model.

## Improvements
* Leverage object detection model: use pretrained Faster R-CNN model to classify amenities within each room image.
* We can then use these insights to improve label quality.




