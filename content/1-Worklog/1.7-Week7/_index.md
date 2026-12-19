---
title: "Week 7 Worklog"
date: 2026-11-09
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives

* Explore event-driven architecture and asynchronous processing on AWS.
* Understand how REST APIs and WebSocket APIs work in Amazon API Gateway.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Explore event-driven architecture<br>&emsp;+ Synchronous and asynchronous communication<br>&emsp;+ Tight and loose coupling<br>- Explore Amazon SQS and Amazon SNS<br>- Compare SQS and SNS | 09/11/2026 | 09/11/2026 | [Amazon SQS & SNS](https://000077.awsfcaj.com/) |
| 3 | - Review Amazon SQS features<br>&emsp;+ Standard and FIFO queues<br>&emsp;+ Visibility timeout<br>&emsp;+ Message retention period<br>&emsp;+ Dead-letter queue (DLQ)<br>- Learn how to integrate SQS with Lambda | 10/11/2026 | 10/11/2026 | [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)<br>[Lambda with SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) |
| 4 | - Explore Amazon API Gateway<br>&emsp;+ REST APIs and HTTP APIs<br>&emsp;+ Resources and methods<br>&emsp;+ Lambda proxy integration<br>&emsp;+ Stages and deployments<br>- Learn about CORS and Cognito authorizers | 11/11/2026 | 11/11/2026 | [Amazon API Gateway](https://000066.awsfcaj.com/)<br>[Cognito Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html) |
| 5 | - Explore WebSocket APIs<br>&emsp;+ Bidirectional communication<br>&emsp;+ WebSocket routes<br>&emsp;+ Connection IDs<br>- Compare REST APIs and WebSocket APIs | 12/11/2026 | 12/11/2026 | [WebSocket API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api.html) |
| 6 | - Learn how to integrate WebSocket APIs with AWS services<br>&emsp;+ Manage connections in DynamoDB<br>&emsp;+ Process events with Lambda<br>&emsp;+ Send notifications to clients<br>&emsp;+ Handle inactive connections | 13/11/2026 | 13/11/2026 | [API Gateway Management API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-how-to-call-websocket-api-connections.html) |

### Week 7 Achievements

* Learned how three main components work together in an **event-driven architecture**
  * An **event producer** generates events.
  * An **event router** receives events and forwards them to the relevant consumers.
  * An **event consumer** receives and processes events.

* Distinguished two ways for system components to communicate
  * In **synchronous communication**, the sender waits for the receiver's response before continuing.
  * In **asynchronous communication**, the sender can continue other work while the receiver processes the request.
  * A queue reduces dependencies between components and helps absorb sudden increases in traffic.

* Compared the roles of **Amazon SQS and Amazon SNS**.

  | Criterion | Amazon SQS | Amazon SNS |
  | --- | --- | --- |
  | Full name | Simple Queue Service | Simple Notification Service |
  | Model | Message queue | Publish/subscribe |
  | Delivery | Consumers retrieve messages from a queue | A topic delivers notifications to subscribers |
  | Purpose | Process tasks asynchronously | Notify multiple recipients |
  | Use cases | Processing orders and messages | System alerts and email notifications |

* Identified the main features and settings of **Amazon SQS**
  * A **standard queue** supports high throughput. Messages can arrive more than once or out of order.
  * A **FIFO queue** preserves order within each message group and supports message deduplication.
  * The **visibility timeout** temporarily hides a message from other consumers after a consumer receives it.
  * The **message retention period** determines how long a queue retains messages.
  * A **dead-letter queue (DLQ)** holds messages that consumers could not process successfully after the configured number of receives.
  * The **redrive policy** specifies the DLQ and the maximum number of times a consumer can receive a message before SQS moves it to the DLQ.

* Learned how **Amazon SQS integrates with AWS Lambda**
  * A producer sends messages to an SQS queue.
  * Lambda uses an event source mapping to poll the queue and retrieve messages in batches.
  * The Lambda function processes the messages.
  * When the entire batch succeeds, Lambda deletes the messages from the queue.
  * Failed messages can be retried and moved to the DLQ once they exceed the configured receive limit.
  * Enabling ReportBatchItemFailures and returning the identifiers of failed messages allows Lambda to retry only those messages in the batch.

* Identified the main components of **Amazon API Gateway**
  * A **resource** defines a path in the API.
  * A **method** specifies an HTTP operation such as GET, POST, PUT, PATCH, or DELETE.
  * An **integration** connects API Gateway to a backend service.
  * A **stage** represents an API deployment environment such as dev, test, or prod.
  * **CORS** controls whether a browser allows a web application to access resources from another origin.
  * A **Cognito authorizer** validates tokens issued by Cognito before granting access to a protected API.

* Compared **REST APIs and WebSocket APIs**.

  | Criterion | REST API | WebSocket API |
  | --- | --- | --- |
  | Communication | Request and response | Bidirectional |
  | Connection model | Individual requests | Persistent connection |
  | Protocol | HTTP/HTTPS | WS/WSS |
  | Data updates | The client requests updates | The server can push updates |
  | Use cases | CRUD operations and data management | Chat and real-time notifications |

* Learned the purpose of the three predefined **WebSocket API** routes
  * $connect handles a client establishing a connection.
  * $disconnect handles a client disconnecting.
  * $default handles messages that do not match a defined route.

* Learned how **API Gateway WebSocket APIs, Lambda, and DynamoDB** support real-time notifications
  * The client establishes a WebSocket connection with API Gateway.
  * Lambda receives the connectionId and stores it in DynamoDB.
  * When new data arrives, Lambda looks up the connections that should receive the notification.
  * Lambda uses PostToConnection to send data to each target client.
  * The application removes the connection record when the client disconnects or the connection is confirmed to be inactive.
