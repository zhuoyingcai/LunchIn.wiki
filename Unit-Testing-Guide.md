# Unit Testing
Lunchin uses several testing frameworks to test our entire application: Mocha/Chai on the back-end and Jest/Enzyme on the front-end.

## Running Unit Tests
There are several ways to conduct unit tests our application:
* Testing the entire app: Run `npm test` on the root directory.
* Testing the back-end only: Run `npm test` on the `/server` directory.
* Testing the front-end only: Run `npm test` on the `/client` directory.

## Reminders
* Remember to test all the scenarios for each individual component/functionalities including edge cases. (e.g. Not passing a value into the function versus passing a value into the function)
* Remember to describe each cases as brief and concise as possible.
* If there's a bug on the application, write out the unit tests first to ensure that everything should work as expected before writing out the code.

## Back-end Testing Guidelines
* All the unit tests are stored in the `/test` directory located inside the `/server` directory.
* All the unit tests must have a `test.js` extension.
* Here's a great read to learn more about unit testing in [Mocha/Chai](https://codeburst.io/javascript-unit-testing-using-mocha-and-chai-1d97d9f18e71)

## Front-end Testing Guidelines
* All the unit tests related a component should be stored in the same directory as the component.
* All the unit tests related a component should have the same name as the component with a `.test.js` extension.
* Each component should have a snapshot of different scenarios using Enzyme's [Shallow](https://airbnb.io/enzyme/) component.
* Here's a great read to learn more about unit testing in [Jest/Enzyme](https://wanago.io/2018/09/10/javascript-testing-tutorial-part-three-testing-props-the-mount-function-and-snapshot-tests/)



