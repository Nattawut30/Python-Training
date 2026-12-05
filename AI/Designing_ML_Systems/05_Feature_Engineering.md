**Chapter 05: Feature Engineering**
-
* Have a workable model, and having the right feature tends to give them the biggest performance boost.

**Learned Features or Engineered Features**
-
* The promise of deep learning is that we won't have to handcraft features. 
* Deep learning sometimes called feature learning. can be automatically learned and extracted by algorithm.
* A Good example is general texts that match each n-grams to an index: I have a dog -> I, Have, A, Dog or Have, I, Dog, A
* I like food. -> 1, 1, 0, 1, 1, 0, 1. This vector can then be ised as an input into an ML model.
* The domain is natural language processing (NLP) and the native language of the text. iterative process.
* Tokenization = split your raw text into words and convert it into one-shot vectors. your model will learn this useful extract features.
* You might need subject matter expertise in your industry knowledges to be able to come up with useful features.

**Common Feature Engineering Operations**
-
* It may not perfect and comprehensive but... it use widely and common for operations.

**Handling Missing Values**
-
* Some value are always missing in data production. not all types of missing values are equal.

1. Missing not at random or MNAR
* The reason of value is missing because of the true value itself.
* A respondent didm't disclose their income... maybe  it higher than that of those who did disclose.

2. Missing at random or MAR
* The reason a value if missing not due to the value itself but due to another observed variable.
* The Age value are often missing for respondent of the gender A. maybe they don't like disclosing their age.

3. Missing completely at random or MCAR
* There's no pattern in when the value if missing.
* People may forget or pass to fill in that value sometimes for no reason.
* need an investigate.

**Deletion**
-
* It's easier to do.
* Column deletion = over 50% of the value is missing, just delete it. Be careful to not remove the important information.
* Row deletion = works well with the missing values of MCAR. Missing income might means it's not on the options or higher than that. It could also create bias in your model! Especially, missing at MAR

**Imputation**
-
* fill them with certain values. Deciding which "certain values" to use is the hard part.
* Fill in with their defaults = The job values is missing, fill it with an empty string.
* Fill in with the mean, median, modes = The temperature is missing for a data sample whose month value in July, maybe fill it with the median temperature of July.
* Avoid filling missing values with possible values = the age of children is missing maybe 0-10? but it's hard to distinguish between people whose information is missing and people who don't have chidren.
* "There is no perfect way to handle missing value"

**Scaling**
-
* Before inputting features into models, it's important to scale them to be similar ranges. It called "Feature Scaling"
* A simple method to do to boost your model performance.
* An intutive way to scale your feature is to get them to be in the range 0, 1
* If x is the maximum value = x is 1.
* If x is the minimum value = x is 0.
* Scaling to an arbitrary range worls well when you don't want to make any assumptions about your variables.
* If the variables follow a normal distribution = normalize them so that they have zero mean and unit variance: "Standardization"
* It's a common source of data leakage + It often requires global statistics.

**Discretization**
-
* The process of turning a continuous feature into a discrete feature.
* Creating a buckets for the given values.

Annual Income:
1. Lower income: less than $35,000/year
2. Middle income: between $35,000 and $100,000/year
3. Upper income: more than $100,000/year

* Discretization is meant for continuous features, it can be used for discrete features too.

Age variable is discrete, but it might still be useful to group the values into buckets:

Less than 18
Between 18 and 22
Between 22 and 30
Between 30 and 40
Between 40 and 60
Over 60

* The downside is that the categorization introduces discontinuities at the category boundaries.
* Choosing the boundaries of categories might not be all that easy.

**Encoding Categorical Features**
-
* You can just give each category a number and you're done.
* BUT... in production, the categories change. Amazon have 2,000,000 brands in 2019 are you gonna encode the number all of them?
* In production, the model crashes because it encounters a brand it hasn't seen before and therefore can't encode. New brands join Amazon all the time. 
* Solution: create a category "UNKNOWN" with the values of 2,000,000 to catch all the brands that your model hasn't seen during the training.
* The model didn't see the category "UNKNOWN" in the train set. Seller complain that their new brands are not getting any traffic. It does not recommend any product of the "UNKNOWN" brand. 
* Solution: encoding only 99% of the top brands and encoding the bottom 1% brands as "UNKNOWN"
* Hashing Trick or feature hashing = use hash function to generate a hashed value of each category. It will become the index of that category.
* Choose a hash space of 18 bits, which corresponds to 2^18 = 262,144 possible hashed values, and all the categories even the ones that your model has never seen before will be encoded by an index between 0 and 262,143.
* Be careful! Too many hash function = the collisions are random! BUT... You can choose a hash space large enough to reduce the collision.
* Its wide adoption in the industry is a testimonial to how effective the trick is.
* It's essential to Vowpal Wabbit and it's part of the frameworks of scikit-learn, TensorFlow, and gensim.

**Feature Crossing**
-
* A technique to combine two or more features to generate new features.
* This is useful to model the nonlinear relationships between features.
* Good for model that bad at learning nonlinear relationships such as linear regression, logistics regression, and tree-based models.
* It helps neural network learn nonlinear relationship faster.
* You might need a lot more data for models to learn all these possible values.

