# Introduction # 
As mentioned in the first milestone report, Fitnesse is a Java web based testing suite. The overall goal of Fitnesse is for all stakeholders to observe/test how the desired software should work, to how it actually works. The creator of this repo Robert Martin (aka "Uncle Bob") is a well known software engineer who wrote the book "Clean Code" and is a big supporter of test driven development. 

# Code Smells #
![image](https://user-images.githubusercontent.com/44540913/158478790-dd701dd4-81a0-41c5-8878-8819cf566eb3.png)  
Image Credit: https://www.emoji.com/brand-icons/icons/face+smelling+stench-emoji-5484/  

## Bloaters: Large Classes and Methods ##  
As defined in class, a bloater is one segment of code (like a class or method) which is excessively large because it is attempting to do too much. An example of this is a class which is performing a large amount of tasks which could be easily separated into multiple classes focusing on one specific task. These code smells negatively impact software development as bloaters are often hard to test because they perform so many different jobs, hard to read because of the sure size, and hard to maintain because it is difficult to keep tracks of all the jobs the class/method is doing.  

There are multiple solutions when dealing with bloaters, one of the most common being extracting class/methods out of the bloater in order to reduce the overall size of the software in question in order to improve readability and maintainability. This is the solution we used with the bloater class we identified. 

## Refactoring of Bloated Code ## 
### 1. Issue #10 (Fixture.java) ###

This bloater class we identified by manually examining the Fixture.java file. We noticed multiple comments within the Fixture class from other developers which stated that this class needs to be made smaller as shown by the image below  

![image](https://user-images.githubusercontent.com/44540913/158886828-0938c509-b954-4d2b-83dc-6f385fa313f4.png) 

Further examining the class we observed that there exists a class within the Fixture class with of significant size. This class is the CellComparator class, and we also seen another comment by previous developers stating that this class should be extracted out of the Fixture class as shown below: 

![image](https://user-images.githubusercontent.com/44540913/158887485-2257279e-4f24-4057-a0ea-a547bfb08b97.png) 

Upon looking through some of the issues in the original repo, we found that a few developers where thinking of other possible uses of the CellComparator class outside of Fixture class so we decided it was appropriate to extract this class out of the Fixture class. By not refactoring this class, it could cause a bottleneck in future work as any new features to be added to CellComparator could be hard to test due to the increasing complexity of the Fixture class and test suite, and it would make the overall class even more difficult to understand.

The plan for this refactoring was extract the CellComparator class out of the Fixture class. We used the 'Analyze Code' function from Intellij so determine if any other classes use the CellComparator functionality. We noticed that within the Fixture class the method that uses the CellComparator is a private void method. Since this was the case, we decided to keep the refactoring from becoming excessively large, that we will extract the CellComparator out of the class and great a getter method for retrieving an instance of the CellComparator and not worry about other classes that use the Fixture class because the scope of CellComparator is contained within the Fixture class. It appears that future work is coming that will change how CellComparator is used within the Fixture class and other classes but this has yet to happen. 
 
With the aid of Intellij we safely extracted CellComparator into it's own class and created a get method in the Fixture class as shown by the images below: 

![image](https://user-images.githubusercontent.com/44540913/158892360-e26ae4a5-40e8-4d81-8fd1-71841d0d3d1a.png)  

![image](https://user-images.githubusercontent.com/44540913/158894194-e96aa1d1-b4aa-4b5e-85a6-52eeb5355788.png) 

During the refactoring we also removed some temporary null values passed to the CellComparator class which were redundant in order to further improve code quality/readability.  

In order to test that our refactored code still exhibits the correct behaviour we ran the FixtureTest.java file since currently the use CellComparator is contained within Fixture. As shown below we can see that all tests passed, which provides confidence that our refactored code is correct. 

![image](https://user-images.githubusercontent.com/44540913/158895168-8c7664c3-8e4e-4a77-a8d9-a04344d2bad8.png) 


## Dispensables: Duplicate Code ## 
Throughout the repo we found a number of Dispensables code smells, mainly duplicate code. In class we learned that duplicate code is defined as identical (or very similar) code in multiple locations of the software project. To identify this code smell we used both manual inspection, and using the 'Analyze Code' function on Intellij. Once we found duplicate code we utilized some popular refactor functions on intellij including the 'Extract Method' which was particularly useful for handling a lot of duplicate code we found. 
 
### Refactoring of Duplicate Code ### 
### 1. Issue #16 (Repeated if checks)  ###

For this refactoring, we found duplicate code in the form of multiple if statements in the TypeAdapter.java file which is shown by the image below. The reason why this line of code is considered duplicate code is because there are many lines of code which returns the same value. This is also a non-ideal design because if more 'true' states where to be added, additional if statements would be required which has an impact on code scalability and maintenance. This design is also hard to read when initially trying to understand what is going.

![image](https://user-images.githubusercontent.com/44540913/158508481-18884cc6-e9ad-4344-9bee-8a854977e851.png) 

The planned refactoring for this particular issue was consolidating all of the if statements into a method and extracting the logic out of the method. Following this plan we arrived at the new refactored solution which is shown below:  

![image](https://user-images.githubusercontent.com/44540913/158508862-5e99c3dd-7073-495d-825e-ace3364f37b5.png) 

The refactored code resulted in better readability as well as scalability, as it stores all of the 'true' states in a list instead of a long line of if statements. In the future if additional 'true' values need to be added, they can easily be added to the list instead of adding an additional if statement. 

To confirm that this refactored solution still worked properly within the entire project we ran the unit tests originally provided in the repo which covered our new refactored TypeAdapter.java file as shown by the image below:  

![image](https://user-images.githubusercontent.com/44540913/158509059-f58c517a-b684-4207-9142-d14435d4c758.png)     


### 2. Issue #11 (TypeAdapter.java) ###

NOTE: We attempted to refactor the excessive amount of if statements within adaptFor method inside the TypeAdapter class. Sadly due to the time limitations placed on this milestone we were unsuccessful in providing a refactored solution that passed all related unit tests provided by the repo, however we believe it is important to discuss the code smell, and the approach we took to refactor this method.  

We originally examined the TypeAdapter class as a potential bloater code smell, however during further examination we observed a duplicate code smell in the form of excessive if statements within the adaptFor method as shown by the image below: 

![image](https://user-images.githubusercontent.com/44540913/158899799-b469c358-f8d6-4fb4-87f5-9fe82710191b.png) 

As we can there is an excessive amount of if statements just to determine which type has been passed, and return a typeAdapter for that specific type. This code is not very scale-able since if additional types are supported in the future one would have to create an additional if statement to return a typeAdapter of that type. This code also lacks readability which hinders how well developers are able to maintain this code.  

We attempted to consolidate all the multiple if statements into their own methods. An example of the methods we tried to implement is shown below:  

![image](https://user-images.githubusercontent.com/44540913/158931854-c374cc6d-6007-46a0-899c-646a0d6b866b.png)


Sadly, this proved more difficult than expected. When attempting to refactor we ran into particular difficulty with differentiating primitive types from class types (Like int vs Integer) when we ran the tests, especially with the refactoring for accepting arrays, as arrays can be of multiple types. After talking with Jens, we decided to move on from this segment of code we were attempting to refactor given the time constraints for this milestone. We are confident that with more time we would have been successful in refactoring this code segment, but the time spent on trying to get this segment of code to work properly was starting to impact our other refactoring issues. 

We wanted to mention this code smell in our report as it was a good learning opportunity for the entire team, even though it did not end successfully.


### 3. Issue #12 (ContextConfigurator.java) ### 

This code smell we identified with the use of the 'Analyze Code' function with Intellij. The code in question is the switch statements in the ContextConfigurator class shown below. Under the 'CONTEXT_ROOT' case we see duplicate logic in the form of multiple if statements which falls in line with the duplicate code smell. The if statements within the switch case make it difficult to understand what exactly the logic is behind the code. 

![image](https://user-images.githubusercontent.com/44540913/158937797-c2b7c08a-aee8-40f1-90b0-49165c96491f.png) 

In order to improve the readability of this code segment we decided we could extract the logic from the if statements into a method. To do this we used the 'Extract Method' feature from our IDE. By extracting out a method, we improve the overall code readability which in turn provides easier to maintain code for future developers. During our refactoring we found we could further extract some methods, namely the `isRootEnds()` and `isRootStarts()` functions. We decided to further extract these two functions as it again improves on overall code readability.


![image](https://user-images.githubusercontent.com/44540913/158511464-cdebebba-0751-47a0-9ec2-5da1a5da76ac.png) 

To verify that the refactored was working properly and as indented we made use of the ContextConfiguratorTest class which specifically test our refactored solution as shown by the image below.

![image](https://user-images.githubusercontent.com/44540913/158511979-7c760061-c8d1-4d54-91b6-2265eedd3031.png)    

### 4. Issue #17 (FitNesse.java) ### 

This code smell we found with the aid of the 'Analyze Code' of our IDE which identified duplicate logic within the FitNesse class. The duplicate logic is shown in both the executeSingleCommand and createGoodResponse methods. These methods both manually create a responder object which our IDE highlighted. The two methods are shown in the images below.

![image](https://user-images.githubusercontent.com/44540913/158939491-633a0ae9-bd58-4d57-8fd7-987b0dcb3002.png) 
![image](https://user-images.githubusercontent.com/44540913/158941608-f527ca90-0406-4e97-b3a1-4060c0c0805a.png)


Upon discussion with the group it was agreed that this was an instance of duplicate code, especially regarding creating a responder object. We also believe that my extracting out a getResponder method from the methods would even more duplicate code being created. By extracting out a method for getting the responder object, we make improve the overall code readability as maintainability. If in future work changes are done to how responder objects are created, a developer would possibly have to manually check all places where a responder object is used within the class, instead of only having to deal with a single get method.

The plan for refactoring was to use our IDE to safely extract the getResponder method out. The final results of our refactoring is shown by the image below: 

![image](https://user-images.githubusercontent.com/44540913/158940275-90123203-f65d-48e6-bc9f-07c5af7e6387.png) 

Of course we want to verify that our refactored code is still working correctly. We found the FitNesseExpediterTest which provides test coverage of our refactored method. Our refactored code was deemed to be correct as shown by the test results below: 

![image](https://user-images.githubusercontent.com/44540913/158940724-9f941e4d-9f1a-46dc-8f56-ef074b577cf6.png) 


### 4. Issue #18 (Comment.java) ### 

This refactoring focuses on dead code. The code in question is the Comment class. We identified this code smell by manual inspection as we could see that this class is contained no logic. Upon further inspection with our IDE we found that no other classes use this class which provides further evidence that we are dealing with a dead code smell. This class is shown in the image below: 

![image](https://user-images.githubusercontent.com/44540913/158942961-0f0170eb-7021-43bb-820d-447f9cb59272.png) 

As one can clearly see, this class contains no logic. Looking at the commit history of this class we observed that this file was last edited in 2008, so after a brief discussion we agreed that no future work is being planned in this class and that it was safe to delete. By removing dead code we save space within our repo and also cut down on unnecessary clutter, which makes the overall repo easier to navigate and understand. 

We used Intellij's safe delete class to safely remove the class by first ensuring that no other classes was using the Comment class. To ensure that our overall code base was still working properly we ran all of the tests within the repo on our local machine, and then automatically thanks to the workflows we have setup during the last milestone assignment. As we can see from the image below, our overall code base appears to still be behaving properly, which provides confidence that removing the dead Comment class was correctly done. 


![image](https://user-images.githubusercontent.com/44540913/158943534-ff200653-25c4-4f4c-9b80-13863871b16f.png) 

# Conclusion # 

In conclusion we were able to perform multiple refactorings within the fitnesse repo. Sadly not all refactoring tasks was done successfully, especially the adaptFor method within the TypeAdapter class. The amount of time we spent on attempting to refactor this method had a negative impact on some of the other refactorins we attempted due to the time constraints of this project. 

Reflecting on the work we did, we believe we should have moved on earlier from the adaptFor method to find other code that needed to be refactored, however our team did get a good learning experience from the overall process. In the end we were able to perform 5 complete refactoring tasks and verify our solutions with the provided unit tests within the repo.

# Work Log # 

The work log for our team can be seen by the table below. Most (if not all) work was done as a group to ensure that everyone contributed equal amounts of work. It's difficult to gauge the amount of time spent on each task since most of the time the work spanned over a few days. The approximated total hours of work is 20 hours.

![image](https://user-images.githubusercontent.com/44540913/158972009-8da203df-8bb5-44ed-9f4d-8ac6e989bcf0.png)






