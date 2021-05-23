# MVP List
* BrokenTable, a Resy clone, is a restaurant reservation application that allows users to create restaurants and restaurant reservations.

## Continuous Integration
* Continuous integration has been added. Each pull request will be required to pass Spec, ESLint, and Rubocop.

## RSpec testing
* RSpec testing of the controllers and models has be added.

## Hosting on Heroku
* BrokenTable is hosted on Heroku.

## New account creation, login
* Users can sign up, sign in, log out.
* Users can't use certain features without logging in (creating restaurants, reviews, favorites, reservations).

## Restaurants
* Logged in users can create restaurants
* Users can upload photos for restaurants

## AWS S3 Hosting
* Users' and restaurants' images are stored on AWS.

## Filter restaurants by map location
* Users can move map to display restaurants that are within map boundaries

## Review Restaurants
* Users can leave reviews for reservations that include the number of stars awarded and a description of their experience.

## Favorites
* Logged in users can 'like' restaurants
* The user's favorited restaurants are visible on their profile page

## Seed Restaurant Database
* Restaurant data was seeded from Resy's API.
* Restaurant addresses were seeded from TomTom's API because Resy's API only returned restaurants' coordinates.

## Dashboard and Profile
* Users have a private dashboard that contains their favorites and their reservations.

## Search Restaurants
* Users can search for restaurants by moving the map.

## Production README
* A README has been added with screen clippings to show features.