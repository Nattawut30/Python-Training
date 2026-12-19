**Chapter 09: Continual Learning and Test in Production**
-
* How do we adapt our model to data distribution shifts? -> continually updating our ML models.
* If the model is retrained to adpat to the changing environment, evaluating it on a stationary test set isn't enough.
* The goal of continual leanring is to safely and efficiently automate the update.

**Continual Learning**
-
* If your model is a neural network, learning with every incoming sample makes it susceptible to catrastrophic forgetting.
* It can make training more expensive most hardware backends today were designed for batch processing, so processing only one sample at a time causes a huge waste of compute power and is unable to exploit data parallelism.
* Companies that employ continual learning in production update their models in micro-batches. The updated model should not be deployed until it's been evaluated.
* You don't need to update their models that frequently because of two reasons. First, they don't have enough traffic for that retraining schedule to make sense. Second, their models don't decay that fast.

**Stateless Retraining Versus Stateful Training**
-
* Stateless Retraining = the model is trained from scratch each time.
* Stateful Training = the model continues training on new data. fine-tuning or incremental learning.
* Stateful trianing = allows you to update your model with less data. Training a model from scatch tends to require a lot more data than fine-tuning the same model.
* Stateful training allows their models to converge faster and require much less compute power.
* One beautiful property that is often overlooked is that with stateful training, it might be possible to avoid storing data altogether.
* This means that it's possible to train your model without having to store data in permanent storage, which helps eliminate many concerns about data privacy.
* Continual learning is about setting up infrastucture in a way that allows you, an engineer, to update your models whenever it is needed, whether from scatch or fine-tuning, and to deploy this update quickly.

**Why Continual Learning?**
-
* The first use case of continual learning is to combat data distribution shifts, especially when the shifts happen suddenly.
* Another use case of continual learning is to adapt to rare events.
* The cold start problem arises when your model has to make predictions for a new user without any historical data. it can happen not just with the new users but also with existing users.
* If your model doesn't adapt qucikly enough, it won't be able to make recommendations relevant to these users untill the next time the model is updated.
* If continual learning takes the same effort to set up and costs the same to do as batch learning, there's no reason not to do continual learning.

**Continual Learning Challenges**
-
1. Fresh data access challenge
* If you want to update your model every hour, you need new data every hour.
* The speed can be slow, especially if data comes from multiple sources.
* The best candidates for continual learning are tasks where you can get netual labels with short feedback loops.
* The process of looking back into the logs to extract labels is called label computation. It can be quite costly if the number of logs is large. Label computation can be don with batch processing.
* If your model's speed iteration is bottlenecked by labeling speed, it's also possible to speed up the labeling process by leveraging programmatic labeling tools like Snorkel to generate fast labels with minimal human intervention. It might also be possible to leverage crowdsourced labels to quickly annotate fresh data.

2. Evaluation Challenge
* Is this update is good enough to be deployed?
* The more frequently you update your models, the more opportunities there are for updates to fail. Makes your models more susceptible to coordinated manipulation and adversarial attack.
* It's crucial to thoroughlt test each of your model updates to ensure it's perforamcne and safty before deploying the updates to a wider audience.
* Evaluation takes time, which can be another bottleneck for model update frequency.

3. Algorithm Challenge
* It only affects matrix-based and tree-based models that want to be updated very fast.
* The collaborative filtering model uses a user-item matrix and a dimension reduction technique.
* You can update the neural network model with a data batch of any size. You can even perform the update step with just one data sample.
* It's much easier to adapt models like neural networks than matrix-based and tree-based models to the continual learnign paradigm.
* To compute these statistics for a dataset, you often need to do a pass over the entire datasets.
* To keep these statistics statble across different subsets, you might want to compute these statistics online!.

**Four Stages of Continual Learning**
-
* 