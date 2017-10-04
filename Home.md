# Problem Solvent
Problem Solvent is a web application that allows people to post a problem they are having in their community as its own page. Students and other professionals can view the problems, create solutions, and submit their solutions to the one who posted the problem. The person with the problem selects the best answer and the user who solved the problems receives points that place them on a global leader board.

## Team members
* Meya Gorbea<br>
mgorbea@csumb.edu<br>
Github: github.com/meyag9<br>
Slack: @mgorbea<br>

* Manuel Gonzalez<br>
mangonzalez@csumb.edu<br>
Github: github.com/manny42g<br>
Slack @manny42g<br>

* Nigel Hardy<br>
nhardy@csumb.edu<br>
Github: github.com/nigelhardy<br>
Slack @nigelhardy<br>


## Deliverables
We aim to deliver a web application that allows users to post problems and provide solutions to those problems. There will be a leaderboard based on the users ability to solve the community issues. The app will allow users to login using their existing google accounts.

## Motivation
We want to create a bridge between those fortunate enough to have the knowledge to solve community problems, and those experiencing them in their lives. It will also give students an opportunity to use their education in a real-world situation.

## Approach and Technologies
* Python / EC2 Server
  * Application logic will be implemented in Python and will run within Heroku. 
* Database/Search
  * SQLAlchemy database 
  * Search
  * DynamoDB queries, if just simple search by ingredient or by tags, otherwise Amazon
* Web client:
  * Bootstrap/jQuery/Javascript/CSS will be used for the frontend
* User Login
  * Google Login will be used for user login

## Dependencies and Risks
We plan to create a small scale web application which may cause problems if too many users sign up as our app will not be scalable. The technology we are using is new to us, so we will allow ourselves time to do research and get familiar with SQLAlchemy and Flask. 

## Milestones
### Milestone 1
We aim to have user functionality complete by this milestone. The base of our app will allow a user to create and account, login, and post comments/problems. By the end of this milestone we anticipate the app to be unpolished and unstyled. 
### Milestone 2
Building on the above, we’d like to create a user friendly experience by adding style to the page. At this point, users will be able to post problems and they will be saved into a database. Only the user who posted the problem will be anle to view the solutions that have not yet been approved.
### Milestone 3
We plan to spend the last few weeks creating a ranking sytem for the user experience. This will allow the user that posted a problem to select their favorite answer and create a ranking system. We will also polish the styling and add simple finishing touches. 

## User Stories
### User Story #1)

### User Story #2)

### User Story #3)

### User Story #4)

### User Story #5)

### User Story #6)

### User Story #7)

### User Story #8)

### User Story #9)

### User Story #10)

