# DB Schema 

Projects
-----------
| column name       | data type      |    details     |
| ------------------| :-------------:|:---------------|
| `id` | integer | not null, primary key |
| `name` | string | not null | 
| `category` | string | |
| `thumbnail` | string | |
| `images` | string | url from AWS |
| `videos` | string | url from youtube |  
| `author_id` | string | not null, indexed | 
| `published_date` | datetime| not null |
|has_many :views|
has_many :comments
has_many :likes
belongs_to :author 
- `author_id` references `users`
- items we will need with joins 
  - author name 
  - number of views
  - comments associated with this project 
  - followers of this project 
  
Comments
----------
| column name       | data type      |    details     |
| ------------------| :-------------:|:---------------|
| `id` | integer | not null, primary key| 
| `user_id` | integer | not null, index | 
| `project_id`| integer | not null, index |
| `body` | text | not null | 
| `timestamp` | datetime | not null| 


Users
----------
| column name       | data type      |    details     |
| ------------------| :-------------:|:---------------|
| `id` | integer | not null, primary key| 
| `username` | string | not null, add index | 
| `password_digest` | string | not null |
|`session_token` | string | not null| 
| ` about_me` | text | |
| ` photo` | image | | 
|`location`| string | 
has_many :projects
has_many :following
has_many :followers
has_many :projects_liked
has_many :comments
- items we will need with joins
  - myProjects
  - projects I'm following
  - projects I've liked 
  - Comments I've left 

Likes_join 
----------
| column name       | data type      |    details     |
| ------------------| :-------------:|:---------------|
| `project_id` | integer | | 
| `user_id` | integer | | 


Followers join
----------
| column name       | data type      |    details     |
| ------------------| :-------------:|:---------------|
| `author_id` | integer | | 
| `follower_id` | integer | | 
- users follow other users (not projects)