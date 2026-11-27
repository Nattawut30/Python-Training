**Chapter 04: Training Data**
-
* Spending days wrangling with a massive amount of malformatted data that doesn't even fit into your machine's memory is frustrating.
* Bad handling of data = sink your entire ML operations.
* Data in production is neither finite nor stationary. Training data is an iterative process.
* Data is full of potential biases. Use data but don't trust it too much.

**Sampling**
-
* It's necessary. You don't have access to all possible data in this world.
* The data that we use to train the model is a subset of real-world data.
* Sampling is useful as it allow you to accomplish a task faster and cheaper.
* Understand different sampling methods and how they are being used in our workflow.
* 1. Nonprobability Sampling and 2. Random Sampling.

**Nonprobability Sampling**
-
* The selection of data isn't based on any probability criteria.
* Convenience sampling: selected data based on their availability.
* Snowball sampling: Future samples are selected based on existing samples. start samll number and scrape all and so on.
* Judgement sampling: Experts decide what samples to include.
* Quota sampling: Select samples based on quotas for certain slice of data without any randomization.
* The sample selected by nonprobability criteria are not representative of the real-world data and therefore and riddled with selection biases.
* data for training self-driving cars is one. Market Reseaech on age 30-60 yrs old.
* This type can be quick and easy to gather initial data to get the work of the ground.

**Simple Random Sampling**
-
* Give all samples in the population equal probabilities of being selected.
* It's easy to implement. But data might not appear in your selection.
* Models trained on this selection might think that this rare class doesn't exist.

**Stratified Sampling**
-
* Divide the population into the groups that you care about and sample from each group separately.
* 1% from class A. 1% from class B. You ensure you get both in the selection.
* But it itn't always impossible!
* Multilabel tasks = get both class A and class B

**Weighted Sampling**
-
* Each sample is given a weight and determines the probability of it being selected.
* A-50%-0.5, B-30%-0.3, C-20%-0.2
* This method allows you to leverage domain expertise.
* More recent data -> More valuable to your model -> more higer chance of being selected -> more higher weight.
* This also help with the case when the data you have comes from a different distribution compared to the true data.
* In Python, Yuo can do weighted sampling with random.choices as follows:

```python
# Choose two items from the list such that 1, 2, 3, 4 each has
# 20% chance of being selected, while 100 and 1000 each have only 10% chance.
import random
random.choices(population=[1, 2, 3, 4, 100, 1000],
                weights=[0.2, 0.2, 0.2, 0.2, 0.1, 0.1],
                k=2)
# This is equivalent to the following
random.choices(population=[1, 1, 2, 2, 3, 3, 4, 4, 100, 1000],
                k=2)
```
* A common concept in ML that is closely related to weighted sampling is sample weights.
* Samples with higer weights affect the loss function more.
* Changing sample weights can change your model's decision boundaries significantly.

**Reservoir Sampling**
-
* Deal with streaming data.
* Put the first 'k' elements into the reservoir.
* For each incoming 'n' element, generate a random number i such that 1 <= i <= n.
* If 1 <= i <= k: replace the 'i' element in the reservoir with the 'n' element. Else, do nothing.
* This means that each incoming 'n' element has 'k/n' probability of being the reservoir.

**Importance Sampling**
-
* Most important method.
* Allows us to sample from a distribution when we only have access to another distribution.
* Policy-based reinforcement learning. Consider the case when you want to update your policy.
* The rewards from the old policy make up the proposal distribution.

**Labeling**
-
* Supervised ML = need labeled data to learn from. Performance depends on the quality and quantity of the labeled data.
* Core function of many ML teams in production.

**Hand Labels**
-
* It can be expensive.
* Pose a threat to data privacy. You can't just ship your patient's medical records or your company's confidential financial information to a third party service for labeling!
* It can be slow. maek your model less adaptive to changing environments and requirements.
* It has only two classes: NEGATIVE and POSITIVE.

**Label multiplicity**
-
* These different data souces and annotators also have different levels of accuracy.
* Disagreements among annotators are extreamly common.
* To minimize the disagreement among annotators, its important to first have a clear problem definition.

**Data lineage**
-
* Indiscriminately using data from multiple sources, generated with different annotators, without examming their qualify can cause your model to fail mysteriously.
* It's good practice to keep track of the origin of each of your data samples as well as its labels, a technique known as data lineage.
* The problem is that the unusually high number of wrong labels in the data that we'd accquired recently.

