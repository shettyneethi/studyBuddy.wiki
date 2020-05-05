### Unit tests:

Build is successful if all the tests are passed in Jenkins. To get access to Jenkins hosted at https://34.71.199.201/ contact yasa0041@colorado.edu

#### Tests passed:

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

13. Test state property of "HomePage" which holds posts - Mocked fetch request

14. Test if HomePage renders posts -

15. Test request modal's toggle functionality - 



Charts as of April 7, 2020

![Imgur](https://i.imgur.com/Ut56FTw.png)
![Imgur](https://i.imgur.com/GV0PX3c.png)
![Imgur](https://i.imgur.com/GV0PX3c.png)


### Integration tests:

### Acceptance tests:

