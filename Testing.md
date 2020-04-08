### Unit tests:

Build is successful if all the tests are passed in Jenkins

#### Tests passed:

Test /posts API - Tested if this API endpoint is accessible and returns expected data

Test insert post into Mongo - We mocked pymongo’s MongoClient insert_one method and tested  “post” data  insertion into MongoDB

Test /requests/create API - successful post creation - Tested if this API endpoint returns response data with status code 200 for valid post data

Test /request/create  API - failed post creation - Tested if this API endpoint returns response data with status code 404 for invalid post data

Test Kafka producer - Assuming there is a topic in Kafka, we mocked Kafka’s producer.send method and tested if the “newly created posts” data is being successfully sent to Kafka

