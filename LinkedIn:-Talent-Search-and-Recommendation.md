# Talent Search and Recommendation
## Scope/Requirement
Support Recruiter to fill in based on specific criteria. - We showed a list of matched candidates to recruiters. Recruiters then send Inmail requests and the candidate will hopefully accept this request. - We want to optimize the number of accepted inmail requests.

## Metrics
* Offline: Precision@5, Pre@25, NDCG
* Online: overall inmail acceptance rate

## Data & Features
三组feature sets:
* Recruiter context
* query context
* candidate profile

## Other consideration
### Context-aware ranking
把context 作为模型的features
used pairwise ranking instead of pointwise ranking

### Fuzzy matching
把类似的match也作为candidate,方法
* fuzzy semantic match on title id
* co-occurence graph embedding based on profile data. 更好， 因为1）scale better 2) 可以用two-tower embedding

## Model
* XGBoost
* Two-tower with pairwise ranking

## Retrieval Stack
（以下看不懂）
Lucene-based search system is well suited. There are three main components:
### 1. Search index of searcher
### 2. Broker
fanout querires similiar to aggregator service and live-updater, which keep updates of index near real-time
### 3. The inverted field
The inverted field: a mapping from search terms to the list of LinkedIn members that contain them. The forward field: a mapping from LinkedIn members to metadata about them. These search index fields contribute to the evaluation of machine learning feature values in search ranking. The freshness of data in the search index fields is also of great importance for machine learning features.


### Recruiter Search has a layered ranking architecture:
L1: Scoops into the talent pool, then scores and ranks candidates. In this layer, candidate retrieval and ranking are done in a distributed fashion.
L2: Refines the short-listed talent to apply more dynamic features using external caches.

<img linked_search>
<img linked_search_layered>

[ref](https://arxiv.org/pdf/1809.06481)
