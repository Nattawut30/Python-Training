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

