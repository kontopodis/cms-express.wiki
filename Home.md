# CMS EXPRESS

#### AN EASY WAY TO BUILD APPS

## OVERVIEW

CMS EXPRESS is a ready made api tool to build fast any kind of Web apps with node.js and express.js. 

** Version 1.0.0

### Incorporations:
> 1. Rate limit to eliminate abuse of the end points 
> 2. A tool for xss, sql injection and Unix based attacks.
> 3. Basic implementation of a user API.
> 4. Basic implementation of an Articles API

### Api routes:

* [/](#homepage)
* [/articles](#articles)
* [/article?id=id](#articlesidid)
* [/about](#about)
* [/login](#login)
* post: /admin/dashboard/users
* patch: /admin/dashboard/users
* delete: /admin/dashboard/users
* post: /admin/dashboard/articles
* patch: /admin/dashboard/articles
* delete: /admin/dashboard/articles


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
