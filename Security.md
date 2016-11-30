###User Authentication
User authentication is handled by CouchDB using Session Cookies.
Once a user is logged in, they receive a session cookie from CouchDB, which creates the session once passed the user's login details.

Any API calls to the Go server, other then new user creation, must have a session cookie.
The Go server then uses the session cookie for authenticating calls to CouchDB.
