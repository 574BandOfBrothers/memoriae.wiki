# Postman Export
Instead of typing you can just download our POSTMAN Collection JSON and import to your own POSTMAN easily:

[Postman Export:  Collection JSON ](https://github.com/574BandOfBrothers/memoriae-utils/blob/master/Memoriae.postman_collection.json)





# Sample Requests

## 2 Register A User
![Register User](https://github.com/574BandOfBrothers/memoriae-utils/blob/master/1%20Login%20a%20User.png?raw=true)

## 1 Login a User
![Login a User](https://github.com/574BandOfBrothers/memoriae-utils/blob/master/1%20Login%20a%20User.png?raw=true)

## 3 Get User Information
![Get User Information](https://github.com/574BandOfBrothers/memoriae-utils/blob/master/3%20Get%20User%20Information.png?raw=true)

## 4 Get List of Users
![Get List of Users](https://github.com/574BandOfBrothers/memoriae-utils/blob/master/4%20Get%20List%20of%20Users.png?raw=true)

## 5 Get User Stories
![Get User Stories](https://github.com/574BandOfBrothers/memoriae-utils/blob/master/5%20Get%20User%20Stories.png?raw=true)

## 6 Get Pictures of a Story
![Get Pictures of a Story](https://github.com/574BandOfBrothers/memoriae-utils/blob/master/6%20Get%20Pictures.png)

## 7 Search Stories
![Search Stories](https://github.com/574BandOfBrothers/memoriae-utils/blob/master/7%20Search%20Stories.png)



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

---

# General Properties for Endpoints
- API output as JSON and able to get requests with JSON objects.
- API responses follow HTTP Response Code standards.
- Routes configured by RESTFUL approach.
  - GET resource/ -> List resources
  - GET resource/:id -> Output specific resource
  - POST resource -> Create resource
  - PUT resource/:id -> Update specific resource
  - DELETE resource/:id -> Delete specific resource

# Annotations Endpoint

**GET /annotations**
- https://www.w3.org/TR/annotation-protocol/#annotation-containers

**GET /annotations/page/:id?iris=type**
- https://www.w3.org/TR/annotation-protocol/#annotation-retrieval

**GET /annotations/:annotationId**
- https://www.w3.org/TR/annotation-protocol/#annotation-pages

**POST /annotations**
- https://www.w3.org/TR/annotation-protocol/#create-a-new-annotation

**DELETE /annotations/:annotationId**
- https://www.w3.org/TR/annotation-protocol/#annotation-pages

# Authenticate Endpoint

**POST /authenticate**
- Gets e-mail and password from user
- Sends access token on success
- _Authentication failed. Database Error!_ message is sent on database error
- _Authentication failed. User not found._ message is sent if the user is not found
- _Authentication failed. Wrong password._ message is sent if the password does not match

# Users Endpoint

Endpoint consumes User Schema

**GET /users**
- Lists all user records
- Password field should be excluded

**GET /users/:id**
- Gets user with given id

**POST /users**
- Creates a user record
- Upon creation user slug will be created automatically from user’s name (first name, last name) if same slug exists it will be created with increment like john-doe-2

**PUT /users/:id**
- Updates user with given id with given data
- Update user slug if user name is changed and stores old slug.

**DELETE /users/:id**
- Deletes user with given id
- User record will be softly deleted by setting the deletion time.

# Search Endpoint

**GET /search?query**
- Searches the stories according the fields below:
  - title
  - time
  - tags
  - body
  - location
- Fields are _or_ red


# Stories Endpoint

**GET /stories**
- List all stories recorded to the system

**GET /stories/:storyId**
- Gets story with given id

**POST /stories**
- Creates a story

**PUT /stories/:storyId**
- Updates the story with given id with given data

**DELETE /stories/:storyId**
- Deletes the story with given id
- The story record will be softly deleted by setting the deletion time.

# Me Endpoint

**GET /me**
- Lists the authenticated user info
- Passwords should be excluded

**GET /me/stories**
- Lists the stories added by the authenticated user

# Uploads Endpoint

**GET /uploads/request**
- Get a signed Url for S3 file upload


