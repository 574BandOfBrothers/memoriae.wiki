# Memoriae API Endpoints

| Endpoint      |Link           | Method        | 
| ------------- | ------------- |:-------------:|
| Login a User | http://api.memoriae.online/authenticate  |  POST |
| Register a User | http://api.memoriae.online/users  |  POST |
| Get User Information | http://api.memoriae.online/me/   | GET |
| Get List of Users | http://api.memoriae.online/users  |  GET |
| Get a user's Stories | http://api.memoriae.online/me/stories | GET |
| Get a Pics of Story | http://api.memoriae.online/uploads/request | GET |
| Upload Pics of Story | signed URL | xhr, PUT|
| Create Story | http://api.memoriae.online/stories | POST |
| Search Stories | http://api.memoriae.online/search?query=${query}| GET |

# Annotations API Endpoints
| Endpoint      |Link           | Methods        | 
| ------------- | ------------- |:-------------:|
| Get Annotations | http://api.memoriae.online/annotations| GET |
