# Introduction # 
As mentioned in the first milestone report, Fitnesse is a Java web based testing suite.  

# Code Smells #
![image](https://user-images.githubusercontent.com/44540913/158478790-dd701dd4-81a0-41c5-8878-8819cf566eb3.png)  
Image Credit: https://www.emoji.com/brand-icons/icons/face+smelling+stench-emoji-5484/  

## Bloaters: Large Classes and Methods ##  
In this repo we found multiple instances of bloaters. As defined in class, a bloater is one segment of code (like a class or method) which is excessively large because it is attempting to do too much. An example of this is a class which is performing a large amount of tasks which could be easily separated into multiple classes focusing on one specific task. These code smells negatively impact software development as bloaters are often hard to test because they perform so many different jobs, hard to read because of the sure size, and hard to maintain because it is difficult to keep tracks of all the jobs the class/method is doing.  

There are multiple solutions when dealing with bloaters, one of the most common being extracting class/methods out of the bloater in order to reduce the overall size of the software in question in order to improve readability and maintainability. This is the solution we commonly pursued when we encountered bloaters.

## Dispensables: Duplicate Code ## 
Throughout the repo we found a number of Dispensables code smells, mainly duplicate code. In class we learned that duplicate code is defined as identical (or very similar) code in multiple locations of the software project. To identify this code smell we used both manual inspection, and using the 'Analyze Code' function on Intellij. Once we found duplicate code we utilized some popular refactor functions on intellij including the 'Extract Method' which was particularly useful for handling a lot of duplicate code we found. 
 
### Refactoring of Duplicate Code ### 
1. Issue #16 (Repeated if checks)  

For this refactoring, we found duplicate code in the form of multiple if statements in the TypeAdapter.java file which is shown by the image below. The reason why this line of code is considered duplicate code is because there are many lines of code which returns the same value. This is also a non-ideal design because if more 'true' states where to be added, additional if statements would be required which has an impact on code scalability and maintenance. This design is also hard to read when initially trying to understand what is going.

![image](https://user-images.githubusercontent.com/44540913/158508481-18884cc6-e9ad-4344-9bee-8a854977e851.png) 

The planned refactoring for this particular issue was consolidating all of the if statements into a method and extracting the logic out of the method. Following this plan we arrived at the new refactored solution which is shown below:  

![image](https://user-images.githubusercontent.com/44540913/158508862-5e99c3dd-7073-495d-825e-ace3364f37b5.png) 

The refactored code resulted in better readability as well as scalability, as it stores all of the 'true' states in a list instead of a long line of if statements. In the future if additional 'true' values need to be added, they can easily be added to the list instead of adding an additional if statement. 

To confirm that this refactored solution still worked properly within the entire project we ran the unit tests originally provided in the repo which covered our new refactored TypeAdapter.java file as shown by the image below:  

![image](https://user-images.githubusercontent.com/44540913/158509059-f58c517a-b684-4207-9142-d14435d4c758.png)   



2. Issue #12 (ContextConfigurator.java) 
This refactoring was similar to the one shown above where we have multiple lines of code performing very similar tasks, namely the 2 if statements in under the 'CONTEXT_ROOT' case as shown below: 


![image](https://user-images.githubusercontent.com/44540913/158510590-7fab20ae-5bb6-415a-b681-e73094619e0f.png)  

To tackle this code smell we planned on again extracting out the conditional statements and decomposing it into two methods. To perform this refactoring we used the 'Extract Method' function from Intellij which resulted in the refactored solution shown below: 

![image](https://user-images.githubusercontent.com/44540913/158511464-cdebebba-0751-47a0-9ec2-5da1a5da76ac.png) 

This refactoring greatly improves on readability and helping other engineers understanding/maintaining the class in future work. To ensure that the refactored ContextConfiguartor.java file we ran the provided unit tests for this class as shown below: 

![image](https://user-images.githubusercontent.com/44540913/158511979-7c760061-c8d1-4d54-91b6-2265eedd3031.png)   


# Work Log # 

The work log for our team can be seen by the table below: 

![image](https://user-images.githubusercontent.com/44540913/158513953-fc7ae829-6b4d-4453-b58c-cf6486efaf2a.png)





