    <p>Software Requirements Specification
        for
        Edu Mentor (E-learning Platform)
        
        Prepared by:
        
        Md. Mushfiqur Rashid Marmo (2021496642)
        Sajan Kumer Sarker (2111131642)
        Md. Saife Bhuyain (2021437642)
        Jayonti sarker (1911069042)
        
        North South University
        Software Engineering (CSE - 327)
        
        
        
        31. August 2023
        </p>




# Chapter 1

## Introduction

Edu Mentor (online education system) will be a web-based application that will be designed to manage online courses and training programs. It will be a user-friendly application that will provide an easy way to create and manage online courses. The system will have two main types of users: the admin and the student. The student will be able to enrolling courses, view course content, chat with the admin, and access their course history. The admin will be able to manage the courses, students, instructors, and all the other aspects of the system. 

### 1.1 Purpose

The purpose of building our Edu Mentor (online education system) platform is to create a dynamic and comprehensive digital ecosystem that empowers learners, educators, and institutions to engage in effective, accessible, and personalized learning experiences. Our platform is designed to address the evolving needs of the education landscape, ensuring that knowledge and skill acquisition are no longer bound by geographical limitations or traditional classroom structures.

### 1.2 Intended Audience

•	Students: Traditional students of all ages, from K-12 to higher education, can benefit from online education. This includes individuals seeking supplemental resources, exam preparation, or full courses. Additionally, university students might use online platforms to supplement their studies or explore additional subjects.

•	Individuals with Disabilities: Online education can provide accessible learning opportunities for individuals with disabilities who might face challenges with traditional educational settings.

•	Hobbyists and Enthusiasts: Individuals looking to pursue hobbies or interests can find a wealth of online courses covering a range of creative, technical, and recreational subjects.

•	Entrepreneurs and Small Business Owners: Aspiring entrepreneurs and small business owners can benefit from courses on business management, marketing, finance, and other relevant topics to help them succeed in their ventures.

•	Educators and Trainers: Teachers, instructors, and trainers could use your platform to develop and deliver online courses, reaching a global audience and expanding their educational impact.

•	 Corporate Training: Businesses often need to provide training for their employees. Your platform could serve as a hub for corporate training programs, offering courses on topics such as leadership, communication, and technical skills.

•	Nonprofit Organizations: NGOs and nonprofits might use your platform to provide educational resources in areas like community development, health, and social issues.

•	Language Learners: Language enthusiasts seeking to learn new languages or improve their language skills can find courses tailored to their needs.

•	 Parents and Homeschoolers: Parents who homeschool their children or want to supplement their children's education with additional resources can be a valuable audience.

•	 Remote Learning Support: With the rise of remote learning, your platform could provide resources for teachers, students, and parents to enhance the online learning experience.

•	Skill-Seeking Individuals: Individuals looking to acquire specific skills, such as coding, graphic design, data analysis, and more, can benefit from focused courses.

•	Professionals and Lifelong Learners: Many working professionals are interested in furthering their education, gaining new skills, or changing careers. An online education platform provides them with the flexibility to learn while still managing their work and personal commitments.

### 1.3 Intended Use

•	Developers: 
Developers can use this SRS to easily understand what’s the project about, which part they should focus more, which part to improve, find if there is any scope to add new features or function for any upgrade.

•	Project Testers:
Testers can use this SRS to test the software as per requirements. This will make the testing more organized as from SRS testers can easily get the idea where to look and what error or bug, they should be looking for.

•	Marketing Department:
Marketing department can use this SRS to get an idea about what they are going to promote and what are the features of this project and how this feature will help the clients or users.

### 1.4 Product Scope

The product scope of "Edu Mentor" encompasses the development of an e-learning platform with comprehensive functionalities tailored to the needs of administrators, instructors, and students.
1.	Admin Functionality:
•	Account Management: Admins can create, modify, and delete accounts for instructors and students.
Course Management: Admins can add, update, and delete courses in the platform.
User Data Management: Admins have the ability to manage user data and information stored in the system.
2.	Instructor Functionality: 
•	Course Creation: Instructors can create new courses by adding course content, descriptions, and relevant information.
•	Course Management: Instructors can update and delete courses they have created.
•	Quizzes and Assessments: Instructors can create quizzes for students and provide feedback on assessments.
•	Student Progress: Instructors can view the progress of students enrolled in their courses.
3.	Student Functionality: 
•	Course Enrollment: Students can browse available courses, enroll in both free and paid courses, and access associated materials.
•	Learning Materials: Enrolled students can access video lectures, quizzes, and reading materials within their enrolled courses.
•	Progress Tracking: Students can monitor their progress in enrolled courses and view their performance in quizzes.
•	Payment Processing: Students can make payments for paid courses through the platform.

### 1.5 Risk Definition

