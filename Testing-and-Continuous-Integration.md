## CircleCI Status [![CircleCI](https://circleci.com/gh/CSUMB-SCD/problem_solvent.svg?style=svg&circle-token=9bbddaaa4310633b363982d784075154253134f2)](https://circleci.com/gh/CSUMB-SCD/problem_solvent) 
[CircleCI Link](https://circleci.com/gh/CSUMB-SCD/problem_solvent)

# CircleCI Setup
We are using CircleCI and the Django testing suite called Django-nose. It allows us to test Django specific functions and features. Each part of our project is separated into folders that Django calls 'applications.' That allows us to run tests on each application independently. Each app is divided into models, which holds the data, and views, which displays the pages. The templates are not included and it outputs html that allows us to view which lines are covered and which are not. 
## CircleCI and Heroku
We setup our master branch to automatically deploy and wait or CI to pass beforehand. We also have a little badge on our README that display the current CI status.
## Coverage
Coverage: 71%
We are hosting the coverage analysis, which would not be in a real production website. However, we found the tool useful and wanted to show it off.
[HTML Unittest Coverage Analysis](https://problem-solvent.herokuapp.com/coverage/index.html)
![coverage](https://user-images.githubusercontent.com/9092087/34022349-99541666-e0f3-11e7-8e40-6bc9e438fd11.png)
## Other Testing 
We used manual testing to check that everything displayed correctly and its variance from device to other device size.
[Manual Test Cases](https://docs.google.com/spreadsheets/d/1vkbqXmra_dMZFW-6auNc2_7POnvYKwShZy2EzT8WF0U/edit#gid=0)