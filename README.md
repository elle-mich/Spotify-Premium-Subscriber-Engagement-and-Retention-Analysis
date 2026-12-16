# Spotify Premium Subscriber Engagement and Retention Analysis 🪩🕺💚
## About
About goes here.

## Introduction
Spotify launched as a music streaming platform in 2006 and has since grown to over 788 million monthly active users worldwide as of Q3 2026. Operating under a freemium business model, Spotify generates revenue through two primary channels: paid Premium subscriptions and advertising on its free but limited, ad-supported tier. Its primary revenue source is Premium subscriptions, which accounted for approximately 89% of total revenue in 2025. Moreover, the proportion of Spotify users subscribed to Premium increased from approximately 10% in 2011 to 46% in 2018. This growth in Premium subscribers can be attributed, in part, to the platform's personalized listening experience, content recommendation algorithms, unique features, and community of users and artists.

While Spotify does not necessarily need to convert every free user into a Premium subscriber to generate value from its platform, as Spotify seeks to increase customer lifetime value (CLV) and average revenue per user (ARPU), maintaining Premium subscribers remains an important component of its long-term growth strategy. This has also become increasingly important amid the growing number of competing streaming platforms. Thus, using simulated Spotify user data from Kaggle, this project applies behavioural analytics to examine subscribers across different stages of the retention lifecycle. Specifically, it aims to identify patterns in user engagement and feature preferences among retained, at-risk, and churned Premium subscribers. These insights may help inform product development strategies and support more effective subscriber retention initiatives.