**Discreate and Continuous Positional Embeddings**
-
* Positional embedding has become a standard data engineering technique for many applications in both computer vision and NLP.
* "Sometimes all I really want to do is .... " <---- predict the next word
* Embeddings = a vector that represents a piece of data. A set of all possible embeddings generate by the same algorithm for a type of data "An embedding space".
* All embedding vectors in the same space are of the same size.
* Pinterest has embeddings for images, graphs, queries, and even users.
* A words' position need to be explicitly inputted so that our model knows the order of these words. "A dog bites a child is very different from a child bites a dog"
* Input absolute input is not good because our model empirically, neural networks don't work well with inputs that aren't unit-variance.
* position embeddings = word embeddings.
* embedding matrix with the vocabulary size as its number of columns, and each column is the embedding for the word at the index of that column.
* The embeddings size for position and the embedding size for words should have the same size.
* The positions in positional embeddings are discrete, Fourier features can also be continuous.

**Data Leakage**
-
* The phenomenon when a form of the label "leaks" into the set of features used for maing predictions, and this same information is not available during inference.
* The leakage is nonobvious. It cause your models to fail in an unexpected and spectacular way, even evaluation and testing.
* We say that labels are leaked into the features during training.

**Common Causes for Data Leakage**
-
1. Splitting time-correlated data randomly instead of by time
* data is time-correlated. The time the data is generated affects its label distribution.
* The prices of similar stocks tend to move together. If 90% of tech stock go down, the rest of tech stock which is 10% will go down as well.
* Future stock price prediction = split your training data by time. training your model on data from the first 6 days and evaluating it on data from the 7 day.
* If you are randomly split the data, prices from the 7 day will be included in your train split and leak into your model the condition of the market on that day.
* We say that the information from the future is leaked into the training process.
* Some recommendation system = if an artist died, poeple will more likely to listening to the music from that artists.
* Split the data by time not splitting randomly whenever possible.

2. Scaling before splitting
* One common mistake is that they use the entire training data to generate global statistics before splitting it into different splits, leaking the mean and variance of the test samples into the training process, and allowing the model to adjust its predictions for the test samples.
* Always split your data first before scaling, then use the statistics fro mthe train split to scale all the splits.
* Split the data before any exploratory data analysis and data processing, so we don't gain information about the test split

3. Filling in missing data with statistics from the test split
* Leakage might occur if the mean or median is calculated using entire data instead of just the train split.
* Using only statistics from the train split to fill in missing value in all the splits.

4. Poor handling of data duplication before splitting
* It could cuase the same samples to appear in both train and validation/test splits.
* Data duplication can result from data collection or merging of different data sources.
* Data dubplication can also happen because of data processing by oversampling might result in duplicating certain examples.
* Always check for duplicates before splitting and also after splitting just to make sure. If you oversample your data, do it after splitting.

5. Group Leakage
-
* A Group of examples have strongly correlated labels but are divided into different splits.
* Its common for objective detection tasks that contain photos of the same object taken millisecond apart.
* Some of them landed in the train split while others landed in the test split.

6. Leakage from data generation process
-
* Detecting this type of data lekage needs a deep understanding of the way data is collected.
* You can mitigate the risk by keeping track of the sources of your data and understanding how it is collected and prcessed.

**Detecting Data Leakage**
-
* It's important to monitor for data leakage during the entire lifecycle of an ML project.
* Measure the predictive power of each feature or a set of features with respect to the target variable (label)
* 2 features together can contain leakage.
* Do ablation studies to measure how important a feature or a set of features is to your model.
* Keep an eye out for new features added to your model.
* Be very careful every time you look at the test split.

**Engineering Good Features**
-
* Adding more features = better model performance. But not all.
* it can be bad both during training and serving your model.
* The more features = the more opportunities for data leakage.
* Too many features can cause overfitting.
* Too many features can increase memory required to serve a model, might need you to use a more expensive to serve a model
* Too many features can increase inference latency when doing online prediction, if you need to extract the features from raw data for prediction online.
* Useless features become technical debts.
* You can also store removed features to add them back later.
* "Importance to the model and generalization to unseen data"

**Feature Importance**
-
* Use the built-in feature importance functions implemented by XGBoost. 
* For more model-agnostic methods = SHAP
* It measured by how much that model's performance deteriorates if that features or a set of features containing that feature is removed from the model.
* Mostly, A small number of features accounts for a large portion of your model's feature importance.
* It helps you understand what works under the hood.

**Feature Generalization**
-
* ML model = make a correct predictions on unseen data. features used for the model should generalize to unseen data. not all feature generalize equally.
* 2 aspects you might want to consider with regards to genralization: feature coverage and distribution of feature values.
* Coverage is the percentage of the samples that has values for this feature in the data so the fewer values that are missing, the higher the coverage.
* If this generalize appear in your data, it's not good generalize.
* However, some feature can still be useful even if they are missing in most of your data.
* Coverage of a feature can differ wildly between slices of data and in the same/different slice of data overtime.