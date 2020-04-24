User access control in WETO is based on the tree structure of the pages. It is possible to specify the permissions (who can see the page and when) for each page separately (permission type `VIEW` in PermissionType.java). It is also possible to give page-specific permissions for:
* submissions `(SUBMISSION)`,
* giving grades (used for students when peer reviewing) `(GRADING)`, 
* viewing the results `(RESULTS)`,
* challenging the grades `(GRADE_CHALLENGE)`,
* replying to forum topics `(FORUM_REPLY)` and
* creating new forum topics `(FORUM_TOPIC)`.

Permissions are applied based on tree structure: a permission is valid only if it is valid in all pages all the way back up to main page (root node). In other words, permissions or restrictions are inherited in tree hierarchy from up to down.

It is also possible to specify permissions for registering into a course on the root level of course. The permissions there are:
* registering into a course `(REGISTER)` and
* withdrawing from a course `(WITHDRAW)`.

If the users have the permission to register into a course, the course will also be visible on the main page for all WETO users.

The permissions in WETO are assigned on the "Permissions" tab. 