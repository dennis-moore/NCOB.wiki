## Welcome to the NCOB (New Controller On the Block) wiki!

### This repo is the beginning of a platform for integrating a Spring server with embedded control systems.

_Authors:  _
_Dennis Moore  _
_Alan Achtenberg  _

### ZeroMQ Setup:  
Installation instructions (clone git repo to /usr/local/) - http://zeromq.org/intro:get-the-software

### ZeroMQ Guide 
- http://zguide.zeromq.org/page:all

### High Level C Binding 
- http://czmq.zeromq.org/

**To compile zmq programs, you must link with -lzmq (i.e. gcc hwserver.c -o hwserver -lzmq)**

### Protobuf Setup:  
Follow instructions [here](https://developers.google.com/protocol-buffers/)

### MongoDB Setup [here](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/)

To Do:  
- Store the username in the session after successful authentication
	- this creates a relationship between the user and their session id
	- The username is also available via the security context - is this enough?
- Implement a logout feature
- Persist user sessions in mongo or redis?
	- unsure on why this would be needed
	- user sessions can be retrieved from the session registry
		- persisting the user session with it's corresponding username would allow for tracking of logged in users?
			- not sure if I need to care about session ids, but rather usernames
- JWT?
- add mongo client so we can connect to different collections as needed
- add roles to security; user and admin
- flesh out the login and register pages
- docker to deploy our app and db
- get current logged in user; see [here](https://www.mkyong.com/spring-security/get-current-logged-in-username-in-spring-security/) and [here](http://www.baeldung.com/get-user-in-spring-security)
- keep track of logged in users; [first](http://www.baeldung.com/spring-security-track-logged-in-users) and [second](https://stackoverflow.com/questions/11271449/how-can-i-have-list-of-all-users-logged-in-via-spring-security-my-web-applicat/11272193)