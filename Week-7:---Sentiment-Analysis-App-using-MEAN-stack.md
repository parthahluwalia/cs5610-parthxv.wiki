This week, I moved a step forward on my way towards developing a MEAN stack based Sentiment Analysis App. 

My **first experiment** demonstrates making an OAuth connection to the Twitter API. We need valid Twitter developer credentials in the form of a set of consumer and access tokens/keys in order to do so, using OAuth 2.0 and this is what makes the Twitter API so robust. 

In the **second experiment** I showed how one could fetch the tweets from Twitter based on their input. We need valid oauth credentials in order to make a GET request to the "search/tweets" API along with the query (q) parameter set as the search string. The response is received in a JSON format. 

In the **third and fourth experiments** I have combined the use of SentimentJS and Twitter module to evaluate a sentiment score for each of the fetched tweets. The higher the score, the more positive the sentiment of the tweet and vice versa. A score of 0 indicates a neutral sentiment. A comparative score is then generated on a range scale of -1 to 1, indicating a consolidated sentiment for the tweets related to a phrase entered by a user.

In the **fifth experiment** I have shown my study on the "statuses/update" API of twitter to post a status on Twitter.