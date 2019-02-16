## The Persistence Layer / Database Team 
Chris Kozlowski and Kevin O'Halloran

Using the serverless CLI and the AWS Lambda service, we built several trial Node.js projects for managing our lambda functions and database tables.

We made extensive use of AWS services including: 
* **IAM Management** for account management and permissions 
* **DynamoDB** for persistence 
* **CloudWatch** for logging
* **API Gateway** for exposing API endpoints coded up in our Node.js project 
* **AWS Lambda** for managing our serverless lambda functions
* **serverless CLI**
* **AWS SDK for Node.js**

### Operational Overview:

##### Overall API Server and Database Architecture
- Implemented with DynamoDB, Lambda Functions, and API Gateway through Amazon Web Sevices (AWS).
- Utilizes the Serverless Node.js framework for building and deployment

##### serverless.yml
- This file allows us to build templates for services in AWS or other cloud services providers.
- When deployed, this template is used to automatically create or manage the resources and services in AWS.

##### DynamoDB
- NoSQL database architecture provided through AWS.
- Accessable through RESTful calls and can pass data with a pre-defined parameters object.
 
##### Lambda Functions
- These functions take advantage of AWS's 'function-as-a-service' abilities.
- Functions are triggered by travelling to it's route defined in API Gateway. 

##### API Gateway
- Tracks routes, subroutes, and query strings
- Invokes the Lambda function for that route when the route is called.

### Challenges included:
* Weather! We were hit by the biggest Seattle snowstorms in decades right in the middle of the project. Both of us were without power for long stretches.
* Getting up-to-speed on using the various AWS services
* Learning the serverless CLI -- which we quickly both came to really like so not really an "issue"...
* serverless.yml correct syntax -- incorrect indenting breaks the build, and figuring out the right syntax for everything was tricky.
* odd behavior in AWS. For example, redeploys were prevented by objects already existing -- hmm -- why does that prevent a redeploy? When we deleted those objects and saw and in the AWS console that they were in fact deleted, Cloud Front continued to believe one of the objects still existed and continued to prevent redeploy.
* poor documentation
* trying to get serverless and dynamoDb local versions running -- this was a dead-end for us
* figuring out whether to just use AWS Lambda console or a node project for creating the serverless functions and routes

### Design issues included:
* Figuring out the right primary key structure for our table (eventually we created a compound key based on a partition key (the room field) and the messageId sort key)
* Auto-persisting the messageId key - not hard to do at all 
* Figuring out how to query the DynamoDB table by the partition key (logging to CloudWatch helped us to figure out we needed to parse the event object for the queryStringParameters object rather than the pathParameters object)
* Figuring out the handshake between our team and the Socket.io server team

### Useful Resources / Credits
* https://serverless-stack.com
* https://serverless.com/blog/serverless-express-rest-api/
* https://aws.amazon.com/blogs/database/choosing-the-right-dynamodb-partition-key/
* https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.html#Query.KeyConditionExpressions
* https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.html#Query.FilterExpression
* https://serverless.com/blog/serverless-ops-logs/
* https://serverless.com/framework/docs/providers/aws/guide/serverless.yml/
* https://stackoverflow.com/questions/47327765/creating-two-dynamodb-tables-in-serverless-yml




