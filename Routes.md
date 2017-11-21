# Enchant Routes 

Frontend Routes 
--------------
- `/login`
- `/signup`
- `/index` - project index page 
- `/users/:userid` - user profile 
- `/project/:projectID` - project show
- `/project/:projectID` - create project
- `/project/:projectID/edit` - update a project 


API Endpoints 
---------------
`users`
- `POST /api/users` - sign up 
- 'GET /api/users/:id' see users profile page 

`project`
- `GET /api/projects` -returns an index of all projects 
- `GET /api/projects/:id` - returns the show page for a project
- `PATCH /api/projects/:id` - creates a project 
 

`comments`
-  `GET /api/projects/:id/comments` - returns the index of comments for that project 
-  `POST /api/projects/:id/comments` - creates a comment 
-  `DELETE /api/projects/:id/comments/:id` - delete comment 
-  `PATCH /api/projects/:id/comments/:id` - edit comment 