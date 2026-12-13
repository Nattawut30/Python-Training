**Chapter 07: Model Deployment and Prediction Service**
-
* ML app logic: Data Engineering -> Feature Engineering -> Model -> Metrics.
* Deploy: making your model running and accessible. To be deployed, your model will have to leave the development environment.
* Your model can be deployed to a staging environment for testing or to a production environment to be used by your end users.

```python
# Example of how to use FastAPI to turn your prediction function
# Into a POST end point
@app.route('/predict', methods=['POST'])
def predict():
    X = request.get_json()['X']
    y = MODEL.predict(X).tolist()
    return json.dumps({'y': y}), 200
```

* When an application receives a prediction request from a user, this request is sent to the exposed endpoint, whcih returns a prediction.
* The challenging part is that making your model available to million of users with a latency of milliseconds and 99% uptime.
* Setting up the infrastructure so that the right person can be immediately notified when something goes wrong, figuring out what went wrong and seamlessly deploying the updates to fix what's wrong.
* Exporting a model means converting this model into a format that can be used by another application. Some people call this process "serialization" In PyTorch, use 'torch.onnx.export()' to export your model into ONNX format.

**Machine Learning Deployment Myths**
-
* An ML model can be very different from deploying a traditional software program.

Myth 1: You Only Deploy One or Two ML Models at a Times
* The infrastructure thay have in mind doesn't work for actaul applications, because it can only support one or two models.
* In reality, companies have many ML models.

Myth 2: If We Don't Do Anything, Model Performance Remains the Same
* Software does not age like fine wine, it ages poorly. known as "software rot" or "bit rot"
* ML systems are not immune to it. ML systems suffer from what are known as data distribution shifts, when the data distribution your model encounters in production is different from the data distribution it was trained on.
* ML model likely to perform best right after training and to degrade over time.

Myth 3: You Won't Need to Update Your Models as Much
* "How often can i update my models?"
* A model's performance decays over time, we want to update it as fast as possible. This is an area ML where we shoud learn from existing DevOps best practices.
* Always trying to bring new models into production just as fast as humanly possible.

Myth 4: Most ML Engineers Don't Need to Worry About Scale
* A company of 100 employees has a good chance of serving a reasonable number of users, whose ML applications likely need to be scalable.
* Statistically speaking, an ML engineer should care about scale.

**Batch Prediction Versus Online Prediction**
-
3 main modes of prediction must remember:
* Batch prediction, which uses only batch features.
* Online prediction that uses only batch features (e.g., precomputed embeddings)
* Online prediction that uses both batch features and streaming features. This is also known as streaming prediction.

* Online prediction = when predictions are generated and returned as soon as requests for these predictive arrive. Also known as "on-demand prediction." You enter an English sentence into Google Translate and get back its French translation immediately.
* Synchronous Prediction: predictions are generated in synchronization with requests.
* Batch prediction =  when predictions are generated periodically or whenever triggered. The predictions are stored somewhere, such as in SQL tables or an in-memory data-base, and retrived as needed.
* asynchronous prediction: predictions are generated asynchronously with requests.

Both can make predictions for multiple samples or one sample at a time.

* Features computed from historical data, such as data in databases and data warehouses are batch features.
* Features computed from streaming data in real-time transports are streaming features.
* In batch prediction, only batch features are used. In online prediction, however, it's possible to use both batch features and streaming features.
* Batch features = The mean preparation time of this restaurant in the past.
* Streaming features = In the last 10 minutes, how many other orders they have, and how many delivery people are available.

However, online prediction and batch prediction don't have to be mutually exclusive.

* In many applications, online prediction and batch prediction are used side by side for different use cases. such as food ordering apps like DoorDash and UberEats use this to generate restaurant recommendations.
* Also, with online prediction, you don't have to generate predictions for uses who aren't visiting your site. The compute used to generate your prediction will be wasted!

