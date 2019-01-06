# Api endpoints:

## Articles

### Get articles

**URL:** _api/article_

**METHOD:** _GET_

**RESULT:** Code 200 and array with information about articles - example: 

`[
    {
        "id": 8,
        "title": "And",
        "content": "His Name",
        "description": "Is John Cenaaaaa",
        "createdAt": "2018-12-11T21:19:03.907Z",
        "updatedAt": "2018-12-11T21:19:03.907Z",
        "authorId": 3
    }
]`

### Post article

**URL:** _api/article_ (you must be logged in)

**METHOD:** _POST_

**SEND JSON EXAMPLE:** `{
	"title": "And",
	"content": "His Name",
	"description": "Is John Cenaaaaa"
}`

**RESULT:** If not logged in, then standard information about not being logged in is returned. In other case, code 201 and object with information about created object (**TODO: code or short message may be enough**): 

`{
    "id": 9,
    "title": "And",
    "content": "His Name",
    "description": "Is John Cenaaaaa",
    "authorId": 3,
    "updatedAt": "2019-01-06T19:55:25.170Z",
    "createdAt": "2019-01-06T19:55:25.170Z"
}`

### Get article by id

**URL:** _api/article/[id]_

**METHOD:** _GET_

**RESULT:** Code 200 and object with information about latest article if article with this id exists:
`{
    "id": 8,
    "title": "And",
    "content": "His Name",
    "description": "Is John Cenaaaaa",
    "createdAt": "2018-12-11T21:19:03.907Z",
    "updatedAt": "2018-12-11T21:19:03.907Z",
    "authorId": 3
}` 
**TODO: handle case when it doesn't exist. Right now code 200 is returned**

### Edit article by id

**URL:** _api/article/[id]_ (author need to be logged in and can edit only own articles)

**METHOD:** _PUT_

**SEND JSON:** some or all fields used in post json

**RESULT:** If not logged in, then standard information about not being logged in is returned. If trying to modify someone else or not existing article then code 200 is returned(**TODO: fix it!**). Code 200 and object with information about edited article if all ends up correctly - example:
`{
    "id": 8,
    "title": "UPDATED2",
    "content": "His Name",
    "description": "Is John Cenaaaaa",
    "createdAt": "2018-12-11T21:19:03.907Z",
    "updatedAt": "2019-01-06T20:30:21.031Z",
    "authorId": 3
}` 

### DELETE article

**URL:** _api/article/[id]_ (author need to be logged in and can delete only own articles)

**METHOD:** _DELETE_

**RESULT:** If not logged in, then standard information about not being logged in is returned. If trying to delete not existing  or someone else article code 404 is returned and JSON `{
    "message": "not found"
}` (**TODO: change behaviour for second case**). If article was deleted correctly then code 204 is being returned.

### Get newest article

**URL:** _api/article/newest_

**METHOD:** _GET_

**RESULT:** Code 200 and object with information about latest article: 

`   {
        "id": 8,
        "title": "And",
        "content": "His Name",
        "description": "Is John Cenaaaaa",
        "createdAt": "2018-12-11T21:19:03.907Z",
        "updatedAt": "2018-12-11T21:19:03.907Z",
        "authorId": 3
    }
`

### Get author article

**URL:** _api/article/ownArticle_ (you need to be logged in)

**METHOD:** _GET_

**RESULT:** If not logged in, then standard information about not being logged in is returned. In other case, code 200 and an array with information about currently logged author articles articles - example: 

`[
    {
        "id": 8,
        "title": "And",
        "content": "His Name",
        "description": "Is John Cenaaaaa",
        "createdAt": "2018-12-11T21:19:03.907Z",
        "updatedAt": "2018-12-11T21:19:03.907Z",
        "authorId": 3
    }
]`

## Authors

### Get authors

**URL:** _api/author_

**METHOD:** _GET_

**RESULT:** Code 200 and an array with information about authors - example: 

`[
    {
        "id": 3,
        "firstName": "Paweł",
        "surname": "Oczadly",
        "description": "bęc"
    },
    {
        "id": 4,
        "firstName": "Krystian",
        "surname": "Śledź",
        "description": "siemano"
    }
]`

## Signup and login

### Signup

**URL:** _api/signup_

**METHOD:** _POST_

**SEND JSON EXAMPLE:** `{
	"firstName": "Paweł",
	"surname": "Oczadly",
	"description": "bęc",
	"username": "faplowicz",
	"email": "falo@faplowicz.pl",
	"password": "dunno"
}`

**RESULT:** If signup did not end correctly(for examply email was already taken) then code 400 occures and this JSON is returned `{
    "success": false
}` (**TODO: more precise messages. Handle case when user with this same username is being created**). In other case code 200 is returned and below message: 

`{
    "success": true,
    "msg": "Signup succesfull"
}`

### Login

**URL:** _api/login_

**METHOD:** _GET_

**RESULT:** If login fails(e.g.: wrong password) code 401 is returned an message `{
    "success": false
}`. In other case code 200 is returned and message: `{
    "success": true
}`

### Logout

**URL:** _api/logout_

**METHOD:** _GET_

### Trying to perform action on endpoint which requires being loged without beging loged in:

**RESULT:** Code 401 and message
`{
    "msg": "You are not logged in"
}`