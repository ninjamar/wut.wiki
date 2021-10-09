Wut has a webserver

Below is a simple example
```python3
from wut import WebServer
def entrypoint(req):
  header = '200 OK\r\r\n'
  content = 'Hello, World!'
  return header, content

wut.WebServer(entrypoint)
```
`wut.WebServer(entrypoint,host='0.0.0.0',port=8080)` <br>
&nbsp;&nbsp;`entrypoint` is the function called every time a request is made to a url