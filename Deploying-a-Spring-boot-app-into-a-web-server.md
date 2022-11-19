First we need to remove the logback-classic artifact which is inherited from the spring-boot-starter-web, so i won't have a conficlt with the logging module of the web server


![imagen](https://user-images.githubusercontent.com/26608712/202832666-a40f3488-8abe-4c85-a550-9f14c7e3c3c7.png)

Next will be the embeded Tomcat from Spring boot

![imagen](https://user-images.githubusercontent.com/26608712/202832752-41ffdeee-3dcd-4c6e-94a3-cf45c3fb2e52.png)

We can also add them manually into the pom.xml

![imagen](https://user-images.githubusercontent.com/26608712/202832801-c3dfcccb-1f6b-418f-a662-82c661c259b0.png)
