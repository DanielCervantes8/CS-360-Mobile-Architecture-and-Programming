# CS-360-Mobile-Architecture-and-Programming

Inventory Manager Application

Briefly summarize the requirements and goals of the app you developed. What user needs was this app designed to address?

The application I developed throughout this course was called Inventory Manager. The main purpose of this application was to provide warehouse employees, inventory managers, and small business owners with a simple and efficient way to manage their inventory. The application allows users to create an account, log in, add inventory items, update quantities, edit existing information, and delete items. I also implemented an optional SMS notification system that notifies users when an existing inventory item reaches a quantity of zero. My overall goal was to develop an application that made inventory management easier while remaining organized, secure, and easy to use.

What screens and features were necessary to support user needs and produce a user-centered UI for the app? How did your UI designs keep users in mind? Why were your designs successful?

My application consisted of five main screens: the login screen, inventory management screen, item editor screen, stock alerts screen, and SMS notification settings screen. When designing these screens, I wanted to focus on simplicity, consistency, and ease of navigation. I used consistent colors, clearly labeled buttons, and organized layouts so users could easily understand how to interact with the application without feeling overwhelmed.

I also included features such as inventory search, quantity adjustment buttons, out-of-stock indicators, and confirmation messages when users successfully saved or updated an item. Another important design decision was allowing users to continue using the application without granting SMS permissions. I believe my designs were successful because users could complete their main tasks without having to navigate through unnecessary screens or enable features they did not want to use.

How did you approach the process of coding your app? What techniques or strategies did you use? How could those techniques or strategies be applied in the future?

My approach to coding the application was to break the development process down into smaller, more manageable steps rather than trying to implement everything at once. I started by implementing the SQLite database and login functionality before moving on to inventory management, stock alerts, and SMS notifications. I also separated different responsibilities into individual Java classes, which helped keep my code organized and made it easier to troubleshoot.

Some of the techniques I used throughout development included encapsulation, input validation, reusable methods, and incremental testing. Testing each major feature before moving on to the next helped me identify issues without having to go through the entire application to determine where a problem was coming from. Moving forward, I plan to continue using these techniques because they make the development process more manageable and help improve the organization and maintainability of my code.

How did you test to ensure your code was functional? Why is this process important, and what did it reveal?

Throughout the development process, I tested my application using Android Studio and the Android emulator. Some of the features I tested included account registration, login authentication, adding and deleting inventory items, updating quantities, and database persistence. I also tested invalid inputs, incorrect passwords, duplicate usernames, and whether inventory records remained separated between different user accounts.

One specific requirement I tested was whether users could update inventory quantities and retrieve the updated information after closing and reopening the application. I also used two Android emulators to test SMS notifications and verified that denying SMS permission did not prevent users from accessing the application's main features. This process was important because it helped me identify issues that were not immediately noticeable when reviewing the code. One of the biggest lessons I learned was that just because an application compiles without errors does not necessarily mean that every feature is working as intended.

Consider the full app design and development process from initial planning to finalization. Where did you have to innovate to overcome a challenge?

One of the biggest challenges I encountered throughout this project was getting the SMS notification system to work properly. Although my application was generating outgoing messages, the second Android emulator was not initially receiving them. To overcome this issue, I used Logcat to help troubleshoot the problem, verified that both emulators were running, and experimented with different phone number formats until I was able to get the notifications working.

I also had to consider how to prevent users from receiving unnecessary or repeated notifications. To address this, I implemented the notification system so that an alert would only be triggered when an existing inventory item's quantity changed from a positive number to zero. Overcoming these challenges helped me gain a better understanding of Android permissions, debugging, and the importance of trying different approaches when something does not work as expected.

In what specific component of your mobile app were you particularly successful in demonstrating your knowledge, skills, and experience?

I believe I was particularly successful in implementing the database and user authentication components of my application. I used SQLite to store user accounts and inventory records while ensuring that each user could only access their own inventory through the application. I also implemented password hashing with randomly generated salts rather than storing passwords as plain text.

What I enjoyed about this part of the project was being able to apply knowledge I had gained from previous courses, including database management, object-oriented programming, and software security. Since I am interested in pursuing a career in software development and cybersecurity, I believe this component demonstrates my ability to develop functional applications while also considering security. Overall, this course helped me gain a better understanding of the entire mobile application development process, from identifying user needs and designing an interface to developing, testing, and preparing an application for release.

Technologies Used

Java

XML

SQLite

Android Studio

Android SDK

Android Emulator

Gradle

GitHub

Project Artifacts

Project Three App Code Design: Completed Inventory Manager application, including the finalized user interface, database functionality, user authentication, inventory management, and SMS notification system.
Android Emulator

GitHub
