# Review-Centric Features
| Feature | Description |
| ------------- | ------------- |
| Verified Review | For reviews which are verified, 1 will be assigned. Else, 0. |
| Review Length | The number of words in the review. Depending on the reviewer, very short or very long review texts may be indicators of unnatural reviews. |
| Incentivized Review | Evaluate whether the reviewer is writing the review because he/she is receiving a free or discounted product.  |
| Sample Review | Identify if the review is written based on a sample by using the word, "sample". |
| Sentiment Analysis of Decoded Text vs Rating | Sentiment Score was obtained from the the Vadar Sentiment Analysis. On its own, it carries no meaning. Hence, the sentiment score is compared against the rating of the review. |
| Deleted Review | Deleted reviews might indicate that the reviewer might felt guilty about their review or was told by the brand to take it off. |
| Doc2Vec | Text representation for the review's text. |


# Reviewer-Centric Features
## Personal Information
| Feature | Description |
| ------------- | ------------- |
| Badges | An indicator on whether the user has earned a badge. 1 will be assigned. Else, 0. Badges are earned by creating useful content on Amazon. | 
| Ranking | Refers to their Amazon Reviewer Rank |
| Brand Repeater | Have reviewed more than one product by L’Oréal |
| Brand Loyalist | Have written multiple reviews, of which 50% or more are for L’Oréal |
| Brand Monogamist | Have reviewed multiple products but all of them are for L’Oréal |
| Never Verified Reviewer | These reviewers have never written a verified purchaser review |
| One-Hit Wonder | Users who have written one review |
| Take Back Reviewer | Any reviewer who we have discovered to have a deleted review in their history is flagged |
| Single Day Reviewer | Users who have posted multiple reviews but have posted all of them in a single day |

## Review Activity
| Feature | Description |
| ------------- | ------------- |
| Total Reviews Posted | Total number of reviews posted by the reviewer |
| Average Votes Received | The average number of votes received for the reviews by the reviewer |
| Total L’Oréal Reviews Posted | Total number of reviews posted for L’Oréal Products by the reviewer |
| Proportion of L’Oréal Reviews Posted | Total number of reviews posted for L’Oréal Products divided by total number of reviews posted by the reviewer |
| Total Deleted Reviews | Total number of deleted reviews by the reviewer |
| Proportion of Deleted Reviews | Total number of deleted reviews divided by total number of reviews posted by the reviewer |
| Total Verified Purchase Reviews | Total number of verified purchase reviews by the reviewer |
| Proportion of Verified Purchase Reviews | Total number of verified purchase reviews divided by total number of reviews posted by the reviewer |
| Total Sample Reviews | Total number of sample reviews by the reviewer |
| Proportion of Sample Reviews | Total number of sample reviews divided by total number of reviews posted by the reviewer |
| Total Same Day Reviews | Total number of same day reviews. Same day reviews refer to reviews being posted on the same day by the reviewer |
| Proportion of Same Day Reviews | Total number of same day reviews divided by total number of reviews posted by the reviewer |
| Total Products Reviewed | Total number of products reviewed by the reviewer |
| Total L’Oréal Products Reviewed | Total number of L’Oréal products reviewed by the reviewer |
| Proportion of L’Oréal Products Reviewed | Total number of L’Oréal products reviewed divided by total number of products reviewed by the reviewer |

## Credibility/Trust
| Feature | Description |
| ------------- | ------------- |
| Reviewer Ease Score | To measure a reviewer's easiness to please we look at all of their past reviews and calculate their average rating. This is called the Ease Score. The higher a reviewer's Ease Score is, the easier they are to please. |
| Content Similarity between Product Description and Review | If a reviewer's reviews are similar to the product description, this may be an
indicator of review spam. |
| Average Review Length | The average length of the reviewer's reviews.  |

# Product-Centric Features
| Feature | Description |
| ------------- | ------------- |
| Average Review Length | The average length of the reviewer's reviews for the product. |
| Total Reviews Posted | Total number of reviews posted for the product |
| Actual Ratings (From Product Page) / Average Ratings (Calculated) | The rating of the product |
| Total Brand Repeats | The total number of Brand Repeats for the product |
| Total Brand Loyalist | The total number of Brand Loyalists for the product |
| Total Brand Monogamists | The total number of Brand Monogamists for the product |
| Proportion of Brand Repeats | The total number of Brand Repeats divided by the total number of the users for the product |
| Proportion of Brand Loyalists | The total number of Brand Loyalists divided by the total number of the users for the product |
| Proportion of Brand Monogamists | The total number of Brand Monogamists divided by the total number of the users for the product |
| Total Deleted Reviews | The total number of deleted reviews for the product |
| Proportion of Deleted Reviews | The total number of deleted reviews divided by the total number of the reviews for the product |
| Total Verified Reviews | The total number of verified reviews for the product |
| Proportion of Verified Reviews | The total number of verified reviews divided by the total number of the reviews for the product |
| Total One Hit Wonder | The total number of One-Hit Wonder for the product |
| Proportion of One-Hit Wonder | The total number of One-Hit Wonder divided by the total number of the users for the product |
| Total Single Day Reviewer | The total number of Single Day Reviewer for the product |
| Proportion of Single Day Reviewer | The total number of Single Day Reviewer divided by the total number of the users for the product |
| Total Take Back Reviewer | The total number of Take Back Reviewer for the product |
| Proportion of Take Back Reviewer | The total number of Take Back Reviewer divided by the total number of the users for the product |
| Total Never Verified Reviewer | The total number of Never Verified Reviewer for the product |
| Proportion of Never Verified Reviewer | The total number of Never Verified Reviewer divided by the total number of the users for the produc |
| Total Incentivized Reviews | The total number of incentivized reviews for the product |
| Proportion of Incentivized Reviews | The total number of incentivized reviews divided by the total number of reviews for the product |
| Total Sample Reviews | The total number of sample reviews for the product |
| Proportion of Sample Reviews | The total number of sample reviews divided by the total number of reviews for the product |