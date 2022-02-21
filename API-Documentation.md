This is a draft documentation for the endpoints, the parameters needed, and their responses. Updates are still being made.

Here are the endpoints and parameters needed:

## `GET '/listBooks'`
Get book data.

Response: String `id`, String `title`, String `authors`, String/Int `commentCount`, Array of Strings `commentids`, Array of Strings `characterids`

## `GET '/listComments/(:bookid)'`
Get comments for a specific book using the `bookid`.

Response: `ipaddress`, `comment`, `time`.

## `POST '/addComment'`
Adds a comment for a specific book.

Parameters are: `bookid` & `comment`. (Passed in the request body).

Response: success or failure message.

## `POST '/listAllCharacters'`
Get all characters.

Parameters that can be passed are `sortType`, `sortOrder` and `filter`. These parameters are passed in the request body.

Response: `name`, `gender`, `age`, `characterCount`, `totalCharacterAge` (object containing (age) `inMonths` and `inYears`).

