## Users

Users can sign up, log in, or log in as a demo user
* `GET /api/signup`
* `GET /api/login`
* `POST /api/signup`
* `POST /api/login`

## Recipes

This route gets all of the recipes in the database:
* `GET /api/recipes`.

This route gets details of a specific recipe:
* `GET /api/recipes/:recipe_id`.

This route adds a new recipe to the database:
* `POST /api/recipes`.

This route updates an existing recipe's information in the database
* `PUT /api/recipes/:recipe_id`.

This route removes a recipe entry from the database:
* `DELETE /api/recipes/:recipe_id`.

## Collections

This route gets all of the collections of the logged in user:
* `GET /api/collections/:user_id`

This route gets the details of a specific collection of recipes:
* `GET /api/collections/:collection_id`

This route updates an existing collection's information in the database
* `PUT /api/collections/:collection_id`.

This route removes a collection from the database:
* `DELETE /api/collections/:collection_id`.