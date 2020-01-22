# Sending form data
- A client sends a request to a server using http protocol and answers the request using the same protocol.
- The `<form>` element defines how data is sent and its most important attributes are action and method.
- The action attribute defines where the data gets sent (relative or absolute URL).
- The method attribute defines how data is sent most commonly with the get and post methods.
- Get is used by the browser to get information from the server
- Data is appended to the URL as a series of name/value pairs
- The post method is used by the browser to talk to the server when asking for a response that takes into account the data provided in the body of the HTTP request.
- Never use GE to send a password as you risk displaying it in the URL bar
- Post is the preferred method for sending a large amount of data
