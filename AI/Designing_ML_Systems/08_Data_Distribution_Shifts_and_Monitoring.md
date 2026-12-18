**Chapter 08: Data Ditribution Shifts and Monitoring**
-
* Deploying a model isn't the end of the process. A model's performance degrades over time in production. Once a model has been deployed, we still have to continually monitor its performance to detet issues as well as deploy updates to fix these issues.

**Causes of ML System Failures**
-
* A failure happens when one or more expectations of the system is violated.
* In ML system, we care about both its operational metrics and its ML performance metrics.
* Operational expectation violations are easier to detect, as they're usually accompanied by an operational breakage such as a timeout, a 404 error on a webpage, an out-of-memory error, or a segmentation fault.
* ML performance expectation violations are harder to detect as doing so requires measuring and monitoring the performance of ML models in production.
* It's useful to understand why a model,  after proving to work well during development, would failt in production.

**Software System Failures**
-
* Dependency failure = A Software package or a codebase that your system depends on breaks, which leads your system to break. wrong version of dependency is also possible. maintained by a third-party that no longer exists.
* Deployment failure = Deploy the binaries of an older version of your model instead of the current version, or when your systems don't have the right permissions to read or write certain files.
* Hardware failures = your CPUs or GPUs does not behave the way it should. CPUs or GPUs might overheat and break down.
* Downtime or crashing = A component of your system runs from a server somewhere such as AWS or a hosted service, and that server is down, your system will down too.
* Distribution system = the workflow scheduler or orchestrator makes a mistake, or related to the data pipeline, where data from multiple sources is joined incorectly or the wrong data structures are being used.

**ML Specific Failures**
-
* Mostly on ML Systems such as, data collection and processing problems, poor hyperparameters, changes in the training pipeline not correctly replicated in the inference pipeline and vice verca, data distribution shifts, edge cases, and degenerate feedback loops.

1. Production data differing from training data
* When the model is able to generate accurate predictions for unseen data, we say that this model "generalizes" to unseen data.
* The test data that we use to evaluate a model during development is supposed to represent unseen data, and the model performance on the test data is supposed to give us an idea of how well the model will generalize
* It's essential for the training data and the unseen data to come from a similar distribution. If the unseen data comes from a different distribution, the model might not generalize well.
* The train-serving skew: A model that does great in development but performs poorly when deployed.
* Things change. Data distributions shift. a lot factors impacts on the data. A large percentage of what might look like data shifts on monitoring dashboards are caused by internal errors, such as bugs in the data pipeline, missing values incorrectly inputted, incossitencies between the features extracted during training and inference.

2. Edge cases
* Self-driving car seller told you that it can drive you 99.99% of the time, but the other 0.01% of the time, it might get into a catastrophic accident that can leave you permanently injured or even dead.. are you still buying that?
* An ML model that performs well on most cases but fails on a small number of cases might not be usable if these failures cause catastrophic consequences.
* Edges cases are the data samples so extream that they cause the model to make catastrophic mistakes.
* An outlier can cause a model to perform unusally poorly, which makes it an edge case.
* It might be good to remove outliers as it helps your model to learn better decision boundaries and generalize better to unseen data. 

3. Degenerate feedback loops
* The feedback can be used to extract natural labels to evaluate the model's performance and train the next iteration of the model.
* A degenerate feedback loop = can happen when the predictions themselves influence the feedback, which, in turn, influences the next iteration of the model.
* Very common in tasks with natural labels from users, such as recommender systems and ads click-through-rate prediction.
* At worse, they can perpetuate and magnify biases embedded in data, such as biasing against candidates without feature X.

4. Detecting degerate feedback loops.
* When a system is offline, degenerate feedback loops are difficult to detect. Degenerate loops result from user feedback, and a system won't have users until it's online.
* Aggregate diverity and average coverage of long-trail items proposed can help you measure the diversity of the outputs of a recommender system. Low scores mean that the outputs of your system are homogeneous, which might be caused by popularity bias.
* Once the system is in production and you notice that its prediction become more homogenous over time, it likely suffers from degenerate feedback loops.

5. Correcting degenerate feedback loops.
* Randomization in the prediction can reduce their homogeneity. It could costs user experience.
* If the position in which a prediction is show affects its feedback in any way, you might want to encode the position information using positional features. Positional features can be numerical or Boolean. Positional features are different from "positional embeddings"
* When recommend system in music top 5, the top or the first song likely to be clicked then the rest. and when the clients clicked, it gonna recommend other top 5 songs and the top or the first song gonna get clicked again. It caused biases.

**Data Distribution Shifts**
-
* Refers to the phenomenon in supervised learning when the data a model works with chanes over time, which causes this model's predictions to become less accurate as time passes.
* The distribution of the data the model is trained on is called the source distribution. The distribution of the data the model runs inference on is called the target distribution.

