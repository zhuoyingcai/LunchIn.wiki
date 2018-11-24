# Continuous Integration and Continuous Deployment Process

## CI Server
Travis CI is our default CI server. It easily sync LunchIn project in GitHub with Travis CI and run against your tests whenever change occurs in any branches and pull request.

## Process

### Branch Build Flow
1) Developer push his/her code to Github
2) Github triggers Travis CI to build 
3) After build is finished regardless of passing or failing, it will send our an notification to correspond developer.

### Pull Request Build Flow
1) A pull request is created.
2) GitHub tells Travis CI the build is mergeable
3) Travis CI build the pull request.
4) Travis CI updates the PR that it passed.
5) Developers review the pull request, merge in the PR goodness.
6) Github triggers another request to build master. 
7) After successful, it deploys master branch to Heroku.
8) Hooray!!!, new feature has deployed to production.

## Guidelines

### Purpose of CI / CD 
A development practice that requires developers to integrate code into a shared repository several times a day. Each check-in is then verified by an automated build, allowing us to detect problems early. By integrating regularly, you can detect errors quickly, and locate them more easily.


### The practices
* Maintain a single source repository
* Automate the build
* Make your build self-testing
* Every commit should build on an integration machine
* Keep the build fast
* Test in a clone of the production environment
* Make it easy for anyone to get the latest executable version
* Everyone can see what’s happening 
* Automate deployment

### How to do it
* Developers check out code into their private work spaces
* When done, commit the changes to the repository
* The CI server monitors the repository and checks out changes when they occur
* The CI server builds the system and runs unit and integration tests
* The CI server goes through different stage in different environment.
* The CI server informs the team of the successful build
* If the build or tests fail, the CI server alerts the team
* The team fixes the issue at the earliest opportunity
* Continue to continually integrate and test throughout the project

### Team responsibilities
* Check in frequently
* Don’t check in broken code
* Don’t check in untested code
* Don’t check in when the build is broken
* Don’t go home after checking in until the system builds

### Reference
https://www.thoughtworks.com/continuous-integration

https://travis-ci.org/