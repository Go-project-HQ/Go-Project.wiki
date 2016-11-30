##Database
###CouchDB
CouchDB is a NoSQL Document database. Couch is simple to use and has great user management functionality.
For ease of use, we decided to use Smileupps to host our CouchDB instance.

More information on both CouchDB and Smileupps can be found below:

CouchBD: https://couchdb.apache.org/<br>
Smileupps: https://www.smileupps.com/ 

#####As our Smileupps account is a trial account, it will expire on the 23/12/2016.
Once this happens, connecting to the database will no longer be possible. You will have to replace the urls on the Go server to point at your own instance of CouchDB.

Using CouchDB's update handler we created a design document with a Javascript update function to insert posts into an array of posts in a document in CouchDB.
We used information from the couchDB documentation to achieve this.
Found here: https://wiki.apache.org/couchdb/Document_Update_Handlers

The design document resides in the posts database where the posts from threads are stored.

It looked as follows:

```json
{
   "_id": "_design/post",
   "_rev": "37-7f471db356f3fc1152a738937728d7e3",
   "updates": {
       "addPost": "function (doc, req) { var post = JSON.parse(req.body); if(post != null){ 	doc.Posts.push(post); return [doc, 'Successfully Updated!'];}else{return [null, 'Error! Post not in correct format!'];}}"
   }
}
```
The actual function:
```javascript
function (doc, req) { 
    // parses a json post object that was posted to couchDB 
    var post = JSON.parse(req.body); 
    
    // if the post object is parsed correctly
    if(post != null){ 
      
        // add the post object into the array of posts
        doc.Posts.push(post); 
        
        // save the doc and return the message 'Successfully updated'
        return [doc, 'Successfully Updated!'];
     }
     else // otherwise
     {  
          // don't save the document, return error message
         return [null, 'Error! Post not in correct format!'];
     }
}
```
How the post url would be laid out

"\<Domain>/\<db>/\<designDocument>/\<_update>/\<updateFunction>/\<documentID>"

An Example POST URL is as follows:

https://couchdb-a21442.smileupps.com/posts/_design/post/_update/addPost/a6df9fd5-3aaa-4cb8-b08f-b4daa83d406b

URL Component | Explanation 
------------ | -----------
smileupps.com | The domain name
posts         | The name of the database in CouchDB
_design/post  | The name of the design document
_update       | References the functions in "updates" property (see above)
addPost       | The name of the function that adds the post to the array
a6df9fd5-3aaa-4cb8-b08f-b4daa83d406b | The _id of the document being updated

The JSON being posted to CouchDB in the body of the POST request has to be a Post Struct converted to JSON and sent from the Go server.
Post Struct in Go:

```go
type Post struct {
   Id           string
   ThreadPostId string
   Body         string
   AuthorName   string
}
```

##Front End
###Angular 2
Angular 2 is the latest version of the Angular framework released in 2016. Angular is an open source JavaScript framework to build web applications in HTML and JavaScript. Angular 2 uses Typescript to add type security to Javascript.

We decided to use Angular 2 because of its powerful templates, partials, fast rendering, data management, HTTP services, form handling and routing. This made it ideal for developing a robust single page web application.

For CCS styling we elected to use Bootstrap 3. This is because of its ease of use and fast design times.<br>

####Links:
Angular 2: https://angular.io/<br>
Bootstrap: http://getbootstrap.com/

###Typescript
Typescript is a typed superset of Javascript that compiles to plain Javascript. It works in any browser and on any operating system. We used typescript in our project as it is a major component of Angular 2 and it was a good opportunity to learn Typescript.

##Api and Server
###Go Server
Go is a free and open source programming language created at Google in 2007 by Robert Griesemer, Rob Pike, and Ken Thompson. It was designed to resolve common criticisms of other languages while maintaining their positive characteristics.
We use Go as our API server and to host Angular 2

We wrote our Go webserver using the default net/http package and a third party package for connecting to CouchDB

CouchDB Go Package: https://github.com/rhinoman/couchdb-go<br>
CouchDB Go package can be installed with go command:
```
go get github.com/rhinoman/couchdb-go
```
###Go API
There is a list of API calls that our Angular front end makes to the server. All work related to the database in done on the Go server and the results are passed back to the frontend. This loosely coupled design will allow use to change the database without touching the Angular 2 frontend application.

####List of API calls that can be made to the server:
API URL | HTTP Method | Request Data | Response Data 
------------ | ----------- | ----------- | -----------
"/" | GET | None. | index.html and all required resources. This includes the whole angular 2 app.
"/api/savePost" | POST | Post Object and Session Cookie Object. | ThreadPost object that includes all posts.
"/api/getThreadPosts" | POST | Object with ThreadPost ID and Session Cookie. | ThreadPost object that includes all posts.
"/api/saveThread" | POST | Thread object and Session Cookie. | The thread object that was saved.
"/api/getThreads" | POST | Session Cookie object. | Array of all threads.
"/api/createUser" | POST | Object with username and password. | None.
"/api/login" | POST | Object with username and password. | Session Cookie object.
"/api/logout" | POST | Session Cookie object. | None.