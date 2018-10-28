# Test Plan and Specification

## Objective
This document outlines the scope, strategies, and schedule that we will use when testing our app. This will be used in conjunction with the requirements document to provide appropriate milestones for the ParkMe development process. Most major decisions in this document were made by the project manager and chief architect, based on previous experience and the limited scope and time of our project. Our team does not have anyone dedicated to QA, instead deciding to have developer do their own QA and test writing for all code written.

## Scope
Most of the code that our developers write themselves will be tested. This includes React components, Redux actions and reducers, Node routes, database calls to both Firebase and a relational database, and other business logic. The goal for testing is not 100% code coverage, but an adequate picture of the state of the codebase and an assurance that user-facing functionality is working as planned.

## Testing Strategy
The majority of our testing will fall into 2 buckets - small and numerous unit tests, and manual validation. We chose this path because it’s a relatively common practice in the engineering world, and it makes it simple for developers to do their own testing. Developers can and should write simple and well-thought-out unit tests, and definitely should make sure their changes work properly before submitting a pull request.

### Reliability
Our app is designed to be reliable based on the tools we have chosen to build it. The main server is an EC2 instance running a Bitnami AMI template and a Node server. These machines are easy to maintain and spin up, and Node is a widely-used server framework that is perfect for HTTP-based APIs. To make development easy, the backend team is using Firebase Cloud Store for storing data at the beginning of the project. This will allow them the freedom of having a working database as they design the full-featured relational database and other backend business logic. Firebase is extremely reliable and will easily serve our team’s needs. Our React development is using Expo, a framework for mobile native apps that makes development and deployment extremely easy by providing helpful components that wrap native ones. The Expo app lets anyone launch our project during development without having to configure their device, and is also extremely reliable.

### Validation
As stated above, developers will be in charge of validating their own code. The reviewer of their pull request should also check out and validate that code. Expo makes this easy by rebundling the Javascript code over the wire instead of having to reinstall the entire app. Manual validation should ensure that the new changes introduced work, and that existing user features are not broken. Due to the modular nature of React components and the Redux ideology, we anticipate that new changes will not affect user features in different screens. The architect and manager will also be a part of validation and will review, check out, and validate every pull request and the codebase as a whole as needed.

### Unit Testing
Developers are also in charge of writing unit tests. These tests should cover specific and important parts of their code, not just be tautological tests that assert small things. The tests should provide an adequate overview of what the component/action/route/DAO does and why it should behave the way it does. There is no requirement for code coverage or number of tests, but developers are expected to use their best judgement in the quantity and subject of their tests.

### User Testing
Having actual people use and review our app while in progress is a very important part of our testing, and is made ridiculously easy by Expo. The users that test for us can either use a phone provided by the team, or simply download the Expo app and launch ParkMe through that. There are no special test builds of the app to configure and release, and practically no effort involved on the users’ parts. We hope this makes it easy to find users willing to test.

### Code Reviews
Code will be submitted using pull requests. The requests will then be reviewed by the chief architect and respective team lead. If the code belongs to a team lead, then the Project Manager will also be added as a reviewer. Reviewers are responsible for ensuring quality, consistency, and functionality with the code. Once their suggestions and comments are resolved, the pull request will be merged with the master branch.

### Issue Tracking
We will be using a google doc to track issues for simplicity. Issues are written down on the doc with a short explanation, then team members assign themselves to the issue by marking it with their name. Once completed they will be marked “COMPLETE” by the team member responsible for the issue.

### Bug Reporting
As bugs are uncovered, they will be reported in a google sheet and assigned to a developer familiar with the surrounding code. Anyone on our team can submit a bug, but it’s anticipated that many of them will be recorded by the chief architect and project manager as they will be constantly validating and reviewing the code. In this regard, the architect and manager will almost take on a QA role.

## Test Specifications
### Client Test
* Can view all parking spaces from list view
* Can view title and image for each spot listed
* Can view details of a parking space
* Details should show name, picture, location
* Reserving a parking space should show new status even after closing and reopening app
* Plus button should open a form to add new space
* New parking space form should prevent blank form items from being submitted
* After adding, new form should be visible in the list view

### Server Test
* Test adding new parking spots
* Test retrieving parking spots
* Test reserve and unreserve capability of parking spot
* Test ability to handle two reserve requests for a parking spot at the same time
* Test ability to handle multiple add spot requests at the same time
* Test multiple spot retrieval requests
* Test fetch by id request with bad id
