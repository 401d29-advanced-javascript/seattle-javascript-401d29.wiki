HTTP servers are simple, zero configuration command-line servers. They are simple and hackable to be good for testing, local development, and learning about requests and responses from servers.


~$ npm install http-server -g
Will install http-server globally

~$  json-server --watch= ./fileName.json
Will start up a json server that http requests can be made to

GET/READ -- used to make requests to the server to retrieve a single object or many objects of data
POST -- used to create a new object and store it using an id along with the other objects it is being stored with
PUT/PATCH -- used to update/replace or add properties and values to said properties in an object
DELETE -- used to remove an object or many objects from storage
