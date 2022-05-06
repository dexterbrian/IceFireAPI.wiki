This documentation provided below provides information on the endpoints, the parameters needed, and their responses. Work on this documentation is still ongoing so feel free to give any input should you see any issue or any improvements that could be made.

Happy Coding! 😊 

## `GET '/listBooks'`
Get book data.

**Response:**

A Json object with one item `books` containing arrays of objects as follows:
* Int `id`
* String `title`
* Array `authors`
* Int `commentCount`
* Array `comments`
* Array `characters`

## `GET '/listComments/(:bookId)'`
Get comments for a specific book using the `bookId`.

**Response:**

A Json object with two items:

`comments`, containing an array of objects as follows:
* Int `id`
* String `bookId`
* String `ipAddress`
* String `comment`
* String `date`. `date` is in the format _Monday, 21-Feb-22 22:11:49 UTC_.

and `commentCount` containing Int `commentCount`.

## `POST '/addComment'`
Adds a comment for a specific book.

**Request Parameters:**

* Int `bookId`
* String `comment`

Both parameters are passed in the request body as URL encoded data (application/x-www-form-urlencoded).

**Response:**

A Json object with a message of success or failure.

## `POST '/listAllCharacters'`
Get all characters.

Request Parameters:

* String `sortType`
* String `sortOrder`
* String `filter`

These parameters are passed in the request body as URL encoded data (application/x-www-form-urlencoded).

**Response:**

A Json object with three items:

`characters`, containing an array of objects as follows:
* Int `id`
* String `name`
* String `gender`
* Int `age`

`characterCount` containing Int `characterCount`,

`totalAge` containing an object as follows:
* Int `inMonths`
* Int `inYears`

