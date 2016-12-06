TODO indicate how the ml predictor can pull the redis files for output.

TODO indicate how the ml-predictor acts as an RPC (server?) to respond to requests.

TODO link to code example

The ML-Predictor or ML-Training will pull the Redis files with the queries parsed from the RabbitMQ sender. The Redis files are well-preprocessed data for training. The RabbitMQ client could send the information including all the keys in Redis that indicates which training data set will be used, and where the training model should be stored with a specific key.

The basis commands which are visible to the RabbitMQ client include the training, prediction and enhancing the model. The usages are listed as following:

1. -train <colleges> <students> <preferences> <model>
2. -predict <model> <colleges> <student> <k> <preference>
3. -enhance <model> <colleges> <students> <preferences> <enhance>

All the parameters are required, each of which is a key stored in the Redis, or a key assigned to the ML-Training to save the training result in Redis and the corresponding value (e.g. parameters in a linear model). For example, the <colleges> should be a key assigned to the colleges training data. It might be a csv file, or a serializable object in Java for efficient access and data reconstruction. 

* Training: Both the colleges and the students with their preferences over colleges are used as training data. The learned model will be stored with the specific key assigned to the Redis database.

* Prediction: Predictions are made based on the trained model and newly coming example. The parameter <k> indicates that the predictor can only provide top-k recommendation for the student. The predicted result are actually indices of colleges, with the most preferred one list on the top-most, and stored in the Redis with an assigned key.

* Enhancement: With additional data collected later on, the trainer could be improved or enhanced using new data based on the previous model. It's beneficial in real-time application with better predictions.

The ML-Predictor responds an RPC for requesting the training model, or the prediction with some unknown instance in the training stage. 