**Types of Data Distribution Shifts**
-
* To develop efficient algorithms to detect and address data shifts requires understanding the causes of those shifts.
* P(Y|X) denotes the conditional probability of an output given an input. P(X) denotes the probability density of the input. P(Y) denotes the probability density of the output. 

1. Covariate shift = P(Y|X)
* A covariate is an independent variable that can influence the outcome of a given statistical trail but which is not of direct interest.
* Covariate shifts can happen due to biases during the data selection process, which could result from difficulty in colelcting examples for certain classes.
* Covatiate shifts can also be caused by the model's learning process, especially through active learning.
* Estimate the density ratio between the real-world input distribution and the training input distribution, then weight the training data according to this ratio and train an ML model on this weighted data.
* Attemps to help models learn representations of latent variables that are invariant across data distributions, but im not aware of theor adoption in the industry.

2. Label shift
* A prior shift, prior probability shift, or target shift, is when P(Y) changes but P(X|Y) remains the same.
* Because label shift is closely related to covatiate shift, methods for detecting and adapting models to label shifts are similar to covariate shift adaptation methods.

3. Concept drift
* When the input distribution remains the same but the conditional distribution of the output given an input changes.
* same input, different output.
* Concept drifts are clclic or seasonal.

**General Data Distribution Shifts**
-
* Feature change such as when new features are added, older features are removed, or the set of all possible values of a feature changes.
* Label Schema change is when the set of possible values for Y change. A scheme describes the structure of the data, so the label schema of a task describes the structure of the labels of that task.
* With classification tasks, label schema change could happen because you have new classes.
* There's no rule that says that only one type of shift should happen at one time. A model might suffer from multiple type of drift, which makes handling them a lot more difficult.

**Detecting Data Distribution Shifts**
-
* Monitoring your model's accuracy related metrics accuracy.
* Accuracy related metrics work by comparing the model's predictions to ground truth labels.
* Having access to lalbels within a reasonable time window will vastly help with giving you visibility into your model's performance.
* Most drift detection methods focus on detecting changes in the input distribution, especially the distributions of features, as we discuss in detail in this chapter.

1. Statistical methods
* You can compute the median and variance of the values of a feature during inference and compare them to the metrics computed during training.
* Two-sample hypethesis test = a test to determine whether the difference between two populations is statistically significant, then the probability that the difference is a random fluctuation.
* A basic two-sample test is the Kolmogorov-Smirnov test, also known as the K-S or KS test. It doesn't require any parameters of the underlying distribution to work. It can only be used for one data.
* Reducing the dimensionality of your data before performing a two-sample test on it.

**Time scale windows for detecting shifts**
-
* Spatial shifts are shifts that happen across access points, such as your application gets a new group of users or your application is now served on a different type of device.
* Temporal shifts are shifts that happen over time. To detect temporal shifts, a common apprach is to treat input data to ML applications as time-series data.
* When dealing with temporal shifts, the time scale window of the data we look at affects the shifts we can detect.
* Sliding statistics are computed within a single time scale window an hour.
* Cumulative statistics are continually updated with more data, the sliding accuracy is reset, whereas the cumulative sliding accuracy is not.
* Working with data in temporal space makes things so much more complicated requiring knowledge of time-series analysis
* The shorter your time scale window, the faster you'll be able to detect changes in your data distribution.
* You can compute the data statistics you care about hourly, then merge these hourly statistics chunks into daily views.

**Addressing Data distribution Shifts**
-
* How companies address data shifts depends on how sophisticated their ML infrastructure setups are.
* They will need to adapt their models to the shifted distributions or to replace them with other solution.
* How to determine the optimal frequency to retrain your model is  an important decision that many companies still determine based on gut feelings instead of experimental data.
* The first appoach = currently dominates research: train models using massive datasets.
* The second approach = To adapt a trained model to a target distribution without requiring new labels.
* The third approch = retrain your model using the labeled data from the target distribution. Retraining can mean retraining your model from scratch on both the old and new data or continuing training the existing model on a new data. The latter approach is also called fine-tuning.
* You might need to run experiment to figure out which retraining strategy works best for you.
* The difference is that with transfer learning, you don't retrain the base model from scatch for the second task. However, to adapt your model to a new distribtion, you might need to retrain your model from scatch.
* You might want to design your system to make it easier for it to adapt to shifts.
* Detecting a data shift is hard, but determining what causes a shift can be even harder.

**Monitoring and Observability**
-
* Monitoring = the act of tracking, measuring, and logging different matrics that can help us determine when something goes wrong.
* Observability = setting up our system in a way that gives us visibility into our system to help us investigate what went wrong. Observability is part of monitoring.
* For ML systems, the system health extends beyond the system uptime. If your ML system is up but its predictions are garbage, your users are not going to be happy. Another class of metrics you'd want to monitor are ML specific metrics that tell you the health of your ML model.

