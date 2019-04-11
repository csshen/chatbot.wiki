# Reddit Corpus

In order to train our model so that it can produce meaningful responses, we must provide it with training data. The model improves when more training data is applied, so a sufficiently large dataset should be used. The dataset used for this project consists of a Reddit comment corpus and can be found:

[Here](https://www.reddit.com/r/datasets/comments/3bxlg7/i_have_every_publicly_available_reddit_comment/) for direct download and

[Here](https://www.reddit.com/r/bigquery/comments/3cej2b/17_billion_reddit_comments_loaded_on_bigquery/) available on BigQuery.

This dataset is quite massive (1 terabyte uncompressed) and a portion of it (one month) will be more that sufficient for training our model. Reddit, specifically its comments section, is a good place to obtain training data because comments are already organized in a parent-child relationship; they are already formatted in a statement-response dialog, perfect for training a chatbot model.

An example of an entry of the dataset is shown in the JSON object below. As you can see, each object as useful attributes such as an ID to its parent comment, the number of upvotes the comment received, the timestamp, and the body of the comment itself. The upvotes attribute can be used to filter comments by quality; training the model with high quality comments (more upvotes) should produce a better model. Furthermore, the dataset includes a subreddit attribute, which allows the filtering of specific communities / topics. Training the model on a specific subreddit will yield a chatbot focused on a single subject. 

Suggestions on Where to Start
* /r/AskReddit
* /r/IAmA
* /r/todayilearned

```
{
   "gilded":0,
   "author_flair_text":"Male",
   "author_flair_css_class":"male",
   "retrieved_on":1425124228,
   "ups":3,"subreddit_id":"t5_2s30g",
   "edited":false,"controversiality":0,
   "parent_id":"t1_cnapn0k",
   "subreddit":"AskMen",
   "body":"I can't agree with passing the blame, but I'm glad to hear it's at least
           helping you with the anxiety. I went the other direction and started 
           taking responsibility for everything. I had to realize that people make 
           mistakes including myself and it's gonna be alright. I don't have to be 
           shackled to my mistakes and I don't have to be afraid of making them. ",
   "created_utc":"1420070668",
   "downs":0,
   "score":3,
   "author":"TheDukeofEtown",
   "archived":false,
   "distinguished":null,
   "id":"cnasd6x",
   "score_hidden":false,
   "name":"t1_cnasd6x",
   "link_id":"t3_2qyhmp"
}

```