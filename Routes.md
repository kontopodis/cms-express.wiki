### /
- method: get
- Type: pug.js
- The homepage of the app. 

### /articles
- method: post
- Type: json response
- Rate limit: 1 per minute

### /article?id=id
- method: get
- Type: json response
- Rate limit: 1 per 10 seconds

### /about
- method: get
- Type: pug.js
- Rate limit: 1 per 5 seconds

### /login
- method: post
- Type: json response
- Rate limit: 1 per 5 seconds

### /admin/dashboard/users
- method: post
- Type: json response
- Rate limit: 1 per 5 seconds

### /admin/dashboard/users
- method: patch 
- Type: json response
- Rate limit: 1 per 5 seconds

### /admin/dashboard/users
- method: delete
- Type: json response
- Rate limit: 1 per 5 seconds

### /admin/dashboard/articles
- method: post
- Type: json response
- Rate limit: 1 per 5 seconds

### /admin/dashboard/articles
- method:patch
- Type: json response
- Rate limit: 1 per 5 seconds

### /admin/dashboard/articles
- method: delete
- Type: json response
- Rate limit: 1 per 5 seconds
