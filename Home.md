# OkCollege Specification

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

procedure                     | provider service     | description
------------------------------|----------------------|--------------------------------------------------------------------------------------
csv-predict                   | ml-predictor         | Make a prediction using a CSV survey input
json-predict                  | survey-preprocessor  | Make a prediction using JSON survey input
generate-survey-training-csv  | survey-preprocessor  | Generate the survey features and descriptors for prediction algorithms using CSVs
generate-college-training-csv | college-preprocessor | Generate the college features and descriptors for prediction algorithms using CSVs
train-predictor               | ml-predictor         | Train learning model based off current survey entries and college ranking information

## csv-predict

CSV prediction algorithms use

## train-predictor

Calls the predictor to train itself using `learning:survey-training.csv`, `learning:survey-features.csv`, `learning:college-features.csv`, `learning:college-training.csv` and `learning:colleges.csv`.

TODO: In future iterations, this will not be a part of the predictor, but rather a independent service that generates `learning:model*` which is used by the cluster of `ml-predictor`s.

# Redis Keys



# Services
