# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Features
The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with their comments and likes
4. Display all the posts for a date/time period (will have to be minutes in the console app)
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Design
### UML: Use Case Diagram (16 marks)
![Case diagram](https://github.com/Antaurix/ConsoleApps15/blob/master/ConsoleAppProject/App04/Diagram/app04-class-diagram.drawio.png)
### UML: Class Diagram (14 marks)
![Class Diagram](https://github.com/Antaurix/ConsoleApps15/blob/master/ConsoleAppProject/App04/Diagram/app04-consoleapp-classdiagram.png)

###  Testing
1. ![Testing 1.](https://github.com/Antaurix/ConsoleApps15/blob/master/ConsoleAppProject/App04/Images/app04-1.png)
2. ![Testing 2](https://github.com/Antaurix/ConsoleApps15/blob/master/ConsoleAppProject/App04/Images/app04-2.png)
3. ![testing 3](https://github.com/Antaurix/ConsoleApps15/blob/master/ConsoleAppProject/App04/Images/app04-3.png)
4. ![Testing 4](https://github.com/Antaurix/ConsoleApps15/blob/master/ConsoleAppProject/App04/Images/app04-4.png)
5. ![testing 5](https://github.com/Antaurix/ConsoleApps15/blob/master/ConsoleAppProject/App04/Images/app04-5.png)
6. ![testing 6](https://github.com/Antaurix/ConsoleApps15/blob/master/ConsoleAppProject/App04/Images/app04-6.png)
7. ![testing 7](https://github.com/Antaurix/ConsoleApps15/blob/master/ConsoleAppProject/App04/Images/app04-7.png)

## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. As an improvement we could add a global author for both "Posting Messages" & "Posting Images" instead of manually
entering it every time.
2. As usability the idea is already used by most of the websites on the internet already. Each forum blog etc. has already
a posting section.
3. Wasn't able to finish all the menu choices, therefore there are limited improvements and limitations I am able to specify.
4. The application is complicated to implement in websites with HTML/CSS coding language.
5. It requires too many libraries and linked addons to run.