Risks are potential events that might have a negative impact on the project and it’s important to acknowledge and how to tackle these issues in order to mitigate and ensure projects overall efficiency.
•	Technical Risks: Might occur while implementing complex features and it may delay in time and increase costs. To overcome this, we must regularly go through assessments, code and collaborations.
•	Scope Creep: Risk might occur if stakeholders seek extra features which might cause expansion ff potential schedule, effort and costs. To prevent approaches like a formal change request process for assessing and approving scope modifications which ensures controlled project scope and reduces disruptions.
•	User Maintainability: Users might face a problem coping with the new system which may end up affecting engagement and utilization rate. Poor user interface can lead to failure of intended outcome. Giving importance to User experience (UX), user guidelines and gathering feedback will improve the platform’s credibility.
•	Resource Constraints: There's a potential risk of not having enough skilled team members for the project, which could cause delays and lower quality. To handle this, we'll keep open communication, use resources wisely, and have backup plans for shortages.


# Chapter 2

## Overall Description

“Edu Mentor” is an e-learning platform and its goal is to create effective learning experiences for students. This platform showcases the functionalities of how the teacher can appoint tasks and assessments and students can take courses and participate in those activities and view their performances and exchange feedback. It allows Users to create and manage courses, access content, take assessments. The project aims to create an online learning platform that makes learning more fun and engaging for students, and easier for instructors to manage courses. This project identifies risks such as technical challenges, scope creep, user magnanimity, vendor dependencies and with regular evaluation and mitigation process we can manage these risks. The goal is to provide a secure and user-centric platform that benefits all users.

### 2.1 User Classes and Characteristics

1.	Admin:
•	Characteristics: Admins have full access to the platform and its functionalities.
•	Responsibilities: They can manage system-wide activities, create and manage accounts for Instructors and Students, update user details, and oversee the course catalog.
•	Permissions: Admins can create, update, and delete user accounts, add and manage courses, and maintain overall system integrity.
•	Interaction: Admins interact with all areas of the system, ensuring smooth operations and effective management.

2.	Instructor:
•	Characteristics: Instructors are responsible for course creation and assessment.
•	Responsibilities: They can create and manage their own courses, including adding, updating, and deleting courses. Instructors can also create quizzes, assess student progress, and provide feedback.
•	Permissions: Instructors have the ability to manage their courses, view other instructor's courses, and monitor student progress within their courses.
•	Interaction: Instructors interact with course creation tools, assessment features, and student progress tracking elements.

3.	Student: 
•	Characteristics: Students are learners who engage with courses and educational content on the platform.
•	Responsibilities: They can browse, enroll in, and access course materials.
•	Permissions: Students have access to course content, quizzes, and materials based on their enrolled courses.
•	Interaction: Students interact with course content, quizzes, progress tracking.

Shared Characteristics: 
•	Authentication: All user classes require authentication to access the platform.
•	Registration: Both Instructors and Students need to register with the platform using personal information.
•	User Data: All user classes have profiles with relevant information.
•	Interaction: All user classes interact with the platform's interface to perform their respective tasks.

By catering to these three user classes with distinct characteristics and functionalities, the "Edu Mentor" platform aims to create a cohesive and efficient e-learning ecosystem that meets the needs of educators and learners alike.

### 2.2 User Needs

Edu Mentor (E-learning Platform) will be used for online education service. Where basically, three types of users will control the whole website and they can perform their task. 
o	Admin: Admin has the full access to the system; they can manage any activity regarding the system. They can create any accounts for Instructor & students, update their details, add any courses, update or delete those courses & delete any user’s information from the database. 
o	Instructor: Instructor can register to the system by inserting their name, id, password. They will able to add courses, update their courses & delete courses. Also, they can view other instructor’s courses, create quizzes for students & give feedback for those assessments also they will able to view students progress on that course. 
o	Students: Students can register to the system by inserting name, id, password. They will able to browse courses, purchased free and paid courses then enroll those courses. They have the access to the video lecture, quizzes and reading materials for those courses which they will enroll. They can track their progress. Also, the students will able to pay for the paid courses. 

### 2.3 Operating Environment

o	Edu Mentor website can be access from any kinds of device which supports browsing applications. 
o	We will use HTML, CSS, JavaScript, Bootstrap, PHP for building the front-end and back-end part.
o	MySQL will be used for database purpose. 

### 2.4 Constraints

o	The Website must work for every operating environment (mobile & desktop). 
o	We have 2 months for complete the entire project. 

### 2.5 Assumptions

o	Users can understand the English Language. 
o	Users have a stable internet connection.
o	Users have a device to access the website. 
o	Users are familiar with web browsing.
 
# Chapter 3

## Requirements

### 3.1 Functional Requirement

Function-1: User Registration
As a user
I want to Register & login to Edu Mentor 
So that I can view those courses and enroll in those courses.
Acceptance Criteria: 
1.	Users should be able to create and login account by inserting his/her name, email, phone number, password, gender, account type.
2.	Users can view all those available courses.
3.	Users/students can enroll in those courses.
4.	users/students can search for courses. 

Function-2: Course Enrolment
As a user 
I want to enroll in courses
So that I can acquire new skills and knowledge. 
Acceptance Criteria: 
1.	Users/students should be able to browse a list of available courses.
2.	Users/students should be able to enroll in a course of their choice.
3.	Enrolled users should have access to course materials, including videos, documents, and assignments.

