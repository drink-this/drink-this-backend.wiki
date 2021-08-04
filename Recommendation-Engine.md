## About the Engine

The recommendation engine is a memory-based approach to collaborative filtering that uses euclidean distance to compare user data. [This article](https://builtin.com/data-science/recommender-systems) has a ok primer if you scroll down to the section on Collaborative Filtering and [this other article](https://medium.com/swlh/how-to-build-simple-recommender-systems-in-python-647e5bcd78bd) has some great descriptions/comparisons with content-based filtering. Basically, collaborative filtering means that we are comparing the user who requests the recommendation to other users, finding people with similar patterns in ratings, then returning our requester a drink that those similar to them have rated highly. 

This is considered a memory based approach, as opposed to a model based approach. [This article](https://towardsdatascience.com/various-implementations-of-collaborative-filtering-100385c6dfe0) does a good job explaining the difference between the two, which will also help you understand why we're not using training data, etc. 

We chose to use Euclidean Distance, but it's not the only measure that we could have used to determine similarity between users. [This article](https://medium.com/@mark.rethana/building-a-song-recommendation-system-using-cosine-similarity-and-euclidian-distance-748fdfc832fd) has a good explainer on euclidean distance, as well as cosine similarity, which was the other measure that we considered using. 

## Super Important Resources For Building This

- https://medium.com/swlh/how-to-build-simple-recommender-systems-in-python-647e5bcd78bd
- https://github.com/mrkn/pycall.rb
- https://www.practicalai.io/using-scikit-learn-machine-learning-library-in-ruby-using-pycall/
- https://readysteadycode.com/howto-execute-python-code-with-ruby
- https://github.com/maxhumber/BRE/blob/master/distance.ipynb

## Algorithm Walkthrough (OUTDATED)

### Convert the data to a DataFrame, set the name as an index, and make nil values into 0s

`csv_data = Pandas.read_csv("./db/data/cocktail_ratings.csv") #replace with our ratings data`

`df = csv_data.set_index('name').fillna(0) #will be user_id instead of name`

<figure>
  <img width="1003" alt="initial_data_frame" src="https://user-images.githubusercontent.com/26797256/127552653-f7f63365-e152-473b-a386-4be36c59a4c9.png"><br/>
  <figcaption>The initial DataFrame</figcaption>
</figure>

### Get the euclidean distances between the vector and itself, pairwise

`euclidean = Numpy.round(sklearn.metrics.pairwise.euclidean_distances(df,df),2)`

<figure>
  <img width="707" alt="euclidean_distances" src="https://user-images.githubusercontent.com/26797256/127513700-48fc7c3c-dadd-4f52-aa56-1b529658c684.png"><br/>
  <figcaption>Matrix of euclidean distances</figcaption>
</figure>

### Make the array of euclidean distances into a new DataFrame (pairwise, so the columns and rows are both users)

`similar = Pandas.DataFrame.new(data=euclidean, index=df.index,columns=df.index)`

<figure>
  <img width="766" alt="comparison_of_euclidean_distances_by_user" src="https://user-images.githubusercontent.com/26797256/127513717-127537f6-e7ab-42e2-96cf-1979f4d5fa32.png"><br/>
  <figcaption>As you can see, the distance between each user and themself is 0.0, whereas other users show different distances</figcaption>
</figure>

### Get the distances between user requesting the recommendation and each other user (and make it into a DataFrame)

`max = similar.loc['Max'].sort_values(0,ascending=true)[1..5]` #here, Max is replacing our USER_ID for the user requesting the rec

`df_max = Pandas.DataFrame.new(data=max, index=df.index)`

<figure>
  <img width="425" alt="comparisons_of_user_to_max" src="https://user-images.githubusercontent.com/26797256/127513745-0014182b-5b7a-47b2-a728-b62d33ef740a.png"><br/>
  <figcaption>Distance from each user to the requester</figcaption>
</figure>

### Prep the cocktail data to merge with the user distances ((dis)similarity) data

`pivoted = Pandas.melt(df.reset_index(),id_vars='name',value_vars=df.keys)`

<figure>
  <img width="452" alt="pivoted_data" src="https://user-images.githubusercontent.com/26797256/127513685-4d8062f2-c190-4189-9d68-72b2a0e0e3f9.png"><br/>
  <figcaption>Cocktail rating data pivoted into rows</figcaption>
</figure>

### Scrape out 0s, which are non-existent ratings and merging distance data with cocktail data

`scraped_pivot = pivoted[pivoted.value != 0]`

`total = df_max.reset_index().merge(scraped_pivot).dropna()`

### Create a comparison metric (weighted rating) based on euclidean distance (ed_adjusted * rating)

`total['weightedRating']=(1 / total['Max']+1)*total['value']`

**Note:** We are taking the distance and taking its inverse (dividing by one) because SMALLER distances equal MORE similarity, but we need to get a LARGER number for MORE similarity. Then, we add 1 to the denominator to avoid division by 0 and also to make the highest level of similarity equal to 1. [Here is a post](https://stats.stackexchange.com/questions/53068/euclidean-distance-score-and-similarity) where one of the comments explains this quite well. 

<figure>
  <img width="558" alt="merged_cocktail_and_user_data" src="https://user-images.githubusercontent.com/26797256/127513731-d8e343e1-7a1e-4d99-aeb6-be55c1ed1256.png"><br/>
  <figcaption>Weighted rating shows the rating multiplied by the distance from the requester</figcaption>
</figure>

### Add up the distances and aggregate the data by cocktail

`similarity_weighted = total.groupby('variable').sum()[['Max','weightedRating']]`

<figure>
  <img width="485" alt="weighted_ratings" src="https://user-images.githubusercontent.com/26797256/127552208-92e28e08-e572-49bb-83b2-3ba0a48138be.png"><br/>
  <figcaption>Distances are added to prep for taking an average</figcaption>
</figure>

### Remove drinks the requester has already rated (so we don't recommend something they've already tried)

`max_pivot = pivoted[pivoted.name == 'Max'] # won't be 'Max', will be user_id (current_user.id?)`

<figure>
  <img width="398" alt="max_pivot" src="https://user-images.githubusercontent.com/26797256/127552341-110c4cd6-7811-484a-bb1d-7649e88c9bf5.png"><br/>
  <figcaption>Strip out rows from the original pivoted rating data for the requester</figcaption>
</figure>

`reset_sw = similarity_weighted.reset_index()`

<figure>
<img width="403" alt="reset_sw" src="https://user-images.githubusercontent.com/26797256/127552346-622a660b-c48d-4a8a-8135-36e2cb94518c.png"><br/>
  <figcaption>Reset the index of the weighted data to ensure a good merge</figcaption>
</figure>

`unknown_to_user = reset_sw.merge(max_pivot).set_index('variable')`

`unknown_to_user = unknown_to_user[unknown_to_user.value == 0]`

<figure>
  <img width="455" alt="unknown_to_user" src="https://user-images.githubusercontent.com/26797256/127552350-417188fd-8c98-461d-ade7-907bae7cc09b.png"><br/>
  <figcaption>Take only the rows where the requester has a 0 (no rating yet)</figcaption>
</figure>

##### Finish calculating the weighted average inverse euclidean distance

`empty = Pandas.DataFrame.new()`
`empty['weightedAvgRecScore'] = unknown_to_user['Max']/unknown_to_user['weightedRating']`

<figure>
  <img width="403" alt="empty" src="https://user-images.githubusercontent.com/26797256/127552336-0c6ea008-5c5d-4129-b0a4-c14bd43905f7.png"><br/>
  <figcaption>weightedAvgRecScore calculated by dividing the sums of the distances for each cocktail by their weighted ratings</figcaption>
</figure>

### Make the final (best) recommendation

`recommendation = empty[empty.weightedAvgRecScore == empty.weightedAvgRecScore.max()]`

<figure>
  <img width="442" alt="recommendation" src="https://user-images.githubusercontent.com/26797256/127513328-02f0c0ca-e0ff-4ec5-b2ae-cffe62e0e57e.png"><br/>
  <figcaption>Return the most highly rated cocktail in the list of recommendations</figcaption>
</figure>