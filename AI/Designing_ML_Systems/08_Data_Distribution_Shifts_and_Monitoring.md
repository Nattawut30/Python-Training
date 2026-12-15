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
* 