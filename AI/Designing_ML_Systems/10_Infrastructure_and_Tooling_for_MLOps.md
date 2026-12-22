**Chapter 10: Infrastructure and Tooling for MLOps**
* ML systems are complex. The more complex a system, the more it can benefit from good infrastructure.
* Infrastructure, when set up right, can help automate processes, reducing the need for specialized knowledge and engineering time.
* Every company's infrastructure needs are different. The infrastructure required for you depends on the number of applications you develop and how specialized the applications are.

Self-drivinh cars have unique accuracy and latency requirements. The algorithm must be able to respond within milliseconds and its accuracy must be near-perfect since a wrong prediction can lead to serious accidents.

* It's common that part of specialized infrastructure is later made public and adopted by other companies.
* Reasonable scale refers to companies thatwork with data in the order of gigabytes and terabytes, instead of petabytes a day.
* Infrastructure is the set of fundamental facilities and systems that support the sustainable functionality of households and firms.

1. Storage and compute: where data is collected and stored. The compute layer provides the compute needed to run your ML workloads like training a model
2. Resource Management: Comprising tools to schedule and orchestrate your work loads to make the most out of your available compute resources.
3. ML platform: Aiding the development of ML applications such as model stores, feature stores, and monitoring tools.
4. Development environment: dev environment; it is where code is written and experiments are run. Code needs to be versioned and tested. Experiments need to be tracked.

Two companies have the exact same infrastructure needs, their resulting infrastructure might look different depending on their appoaches to build versus buy decision.

**Storage and Compute**
-
1. Storage layer: is where data is collected and stored. HDD + SSD
* Your storage later can be on-prem in a private data center or on the cloud.
* Data storage has become so cheap that most companies just store all the data they have without the cost.
2. Compute layer: refers to all the compute resources a company has access to and the mechanism to determine how these resources can be used.
* The amount of compute resources available determines the scalability of your workloads.
* The compute layer can usually be sliced into smaller compute units to be used concurrently.
* A compute unit can be created for a specific short-lived job. The unit will be eliminated after the job finishes.
* The compute layer doesn't always use threads or cores as compute units. There are compute layers that abstract away the notions of cores and use other units of computation.
* To execute a job, you first need to load the required data into your compute unit's memory, then execute the required operations, addition, multiplication, division, convolution on that data.

Therefore, a compute unit is mainly characterized by two metrics: how much memory it has and how fast it runs an operation.
* The memory metric can be specified using units like GB, and it's generally straight forward to evaluate.
* Some companies care not only how much memory a compute unit has but also how fast it is to load data in and out of memory.
* The operation speed is more contentious.
* You'd want to have your utilization rate as high as possible. Utilization also depends on how fast you can load data into memory to perform the next operation hence the importance of I/O bandwidth.
* When evaluating a new compute unit, it's important to evaluate how long it will take this compute unit to do common workloads.
* vCPU = virtual CPU and which, for practical purposes, can be though of as half a physical core.

**Public Cloud Versus Private Data Centers**
-
* Companies can pay cloud providers like AWS and Azure for the exact amount of compute they use.
* Cloud compute makes it extreamly easy for companeis to start building without hacing to worry about the compute layer.
* It's convenient to be able to just add more compute or shut down instances as needed most cloud providers. Even that do that automatically for you reducing engineering operational overhead.
* Keep in mind that cloud compute is elastic but not magical. It does not actually have infinite compute. Most cloud provides offer limits on the compute resources you can use at a time.
* Having a lot of compute resources doesn't mean that it's always easy to use them, especially if you have to work with spot instances to save cost.
* Cloud spending accounts for approximately 50% cost of revenue of these companies.

Getting started with the cloud is easy, moving away from the cloud is hard. More nad more companies are following a hybrid apporach: keeping most of their workloads on the cloud but slowly increasing their investment in data centers.

Multicloud strategy: Spreading their workloads on multiple cloud providers. This allows companies to architecture their systems so that they can be compatible with multiple clouds, enabling them to leverage the best and most cost-effective technologies available instead of being stuck with the services provided by a single cloud provider, we called it "vender lock-in".

* It's incredibly hard to move data nd orchestrate workloads cross clouds. Multicloud just happends because difference parts of the organization operation independently, and each part makes their own cloud decision.

**Develpoment Environment**
-
* 