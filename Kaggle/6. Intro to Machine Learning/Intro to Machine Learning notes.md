melbourne\_data \= melbourne\_data.dropna(axis\=0)  
Dropping along the vertical axis. Dropping rows  
df.describe().   
Describes each column of data.   
Count+mean/std+5 num summary  
Df.columns– column names  
Df.index– index names

Chosen features=df\[\[feature 1,feature 2,.....\]\]  
A list should be passed.  
Better way: first, define the list.  
Then, do df\[list\_defined\]

Scikit-learn– sklearn  
Steps of building a model  
Define: What type of model will it be? A decision tree? Some other type of model? Some other parameters of the model type are specified too.  
Fit: Capture patterns from provided data. This is the heart of modeling.  
Predict: Just what it sounds like  
Evaluate: Determine how accurate the model's predictions are.  
from sklearn.tree import DecisionTreeRegressor  
\-required the sklearn.tree  
model.fit(X,y)  
model.predict(X)

Validation: how accurate is the prediction?  
\-We need single metrics to summarize the accuracy

\-MAE: Mean Absolute Error=sum(abs(actually-predicted))/n  
from sklearn.metrics import mean\_absolute\_error  
\#Metrics: same as “tree”  
predicted\_home\_prices \= melbourne\_model.predict(X)  
mean\_absolute\_error(y, predicted\_home\_prices)  
\#Function for MAE: sum of abs(y-predicted)/n

Since models' practical value comes from making predictions on new data, we measure performance on data that wasn't used to build the model. The most straightforward way to do this is to exclude some data from the model-building process, and then use those to test the model's accuracy on data it hasn't seen before. This data is called validation data.

from sklearn.model\_selection import train\_test\_split

*\# split data into training and validation data, for both features and target*  
*\# The split is based on a random number generator. Supplying a numeric value to*  
*\# the random\_state argument guarantees we get the same split every time we*  
*\# run this script.*  
train\_X, val\_X, train\_y, val\_y \= train\_test\_split(X, y, random\_state \= 0)  
*\# Define model*  
melbourne\_model \= DecisionTreeRegressor()  
*\# Fit model*  
melbourne\_model.fit(train\_X, train\_y)  
*\# get predicted prices on validation data*  
val\_predictions \= melbourne\_model.predict(val\_X)  
print(mean\_absolute\_error(val\_y, val\_predictions))

We need val data because they were never fed to the model, which are alike with the data we are predicting using the model

Train\_X/Val\_x are all same dtypes as X and y

model.predict() is a 1d list  
Trees that are too deep is overfitting, which does well on existing data but bad on validation data

Trees that are too shallow are underfitting, they don’t capture important patterns in the training data, so they do badly on both training and validation data.

from sklearn.metrics import mean\_absolute\_error  
from sklearn.tree import DecisionTreeRegressor  
Function to get mae for decision tree with leaf nodes x  
def get\_mae(max\_leaf\_nodes, train\_X, val\_X, train\_y, val\_y):  
    model \= DecisionTreeRegressor(max\_leaf\_nodes\=max\_leaf\_nodes, random\_state\=0)  
    model.fit(train\_X, train\_y)  
    preds\_val \= model.predict(val\_X)  
    mae \= mean\_absolute\_error(val\_y, preds\_val)  
    return(mae)  
The MLN is max number of baskets that the tree can create

Overfitting: capturing spurious patterns that won't recur in the future, leading to less accurate predictions, or  
Underfitting: failing to capture relevant patterns, again leading to less accurate predictions.

The random forest uses many trees, and it makes a prediction by averaging the predictions of each component tree. It generally has much better predictive accuracy than a single decision tree and it works well with default parameters. If you keep modeling, you can learn more models with even better performance, but many of those are sensitive to getting the right parameters.

from sklearn.ensemble import RandomForestRegressor  
from sklearn.metrics import mean\_absolute\_error  
forest\_model \= RandomForestRegressor(random\_state\=1)  
forest\_model.fit(train\_X, train\_y)  
melb\_preds \= forest\_model.predict(val\_X)  
print(mean\_absolute\_error(val\_y, melb\_preds))  
Instead of sklearn.tree, we get it from sklearn.ensemble
