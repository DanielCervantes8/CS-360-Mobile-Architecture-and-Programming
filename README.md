# CS-360-Mobile-Architecture-and-Programming

Inventory Manager Application

Briefly summarize the requirements and goals of the app you developed. What user needs was this app designed to address?

The application I developed throughout this course was called Inventory Manager. The main purpose of this application was to provide warehouse employees, inventory managers, and small business owners with a simple and efficient way to manage their inventory. The application needed to allow users to create an account, log in, add inventory items, update quantities, edit existing information, and delete items. Another requirement was to implement an optional SMS notification system that would notify users when an existing inventory item reached a quantity of zero. My overall goal was to develop an application that simplified inventory management while remaining organized, secure, and easy to use.

One question I still have about developing and launching a mobile application is how developers test a signed release of their application before making it publicly available on the Google Play Store. I would like to learn more about how developers conduct testing across different Android versions, identify potential security vulnerabilities, and gather feedback from a small group of users before officially launching their application.

My application consisted of five main screens: the login screen, inventory management screen, item editor screen, stock alerts screen, and SMS notification settings screen. When designing these screens, I focused on simplicity, consistency, visual hierarchy, and ease of navigation. I used consistent colors, clearly labeled buttons, and organized layouts to help users navigate the application without feeling overwhelmed.

I also implemented features such as inventory search, quantity adjustment buttons, out-of-stock indicators, and confirmation messages when users successfully completed certain actions. Another important design decision was allowing users to continue using the application without granting SMS permissions. I believe these designs were successful because they supported the user's main responsibilities without requiring unnecessary steps or making optional features mandatory.

How did you approach the process of coding your app? What techniques or strategies did you use? How could those techniques or strategies be applied in the future?

My approach to coding the application was to break the development process down into smaller, more manageable stages. I started by implementing the SQLite database and user authentication before moving on to inventory management, stock alerts, and SMS notifications. I also separated different responsibilities into individual Java classes, which helped keep my code organized and made it easier to maintain.

Throughout development, I used techniques such as encapsulation, input validation, reusable methods, and incremental testing. Rather than trying to implement every feature at once, I made sure each major component was functioning before moving on to the next. I plan to continue using these strategies in future projects because they make the development process more manageable and help reduce the difficulty of troubleshooting issues.

How did you test to ensure your code was functional? Why is this process important, and what did it reveal?

I tested my application throughout the development process using Android Studio and the Android emulator. Some of the features I tested included account registration, login authentication, inventory creation, editing, deletion, quantity adjustments, and database persistence. I also tested invalid inputs, incorrect passwords, duplicate usernames, and whether inventory records remained separated between different user accounts.

When testing SMS notifications, I used two Android emulators to verify message transmission and reception. I also tested how the application behaved when SMS permission was denied. This process was important because it helped me identify issues that were not immediately noticeable when reviewing the code. One of the biggest lessons I learned was that just because an application compiles without errors does not necessarily mean that every feature is working as intended.

Consider the full app design and development process from initial planning to finalization. Where did you have to innovate to overcome a challenge?

One of the biggest challenges I encountered was implementing and testing the SMS notification system. Although my application was generating outgoing messages, the second Android emulator was not initially receiving them. To troubleshoot this issue, I used Logcat, verified that both emulators were running, and experimented with different phone number formats.

I also designed the notification system to send alerts only when an existing inventory item's quantity transitioned from a positive number to zero. This helped prevent unnecessary or repeated notifications. Additionally, I made sure that users who denied SMS permission could continue using the application's inventory management features. Overcoming these challenges helped me better understand Android permissions, emulator communication, and the importance of adapting my approach when something does not work as expected.

In what specific component of your mobile app were you particularly successful in demonstrating your knowledge, skills, and experience?

I believe I was particularly successful in implementing the database and user authentication components of my application. I used SQLite to create persistent storage for user accounts and inventory records while ensuring that each account could only access its own inventory through the application. I also implemented password hashing with randomly generated salts rather than storing passwords as plain text.

These components allowed me to apply knowledge from previous computer science courses, including database management, object-oriented programming, and software security. Since I am interested in pursuing a career in software development and cybersecurity, I believe this part of my application demonstrates my ability to combine functionality with security considerations. Overall, this project helped me develop a better understanding of the entire mobile application development process and provided me with experience that I can apply to future academic and professional projects.

Technologies Used

Java

XML

Android Studio

Android SDK

SQLite

Gradle

Android Emulator

GitHub
