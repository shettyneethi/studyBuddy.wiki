#### What is your project all about? What are you trying to achieve?

Our project is a web application that enables students’ to find peers, with required skills and qualifications, to help with their learning. These can include activities like homework, projects, assignment, and things not related to academics as well. On the whole, it can be viewed as a collaboration app. 

#### Features and Workflow:

We will use the term “Study Buddy” to represent any peer, which the student/user is looking for. As a user when I log in to the system, if  I want to make a request for a study buddy I will provide the details such as course, skill, message and tag it with either homework, project or assignment etc. Every user can see the buddy requests he has made in the ‘My Requests’ page. A user can express his interest in a post by clicking the interested button. As of now,  there is no limit on the number of people who can show interest to a particular post. When a user shows interest in a post, the owner of the post will be notified. The owner of the post is allowed to select among the buddies who showed interest in his post. When he finds the required number of buddies to collaborate with, he can click on the Done button and the post will be deleted from the display on the homepage. 


#### What technologies are you using?

[Tech Stack](https://github.com/shettyneethi/studyBuddy/wiki/Tech-Stack)

#### How are you deploying your system?

We are deploying our application on Google App Engine. NodeJS and Flask are deployed as two different services. MongoDB Atlas gives us access to a cluster through a service directly. Hence, we did not deploy it manually on App Engine.

#### What design decisions have you made?

We decided to use MongoDB because our posts won't confine to a single schema. It was easier to use Mongo and iterate than design with a SQL database. Also MongoDB Atlas was a choice we made over MongoDB because we can avoid all the work and time spent on setting up the environment for MongoDB locally as well as for the deployment. Since GCP gives access to most of its features with a free 300$ credit, we chose to use it as our production environment. We chose to use React as our frontend framework as ours is more or less a single page application and React provides components that can be used to build a dynamic interface. Jenkins was chosen because of its extensive plugins and ease of use.

A user can sign up and sign in to the application. When a user finishes signing up, his credentials will be stored in the MongoDB database. The user is also allowed to log in using their Google account. On successful logging, the user will be routed to the homepage. Once a post is created, it is persisted in MongoDB as well as put onto a Kafka queue to different subscribers. We've have two different Kafka subscribers. The first one indexes the post to make it searchable. The service also suggests for posts using text completion in the search bar. A second subscriber creates notifications when a new post is created. Upon deletion of a post, we delete it from the MongoDB as well and notify search subscriber to make sure it's not searchable anymore.

##### Architecture Diagram:

[Study Buddy Architecture](https://www.lucidchart.com/invitations/accept/e678268b-2e39-4ab2-a3ad-f118af280726)

#### What processes are you using to coordinate your team?

- Project methodology: Agile development
  - (6 sprints, 1 week per sprint) 
  - Demo at the end of every sprint
- Project planning tool: Pivotal tracker
- Communication: Zoom meeting for every iteration and Visual Studio Code for pair programming


#### How is work distributed across the team? Who is doing what for each iteration?

Work distribution can be found [here](https://github.com/shettyneethi/studyBuddy/wiki/Work-Distribution) <br/>

Planning for the project can be found [here](https://github.com/shettyneethi/studyBuddy/wiki/Iteration-Planning)

