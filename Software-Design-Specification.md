### Revision History

| Version |      Date      |  Reason For Changes | Wiki Change List Number | Author |
|----------|:-------------:|:------:|:----:|-----:|
| 1.0  |22.03.2016| First version is created | [version1](https://github.com/oakbas/SWE573/wiki/Software-Design-Specification/0927de1feed9bb3d732c2f207f230860f65297fc) | oakbas |
| 2.0  |22.05.2016| Files and mockups are added | [version2](https://github.com/oakbas/SWE573/wiki/Software-Requirements-Specification/08940ccb1293c723d30efb338ab0b27b0c257723) | oakbas |

### 1. Introduction

#### 1.1 Purpose Of The Document
This documents provides a comprehensive overview of the system design method, design decisions, design of components and interfaces of web project for Food Cooperative at Bogazici University. For this documents, IEEE Software Design Specification is used[1].

#### 1.2 Scope Of The Development
This software project is to develop a web application for the purpose automation for food cooperation. Requirements of the project can be summarised at the following statements[2]:

1. Food items sold may be based on weight, size, or quantity. Each item has a description that gives information about the item, its size, its price, category, and producer. Furthermore, it gives information about how it was produced, such as organic, free range, etc.
2. There is not e-commerce support, all products are sold physically at the cooperative.           
3. Producers have profiles. They may be individuals or groups (i.e. other cooperatives).     
4. Members have lots of duties, as in helping to identify producers, selling / packaging / stocking items. The system must be able to announce work that needs to be done, and members must be able to volunteer for that work. The description, deadline, and status of the work should be visible. A member should be able to go to the system and see what work volunteers are needed for.    
5. To sell items, there must be a register, where information about the product and quantity is specified so that the price is computed. Each shopping session, will consist of a list of items.   
6. The system must track the stock and sales, in order to know what items remain. A reporting system must show graphs associated with sales, items over a user defined time range.    
7. Members must be able to see the producers, items and their properties, the items they bought, and announcement: such as: “Fresh Eggs from Gebze arrived. Come and get them before they are all gone.”
8. Members can give information about themselves and set their privacy as to which fields can be seen by public or other members or nobody.   
9. Members must be able to comment on items with experiences, recipes, etc. They must also be able to rate item quality on a 5 star scale.   
10. There must be a place that describes the cooperative (About Us).    

#### 1.3 Definitions, Acronyms, And Abbreviations
App: Application   
BU: Bogazici University   
Coop: Cooperative    
ER: Entity - Relationship   
FC: Food Cooperation    
MVC: Model View Controller     
UI: User Interface    

#### 1.4 References

1. IEEE Standard 2016: Software Design Specification
2. [Project_Description.pdf](https://piazza.com/boun.edu.tr/spring2016/swe573/resources)

### 2. System Architecture Description

#### 2.1 Overview Of Modules / Components

System architecture schema is below:   

![systemoverview_diagram](https://cloud.githubusercontent.com/assets/15357336/13920835/a27f72d0-ef7d-11e5-89ad-a78c8e747e34.png)

#### 2.2 Structure And Relationships

##### 2.2.1 Database
MySQL databased is used. Entitiy-Relationship diagram is shown below:    

![er_diagram](https://cloud.githubusercontent.com/assets/15357336/13919194/af2d236e-ef74-11e5-8774-154b69fc6edd.png)

##### 2.2.2 Web Service
Backend functionalities developed by using Spring Boot Framework. The Model View Controller pattern will be used.

##### 2.2.3 User Interface
Design will be done using AngularJs and Bootstrap. UI elements for each page will be explained under each feature, in section-3, Detailed Description of The Features.

###### Webpage Hierarchy
Web page hierarchy for user is shown below, blue pages are public and green pages are visible for the registered users.

![webpagehierarchy_diagram](https://cloud.githubusercontent.com/assets/15357336/13919597/149dd246-ef77-11e5-8b42-b17ebab08713.png)

#### 3. Detailed Description Of Features

##### 3.1 Sign Up

There is not a restriction to register the system, but members have some specific features such as product discount, buying history, event creation or attending volunteer work. In order to register to the system, user must sign up and send the form. But in order to complete membership, user must pay money and take volunteer work training.

######Activity Diagram   
Activity diagram is shown below:

![membership_ad](https://cloud.githubusercontent.com/assets/15357336/13919684/ad898c2a-ef77-11e5-9943-5ddc8d966abd.png)

######UI Elements

Mockup diagram for sign up is shown below:

![signuppage](https://cloud.githubusercontent.com/assets/15357336/13919774/255ae1b8-ef78-11e5-8f55-9644dbfbf81a.png)

##### 3.2 Buy A Product

System does not support buy the products online, users must physically at the FC. Users can look at the product catalog and detailed description of the items. Buying session is at weekdays between 13.00-13.30 and 17.00-17.30. Selling is done by volunteer members. Members has a specific discount rate.

######Activity Diagram   
Activity diagram is shown below:

![buyproduct_ad](https://cloud.githubusercontent.com/assets/15357336/13921143/294819d8-ef7f-11e5-97f0-f05f7ae7da75.png)

######UI Elements

Mockup diagram for Product Catalog Page is shown below:

![productcataloguepage](https://cloud.githubusercontent.com/assets/15357336/15467368/cb73f5c2-20e6-11e6-99d0-b0c233866f7d.png)

Mockup diagram for Product Description Page is shown below:

![productdescrpage](https://cloud.githubusercontent.com/assets/15357336/15467383/de08497c-20e6-11e6-8a1f-7148d7d5c5ec.png)

Mockup diagram for Producer Catalog Page is shown below:

![producerdescpage](https://cloud.githubusercontent.com/assets/15357336/13921167/3f90f3fe-ef7f-11e5-9d9f-81806bad8cdd.png)

Mockup diagram for Producer Description Page is shown below:

![producerdescpage](https://cloud.githubusercontent.com/assets/15357336/13921189/5d24ff46-ef7f-11e5-983a-0d500c62afff.png)

##### 3.3 Volunteer Works

Volunteers can attend stock work or seller work, and are able to save a stock to system or sell a product.

######UI Elements

Mockup diagram for Volunteer Work Page is shown below:

![volunteerworkpage](https://cloud.githubusercontent.com/assets/15357336/15467409/1104786e-20e7-11e6-843b-d8319ea49c70.png)

Mockup diagram for Stock Page is shown below:

![stockpage](https://cloud.githubusercontent.com/assets/15357336/15467416/1b91900a-20e7-11e6-9a43-35d9aef9a123.png)

Mockup diagram for Seller Page is shown below:

![sellerpage](https://cloud.githubusercontent.com/assets/15357336/15467433/2f7c2120-20e7-11e6-97b0-d183d22d8ac8.png)