**Natural Labels**
-
* The model's predictions can be automatically evaluated or partially evaluated by the system.
* Stock price prediction. If your model predicts a stock's price in the next 2 minute then after 2 minute you can compare the predicted price with the actual price.
* The canonical example of tasks with natural labels is recommender systems.
* Even if your task doesn't ingerently have natural labels, it might be possible to set up your system in  way that allows you to collect some feedback on your model.
* It's different from explicit labels where users explicitly demonstrate their feedback on a recommendation by giving it a low rating or downvoting it.

**Feedback loop length**
-
* Short feedback loops are tasks where labels are generally available within minutes. Many recommender systems have short feedback loops.
* There're different types of user feedback and different stages.
* Choosing the right window length requires thorough consideration, as it involves the speed and accuracy trade-off.
* Short window lenghth = capture labels faster.
* Long feedback loops, natural labels might now arrive for weeks or even months. Fraud Detection is one of example.
* If there's a problem with your fraud detection model and it takes your months to catch, by the time the problem is fixed, all the fraudulent transactions your faulty model let through might have caused a small business to go bankrupt.

**Handling the Lack of Labels**
-
* Weak supervision, semi-supervision, transfer learning, and active learning.

**Weak Supervision**
-
* Snorkel = by Standford AI Lab
* People rely on heuristics which can be developed with subject matter expertise.
* Ex. A doctor use heuristics to consider which patient is emergent. if the nurse's note mentions a serious condition the patient's case should come first.

```python
def labeling_function(note):
    if "pneumonia" in note:
        return "EMERGENT"
```
* Keyword heuristic = such as the preceding example
* Regular expressions = such as if the note matches or fails to match a certain regular expression
* Database lookup = such as if the note contains the disease listed in the dangerous disease list.
* The outputs of other models = such as if an existing system classifiers this as EMERGENT
* One heuristic mught be much more accurate than another heuristic.
* It's important to combine, denoise, and reweight to get a set of most likely to be correct labels.
* LF = Leading Functions
* Weak supervision can be especially useful when you data has strict privacy requirements.
* IT's powerful and simple paradigm. but it's not perfect. Too noisy to be useful

**Semi-Supervision**
-
* rquires an initial set of labels
* leverges structural assumptions to generate new labels based on a small set of initial labels.
* self-training = training a model on your existing set of labeled data and use this model to make predictions for unlabeled samples.
* Assumes that data samples that share similar characteristics share the same labels. #AI = also means computer science 
* I might need to use a clustering method or a k-nearest neighbors algorithm to discover sampels that belong to the same cluster.
* Semi-supervision approaches have reached the performance of purely supervised learning. Use ful when the number of training labels is limited too.
* a large amount of data for evaluation, the performance boost gained by selecting the best model based on this evaluation set might be less than the boost gained by adding the evaluation set to the limited training set.

**Transfer learning**
-
* The family of methods where a model developed for a task is reused as the starting point for a model on a second tasks.
* The base model -> The base task. The base task is usually a task that has cheap and abundant training data.
* Language modeling is a great candidate because it doesn't require labeled data. 
* Language models can be trained on any body of text.
* Good for a down steam task: sentiment analysis, intent detection, and question answering.
* Fine-tuning = making small changes to the base model such as, continuing to train the base model or a part of the base model on data from a given downstream task.
* You might need to modify the inputs using a template to prompt the base model to generate the outputs you want.
* Transfer learning is especially appealing for tasks that don't have a lot of labeled data.
* Also lowers the entry barrier into ML. But large model are expensive to train.

**Active Learning**
-
* Improving the efficiency of data labels.
* Sometimes called query learning though this term is getting increasingly unpopular because it send back queries in the form of unlabeled samples to be labeled by annotators!
* Uncertainty measurement = label the examples that your model is the least certain about hoping that it help your model learn the decision boundary better.
* Another common heuristic is based on disagreement among multiple candidate models. "query-by-commitee"
* There are other heuristics such as choosing samples that, if trained on them, will give the highest gradient update on loss reudcing.
* Good for real-time data. allow your model to learn more effectively in real time and adapt faster to changing environments.

**Class Imbalance**
-
* 