## Analysis Methods
### The Dataset
The dataset used in this project was sourced from Kaggle (https://www.kaggle.com/datasets/sahilislam007/spotify-user-behavior-and-pattern) and consists of simulated user data designed to reflect real-world Spotify user characteristics. Although the original dataset includes both Free and Premium subscribers, the working dataset was restricted to Premium subscribers to align with the study's objectives and maintain a focused scope. Filtering out Free users resulted in a final dataset with over 25,000 rows, with each row representing a Premium subscriber. Furthermore, this dataset features both numerical and categorical variables such as subscription type, subscription status, music suggestion rating, average listening hours per week, most liked feature, primary device, number of playlists created, and average skips per day.

### Tools
This project utilizes common Python data science libraries such as pandas, NumPy, Matplotlib, Seaborn, and Sci-kit learn. The code was written for Jupyter notebooks to easily blend code, outputs, and commentary. 

### Exploratory Data Analysis (EDA)
The exploratory data analysis (EDA) for this project initially included univariate analysis of each variable to assess individual distributions as well as bivariate analysis between subscription status and every other variable to determine preliminary relationships. However, it was found that none of the explanatory variables produced interesting results in comparing the original “active” and “inactive” subscription status labels.

<p align="center">
  <img src="images/subscription_types_by_subscription_status.png" width="48%">
  <img src="images/music_suggestion_rating_by_subscription_status.png" width="48%">
  <br>
  <em>Figure 1a: Example of Categorical Variable (Subscription Type) &nbsp;&nbsp; Figure 1b: Example of Numerical Variable (Music Suggestion Rating)</em>
</p>

Notably, the original dataset included an inactive_3_months flag to distinguish users who had or had not been active on the platform within the preceding three months. This variable provided an additional dimension for assessing user engagement and understanding subscribers' positions within the retention lifecycle. Although some users were classified as "active" in the original dataset, they did not actually have any recorded activity within the past three months as indicated by the inactive_3_months flag. That is, there were a number of users still paying for a Spotify Premium subscription despite having no platform activity in over three months. Although these subscribers were active from a billing perspective, their prolonged inactivity suggested a heightened risk of subscription cancellation. Therefore, to better distinguish between subscription status and actual platform engagement, the original active and inactive classifications were further refined into three distinct user segments: "retained", "at-risk", and "churned". This segmentation enabled a more nuanced assessment of user engagement and retention patterns.

<p align="center">
  <img src="images/distribution_of_subscription_status.png" width="48%">
  <img src="images/distribution_of_engagement_status.png" width="48%">
  <br>
  <em>Figure 2a: Before (Active vs. Inactive) &nbsp;&nbsp; Figure 2b: After (Retained vs. At-Risk vs. Churned)</em>
</p>

Another series of bivariate analyses were performed to evaluate the potential relationships between these newly defined segments and each explanatory variable. Unfortunately, this analysis did not produce any interesting results.

<p align="center">
  <img src="images/subscription_types_by_engagement_status.png" width="48%">
  <img src="images/music_suggestion_rating_by_engagement_status.png" width="48%">
  <br>
  <em>Figure 3a: Example of Categorical Variable (Subscription Type) &nbsp;&nbsp; Figure 3b: Example of Numerical Variable (Music Suggestion Rating)</em>
</p>

The distributions of each explanatory variable across the newly defined segments were too similar to suggest a direct relationship. This suggested that examining each explanatory variable in isolation might not adequately capture the underlying patterns in subscriber behaviour. Consequently, a more sophisticated approach using unsupervised clustering was adopted to examine the explanatory variables collectively while moving away from the predefined subscriber engagement labels. Specifically, clustering was used to identify segments based on shared behavioural characteristics, independently of subscribers' known status as retained, at-risk, or churned Premium subscribers.

### Clustering
Given that there were both categorical and numerical variables of interest, clustering methods such as K-means were not suitable. Instead, agglomerative clustering with Gower distance was used to accommodate the properties of both categorical and numerical variables on the final clustering assignment. Agglomerative clustering is especially useful for customer segmentation exercises since there is no need to specify the number of clusters in advance while Gower distance produces an intuitive similarity measure for evaluating differences within both categorical and numerical variables.

## Results
* The final model was selected based on the average silhouette score. The 9-cluster model produced the highest average silhouette score at 0.1169.
<p align="center">
  <img src="images/agglomerative_clustering_model_comparison.png" width="600">
  <br>
  <em>Figure 4: Comparing models based on average silhouette score</em>
</p>

* The distribution of the 9-cluster model is as follows:
<p align="center">
  <img src="images/distribution_of_clusters.png" width="600">
  <br>
  <em>Figure 5: Distribution of observations across the nine clusters</em>
</p>

* The following table summarizes the key characteristics of each of the 9 clusters:

| Cluster | Subscription Types | Most-Liked Features | Primary Devices | Music Suggestion Rating | Average Listening Hours per Week | Playlists Created | Average Skips per Day | Notes |
|:-------:|------------|------------|------------|------------|------------|------------|------------|---------|
| **0** |Mostly Premium Individual |Variety |Variety |N/A |N/A |N/A |N/A |Largest cluster, most variety |
| **1** |Either Premium Duo, Family, or Student |Variety |Car System Only |Higher Range |N/A |N/A |N/A |Discounted subscriptions, driver |
| **2** |Mostly Premium Family and Individual |No Playlists |Mobile Only |N/A |N/A |N/A |N/A |New or casual subscriber (?) |
| **3** |Non-Student |No Playlists, No Discover Weekly |Desktop Only |Higher Range |N/A |N/A |N/A |Desktop, office day job |
| **4** |Premium Family Only |No Lyrics |Smart Speaker and Tablet Only |N/A |N/A |N/A |N/A |Family-oriented, home-based |
| **5** |Student Only |Variety |Variety | Higher Range |N/A |N/A |N/A |Student |
| **6** |Mostly Premium Individual |Lyrics Only |Smart Speaker and Tablet Only |Higher Range |N/A |N/A |N/A |Lyrics enthusiast, home-based |
| **7** |Premium Duo Only |No Lyrics |Variety |N/A |N/A |N/A |N/A | New subscriber (?) |
| **8** |Mostly Premium Individual |Playlists Only |No Car System |N/A |N/A |N/A |N/A |Playlist curator |

* The Kruskal-Wallis tests found insufficient statistical evidence to conclude that the nine clusters differed significantly in their distributions across music suggestion ratings, average daily skips, average weekly listening hours, and the number of playlists created.
  * In other words, these variables do not seem to meaningfully differentiate or distinguish the clusters.
  
* The Chi-squared tests provided sufficient statistical evidence to conclude that the distributions of subscription type, most-liked feature, and primary device differed across at least some of the nine clusters.
  * That is, these variables appear to contribute most substantially to the differences observed between clusters.

<p align="center">
  <img src="images/subscription_types_by_cluster.png" width="48%">
  <img src="images/music_suggestion_rating_by_cluster.png" width="48%">
  <br>
  <em>Figure 6a: Example of Categorical Variable (Subscription Type) &nbsp;&nbsp; Figure 6b: Example of Numerical Variable (Music Suggestion Rating)</em>
</p>

* Engagement statuses (Retained, At-Risk, Churned) are relatively evenly distributed across all clusters, indicating that the behavioural features used for segmentation may not be strong predictors of subscriber retention.

<p align="center">
  <img src="images/engagement_status_by_cluster.png" width="600">
  <br>
  <em>Figure 7: Distribution of engagement statuses (Retained, At-Risk, Churned) across the nine clusters</em>
</p>


## Next Steps
Although the results of this analysis were somewhat unexpected, they highlight several opportunities for further exploration. In particular, I would be interested in applying these methods to real-world, non-simulated data to assess whether similar patterns emerge. Additionally, experimenting with different feature weightings could help place greater emphasis on numerical variables, while exploring alternative clustering algorithms may reveal different underlying subscriber segments. Moreover, incorporating additional non-behavioural variables available in the original dataset, such as age, gender, and country, could provide valuable context for developing a more comprehensive understanding of each subscriber profile. Lastly, I would be interested in opportunities to play around with feature engineering to create more robust measures of engagement.
