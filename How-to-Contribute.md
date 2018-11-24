# How to Contribute
So you're interested in contributing to Lunchin? Well you're in the right place! This guide will hopefully help anyone who wants to contribute feel right at home.

## Skills to Know
In order to work on this project, it would be useful to know everything that goes into creating this application. Our web application utilizes the following libraries and frameworks:
### Firebase
We use Firebase to store user information on our website. Firebase is directly connected to our website which allows us to process queries faster.
### Express.js
We use Express.js for consuming APIs from Yelp Fusion. We retrieve ratings and reviews of businesses from this API.
### React.js
Our website is built on React.js where we map out all of our functionalities on the website.
### Node.js
Node.js is used to get our website up and running both locally and in production.

## Design
This project is split into multiple parts, the backend and the frontend. Our backend serves APIs to the frontend. We directly connected our Firebase to React.js for user authentication. When running our application locally, the back-end and front-end runs on the local machine concurrently. However, in production, the back-end serves the front-end as static files to our clients.

## Team Communication
All team members communicate on slack. Here is the link to our slack channel: {insert link here}. It is easy to communicate in our group as everyone is friendly and works well with each other. Here you can ask questions, and state any updates you have made. Our team tends to respond quite frequently.

## Our Workflow
Once you are assigned to something to work on, you must create a new branch and work on it there. Please document what you did as commit comments. 
### Creating Tests
You should set up tests to make sure everything works properly in your code. If you created a file called "ABC.js", there should also be an associated "ABC.test.js" file that tests the functionality of "ABC.js." The test are created with jest, and you could learn more about creating tests here: <https://jestjs.io/docs/en/getting-started>. You can run all the tests by running:
```
npm test
```
You should see all of the created tests passing including yours. 
### Pull Requests
When you finished your code, you can create a pull request. A code review will be conducted by someone in the group as via this guide: <https://github.com/CSC59939/LunchIn/wiki/Code-Review-Guide>. Your build must also pass the conducted tests done by TravisCI. Once everything is in order, the pull request will be accepted and merged into production. In the event that your code review/build fails, please work on what needs to be updated and try again.

## Getting our Code to Work
### Prerequisites
Make sure you clone the github repository to your UNIX based computer, and you have NodeJS along with the Node Package Manager (npm) installed. You will not be able to locally run this project on Windows. Use Mac OS or any Linux distribution of your choosing. You can download VirtualBox here: <https://www.virtualbox.org/wiki/Downloads> and create a virtual machine if you must. In the directory of the cloned repository, run:
```
npm i
``` 
This will install all of the dependencies needed to make LunchIn work. To look at all of the tests created in the project, please refer to the "Creating Tests" section under "Our Workflow."

Being apart of the team grants you access to the ".env" file. This file should be placed in the root directory of the cloned project in order to get all the API keys to work locally.

### Running the Application
Once everything is installed, you can start LunchIn by running:
```
npm run-script dev
```
This should open a new tab on your default browser window with the LunchIn application loading onto it. You are now able to utilize the application locally on your machine. You could now see how the website works, or test your changes