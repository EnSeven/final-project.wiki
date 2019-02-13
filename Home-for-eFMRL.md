enSeven's final project is a chat application called **eFMRL**. 

The product idea: a chat application that only keeps the last few messages. With this constraint, users can focus on what is going on in the given moment -- or very narrow time window.

The architecture includes:

### Client Layer:
* a React.js-based web client
* a React Native-based phone client

### Server Layer:
* both of which talk to a Socket.io server providing chat rooms
* which is deployed to a Docker container
* which is hosted on AWS ECS (Elastic Container Service)
* which auto-deploys based on changes to a GitHub repo
* and managed by AWS FarGate container service

### Persistence Layer:
The Socket.io chat server POSTs and GETs data when necessary:
* by calling routes exposed via AWS API Gateway
* which invokes AWS Lambda Functions
* which manage the routes that persist the data or retrieve it by chat room.


 