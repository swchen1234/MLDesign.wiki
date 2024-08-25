# Estimate Time Arrival
<img Estimate Time Arrival>

## Scope/Requirements
* Latency: The model must return an ETA within a few milliseconds at most.
* Accuracy: The mean absolute error (MAE) must improve significantly over the incumbent XGBoost model.
* Generality: The model must provide ETA predictions globally across all of Uber’s lines of business such as mobility and delivery.

## Metrics
Asymmetric Huber Loss

## Features
* continuous features => quantile buckets
* categorical features => embedding
* location data => one of the **geospatial** embedding techniques:
  - exact indexing
  - feature hashing
  - multiple feature hashing

## Model
<uber_eta_details_arch>

## Overall System

### Real-time Serving High Level
<img uber_eta_realtime>
Uber consumers’ requests are routed through various services to the uRoute service.
The uRoute service serves as a front-end for all routing lookups.
It makes requests to the routing engine to produce route-lines and ETAs. It uses this ETA and other model features to make requests to the Michelangelo online prediction service to get predictions from the DeepETA model.

### Training pipeline
<img uber_eta_training>

## Ref
 https://medium.com/airbnb-engineering/widetext-a-multimodal-deep-
      
learning-framework-31ce2565880c↩
2. https://medium.com/airbnb-engineering/categorizing-listing-photos-at-
airbnb-f9483f3ab7e3↩
3. https://about.instagram.com/blog/engineering/designing-a-constrained-
exploration-system?ref=shareable↩
4. https://arxiv.org/pdf/1809.06481.pdf↩
5. http://www.shivanirao.info/uploads/3/1/2/8/31287481/cikm- cameryready.v1.pdf↩
6. https://arxiv.org/pdf/1910.09340.pdf↩
7. https://eng.uber.com/deepeta-how-uber-predicts-arrival-times/↩


