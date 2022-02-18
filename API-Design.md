Here are the endpoints and parameters needed:

## `GET '/listBooks'`
Get book data.

Response: String `id`, String `title`, String `authors`, String/Int `commentCount`, Array of Strings `commentids`, Array of Strings `characterids`

## `GET '/listComments/(:bookid)'`
Get comments for a specific book using the `bookid`.

Response: `ipaddress`, `comment`, `time`

## `POST '/addComment'`
Adds a comment for a specific book.

Parameters are: `bookid` & `comment`. (request body)

Response: success or failure message

## `POST '/listBookCharacters'`
Get characters for a specific book. 

The parameter to be passed is the Array of Strings `characterids` for the book that was clicked by the user. Other parameters that can be passed are `sort` (object) and `filter`. These parameters are passed as JSON.

Response: `name`, `gender`, `age`

## `POST '/listAllCharacters'`
Get all characters.

Parameters that can be passed are `sort` (object) and `filter`. These parameters are passed as JSON.

Response: `name`, `gender`, `age`, `characterCount`, `totalCharacterAge` (object containing (age) `inMonths` and `inYears`).