**From Batch Prediction to Online Prediction**
-
* Give your model an input and it generates a prediction as soon as it receives that input. Most companies do like this while prototyping.
* A problem with online prediction is that your model might take too long to generate predictions.
* compute predictions in advance adn store them in your dataset, and fetch them when requests arrive? this is exactly what batch prediction does. The predictions are precomputed, you don't have to worry about how long it'll take your models to generate predictions.
* Batch prediction is good for when you want to generate a lot of predictions and don't need the results immediatly. You don't have to use all the predictions generated.
* Batch prediction is a workaround for when online prediction isn't cheap enough for isn't fast enough.
* As hardware becomes more customized and powerful and better techniques are being developed to allow faster, cheaper online predictions, online prediction might become the default.

**Unifying Batch Pipeline and Streaming Pipeline**
-
* Batch prediction is largely a product of legacy systems.
* Having 2 different pipeline to process your data is a common cause for bugs in ML production. When the change in one pipeline are not correctly replicated in the other, leading to 2 pipeline extracting 2 different sets of features.
* Some companies use feature stores to ensure the consistency between the batch features used during training and the streaming features used in prediction.

**Model Compression**
-
* If the model you want to deploy takes too long to generate predictions, there are 3 main approaches to reduce its inference latency: make it do inference faster, make the mdoel smaller, or make the hardware it's deployed on run faster.
* The process of making a model smaller is called model compression, and the process to make it do inference faster is called inference optimization. Making models smaller often makes them run faster.

**Low-Rank Factorization**
-
* To repalce high-dimensional tensors with lower-dimensional tensors.
* Compact convolutional filters, where the over-parameterized (having too many parameters convolution filters are replaced with compact blocks to both reduce the number of parameters and increase speed.) used to develop smalelr models with significant acceleration compared to standard models.

**Knowledge Distillation**
-
* A small model (student) is trained to mimic a larger model or ensemble of models (teacher). The smaller model is what you will deploy. Even though the student is often trained after a pretrained teacher, both may also be trained at the same time.
* The advantage of this approach is that it can work regardless of the architectural differences between the teacher and the student networks.
* If you use a pretrained model as the teacher model, training the student network will require less data and will likely to be faster.

**Pruning**
-
* A method originally used for decision trees where you remove section of a tree that are uncritical and redundant for classification.
* Neural networks are over-parameterized and began to find ways to reduce the workload caused by the extrac parameter.
* This helps with reducing the size of a model because pruning makes a neural network more sparse, and sparse architecture tends to require less storage space than dense structure.
* Pruning can be useful as an architectur search paradigm, and the pruned architecture should be retrained from scractch as dense model.

**Quantization**
-
* The most general and commonly used model compression method. It's straighforward to do and generalizes over taks and architectures.
* Reduces a model's size by using fewer bits to represents its parameters.
* It's not only reduces memory footprint but also improves the computation speed.
* Downsides = Reducing the number of bits to represent your numbers means that you can represent a smaller range of values.
* Using quantization during training means that you can use less memory for each parameter, which allows you to train larger models on the same hardware.
* Low-precision training has become increasingly popular, with support from most modern training hardware. Nvidia introduced Tensor Cores, processing units that support mixed-precision training. Google TPUs tensor processing units also support training with Bfloat16 16-bit Brain Floating Point Format.

**Case Study**
-
Roblox on how they scaled BERT to serve 1+ billion daily requests on CPUs. For many of their NLP servives, they needed to handle over 25,000 inferences per second at a latency of under 20 ms.

* They started with a large BERT model with fixed shape input, then replaced BERT with DistillBERT and fixed shape input with dynamic shape input, and finally quantized it.
* The biggest performance boost they got came ffrom quantization. Converting 32-bit floating points to 8-bit integers reduces the latency 7 times and increase throughput 8 times.
* The results here seem promissing to improve latency; however, they should be taken with a grain of salt since there's no mention of chanes in output qualify after each performance improvement.

**ML on the Clound and on the Edge**
-
* 