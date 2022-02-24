# Introduction #  

### Project Description ### 
FitNesse is a software testing tool as well as collaboration tool. Fitnesse is a wiki web server which allows for interactive acceptance tests to compare what the software should do to what the software actually does. Fitnesse makes it easy to allow all stakeholders to participate in the testing and design of the software early in the development cycle.  

### Where Did You Find It? ### 
We found the FitNesse project by searching for top recommended Java programs. The original repo can be found [here](https://github.com/unclebob/fitnesse) 

### Why Did You Select This Project? ### 
There are several reasons why we choose this project: 

* Meets the project requirements (Java Web App) 
* It is a well defined (good documentation) and well supported project with frequent commits 
* While being a large project it is still manageable and easy to learn 
* It has well designed build and test scripts


# Migration to CI # 

### What Changes Did We Make? ### 
We started by first creating branch protection rules for the master branch. The rule we defined is that any pull request to the master branch would require 2 approving comments so that all team members were satisfied with any new changes while protecting the branch from undesired changes. 

The next step involved creating two branches release and develop. After this we started by creating 2 workflows, one for the master branch and one for the develop branch.  

### Describe The Workflows ### 

#### The Master CI Workflow #### 

The master CI workflow is triggered by 2 events: 
1. Push 
2. Pull Requests  

The workflow uses a build matrix on 2 versions of Ubuntu, namely versions 18.04 & 20.04. The workflow 
then runs the gradle build script and runs all unit tests and acceptance tests. If the build, unit tests, and acceptance tests all run and execute properly the workflow job is considered successful.    

# CI Workflow Example # 

# Team Work Log #
