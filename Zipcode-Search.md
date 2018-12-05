# Search Restaurants by Zipcode

On the home page, the user can click on a "Zipcode Search" button at the top of the page to take them to a new page. This page allows users to search for all restaurants in the area of a searched zip code. The results will display on a google map, and the yelp API once a restaurant is clicked on.

## Input Rules
Users can enter any valid 5-digit zip code that they want to search. Searches that will not work include:
- Negative inputs
- Any input less than 5 digits
- Inputs that are not numbers, ie: "as832"
- Zipcodes that do no exist, ie: "00100" 