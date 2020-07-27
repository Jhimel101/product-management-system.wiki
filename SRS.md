Software Requirements Specification (SRS)  
for                                
Student Information Management System

Name:                    ID:
Kazi Mohammed Sakib       1510964042
Iqbal Ahmed Jhimel         1631662042
Hasanul Islam              1512115042
G. M. MUSTAFIZUR RAHMAN  1713056642




















1.	Introduction

The student management system can handle all the details about a student. The details include college details, course details, student personal details, academic details etc., the student management system is an automated version of manual student management system.

1.1 Purpose
This SRS Document contains the complete software requirements for the Online Student Information Management System and describes the design decisions, architectural design and the detailed design needed to implement the system. It provides the visibility in the design and provides information needed for software support. New reliable and fast school management software with the great customers support. It'll help you with your daily school management routines and deliver you from your paperwork. 
  
1.2 Intended Audience    
The intended audience for this Student Information Management System document is the internal guides of the organization where the team has developed the project. Further modifications and reviewing will be done by the organization and deliver a final version. The final version of this document is reviewed by Md. Musfique Anwar.


1.3 Product Scope
Online Student Information Management System is developing for general purpose and used to replace old paper work system and PUMS. OSIMS is to build upon the existing information system PUMS in order to efficiently provide student information to teachers and school administration. This increase in efficiency of result making, provide result to parents, give feedback to student, finally, publication and email student result. It provides a mechanism to edit the student information form which makes the system flexible.





2. Overall Description

2.1. User Characteristics

·	Qualification: At least matriculation and comfortable with English.
·	Experience: Should be well versed/informed about the registration process of the university.
·	Technical Experience: Elementary knowledge of computers


2.2. User Interfaces


a)	Login: to allow the entry of only authorized users through valid login Id and password.
b)	School Details: to maintain school details.
c)	Programme Details: to maintain programme details. 
d)	Scheme Details: to maintain scheme details of a programme.
g)	Faculty Details: to maintain the faculty details.


2.3. System Interfaces

None



2.4. Software Interfaces

a)        HTML, CSS, JAVASCRIPT, PHP
b)        XAM App, Subline text
c)        MS SQL Server 2000 for backend



2.5. Product Functions

The ON SMS will allow access only to authorized users with specific roles (System administrator, Faculty and Student). Depending upon the user’s role, he/she will be able to access only specific modules of the system. 
A summary of major functions that the URS will perform
·	A login facility for enabling only authorized access to the system.
·	System administrator will be able to add, modify or delete programme, school, scheme, and paper and login information.
·	Students will be able to add/modify his/her details and register for papers to be studied in the current semester.
·	System administrator/Faculty will be able to generate reports.




2.6. Constraints

·	There will only be one administrator.
·	The delete operation is available only to the administrator. To reduce the complexity of the system, there is no check on delete operation. Hence, administrator should be very careful before deletion of any record and he/she will be responsible for data consistency.



2.7	Assumptions and Dependencies

·	The login Id and password must be created by system administrator and communicated to the concerned user confidentially to avoid unauthorized access to the system.
·	It is assumed that a student registering for the subsequent semester has been promoted to that semester by the university as per rules and has paid desired university fee. 
·	Registration process will be open only for specific duration.





3. Requirements


3.1	Functional Requirements

3.2. LOGIN 
      
A. Use Case Description

	1. Introduction

 This use case documents the steps that must be followed in order to log into the  
  University Registration System.

	2. Actors

Administrator
Student 
Faculty


	3. Pre-Condition

  The user must have valid login Id and password.

	4. Post Condition
 
  If the use case is successful, the actor is logged into the system. if not, the system    
    state remains unchanged.
	
     5. Basic Flow
 
	Starts when actor wishes to login onto the URS
i.	The system requests that the actor specify the function he/she would like to perform (either Login, Change Password)
ii.	Once the actor provides the requested information, one of the sub flows is executed.
	
·	If the actor selects “Login”, the Login sub flow is executed.

·	If the actor selects “Change Password”, the Change Password sub flow is executed.
