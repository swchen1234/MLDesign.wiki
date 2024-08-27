## Problem Statement
Build a machine learning model to predict if an ad will be clicked.

Ads request goes through a waterfall model where publishers try to sell their inventory through direct sales with high CPM (Cost Per Million). If it is unable to do so, the publishers pass the impression to other networks until it is sold.

<img ads_waterfall_model>

## Challenges
* Latency: Ads requests go through a waterfall model, therefore, recommendation latency for ML model needs to be fast.

* Overspent: If the ad serving model repeatedly serves the same ads, it might end up overspending the campaign budget and publishers lose money.

## Metrics Design and Requirements
### Offline Metrics
* NCE
* Calibration

### Online Metrics
Revenue Lift: The key decision is to balance between percentage traffic and the duration of the A/B testing phase.

### Training
* Imbalanced Data
* Retraining frequency
* Train/validation is partitioned by time

### Inference
* Serving: low latency(50ms ~ 100ms) for ad prediction

## Model
* Sampling:  The key here is to ensure that the validation dataset has the same distribution as the test data set. We also need to pay attention to how this sampling affects predictions.

* Post-processing: Apply calibration for model prediction.

* Model Architecture: DCNv2
<img ads_dcn>

## Calculation and Estimation 
### Assumptions
40k ads requests per second or 100 billion ads requests per month.
Each observation (record) has hundreds of features, and it takes 50 bytes to store.
### Data Size
* Data: historical ad clicks data includes (user, ads, click_or_not). With an estimated 1% CTR, it has 1 billion clicked ads. We can start with one month of data for training and validation. Within a month, we have 100*109*500100 * 10^{9} * 500 = 5*10135 * 10^{13} bytes or 50 TB. One way to make it more manageable is to downsample the data (i.e., keep only 1% to 10% or use one week of data for training data and use the next day for validation data).
* Scale: Support 100 million users.

## High-level Design
<img ads_high_level>

## Scale the Design
<img ads_high_level_scaled>




