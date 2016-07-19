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