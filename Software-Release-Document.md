# Automation For Bogazici University Food Cooperative - Software Release Document

## Index
**1. Introduction**     
1.1. Purpose Of This Document          
1.2 Scope    
**2. System Requirements**    
2.1. Operating systems supported    
 2.2. System requirements   
**3. Known Issues, Limitations & Restrictions**    
3.1. Known Issues     
3.2. Limitations    
3.3. Restrictions   
** 4. Deployment Instructions**   
**5. Related Documentation**    
5.1. Obtaining Documentation    


## 1. Introduction      
### 1.1. Purpose Of This Document  
This document provides comprehensive overview of the system requirements, system features, known issues about the release, and deployment instructions.     
### 1.2 Scope
This software project is to develop a web application for the purpose automation for food cooperation. System provides food items based on weight, size, or quantity and description of each item. There is not e-commerce support, all products are sold physically at the cooperative. System has members which have a lots of duties, as in helping to identify producers, selling / packaging / stocking items. System also has a reporting system showing graphs associated with sales, items over a user defined time range.  
## 2. System Requirements
### 2.1. Operating systems supported
The purpose of the software project is to develop a web application in an object oriented programming language Java. This application should work at Linux Operating System.  This application should use Tomcat and MySQL database.     
Java Version: 1.7      
Tomcat: 8      
###  2.2. System requirements
This software project is to develop a web application for the purpose automation for food cooperation. Requirements of the project can be summarised at the following statements:      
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

You can find detailed requirements document here:   
[SRS](https://github.com/oakbas/SWE573/wiki/Software-Requirements-Specification)
     
## 3. Known Issues, Limitations & Restrictions
### 3.1. Known Issues  
**1. Product and Producer Catalog Third Item View Problem:**
In the view of product and producer catalog third item image shows smaller than the others. This is small view page issue, will be done as an enhancement for the next release.     
See the issue: [Issue#30](https://github.com/oakbas/SWE573/issues/30)     
**2. Event Functionality:** 
Event page is not completed. It is not at the top priority. It will be done as an enhancement for the next release.     
See the issue: [Issue#10](https://github.com/oakbas/SWE573/issues/10)      
**3. Product Catalog Filter:**
Product Catalog filter does not work. Select option does not work properly. This is small view page issue, will be done as an enhancement for the next release.         
See the issue: [Issue#32](https://github.com/oakbas/SWE573/issues/32)    
**4. Delete Functionality:**
Delete functionality is not added.     
See the issue: [Issue#8](https://github.com/oakbas/SWE573/issues/8)    
**5. Server Side Security:**
Server side security is not completed. On the web application side user can authenticate with username and password, but a person can access JSON outputs without authenticate.     
See the issue: [Issue#33](https://github.com/oakbas/SWE573/issues/33)    
**6. Refresh of Product and Producer Description Page:**
If you refresh product description page, product shown is lost, because data for current product info is become null. This is small view page issue, will be done as an enhancement for the next release.            
See the issue: [Issue#34](https://github.com/oakbas/SWE573/issues/34)    
**7. Product Rating:**
Rate of product added to server side, but not implemented in web application side. This is small view page issue, will be done as an enhancement for the next release.            
See the issue: [Issue#35](https://github.com/oakbas/SWE573/issues/35)    
**8. Discount is Hardcode:**
Discount info is hardcode and %10. Should be edit by admin. This is small view page issue, will be done as an enhancement for the next release.            
See the issue: [Issue#36](https://github.com/oakbas/SWE573/issues/36)    
### 3.2. Dependencies    

Frameworks used to build project is Spring Boot for Server Side. For the web application side AngularJs Framework is used.      
**Web Application Dependencies**     
1. Angular-ui/bootstrap Library: This library contains a set of native AngularJS directives based on Bootstrap's markup and CSS.    
Licence information is here: [Bootstrap Licence](https://github.com/angular-ui/bootstrap/blob/master/LICENSE)    
2. Ng-map Library: This library contains AngularJS Google Maps directives     
Licence information is here: [Ng-map Licence](https://github.com/allenhwkim/angularjs-google-maps/blob/master/LICENSE)    
3. Ng-file-upload Library: This library contains AngularJS directives to upload files with optional FileAPI shim for cross browser support.    
Licence information is here: [Ng-file-upload Licence](https://github.com/danialfarid/ng-file-upload/blob/master/LICENSE)         
##  4. Deployment Instructions

You can find deployment instructions in this document:
[Amazon Server Deployment](https://github.com/oakbas/SWE573/wiki/Amazon-Test-Server-Setup)