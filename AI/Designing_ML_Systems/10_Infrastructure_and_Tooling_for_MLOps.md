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
* The dev environment consists of the following components: IDE (Integrated development environment), versioning, and CI/CD.
* If you have time to set yup only one piece of infrastructure well, make it the development environment for you.
* The dev environment is where engineers where engineers work, improvements in the dev environment translate directly into inprovements in engineering productivity.

**Dev Environment Setup**
-
* Set up all the tools that can make it easier for engineers to do their job.
* The dev environment should also be set up with a CI/CD test suite to test your code before pushing it to the staging, or production environment.

1. IDE
* The editor wher eyou write your code. VS Code, Vim, Neovim.
* They can be browser-based, which means they run in browser as well such as AWS cloud 9.
* Notebook IDE = Jupyter Notebook and Google Colab. You can include arbitrary artifacts such as images, plots, data in nice tabular formats.
* Notebook's statefulness allows you to execute cells out of orderm making it hard to reproduce a notebook.

**Standardizing Dev Environments**
-
* check out the package manager: the version of the package must be related, correlated, and the same with co-worker.
* Be clear specific on the version: Python 3.14, torch 3.15.35.7.
* Using a cloud dev environment with a local IDE.
* It's hard to forcing everyone to use the same IDE.
* Having your dev environment on the cloud reduces the gap between the dev environment and the production environment. Bring your dev environment to the cloud.

**Dev to Production: Containers**
-
* A production service, on the other hand, might be spread out on multiple instances. The number of instances changes from time to time depending on the incoming workloads, which can be unpredictable at times.
* You'd have to spin up and shut down instances yourself, but most public cloud have taken care of the autoscaling part.
* When a new instance is allocated for your workload, you'll need to install dependencies using a list of predefined instructions.
* Two key concepts in Docker are image and container. Running all the instructions in a Dockerfile gives you a Docker image. If you run this Docker image, you get back a docker container. you can think of a Dockerfile as the receipe to construct a mold, which is a Docker image. From this mold, you can create multiple running instances; each is a Docker container.
* If you have 100 microservices and  each microservices requirs its own container, you might 100 containers running at the same time.

**Resource Management**
-
* Resource management back then centered around how to make the most out of limited resources.
* Increasing resources for one application could mean decreasing resources for other applications, and complex logic was required to maximize resource utilization, even if that meant requiring more engineering time.
* How to use resource cost effectively? <- new modern way.

**Cron, Schedulers, and Orchestrators**
-
* Scheduling reprtitive jobs to run at fixed times is  exactly what cron does. This is also all that cron does: run a script at a predetermined time and tell you whether the job succeeds or fails. It doesn't care about the dependencies between the jobs it runs.
* You can run job A after job B with cron but you can't schedule anything complicated like run B if A succeeds and run C if A fails.
* Steps in an ML workflow might have complex dependency relations with each other.
* Most workflow management tools require you to specify your workflows in a form of DAGs.
* Schedulers are cron programs that can handle dependencies. It takes in the DAG of a workflow and schedules each step accordingly.
* Schedulers should also optimize for resource utilization since they have information on resources available, jobs to run, and resources needed for each job to run.

Schedulers are often used for periodical jobs, whereas orchestrators are often used for services where you have a long-running server that respond to requests.

**Data Sciece Workflow Management**
-
* Instead of focusing on individual jobs, focus on the workflow as a whole.

Example of an Airflow workflow:

```python
from datetime import datetime, timedelta

from airflow import DAG
from airflow.operators.bash import BashOperator
from airflow.providers.docker.operators.docker import DockerOperator

dag = DAG(
    'docker_sample',
    default_args={'retries': 1},
    schedule_interval=timedelta(minutes=10),
    start_date=datetime(2021, 1, 1,),
    catchup=False,
)

t1 = BashOperator(task_id='print_date', bash_command='date', dag=dag)
t2 = BashOperator(task_id='sleep', bash_command='sleep 5', retries=3, dag=dag)
t3 = DockerOperator(
    docker_url='tcp://localhost:2375', # set your docker URL
    command='/bin/sleep/ 30',
    image='centos:latest',
    network_mode='bridge',
    task_id='docker_op_tester',
    dag=dag
)

t4 = BashOperator(
    task_id='print_hello',
    bash_command='echo "hello word!",
    dag=dag
)

t1 >> t2
t1 >> t3
t3 >> t4
```
* If you want to run the same model with different learning rates, you will have to create different workflows.
* You are still need to deal with the Dockerfiles and register your docker with your workflow is perfect.

