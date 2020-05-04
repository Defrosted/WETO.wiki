# WETO Wiki
Welcome to the WETO wiki!

This Wiki will aim to help you with the induction to the project and its inner workings. It will also provide overall information considering Weto and its usage.

Weto is a browser-based teaching tool used primarily at the University of Tampere. For additional information and technical instructions see the main README on the main page of this repository.

## Technologies
The Weto system is an Java Servlet based web application. It is most often ran using [Apache Tomcat](https://tomcat.apache.org/). The application runs on Java and utilizes JSP (Java Servlet Pages) as its templating engine. [Apache Struts](https://struts.apache.org/) and [JSTL Core](https://docs.oracle.com/javaee/5/jstl/1.1/docs/tlddocs/c/tld-summary.html) libraries are used within the JSP templates. The application is built around Apache Struts and Tiles libraries, that handle everything between the Java actions (back-end logic) and the JSP templates (front-end). For a more in-depth overview of the application, please see the [[Overview of the application structure|Overview-of-the-application-structure]] page.

The application runs off PostgreSQL as its data storage. For more information about the database structure, please see the [[Database structure|Database-structure]] page.

