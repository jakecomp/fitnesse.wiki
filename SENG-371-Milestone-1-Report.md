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

The Master CI workflow is triggered by 2 events: 
1. Push 
2. Pull Requests  

The workflow uses a build matrix on 2 versions of Ubuntu, namely versions 18.04 & 20.04. The workflow 
then runs the gradle build script and runs all unit tests and acceptance tests. If the build, unit tests, and acceptance tests all run and execute properly the workflow job is considered successful. 

#### The Develop CI Workflow ####  

Much like the master CI workflow the develop workflow is triggered by 2 events: 
1. Push 
2. Pull Requests 

The breakdown of the develop CI workflow is the same as the master workflow where a build matrix is used on 2 versions of Ubuntu and the workflow runs all build, unit test, and acceptance test scripts via gradle. 

### What Challenges Did You Experience? ### 

#### Deprecated Gradle Versions #### 
When starting to create the various workflows we encountered a few errors regarding the gradle version which was used to run the build and test scripts of the project. We originally used a template to start creating our workflows which used Gradle 7.0 but our project used version 6.8.2 which caused few errors. We solved this by ensuring that the gradle version run on the workflow was the same version used in our project gradle scripts. 

#### Java 11+ Won't Compile #### 
During the development of workflows we found out that our project would not compile for Java 11 or newer versions. When investigating this issue we originally tried making the code in our forked repo compatible with newer versions of Java. This quickly became a daunting task however due to the size of the project and the limited time to complete milestone 1. Since this error is an open issue on the main FitNesse project we decided it would be best just to run the project using Java 8. 

# CI Workflow Example #  
Here we provide a simple example of how our workflows would work for a development cycle. Josh has decided to add a text file to the develop branch and pushes up these changes. This push automatically triggers the develop CI to run as shown below: 

Josh pushes up a text file on develop which triggers the develop workflow
![image](https://user-images.githubusercontent.com/44540913/155436598-3cd75630-584a-4eb9-ae88-f50ad85fbdc4.png) 
 
![image](https://user-images.githubusercontent.com/44540913/155436652-a66d8408-304e-46b6-b5cb-0eadfad6544e.png) 

A breakdown of the workflow jobs being run
![image](https://user-images.githubusercontent.com/44540913/155436769-f26e2cf6-192e-4cd2-848e-5e5455945015.png) 

A breakdown of the build matrix
![image](https://user-images.githubusercontent.com/44540913/155436823-03182e31-bfaa-4a1d-886d-5ae1595d1507.png) 

Josh then creates a pull request to master which triggers both workflows 
![image](https://user-images.githubusercontent.com/44540913/155437674-7e4e34ed-1c60-4c6c-8e42-a4dfe7bde7be.png) 

Since we have branch protection on the master branch 2 approving reviews are needed. Ed views the changes and approves them. 
![image](https://user-images.githubusercontent.com/44540913/155437821-15221587-2a98-427d-a458-e1f79c970d83.png) 
![image](https://user-images.githubusercontent.com/44540913/155437846-426a0c55-2e48-4a69-a17e-0b77812a572e.png)  

Jakob also approves the changes and the pull request is now complete.

# Team Work Log # 
Below is the team work log for milestone 1. One Task is missing from the table below which is the research done to find our repo. This was done by all team members spanning several days. This task took approximately ~1 hour of work.
![image](https://user-images.githubusercontent.com/44540913/155438468-d8fc7fea-b0d7-436b-95c8-4ce24efb396e.png)