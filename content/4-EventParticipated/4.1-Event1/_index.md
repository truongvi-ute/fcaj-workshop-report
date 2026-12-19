---
title: "Event 1"
date: 2026-10-31
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

## FCAJ Community Day

### Event objectives

- Introduce a learning path for students new to AWS and cloud computing.
- Share practical experience with AI in software development.
- Explore serverless architecture and asynchronous processing.
- Share lessons from internships and projects built on AWS.
- Encourage students to contribute to open-source projects.

### Speakers

| Speaker | Organization |
| --- | --- |
| Minh Tuấn | FCAJ |
| Henry (Duc) Bui | CloudThinker |
| Dương Phúc Khang | FCAJ |
| Thịnh Nguyễn | STYL Solutions |
| Lương Cẩm Đào | FCAJ |
| Hung Tran | NAB |

### Key highlights

#### Getting started with AWS

Minh Tuấn explained how students can combine three learning resources.

- **AWS Cloud Journey** offers hands-on exercises organized by topic and AWS service.
- **AWS Skill Builder** provides courses, knowledge checks, and certification preparation materials.
- **AWS Builder Center** gives learners a place to share their experiences, ask questions, and connect with the community.

The session gave me a practical way to approach an unfamiliar service. I can start with a module on Skill Builder, work through a Cloud Journey exercise, and record questions to discuss on Builder Center.

#### Lessons Learned from Building Software Factories

Henry Bui shared CloudThinker's experience with AI in the software development lifecycle. When several AI agents work in parallel, developers need clear requirements and a way to evaluate the result of each task.

- Give the AI context about the project, business requirements, and scope of the change.
- Automate repetitive development and testing tasks.
- Review the code and compare the results with the application's expected behavior.

#### Three months as an FCAJ intern

Dương Phúc Khang described building a multiplayer online card game on AWS. Following a match from start to finish helped me understand how the services worked together.

- Amazon Cognito authenticated players.
- Amazon API Gateway and AWS Lambda received and processed requests.
- Amazon DynamoDB stored game data.
- Amazon EventBridge Scheduler triggered scheduled tasks.
- Amazon SQS queued work for asynchronous processing after each match.

The session also covered the challenges of choosing services and controlling operating costs while developing the game.

#### AWS Lambda Web Functions

Thịnh Nguyễn presented how Lambda Web Functions handle HTTP requests and compared this approach with running web applications in containers. I was particularly interested in how each approach handles concurrent requests and how response times and execution costs change with traffic.

#### Asynchronous processing with Amazon SQS

Lương Cẩm Đào demonstrated how an application handles a request to generate content with AI. A direct call makes the user wait for the content. With Amazon SQS, the API can queue the request and return a pending status. A separate service then retrieves the job and calls Amazon Bedrock to generate the content.

The demonstration covered sending, receiving, and deleting messages, the roles of visibility timeouts and long polling, handling failed messages, and combining Amazon SQS with Amazon SNS.

#### Building a habit of contributing to open source

Hung Tran explained how to choose a project, read its documentation, start with small changes, and respond to feedback on a pull request. I found his suggestion of setting aside a short period each day particularly useful for sustaining the habit.

### What I learned

#### System architecture

- Distinguish tasks that require an immediate response from those that can run later.
- Understand how a queue lets the service receiving requests operate independently of the service processing them.
- Consider response times, traffic, and cost when selecting AWS services.

#### Software development with AI

- Describe requirements and acceptance criteria before assigning a task to an AI agent.
- Review the code and verify its behavior before integrating it into an application.

#### Learning strategies

- Combine official documentation with practical exercises and personal projects.
- Record problems, solutions, and open questions to discuss with the community.

### Applying what I learned

For OmniInbox, I can separate webhook reception from message processing. Once the API successfully queues a message in Amazon SQS, it can acknowledge receipt to the sender. A downstream Lambda function can then normalize and store the message.

This separation also helps me identify cases to test, such as a failed database write or a message delivered more than once.

### My experience at the event

The presentations by FCAJ interns stood out to me. The card game example showed how one technical decision can affect both the player's experience and the cost of running the game.

The Amazon SQS demonstration helped me understand how an application can acknowledge a request while work is still in progress. After the session, I began asking which parts of each feature in my own project needed to finish before the user received a response.

<img src="/images/4-EventParticipated/fcaj-community-day.png" alt="An attendee in front of the presentation screen at FCAJ Community Day" width="480" height="640" loading="lazy" style="max-width: 100%; height: auto;">
