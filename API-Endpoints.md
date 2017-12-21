# Memoriae API Endpoints

| No| Endpoint      |Link           | Method        | 
| -| ------------- | ------------- |:-------------:|
| 1| Login a User | http://api.memoriae.online/authenticate  |  POST |
| 2| Register a User | http://api.memoriae.online/users  |  POST |
| 3| Get User Information | http://api.memoriae.online/me/   | GET |
| 4| Get List of Users | http://api.memoriae.online/users  |  GET |
| 5| Get a user's Stories | http://api.memoriae.online/me/stories | GET |
| 6| Get a Signed Url for S3 File Upload | http://api.memoriae.online/uploads/request | GET |
| 7| Upload Files with signedURL| signed URL | xhr, PUT|
| 8| Create Story | http://api.memoriae.online/stories | POST |
| 9| Search Stories | http://api.memoriae.online/search?query=${query}| GET |

# Annotations API Endpoints
| No| Endpoint      |Link           | Methods        | 
| -| ------------- | ------------- |:-------------:|
| 1| Get Annotations | http://api.memoriae.online/annotations| GET |


# General Properties for Endpoints
- API uses semantic versioning v1/, v2/
- API output as JSON and able to get requests with JSON objects.
- API responses follow HTTP Response Code standards.
- Routes configured by RESTFUL approach.
  - GET resource/ -> List resources
  - GET resource/:id -> Output specific resource
  - POST resource -> Create resource
  - PUT resource/:id -> Update specific resource
  - DELETE resource/:id -> Delete specific resource

# Users Endpoint
Endpoint consumes User Schema

**GET /users**
- Lists all user records
- Password field should be excluded

**GET /users/:id**
- Gets user with given id
- It fails with 404-Error message if id given is not valid or not exists

**POST /users**
- Creates a user record
- Upon creation user slug will be created automatically from user’s name (first name, last name) if same slug exists it will be created with increment like john-doe-2
- It fails with 400 error message if email is already taken
- It fails with 400 error message if required fields are not provided

**PUT /users/:id**
- Updates user with given id with given data
- Update user slug if user name is changed and stores old slug.

**DELETE /users/:id**
- Deletes user with given id
- User record will be softly deleted by setting the deletion time.

