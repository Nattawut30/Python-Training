**Chapter 06: Model Development and Offline Evaluation**
-
* Model Development is an iterative process.
* You need to compare the latest version to the previous version after iterative process.

**Model Development and Training**
-
1. Evaluating ML Models
* Try all possible solutions and see what is best for you. Time and compute power is limited. so be strategic!
* more DL are more popular in production. but classical ML won't go anywhere.
* Focus on the set of models suitable for your problem.
* Different type of algorithms require different numbers of labels as well as different amounts of compute power.
* It's important to consider not only the model's performance, measured by metrics such as accuracy, F1, and log loss. but also its other properties such as how much data, compute, and time it needs to train, and what's its inference latency and interpretability.

2. Tips for model selection
* Avoid the state-of-the-art trap: Researchers often only evalute models in academic settings, which means that a model being state of the art often means that it performs better than existing models on some static datasets. Its does not always mean it gonna works well. Finding solutions that can actually solve that problem.
* Start with the simplest models: Simple is better than complex. Simpler models are easier to deploy, and deploying your model early allows you to validate that you prediction pipeline is consistent with the training pipeline. The simplest model serves as a baseline to which you can compare your more complex models.
* Avoid human biases in selecting models: Human biases in evaluating models happend a lot. When comparing different architectures, it's important to compare them under comparable setups.
* Evaluate good performance now versus good performance later: The best model now does not always mean the best model 2 months from now. A simple way to estimate how your model's performance might change with more data is to use learning curves. It won't help you much on estimate exactly how mcuh performance gain you can get from having more training data, but it can give you a sense of whether you can expect any performance gain at all from training data. You might want to take into account their potential for improvements in the near future, and how easy/difficult it is to achieve those improvements.
* Evaluate trade-offs: Understanding what's more important in the performance of your ML system will help you choose the most suitable model. Reducing the number of false positives might increase the number of false negatives and vice versa. A more complex model can give a better performance but its results are less interpretable.
* Understand your model's assumptions: Every model somes with its own assumptions. Understanding what assumptions a model makes and whether out data satisfies those assumptions can help you evaluate which model works best for your use case.

**Ensembles**
-
* Each model in the ensemble is called a base learner.
* It's more complex to deploy and harder to maintain. but it's still common for a tasks where a small performance boost can lead to a huge financial gain. (predicting click through rate for ads).
* When creating an ensemble, the less correlation there is among base learners, the better the ensembles will be.
* You might create an ensemble that consists of one transformer model, one recurrent neural network, and one gradient-boosted tree.

**Bagging**
-
* Bootstrap aggregating. improve both the training stabilityh and accuracy of ML algorithms.
* It helps reduces variance and helps to avoid overfitting.
* Bagging generally improves unstable methods such as neural networks, classification, and regression trees, and subset selection in linear regression.
* It can mildy degrade the performance of stable methods such as k-nearest neighbors.
* A random forest is an example of bagging. A random forest is a collection of decision trees constructed by both bagging and feature randomness.

**Boosting**
-
* A family of iterative ensemble algorithm that convert weak learners to strong one.
* Each learner in this ensemble is trained on the same set of samples but the samples are weighted differently among iterations.
* A gradient boosting machine (GBM) which produces a prediction model typically from weak decision trees.
* It generalizes them by allowing optimization of an arbitrary differentialbe loss function.

**Stacking**
-
* You train base learners from the training data then create a meta-learner that combines the outputs of the base learners to output final predictions.
* You take the majority vote for classification tasks or the average vote for regression tasks from all base learners.

**Experiment Tracking and Versioning**
-
* During the model development process, you have to experiment to choose the best model for your problem. Some models might seem similar to each other and differ by only one hyperparameter.
* An artifact is a file generated during an experiment.
* Comparing different experiment can also help you understand how small chanes affect your model's performance.
* the process of tracking the progress and results of an experiment is called "experiment tracking".
* the process of logging all the details of an experiment for the purpose of possibly recreating it later or comparing it with other experiment is called "versioning"
* MLflow and Weights + Biases have grown incorporate versioning.

**Experiment Tracking**
-
* Babysitting the learning process is a huge part of training an ML model.
* It's important to track what's going on during training not only to detect and address these issues but also to evaluate whether your model is learning anything useful.
* The loss curve, the model performance metrics, and the log of corresponding sample/prediction/ground true label. is also worth tracking.
* The speed of your model, the system performance metrics such as memory usage and CPU/GPU utilization, The value over time of any parameter and hyperparameter whose change can affect your model's performance. is worth tracking too.
* Experiment tracking enables comparison across experiment.
* A simple way to track your experiment is to automatically make copies of all the code files needed for an experiment and log all outputs with their timestamps.

**Versioning**
-
* ML systems are part code, part data, so you need to not only version your code but your data as well.
* Data is often much larger than code, we can't use the same strategy that people usually use to version code to version data.
* Code versioning tools allow for multiple people to work on the same codebase at the same time by duplicating the codebase on each person's local machine.
* Code versioning tools allow users to revert to a previous version of the codebase by keeping copies of all the old files.
* Resolve merge conflicts is also important.

**Debugging ML Models**
-
* ML models fail silently. Worse parts? The dev and users don't even known but keep continune using it.
* Find the bug? cool. But it can be frustratingly slow to validate whether the bug has been fixed.
* You can't even be sure the bugs are fixed untill the model is deployed to the users.
* Cross-functional complexity and different components mgiht be owned by different teams.

What could cause an ML model to fail:
1. Theoretical constraints = the data it learns from doesn't confrom to its assumptions. EX: you use a linear model for the data whose decision boundaries are not linear.
2. Poor implementation of model = The model might be a good fit for the data, but the bugs are in the implementation of the model. EX: 
3. Poor choice of hyperparameters = The model is a great fit for your data, and its implementation is correct, but a poor set of hyperparameters might render your model useless.
4. Data problems = data samples and labels being incorrectly paired, noisy labels, features normalized using outdated statistics and more.
5. Poor choice of feature = Too many features might cause your models to overfit to the training data or cause data leakage.

* Practice to minimize the opportunities for bugs to proliferate as well as a procedure for detecting, locating and fixing bugs.

Some debugging techniqures:
1. Start with the simples model and then slowly add more components to see if it helps or hurts the performance.
2. After you have a simple implementation of your model, try to overfit a samll amount of training data and run evaluation on the same data to make sure that it gets to the smallest possible loss. If it can't overfit a small amount of data, there might be something wrong with your implementation.
3. Randomness makes it hard to compare results across different experiment. Setting a random seed ensures consistency between different runs. It also allows you to reproduce errors and other people to reproduce your results.