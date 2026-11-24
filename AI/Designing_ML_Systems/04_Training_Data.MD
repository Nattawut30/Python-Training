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
* the rewards from the old policy make up the proposal distribution.