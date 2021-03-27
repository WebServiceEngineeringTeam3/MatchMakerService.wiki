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

Kim researched AWS Amplify.

# 02/14/2021 
Kim set up MySQL database on Cloud Clusters site.  Posted connection info to MS Teams.
Srikanth started to look at deploying java REST api end point in Amplify.

# 02/15/2021
Kim added firstname, lastname, and age to database.  Generated data from Mockaroo for new fields.

# 02/16/2021
Eric completed processPlayer endpoint to CREATE or UPDATE Player Profile. Need to attempt to deploy Java application to Amplify to see how it will behave in that environment
 
Kim researched setting up DynamoDb on AWS Amplify.

# 02/18/2021
Srikanth started to look at deploying java REST api end point in Amplify. No easy way to do this. NodeJs is default and it creates a CRUD API. 
Eric looked into other Platform services to host apps. Pivotal Cloud Foundry unfortunately is no longer accepting new clients as of January 15th 2021. Started looking into Google Cloud Platform and after looking into some tutorials, was able to deploy java springboot application on Google Cloud Run. Tried to deploy React app to GCP but was unable to do so, getting an error about trying to upload too many files. Our team needs to do further research on how to host our apps in one platform

# 02/19/2021
Srikanth was able to deploy a NodeJS app in Amplify. But looks like Eric's approach is more practical.

Kim updated database on CloudClusters.  Dropped id field.  gamer_id field is primary key.

# 02/20/2021 
Kim created dump of Matchmaker db, structure and data.  Put on GitHub.

# 02/21/2021
Eric and Kim pair programmed on user interface. Users can now search for player profiles by gamer ID. Users can also create player profiles through the form page, but after clicking on submit button, UI gets stuck on Loading component even through the profile does get created through microservice. Need to work on fixing this issue

Srikanth started to investigate was code deploy for deployment
# 02/23/2021
Eric fixed the UI issue and got the Loading component unstuck. UI is now creating profiles correctly, and throwing error message when trying to create profile with existing gamerId

# 02/25/2021
Eric and Kim added unit test cases in java backend app for manager and service layers

Srikanth : code deploy setup  complete , but deploy job failing. 

# 02/26/2021
Srikanth  still investigating  code deploy failure. 

# 03/04/2021 
Added gamer_friends table to database.  Working on queries.
Garrett : Fixed build warnings, Added .gitignore file to make sure the node_modules folder is not checked in. Resolved peer dependency issues. Looked at pipeline integration. 
Eric and Garrett started to pair program on Search for Players functionality on the user interface. Modified mock backend service to only get a list of players and will start building FriendsPage component today

# 03/06/2021
Eric and Garrett added PlayerDetails component to render each Player information in a structured format, including the user's player statistics. Added test cases for PlayerDetails and FriendsPage components

# 03/09/2021
Eric worked on adding functionality in user interface to select players in Friends Page, and add them as friends to player profile, displaying them on PlayerInfo Page

# 03/13/2021
Eric and Garrett worked on adding SearchFriendsPage component, allowing the user to select filters to use to search for friends. System is now hitting new search API, passing these filters, fetching and displaying results on the screen.
Kim added a new table for groups of friends along with some test data.

# 03/14/2021
Kim created a new stored procedure to insert into the group table and put new queries into GitHub.

# 03/16/2021
Eric worked on creating FriendID and FriendInfo components to change each gamerId being displayed on the player profile page into links so that when the user clicks on any of them, the system will make the call to get that player info and display it on the screen. Also, Eric added cancel buttons on some screens to improve navigation

# 03/23/2021
Kim backed up the database and put a copy of the schema in Github.

# 03/25/2021
Eric worked on the following:
* Modified /getPlayer endpoint to include populated groupsList in order to start displaying on User Profile Page
* Created new GET endpoint /gamer_friends to retrieve full information for each friend on user's friendsList, accepting a list of gamer IDs
* Modified /group POST endpoint to accept list of gamer_friend_ids to be included in gamer_group_id when saving this group info in DB

# 03/26/2021
Eric worked on creating groups functionality and editing profile functionality in user interface