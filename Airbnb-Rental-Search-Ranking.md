## Problem Statement
The system should sort homes from multiple properties in the search result so that the most likely booked homes appear on top.
* build a supervised ML classification model to predict booking likelihood. 

## Challenges
* latency: return top relevant rental results to users from thousands of possible matches within 200 ms.


## Metrics Design and Requirements
### Offline Metrics
* DCG
* NDCG

### Online Metrics
* Conversion rate and revenue lift: It measures number of bookings per number of search results per user session.

* conversion_rate = booking# / search results#

### Training
* Imbalance data and clear-cut session
* Train/validation data split: Split by time to mimic production traffic. 

### Inference
* Serving: Low latency (50ms - 100ms) for search ranking
* Under-predicting for new listings: 新帖子信息少，导致被model低估。

## Model Training
### Training data
In practice, we decide the length of training data by running multiple experiments. Each experiment will pick a certain time period to train data. We then compare model accuracy and training time across different experimentations.

### Model Architecture
<img airbnb_arch>

### Feature Engineering
* Geolocation of listing (latitude/longitude): Taking raw latitude and raw longitude features is very noisy to model as feature distribution is not smooth. One way is to take a log of distance from the center of the map for latitude and longitude separately.
* Guest favorite at city neighborhood: Use map grid as two dimensions grid and encode in such a way to reserve neighborhood locality with a query. For example, a user search for San Francisco should translate into a specific cell and be transformed before training/serving.


## High-level Design
<img airbnb_highlevel>

* Application Server receives the query and sends requests to the search service.
* Search service looks up indexing database and retrieves a list of rental candidates and sends candidates list to the ranking service.
* Ranking service uses a machine learning model to score each candidate.
* Search service receives candidates list with booking probability and uses the probability to sort candidates. It then returns a list of candidates to Application Server, which in turn, returns to users.

## Scale the Design
<img airbnb_scaled>

## Open Questions
* What are the cons of using listingID embedding as features? ListingIDs are limited with only millions of unique ids, plus each listing has a limited number of bookings per year, which might not be sufficient to train embedding.
* As we have thousands of new listings every day, how can we handle unseen listingIDs?
* Assuming there is a strong correlation between how long users spend on listing with booking likelihood, how would you redesign network architecture? Train multiple output networks for two outputs: view_time and booking.
* How often do you retrain models? Balance between online metrics and training time.

## Ref
[https://arxiv.org/pdf/1810.09591.pdf](#https://arxiv.org/pdf/1810.09591.pdf)



 