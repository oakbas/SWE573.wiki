# Setup Amazon Server

This document provides comprehensive overview of the steps how to create amazon web service and create war file.

Environment:
1. Linux operating system
2. Tomcat 8 var Java 8
3. MySQL

1. Get your Amazon Server:

Chosen platform is AWS Elastic Beanstalk Tomcat platform which includes java 8 with Tomcat 8. There is also a server selected for MySQL. Amazon RDS is chosen for MySQL. 

2. Create war file:

2.1 Change pom.xml. Replase jar with war. Add spring-boot-starter-tomcat dependency. Reimport maven.     
2.2 Change application main class. Add:       
`	@Override
	protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {         
		return application.sources(FcProjectApplication.class);        
	}`      
2.3 Import your web ui application under static folder of your server application.      
2.4 Change app.js server with your amazon server tomcat url.      
2.5 Change your application.properties file:      
`        spring.datasource.url= jdbc:mysql:your amazon mysql server connection url      `      
        `spring.datasource.username=yourusername    `        
        `spring.datasource.password=yourpassword      `      
        `spring.jpa.database-platform=org.hibernate.dialect.MySQL5InnoDBDialect       `      
        `app.config.upload-directory=src/main/resources/static/images/       `     
        `multipart.max-file-size=100Mb        `        
        `spring.jpa.hibernate.ddl-auto=validate `                 
