# Database structure
The Weto system utilizes two different databases minimum. There's one master database and one or more course databases. The master database is in charge of storing overall information about the system, its users and different courses. The course databases are in charge of storing data for the courses itself like tasks, students, grades etc.

## Master database
Here's the current database diagram for the master database schema:
![Weto master database diagram](images/weto_master_db.png)

## Course database
Here's the current database diagram for the course database schema:
![Weto master database diagram](images/weto_course_db.png)

Short notes about some of the tables in the course database:
- The tables with "replication" in their name are used to map table rows in a course database table to the corresponding master database table
  - For example the table useraccount holds data about users in the Weto system. This data is saved to the master database and replicated to each course database whenever the user is part-taking in some course within that database. The useraccountreplication table essentially tells what the user's database IDs are in both the master database and the course database in question.
- The Tag table doesn't store data for any single purpose. It is used to store data such as forum topics and messages, Quizes, Reviews and so on. The table has a type column that shows what kind of information a particular row stores. You can see all the types in the Java class TagType.

## Other useful information
- Courses, tasks and text pages etc. for courses are all saved as Task entities.
  - Essentially courses form a tree structure of different Task entities in the database, with the course itself being the root of the tree.
  - Courses can have tasks, and the tasks themselves can have subtasks. These are all linked together by the roottaskid column in the Task table.