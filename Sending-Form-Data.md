# Sending Form Data
## Where does the data go?
* Client sends request to server using HTTP protocol
* Server answers the request using the same protocol

* HTML forms configure HTTP requests to send data to a server 
    * User provides information
### Client side
* `<form>` defines the data with attributes:
    * `action` and `method`
#### action
* where the data will get sent
* valid relative or absolute URL
* if not provided, the data will be sent to the page containing the form
#### method
* how the data is sent
* `GET` and `POST` methods
##### GET
* client asks the server to send back a given resource
##### POST
* client talks to server when requesting a response that takes into account the data provided in the boy of the HTTP
* data is appended to the body of the request
#### View HTTP requests
```
Press F12
Select Network
Select All
Select *.com in the Name tab
Select Headers
```


