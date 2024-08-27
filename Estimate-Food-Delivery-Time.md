## Problem Statement
<img delivery_diagram>
* Delivery Time=Pickup Time+Point_to_Point Time+Drop_off_Time
* Inputs: Order details, market conditions, and traffic status.

## Metrics Design and Requirements
### Offline Metrics
* MSE

### Online Metrics
* A/B testing and monitoring RMSE, customer engagement, customer retention etc.

### Requirement
* Training: Balance between overestimation and underestimation. For this, retrain multiple times per day to adapt to market dynamic and traffic conditions.
* Inference: For every user to visit the homepage, the system recommends 100 videos to them with a latency under 200ms or ideally sub 100ms.

## Model
* Use gradient boosted decision trees to predict total delivery time.
* 缺点： RMSE penalties are similar between underestimate prediction and overestimate prediction.

### Probabilistic Model with Confident Interval: Quantile Regression
prob(Actual Delivery Time>Estimated Delivery Time)<X
* quantile loss
L(y,F(x))=hq(y−F(x))L(y, F(x)) = h_q(y - F(x)) where, hq=z*(q−Iz<0)h_q = z * (q-I_{z<0})
qq is the percentile value to use
II is the indicator function

## System Design
### Inference
* near-real-time update, any changes on order status need to go through model scoring as fast as possible.
* event-driven design with Kafka.
* update by pusing instead of pooling
* Capture near real-time aggregated statistics, such as feature pipeline aggregates data from multiple sources (Kafka, database) to reduce latency.

### Training
* Data preparation reads data from the database and stores it in a training data storage. To optimize for high throughput, store in Parquet files.

* The model should undergo retraining every few hours. Delivery operations are under a dynamic environment with many external factors: traffic, weather conditions, etc. So it is important for the model to learn and adapt to the new environment. For example, on game days, traffic conditions can get worse in certain areas. Without a retraining model, the current model will consistently underestimate delivery time. Schedulers are responsible for retraining models many times during the day.

## High-level Design
### Inference
* Feature Store: provides fast look up for low latency. A feature store with any key-value storage with high availability like Amazon DynamoDB is a good choice.
* Feature pipeline: reads from Kafka and transforms, aggregates near real- time statistics, then stores in feature storage.

<img delivery_highlevel>

## Scale the Design
<img delivery_scaled>
* We leverage streaming process systems like Kafka to handle notification as well as model predictions. Once the machine learning model completes predictions, it sends out predictions to Kafka, so other services can get notifications right away.








