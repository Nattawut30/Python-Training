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
Stage 1: Manual, stateless retraining
* You update an existing model only when the following two conditions are met: the model's performance has degraded to the point that it's doing more harm than good, and your team has time to update it.
* Because your team is focusing on developing new mdoels. Oftentimes, the code encapsulating data, features, and model logic was changed during the retraining process but these changes failed to be replicated to production, causing bugs that are hard to track down.

Stage 2: Automated retraining
* Some company run experiments to determine the optimal retraining frequencecy. For most companies in this stage, the retraining frequency is set based on gut feeling.
* When creating scripts to automate the retraining process for your system, you need to take into account that different models in your system might require different retraining schedules.
* The feasibility of this stage revolves around the feasibility of writing a script to automate your workflow and configure your infrastructure to automatically.
* Pull data -> Downsample or upsample this data if neccesary -> Extract features -> Process and/or annotate labels to create training data -> Kick off the training process -> Evaluate the newly trained model -> Deploy it.
* The three major factors that will affect the feasibility of this script are: scheduler, data, and model store.

Stage 3: Automated, stateful training
* You configure your automatic updating script so that, when the model update is kicked off, it first locates the previous checkpoint and loads it into memory before continuning training on this checkpoint.
* The main thing you need at this stage is a way to track your data and model linage. But no existing model store has this model lineage capacity, so you'll likely have to build the solution in-house.

Stage 4: Continual learning
* Finding the optimal schedule isn't straightforward and can be situation dependent.
* Instead of relying on a fixed schedule, you might want your models to be automatically updated whenever data distributions shift and the model's performacne plummets.
* There will be no need for a centralized server, which means no centralized server cost. There will also no need to transfer data back and forth between device and cloud, which means better data security and privacy.
* The hard part is not to detect the changes, but to determine which of these changes matter. If your monitoring solution gives a lot of false alerts, your model will end up being updated much more more frequently than it needs to be.
* The hard part is to ensure that the updated model is working properly.

**How often to Update Your Models**
-
* How often should I update my models?

1. Value of data freshness
* One way to figure out the gain is by training your model on the data from different time windows in the oast and evaluating it on the data from today to see how the performance changes.
* The different in the performance of these versions will give you a sense of the performance gain your model can get from fresher data.
* You might want your experiments to be much more fine-grained, operating not in months but in weeks, days, even hours or minutes.
* Some of the companies with sophisticated ML infrastructure have found enough performance gain to switch their retraining pipeline to every few minutes.

2. Model iteration versus data iteration
* Model iteration = adding a new feature to an existing model architecture or changing the model architecture.
* Data iteration = same model architecture and features but you refresh this model with new data.
* If you find that iterating on your data does not give you much perforamcne gain, then you should spend your resources on finding a better model.
* When your infrastructure is nascent and the process of updating a model is manual and slow, the answer is: as often as you can.
* It's important to run experiment to quantify the value of data freshness to your models.

**Test in Production**
-
* 