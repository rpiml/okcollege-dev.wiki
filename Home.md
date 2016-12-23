# OkCollege

Machine learning for college discovery.

* [Introduction](#introduction)
* [Architecture Overview](#architecture-overview)
* [Remote Procedure Calls](#remote-procedure-calls)
* [Distributed Events](#distributed-events)
* [Redis Keys](#redis-keys)
* [Services](#services)

# Introduction

OkCollege is an online service that allows high school students to fill out
a short survey and discover colleges that have the highest predicted
satisfation.

This wiki is designed mostly to get developers up to speed understanding the project and it's architecture, to get predictions for your own survey results, check out [okcollege.io](https://okcollege.io).

## User Flow

High school student flow...  
1. Student fills in high school student survey  
2. Student receives prediction for colleges with highest satisfaction  
3. Student filters colleges and adds additional information to narrow the search  

Alumni flow...  
1. Alumni fills in alumni survey  
2. Alumni receives prediction and thank you for providing useful information
   for high school students.  

## Service Flow

The [web-client](#web-client) and [web-api](#web-api) services are exposed to each user that visits the site. Together, they present a user interface generated from [survey.json](#survey.json) to the user. At the conclusion of the survey, the user queries against the api to receive a prediction for their survey. This causes the [web-api](#web-api) to use the [learning:json-predict](#learning:json-predict) RPC (remote prodedure call) to receive a prediction. This prediction is then sent back the user, where the [web-client](#web-client) displays the results to the user and allows tem to explore further.

# Architecture Overview

OkCollege is built using a microservice architecture. Each microservice uses
core services to communicate. The core services are...

* **postgres** - SQL Database, used for storing user/survey information
* **redis** - Distributed key store, used for storing data shared between microservices
* **rabbitmq** - Distributed message queuing system, used for inter-service communication and job queuing
* **nginx** - Used as a reverse-proxy for public facing API calls and serving the website

All other services leverage these core services to operate. If communication between two services is needed, an RPC (remote procedure call) should be used. Information that is shared between services can be accessed via redis. For data that is not accessed often and is user-specific, postgres is used.

# Remote Procedure Calls

procedure                              | provider service     | description
---------------------------------------|----------------------|--------------------------------------------------------------------------------------
learning:csv-predict                   | ml-predictor         | Make a prediction using a CSV survey input
learning:json-predict                  | survey-preprocessor  | Make a prediction using JSON survey input
learning:generate-survey-training-csv  | survey-preprocessor  | Generate the survey features and descriptors for prediction algorithms using CSVs
learning:generate-college-training-csv | college-preprocessor | Generate the college features and descriptors for prediction algorithms using CSVs
learning:train-predictor               | ml-predictor         | Train learning model based off current survey entries and college ranking information

## learning:csv-predict

CSV prediction algorithms use `learning:model:*` (or if the predictor is the trainer, any memory from the training phase) to convert an input survey csv to an output college ranking csv.

See  [input survey csv example](https://github.com/rpiml/okcollege-service-tests/blob/master/src/spec/ex1/sample_input_prediction.csv) and [output college ranking csv example](https://github.com/rpiml/okcollege-service-tests/blob/master/src/spec/ex1/sample_output_prediction.csv).

## learning:json-predict

This procedure takes an input survey json object and converts it into an json prediction output which contains ordered college rankings. This method currently internally calls csv-predict, and thus is handled by the `survey-preprocessor`.   

See [input survey json](https://github.com/rpiml/okcollege-service-tests/blob/master/src/spec/ex1/form_predict.json) and [output prediction json](https://github.com/rpiml/okcollege-service-tests/blob/7df2bc56a78937843f048db4f3e65f248bbb5fb7/src/spec/ex1/sample_output_prediction.json).

## learning:generate-survey-training-csv

This procedure generates `learning:model*` using database entries from previous surveys. If the predictor is the trainer, then this loads the model into the predictor.

## learning:generate-college-training-csv

## learning:train-predictor

Calls the predictor to train itself using `learning:survey-training.csv`, `learning:survey-features.csv`, `learning:college-features.csv`, `learning:college-training.csv` and `learning:colleges.csv`.

TODO: In future iterations, this will not be a part of the predictor, but rather a independent service that generates `learning:model:*` which is used by the cluster of `ml-predictor`s.

# Distributed Events

Distributed events use rabbitmq's PUBSUB model and should be used whenever events are released that many services are interested in, or it is unclear what services are interested.

event name                              | description
----------------------------------------|----------------------------------------
learning:survey-training-csv-generated  | Survey training csv has been generated
learning:college-training-csv-generated | College training csv has been generated
learning:prediction-made                | A prediction has been made


# Redis Keys

key name                      | description
------------------------------|---------------------------------------------------------------
learning:survey-training.csv  | Survey training data for prediction algorithms
learning:survey-features.csv  | Survey feature labels for prediction algorithms
learning:college-training.csv | College ranking information for prediction algorithms
learning:college-features.csv | College data feature labels for prediction algorithms
learning:colleges.csv         | Labels and aliases for college data
survey.json                   | Main survey, defining document for features and user interface


## learning:survey-training.csv  

[Example survey-training.csv](https://github.com/rpiml/okcollege-service-tests/blob/master/src/spec/ex1/survey_training.csv)

## learning:survey-features.csv  

[Example survey-features.csv](https://github.com/rpiml/okcollege-service-tests/blob/master/src/spec/ex1/survey_features.csv)

## learning:college-training.csv

[Example college-training.csv](https://github.com/rpiml/okcollege-service-tests/blob/master/src/spec/ex1/college_training.csv)

## learning:college-features.csv

[Example college-features.csv](https://github.com/rpiml/okcollege-service-tests/blob/master/src/spec/ex1/college_features.csv)

## learning:colleges.csv         

## survey.json                   

*Note: This was formally known as `form.json`*

[Example survey.json](https://github.com/rpiml/okcollege-service-tests/blob/master/src/spec/ex1/form.json)


# Services

service name        | description
--------------------|-------------------------------------------------------------------------------------
ml-predictor        | Handles CSV predictions (and in some cases training)
survey-preprocessor | Preprocesses survey information to CSVs
web-client          | Presents the user interface to users
web-api             | Handles all AJAX requests from the web client, used for giving predictions to client


## ml-predictor        

Creates predictions using CSV model data at `learning:models*`.

## survey-preprocessor

Preprocesses json surveys into csvs that can be used by the `ml-predictor`.

## web-client          

Displays a user interface to users.

## web-api             

Exposes an HTTP API for users to get predictions or retrieve college information.
