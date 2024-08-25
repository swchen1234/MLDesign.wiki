# YouTube Video Recommendations

## Problem Statement
* maximize users’ engagement
* recommend new types of content to users


## Metrics Design and Requirements 

### Metrics
* offline: precision, recall, ranking loss and logloss
* online: A/B testing, compare CTR, watch time and conversion rate

### Requirements
* Training: Ideally, we want to train several times during the day to capture temporal changes.
* Inference: 
  -  The latency must be under 200ms or ideally sub 100ms for 100 videos per user.
  - balance between exploration vs. exploitation

## Model Training

### Multistage Models
* candidate generation: based on user watch history and the type of videos the user has watched.
* ranking: optimize for the view likelihood (i.e., for videos having a high possibility of watching should be ranked high). It’s a natural fit for the logistic regression algorithm.

### Candidate Generation Model
* Start by selecting a period of data: last month, last six months, etc
* Features: Each user has a list of watches (videos, minutes_watched).
* model: 
  - Matrix Factorization: The purpose of candidate generation is to generate a ‘somewhat’ relevant content to users based on their watched history. The candidate list needs to be big enough to capture potential matches for the model to perform well with desired latency.
  - Collaborative algorithms because the inference time is fast.

### Ranking Model
For each candidate, the ranking model estimates the probability of that video being watched and sorts the video based on the probability.

* Training Data: User Watched History data
* Model: CDNv2 with a relu activation function at the hidden layer and sigmoid activation at the last layer. The loss function can be cross- entropy loss.

## Design
### Assumption
Assumptions
* For simplicity, we can make these assumptions Video views per month are 150 billion.
* 10% video watched are from recommendations, a total of 15 billion videos.
* On the homepage, users see 100 video recommendations.
* On average, a user watches 2 videos out of 100 video recommendations.
* If users do not click, or watch some video within a time window, (e.g., 10 minutes), then it is a missed recommendation.
* Total number of users are 1.3 billion.
* During one month, we collected 15 billion positive labels and 750 billion negative labels.
* Generally, we can assume for every data point we will collect hundreds of features. For simplicity, each row takes 500 bytes to store. In one month, we need 800 billion rows.
* Total data size: 500*800*109=4*1015500 * 800 * 10^9 = 4 * 10^{15} bytes = 4 Petabytes. To save costs we can keep the last six months or one year of data in the data lake and archive old data in cold storage.

### System Design
<img youtube_rec_system_design>
* Database: User Watched history stores which videos are watched by particular users over time. Search Query DB stores historical queries that users search in the past. User/Video DB stores a list of Users and their profiles along with Videos metadata. User historical recommendations stores past recommendations for a particular user.

* Feature pipeline: a pipeline program to generate all required features for the training model. It’s important for the feature pipeline to provide very high throughput as we require retraining models multiple times within days. We can use Spark (in-memory computation engine) or Elastic MapReduce or Google Dataproc (cloud-native Spark and Hadoop).

Model Repos: storage to store all models, using AWS S3 (AWS Simple Cloud Storage) is a popular option.

## Challenges
High availability. Solution: Model-as-a-service, each model will run in Docker containers. Solution: We can use Kubernetes to auto-scale the number of pods.(不懂）

## Scale the Design
Scale out multiple Application Server and use Load Balancer to balance loads.
Scale out multiple candidate generation services and ranking services.
> We can also use ‘Kube-proxy’ so that the candidate generation service can call the ranking service directly and reduce latency even further. Read section Deployment [deployment].



## Interview Questions:
What are the following benefits of splitting the candidate generation service and ranking service? (select all correct answers, answer at foot of page.)
To build, deploy, release each service independently. Reduce memory requirement in each service, so each service can be deployed in individual pods. Scale candidate generation service and ranking service independently. Ranking service can load ML models faster.






