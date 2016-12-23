# OkCollege

Machine learning for college discovery.

* [Introduction](#introduction)
* [Architecture Overview](#architecture-overview)
* [Remote Procedure Calls](#remote-procedure-calls)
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

## csv-predict

CSV prediction algorithms use `learning:model*` (or if the predictor is the trainer, any memory from the training phase) to convert an input survey csv to an output college ranking csv.

See  [input survey csv example](https://github.com/rpiml/okcollege-service-tests/blob/master/src/spec/ex1/sample_input_prediction.csv) and [output college ranking csv example](https://github.com/rpiml/okcollege-service-tests/blob/master/src/spec/ex1/sample_output_prediction.csv).

## json-predict

This procedure calls

## generate-survey-training-csv

## generate-college-training-csv

## train-predictor

Calls the predictor to train itself using `learning:survey-training.csv`, `learning:survey-features.csv`, `learning:college-features.csv`, `learning:college-training.csv` and `learning:colleges.csv`.

TODO: In future iterations, this will not be a part of the predictor, but rather a independent service that generates `learning:model*` which is used by the cluster of `ml-predictor`s.

# Redis Keys



# Services