Function-3: Course Integration
As a user (Admin, Instructor)
I want to add courses 
So that users can enroll or go through those courses 
Acceptance Criteria: 
1.	Admin and Instructor can integrate courses to the database or in website.
2.	Users can add course material.
3.	User can manage courses.
4.	Instructors can create task or assessment on those courses. 

Function-4: Discussion Forum
As a user  
I want to communicate with instructors and fellow students.
So that I can discuss problems, share insights and co-operate with others. 
Acceptance Criteria: 
1.	Users should be able to participate in course-specific forums.
2.	Instructor should be able to moderate discussions and provide guidance. 
3.	User should able to attach files, images on the forum they’re communicating in.

Function-5: Add to cart.
As a user,
I want to add a course in my cart,
So that I can buy the course.
Acceptance Criteria: 
1.	I can see Add to cart button.
2.	I can click on Add to cart button.
3.	After I click on the button product is being added to my cart.

Function-6: Purchasing Course
As a user  
I want to be able to make my purchase via different methods (Bkash, credit card, bank transfer, etc.),
So that I can choose which one fits me the best.
Acceptance Criteria: 
1.	Create a new route and template for payments.
2.	Create a form that allows the user to enter billing info.
3.	On submitting, the order id status changes to purchased.

Function-7: Quiz & Assessment
As a user/student
I want to assess my understanding of course materials through quizzes and assignments
So that, I can gauge my progress and reinforce my learning. 
Acceptance Criteria: 
1.	Within each course, I should find quizzes and assignments relevant to the covered content.
2.	Quizzes should consist of a variety of question types, including multiple-choice, true/false, and short answer.
3.	Assignments should require me to complete tasks such as submitting essays, projects, or practical exercises.
4.	I should be able to access quizzes and assignments through the course curriculum.
5.	For quizzes, I should receive instant feedback on my answers, including correct answers and explanations for incorrect ones.
6.	Quizzes should be automatically graded, and my scores should contribute to my overall course progress.
7.	I should be notified of upcoming assignment deadlines on my student dashboard.
8.	After submitting assignments, I should receive confirmation that they have been successfully submitted.

Function-8: Instructor Dashboard
As a user/Instructor  
I want a comprehensive teacher dashboard that enables me to manage courses, interact with students, and monitor progress
So that, I can create engaging and effective learning experiences.
Acceptance Criteria: 
1.	Create a new route and template for payments.
2.	Create a form that allows the user to enter billing info.
3.	On submitting, the order id status changes to purchased.

Function-9: Student Dashboard
As a student
I want to login to the system and get access to student dashboard.
So that I can access my enrolled courses & learned from that.
Acceptance Criteria:
1.	After login the system will take him to home page and they can access their dashboard from their.
2.	Students dashboard have all the course list a student will enrolled.
3.	They can view their learning level or how much they compleate a enrolled course.

Function-10: Admin Dashboard 
As an admin 
I want to login to the system and get access to the admin dashboard. 
So that I can manage user information, I can view recent activity and see how many students or instructors have created accounts in the system. 
Acceptance Criteria:
1.	After successful login, the system shall redirect the admin to the admin dashboard.
2.	The admin dashboard shall provide options to manage user information, view recent activity, and access user statistics.
3.	The admin dashboard shall display relevant and up-to-date information.





### 3.2 Non-Functional Requirements

System Requirements:
•	 If users provide invalid email, the system should display an invalid email message. 
•	If users provide valid email, name, password, the system should display a confirmation message that the account has been successfully created.
•	When I click the “Enroll” button for a course, 
i.	The course should be added into my dashboard.
ii.	I should gain access to the course content, including videos and documents. 
•	User should be provided with user friendly interface.
•	The discussion forum should be integrated within the course pages.

Performance Requirements: 
•	Course progress & course data should be synchronized across devices. 
•	Uploaded material should run smoothly specially videos. 
•	User should access courses from various devices.
•	Discussion post should appear within the forum without delay.  
•	The search functionality must return relevant results within 2 seconds, even when the content library grows.

Security Requirements:
•	The system should store account information in a database encrypted way.
•	User data and discussion should be stored securely and follow data protection regulations.
•	Two-factor authentication (2FA) should be implemented for user accounts to enhance login security.
•	User sessions should automatically expire after 30 minutes of inactivity to prevent unauthorized access to the account.

Error Handling: 
•	The platform should provide clear and user-friendly error messages for various scenarios, such as failed logins, broken links, or server errors.
•	Unexpected errors or system failures should be logged and reported to the administrators for prompt resolution, minimizing downtime.

Safety Requirements: 
•	User-generated content should be screened to prevent the sharing of harmful, inappropriate, or offensive material.
•	Any interactive elements, such as quizzes or simulations, should be designed in a way that prevents user harm or misinformation.

# Appendix A
## Glossary
SRS: A software requirements specification(SRS) is a description of a software system to be developed. The software requirements specificaitons lays out functional and non-functional requirements and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.