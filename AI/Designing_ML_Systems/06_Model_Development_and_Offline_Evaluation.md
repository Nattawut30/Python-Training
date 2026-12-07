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
* Understand your model's assumptions:  Every model somes with its own assumptions. Understanding what assumptions a model makes and whether out data satisfies those assumptions can help you evaluate which model works best for your use case.

**Ensembles**
-
* 