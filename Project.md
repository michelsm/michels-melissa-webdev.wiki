### Problem Statement
Are you tired of preparing the same food all the time? 

There are plenty of recipes that can be found online - but sometimes you just don't know what you're in the mood for? 

Wether you're cooking for yourself or for a group the options are endless and it can be difficult to come to a conclusion. 

Sometimes you're feeling adventurous and want to just try something new. Here's the solution...

### Overview

The app is an web application that makes preparing food exciting and easy. 

_The main functionality:_ Users have the option to answer a number of questions (including cuisine type, price, time required for preparation, etc) then we handle the rest. The application will randomly(based on specifications given, or no specifications at all) generate a recipe for the user to recreate! Once you've selected a recipe, on the details page there will be a spice it up button. To make cooking extra fun users will be able to listen to the top hits of the foods country of origin while they cook!

_Additional functionality:_ Looking for something specific or just want to browse? Users will be able to explore recipes by viewing thumb nails of recipe pictures (because it's hard not to eat with your eyes!). Users can then select the recipe to view its details, tag it for later, or recommend to a friend. When users make a recipe they can add it to their completed list. They have the option of uploading a picture of their creation and commenting saying whether they were satisfied or not. When users recommend a recipe to a friend, their friend has the option to accept the request and it will be added to their tagged list of recipes. There will be a main feed where users can scroll to see the most recent activity of their friends.

### Potential API's of interest
Music will be provided by Spotify's Web API which can be found [here](https://developer.spotify.com/web-api/)!
Recipe's and their details will be provided by Spoonacular's Food API which can be found [here](https://www.programmableweb.com/api/food)!


### Potential Human Users
1) Regular user with a login
    - 3 goals: generate random recipe, explore, listen to playlists, and keep track of recipes
    - 2 relations with other users: recommend recipes and share recently completed recipes
    - 2 relations with domain objects: generate a recipe randomly, search for a recipe, tag recipes, listen to playlists
2) Administrator
    - 3 goals: manage profiles, monitor comments/posts, and keep track of recipes
    - 2 relations with other users: manage user accounts and recommend recipes
    - 2 relations with domain objects: tag/complete recipes, 
3) Anonymous user
    - 3 goals: generate random recipes, explore, listen to playlists
    - 2 relations with other users: View a user's profile,
    - 2 relations with domain objects: generate/search recipes, listen to playlists

### Domain Objects
1) Recipe
    - 2 relations with other domain objects: has details, has associated playlist contained in list of tagged recipes/list of completed recipes
2) User Profile
    - 2 relations with other domain objects: has list of tagged recipes, has list of completed recipes
3) List of tagged recipes
    - 2 relations with other domain objects: has recipes, has reviews
4) List of completed recipes
    - 2 relations with other domain objects: has recipes, has reviews