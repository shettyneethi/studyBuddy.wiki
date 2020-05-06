#### What is your project all about? What are you trying to achieve?

Our project is a web application that enables students’ to find peers, with required skills and qualifications, to help with their learning. These can include activities like homework, projects, assignment, and things not related to academics as well. On the whole, it can be viewed as a collaboration app. 

#### Features and Workflow:

We will use the term “Study Buddy” to represent any peer, which the student/user is looking for. As a user when I log in to the system, if  I want to make a request for a study buddy I will provide the details such as course, skill, message and tag it with either homework, project or assignment etc. Every user can see the buddy requests he has made in the ‘My Requests’ page. A user can express his interest in a post by clicking the 'Like' button. As of now,  there is no limit on the number of people who can show interest to a particular post. When he finds the required number of buddies to collaborate with, he can click on the 'Finalize' button and the post will be deleted from the display on the homepage. He can contact the buddies who expressed their interest in his post by clicking on 'Contact' button. This button click will open a default third party mail app with the interested people's e-mail ID's tagged in the "To" section of the mail. If the user wants to delete a post, he can do so by opening the MyRequests page and clicking on the 'Delete' button. A user can view a pie chart of the skills of the people who have previously worked together on a buddy request with a specific skill requirement. 
#### What technologies are you using?

[Tech Stack](https://github.com/shettyneethi/studyBuddy/wiki/Tech-Stack)

#### How are you deploying your system?

CI/CD pipeline: Our master branch is connected with the Jenkins pipeline where all the tests are run. On successful build, the application will be automatically deployed on Google App Engine. NodeJS and Flask are deployed as two different services. MongoDB Atlas gives us access to a cluster through a service directly. Hence, we did not deploy it manually on App Engine.

#### What design decisions have you made?

The design decisions that we made for this project can be found [here](https://github.com/shettyneethi/studyBuddy/wiki/Design-Decisions)

#### Architecture Diagram:

[![Study-buddy-architecture-1.png](https://i.postimg.cc/QNY8YgJD/Study-buddy-architecture-1.png)](https://postimg.cc/LhfFn1WQ)

#### What processes are you using to coordinate your team?

- Project methodology: Agile development
  - (6 sprints, 1 week per sprint) 
  - Demo at the end of every sprint
- Project planning tool: Pivotal tracker
- Communication: Zoom meeting for every iteration and Visual Studio Code for pair programming


#### How is work distributed across the team? Who is doing what for each iteration?

Work distribution can be found [here](https://github.com/shettyneethi/studyBuddy/wiki/Work-Distribution) <br/>

Planning for the project can be found [here](https://github.com/shettyneethi/studyBuddy/wiki/Iteration-Planning)

