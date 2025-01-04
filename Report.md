# NSU Sheba - Junior Design Project

## Department of Electrical and Computer Engineering  
**North South University**  

**Semester:** Summer, 2024  

---

### Team Members  
- **Md. Hasan Emam** - ID: 2212478042  
- **Mubasshir Sadat** - ID: 2212468642  
- **Mohammed Sadman Ali Samir** - ID: 2211034042  

### Faculty Advisor  
**Tanzilah Noor Shabnam**  
Senior Lecturer, ECE  

---

## Acknowledgements  
The authors would like to express their heartfelt gratitude towards their project and research supervisor, **Tanzilah Noor Shabnam**, Department of Electrical and Computer Engineering, North South University, Bangladesh, for their invaluable support and precise guidance during the current project.  

Furthermore, the authors would like to thank the **Department of Electrical and Computer Engineering, North South University, Bangladesh**, for facilitating the project work.  

The authors would also like to extend their sincere appreciation to their loved ones for their countless sacrifices and continual support.  

---

## Abstract  

**NSU Sheba**  

The NSU Sheba platform is a comprehensive digital solution aimed at improving and simplifying the experiences of North South University students by catering to their academic, social, and logistical requirements.  

Available only to individuals with legitimate university email accounts, the platform provides a secure and integrated environment for collaboration and sharing resources.  

### Key Features  
- A tutoring platform that links tutors and students by academic interests.  
- A club management tool for members and leaders to coordinate events and gather participants.  
- A ride-sharing option to encourage cost-effective and sustainable travel.  
- A platform for purchasing and trading books, food, and other necessities.  
- A voting system that enables students to start initiatives and engage in democratic decision-making.  
- A blood donation system allowing users to sign up as donors or search for compatible blood types.  

The holistic strategy of NSU Sheba guarantees ease, participation, and connection, fostering a vibrant and resourceful student community.  

---

