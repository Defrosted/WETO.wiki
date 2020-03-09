Weto is a Java web application run on Tomcat most of the time. The application follows a MVC (Model-View-Controller) structure.

The application can loosely be divided into different parts:
- The Java classes responsible for the business logic (Models and Controllers)
  - Source codes found under the "java"-folder
- JSP (JavaServer Pages) templates responsible for the Views shown to the user
  - Found under the "webapp"-folder
- The struts that map the JSP view pages to corresponding Java controller actions
  - Found under the "resources"-folder
  - Uses a "tile" system that's able to combine multiple JSP templates into one view that corresponds an action

Basically the usual processing flow for a webpage follows the following flow:
1. The browser asks for a page (with parameters if necessary)
2. Tomcat loads the corresponding Java action and executes it
    - The action does all the necessary processing and provides the data for the view templates
    - Data is handled using the model objects, that populate data from the PostgreSQL database
3. The end result is passed on to the JSP engine that bakes the data into the template
4. The processed template is sent to the user's browser

The database structure comprises of multiple databases (minimum of two). The system utilizes a single "master" database that has the core data for running the system. Then there can be multiple separate databases with identical structure for the courses. The more in-depth information (tasks etc.) regarding a course is contained in one of the course databases.