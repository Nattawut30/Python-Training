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

**Distributing Training**
-
* Company care a lot more about training at scale. Expertise in scalability is hard to acquire. it needs having regular access to massive compute resources.
* It's common to train a model using data that doesn't fit into memory.

1. Data parallelism
* It's now the norm to train ML models on multiple machines.
* You split your data on multiple machines, train your model on all of them, and accumulate gradients. This gives rise to a couple of issues.
* The straggle problem grows with the number of machines, as the more workers, the more likely that at least one worker will run unusually slowly in a given iteration.
* When the number of weights is large, gradient updates tend to be sparse, meaning most  gradient updates only modify small fraction of the parameters, and it's less likely that two gradient updates from different machines will modify the same weights.
* We also can't make the learning rate too big as it will elad to unstable convergence.

2. Model parallelism
* Each worker has its own copy of the whole model and does all the computation neccesary for its copy of the model.
* Model parallelism is when different components of your model are trained on different machines.
* Pipeline parallelism could help to make different components of a model on different machines run more in parallel.
* Many companies use both methods for better utilization of their hardware, even though the setup to use both methods can require significant engineering effort.

**AutoML**
-
* Automated themself out of job!?

1. Soft AutoML: Hyperparameter tuning.
* A Hyperparameter is a parameter supplied by users whose value is used to control the learning process e.g., learning rate, batch size, number of hidden layers, number of hidden units, dropout probability.
* Represents as 32 bits, 16 bits, 8 bits is hyperparameter to tune.
* The different sets of hyperparameters, the same model can give drastically different performances on the same dataset.
* Popular ML frameworks either come with built-in utilities or have thrid party utilities for hyperparameter tuning.

2. Hard AutoML: Architecture search and learned optimizer.
* Treating other components of a model or the entire model as hyperparameter.
* A NAS setup consists of 3 components: A search space, A performancef estimation, A search strategy.
* In a typical ML training process, you have a model and then a learning procedure, an algorithm that helps your model find the set of parameters that minimize a given objective function for a given set of data.
* Gradient Descent = whcih leverages an optimizer to specify how to update a model's weights given gradient updates.
* the default hyperparameters don't often work well across achitectures.
* You can train your learned optimizer on the same dataset you're training the rest of your neural network on, but this requires you to train an optimizer every time you have a task.

**4 Phases of ML model development**
-
Phase 1: Before machine learning
* Start with non-ML solution.
* If you think that machine learning will give you a 100% boost, then a heuristic will get you 50% of the way there.

Phase 2: Simplest machine learning models
* Start with a simple algorithm, something that gives you visibility into its working to allow you to validate the usefulness of your problem framing and your data.
* Easy to implement and deploy. Allows you to quickly build out a framework from data engineering.

Phase 3: Optimizing simple models
* Focus on optimizing the simple ML models with different objective functions, hyperparameters search, feature engineering, more data and ensembles.

Phase 4: Complex models
* Experiment to figure out how quickly your model decays in production.
* So that you can build out your infrastructure to support this retraining requirements.

**Model Offline Evaluation**
-
* You may want to partner with the business team to develop metrics for model evaluation that are more relevant to your company's business.
* You might not be able to evaluate your model's performance in production directly and might have to rely on extensive monitoring to detect changes and failures in your ml system's performance.
* Deployed -> continune monitoring -> testing your model in production.

**Baselines**
-
* When evaluating your model, it's essential to know the baseline you're evaluating it against.
* The exact baselines should vary from one use case to another, but here are the five baseline that might be useful across use cases.
* Random baseline: generated at random following a specific distributing, which can be the uniform distribution or the task's label distributing.
* Simple heuristic: a ranking system to rank items on a user's newsfeed with the goal of getting that user to spend more time on the newsfeed, how much time would a user spend if you just rank all the items in reverse chronological order, showing the latest one first.
* Zero rule baseline: a special case of the simple heuristic baseline when your baseline model always predicts the most common class.
* Human baseline: it's useful to know how your model performs compared to human experts. It's still important to know in what scenario this system would be useful to humans.
* Existing solution: It's crucial to compare your new model to these existing solutions. Your ML model doesn't always have to be better than existing solutions to be useful.


**Evaluation Methods**
-
* In production, we also want our models to be robust, fair, valibrated, and overall make sense.

1. Pertubation tests
* The inputs used to develop your model should be similar to the inputs your model will have to work with in production, but it's not possible in many cases.
* The inputs your models have to work with in production are often noisy compared to inputs in development.
* The model that performs best on training data isn't neccesarily the model that performs best on noisy data.
* Consider using pertubation data instead of the one that works best on the clean data.

2. Invariance tests
* Certain changes to the inputs should not lead to changes in the output.
* Biases in your model might render it unusable no matter how good its performance is.
* Do the same process that keep the inputs the same but change the sensitive information to see if the outputs change.
* Exclude the sensitive information from the features used to train the model in the first place.

3. Directional expectation tests
* Certain changes to the inputs should however, cause predictable changes in outputs.
* If the outputs change in the opposite expected direction, your model might now be learning the right thing and you need to investigate it further before deploy it.

4. Model calibration
* One of the most important properties of any predictive system.
* Recommender system: 80% romandic 20% comedy. make the system consist of 80% romance and 20% comedy.
* Click rate ads: Ads A 10%, Ads B 8%. no need to calibrated to rank A and B.
* If you have another model that gives the same ranking but is better calibrated, you might want to consider the better calibrated one.
* Measuring a model's calibration, a simple methid is counting: you count the number of times your model outputs the probability X and the frequency Y of that prediction coming true, and plot X equal Y at all data.

5. Confidence measurement
* Showing all a model's predictions to users, even the predictions that the model is unsure about, can, at best, cause annoyance and make users lose trust in the system.
* At worst? cause catastrophic consequences such as a predictive policing algorithm tha flags an innocent person as a potential criminal.
* Consider system-level measurement as well. to ge get a sense of overall perforamance.

6. Slice-based evaluation
* Slicing means to separate your data into subsets and look at your model's perforamnce on each subset separatly.
* One is that their model performs differently on different slices of data when the model should perform the same.
* The focus on only overall performance is harmful not only because of the potential public backlash, but also because it blinds the company to huge potential model improvement.
* EX. user churn prediction to predict that when a user will can cel a subscription or a service, paid users are more critical than nonpaid users It could hurt its performance on these critical slices.
* Simpson's paradox = a phenomenon in which a trend appears in several groups of data but disappears or reverses when the groups are combined.
* Understanding how your model performs in a more fine-grained way can give you confidence in your model to convice other stakeholders and others to trust your ML model.

3 main approach in exploratory data analysis:
* Heuristics-based: Slice your data using domain knowledge you have of the data nd the task at hand.
* Error analysis: Manually go through misclassified examples and fine patterns among them.
* Slice finder: There has been research to systemize the process of finding slices, generating slice candidates with algorithms then pruning out clearly bad candidates for slices and then ranking the candidates that are left.

Once you have discovered these critical slices, you will need sufficient, correctly labeled data for each of these slices for evaluation. The quality of your evaluation is only as good as the quality of your evaluation data.