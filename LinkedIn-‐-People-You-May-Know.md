# People You May Know
## Goal
recommend users new connections that they may know.

## Metrics
For a member u, a connect member v are ranked by score(u,v)=P(u,v)*∑o=1Ow(u,o)*V(u,v,o)score(u, v) = P(u, v) * \sum_{o=1}^O w(u, o) * V(u, v, o)
P(u,v)=P(u, v) = probability of member u invites v and v accepts where OO is set of objects.
V(u,v,0)=V(u, v, 0) = value for member uu on objective oo given a connection between u and v
w(u,o)=w(u, o) = weight objective oo for member uu

## Prediction Features and Data
* Number of common friends
* number of common close friends
* same school and major
* similar skillsets

## Prediction Model
* Regression model: P(u,v)=λ(αTfu+βTfv+fuTAfv+γT*fuv)P(u, v) = \lambda(\alpha^Tf_u + \beta^Tf_v + f_u^TAf_v + \gamma^T * f_uv )

## Value from Connection
V(u, v, o) = Expected marginal number of interactions per week if a connection between u and v is formed.

Members have many activities on LinkedIn, (e.g., post an article, connect to another member, join a professional group, etc.) These actions lead to interactions with member’s connections.


Use GLMs: V(u,v,o)=F(fu,fv,fuv,Netu,Actv)V(u, v, o) = F(f_u, f_v, f_uv, Net_u, Act_v)
where, 
* fuf_u, fvf_v are member features 
* fuvf_uv are edge features


