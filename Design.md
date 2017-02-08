## Basic design
The server implements a web api for communicating with an EBICS clients. The server implements 2 vers:
* GET: for displaying the version info and testing the connectivity   
* POST: for accepting a request and sending a response with optional data   

## Technology decisions
* The server will not force a https connection. The owner of the server can add a certificate for activating https.   
* The implementation will be as an ASP.NET Core application.