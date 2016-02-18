## Software Requirements Specification For Automation For The Food Coop at Bogazici University

### Revision History

| Version |      Date      |  Reason For Changes | Wiki Change List Number | Author |
|----------|:-------------:|:------:|:----:|-----:|
| 1.0  | 23.02.2016   | First version is created | - | oakbas |

* Versions are not increased by every Wiki change. Version changes will be done after the review done at each course.  
* Version 1.0 has not been finalized yet. 

### 1. Introduction

#### 1.1 Purpose

The objective of this document is to describe the requirements of software system of a food cooperation.  The functionality and scope of this software will be described in the next sections.

#### 1.2 Document Definitions, Acronyms and Abbreviations

FC: Food Cooperation     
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

Each product in the product catalog has a description that gives information about the item, its size, its price, category, and producer. Moreover, it gives information about how it is produced.

##### 2.1.2 Functional Requirements

REQ-1: System shall show the description of each item.   
REQ-2: Description shall include information about the item, its price, category and producer and how it is produced.    
REQ-3: System shall share comments of members about each item.   
REQ-4: System shall share rates about the product.    

#### 2.2	Member Profile

##### 2.2.1	Description

Members can give information about themselves and set privacy as to which field can be seen by public or other members or nobody. Members can see the announcements about new products. 

##### 2.2.2 Functional Requirements

REQ-1: Members shall create a profile and give information about themselves.    
REQ-2: Members shall be able to set privacy as to which field can be seen by public or other members or nobody.    
REQ-3: Members shall see the products they bought.    
REQ-4: System shall send the announcements to members about new products.   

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