The maindrawback of Argo, other than its messy YAML files, is that it can only run on K8s clusters, which are only available in production.

Enter Kubeflow and Metaflow, the two tools that aim to help you run the workflow in both dev and prod environment by abstracting away infrastructure boilerplate code usually needed to run Airflow or Argo.

In Kubeflow, while you can define your workflow in Python, You still have to write a Dockerfile and a YAML file to specify the specs of each component before you can stitch them together in a Python workflow.

When you're ready to run with the large dataset on the cloud, simply add @batch decorator to execute it on AWS Batch.

```python
# Example: sketch of a recommender system that uses an ensemble of two models.
# Model A will be run on your local machine and model B will be run on AWS.

class RecSysFlow(FlowSpec):
    def start(self):
        self.data = load_data()
        self.next(self.fitA, self.fitB)

# fitA requires a different version of NumPy compared to fitB
@conda(libraries={"scikit-learn": "0.21.1", "numpy": "1.13.0"})
@step
def fitA(self):
    self.model = fit(self.data, model="A")
    self.next(self.ensemble)

@conda(libraries={"numpy": "0.9.8"})
# Requies 2 GPU of 16GB memory
@batch(gpu=2, memory=16000)
@step
def fitB(self):;
    self.model = fit(self.data, model="B")
    self.next(self.ensemble)

@step
def ensemble(self, inputs):
    self.outputs = (
        (inputs.fitA.model.predict(self.data) + inputs.fitB.model.predict(self.data)) / 2
        for input in inputs
    )
    self.next(self.end)

def end(self):
    print(self.outputs)
```

**ML Platform**
-
* Evaluating a tool for each of these categories depends on your use case. However, here are two general aspects you might want to keep in mind:

Whether the tools works with your cloud provider or allows you to use it on your own data center. Whether it's open source or a managed service. 

**Model Deployment**
-
* Once a model is trained and tested, you want to make its predictive capabillity accessible to users.
* A deployment service can help with both pushing your models and their dependencies to production and exposing your models as endpoints.
* When looking into a deployment tool, it's important to consider how easy it is to do both online prediction and batch prediction with the tool.
* When choosing a deployment service, you might want to check whether this service makes it easy for you to perform the tests that you want.

**Model Store**
-
* The model being used in production right now is not the same model that she has locally. Perhaps she uploaded the wrong model binary to production?
* The model being used in production is correct, but the list of features used is wrong. Perhaps she forgot to rebuild the code locally before pushing it to production?
* The model is correct, the feature list is correct, but the featurization code is outdated.
* The model is correct, the feature list is coorect, the featurization code is correct, but something is wrong with the data processing pipeline.

8 types of artifacts that you might want to store:
* Model Definition = the actual information needed to create the shape of the model.
* Model Parameters = the actual values of the parameters of your model.
* Featurize and Predict Functions = provide the instruction to do so. The functions are usually wrapped in endpoints
* Dependencies = the packages that needed to run your model are usually packaged together into a container.
* Model Generation Code =  the code that specifies how your model was created.
* Data = the pointers to the location where the data is stored or the name/version of your data.
* Experiment Artifacts = thr artifacts generated during the model development process as discussed.
* Tags = the tags to help with the model discovery and filtering such as owner person or the team

**Feature store**
-
1. Feature management
* A company might have multiple ML models, each model using a lot of features.

2. Feature Computation
* Feature Engineering logic, after being defined, needs to be computed.

3. Feature Consistency
* The training pipeline extracts batch features from historical data and the inference pipeline extracts streaming features.

A key selling point of modern features stores is that they unify the logic for both batch features and streaming features.

**Build Versus Buy**
-
* Moving your data from your applications to your vendor, and moving predictions from the vendor back to your users. The rest of your infrastructure is managed by your vendor.
* Some people think that building is cheaper than buying, which is not neccesary the case.