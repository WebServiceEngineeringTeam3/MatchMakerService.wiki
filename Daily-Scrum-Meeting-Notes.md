# 02/02/2021
WSE Team 3 conducted our first meeting this evening. We went over our Jira board to create new stories/tasks and point them out. Kimberly, Srikanth, and Eric will be focusing on creating the database schema with data, research on what platform to host our applications such as AWS, GCP, etc., and create the homepage for the React UI application. Currently, we do not have any impediments.

# 02/03/2021
Kim started creating the database tables in MySQL. I also found a website called Mockaroo to generate the mock data.

# 02/04/2021
Kim has the database schema and mock data created.  Not sure where you want this uploaded in Git repository.  Can discuss on Saturday.
Eric started to create Homepage and SearchModal components. Added test cases

Srikanth looked at developing a react based app in heroku.

# 02/05/2021
Srikanth  evaluated  using was amplify for the project.
# 02/06/2021
Eric has updated the Homepage component and will be discussing application flows today.
Srikanth has been looking into Amplify and Heroku. He recommends AWS Amplify to host our applications.
Currently, we do not have any impediments.

# 02/07/2021
Eric, Kimberly, and Srikanth conducted IPM for Sprint 2. We have created stories and tasks, and divided them among team members. Srikanth has been assigned to look into how to create pipelines for our apps in both prod and non-prod environments. Eric and Kimberly will begin to get more familiar with AWS services, and look into how to setup a database in AWS for our Java springboot app to use

# 02/13/2021
Eric spent time looking into how to setup DynamoDB instance locally and how to connect Java Springboot app to interact with DynamoDB through Spring Data JPA. Added integration test cases to assert that the microservice is connecting to db and working properly

# 02/13/2021
Kim researched AWS Amplify.

# 02/14/2021 
Kim set up MySQL database on Cloud Clusters site.  Posted connection info to MS Teams.
Srikanth started to look at deploying java REST api end point in Amplify.

# 02/15/2021
Kim added firstname, lastname, and age to database.  Generated data from Mockaroo for new fields.

# 02/16/2021
Eric completed processPlayer endpoint to CREATE or UPDATE Player Profile. Need to attempt to deploy Java application to Amplify to see how it will behave in that environment
 

# 02/16/2021
Kim researched setting up DynamoDb on AWS Amplify.

#02/18/2021
Srikanth started to look at deploying java REST api end point in Amplify. No easy way to do this. NodeJs is default and it creates a CRUD API

#02/19/2021
Srikanth was able to deploy a NodeJS app in Amplify. But looks like Eric's approach is more practical.

# 02/19/2021 
Kim updated database on CloudClusters.  Dropped id field.  gamer_id field is primary key.

# 02/20/2021 
Kim created dump of Matchmaker db, structure and data.  Put on GitHub.