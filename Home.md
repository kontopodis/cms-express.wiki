Kontopodis Emmanouil 
"Find a way to love what you do. And that action will always reward you with something valuable… maybe not money… but something valuable like knowledge and wisdom"




CMS EXPRESS
AN EASY WAY TO BUILD APPS
OVERVIEW
CMS EXPRESS is a ready made api tool to build fast any kind of Web apps with node.js and express.js. 
Version 1.0.0
Incorporations:
1. Rate limit to eliminate abuse of the end points 
2. A tool for xss, sql injection and Unix based attacks.
3. Basic implementation of a user API.
4. Basic implementation of an Articles API
Api routes:
* #get: /
* #get: /articles
* #get: /article?id=id
* #get: /about
* #post: /login
* #post: /admin/dashboard/users
* #patch: /admin/dashboard/users
* #delete: /admin/dashboard/users
* #post: /admin/dashboard/articles
* #patch: /admin/dashboard/articles
* #delete: /admin/dashboard/articles


#get: /
Type: pug.js
The homepage of the app. 
#get: /articles
Type: json response
Rate limit: 1 per minute
#get: /article?id=id
Type: json response
Rate limit: 1 per 10 seconds
#get: /about
Type: pug.js
Rate limit: 1 per 10 seconds
#post: /login
Type: json response
Rate limit: 1 per minute
#post: /admin/dashboard/users
Type: json response
Rate limit: 1 per minute
#patch: /admin/dashboard/users
Type: json response
Rate limit: 1 per minute
#delete: /admin/dashboard/users
Type: json response
Rate limit: 1 per minute
#post: /admin/dashboard/articles
Type: json response
Rate limit: 1 per minute
#patch: /admin/dashboard/articles
Type: json response
Rate limit: 1 per 10 seconds
#delete: /admin/dashboard/articles
Type: json response
Rate limit: 1 per minute