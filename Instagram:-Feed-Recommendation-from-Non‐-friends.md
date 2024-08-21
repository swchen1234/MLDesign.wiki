# Feed Recommendation from Non- friends

## Scope/Requirements
want to optimize for the relevant interest of users.

## Metrics
* High Recall for candidate generation
* Use CTR Metrics similar in ranking

The main idea is to identify some seeds and expand them to further explore more content to show to users. A seed is an author or media in which one has shown a clear interest. Each seed can now be used as an input in our K- nearest neighbor pipelines that produce similar media or similar authors.

<ig_seeds>

## Model Training and Serving
* Similarity method: apply both 
  - 1. embedding similarity and 
  - 2. co- occurrence similarity
* Train user embedding: engagement data with word2vec style architecture (read section Embedding [subsec-embedding]).

## Co-occurrence Based Similarity
Aggregate, sort, and get the top N of our co-occurred media as our recommendations for a given seed.

We use the Two tower architecture model and Gradient Boosted Decision Tree.

## Cold Start Problem
* **Fallback graph exploration**: For users whose immediate engagement graph is relatively sparse, we generate candidates for them by evaluating their one-hop and two-hop connections. For example: If a user A hasn’t liked a lot of other accounts, we can probably evaluate the accounts followed by the accounts A has liked and consider using them as seeds. A →\longrightarrow Account liked by A →\longrightarrow Accounts followed by the accounts A likes (Seed Accounts). The diagram below visualizes this line of thinking.

* **Popular media**: For extremely new users, we typically get them started with popular media items and then adapt our parameters based on their initial response.

During ranking, we can define value of a post (feed) as the following
$$
Value(Post)=(prob_like)w_like* (1−prob_not_interested)w_see_less\text{Value(Post)} = (\text{prob\_like})^{w\_like} *(1- \text{prob\_not\_interested})^{w\_see\_less}
$$