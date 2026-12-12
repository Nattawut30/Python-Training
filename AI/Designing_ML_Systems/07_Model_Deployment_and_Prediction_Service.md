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
* 