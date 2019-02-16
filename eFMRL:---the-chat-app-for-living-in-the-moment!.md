enSeven's final project is a chat application called **eFMRL**. 

The product idea: a chat application that only keeps the last few messages. With this constraint, users can focus on what is going on in the given moment -- or very narrow time window.

The architecture includes:

### Client Layer:
* a _React.js_-based web client
* a _React Native_-based phone client

### Server Layer:
* clients talk to a _Socket.io_ server providing chat rooms
* which is deployed to a _Docker_ container
* which is hosted on _AWS ECS_ (Elastic Container Service)
* which auto-deploys based on changes to a _GitHub_ repo
* and managed by _AWS FarGate_ container service

### Persistence Layer:
The Socket.io chat server POSTs and GETs data when necessary:
* by calling routes exposed via _AWS API Gateway_
* which invoke  _serverless AWS Lambda Functions_
* which manage the routes that persist or retrieve data from a _DynamoDb_ key-value pair database instance.


 