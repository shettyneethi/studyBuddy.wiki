### Unit tests:

Build is successful if all the tests are passed in Jenkins. To get access to Jenkins hosted at https://34.71.199.201/ contact yasa0041@colorado.edu

#### Tests passed:

##### Backend Tests

1. Test /posts API - Tested if this API endpoint is accessible and returns expected data

2. Test insert post into Mongo - We mocked pymongo’s MongoClient insert_one method and tested  “post” data  insertion into MongoDB

3. Test /requests/create API - successful post creation - Tested if this API endpoint returns response data with status code 200 for valid post data

4. Test  /request/create  API - failed post creation - Tested if this API endpoint returns response data with status code 404 for invalid post data

5. Test Kafka producer - Assuming there is a topic in Kafka, we mocked Kafka’s producer.send method and tested if the “newly created posts” data is being successfully sent to Kafka

6. Test /api/login - Successful login - Tested if DB already has entry with given credential, Api returns success.

7. Test /api/login - login Failure - If there is no entry in the database matching the credentials, login fails.

8. Test /api/signup - Successful signup - If there is no entry in the database matching the details provided, signup succeeds.

9. Test /api/signup - Failure to signup - Tested if DB already has user entry with given username/mail, there is a failure to signup with the corresponding error message.

10. Test /api/profile - successful profile creation  - Tested if this API endpoint returns response data with status code 200 for valid profile data

11. Test /api/profile - failed profile creation - Tested if this API endpoint returns response data with status code 404 for invalid profile data

12. Test /api/profile - successful profile return - Tested if this API endpoint returns response data with status code 200 for a successful profile return

##### Front End Tests

13. Tested if the Homepage Component is populated by the set of posts which are fetched from an API 

14. Tested if the posts in HomePage Component are being rendered as expected using snapshot testing

15. Tested the toggling functionality of the request modal in HomePage Component

### Integration tests:

16. Test /requests/create API - successful post creation
a. Tested if this API endpoint successfully pushes to Kafka, MongoDB and returns response data with status code 200 for valid post data
b. Token mismatch - Tested if this API endpoint returns response data with status code 422 when the logged in user's JWT token is different from that of this request's header
c. No header - Tested if this API endpoint returns response data with status code 401 when there is no header in this request

17. Test /requests/create API - failed post creation 
a. Tested if this API endpoint returns response data with status code 404 for invalid post data
b. Token mismatch - Tested if this API endpoint returns response data with status code 422 when the logged in user's JWT token is different from that of this request's header
c. No header - Tested if this API endpoint returns response data with status code 401 when there is no header in this request

18. Test /suggest API

a. Tested if this API endpoint is accessible and returns expected data
b. Token mismatch - Tested if this API endpoint returns response data with status code 422 when the logged in user's JWT token is different from that of this request's header
c. No header - Tested if this API endpoint returns response data with status code 401 when there is no header in this request

19. Test /requests/update API 

a. Valid Data - Tested if this API endpoint successfully pushes to Kafka, MongoDB and returns response data with status code 200
b. InValid Data - Tested if this API endpoint does not push invalid data to Kafka, MongoDB and returns response data with status code 200

20. Test /requests/delete API

a. Valid Data - Tested if this API endpoint successfully pushes to Kafka, MongoDB and returns response data with status code 200
b. InValid Data - Tested if this API endpoint does not push invalid data to Kafka, MongoDB and returns response data with status code 200

21. Test /api/userDetails API - Tested if this API endpoint successfully retrieves posts data from mongo

##### Front End Tests

13. Tested if the Homepage Component is populated by the set of posts which are fetched from an API 

14. Tested if the posts in HomePage Component are being rendered as expected using snapshot testing

15. Tested the toggling functionality of the request modal in HomePage Component


### Acceptance tests:

These tests are automated using puppeteer

16. Tested if the HomePage renders with the expected data from backend when the login is successful

17. Tested if an alert is popped up when the login is unsuccessful

18. Tested if the HomePage renders with the expected data from backend when the signup is successful

19. Tested if an alert is popped up when signup is unsuccessful

Charts as of April 7, 2020

![Imgur](https://i.imgur.com/Ut56FTw.png)
![Imgur](https://i.imgur.com/GV0PX3c.png)
![Imgur](https://i.imgur.com/GV0PX3c.png)



