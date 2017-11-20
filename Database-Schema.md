# DB Schema 

Portfolios
-----------
| column name       | data type      |    details     |
| ------------------| :-------------:|:---------------|
| `id` | integer | not null, primary key |
| `name` | string | not null | 
| `category` | string | |
| `thumbnail` | image | |
| `media` | image | | 
| `author_id` | string | not null, indexed | 
| `published_date` | datetime| not null |
|has_many :views|
has_many :comments
has_many :followers
has_one :author 
- `author_id` references `users`
- items we will need with joins 
  - author name 
  - number of views
  - comments associated with this portfolio 
  - followers of this portfolio 
  
Comments
----------
| column name       | data type      |    details     |
| ------------------| :-------------:|:---------------|
| `id` | integer | not null, primary key| 
| `user_id` | integer | not null, index | 
| `portfolio_id`| integer | not null, index |
| `body` | text | not null | 
| `timestamp` | datetime | not null| 


Users
----------
| column name       | data type      |    details     |
| ------------------| :-------------:|:---------------|
| `id` | integer | not null, primary key| 
| `username` | string | not null, add index | 
| `password_digest` | string | |
| ` about_me` | text | |
| ` photo` | image | | 
has_many :portfolios
has_many :portfolios_following
has_many :portfolios_liked
has_many :comments
- items we will need with joins
  - myPortfolios
  - portfolios I'm following
  - portfolios I've liked 
  - Comments I've left 

Portfolio_comments_join
----------
| column name       | data type      |    details     |
| ------------------| :-------------:|:---------------|
| `portfolio_id` | integer | | 
| `comment_id` | integer | | 


Comments_join
----------
| column name       | data type      |    details     |
| ------------------| :-------------:|:---------------|
| `comment_id` | integer | | 
| `user_id` | integer | | 


Likes_join 
----------
| column name       | data type      |    details     |
| ------------------| :-------------:|:---------------|
| `portfolio_id` | integer | | 
| `user_id` | integer | | 


Followers join
----------
| column name       | data type      |    details     |
| ------------------| :-------------:|:---------------|
| `portfolio_id` | integer | | 
| `user_id` | integer | | 
