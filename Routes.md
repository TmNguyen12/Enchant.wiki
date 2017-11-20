# Enchant Routes 

Frontend Routes 
--------------
- `/login`
- `/signup`
- `/index` - portfolio index page 
- `/users/:userid` - user profile 
- `/portfolio/:portfolioID` - portfolio show 
- `/portfolio/:portfolioID/edit` - update a portfolio 


API Endpoints 
---------------
`users`
- `GET /api/users` - returns the user inform for the User Search feature
- `POST /api/users` - sign up 

`portfolio`
- `GET /api/portfolios` -returns an index of all portfolios 
- `GET /api/portfolios/:id` - returns the show page for a portfolio
- `Post /api/porfolios` - creats a portfolio 
 

`comments`
-  `GET /api/portfolios/:id/comments` - returns the index of comments for that portfolio 
-  `POST /api/portfolios/:id/comments` - creates a comment 
-  `DELETE /api/portfolios/:id/comments/:id` - delete comment 
-  `PATCH /api/portfolios/:id/comments/:id` - edit comment 