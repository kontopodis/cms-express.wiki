
### Homepage /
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
- Rate limit: 1 per 10 seconds

### /login
- method: post
- Type: json response
- Rate limit: 1 per minute

### /admin/dashboard/users
- method: post
- Type: json response
- Rate limit: 1 per minute

### patch: /admin/dashboard/users
Type: json response
Rate limit: 1 per minute

### delete: /admin/dashboard/users
Type: json response
Rate limit: 1 per minute

### post: /admin/dashboard/articles
Type: json response
Rate limit: 1 per minute

### patch: /admin/dashboard/articles
Type: json response
Rate limit: 1 per 10 seconds

### delete: /admin/dashboard/articles
Type: json response
Rate limit: 1 per minute
