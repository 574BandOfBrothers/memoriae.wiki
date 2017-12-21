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
