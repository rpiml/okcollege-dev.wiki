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

All other services leverage these services to operate.

# Remote Procedure Calls

  |   |  
--|---|--
  |   |  
  |   |  
  |   |  
  |   |  
  |   |  
  |   |  
  |   |  
  |   |  
  |   |  


# Services
