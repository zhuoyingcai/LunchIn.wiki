The first iteration of LunchIn was finished on the 24th of October 2018, and it included the following features:
* Sign Up for a new account where you input your name, email, and address.
* Sign In for current account users.
* Sign Out, which logged a user out.
* Input User Food Choices, which allowed users to put input all the food options they like. They all displayed onto the page.
* Generate Random Food, which randomly generated a random food from the list of entered food options.
* Yelp Reviews API, which took the randomly generated food and displayed restaurants pertaining to that food along with reviews.

Worked on, but didn't make first iteration:
* Google Maps API integration, which shows all the restaurants relating to that food nearby to the users address stored in the database. Reason for not making it: Lack of working API key.

Tools Setup
* Setup Travis CI, branches are tested before it's merged
* Deploy to Firebase Hosting, but Yelp's review was't showing up due to Firebase Functions requires to pay.
