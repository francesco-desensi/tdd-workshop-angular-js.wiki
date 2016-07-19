# Bleats

## Retrieving all the bleets

````
GET: /api/bleets/
````

## Posting a new bleet

````
POST: /api/bleets/
````

Request Body:
````
{
  text: string,
  postDate: Date,
  author: '/api/users/{id}'
}
````

## Deleting a Bleet

````
DELETE: /api/bleets/{id}
````

## Patching a Bleet

````
PATCH: /api/bleets/{id}
````

Request Body:
````
{
  text: string
}
````

# Users

## Getting all the users

````
GET: /api/users/
````

## Search for a user

````
GET: /api/users?username={username}
````

## Getting a single user

````
GET: /api/users/{id}
````

## Posting a new bleet

````
POST: /api/users/
````

Request Body:
````
{
  username: string,
  fullName: string
}
````

## Deleting a Bleet

````
DELETE: /api/users/{id}
````