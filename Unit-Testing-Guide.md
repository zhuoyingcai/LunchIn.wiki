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

### Making Unit Tests for Firebase Interaction
Our methods mostly contain asynchronous methods calling Firebase for data and authentication. Unit tests for Firebase involves making mock tests. In the following example, this is the best approach to test Firebase:
```
  describe("the firebase when signing up", () => {
    // Use async to indicate that this test is testing asynchronous functions.
    it("successfully signs up", async (done) => {
      // Create a spy to record all the actions related to the function
      // In this example it tests Firebase's authentication functions 
      const spy = jest.spyOn(firebase, 'auth');
      const SignupInstance = shallow(
        <Signup />
      );
      // Create an instance of this component
      const instance = SignupInstance.instance();
      // Setting states of this component.
      instance.setState({
        name: "Test",
        email: "testing@testing.com",
        address: "20 W 34th St, New York, NY 10001",
        password: "password"
      });
      // Use await to wait for the asynchronous function to finish executing.
      const valid = await instance.createUser();
      // Since the spy records all the actions in firebase, 
      // it can detect if it has been called or not.
      expect(spy).toHaveBeenCalled();
      const hello = await firebase
        .database()
        .ref()
        .child("users")
        .orderByChild("name")
        .equalTo("Test")
        .on("value", function(snapshot) {
          expect(snapshot.exists());
        });
      // Finally, remember to revert Firebase back to the original state
      // and tell the test that it is done testing.
      spy.mockRestore();
      done();
    });
```
[Reference](https://github.com/CSC59939/LunchIn/blob/ac3ec71c8eb12d1e60412eed4e54e5418443c927/client/src/Home/Signup/Signup.test.js#L94-L138) <br>
The test uses async/await to wait for asynchronous methods. Whenever we test an asynchronous method, the await keyword should be called. <br>
We set up a spy on the Firebase to record every actions we take for the unit tests. Please remember to call `const spy = jest.spyOn(firebase, 'auth');` when testing the authentication interface provided by Firebase and call `spy.mockRestore()` to restore the Firebase back to the original state.



