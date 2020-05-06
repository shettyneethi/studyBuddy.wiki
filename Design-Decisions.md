Below are the design decisions that we made for our project:

* **GCP** - Free credits and GAE 

* **MongoDB Atlas** - We decided to use MongoDB because our posts won't confine to a single schema. It was easier to use Mongo and iterate than to design with a SQL database. Also, MongoDB Atlas was a choice we made over MongoDB because we can avoid all the work and time spent on setting up the environment for MongoDB locally as well as for the deployment.

* **React** -  We chose to use React in our project as it is easy to develop a component-based application that can be used to build a dynamic interface.

* **Flask** - Easy to setUp API routes and previous experience with Flask.

* **Jenkins** - Flexible, powerful, easy to deploy.

* **Kafka** - Easy to use, scalable, reliable, easy to deploy. Usually, its purpose is to queue up the real time events. In our case, it is the post updates which includes actions such as post creation, post deletion, a user liking a post etc.,
