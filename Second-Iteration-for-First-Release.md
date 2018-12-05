# First Release v1.0.0
The second iteration for the first release of LunchIn was finished on the 7th of November 2018. The first release as of this iteration was completed (view it [here](https://github.com/CSC59939/LunchIn/releases/tag/v1.0.0)) and it included the following features:
- A profile that allowed you to change your email, address, and/or password.
- Google Maps API made it into the project from the first iteration and was improved since then to be more accurate (although with one known bug where map generation didn't work the first time - is now fixed).
- Can now select the specific food you want to eat in case you don't want to randomly generate one.
- Can delete food choices that were entered.
- Introduced Jest snapshot tests to test if code was working properly.
- API keys are now protected.

Worked on, but didn't make second iteration:
- Yelps API wouldn't work on deployed site. (Issue has since been fixed)
- Deploy to Firebase Hosting, but Yelp's review was't showing up due to Firebase Functions requires to pay.