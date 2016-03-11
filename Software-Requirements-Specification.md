## Software Requirements Specification For Automation For The Food Coop at Bogazici University

### Revision History

| Version |      Date      |  Reason For Changes | Wiki Change List Number | Author |
|----------|:-------------:|:------:|:----:|-----:|
| 1.0  | 23.02.2016   | First version is created | [08940cc](https://github.com/oakbas/SWE573/wiki/Software-Requirements-Specification/08940ccb1293c723d30efb338ab0b27b0c257723) | oakbas |
| 2.0  | 11.03.2016   | Requirement Refinement | [e64a493](https://github.com/oakbas/SWE573/wiki/Software-Requirements-Specification/08940ccb1293c723d30efb338ab0b27b0c257723) | oakbas |

* Versions are not increased by every Wiki change. Version changes will be done after the review done at each course. 

### 1. Introduction

#### 1.1 Purpose

The objective of this document is to describe the requirements of software system of a food cooperation.  The functionality and scope of this software will be described in the next sections.

#### 1.2 Document Definitions, Acronyms and Abbreviations

FC: Food Cooperation
Public User: Person who can use the system, see the product catalog, comments and rates about each product, but has limited feature.
Member: These are the people from Bogazici University, must have @boun.edu.tr mail address to able to sign up.    
SRS: Software Requirement Specification    
SWE – Software Engineering

#### 1.3	Intended Audience and Reading Suggestions

This software requirement specification document is intended for developer for this project, professor of SWE-573 Course, Suzan Üsküdarlı.

#### 1.4	Product Scope

Food Cooperation System aims to build a community to provide a communication between its members and nature friendly producers form all over the country. The users of the system are also the consumers, but also at the side of the producers. Members of the FC are from Bogazici University, but this system is open to public. System has not feature for online trade. Only item catalog is available. This project provides selling page for sellers, information page about how these items are produced, duty tracking such as selling, packaging or stocking items, inventory management system for stockers, notification system for members about new products, and also event management systems for the members. 

#### 1.5	References

1. IEEE Software Requirements Specification Template
2. [Project Description on Piazza Course Page](https://piazza.com/boun.edu.tr/spring2016/swe573/resources)
3. [BuKoop Webpage](http://www.bukoop.org)

### 2. System Features

#### 2.1 Product Catalog

##### 2.1.1 Description

Each product in the product catalog has an image and link to the detailed description page which shows information about the item, its unit, its unit price, its belonging category, and its producer, its rate. Moreover, it gives information about how it is produced if it is stated.

##### 2.1.2 Functional Requirements

REQ-1.1: System shall have product catalog which shows abstract information about the products and also forward users to the pages of each items which include detailed description.     
REQ-1.2: Description shall include information about the item, its unit size, its unit price, its category and producer and how it is produced.     
REQ-1.3: Product catalog shall be filtered, according to the item types such as cheese or tomato sauce, or organic or not.    
REQ-1.4: System shall provide search functionality.   
REQ-1.5: System shall share comments of members about each item.  Comments are written only by the members.   
REQ-1.6: System shall share rates about the product. Rates can be done only the members who buy the item.   
REQ-1.7: System shall recommend the other items, when user look at the description page of the items.   

#### 2.2	Member Profile

##### 2.2.1	Description

Members can give information about themselves and set privacy as to which field can be seen by public or other members or nobody. Members can see the announcements about new products. 

##### 2.2.2 Functional Requirements

REQ-2.1: Members shall create a profile and give information about their name, surname, username, email, password, bio, birthdate, phone.     
REQ-2.2: A user must have a @boun.edu.tr email address to be able to sign up.     
REQ-2.3: After sign up, members must give the membership fee by hand to complete the membership process.  
REQ-2.4: After sign up, system shall notify the user about the seller,stocker and packager trainings. Members must complete these trainings in order to do volunteer work.    
REQ-2.3: Members shall be able to set privacy as to which field can be seen by public or other members or nobody.    
REQ-2.4: Members have reporting page, where they are able to see the products they bought, and rate them.   
REQ-2.5: System shall provide graphs in a time interval which user selects, shows buying and product distribution.  
REQ-2.6: Members shall be able to update profile information.     

#### 2.3	Volunteer Work Management

##### 2.3.1 Description

Members have a lot of duties, as helping to identify producer, selling/packaging/stocking items. There are announcements of the works that need to be done. Members can able to be volunteer for these works. 

##### 2.3.2 Functional Requirements

REQ-3.1: System shall announce urgent work that needs to be done.       
REQ-3.2: Work description shall include information about deadline and status of the work.       
REQ-3.3: A member shall be able to view the available works and register for the works.   
REQ-3.4: A member shall be able to view who is assigned a work, and when he/she does this work on the calendar.        

#### 2.4	Inventory Management

##### 2.4.1 Description

System must track the stock and sales, in order to know what items remain. A reporting system must show graphs associated with sales, items over a user defined time range. Member who is assigned to stock management volunteer work shall be able to use the system. 

##### 2.4.2 Functional Requirements

REQ-4.1: System shall provide reporting system to show graphs associated with sales, items over a user defined time range.    
REQ-4.2: System table shall include dates of expiry, production, adding to system, producer, product name, place where product came from, unit, unit price, packing type, explanation, information about how it produced(organic or not).    
REQ-4.2: Members shall be able to add new items/categories to the inventory.         
REQ-4.3: Members shall be able to delete new items/categories to the inventory.       
REQ-4.4: Members shall be able to update new items/categories to the inventory.   
REQ-4.5: Admin shall be able to add new category type.      
REQ-4.6: System shall save to database when add/delete/update item or category.     

#### 2.5 Sales Management

##### 2.5.1 Description

This system is not available for buy on internet, people can buy at the place. But system shall provide a sales screen to person who is assigned to seller work. Sales session is available in weekdays between 1.00 and 1.30pm and 17.00 and 17.30pm.

##### 2.5.2 Functional Requirements

REQ-5.1: System shall provide production table and search functionality for the seller to add the item to the sales list of the receiver.
REQ-5.2: System shall be able to calculate total price, and the reduced price for the members.
REQ-5.3: System shall be able to drop the items from the stock and also add member history to items.

#### 2.6 Admin Functionality

##### 2.6.1 Description

Admin is also from the Bogazici University and also the member of the FC. But he/she has also task such as updating the database tables, adding new categories to the system, tracking the stock history and viewing the graphs associated with sales, items over a user defined time range. Admin is also responsible for giving training to the new members about stocking, packaging and selling items. Admin is also responsible for completing the users membership.

##### 2.6.2 Functional Requirements

REQ-6.1: System shall provide reporting page about item stock history.      
REQ-6.2: Admin shall be able to update database, add new categories to the systems.     
REQ-6.3: Admin shall be able to see member list.    
REQ-6.4: Admin shall be able to complete the membership of the users from the system.     
REQ-6.5: Admin shall be able to indicate on the system if a member complete his/her selling, stocking and packaging.     
REQ-6.6: Admin shall be able to create producer profile and add information about the producers.   

#### 2.7 Producer Profile Feature

##### 2.7.1 Description

System provides information about the producers. Producer does not have direct access to the system, so the admin is able to create producer profile.

##### 2.7.2 Functional Requirements

REQ-7.1: System shall provides the list of all producers.    
REQ-7.2: Producer has also detailed profile page which shall include image field, contact information such as address, phone, and social media if producer has.    
REQ-7.2: Producer profile shall include map of the producers.    
REQ-7.3: In producer profile, user shall be able to see products of the producers.    
