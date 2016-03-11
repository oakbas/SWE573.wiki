## Software Requirements Specification For Automation For The Food Coop at Bogazici University

### Revision History

| Version |      Date      |  Reason For Changes | Wiki Change List Number | Author |
|----------|:-------------:|:------:|:----:|-----:|
| 1.0  | 23.02.2016   | First version is created | - | oakbas |
| 2.0  | 11.03.2016   | Requirement Refinement | - | oakbas |

* Versions are not increased by every Wiki change. Version changes will be done after the review done at each course. 

### 1. Introduction

#### 1.1 Purpose

The objective of this document is to describe the requirements of software system of a food cooperation.  The functionality and scope of this software will be described in the next sections.

#### 1.2 Document Definitions, Acronyms and Abbreviations

FC: Food Cooperation
Public User: Web site is open to public use.
Member: These are the people from Bogazici University, must have @boun.edu.tr mail address to able to sign up.    
SRS: Software Requirement Specification    
SWE – Software Engineering

#### 1.3	Intended Audience and Reading Suggestions

This software requirement specification document is intended for developer for this project, professor of SWE-573 Course, Suzan Üsküdarlı.

#### 1.4	Product Scope

Food Cooperation System aims to sell food items which are produced and distributed by food cooperative. This project includes, selling items, how these items are produced, tracking duties of the members such as selling, packaging or stocking items, inventory management, and notification system for members about new products.

#### 1.5	References

1. IEEE Software Requirements Specification Template
2. [Project Description on Piazza Course Page](https://piazza.com/boun.edu.tr/spring2016/swe573/resources)

### 2. System Features

#### 2.1 Product Catalog

##### 2.1.1 Description

Each product in the product catalog has an image and forward link to the description that gives information about the item, its unit, its unit price, its belonging category, and its producer, its rate. Moreover, it gives information about how it is produced if it is stated.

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
REQ-2.6: Members is able to update their profile information.  

#### 2.3	Volunteer Work Management

##### 2.3.1 Description

Members have a lot of duties, as helping to identify producer, selling/packaging/stocking items. There are announcements of the works that need to be done. Members can able to be volunteer for these works. 

##### 2.3.2 Functional Requirements

REQ-1: System shall announce work that needs to be done.   
REQ-2: Work description shall include information about deadline, and status of the work.   
REQ-3: A member shall be able to view the available works and register for the works.    

#### 2.4	Inventory Management

##### 2.4.1 Description

System must track the stock and sales, in order to know what items remain. A reporting system must show graphs associated with sales, items over a user defined time range.

##### 2.4.2 Functional Requirements

REQ-1: System shall provide reporting system to show graphs associated with sales, items over a user defined time range.   
REQ-2: Admin shall be able to add new items/categories to the inventory.      
REQ-3: Admin shall be able to delete new items/categories to the inventory.     
REQ-4: Admin shall be able to update new items/categories to the inventory.   
REQ-5: System shall save to database when add/delete/update item or category.   