## Table of Contents  
1. [Acknowledgements](#acknowledgements)  
2. [Abstract](#abstract)  
3. [Introduction](#chapter-1-introduction)  
   - [Background and Motivation](#11-background-and-motivation)  
   - [Purpose and Goal](#12-purpose-and-goal)  
   - [Scope of the Project](#13-scope-of-the-project)  
   - [Organization of the Report](#14-organization-of-the-report)  
4. [Research Literature Review](#chapter-2-research-literature-review)  
5. [Methodology](#chapter-3-methodology)  
   - [System Design](#31-system-design)  
   - [Software Components](#32-software-components)  
6. [Investigation and Results](#chapter-4-investigation-and-results)  
   - [Methodology Used](#41-methodology-used)  
   - [Experiment and Results](#42-experiment-and-results)  
7. [Impacts of the Project](#chapter-5-impacts-of-the-project)  
8. [Project Management](#chapter-6-project-management)  
9. [Conclusion](#chapter-7-conclusion)  
10. [References](#references)  

---

## Chapter 1: Introduction  

### 1.1 Background and Motivation  
The NSU Sheba platform is a cutting-edge web application designed to cater to the varied requirements of students at North South University (NSU). It offers an integrated digital environment where students can interact, work together, and participate in multiple roles, ranging from academic to social and organizational tasks.  

By integrating various features—like tutoring services, club management, marketplace tools, and community support systems like voting, ride-sharing, and blood donation—NSU Sheba acts as a comprehensive solution for cultivating a resourceful and closely connected student community.  

---

### 1.2 Purpose and Goal of the Project  
University life poses various challenges, such as seeking academic assistance, coordinating and engaging in extracurricular activities, and handling personal logistics like transportation and resources.  

The absence of a unified system for tutoring, club organization, or student-led services inspired us to create NSU Sheba—a platform that connects these areas while enhancing inclusivity and ease of use.  

Our motivation arises from recognizing the unexploited potential in the student community to aid each other through collective knowledge, resources, and teamwork.  

---

### 1.3 Scope of the Project  

#### Academic Support  
- A tutoring system that allows students to register as tutors or search for tutors based on academic interests and expertise.  
- Personalized tutor-student matching for efficient learning.  

#### Club Management  
- Tools for students to manage their roles as club members, presidents, or participants.  
- Features for creating, joining, and managing events.  

#### Ride-Sharing  
- A dedicated platform for students to share rides, reducing transportation costs and promoting eco-friendly commuting.  

#### Student Marketplace  
- A secure marketplace for buying and selling goods, such as books and food, fostering a self-sustaining community economy.  

#### Voting System  
- A platform for students to initiate agendas and participate in voting, encouraging democratic decision-making.  

#### Blood Donation Network  
- A life-saving feature that connects blood donors and recipients within the university community, promoting mutual support during emergencies.  

---

### 1.4 Organization of the Report  

This report is organized to deliver an in-depth insight into the NSU SHEBA platform, covering its conception, execution, and effects. The chapters are structured in this manner:

Chapter 1: Introduction

This chapter provides an outline of the project, its context, and the reasons that prompted its creation. It covers the aims, objectives, and extent of the project, as well as an outline of the report.

Chapter 2: Research Literature Review

This chapter reviews current studies and solutions, emphasizing their shortcomings and the voids that the NSU SHEBA platform seeks to fill

Section 3: Methodology

This chapter describes the system's design and development process. It starts by recognizing the limitations of current systems and demonstrating how NSU SHEBA provides a superior option. Comprehensive explanations of executed features, system specifications, and illustrations (including ER diagrams, UML diagrams, and flowcharts) are included to depict the system's structure and capabilities. The chapter additionally enumerates the technologies employed in the project.

Chapter 4: Investigation/Experiment, Result, Analysis and Discussion

This chapter outlines the procedures undertaken during the project execution. It encompasses the techniques utilized, including database administration, user interface creation, and the incorporation of unique functionalities like interest-based matching and event coordination. Results are examined and deliberated upon to assess the effectiveness of the platform.

Chapter 5: Impacts of the Project

This chapter examines the social, cultural, legal, and environmental effects of the NSU SHEBA platform. It explores how the initiative promotes sustainability and tackles larger concerns within the student population.

Chapter 6: Project Management

This chapter discusses the planning, schedule, and budget of the project. It provides a detailed overview of the resources and expenses related to the platform's creation and launch. 

Chapter 7: Conclusion

The concluding chapter summarizes the project, emphasizing its successes and shortcomings. It considers difficulties encountered during development and offers suggestions for enhancements in the future.

References

This part details all the references and resources cited in the project report. 

---

## Chapter 2: Research Literature Review  

### 2.1 Existing Research and Limitations  

Numerous existing systems cater to specific needs of students but fail to provide a comprehensive, unified platform like NSU Sheba. Below are the primary gaps observed in existing solutions:  

1. **Fragmentation of Services:**  
   Current platforms often focus on isolated features, such as food delivery, tutoring, or club management, rather than integrating multiple student needs into a single platform.  

2. **Inefficiencies in Existing Systems:**  
   - Many universities provide fragmented apps for specific services, such as food delivery or ride-sharing, but these lack integration with other student requirements.  
   - Online learning systems have limitations in personalization, leaving students unable to find suitable academic resources or tutors.  

3. **Online Learning Challenges:**  
   Research shows that online learning often suffers from:  
   - Ineffective teacher training.  
   - Limited access to equitable technology.  
   - Insufficient support for students to work independently (Marcus, 2022).  

4. **Unmet Potential in Collaboration:**  
   There is a lack of platforms that actively foster collaboration and resource-sharing among students, leading to missed opportunities for community-building
---

## Chapter 3: Methodology  

### 3.1 System Design  

#### 3.1.a Drawbacks of the Present System  
The current systems at North South University are fragmented and lack integration, causing inefficiencies for students in the following areas:  

1. **Fragmented Platforms:**  
   Students must rely on multiple platforms for academic support, extracurricular activities, and social services. This creates a disjointed experience and makes navigation cumbersome.  

2. **Lack of Personalization:**  
   Existing systems fail to provide tailored experiences, making it difficult for students to find suitable tutors, relevant clubs, or events of interest.  

3. **Limited Club and Event Management:**  
   Club leaders face challenges in organizing activities, managing members, and maintaining engagement due to the lack of a comprehensive management tool.  

4. **Absence of a Voting System:**  
   There is no digital platform for students to participate in democratic decision-making processes, reducing involvement in university-wide activities.  

5. **Inefficient Ride-Sharing System:**  
   Without a centralized ride-sharing platform, students struggle to find affordable transportation options, leading to inefficiencies.  

6. **No Blood Donation Network:**  
   Emergency blood donation needs remain unmet due to the absence of a system connecting donors and recipients within the university community.  

---

#### 3.1.b Novelty of the Project  
The NSU Sheba platform introduces unique features to address these limitations:  

1. **Unified Platform:**  
   Combines all major student services, providing seamless access to academic, social, and logistical tools.  

2. **Real-Time Notifications and Communication:**  
   Keeps students updated on events, deadlines, and opportunities, with integrated video conferencing tools like Jitsi Meet for communication.  

3. **Role-Based Access:**  
   Tailors the platform’s features for specific user roles (e.g., student, tutor, club president) to enhance usability and efficiency.  

---

#### 3.1.c Implemented Features in Detail  

##### Signup Process  
1. **User Input:** Users provide their NSU email, password, and personal details. Only valid university emails (`@northsouth.edu`) are accepted.  
2. **OTP Verification:** An OTP is generated and sent to the user's email via PHPMailer, ensuring authenticity.  
3. **Password Encryption:** Passwords are securely hashed (e.g., using bcrypt or Argon2) before storage.  

##### Login Process  
1. **Authentication:** Users log in using their university email and password, which are validated against the database.  
2. **Session Management:** Secure sessions store user details, ensuring role-based access.  

##### Blood Donation System  
1. **Donation Registration:** Donors provide their blood group and contact details, which are validated for eligibility.  
2. **Matching System:** Matches blood requests with suitable donors based on blood type compatibility.  

##### Voting System  
1. **Agenda Creation:** Students propose topics for voting, which include descriptions and deadlines.  
2. **Voting and Results:** Students vote anonymously, and the system displays real-time results.  

##### Tutor System  
1. **Registration:** Tutors list their academic interests and expertise.  
2. **Student-Tutor Matching:** Students find tutors based on shared academic interests.  
3. **Online Meetings:** Integrated video conferencing tools enable virtual tutoring sessions.  

##### Event Management  
1. **Club Creation:** Students can create clubs and submit them for admin approval.  
2. **Event Planning:** Club leaders organize events and manage participants.  

##### Marketplace  
1. **Product Listings:** Students list items (e.g., books, food) for sale, with descriptions and photos.  
2. **Search and Filter:** Buyers can filter products by category, price, or condition.  

##### Ride-Sharing  
1. **Ride Offers:** Users provide details of their ride routes and availability.  
2. **Matching System:** Matches riders based on proximity and timing.  

---

### 3.2 Software Components  

#### Frontend Technologies:  
1. **HTML:** Structures web content for user interaction.  
2. **CSS:** Provides visual design, including layouts, fonts, and responsive styling.  
3. **JavaScript:** Adds interactivity, enabling features like form validation and real-time updates.  

#### Backend Technologies:  
1. **PHP:** Handles server-side processing, user authentication, and database communication.  
2. **MySQL:** Manages relational data, such as user accounts, tutoring requests, and event details.  
3. **Apache:** Serves web pages and processes HTTP requests.  

#### Special Features:  
1. Secure user authentication with OTP verification using PHPMailer.  
2. Password hashing for enhanced security.  
3. Real-time notifications and matching algorithms for tutors, events, and ride-sharing.  

---

The missing section has been included, completing **3.1.c Implemented Features in Detail** and keeping the entire document ready for your GitHub Wiki. Let me know if there’s anything else you’d like to tweak!
 

---

# Chapter 4 Investigation/Experiment, Result, Analysis and Discussion

## 4.1 Methodology Used for Design and Implementation

The development of the NSU SHEBA platform involved several key methodologies and technologies to ensure a smooth, integrated, and user-friendly experience for students at North South University. The approach combined the best practices for web application design, database management, and user interface development.

### 4.1.1 Database Management System (DBMS)
**Technologies Used:** MySQL  
**Reason for Selection:** MySQL was selected for the database management system because of its reliability, scalability, and open-source nature. It supports efficient relational data management, which is crucial for storing and managing large datasets such as student information, tutor-student matches, club activities, and marketplace listings. MySQL's robust query processing capabilities allow the platform to handle complex relationships between entities (e.g., students, tutors, clubs, events).

**Processes Involved:**
- **Schema Design:** The database schema was carefully designed to include multiple tables for different aspects of the platform. This includes tables for users, tutors, clubs, events, and requests. Each table was linked using foreign keys to maintain data integrity and ensure efficient data retrieval.
- **Data Handling:** Data such as student profiles, club memberships, and tutoring requests were normalized and stored efficiently, ensuring minimal redundancy and optimal performance during database queries.

### 4.1.2 User Interface Development
**Technologies Used:** HTML, CSS, JavaScript (Front-end); PHP (Back-end)  
**Reason for Selection:** HTML and CSS were chosen for creating the basic structure and layout of the platform, while JavaScript was employed for enhancing user interaction and providing dynamic content. PHP was used for back-end development to process user requests, communicate with the MySQL database, and handle session management and user authentication.

**Processes Involved:**
- **Front-End Design:** The front-end design is aimed at providing a clean and intuitive user interface (UI) for the students. This included developing pages for tutoring requests, club management, and event registrations. CSS was used to ensure responsive design so that the platform is accessible on mobile devices as well as desktops.
- **Back-End Logic:** PHP was utilized to implement core functionalities such as form processing, handling user authentication, generating personalized dashboards for users based on roles (students, tutors, club members), and facilitating seamless communication with the database.

### 4.1.3 Data Handling and Management
**Data Processing:**
All student-related data (e.g., personal information, and academic interests) was stored in a secure and efficient manner. User input was validated both client-side (via JavaScript) and server-side (via PHP) to prevent invalid or malicious data entry as much as possible.

**Security Measures:** The platform employed secure password hashing techniques (using PHP's password_hash() function) to store user credentials. Session management was handled securely to ensure users remained logged in only when authorized.

### 4.1.4 Real-Time Notifications
**Technologies Used:** PHPMailer  
**Reason for Selection:** PHPMaIler was chosen to implement email notifications, ensuring that users receive updates on important platform activities.

### 4.1.5 Special/Novel Features
- **Tutor-Student Matching Algorithm:** The platform allows Online Meetings.
- **Club and Event Management:** The Events are filtered based on Date.
- **Ride-Sharing System:** NSU SHEBA incorporates a ride-sharing feature that enables students to find and offer rides to and from campus, promoting cost-effective and eco-friendly transportation.
- **Blood Donation Network:** One of the most unique features of the platform is the blood donation network. Students can register to donate blood, and others in need can find nearby donors quickly. This system supports the university’s social responsibility initiatives and ensures a fast, community-driven approach to emergency medical needs.

## 4.2 Experiment and Results

To evaluate the platform's functionality, the following experiments and testing procedures were carried out:

### Functional Testing:
All key features were tested, including tutor matching, club registration, and event management. Test cases were designed to ensure that the system behaves as expected when interacting with the database and fulfilling user requests.

### Usability Testing:
A group of students tested the platform and provided feedback on its usability. Based on the results, adjustments were made to the user interface, ensuring that the platform is intuitive and user-friendly.

## 4.3 Analysis and Discussion

The results of the experiments showed that NSU SHEBA successfully met the objectives of streamlining the academic, social, and logistical needs of NSU students.

### Effectiveness of the Platform:
The platform provides a unified solution for managing tutoring, club activities, ride-sharing, and more, allowing students to access multiple services from one location.

### Limitations:
Although the platform performed well under normal usage, some improvements could be made in terms of scalability to handle larger datasets as the user base grows. Additionally, the checking mechanism to prevent misuse has to be further developed.

### User Feedback:
Feedback from test users indicated that the platform's interface was easy to navigate.

### Comparison with Existing Systems:
NSU SHEBA outperforms existing disjointed systems by integrating multiple services into one platform, thus eliminating the need for students to use separate systems for different needs. Unlike other fragmented solutions, the platform allows students to engage in academic, social, and logistical activities in a seamless manner.

In conclusion, the NSU SHEBA platform proves to be an effective and innovative solution for addressing the diverse needs of NSU students. Through a careful combination of technologies, including MySQL for database management and PHP for back-end functionality, the platform delivers a robust and dynamic environment for students to interact, learn, and engage in various activities. Although the platform has been well-received, there is room for further improvements in scalability and mobile implementation. Future work will focus on expanding features, enhancing performance, and addressing user feedback to ensure continuous improvement.

# Chapter 5 Impacts of the Project

## 5.1 Impact of this project on societal, health, safety, legal, and cultural issues

### 5.1.1 Project impact on social issues:
This project is made to solve all NSU students' problems in one platform. As this project is the solution to the canteen issue, many students can buy and sell their food. Many students can start their businesses by selling their food, and books and also providing academic support to other students. Other students can easily get academic help from other students. Also, there is a feature named Blood Bank where students can donate or can get blood donations from other students. By this, we can say this project balances the social life of NSU students and solves some NSU students' problems.

### 5.1.2 Project impact on cultural issues:
This project is a solution to many things. Many students can get to know each other very well. Students' communication will be more strong. As a result, cultural balance will be seen.

### 5.1.3 Project impact on safety issues:
This project has a feature of ride-sharing. Which will allow students to share rides with each other. Otherwise, students had to ride in different vehicles which didn't ensure any safety to them. But here in ride-sharing, students can share rides with their friends or known people. If any incident happens, they can report it to the proctor easily because all students are from NSU.

# Chapter 6 Project Management

## 6.1 Project Planning

### Figure 3: Gantt Chart of Project Work Progress
**Description:** This chart illustrates the overall timeline of the NSU SHEBA project, showcasing the various phases, including planning, design, development, testing, and deployment. The timeline is divided into key tasks, each with assigned start and end dates, duration, and responsible team members to ensure the project progresses as planned. This chart is essential for tracking project milestones and ensuring that all phases are completed on time.

### Work distribution of members:

#### Table II. Work Distribution

| **Mohammed Sadman Ali Samir** | **Week** | **Contribution** |
|-------------------------------|----------|------------------|
| 1                             |          | Designed pages for both the food market and bookshop |
| 2                             |          | Designed some Popup pages for every food card and for every book card |
| 3                             |          | Created the database and table, and connected them with the interfaces |
| 4                             |          | Created new tables and connected them with every popup with SQL query |
| 5                             |          | Made a new feature, which is rideshare and connected the cards with the database |
| 6                             |          | Made a popup for rideshare which is connected to a database table |
| 7                             |          | Made a new feature in the food marketplace which is ordered foods and deleted foods and also connected the full project with my fellow mates |

| **Md Hasan Emam** | **Week** | **Contribution** |
|-------------------|----------|------------------|
| 1                 |          | Designed Home Page, Signup Page, OTP Verification Page, and Login (HTML). |
| 2                 |          | Signup function with OTP Verification using PHPMailer, Login. |
| 3                 |          | Interactive Dashboard and Logout. |
| 4                 |          | Forgot Password with OTP Verification using PHPMailer, Voting System (Popularity Method) |
| 5                 |          | Blood Donor Registration Form, Blood Request Form, Database Setup |
| 6                 |          | Blood Donor Registration Connected to backend and database, Blood Request Connected to backend database, Matching Blood Requests for Donors, 90 days Restrictions and Notifications sent to the requester with accepter contact details through PHPMailer |
| 7                 |          | Full Project Integration |

| **Mubasshir Sadat** | **Week** | **Contribution** |
|---------------------|----------|------------------|
| 1                   |          | Basic UI Implementation for Tutor and Event Platform |
| 2                   |          | Tutor Platform Database Implementations and Tutor Registration pages |
| 3                   |          | Student Request Feature and Email Integration for Notification |
| 4                   |          | Event Management Platform Database Implementation and Club Application Verification System |
| 5                   |          | Club member Application and Approval, Event Creation, Event Application, Event Removal and other Functionalities |
| 6                   |          | Email and Online Meeting Integration to Event Management and Online Meeting Integration for Tutor System |
| 7                   |          | Full Project Integration |

**Description:** This table outlines the allocation of tasks and responsibilities among team members for the NSU SHEBA project. It highlights the specific contributions of each member across different phases, including planning, design, development, testing, and documentation. The table ensures transparency and clarity in team collaboration and helps track individual contributions to the project.

# Chapter 7 Conclusion

## 7.1 Summary

So NSU_sheba is made to solve the general problems of NSU students. As you all saw it could be a one-stop solution for all NSU students. And also if it is enhanced it would be a great platform for us. It could be used as a way to raise our voices, a way to enter the business, and a better solution to our usual problems. We have shown how it implemented how its features work. We have a lot more work to do on that.

## 7.2 Limitations

We faced a problem taking pictures from users because of the storage system. If we had a storage system we could store the pictures from users into the database. We didn’t set any timer in OTP. OTP will be sent to the user but there is no time limit. As you can see in some phases of the project there is no mechanism to detect invalid entries. So users can input some invalid entries in some places which won't be checked by the project.

## 7.3 Future Implementations

We are planning to add a payment method in every phase in this NSU_Sheba. Instead of a payment method, we used a token system here. But we would try to add a payment method here. Also, we would try to add some messaging system between course teacher and student. And also, we would try to add a slot booking system and sports equipment booking system.

---

## References  
1. Researchgate: "Impact of Food Delivery Apps on Customer Perceived Value Among University Students."  
2. Educations.com: "Online Learning in 2025."  
3. New York Times: "Online Learning in Higher Education."  





<html>
<body>
<br /><br /><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><br /></span><br /><p dir="ltr" style="line-height:1.38;text-align: justify;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:296px;height:167px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXffKO4I9-G61DlR_tEDblwq-2427TYGodlA_tsKYH5LFqgRw0rYtfALr9Ijl_-ezjBYVhQ1DxsPo0XQUoth8edW8unIhA1g7tkE5sQLpngEOzDa3BSB911AnKaiVnCUawOTjPpgfg?key=HMkMTbIhlLRus9yhwfYcTwvS" width="623.9999999999999" height="351.10794195011266" style="margin-left:-179.99999999999994px;margin-top:-103.87373102331328px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:266px;height:165px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdb6rZ16c5V5iKFOgPDycS-zZ2sUsdMTPYc2Dzg3Ww1fMwIkCV2ecFgX3L2HRV7MOzKDuNPo6ZzADUrPA9h7igpn87eUqsrXCX8ZLZ6Q5wtJWQ4FaMNaiYidQZ-aM-eFum04vjOYQ?key=HMkMTbIhlLRus9yhwfYcTwvS" width="566.4982935153585" height="352.3791038755746" style="margin-left:-163.41296928327645px;margin-top:-104.81058715868203px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><br /></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:292px;height:166px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXffotRO8orkJgGp_Sw5EGqGY8FUQY0D-Be8WAiHqLcaVajw8T1BQhwzWLWSe917ijg9sQIRf0BScN0XhwCjIhuiHh27nrwJKbdt8Z-kO_PH43s0kwCEiRo4funfZRl4xO02z-oOnQ?key=HMkMTbIhlLRus9yhwfYcTwvS" width="624" height="350.1554280080285" style="margin-left:-181px;margin-top:-104.74735025881193px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:293px;height:168px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXfZJkJu_zkgev0_L_PErLvTZYoUwqA7MYJ_M3sRybNg_hpdluHZEG7M5WNks6BjWge9vwYoUOEmCaboPedbbFgXfOaFQU80wO-2TJwZdwH9lfoV2zwtnChtoLJTZDBY1MM_Pg4BVw?key=HMkMTbIhlLRus9yhwfYcTwvS" width="624" height="350.02743029389603" style="margin-left:-180px;margin-top:-102.71460205205496px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:294px;height:168px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXfCdhrAO4bRW2LAu1Mf0pZZxZXDc-0jlKyDT5ef2djquYtu5GFk6oUUFQdfPNDmlyWvBXNth7vWoeADzq7kMtMAKirGnTs9L3kZ--mqGvL-kl2A74JWtEx4TGmu7uktd0Ma64A8AA?key=HMkMTbIhlLRus9yhwfYcTwvS" width="624" height="350.7317072708291" style="margin-left:-180px;margin-top:-103.3213548044925px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:293px;height:165px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXeyeisAMeRpsbQKVa64Y9mr-1oXFklUwR6stCUhyCg_17OjSAeu9TGG50tki9Fl9VW73wxNmbcTDHpTqOiejKF-DTTwArize4Oa9J_KsMvhT5lTbWhKV8LGu_aGi-j9QnQtukM-Ag?key=HMkMTbIhlLRus9yhwfYcTwvS" width="624" height="344.15812785086274" style="margin-left:-179px;margin-top:-101.22297877966551px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><br /></span></p><p dir="ltr" style="line-height:1.38;text-align: justify;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:294px;height:167px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXe5gf4ru4c8OtbYTGwT8YeglFGbErsDvCpWNEt87WLPnmPNyCJPNgY3rm5FQ7c-M9QGDaM2AEZbOaAX_FvX8mbbPBvze07tPT49fO7UqIBLK8-RdxQT1lPYx6A1WQlp1dnjg8Kw?key=HMkMTbIhlLRus9yhwfYcTwvS" width="624" height="350.99999999999994" style="margin-left:-180px;margin-top:-104px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:297px;height:169px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXe7TFW3dfUsA6Mj7NznOnjA0Oa7r5QOvdwQjNtfpK1VwRM3n_YsPsWKf0eM-GZQWnvnympIr25MS23mquMStFrq76zmF3Yke0wsh1nlGFvZ56xpF4euf2ogqC15bPXwjeuKuTtlvg?key=HMkMTbIhlLRus9yhwfYcTwvS" width="624.0000000000001" height="351.00000000000006" style="margin-left:-178.00000000000006px;margin-top:-102px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:293px;height:166px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXcXbMx4pdtUQoqAlt0EAlQ2B5A1399CibdECRxiiMAMbfJrhK1YsSV09yQE-xw7sXRk64UfcR_IMK0qAwUWiNhOb1Qkhk_6PKYVy3vXKid7C03ikvtvB94tAwuMtO65_ve1sxaMCg?key=HMkMTbIhlLRus9yhwfYcTwvS" width="624" height="350.686649233273" style="margin-left:-180px;margin-top:-103.68664923327287px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:294px;height:167px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXe6i7cA2cuKkwEXB1Dwx8R8g8S7GSe8KwXA8tdJXy15ZypT_SFsS9amiq-ENdisFa3K1rRVCldZZYSLvtVvjjIc7PyAlfcTjPsH_GM8nu85Jt0iduglF7hA7oYd8JiPy1UvJqDs?key=HMkMTbIhlLRus9yhwfYcTwvS" width="624" height="351.1481624130555" style="margin-left:-179px;margin-top:-105.82394791738221px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:295px;height:169px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdp5NRvjAuF8QTF6qHTyjFXhU9PhbwTdWF7mC0xNQVjES52pfmr4cSQYvXqtoQ3Lbs8D9lQMvfy0aQuuL-u5ZNhCclaQF1iht5IJPNvKCmJmPHi9WUc7EQmuBruAnGCCFdBNd-I?key=HMkMTbIhlLRus9yhwfYcTwvS" width="622.1222222222223" height="350.83454506987954" style="margin-left:-177px;margin-top:-102.51024951933871px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:293px;height:168px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXfHPdtudAyH1zEDFPiTtJ2FvPrAFFjMA2bSj49VntjKRAMhTHrmicb9wUanq9JS0wUlgqkC2M2D90p-Zwsd1C4AVktIR3ST5mWRZ8YioV06lU9u7-bmsSsuTLbvUeW25OMhT0p10g?key=HMkMTbIhlLRus9yhwfYcTwvS" width="621.8775510204082" height="351.2968611981353" style="margin-left:-180.3843537414966px;margin-top:-103.64617930047807px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:293px;height:169px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXc1bzoExS3zxTyaEmHG0NYp9cTtdMOjvWe2WH_XsAntxlMOba-0g_l2N_XL854DWm2qKuFmnSJ9_aP0Q_IWrFCiBgu5REjqRQG_34tN4Z2cl83vBqwV9QfiJZAiIvZ896XWruTY?key=HMkMTbIhlLRus9yhwfYcTwvS" width="624" height="351.2913853352303" style="margin-left:-180px;margin-top:-103.64456370884842px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><br /></span></p><p dir="ltr" style="line-height:1.38;text-align: justify;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:295px;height:168px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXeNCajsCMs_E3zJ9pw13RWB25_keGuiJr-Np8x-AjvpgsUeeNkUA6FdNbPf9d-an78Ru407Pj37EyT9nStg7CbyJxIhBJ5yt3QS_hjmwzq9bcKQOmnmwWcM8-zbRwKQJx9ckKhOFg?key=HMkMTbIhlLRus9yhwfYcTwvS" width="624" height="350.2954669389365" style="margin-left:-179px;margin-top:-102.7932566800868px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:296px;height:168px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXc-aq0q6zeIxkT9OKFa-SEiZ9IH6UJzL2MscxNv6JwuIEcjtsZJYJ2tXX6Eu9G6IotoiboFLqs7cgseYA84YPxsAbkzg0vawkgVKGvsiex4zU-J9x_E_c6SkK2FZpl5WbHcTJXVIw?key=HMkMTbIhlLRus9yhwfYcTwvS" width="623.9999999999999" height="350.2954669389365" style="margin-left:-180px;margin-top:-102.7932566800868px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:293px;height:169px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXeqLg7gc_8FiX8SiMB2BGBw2ghKR3K4R7dS5jdql0iXGtOWBM8h5QaYGNloOaJu46id-7oRelAowo8KfUluTRutK_Y7o-BiivnebuLrmmHWOZBe2NXKcH8vbDkuBDuzWugBr-Ag?key=HMkMTbIhlLRus9yhwfYcTwvS" width="624" height="351.00000000000006" style="margin-left:-181px;margin-top:-103px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:293px;height:169px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXcrkAGOtUxi4V24i1JQDCK3jR3n_lwSMm5WA0GbdW9nRxaEEp1311QOptaw5VcxPSGxCTrwFut4_tVDxmHcsh5AJSHhGAstdzR-H4kV_G2L883BxYQYeMCCjK8yy_fq5s8cKjJazQ?key=HMkMTbIhlLRus9yhwfYcTwvS" width="624" height="351.1464863361803" style="margin-left:-179px;margin-top:-102.82219078563958px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:294px;height:166px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXeFMUrFnai5kerWPYwcSfzB3Qa8we1kh0S4x-Ep168E5RqR9ER5kP8FsrT8MgQb7tzASxeyWQqcjovYBoX3Twk65Xfi4joljh49-bt4J76MwS3Hw71uQeB05s-gzeIgrb2ynZuOMg?key=HMkMTbIhlLRus9yhwfYcTwvS" width="624" height="351.1535207958899" style="margin-left:-180px;margin-top:-103.82468798683216px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:293px;height:166px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXf6Gw07zfYzfnChKNqW6E-by_Yf2ncuE0giQKRktb0CSMpggUJ0s1mdW0hnCr16wasbCgRWPRDBi2YKOeg61fHYl_95zZbgfIFVFtqh_lVmlu8MyQgQ2NJyGAvhU6k5pVoHQkbv6g?key=HMkMTbIhlLRus9yhwfYcTwvS" width="624" height="351.3080113743951" style="margin-left:-180px;margin-top:-103.64946903430611px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:297px;height:169px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXc0sqCz9Z-w9-obCiUogXa2wouOXmemMUMUaw3GU-PlXTy8tYENvfJ2mjnt7T_qD6fdtjqOPzDsmq_aFsZNcu_LN5uGdTyhvJntmUdz_ULl-OkYfBqmQ-uA6SuLzKauQthuUoERAw?key=HMkMTbIhlLRus9yhwfYcTwvS" width="624.0000000000001" height="351.29391221771965" style="margin-left:-179.00000000000003px;margin-top:-102.64447188030003px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:292px;height:168px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXcDNup3suGYhf5oNc7jrsqMRGx1yl7AStJ1wXZ8ACBmLPunemjs9DpazrqOSXyyZAvfc3ZCjzUbXyg0wGjw_FEoRg7zvdwHdL21JZoOPWVW1OYsNa6zd_Who21eIbhIhOjhKIvXVw?key=HMkMTbIhlLRus9yhwfYcTwvS" width="624" height="351.92465322298636" style="margin-left:-181px;margin-top:-105.27660566499591px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:293px;height:168px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXffJu4BL96Q7jQoV5KV83ELoMo_JmNN_Iy8M8KoUwPn-b0776Oe8XfyKlwVR-0Iz18fE3Wb7Hk2Cxp3xyCcTp46Lh7WtM4idEF9Q_zfzK0gbUzChG6aScF7LL2KZJdzpHUNQf9pUQ?key=HMkMTbIhlLRus9yhwfYcTwvS" width="624" height="350.2954669389365" style="margin-left:-180px;margin-top:-102.7932566800868px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:293px;height:166px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXe4CCkhDzEyZ9fEcwibcsOzkVPe4KwSZorCsRgt-Lpt0ezenvk1MkC5MR5zx5WwUy5eBBMONh7_CQpdSpjKhS1RX9gONzrm-m9CVjgLswqZ3vVAy4-k6yINWniRue1mn0XdR-IsJA?key=HMkMTbIhlLRus9yhwfYcTwvS" width="624" height="351" style="margin-left:-179px;margin-top:-104px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:295px;height:169px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdnQk56opzaSaXwd7WTpCEUBT7Ws5bXri2kWXI48-HAL5orMsRHofEYw9FPLqgwphHfGgjFRb5WG_WcTWGRru38sU2UzPYcmct6kFA4vT1ZbrLwddaFhAamRhnTY2KqMhwx1E87aQ?key=HMkMTbIhlLRus9yhwfYcTwvS" width="624" height="351.00000000000006" style="margin-left:-179px;margin-top:-104px;" /></span></span><span style="font-size:12pt;font-family:'Times New Roman',serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:296px;height:166px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXcCrc0z5y48QKgSf703kKSxfEo4MHN4G06WEo5ehSBYxQp0l1rdhS6eDpmkfe4GnIjyTG-ofpopzGD8wVsFKZ1jdCgPKffJY48_ufgDz6HGhS3GnqS07cdPez1mtiYJJqNyK2dYfQ?key=HMkMTbIhlLRus9yhwfYcTwvS" width="623.9999999999999" height="350.6840935700461" style="margin-left:-180px;margin-top:-105.68409357004565px;" /></span></span>

[299Report.pdf](https://github.com/user-attachments/files/18307582/299Report.pdf)

