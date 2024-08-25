# Learning Course Recommendation

## Goal
Design a course recommendation for LinkedIn course.

## Metrics
AUC, ROC

## Data
* user data
* course data
* user-course engagement data

## Model Training
<img linked_course_rec>

* Label Generation:
  - Training starts with label collection: clicks, impressions, and watched courses are extracted from members’ activity logs for different channels and platforms (mobile vs. desktop) for a selected range of dates.
 
* Model Training: support distributed model training. One option is to build on top of Apache Spark.

* Feature Engineering
  - Extract data from activity logs, database snapshot. We can run the data pipeline daily.
  - Course transcript: extract LinkedIn skills and apply embedding.
  - All features are stored and versioned. In the feature pipeline, we use the date of data point (user click) to select the right date-version of features.

## Scoring
There are three major components:
Offline scoring to reduce latency and reliability. It works for this use case since the user’s course preference doesn’t change very often.

## Candidate Generation
* Select a reasonable number of recommendations (500-1,000).
* We can merged results from multiple algorithms (reference YouTube candidate generation)

## Data Streaming pipeline
* Map/Reduce flow that merges scoring candidates, member data and course data, and executes scoring function on it
* Optionally, we shard the course data to fit it in memory; currently, a single shard is sufficient.
* We replicate shards across multiple reducers, so that each reducer keeps just one shard, but each shard is replicated across many reducers.
* Finally, we group all the data that is keyed by members: features and list of candidates to score and send it to a random reducer that holds the course data shard.
** 需要复习map-reduce

## Overall System
<img linked_course_rec_overall>



