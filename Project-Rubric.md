## Web application: basic form, reporting 
Study buddy(User) can create, update, delete, search posts, and also contact study buddies who show interested in their posts via mail using our React App. React App implementation is at [Web](https://github.com/shettyneethi/studyBuddy/tree/master/Web) and Flask App implementation is at [python-app](https://github.com/shettyneethi/studyBuddy/tree/master/python-app)

## Data Collection 
Users' skills(Python, Java, etc), courses(CSCI 5828, CSCI 2824, etc), and departments(Computer Science, etc) are collected when they signup to our App using [UserEdit](https://github.com/shettyneethi/studyBuddy/blob/master/Web/src/UserEdit.js) page. The Posts data is also collected which is used for manipulating posts on the [homepage](https://github.com/shettyneethi/studyBuddy/blob/master/Web/src/homepage.jsx) and [MyRequests](https://github.com/shettyneethi/studyBuddy/blob/master/Web/src/myRequests.jsx) page and also for Data Analysis. 

## Data Analyzer
A post analyzer analyzes the post feed. A scheduler runs this task on the background every 10 sec. With this analyzer, a user can estimate the kind of skills his collaborators might have, given the buddy request skill on the post. It gives a statistical view of the frequency of the skills of the previous collaborators through a pie chart. <br>
[Posts Analyzer - Backend](https://github.com/shettyneethi/studyBuddy/blob/master/python-app/post_analyzer.py)<br>
[Popular skills of Collaborators for a Selected Skill - Frontend](https://github.com/shettyneethi/studyBuddy/blob/master/Web/src/collaborators.jsx)

## Unit tests
Backend - Unit tests are written for login, signup, and creation, deletion, and updation of posts and profiles. Kafka Producer and Consumer are also tested. <br>
[test_consumer.py](https://github.com/shettyneethi/studyBuddy/blob/master/python-app/test/test_consumer.py) <br>
[test_producer](https://github.com/shettyneethi/studyBuddy/blob/master/python-app/test/test.py) <br>
[test_login.py](https://github.com/shettyneethi/studyBuddy/blob/master/python-app/test/test_login.py) <br>
[test_posts](https://github.com/shettyneethi/studyBuddy/blob/master/python-app/test/test_main.py) <br>
[test_profile](https://github.com/shettyneethi/studyBuddy/blob/master/python-app/test/test_profilemock.py) <br>

Frontend - Unit tests are written for posts component, request modal, App component.  <br>
[Posts test](https://github.com/shettyneethi/studyBuddy/blob/master/Web/src/__tests__/search.test.js) <br>
[App test](https://github.com/shettyneethi/studyBuddy/blob/master/Web/src/__tests__/App.test.js) <br>

More on Unit tests on our [testing page](https://github.com/shettyneethi/studyBuddy/wiki/Testing)  

## Data Persistence
MongoDB Atlas is used for Data Persistence because our posts won't confine to a single schema. It was easier to use Mongo and iterate than to design with a SQL database. Also, MongoDB Atlas avoids all the work and time spent on setting up the environment for MongoDB locally as well as for the deployment. MongoDB Atlas Configuration is [here](https://github.com/shettyneethi/studyBuddy/blob/master/python-app/main.py). **sample-requests** is used as Posts collection and **user_details** as User data collection in MongoDB Atlas
 

## Rest Collaboration internal or API endpoint
Implemented Rest APIs for login, signup, posts and profiles creation, deletion, and updation. <br>
API endpoints for Login and Signup, data stored to Mongo(Flask App): <br>

**/api/login** -  Login to app <br>
**/api/signup** -  Register as new user to app <br>
**/api/logout** -  Logout from session <br>

API endpoints in Kafka Consumer for Posts manipulation(Flask app): <br>

**/api/posts** - Posts creation <br>
**/api/updated/posts** - Posts updation <br>
**/api/deleted/posts** -  Posts deletion <br>

API endpoints for Posts manipulation, data stored to Mongo(Flask App): <br>

**/suggest** - Search suggestion based on course on Homepage <br>
**/api/getMyRequest/<username>** - Get posts from Mongo for the current loggedin user <br>
**/requests/create** - Create new request and store data to Mongo <br>
**/requests/update/<id>** - Update a post with corresponding **id** in Mongo <br>
**/requests/delete/<id>** - Delete a post with corresponding **id** in Mongo <br>
**/api/finalizeGroup/<id>** - To finalize interested study buddy group on a particular post <br>

API endpoints for Profile manipulation, data stored to Mongo(Flask App): <br>

**/api/profile/<user_name>** - Get profile details from Mongo of a current logged in user <br>
**/api/userDetails** - Get all the profiles stored in Mongo <br>
**/api/profile** - Update profile in Mongo <br>

Implementation of Rest APIs:<br>
[Posts](https://github.com/shettyneethi/studyBuddy/blob/master/python-app/main.py) <br>
[Kafka Consumer](https://github.com/shettyneethi/studyBuddy/blob/master/python-app/utility/consumer.py) <br>
[Profiles](https://github.com/shettyneethi/studyBuddy/blob/master/python-app/main.py) <br>
[Login and Signup](https://github.com/shettyneethi/studyBuddy/blob/master/python-app/main.py) <br>

## Production environment
We deployed our [React App](https://studybuddy-5828.appspot.com/) and 2 Flask Apps for [Posts Analyzer](https://api-analyze-dot-studybuddy-5828.appspot.com/) and [Posts handler](https://api-suggest-dot-studybuddy-5828.appspot.com/) on Google App Engine. We deployed one more Flask app, [Kafka Consumer](https://34.71.199.201:8081/) on Google Compute Engine. For real-time updates of posts on our App, first, [Kafka Consumer]() should be authorized. 

## Integration tests
Integration tests for successful and failed post creation, deletion, and updation. The failed scenario has incorrect data and unauthorized access for the resources. <br>
[test_integration](https://github.com/shettyneethi/studyBuddy/blob/master/python-app/test/test_integration.py) tested Flask and Mongo Integration.

More on Integration tests on our [testing page](https://github.com/shettyneethi/studyBuddy/wiki/Testing)

## Using mock objects or test doubles 
We mocked data, Kafka, MongoDB connection, and APIs using **Mock, patch** of **unittest** and **fetchMock** of **fetch-mock**. More about implementation [here](https://github.com/shettyneethi/studyBuddy/blob/master/python-app/test/test_main.py) and [here](https://github.com/shettyneethi/studyBuddy/blob/master/Web/src/__tests__/search.test.js) 

## Production monitoring 
[Monitoring using Google Monitoring and Prometheus](https://github.com/shettyneethi/studyBuddy/wiki/Monitoring)

## Acceptance tests
Implemented end to end testing of App. These tests are automated using [puppeteer](https://jestjs.io/docs/en/puppeteer) in React. By automating user actions tested for successful and failed login, successful and failed signup, successful logout.  <br>
Implementation details: <br>[e2e.test.js](https://github.com/shettyneethi/studyBuddy/blob/master/Web/src/__tests__/e2e.test.js) <br>
More on Acceptance tests on our [testing page](https://github.com/shettyneethi/studyBuddy/wiki/Testing)

## Event Collaboration messaging 
Kafka is used for Event Collaboration messaging. Any post which is created, deleted, or updated is sent to Kafka. When a new message is sent over Kafka's topic, Kafka Consumer sends data to the React App using the Event stream. React App listens to Kafka Consumer(Server sent Events) using EventSource. Posts are updated in real-time on our App. <br>
Implementation details: <br> 
[Kafka](https://github.com/shettyneethi/studyBuddy/tree/master/python-app/utility) <br>
[Event Souce in React](https://github.com/shettyneethi/studyBuddy/blob/master/Web/src/homepage.jsx)<br>

## Continuous Integration/Continuous Delivery
Linked our Git repo to Jenkins hosted on Google Compute Engine. Jenkins pipeline is triggered for every commit on the master branch of our Git repo. The build is successful when all tests are passed. Upon a successful build, the application will be automatically deployed on Google App Engine. NodeJS and Flask are deployed as two different services. More on our Jenkins pipelines at [CI/CD](https://github.com/shettyneethi/studyBuddy/wiki/CI--CD) 
