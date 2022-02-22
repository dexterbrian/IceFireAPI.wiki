This is a draft documentation for the endpoints, the parameters needed, and their responses. Updates are still being made.

Here are the endpoints and parameters needed:

## `GET '/listBooks'`
Get book data.

Response:
A Json object with one item `book` containing arrays of objects as follows: Int `id`, String `title`, Array `authors`, Int `commentCount`, Array `comments`, Array `characters`

## `GET '/listComments/(:bookId)'`
Get comments for a specific book using the `bookId`.

Response: `ipaddress`, `comment`, `time`.

## `POST '/addComment'`
Adds a comment for a specific book.

Parameters are: `bookid` & `comment`. (Passed in the request body).

Response: success or failure message.

## `POST '/listAllCharacters'`
Get all characters.

Parameters that can be passed are `sortType`, `sortOrder` and `filter`. These parameters are passed in the request body.

Response: `name`, `gender`, `age`, `characterCount`, `totalCharacterAge` (object containing (age) `inMonths` and `inYears`).