**ML Specific Metrics**
-
* 4 artifacts to monitor: a model's accuracy-related metrics, predictions, features, and raw inputs.
* The deeper into the pipeline an artifact is, the more transformations it has gone through, which makes a change in that artifact more likely to be caused by errors in one transformation.

1. Monitoring accuracy-related metrics
* Accuracy-related metrics are the most direct metrics to help you decide whether a model's performance has degraded.
* Even if the feedback can't be used to infer natural labels directly, it can be used to detect changes in your ML model's performance
* It's also possible to engineer your system so that you can colelct user's feedback. For example, Google Translate has the option for users to upvote or downvote a translation.

2. Monitoring predictions
* Prediction is the most common artifact to monitor.
* You can monitor predictions for distribution shifts. Because predictions are low dimensional, it's also easier to compute two-sample tests to detect whether the prediction distribution has shifted.
* Changes in accuracy-related metrics might not become obvious for days or weeks, whereas a model predicting all False for 10 minutes can be detected immediately.

3. Monitoring features.
* ML monitoring solutions in the industry focus on tracking changes in features, both the features that a model uses as inputs and the intemediate transformations from raw inputs into final features.
* Feature validation: ensuring that your features follow an expected schema. The expected schemas are usually generated from training data or from common sense.

Check for given feature:
* IF the min, max, or median values of a feature are within an acceptable range.
* IF the values of a feature satisfy a regular expression format.
* IF all the values of a feature belong to a predefined set.
* IF the values of a feature are always greater than the values of another feature.

* Features are often organized into tables each column representing a feature and each row representing a data sample. Feature validation is also known as table testing or table validation. Some call them unit tests for data.
* Beyond basic feature validation, you can also use two-sample tests to detect whether the underlying distribution of a features has shifted.

Four major concerns when doing feature monitoring:
* A company might have hundreds of mdoels in productionm and each model uses hundreds, if not thousands of features.
* While tracking feature is useful for debugging purposes, it's not very useful for detecting model performance degradation.
* Feature extraction is often done in multiple steps such as filling missing values and stadnardization, using multiple libraries such as pandas, Spark, on multiple services such as BigQuery or Snowflake.
* The schema that your features follow can change over time.

4. Monitoring raw inputs
* Many ML workflows are set up today also makes it impossible for ML engineers to get direct access to raw input data, as the raw input data is often managed by a data platform team who processes and moves the data to a location like a data warehouse, and the ML engineers can only query for data from that data warehouse where the data is already partially processed.

**Monitoring Toolbox**
-
* three pillars of monitoring: metrics, logs, and traces.
* traces are a form of logs and metrics can be computed from logs.

1. Logs
* Software system rely on logs to record events produced at runtime. An event is anything that can be of interest of the system developers, either at the time the event happens or later for debugging and analysis purposes.
* "If it moves, good or errors, we track it."
* The hard part might not be in detecting when something happend, but where the problem was.
* When we log an event, we want to make it as easy as possible for us to find it later. maybe give each process a unique ID. this will allows us to search for the log messages associate it.
* Another use case of ML in log analysis is that when a service fails, it might be helpful to know the probability of related services being affected.

2. Dashboards
* Congrats to visual learners. A picture is worth a thousand words.
* dashboards is to make monitoring accessible to non teachnical fields.
* You may still need an experience and statistical knowledge.
* Excessive metrics on a dashboard can also be counterproductive a phenomenon knows as dashboard rot.

3. Alerts
* It's neccesary to alert the right people about it.
* An alert policy: You might want to be notified when a model's accuracy is under 90%, or that the HTTP response latency is higher than a second for at least 10 minutes.
* Notification channels: You migt want to be notified and reached responsible people when they're not on these monitoring services. You might configures your alerts to be sent to an email address such as position@yourcompanyemial.com, or to post on Slack channel.
* A descriptions fo the alerts: Make a person understand as possible. Must be detailed.

* Be carefl on alert fatigures! It's important to set a meaningful conditions so that only critical alerts are sent out.

**Observability**
-
* Software system gone more complex everyday. When something goes wrong, a team can no longer just break apart their system to find out. The team has to rely on external outputs of their system to figure out what's going on internally.
* "Better visibility into understanding the complex behavior of software using outputs collected from the system at run time"
* Telemetry: A system's outputs collected at runtime are also called telemetry.  basically means "remote measures". In the monitoring context, it refers to logs and metrics collected from remote components such as cloud services or applications run on customer devices.
* It's about instrumenting your system in a way to ensure that sufficient information about a system's runtime is collected and analyzed.
* You need to have logged your system's outputs using tags and  other identifying keywords to allow these outputs to later be sliced and diced along different dimension of your data.
Interpretability is also important. You should be able to interpret which feature contributes the most of all the wrong predictions made over the last hour will help with figuring out what went wrong with the system and how to fix ti.
