### /
- Method: get
- Type: pug.js
- Rate limit: 1 per 5 seconds
- Case: The homepage of the website

### /articles
- method: post
- Type: json response
- Rate limit: 1 per 5 seconds
- Case: Get all the articles in JSON format

### /article?id=id
- method: get
- Type: json response
- Rate limit: 1 per 5 seconds
- Case: Get an article via its id in JSON format

### /about
- method: get
- Type: pug.js
- Rate limit: 1 per 5 seconds
- Case: The about page of the website

### /login
- method: post
- Type: json response
- Rate limit: 1 per 5 seconds
- Case: API point for existing users to log in

### /admin/dashboard/users
- method: post
- Type: json response
- Rate limit: 1 per 5 seconds
- Case: API point for new users to register

### /admin/dashboard/users
- method: patch 
- Type: json response
- Rate limit: 1 per 5 seconds
- Case: API point for existing users to update their profile or for admin to upgrade/downgrade the access of a user

### /admin/dashboard/users
- method: delete
- Type: json response
- Rate limit: 1 per 5 seconds
- Case: API point for admins to delete users

### /admin/dashboard/articles
- method: post
- Type: json response
- Rate limit: 1 per 5 seconds
- Case: API point for Admins/Moderators to create new posts

### /admin/dashboard/articles
- method:patch
- Type: json response
- Rate limit: 1 per 5 seconds
- Case: API point for Admins/Moderators to update posts

### /admin/dashboard/articles
- method: delete
- Type: json response
- Rate limit: 1 per 5 seconds
- Case: API point for Admins/Moderators to delete posts
