First we need to remove the logback-classic artifact which is inherited from the spring-boot-starter-web, so i won't have a conficlt with the logging module of the web server


![imagen](https://user-images.githubusercontent.com/26608712/202832666-a40f3488-8abe-4c85-a550-9f14c7e3c3c7.png)


We can also manually add it into the pom.xml

![imagen](https://user-images.githubusercontent.com/26608712/202916690-b62fa8c2-8c7b-4f82-8b55-ca6ff4f268b7.png)


***


Next we'll make sure the embeded Tomcat from Spring boot is declared as provided

![imagen](https://user-images.githubusercontent.com/26608712/202916730-6d7c61f5-85d1-4666-bdcc-c207c2573f9b.png)


Now to build the project

`$mvn clean package`

In case it shows the web.xml error:

![imagen](https://user-images.githubusercontent.com/26608712/202914230-f69e0031-bbd6-4388-8f61-8cf28208078e.png)

We need to add the maven-war-plugin in the 3.0.0

![imagen](https://user-images.githubusercontent.com/26608712/202914338-59cbc021-0b08-4ba9-83af-604b6a991ed1.png)



***



As an extra note for deploying, when compiling with maven, we can also add the target Java version on the spring-boot-maven-plugin so it matches with the java version the web server is using.

![imagen](https://user-images.githubusercontent.com/26608712/202913543-fabbe2ba-f7bb-443e-a6ec-5f879f43246a.png)


***



In case we get a forbidden error when accesing the application, make sure the "SpringBootServletInitializer" class is in the project, otherwise i'll show that error

![imagen](https://user-images.githubusercontent.com/26608712/202916848-7ad75c93-540b-43cc-a9e7-09e788094e84.png)


If there's a problem when redirecting, add the following value into the application.properties file

![image](https://user-images.githubusercontent.com/26608712/225690028-6dca4e42-97de-4b36-abb9-cf2066b6be41.png)

