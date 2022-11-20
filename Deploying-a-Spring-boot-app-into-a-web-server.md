First we need to remove the logback-classic artifact which is inherited from the spring-boot-starter-web, so i won't have a conficlt with the logging module of the web server


![imagen](https://user-images.githubusercontent.com/26608712/202832666-a40f3488-8abe-4c85-a550-9f14c7e3c3c7.png)

Next will be the embeded Tomcat from Spring boot

![imagen](https://user-images.githubusercontent.com/26608712/202832752-41ffdeee-3dcd-4c6e-94a3-cf45c3fb2e52.png)

We can also add them manually into the pom.xml

![imagen](https://user-images.githubusercontent.com/26608712/202832801-c3dfcccb-1f6b-418f-a662-82c661c259b0.png)

Build the project

`$mvn clean package`

In case it shows the web.xml error:

![imagen](https://user-images.githubusercontent.com/26608712/202914230-f69e0031-bbd6-4388-8f61-8cf28208078e.png)

We need to add the maven-war-plugin in the 3.0.0

![imagen](https://user-images.githubusercontent.com/26608712/202914338-59cbc021-0b08-4ba9-83af-604b6a991ed1.png)



***



As an extra note for deploying, when compiling with maven, we can also add the target Java version on the spring-boot-maven-plugin so it matches with the java version the web server is using.

![imagen](https://user-images.githubusercontent.com/26608712/202913543-fabbe2ba-f7bb-443e-a6ec-5f879f43246a.png)


