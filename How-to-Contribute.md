# How to Contribute
So you're interested in contributing to Lunchin? Well you're in the right place! This guide will hopefully help anyone who wants to contribute feel right at home.

## Skills to Know
In order to work on this project, it would be useful to know everything that goes into creating this application. Our web application utilizes the following:
* Firebase
* Express.js
* React.js
* Node.js
## Team Communication
All team members communicate on slack. Here is the link to our slack channel: {insert link here}. It is easy to communicate in our group as everyone is friendly and works well with each other. Here you can ask questions, and state any updates you have made. Our team tends to respond quite frequently.

## Our Workflow
Once you are assigned to something to work on, you must create a new branch and work on it there. Please document what you did as commit comments. 
### Creating Tests
You should set up tests to make sure everything works properly in your code. If you created a file called "ABC.js", there should also be an associated "ABC.test.js" file that tests the functionality of "ABC.js." The test are created with jest, and you could learn more about creating tests here: <https://jestjs.io/docs/en/getting-started>. You can run all the tests by running:
```
npm test
```
If you get some sort of "Permission Denied" error, the following should fix the issue starting from the root directory of the project:
```
cd test
chmod u+x mocha_tests.sh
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

Being apart of the team grants you access to the "app-env" file. This file should be placed in the root directory of the cloned project. In order to get our API keys to work, make sure you run:
```
source app-env
```
### Running the Application
Once everything is installed and you've sourced app-env, you can start LunchIn by running:
```
npm start
```
This should open a new tab on your default browser window with the LunchIn application loading onto it. You are now able to utilize the application locally on your machine. You could now see how the website works, or test your changes