## About the Engine

# Make the data into a DataFrame, set the name as an index, and make nil values into 0s
csv_data = Pandas.read_csv("./db/data/cocktail_ratings.csv") #replace with our ratings data
df = csv_data.set_index('name').fillna(0) #will be user_id instead of name


# Get the euclidean distances between the vector and itself, pairwise
euclidean = Numpy.round(sklearn.metrics.pairwise.euclidean_distances(df,df),2)


# making the array of euclidean distances into a new DataFrame (pairwise, so the columns and rows are both users)
similar = Pandas.DataFrame.new(data=euclidean, index=df.index,columns=df.index)


# get the similarities for the user requesting the recommendation (and make it into a DataFrame)
# sort true with Euclidean Distance, false with cosine similarity
max = similar.loc['Max'].sort_values(0,ascending=true)[1..5] #here, Max is replacing our USER_ID for the user requesting the rec
# max = similar.loc['Max'].sort_values(0,ascending=false)[1..5] #here, Max is replacing our USER_ID for the user requesting the rec
df_max = Pandas.DataFrame.new(data=max, index=df.index)